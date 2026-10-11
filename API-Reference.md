Every member of `IMixScrims`, grouped as the contract groups them.

This page describes the surface. For why it is shaped this way see [API Integration](API-Integration);
for driving a match through it see [Controlling Match Flow](Controlling-Match-Flow);
for per-event semantics and worked payloads see [Events](Events).

- [Shared interface](#shared-interface)
- [Thread affinity](#thread-affinity)
- [Enumerations](#enumerations)
- [Events](#events)
- [Snapshot queries](#snapshot-queries)
- [Config value getters](#config-value-getters)
- [Match flow drivers](#match-flow-drivers)
- [Progression overrides](#progression-overrides)
- [Presentation suppression](#presentation-suppression)
- [Damage control suppression](#damage-control-suppression)
- [Server-wide vote kick](#server-wide-vote-kick)
- [Match state and plugin state](#match-state-and-plugin-state)
- [Phase transitions](#phase-transitions)
- [Team configuration](#team-configuration)
- [Timeout and surrender control](#timeout-and-surrender-control)
- [Player management](#player-management)
- [Picked rosters](#picked-rosters)
- [Playing rosters](#playing-rosters)
- [Punishment queue](#punishment-queue)
- [Member index](#member-index)

---

## Shared interface

| | |
|---|---|
| Key | `"MixScrims.API"` |
| Interface | `MixScrims.Contract.IMixScrims` |
| Contract assembly | `csgo/addons/swiftlys2/plugins/MixScrims/resources/exports/MixScrims.Contract.dll` |
| Members | 32 events, 112 methods (145 callable, including inherited `Dispose()`) |

`IMixScrims` implements `IDisposable`. **`Dispose()`** is MixScrims' to call — it owns the
instance and disposes it; a consumer releases its reference and nothing more.

Subscriptions are **not** detached on consumer unload — every `+=` needs a matching `-=`.

---

## Thread affinity

Most members resolve a player through a CS2 native — the SteamID or slot you pass is looked up
against the live player list, and the roster members walk engine-owned `IPlayer` entries — so
they require the game thread. Off it that lookup is an access violation, and .NET refuses to
deliver a corrupted-state exception to a managed `catch`, so the process dies rather than the
call failing. The exceptions are exhaustive:

| Members | Game thread |
|---|---|
| Everything not listed below | **Required** |
| `GetMapVoteTallies()` · `GetVoteableMapDisplayNames()` · `GetConfiguredMapPool()` · `GetMapVoteSecondsRemaining()` | Not required |
| `SetBuiltInMenusSuppressed()` · `SetBuiltInCenterHtmlSuppressed()` · `AreBuiltInMenusSuppressed()` · `IsBuiltInCenterHtmlSuppressed()` · `SetFaceitLikeDamageControlSuppressed()` · `IsFaceitLikeDamageControlSuppressed()` | Not required, and must **not** be marshalled |
| `SetPhaseProgressionHeld()` · `IsPhaseProgressionHeld()` · `SetNextPickingTeam()` · `GetNextPickingTeam()` | Not required, and must **not** be marshalled |

- The four map-vote reads touch no native state; the first three snapshot their collection
  before returning.
- The six suppression members are plain managed fields. A deferred *enable* leaves a tick in
  which a built-in menu can still open, and a deferred *disable* in `Unload` may be dropped by
  the scheduler.
- The four [progression override](#progression-overrides) members
  (`SetPhaseProgressionHeld()`, `IsPhaseProgressionHeld()`, `SetNextPickingTeam()`,
  `GetNextPickingTeam()`) are plain managed fields under the same rule. A deferred write
  loses the race against the decision it is meant to change — a phase already advanced,
  or a coin toss already rolled.

**Every member that takes a SteamID requires the game thread**, including the
[match flow drivers](#match-flow-drivers). Each resolves the player on the calling thread
before any of its own deferral happens, and resolving reads native state.

**Never carry an `IPlayer` across a thread switch, or store one in a field.** It is dependable
only on the tick you obtained it. Capture `IPlayer.PlayerID` — the slot, which addresses bots
and humans alike and is what MixScrims compares rosters on — and re-resolve on the game thread.
See [Controlling Match Flow](Controlling-Match-Flow#carry-primitives-never-an-iplayer).

Events are raised on the game thread as a synchronous side-effect of the mutation that triggered them.
An exception thrown out of a subscriber is caught and logged at Warning; it never reaches
MixScrims' own code path.

---

## Enumerations

### `MatchState`

| Value | Phase |
|---|---|
| `Warmup` | Players readying up |
| `MapVoting` | Map vote open |
| `MapLoading` | Map changing |
| `MapChosen` | Map loaded, players readying |
| `PickingTeam` | Captains picking |
| `KnifeRound` | Knife round active |
| `PickingStartingSide` | Side selection after the knife round |
| `Match` | Competitive match in progress |
| `Timeout` | Team timeout active |
| `Ended` | Match finished |
| `Reset` | Match resetting |

`Ended` is set when CS2 raises the end-of-match win panel, and holds for the ten seconds
before the post-match reset returns to `Warmup`.

### `PluginState`

| Value | Config |
|---|---|
| `Production` | `TestMode: false` |
| `Staging` | `TestMode: true` — bots count as ready |

### `Team`

SwiftlyS2's own enum, from `SwiftlyS2.Shared.Players`. Three of its values appear in MixScrims payloads:

| Value | Meaning |
|---|---|
| `Team.CT` | Counter-Terrorists |
| `Team.T` | Terrorists |
| `Team.None` | No team |

`Team.None` appears as the winner of a drawn match, and as the team a
[server-wide vote kick](#server-wide-vote-kick) is keyed under.

---

## Events

### Lifecycle events

| Event | Payload | Raised when |
|-------|---------|-------------|
| `MatchStateChanged` | `(MatchState oldState, MatchState newState)` | The match state transitions between two distinct values. Not raised for no-op transitions |
| `PluginStateChanged` | `(PluginState oldState, PluginState newState)` | Plugin mode changes between Production and Staging |
| `PlayerReadyChanged` | `(ulong steamId, bool isReady)` | A player readies or unreadies during Warmup / MapChosen. Bots never raise it |
| `CaptainAssigned` | `(Team team, ulong newCaptainSteamId)` | A captain slot is filled. **Never raised for a bot**, which reads SteamID `0` |
| `CaptainRemoved` | `(Team team, ulong oldCaptainSteamId)` | A captain slot is vacated. On replacement this is raised before `CaptainAssigned`. **Never raised for a bot** |
| `CaptainAssignedBySlot` | `(Team team, int newCaptainSlot)` | Slot-keyed `CaptainAssigned`, raised for bot and human captains alike |
| `CaptainRemovedBySlot` | `(Team team, int oldCaptainSlot)` | Slot-keyed `CaptainRemoved`, raised before `CaptainAssignedBySlot` on a replacement |
| `TeamPickingStarted` | `(Team startingTeam)` | The PickingTeam phase opens, after the coin toss |
| `PlayerPickedForTeam` | `(Team team, ulong pickedSteamId, int pickIndex)` | A player joins a picked roster. `pickIndex` is 1-based across the phase; captains' self-picks are 1 and 2. `pickedSteamId` is `0` for a bot |
| `MapVotingStarted` | `(IReadOnlyList<string> mapDisplayNames, int deadlineSeconds)` | Map voting opens. Names are in menu order; the deadline mirrors `DefaultVoteTimeSeconds` |
| `MapVoteCast` | `(ulong voterSteamId, string mapDisplayName, string? previousMapDisplayName)` | A map vote is cast or changed. Raised after tallies update |
| `MapVotingEnded` | `(string winningMapDisplayName, int winningVoteCount)` | A map vote picks a map. Count is `0` when the winner was drawn at random from zero votes |
| `KnifeRoundStarted` | `()` | The match enters `KnifeRound` |
| `KnifeRoundWon` | `(Team winningTeam)` | The knife round is decided |
| `PickingStartingSideStarted` | `(ulong winningCaptainSteamId)` | The winning captain's side-selection menu opens. Not raised when `DisableCaptains` is `true` |
| `StartingSideChosen` | `(Team keepSide)` | The winning team's post-swap side is decided. Raised on both the captain and team-vote paths |
| `TimeoutStarted` | `(Team team, int durationSeconds)` | A timeout goes live. A queued timeout raises it when it runs, not when it is queued |
| `TimeoutTick` | `(int remainingSeconds)` | Once per second during a timeout, counting down to 1. Not raised at 0 |
| `TimeoutEnded` | `(Team endedTeam)` | The active timeout ends |
| `TimeoutVoteStarted` | `(Team team)` | A timeout vote opens |
| `TimeoutVoteCast` | `(ulong voterSteamId, bool voteYes, Team team)` | A timeout vote is cast. The initiator's implicit YES is raised immediately after `TimeoutVoteStarted` |
| `TimeoutVoteResult` | `(Team team, bool passed)` | A timeout vote resolves |
| `SurrenderVoteStarted` | `(Team team)` | A surrender vote opens |
| `SurrenderVoteCast` | `(ulong voterSteamId, bool voteYes, Team team)` | A surrender vote is cast. The initiator's implicit YES is raised immediately after `SurrenderVoteStarted` |
| `SurrenderVoteResult` | `(Team team, bool passed)` | A surrender vote resolves |
| `VoteKickStarted` | `(Team team, ulong targetSteamId, ulong initiatorSteamId)` | A vote kick opens |
| `VoteKickCast` | `VoteKickCastEventArgs` | A vote-kick vote is cast |
| `VoteKickResult` | `(Team team, bool passed)` | A vote kick resolves |
| `MatchEnded` | `(Team winningTeam, int ctScore, int tScore)` | The competitive match ends via CS2's `EventCsWinPanelMatch`. Equal scores yield `Team.None` |

### Menu request events

Raised **only** while built-in menus are suppressed. With suppression off, MixScrims handles
the command itself and none of the three is raised. All carry a nullable `side`, which is `null`
for the bare arg-less command form.

| Event | Payload | Raised when |
|-------|---------|-------------|
| `CaptainMenuRequested` | `(ulong adminSteamId, Team? side)` | `!captain` passes its permission, state and argument checks |
| `VolunteerCaptainMenuRequested` | `(ulong playerSteamId, Team? side)` | `!volunteer_captain` passes its state and argument checks |
| `MapVoteMenuRequested` | `(ulong playerSteamId)` | `!revote` passes its state check |

These are transient requests rather than state, so they have no snapshot pair.

### Payload records

`VoteKickCast` is the only event with a dedicated record; every other payload is a plain
`Action<...>`.

```csharp
using SwiftlyS2.Shared.Players;

namespace MixScrims.Contract;

public sealed record VoteKickCastEventArgs(
    Team Team,
    ulong VoterSteamId,
    bool VoteYes,
    int CurrentYesCount,
    int CurrentTotalCast,
    int EligibleVotes);
```

---

## Snapshot queries

Every event has a matching read here. All return zero / empty values outside their own phase.

### Ready system

| Member | Returns |
|--------|---------|
| `IReadOnlyList<ulong> GetReadyPlayers()` | Ready **human** players. Bots are never present — they share SteamID `0`, which would collapse them onto one entry |
| `int GetEffectiveReadyCount()` | Ready count as the plugin counts it, bots included while `TestMode` is on. This is the numerator MixScrims prints in `announcement.ready_status` and uses for state transitions |
| `bool IsPlayerReady(ulong steamId)` | Whether that SteamID is marked ready |
| `int GetMinimumReadyPlayers()` | The raw `MinimumReadyPlayers` config value. Ignores `RequireAllConnectedPlayersToBeReady` |
| `int GetPlayersRequiredToStart()` | The resolved denominator for the current lobby: honours `RequireAllConnectedPlayersToBeReady` and counts bots |
| `bool GetRequireAllConnectedPlayersToBeReady()` | The config flag of the same name |

### Captains and team names

| Member | Returns |
|--------|---------|
| `ulong? GetCtCaptain()` | CT captain, or null. **`0` when a bot holds the slot**, which is indistinguishable from unset — use `GetCtCaptainSlot()` |
| `ulong? GetTCaptain()` | T captain, or null. Same bot caveat |
| `int? GetCtCaptainSlot()` | CT captain's slot (`IPlayer.PlayerID`), or null. The only read that identifies a bot captain |
| `int? GetTCaptainSlot()` | T captain's slot, or null |
| `ulong? GetStartingSidePicker()` | The captain entitled to pick the starting side, or null when captains are disabled, the picker is a bot, or the phase is inactive |
| `string GetCtTeamName()` | Current CT display name, or the CS2 default |
| `string GetTTeamName()` | Current T display name, or the CS2 default |

### Match score

| Member | Returns |
|--------|---------|
| `(int Ct, int T) GetMatchScore()` | Live scores from `Core.Game.MatchData.CTScoreTotal` / `TerroristScoreTotal`. `(0, 0)` when game rules are unavailable |

The round limit this score runs to comes from `mp_maxrounds`, which
`mixscrims/match_start.cfg` sets — operator configuration rather than a fixed value, so read
the live cvar. To act a set number of rounds before the match ends, see
[Act before the match ends](Controlling-Match-Flow#act-before-the-match-ends).

### Map voting

| Member | Returns |
|--------|---------|
| `IReadOnlyDictionary<string, int> GetMapVoteTallies()` | Map display name → vote count. **Not cleared when the vote ends** — the last vote's tallies stay readable until the next vote opens or the match resets, which is what lets a consumer read a result it chose not to act on |
| `IReadOnlyList<string> GetVoteableMapDisplayNames()` | The maps currently up for vote, in menu order. Empty when no vote is open. Populated for a [deferred vote](#startdeferredmapvote) too. This is the live vote, not the full map pool — for that use [`GetConfiguredMapPool()`](#getconfiguredmappool) |
| `int GetMapVoteSecondsRemaining()` | Seconds left on the deadline. `0` when no vote is open or after expiry. Populated for a [deferred vote](#startdeferredmapvote) too |
| `string? GetPlayerMapVote(ulong steamId)` | The map that player currently backs, or null |

### Picking phase

| Member | Returns |
|--------|---------|
| `Team? GetActivePickingTeam()` | Whose turn it is to pick, or null outside PickingTeam |
| `bool IsTeamPickingFinalized()` | Whether the picked rosters have been copied to the playing ones for this match |
| `IReadOnlyList<ulong> GetUnpickedPlayers()` | Still-unpicked SteamIDs. **Excludes bots** (SteamID `0`) |
| `IReadOnlyList<int> GetUnpickedPlayerSlots()` | Still-unpicked player slots (`IPlayer.PlayerID`), **bots included** |
| `int GetCurrentPickIndex()` | 1-based pick counter; captains' self-picks are 1 and 2. `0` outside the phase |
| `Team? GetNextPickingTeam()` | The pending pick-order override, or null when the next phase will toss for it. See [Progression overrides](#progression-overrides) |

`IsTeamPickingFinalized()` is the one signal that a held pick sequence has ended, and the only one
that works in a lobby holding bots. It reads false again from the next `PickingTeam` phase.

### Timeout

| Member | Returns |
|--------|---------|
| `int GetActiveTimeoutRemainingSeconds()` | Seconds left on the active timeout. `0` outside Timeout |
| `Team? GetActiveTimeoutTeam()` | Team on the active timeout, or null |
| `int GetRemainingTimeoutsCt()` | CT timeouts left, starting from the `Timeouts` config value |
| `int GetRemainingTimeoutsT()` | T timeouts left |

There is no tally getter for the timeout vote. Its pass threshold sits one *below* its
eligible-voter count, so a passing timeout closes before every vote is in; track the count
locally from `TimeoutVoteCast` if you need to show one.

### Vote kick

| Member | Returns |
|--------|---------|
| `ulong? GetVoteKickTargetCt()` | CT vote-kick target, or null |
| `ulong? GetVoteKickTargetT()` | T vote-kick target, or null |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyCt()` | CT tally; all three are `0` when idle |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyT()` | T tally; all three are `0` when idle |
| `ulong? GetVoteKickTargetServerWide()` | Server-wide target, or null. Always null unless [server-wide](#server-wide-vote-kick) is on |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyServerWide()` | Server-wide tally; all three are `0` when idle |

**`Eligible` holds a different number on the team getters than on the server-wide one.**

| Getter | `Eligible` is |
|---|---|
| `GetVoteKickTallyCt()` · `GetVoteKickTallyT()` | The number of eligible voters |
| `GetVoteKickTallyServerWide()` | The YES votes needed to pass |

A team vote is unanimous, so its eligible-voter count doubles as the pass threshold:
the team minus the kick target, initiator included. `Cast` can never exceed it.

A server-wide vote carries a ratio instead, so `Eligible` is the computed threshold —
`max(VoteKick.MinimumVotesRequired, ceil(voters × VoteKick.VoteThresholdRatio))`, clamped
to the number of eligible voters. That voter count has no public getter, so a progress display
must divide `Yes` by `Eligible`.

Both forms shrink when an eligible voter disconnects mid-vote.

```csharp
using MixScrims.Contract;

static class VoteKickProgressExample
{
    static string TeamKickProgress(IMixScrims mix)
    {
        var (yes, cast, eligible) = mix.GetVoteKickTallyCt();
        if (eligible == 0) return "no CT vote kick running";

        // Unanimous, so the eligible-voter count is also the bar.
        return $"{yes}/{eligible} YES, {cast} cast";
    }

    static string ServerKickProgress(IMixScrims mix)
    {
        var (yes, cast, eligible) = mix.GetVoteKickTallyServerWide();
        if (eligible == 0) return "no server-wide vote kick running";

        // Eligible is already the bar; the number of voters is not exposed.
        return $"{yes}/{eligible} YES needed, {cast} cast";
    }
}
```

### Surrender vote

| Member | Returns |
|--------|---------|
| `Team? GetActiveSurrenderVoteTeam()` | Team on the active surrender vote, or null |
| `(int Yes, int Cast, int Eligible) GetSurrenderVoteTally()` | Tally; `(0, 0, 0)` when idle |

`Eligible` is the whole team, caller included — their implicit yes is already inside `Yes`
and `Cast` — so it is both the unanimity threshold and a safe denominator. It shrinks
when a voter disconnects mid-vote.

### Localization pass-through

| Member | Returns |
|--------|---------|
| `string GetLocalizedString(ulong steamId, string key, params object[] args)` | The string resolved from MixScrims' own translation files. A connected `steamId` selects that player's locale; anything else uses the server default |

A missing key comes back from the SwiftlyS2 localizer as the lookup prefixed with the resolved
language — `en.hud.ready.title`, not the bare key.

```csharp
using MixScrims.Contract;

static class LocalizationExample
{
    static string ReadyHeader(IMixScrims mix, ulong steamId)
    {
        // The trailing args fill the {0}, {1}, ... placeholders in the translation value.
        return mix.GetLocalizedString(steamId, "announcement.ready_status",
                                      mix.GetEffectiveReadyCount(),
                                      mix.GetPlayersRequiredToStart());
    }

    // Any SteamID that is not connected, 0 included, resolves the server default language.
    static string ServerDefaultTitle(IMixScrims mix) =>
        mix.GetLocalizedString(0, "hud.ready.title");
}
```

---

## Config value getters

| Member | Config key |
|--------|-----------|
| `bool GetCaptainsEnabled()` | `!DisableCaptains` |
| `bool GetSkipTeamPickingEnabled()` | `SkipTeamPicking` |
| `bool GetSkipMapVotingEnabled()` | `SkipMapVoting` |
| `bool GetAllowVolunteerCaptainsEnabled()` | `AllowVolunteerCaptains` |
| `int GetTimeoutDurationSeconds()` | `TimeoutDurationSeconds` |
| `int GetTotalTimeoutsPerTeam()` | `Timeouts` |
| `int GetDefaultVoteTimeSeconds()` | `DefaultVoteTimeSeconds` |

### `GetConfiguredMapPool()`

| Member | Returns |
|--------|---------|
| `IReadOnlyList<MapPoolEntry> GetConfiguredMapPool()` | Every entry in `maps.jsonc`, in file order |

```csharp
namespace MixScrims.Contract;

public sealed record MapPoolEntry(
    string Name,
    string Id,
    bool CanBeVoted)
{
    public bool IsWorkshop =>
        Id.StartsWith("ws:", StringComparison.OrdinalIgnoreCase) || long.TryParse(Id, out _);
}
```

**It is independent of match state** — it reads the config and nothing else, so it returns the
whole pool during a live match, which is what separates it from
[`GetVoteableMapDisplayNames()`](#map-voting). It is also unfiltered: entries with
`CanBeVoted: false` are present, because a map excluded from voting is still loadable through
[`ChangeMap()`](#changemap). Filter on the flag yourself if you are building a vote.

`maps.jsonc` reloads on change and this member re-reads it per call, so call it
when you need the pool rather than caching it at load.

Every entry round-trips into [`ChangeMap()`](#changemap), and `Id` alone is enough for
either kind of map — there is no branch to write:

```csharp
using MixScrims.Contract;

static class MapPoolExample
{
    static void LoadFirstConfiguredMap(IMixScrims mix)
    {
        var pool = mix.GetConfiguredMapPool();
        if (pool.Count == 0) return;

        MapPoolEntry entry = pool[0];
        mix.ChangeMap(entry.Id);   // one call for an official map and a workshop map alike
    }
}
```

Neither field is ever empty. `Id` is a bare workshop item ID with any `ws:` prefix in
`maps.jsonc` already stripped, or an official map name; when the config omits `Id`,
it falls back to `Name.Trim()`. `Name` falls back to `Id` when the config leaves it blank,
and `ChangeMap()` accepts either.

`IsWorkshop` is decided on `Id` alone, never on `Name`: it is true when `Id` starts with `ws:`
or parses as a `long`. It tells you which engine command the change will use, should you want
to show it.

Two entries sharing a string across `Name` and `Id` resolve to whichever comes first in the file.
The only values omitted from the result are entries that carry neither — which `ChangeMap()`
could never resolve either.

---

## Match flow drivers

Each driver is a guarded pass-through to the internal handler the built-in menu button invokes,
so the downstream pipeline — tallies, events, phase progression — runs identically.

Six of them defer: `CastMapVote`, `CastTimeoutVote`, `CastSurrenderVote`, `CastVoteKickVote`,
`PickPlayerForTeam` / `PickPlayerForTeamBySlot`, and `ChooseStartingSide`. These properties are
shared by those six:

- A driver whose preconditions fail is a **no-op**. It never throws back into the caller
  and never leaves partial state.
- There is **no return value**. Rejections are logged server-side at Warning with the reason;
  the matching event is the only confirmation a caller receives.
- The guards run inline, the handler is deferred to the **next game tick**. A snapshot query
  read on the line after a driver call still returns the pre-call state.
- SteamIDs are SteamID64. A `0` SteamID is always rejected.
- Drivers are independent of [suppression](#presentation-suppression) and work whether or
  not the built-in UI is on.

`VolunteerAsCaptain` is documented in this section as the remaining input path,
but runs synchronously — see its own entry.

### `CastMapVote`

```csharp
void CastMapVote(ulong steamId, string mapDisplayName);
```

Casts or changes a map vote. `mapDisplayName` is the `Name` from `maps.jsonc` —
the same strings `GetVoteableMapDisplayNames()` and `MapVotingStarted` carry. Matching is
case-insensitive.

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.MapVoting` |
| Map name | Null or whitespace |
| Player | SteamID unknown or player disconnected |
| Votable maps | The map is not **currently up for vote** — a map excluded by `DisallowVotePreviousMaps` is rejected even though it exists in `maps.jsonc` |

Raises `MapVoteCast` after tallies update.

```csharp
using MixScrims.Contract;

static class MapVoteExample
{
    static void VoteForFirstOffered(IMixScrims mix, ulong steamId)
    {
        var maps = mix.GetVoteableMapDisplayNames();
        if (maps.Count == 0) return;   // no vote is open

        mix.CastMapVote(steamId, maps[0]);
        // GetPlayerMapVote(steamId) still reads the pre-call value here: the handler
        // runs next tick. Confirm from MapVoteCast instead.
    }
}
```

### `CastTimeoutVote` / `CastSurrenderVote`

```csharp
void CastTimeoutVote(ulong steamId, bool voteYes);
void CastSurrenderVote(ulong steamId, bool voteYes);
```

Answers the in-flight timeout / surrender vote. Both are per-team and only one of
each can be open at a time, so the team is implied by `GetActiveTimeoutTeam()` /
`GetActiveSurrenderVoteTeam()` and is not a parameter.

| Guard | No-op when |
|-------|-----------|
| Vote open | No timeout / surrender vote is in progress |
| Player | SteamID unknown or player disconnected |
| Team | The player is not on the team the vote is running for |
| Duplicate | The player already voted — the initiator counts, their implicit YES is seeded at vote start |

Raises `TimeoutVoteCast` / `SurrenderVoteCast`, then `TimeoutVoteResult` / `SurrenderVoteResult` once
every eligible voter has answered.

```csharp
using MixScrims.Contract;

static class VoteAnswerExample
{
    static void AnswerOpenVotes(IMixScrims mix, ulong steamId, bool voteYes)
    {
        // The team is implied by whichever vote is open, so neither call takes one.
        if (mix.GetActiveTimeoutTeam() is not null)
            mix.CastTimeoutVote(steamId, voteYes);

        if (mix.GetActiveSurrenderVoteTeam() is not null)
            mix.CastSurrenderVote(steamId, voteYes);
    }
}
```

### `CastVoteKickVote`

```csharp
void CastVoteKickVote(ulong steamId, Team team, bool voteYes);
```

Answers a vote kick. `team` is explicit because CT and T can run vote kicks simultaneously.
Pass `Team.None` for a server-wide vote, where the team-membership guard does not apply.

| Guard | No-op when |
|-------|-----------|
| Team | Not `Team.CT`, `Team.T` or `Team.None` |
| Vote open | That vote has no kick in progress |
| Player | SteamID unknown or player disconnected |
| Team membership | The player is not on `team` |
| Duplicate | The player already voted for that team's kick |

Raises `VoteKickCast`, then `VoteKickResult` when the vote resolves. A single NO fails the kick immediately.

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared.Players;

static class VoteKickCastExample
{
    static void AnswerVoteKick(IMixScrims mix, ulong steamId, Team voterTeam, bool voteYes)
    {
        // Team.None addresses the server-wide vote, where membership is not checked.
        Team team = mix.IsServerWideVoteKick() ? Team.None : voterTeam;
        mix.CastVoteKickVote(steamId, team, voteYes);
    }
}
```

### `PickPlayerForTeam`

```csharp
void PickPlayerForTeam(ulong captainSteamId, ulong pickedSteamId);
```

Runs the full pick pipeline: appends to the picked roster, increments the pick index,
raises `PlayerPickedForTeam`, moves the player onto the team, and either advances into the
knife round once the `MinimumReadyPlayers` threshold is met or prompts the next captain.
The team is derived from `GetActivePickingTeam()`.

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.PickingTeam` |
| Turn | No team is currently picking |
| Captain | `captainSteamId` is not the captain of the active picking team |
| Player | `pickedSteamId` unknown or disconnected |
| Already picked | The player is on either picked roster |

The pick resolves by player slot once the guards pass, so two players sharing an in-game name
are picked independently.

**The guards run twice.** The table above is checked inline on the calling thread.
The match state, the turn and the duplicate check are then re-run on the game tick
that applies the pick, immediately before the roster mutation.

Two picks made in the same instant therefore cannot both land. The first applies;
the second is dropped and logged, because by then it is no longer that team's turn.
A dropped pick raises no event and does not advance the pick index.

Raises `PlayerPickedForTeam`, then `KnifeRoundStarted` if that pick completed the rosters.

### `PickPlayerForTeamBySlot`

```csharp
void PickPlayerForTeamBySlot(ulong captainSteamId, int pickedSlot);
```

Slot-keyed companion. `pickedSlot` is `IPlayer.PlayerID`, which identifies bots and humans alike;
bots share SteamID `0` and are therefore unaddressable through `PickPlayerForTeam`.
Pair it with `GetUnpickedPlayerSlots()`, which includes bots, rather than `GetUnpickedPlayers()`,
which filters them out.

`captainSteamId` stays a SteamID: captains are always human unless the pool is bot-only.

Guards and pipeline are identical to `PickPlayerForTeam`; already-picked detection compares slots,
so two bots cannot collide on `0`.

When the active captain is a bot, MixScrims picks a random player itself and opens no menu
— built-in or consumer.

```csharp
using MixScrims.Contract;

static class PickExample
{
    static void PickFirstAvailable(IMixScrims mix, ulong captainSteamId)
    {
        // Slots, not SteamIDs: GetUnpickedPlayerSlots() includes bots.
        var slots = mix.GetUnpickedPlayerSlots();
        if (slots.Count == 0) return;

        mix.PickPlayerForTeamBySlot(captainSteamId, slots[0]);
        // GetCurrentPickIndex() does not move until the pick applies next tick.
    }
}
```

### `VolunteerAsCaptain`

```csharp
void VolunteerAsCaptain(ulong steamId, Team team);
```

Runs the same eligibility chain as `!volunteer_captain`; both paths call one shared internal
validator. Rejections also message the player in chat in MixScrims' own localized strings.

| Guard | No-op when |
|-------|-----------|
| Player | SteamID unknown or player disconnected |
| Team | Not `Team.CT` or `Team.T` |
| Captains enabled | `DisableCaptains` is `true` |
| Match state | Not `Warmup` / `MapLoading` / `MapChosen` |
| Volunteering enabled | `AllowVolunteerCaptains` is `false` |
| Slots | Both captain slots are filled, or the requested slot is taken |
| Already captain | The player already holds either slot |

Raises `CaptainRemoved` if a captain was replaced, then `CaptainAssigned`.

**Runs synchronously**, unlike the six deferred drivers above. `SetCtCaptain` / `SetTCaptain`
are the admin-force counterparts: they bypass every guard in the table and overwrite an
existing captain.

### `ChooseStartingSide`

```csharp
void ChooseStartingSide(ulong steamId, bool stay);
```

Records a starting-side choice after the knife round, through the same internal handler `!stay`
/ `!switch` and the built-in side-pick menu use. `stay: true` keeps the current sides,
`stay: false` swaps them.

| `DisableCaptains` | Behaviour |
|-------------------|-----------|
| `false` | The winning captain's choice applies immediately and `StartingSideChosen` is raised |
| `true` | The call is recorded as one vote from a winning-team player. The majority applies once every valid winning-team player has voted, and `StartingSideChosen` is raised then |

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.PickingStartingSide` |
| Player | SteamID unknown or player disconnected |
| Eligibility | Not the winning captain (captains enabled), or not on the winning team (captains disabled) |

The decision is one-shot per phase: once a side is committed, later calls are ignored
and logged, even though `MatchState` briefly still reads `PickingStartingSide`
while the match start is dispatched.

---

## Progression overrides

MixScrims still runs each phase, but stops making the decision that ends it, and the consumer
drives what comes next. [Suppression](#presentation-suppression) is the separate switch for
who presents a phase.

### `SetPhaseProgressionHeld` / `IsPhaseProgressionHeld`

```csharp
void SetPhaseProgressionHeld(bool held);
bool IsPhaseProgressionHeld();
```

Stops MixScrims advancing the match on its own. `false` by default; it has no config key,
because a server running MixScrims with no consumer loaded would never leave warmup.
Four decisions change while it is held:

| Decision | Not held (default) | Held |
|---|---|---|
| A ready check that would leave `Warmup` or `MapChosen` | Opens map voting, or enters team picking | Nothing |
| The `round_end` that ends the knife round | Resolves a winner, moves to `PickingStartingSide` | Nothing; CS2's round restart is left to run |
| A completed pick sequence | Finalizes team picking, starts the knife round | Finalizes team picking, then stops |
| The post-match reset, ten seconds after `Ended` | Resets state, reloads the map, lands in `Warmup` | Nothing |

- The ready check is the same one a disconnect runs, so the match stays put whether the last
  player readies up or leaves.
- Resolving a knife winner also raises `KnifeRoundWon` and suppresses CS2's own round restart
  for the phase. Held, none of that happens and the restart is left to run, so the knife round replays
  unless the consumer moves the match on.
- **Finalizing team picking** copies the picked players onto the playing rosters, guarantees
  both captains, closes the pick menus and honours `KickPlayersNotInMatch`. It happens identically
  either way. Held, neither a knife round nor the match is started afterwards.
- Held, the match stays in `Ended` until the consumer moves it, so the consumer owns
  both the map change and the reset.

Every phase still runs and every other member still works.

**Three things look like progression and are not held.** The flag gates the four decisions above
and nothing else, so each of these still runs to completion while it is set:

| Still runs while held | Consequence |
|---|---|
| `!rtv` passing its threshold | Opens map voting and changes the map from `Warmup` |
| Map voting, however it was opened | At the deadline MixScrims picks the winner and **loads the map** |
| Every member you call yourself | `StartTeamPicking()`, `StartMatch()`, `ChangeMap()` and the rest ignore the flag |

[`StartDeferredMapVote()`](#startdeferredmapvote) is the exception to the second row:
it stores the result for you instead of loading the map.

**While held you own every transition, and leaving the flag set leaves the match stuck
where it is.** Clear it in `Unload`.

**Releasing the hold does not re-run the decision it blocked.** The ready check is
edge-triggered by `!ready`, `!unready` and disconnects, so a lobby that readied up
while held stays exactly where it is after `SetPhaseProgressionHeld(false)`.
`ForceAllPlayersToReady()` will not restart it either — it only marks players who are not
already ready, so against a fully-ready lobby it does nothing at all. Drive the next phase
explicitly with `StartMapVoting()` or `StartTeamPicking()`.

Drive the next phase from the `round_end` you ended the knife round with, rather than letting
CS2's restart replay it.

```csharp
using MixScrims.Contract;

static class ProgressionHoldExample
{
    static void TakeHold(IMixScrims mix) => mix.SetPhaseProgressionHeld(true);

    static void ReleaseHold(IMixScrims mix)
    {
        mix.SetPhaseProgressionHeld(false);

        // Releasing re-runs nothing. Drive the next phase yourself.
        if (mix.GetCurrentMatchState() == MatchState.Warmup)
            mix.StartTeamPicking();
    }
}
```

Safe to call from any thread, and **must not** be marshalled — see
[Thread affinity](#thread-affinity).

### `SetNextPickingTeam` / `GetNextPickingTeam`

```csharp
void SetNextPickingTeam(Team? team);
Team? GetNextPickingTeam();
```

Decides which captain picks first in the next team-picking phase, instead of the coin toss
MixScrims would otherwise run. Pass `Team.CT` or `Team.T` to force a pick order, or `null`
to restore the toss.

| Guard | Behaviour |
|-------|-----------|
| `Team.CT` / `Team.T` | Sets the override |
| `null` | Clears the override; the next phase tosses for it |
| Anything else, including `Team.None` | No-op, logged as a warning. The pending value is left as it was — `null` is the only spelling of "clear" |

**One-shot.** The value is consumed and cleared by the next phase that reaches the toss,
so set it again before every draft it should apply to. `GetNextPickingTeam()` reads `null` once
it has been consumed.

It applies to **every** way the phase opens, not only `StartTeamPicking()`: the ready check
that enters picking and the captain disconnect that restarts the draft both run the same toss.
A captain leaving mid-draft restarts the phase, and without the override that restart re-rolls
a pick order the consumer may already have announced.

A phase that aborts before the toss leaves the value pending for the next real draft
rather than consuming it: no captains could be drawn, or `SkipTeamPicking` / `DisableCaptains`
sent it down the auto-assign path. Cancelling or resetting the match clears it.

With no override set, the toss is unchanged.

Safe to call from any thread, and **must not** be marshalled — see
[Thread affinity](#thread-affinity).

---

## Presentation suppression

Two independent switches. Both are `false` by default, and neither changes match logic —
each skips the `OpenMenuForPlayer` / `SendCenterHTML` call at its sites. Chat announcements are unaffected.

| | Config (`config.jsonc`) | Runtime members |
|---|---|---|
| Menus | `SuppressBuiltInMenus` | `void SetBuiltInMenusSuppressed(bool suppressed)` · `bool AreBuiltInMenusSuppressed()` |
| Center-HTML | `SuppressBuiltInCenterHtml` | `void SetBuiltInCenterHtmlSuppressed(bool suppressed)` · `bool IsBuiltInCenterHtmlSuppressed()` |

Config seeds each flag once, at MixScrims load. A runtime call overrides that seed
and stays in effect until MixScrims unloads; a `config.jsonc` reload does not re-seed.

### Menu sites gated by `SuppressBuiltInMenus`

- Admin `!captain` selection menu
- Knife-round side picking, winning-captain path
- Knife-round side picking, `DisableCaptains` team-vote path
- Map voting menu
- Team-picking captain menu
- Timeout vote menu
- Surrender vote menu
- Vote kick menu

### CenterHTML sites gated by `SuppressBuiltInCenterHtml`

- Ready-status counter (`DisplayReadyAndNotReadyPlayersInCenterHtml`)
- Timeout countdown (`BroadcastRemainingTimeoutTime`)
- Vote-kick progress
- Surrender success banner

### Command re-routing under suppression

Three menus are opened by a player command, so suppression re-routes them rather than dropping them.
Each command still runs its full validation chain and then raises a request event.

| Command | Event raised | Driver the flow terminates at |
|---|---|---|
| `!captain` | `CaptainMenuRequested(adminSteamId, side)` | `SetCtCaptain()` / `SetTCaptain()` |
| `!volunteer_captain` | `VolunteerCaptainMenuRequested(playerSteamId, side)` | `VolunteerAsCaptain()` |
| `!revote` | `MapVoteMenuRequested(playerSteamId)` | `CastMapVote()` |

`!captain` and `!volunteer_captain` accept a bare arg-less form only in this mode; it arrives
as `side == null`. With no consumer subscribed, all three commands do nothing under suppression.

---

## Damage control suppression

| | Config (`config.jsonc`) | Runtime members |
|---|---|---|
| Same-team damage | `FaceitLikeDamageControl` | `void SetFaceitLikeDamageControlSuppressed(bool suppressed)` · `bool IsFaceitLikeDamageControlSuppressed()` |

Unlike the two presentation switches, this one has no config *suppress* key to seed from:
`FaceitLikeDamageControl` is an **enable** flag, so the runtime switch is layered on top of it.
The `TakeDamage` hook zeroes same-team bullet, knife and shock damage only when the config is enabled
**and** suppression is off. The runtime flag starts `false` and stays wherever a consumer last put it
until MixScrims unloads.

A driver that opens `mp_friendlyfire` for a phase of its own — settling a knife round
where everyone still alive is on one team is the usual case — needs this, or the hook zeroes
the damage a layer above the cvar.

**Note:** capture `IsFaceitLikeDamageControlSuppressed()` before setting it and write
that value back afterwards, rather than a blind `false`, so you do not overwrite a value
another consumer set.

---

## Server-wide vote kick

| | Config (`config.jsonc`) | Runtime members |
|---|---|---|
| Vote kick scope | `VoteKick.MinimumVotesRequired` · `VoteKick.VoteThresholdRatio` | `void SetServerWideVoteKick(bool enabled)` · `bool IsServerWideVoteKick()` |

Off by default; nothing inside MixScrims turns it on. With it set, `!votekick` changes in five
ways at once:

| | Default | Server-wide |
|---|---|---|
| States | `Match` only | Every state except `MapLoading`, `MapChosen`, `Reset`, `Ended` |
| Eligible voters | The caller's team, minus the target | Every human on the server, minus the target |
| Needed to pass | Unanimous | `max(MinimumVotesRequired, ceil(voters × VoteThresholdRatio))` |
| Bots | Auto-vote YES and count | Neither vote nor count |
| A NO vote | Fails the kick immediately | Counts as an absent YES |

The server-wide states in full: `Warmup`, `MapVoting`, `PickingTeam`, `KnifeRound`,
`PickingStartingSide`, `Match` and `Timeout`.

The threshold is clamped to the number of eligible voters, and is the same formula `Rtv` uses.
A server-wide NO does not fail the kick: the vote closes early only once the remaining ballots
cannot reach the threshold.

The switch moves all three together. There is no separate control for scope, eligible voters
or threshold.

The vote is keyed `Team.None`, so it raises `VoteKickStarted` / `VoteKickCast` / `VoteKickResult`
with that team and is read through `GetVoteKickTargetServerWide()` / `GetVoteKickTallyServerWide()`.
The CT and T getters stay idle throughout. See [Vote kick](#vote-kick) for what `Eligible` holds on
each getter.

Restore it in `Unload`: the flag outlives the consumer otherwise.

---

## Match state and plugin state

| Member | Behaviour |
|--------|-----------|
| `MatchState GetCurrentMatchState()` | The current match state |
| `void SetMatchState(MatchState state)` | Sets the match state directly, bypassing normal transition logic. Raises `MatchStateChanged` unless the value is unchanged |
| `PluginState GetCurrentPluginState()` | The current plugin mode |
| `void SetPluginState(PluginState state)` | Switches between Production and Staging. Raises `PluginStateChanged` unless unchanged |

## Phase transitions

Direct calls that move the match between phases. Unlike the [drivers](#match-flow-drivers)
these take no SteamID and run no eligibility guard, and none of them is affected by
[phase progression hold](#setphaseprogressionheld--isphaseprogressionheld).

### `StartWarmup()`

```csharp
void StartWarmup();
```

Sets `Warmup`, unpauses and execs `warmup.cfg`.

### `StartMapVoting()`

```csharp
void StartMapVoting();
```

Opens map voting over the configured map pool, from **any** state. At the deadline MixScrims
loads the winning map.

**It has no state guard and its outcome always changes the map.** Called from `Match` it moves
the state to `MapVoting` underneath a live match, and at the deadline MixScrims picks the winner
and loads the map. [Holding phase progression](#setphaseprogressionheld--isphaseprogressionheld) does
not change either half.

Moving the state off `MapVoting` afterwards does stop the load — the deadline callback checks
the state and returns — but it abandons the phase rather than closing it. `MapVotingEnded`
never fires, the tallies and the voteable map list are never cleared, and the menu has no auto-close,
so the vote never ends. Opening it mid-match also announces a state change in chat
and puts a menu on every player during a live round.

Use this member when the intent is to change the map. To collect a result you mean to act on
later, use [`StartDeferredMapVote()`](#startdeferredmapvote).

### `StartDeferredMapVote()`

```csharp
bool StartDeferredMapVote(int voteSeconds);
```

Opens the same vote as [`StartMapVoting()`](#startmapvoting) — same ballot from the same pool, same
menu, same per-vote chat tally, same winner announcement — but **without taking the match state**,
so it can run during a live round. At the deadline MixScrims announces the winner and raises
[`MapVotingEnded`](Events#mapvotingended), then stops: no state change, no map load. You keep the
result and act on it when you choose, typically with
[`ChangeMapAfterMatch()`](#changemapaftermatch).

`voteSeconds` sets the vote length; anything not positive uses `DefaultVoteTimeSeconds`.
The vote menu is built `SetPlayerFrozen(false)`, so it neither freezes a player nor traps them
in it.

It returns **false** and opens nothing when no maps are available, when a `MapVoting` phase
already owns the state, or when another deferred vote is already running. Check the return
value before recording that a vote is open.

It does **not** announce a phase change in chat, because no phase changed. Announce the vote yourself
if players need telling why a menu appeared.

The ballot is the usual one, so the running map and the last `DisallowVotePreviousMaps` played
maps are already excluded — you do not need to filter them yourself.

### `EndDeferredMapVote()`

```csharp
bool EndDeferredMapVote();
```

Closes a running deferred vote immediately: it announces the winner and raises
[`MapVotingEnded`](Events#mapvotingended) **inline**, so a handler that stores the result has
already run by the time this returns. Returns false when no deferred vote was running.

**The deadline left behind cannot fire a second announcement.** Every open and
every close invalidates the deadline callbacks issued before it, so a vote closed early leaves
a callback that recognises itself as stale and does nothing.

This is what makes "N seconds, or until some event, whichever is shorter" expressible.

### `IsDeferredMapVoteRunning()`

```csharp
bool IsDeferredMapVoteRunning();
```

Whether a deferred vote is accepting ballots.

### `StartTeamPicking()`

```csharp
void StartTeamPicking();
```

Enters team selection. The first pick goes to a random team unless
[`SetNextPickingTeam()`](#setnextpickingteam--getnextpickingteam) overrode it.

### `StartKnifeRound()`

```csharp
void StartKnifeRound();
```

Runs a knife round, doing the whole round transition over about two seconds:

| When | What |
|---|---|
| Inline | Sets `KnifeRound`, raises `KnifeRoundStarted`, unpauses, relaxes engine team limits |
| Inline | Finalizes team picking, **only if the previous state was `PickingTeam`** |
| +0.5 s | `exec mixscrims/knife_round.cfg` |
| +1.0 s | Terminates the round, which restarts it ~1 s later |

Finalizing team picking copies the picked players onto the playing rosters. From any state
other than `PickingTeam` the rosters are left untouched.

Two consequences worth planning around:

- **`KnifeRoundStarted` arrives roughly two seconds before players spawn into the round**,
  so anything that must run on the live round belongs on a CS2 round event rather than on
  that signal.
- **The `round_end` the restart itself raises is tagged as MixScrims' own**, so it is never
  mistaken for a knife result.

Outside `PickingTeam`, MixScrims' own knife-round support still reads the **playing** rosters,
which are empty on that path: nothing zeroes player money at round start, and join validation
has no roster to validate against.

Calling `SetMatchState(MatchState.KnifeRound)` instead gives you the state and nothing else
— no unpause, no cfg and no restart. It also tags no `round_end`, so your own restart's
`round_end` is read as a knife result unless progression is held.

### `StartMatch()`

```csharp
void StartMatch();
```

Starts the competitive match with live rounds and scoring, and moves the playing rosters onto
their sides.

**It moves to Spectator only CT or T humans who are not on either playing roster.** Bots are skipped,
players already on Spectator are skipped, and unassigned or true spectators are never touched.

### `CancelMatch()`

```csharp
void CancelMatch();
```

Cancels the current match and resets match state, along with the rosters, captains and ready list.
**Applied on the next game tick**, not inline.

### `ChangeMap()`

```csharp
void ChangeMap(string mapName = "", string workshopId = "");
```

#### Resolution

Both arguments are looked up in `maps.jsonc`.

- `mapName` matches either `Name` or `Id`, case-insensitively, so one value loads an official map
  and a workshop map alike.
- `workshopId` matches the item ID itself, so a bare `3070596702` and a prefixed
  `ws:3070596702` find the same entry whichever form the config uses. It is only needed
  when you hold the item ID on its own.
- A map the server can load but the config does not list is **not** changeable here:
  it logs an Error and returns. So does calling with both arguments empty.

The pool it resolves against is [`GetConfiguredMapPool()`](#getconfiguredmappool).
Every `Name` and `Id` that member returns is accepted here, including an entry marked
`CanBeVoted: false`, so a consumer running its own map menu can hand a chosen entry straight back.
[`GetVoteableMapDisplayNames()`](#map-voting) and `MapVotingStarted` carry the *live vote* instead,
which is empty outside one.

#### Refusals

It refuses while the state is `MapLoading` or `MapChosen`, logging a Warning. Stacking map
commands across plugins is a known CS2 transition crash.

#### Timing

**The switch is not immediate.** The call enters `MapLoading` and announces the change in chat inline,
then issues the map command about five seconds later. Anything you schedule in between still
runs on the old map, and the refusal above means a second `ChangeMap()` inside
that window is dropped.

#### After a match

Use [`ChangeMapAfterMatch()`](#changemapaftermatch) instead. `CancelMatch()` then
`ChangeMap(...)` works, but the reset re-enters warmup on the finished map and players watch
themselves respawn there for the five seconds before the level goes.

The state is safe either way: a map change out of `Ended` comes up in `Warmup`
rather than carrying `Ended` across, where RTV and `!ready` both work again.

### `ChangeMapAfterMatch()`

```csharp
bool ChangeMapAfterMatch(string mapName, int announceSeconds = 5);
```

The post-match form of [`ChangeMap()`](#changemap), for a consumer driving its own end-of-match flow.
It resolves `mapName` against `maps.jsonc` the same way, refuses the same `MapLoading` /
`MapChosen` states, and enters `MapLoading` and announces the change inline. What differs is
the other end: when `announceSeconds` elapses it resets the match and issues the map command
**in one callback**.

The reset re-execs `warmup.cfg`, which respawns everyone into warmup. Issuing it in the same callback
as the level change puts that exec behind the loading screen.

It returns **false**, changes nothing and logs when `mapName` is empty, names no `maps.jsonc` entry,
or a map change is already in flight. Fall back to [`CancelMatch()`](#cancelmatch) on a false
so the server still lands in `Warmup`.

The new map comes up in `Warmup` with the rosters, captains and ready list cleared.

## Team configuration

| Member | Behaviour |
|--------|-----------|
| `void SetCounterTerroristsTeamName(string name)` | Sets the CT display name |
| `void SetTerroristsTeamName(string name)` | Sets the T display name |
| `void SetCtCaptain(ulong steamId)` | Admin-force CT captain. Bypasses every `VolunteerAsCaptain` guard and overwrites an existing captain. Runs synchronously |
| `void SetTCaptain(ulong steamId)` | Admin-force T captain, same semantics |
| `void SetCtCaptainBySlot(int slot)` | Slot-keyed `SetCtCaptain`, so bots can captain |
| `void SetTCaptainBySlot(int slot)` | Slot-keyed `SetTCaptain` |

### What the captain setters change

Neither setter moves the player onto the team, and neither sets the team display name —
the pick phase does that from the captains' names when it opens. What they do beyond raising
`CaptainRemoved` / `CaptainAssigned` (and `CaptainRemovedBySlot` / `CaptainAssignedBySlot`):

- **They put the captain on a roster, and which roster depends on the state at the time.** In
  `PickingTeam` or `MapChosen` the captain is appended to the **picked** roster for their side;
  in `KnifeRound`, to the **playing** roster. From any other state — `Warmup` included —
  neither list is touched, and `StartTeamPicking()` adds the captain to the picked roster itself
  when the phase opens. The outgoing captain is removed from the same list under the same rule.
- **An unresolvable SteamID is not an error you see.** A SteamID that matches no connected
  player logs an Error and returns, leaving the slot as it was. A player who resolves
  but is no longer valid is replaced by a **randomly drawn captain**, so the slot fills
  with someone you did not choose. Confirm through `CaptainAssigned`, as with every other driver.
- **The `BySlot` pair refuses instead of drawing.** A negative slot, a lookup that throws,
  or a slot holding no valid player logs an Error and returns, so the slot you named is the only one
  that can ever fill. Confirm through `CaptainAssignedBySlot`.
- **Bots need the `BySlot` pair.** Every bot reads SteamID `0`, so `SetCtCaptain(0)` resolves
  to whichever bot enumerates first, and the SteamID events stay silent for the result.
- They set the captain's clan tag and announce the captain in chat.

## Timeout and surrender control

| Member | Behaviour |
|--------|-----------|
| `void StartTimeoutCt()` | Starts a CT timeout |
| `void StartTimeoutT()` | Starts a T timeout |
| `void StopTimeout()` | Stops the active timeout |
| `void SurrenderCt()` | Forces a CT surrender, ending the match |
| `void SurrenderT()` | Forces a T surrender, ending the match |

## Player management

| Member | Behaviour |
|--------|-----------|
| `void ForceAllPlayersToReady()` | Marks every player ready. Only adds players who are not already ready, so against a fully-ready lobby it does nothing |
| `void ForceAllPlayersToUnready()` | Clears every ready mark |
| `void KickNotPlayingPlayers(string? reason = "")` | Kicks every connected human absent from both playing rosters. Bots are skipped — they all read SteamID `0` |
| `void KickNotPickedPlayers(string? reason = "")` | Kicks every connected human absent from both picked rosters. Bots are skipped |
| `void PreventNewPlayersJoining(bool value = false)` | Blocks or allows new joins. Automatically disabled when the match ends |

## Picked rosters

| Member | Behaviour |
|--------|-----------|
| `List<ulong> GetPickedCtPlayers()` | SteamIDs on the CT picked roster |
| `List<ulong> GetPickedTPlayers()` | SteamIDs on the T picked roster |
| `void AddPlayerToPickedCtPlayers(ulong steamId)` | Appends to the CT roster list |
| `void AddPlayerToPickedTPlayers(ulong steamId)` | Appends to the T roster list |
| `void RemovePlayerFromPickedCtPlayers(ulong steamId)` | Removes from the CT roster list |
| `void RemovePlayerFromPickedTPlayers(ulong steamId)` | Removes from the T roster list |

These four mutators are **roster list manipulation only**. They do not move the player onto a team,
advance `currentPickIndex`, raise `PlayerPickedForTeam`, or progress the phase.
[`PickPlayerForTeam`](#pickplayerforteam) is the member that does.

These lists are the draft's working set, and **finalizing team picking empties them**:
the contents are copied to the playing rosters and the picked pair reads empty
for the rest of the match. Read the playing rosters for anything after the draft.

## Playing rosters

| Member | Behaviour |
|--------|-----------|
| `List<ulong> GetPlayingCtPlayers()` | SteamIDs on the active CT roster. **Excludes bots** (SteamID `0`) |
| `List<ulong> GetPlayingTPlayers()` | SteamIDs on the active T roster. **Excludes bots** |
| `IReadOnlyList<int> GetPlayingCtPlayerSlots()` | Slots (`IPlayer.PlayerID`) on the active CT roster, **bots included** |
| `IReadOnlyList<int> GetPlayingTPlayerSlots()` | Slots on the active T roster, **bots included** |
| `void AddPlayerToPlayingCtPlayers(ulong steamId)` | Appends to the active CT roster list |
| `void AddPlayerToPlayingTPlayers(ulong steamId)` | Appends to the active T roster list |
| `void RemovePlayerFromPlayingCtPlayers(ulong steamId)` | Removes from the active CT roster list |
| `void RemovePlayerFromPlayingTPlayers(ulong steamId)` | Removes from the active T roster list |

Roster list manipulation only, with the same limits as the picked rosters above.

**Count with the slot pair, move with the SteamID pair.** The slot getters are the only reads
that see a bot, so a balance check built on the SteamID getters reports a split that is
not there in any lobby holding one. The mutators have no slot-keyed form, so only a human can
actually be moved between rosters.

This is the pair an external matchmaker seeds before calling [`StartMatch()`](#startmatch),
which is what actually moves players onto their sides. See
[Controlling Match Flow](Controlling-Match-Flow#seed-a-roster-and-start-a-match-directly).
Each add resolves the SteamID against the live player list, logs an Error and drops the player
if that fails, and performs no duplicate check.

## Punishment queue

| Member | Behaviour |
|--------|-----------|
| `List<ulong> GetPlayersWaitingForPunishment(ulong steamId)` | The whole punishment queue. **The `steamId` argument is ignored** — the return value does not depend on it |
| `void AddPlayerToWaitingForPunishmentList(ulong steamId)` | Queues a player for punishment. Logs a Warning and no-ops if already queued |
| `void RemovePlayerFromWaitingForPunishmentList(ulong steamId)` | Dequeues a player. Logs a Warning and no-ops if not queued |

The queue holds players who disconnected during a match and are awaiting the configured
[leave punishment](Configuration).

---

## Member index

Every name links to the section that documents it. The 145 rows below are every member
`IMixScrims` declares — 32 events and 112 methods — plus the inherited
`IDisposable.Dispose()`.

| Group | Members |
|----------|------------------|
| **Lifecycle events** (29) | [`MatchStateChanged`](#lifecycle-events), [`PluginStateChanged`](#lifecycle-events), [`PlayerReadyChanged`](#lifecycle-events), [`CaptainAssigned`](#lifecycle-events), [`CaptainRemoved`](#lifecycle-events), [`CaptainAssignedBySlot`](#lifecycle-events), [`CaptainRemovedBySlot`](#lifecycle-events), [`TeamPickingStarted`](#lifecycle-events), [`PlayerPickedForTeam`](#lifecycle-events), [`MapVotingStarted`](#lifecycle-events), [`MapVoteCast`](#lifecycle-events), [`MapVotingEnded`](#lifecycle-events), [`KnifeRoundStarted`](#lifecycle-events), [`KnifeRoundWon`](#lifecycle-events), [`PickingStartingSideStarted`](#lifecycle-events), [`StartingSideChosen`](#lifecycle-events), [`TimeoutStarted`](#lifecycle-events), [`TimeoutTick`](#lifecycle-events), [`TimeoutEnded`](#lifecycle-events), [`TimeoutVoteStarted`](#lifecycle-events), [`TimeoutVoteCast`](#lifecycle-events), [`TimeoutVoteResult`](#lifecycle-events), [`SurrenderVoteStarted`](#lifecycle-events), [`SurrenderVoteCast`](#lifecycle-events), [`SurrenderVoteResult`](#lifecycle-events), [`VoteKickStarted`](#lifecycle-events), [`VoteKickCast`](#lifecycle-events), [`VoteKickResult`](#lifecycle-events), [`MatchEnded`](#lifecycle-events) |
| **Menu request events** (3) | [`CaptainMenuRequested`](#menu-request-events), [`VolunteerCaptainMenuRequested`](#menu-request-events), [`MapVoteMenuRequested`](#menu-request-events) |
| **Match flow drivers** (7 methods) | [`CastMapVote()`](#castmapvote), [`CastTimeoutVote()`](#casttimeoutvote--castsurrendervote), [`CastSurrenderVote()`](#casttimeoutvote--castsurrendervote), [`CastVoteKickVote()`](#castvotekickvote), [`PickPlayerForTeam()`](#pickplayerforteam), [`PickPlayerForTeamBySlot()`](#pickplayerforteambyslot), [`ChooseStartingSide()`](#choosestartingside) |
| **Captain setters** (5) | [`VolunteerAsCaptain()`](#volunteerascaptain), [`SetCtCaptain()`](#what-the-captain-setters-change), [`SetTCaptain()`](#what-the-captain-setters-change), [`SetCtCaptainBySlot()`](#what-the-captain-setters-change), [`SetTCaptainBySlot()`](#what-the-captain-setters-change) |
| **Snapshot queries** (36) | [`GetReadyPlayers()`](#ready-system), [`GetEffectiveReadyCount()`](#ready-system), [`IsPlayerReady()`](#ready-system), [`GetMinimumReadyPlayers()`](#ready-system), [`GetPlayersRequiredToStart()`](#ready-system), [`GetRequireAllConnectedPlayersToBeReady()`](#ready-system), [`GetCtCaptain()`](#captains-and-team-names), [`GetTCaptain()`](#captains-and-team-names), [`GetCtCaptainSlot()`](#captains-and-team-names), [`GetTCaptainSlot()`](#captains-and-team-names), [`GetStartingSidePicker()`](#captains-and-team-names), [`GetCtTeamName()`](#captains-and-team-names), [`GetTTeamName()`](#captains-and-team-names), [`GetMatchScore()`](#match-score), [`GetMapVoteTallies()`](#map-voting), [`GetVoteableMapDisplayNames()`](#map-voting), [`GetMapVoteSecondsRemaining()`](#map-voting), [`GetPlayerMapVote()`](#map-voting), [`IsDeferredMapVoteRunning()`](#isdeferredmapvoterunning), [`GetActivePickingTeam()`](#picking-phase), [`IsTeamPickingFinalized()`](#picking-phase), [`GetUnpickedPlayers()`](#picking-phase), [`GetUnpickedPlayerSlots()`](#picking-phase), [`GetCurrentPickIndex()`](#picking-phase), [`GetActiveTimeoutRemainingSeconds()`](#timeout), [`GetActiveTimeoutTeam()`](#timeout), [`GetRemainingTimeoutsCt()`](#timeout), [`GetRemainingTimeoutsT()`](#timeout), [`GetVoteKickTargetCt()`](#vote-kick), [`GetVoteKickTargetT()`](#vote-kick), [`GetVoteKickTallyCt()`](#vote-kick), [`GetVoteKickTallyT()`](#vote-kick), [`GetVoteKickTargetServerWide()`](#vote-kick), [`GetVoteKickTallyServerWide()`](#vote-kick), [`GetActiveSurrenderVoteTeam()`](#surrender-vote), [`GetSurrenderVoteTally()`](#surrender-vote) |
| **Localization** (1) | [`GetLocalizedString()`](#localization-pass-through) |
| **Suppression and mode switches** (8) | [`SetBuiltInMenusSuppressed()`](#presentation-suppression), [`SetBuiltInCenterHtmlSuppressed()`](#presentation-suppression), [`AreBuiltInMenusSuppressed()`](#presentation-suppression), [`IsBuiltInCenterHtmlSuppressed()`](#presentation-suppression), [`SetFaceitLikeDamageControlSuppressed()`](#damage-control-suppression), [`IsFaceitLikeDamageControlSuppressed()`](#damage-control-suppression), [`SetServerWideVoteKick()`](#server-wide-vote-kick), [`IsServerWideVoteKick()`](#server-wide-vote-kick) |
| **Progression overrides** (4) | [`SetPhaseProgressionHeld()`](#setphaseprogressionheld--isphaseprogressionheld), [`IsPhaseProgressionHeld()`](#setphaseprogressionheld--isphaseprogressionheld), [`SetNextPickingTeam()`](#setnextpickingteam--getnextpickingteam), [`GetNextPickingTeam()`](#setnextpickingteam--getnextpickingteam) |
| **Config getters** (8) | [`GetCaptainsEnabled()`](#config-value-getters), [`GetSkipTeamPickingEnabled()`](#config-value-getters), [`GetSkipMapVotingEnabled()`](#config-value-getters), [`GetAllowVolunteerCaptainsEnabled()`](#config-value-getters), [`GetTimeoutDurationSeconds()`](#config-value-getters), [`GetTotalTimeoutsPerTeam()`](#config-value-getters), [`GetDefaultVoteTimeSeconds()`](#config-value-getters), [`GetConfiguredMapPool()`](#getconfiguredmappool) |
| **State management** (4) | [`GetCurrentMatchState()`](#match-state-and-plugin-state), [`SetMatchState()`](#match-state-and-plugin-state), [`GetCurrentPluginState()`](#match-state-and-plugin-state), [`SetPluginState()`](#match-state-and-plugin-state) |
| **Phase transitions** (10) | [`StartWarmup()`](#startwarmup), [`StartMapVoting()`](#startmapvoting), [`StartDeferredMapVote()`](#startdeferredmapvote), [`EndDeferredMapVote()`](#enddeferredmapvote), [`StartTeamPicking()`](#startteampicking), [`StartKnifeRound()`](#startkniferound), [`StartMatch()`](#startmatch), [`CancelMatch()`](#cancelmatch), [`ChangeMap()`](#changemap), [`ChangeMapAfterMatch()`](#changemapaftermatch) |
| **Team configuration** (2) | [`SetCounterTerroristsTeamName()`](#team-configuration), [`SetTerroristsTeamName()`](#team-configuration) |
| **Timeout & surrender** (5) | [`StartTimeoutCt()`](#timeout-and-surrender-control), [`StartTimeoutT()`](#timeout-and-surrender-control), [`StopTimeout()`](#timeout-and-surrender-control), [`SurrenderCt()`](#timeout-and-surrender-control), [`SurrenderT()`](#timeout-and-surrender-control) |
| **Player management** (5) | [`ForceAllPlayersToReady()`](#player-management), [`ForceAllPlayersToUnready()`](#player-management), [`KickNotPlayingPlayers()`](#player-management), [`KickNotPickedPlayers()`](#player-management), [`PreventNewPlayersJoining()`](#player-management) |
| **Picked rosters** (6) | [`GetPickedCtPlayers()`](#picked-rosters), [`GetPickedTPlayers()`](#picked-rosters), [`AddPlayerToPickedCtPlayers()`](#picked-rosters), [`AddPlayerToPickedTPlayers()`](#picked-rosters), [`RemovePlayerFromPickedCtPlayers()`](#picked-rosters), [`RemovePlayerFromPickedTPlayers()`](#picked-rosters) |
| **Playing rosters** (8) | [`GetPlayingCtPlayers()`](#playing-rosters), [`GetPlayingTPlayers()`](#playing-rosters), [`GetPlayingCtPlayerSlots()`](#playing-rosters), [`GetPlayingTPlayerSlots()`](#playing-rosters), [`AddPlayerToPlayingCtPlayers()`](#playing-rosters), [`AddPlayerToPlayingTPlayers()`](#playing-rosters), [`RemovePlayerFromPlayingCtPlayers()`](#playing-rosters), [`RemovePlayerFromPlayingTPlayers()`](#playing-rosters) |
| **Punishment queue** (3) | [`GetPlayersWaitingForPunishment()`](#punishment-queue), [`AddPlayerToWaitingForPunishmentList()`](#punishment-queue), [`RemovePlayerFromWaitingForPunishmentList()`](#punishment-queue) |
| **Inherited from `IDisposable`** (1) | [`Dispose()`](#shared-interface) |

---

See also: [API Integration](API-Integration) · [Controlling Match Flow](Controlling-Match-Flow)
· [Events](Events) · [Replacing the Built-in UI](Replacing-The-Built-In-UI) ·
[Match Flow](Match-Flow) · [Configuration](Configuration)
