MixScrims exposes a set of C# events on `IMixScrims` so consumer plugins can react to state changes without polling. This page is the reference for every event; see [API Reference](API-Reference) for the rest of the member surface and [API Integration](API-Integration) for how it fits together.

## Overview

- All events fire on the **main game thread** as a synchronous side-effect of the state mutation that triggered them.
- Every event has a **matching snapshot query** on `IMixScrims` so consumers that hot-reload after an event fired can catch up without waiting for the next fire. See [API Reference — Snapshot queries](API-Reference#snapshot-queries). The two [menu request](#menu-requests) events are the exception — they are transient requests, not state, so there is nothing to snapshot.
- Unhandled exceptions inside a subscriber are **caught and logged** — a bad handler cannot crash MixScrims — but repeatedly-throwing handlers will show up in the plugin log as warnings.
- Payloads are plain `Action<...>` delegates. When the natural payload has more than three fields, a dedicated record is used instead. Currently only `VoteKickCast` uses a record (`VoteKickCastEventArgs`).
- MixScrims does **not** unsubscribe your handlers on plugin unload. Subscribe once in `UseSharedInterface` / `OnSharedInterfaceInjected` and unsubscribe explicitly in your `Unload`.

---

## Quick-start subscribe example

Acquire `_mixScrims` first — see [Controlling Match Flow](Controlling-Match-Flow#reference-the-contract-acquire-it-safely), which is the only safe way to do it. Then subscribe:

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared.Players;

public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;

    private void SubscribeMixScrimsEvents()
    {
        if (_mixScrims == null) return;

        _mixScrims.MatchStateChanged += OnMatchStateChanged;
        _mixScrims.PlayerReadyChanged += OnPlayerReadyChanged;
        _mixScrims.MatchEnded += OnMatchEnded;
    }

    public override void Unload()
    {
        if (_mixScrims != null)
        {
            _mixScrims.MatchStateChanged -= OnMatchStateChanged;
            _mixScrims.PlayerReadyChanged -= OnPlayerReadyChanged;
            _mixScrims.MatchEnded -= OnMatchEnded;
        }
    }

    private void OnMatchStateChanged(MatchState oldState, MatchState newState)
        => Logger.LogInformation("State: {Old} -> {New}", oldState, newState);

    private void OnPlayerReadyChanged(ulong steamId, bool isReady)
        => Logger.LogInformation("{SteamId} ready={IsReady}", steamId, isReady);

    private void OnMatchEnded(Team winningTeam, int ctScore, int tScore)
        => Logger.LogInformation("Match ended: winner={Winner} {Ct}:{T}", winningTeam, ctScore, tScore);
}
```

---

## Lifecycle events

### `MatchStateChanged`

```csharp
event Action<MatchState, MatchState>? MatchStateChanged;
```

Fires when the match state transitions between two distinct `MatchState` values via the internal `SetMatchState` chokepoint. Not fired on no-op transitions.

**Snapshot pair:** `GetCurrentMatchState()`

### `PluginStateChanged`

```csharp
event Action<PluginState, PluginState>? PluginStateChanged;
```

Fires when the plugin operational mode changes between `Production` and `Staging`. Not fired on no-op transitions.

**Snapshot pair:** `GetCurrentPluginState()`

---

## Ready system

### `PlayerReadyChanged`

```csharp
event Action<ulong /* steamId */, bool /* isReady */>? PlayerReadyChanged;
```

Fires when a player's ready status changes during `Warmup` or `MapChosen`. Bots in TestMode are treated as implicitly ready and never fire this event. Fires once per player during `!forceready` / `!forceunready`.

**Snapshot pair:** `GetReadyPlayers()`, `IsPlayerReady(steamId)`

For a ready *counter*, use `GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()` instead — bots are never in `GetReadyPlayers()`. See [Ready system](API-Reference#ready-system).

---

## Captains

### `CaptainAssigned` / `CaptainRemoved`

```csharp
event Action<Team, ulong /* newCaptainSteamId */>? CaptainAssigned;
event Action<Team, ulong /* oldCaptainSteamId */>? CaptainRemoved;
```

Fires whenever a captain slot is filled or vacated. If a captain is replaced, `CaptainRemoved` fires FIRST for the outgoing player, then `CaptainAssigned` fires for the incoming one. No-op assignments (same SteamID on the same team) don't refire either event.

> **Neither fires for a bot captain.** Both are gated on a non-zero SteamID and every bot reads `0`, so a bot filling or vacating a slot is completely silent here. Use the slot-keyed pair below.

**Snapshot pair:** `GetCtCaptain()`, `GetTCaptain()`

### `CaptainAssignedBySlot` / `CaptainRemovedBySlot`

```csharp
event Action<Team, int /* newCaptainSlot */>? CaptainAssignedBySlot;
event Action<Team, int /* oldCaptainSlot */>? CaptainRemovedBySlot;
```

Slot-keyed companions carrying `IPlayer.PlayerID`, which identifies bots and humans alike. Same ordering rule: on a replacement, `CaptainRemovedBySlot` fires before `CaptainAssignedBySlot`. A re-assignment that lands on the same slot refires neither.

These fire for **every** captain change, humans included, so a consumer that needs bot captains should subscribe to this pair **instead of** the SteamID one rather than alongside it — taking both delivers a human captain twice.

**Snapshot pair:** `GetCtCaptainSlot()`, `GetTCaptainSlot()`

---

## Team picking

### `TeamPickingStarted`

```csharp
event Action<Team /* startingTeam */>? TeamPickingStarted;
```

Fires once at the start of the `PickingTeam` phase, after the coin toss picks which captain goes first.

It fires at phase entry, which is **about three seconds before the built-in pick menu opens** — that menu waits for the round the phase restarts into, so captains pick after respawning. A replacement UI opening on this event therefore appears during the restart. Open it from the `round_start` that follows if you want the same timing.

**Snapshot pair:** `GetActivePickingTeam()`

### `PlayerPickedForTeam`

```csharp
event Action<Team, ulong /* pickedSteamId */, int /* pickIndex */>? PlayerPickedForTeam;
```

Fires whenever a player is added to a picked-team roster. `pickIndex` is the 1-based sequence within the whole picking phase; captains' implicit self-picks occupy indices 1 and 2.

> **`pickedSteamId` is `0` when the pick was a bot.** Bots share SteamID 0 and cannot be identified through it. Treat this event as a *"the pool changed, re-read it"* trigger rather than an identity carrier — resolve who is still pickable through `GetUnpickedPlayerSlots()`, which is slot-keyed and includes bots. The roster is already updated by the time this fires.

**Snapshot pair:** `GetPickedCtPlayers()`, `GetPickedTPlayers()`, `GetCurrentPickIndex()`, `GetUnpickedPlayers()`, `GetUnpickedPlayerSlots()`

---

## Map voting

### `MapVotingStarted`

```csharp
event Action<IReadOnlyList<string> /* mapDisplayNames */, int /* deadlineSeconds */>? MapVotingStarted;
```

Fires once when a map vote opens, in either mode. `mapDisplayNames` are in menu order; `deadlineSeconds` mirrors `DefaultVoteTimeSeconds`, or the length passed to [`StartDeferredMapVote()`](API-Reference#startdeferredmapvote).

**Snapshot pair:** `GetVoteableMapDisplayNames()`, `GetMapVoteSecondsRemaining()`

> **A deferred vote raises this without any `MatchStateChanged`**, because it takes no state. A consumer that only opens its vote UI on entering `MatchState.MapVoting` will miss it entirely — key the UI off this event, and off [`IsDeferredMapVoteRunning()`](API-Reference#map-voting) when hydrating mid-vote.

### `MapVoteCast`

```csharp
event Action<ulong /* voterSteamId */, string /* mapDisplayName */, string? /* previousMapDisplayName */>? MapVoteCast;
```

Fires whenever a player casts (or changes) a map vote. `previousMapDisplayName` is null on first vote, populated on `!revote` / menu re-pick.

**Snapshot pair:** `GetMapVoteTallies()`, `GetPlayerMapVote(steamId)`

### `MapVotingEnded`

```csharp
event Action<string /* winningMapDisplayName */, int /* winningVoteCount */>? MapVotingEnded;
```

Fires once when the map vote closes. `winningVoteCount` is 0 when the winner was picked at random due to zero votes.

> **This fires only when a vote actually picks a map.** Every other way out of the phase — auto-reset on leave, `!mix_reset`, an admin `!map`, no maps configured — raises nothing, so a consumer that tears its vote UI down only here strands it for the rest of the map. Tear down on `MatchStateChanged` leaving `MatchState.MapVoting` as well. The winning path changes state to `MapChosen` *before* it raises this event, so defer that teardown briefly or it will kill the results display.

> **For a [deferred vote](API-Reference#startdeferredmapvote) this is the only signal**, and it is raised with the state untouched — no `MapChosen`, no map load. It fires at the deadline, or **inline** from [`EndDeferredMapVote()`](API-Reference#enddeferredmapvote) when the vote is closed early, so a handler that parks the winner has already run by the time that call returns. It is raised exactly once either way.

---

## Knife round + side selection

### `KnifeRoundStarted`

```csharp
event Action? KnifeRoundStarted;
```

Fires once when the plugin transitions into `MatchState.KnifeRound`.

Out of [`StartKnifeRound()`](API-Reference#startkniferound) that is at the *top* of the call, roughly two seconds before the round actually restarts and players spawn into it. Treat it as "a knife round is being set up", and hang anything that needs live players off a CS2 round event instead.

### `KnifeRoundWon`

```csharp
event Action<Team /* winningTeam */>? KnifeRoundWon;
```

Fires when the knife round is decided. A knife round that ends on the clock, or in a draw, still raises it — with a winner MixScrims picked at random.

**Not raised at all while [phase progression is held](API-Reference#setphaseprogressionheld--isphaseprogressionheld)**, along with `PickingStartingSideStarted` and `StartingSideChosen`: the consumer owns the knife result in that mode, and MixScrims resolves nothing.

### `PickingStartingSideStarted`

```csharp
event Action<ulong /* winningCaptainSteamId */>? PickingStartingSideStarted;
```

**Snapshot pair:** `GetStartingSidePicker()`. Prefer driving the prompt from both — this event fires once and is skipped outright when the captain's player ref is stale, so an event-only consumer can miss the phase permanently. See [`ChooseStartingSide`](API-Reference#choosestartingside).

Fires when the winning captain's side-selection menu opens. **Does not fire** when `DisableCaptains` is true — subscribe to `StartingSideChosen` instead in that mode.

### `StartingSideChosen`

```csharp
event Action<Team /* keepSide */>? StartingSideChosen;
```

Fires when the winning team's post-swap side is decided. `keepSide` is the side the winning team plays for the rest of the match.

- **Captain path:** fires from `StayStartingSides` / `SwitchStartingSides` based on the captain's choice.
- **Team-vote path (`DisableCaptains`):** fires from the same helper based on the winning team's majority vote.

**Snapshot pair:** `GetMatchScore()` (reflects side assignment via `CTScoreTotal` / `TerroristScoreTotal` once rounds have played)

---

## Timeout

### `TimeoutStarted`

```csharp
event Action<Team, int /* durationSeconds */>? TimeoutStarted;
```

Fires when a timeout actually goes live. Queued timeouts fire this event when they eventually run, not when they get queued.

**Snapshot pair:** `GetActiveTimeoutTeam()`, `GetActiveTimeoutRemainingSeconds()`

### `TimeoutTick`

```csharp
event Action<int /* remainingSeconds */>? TimeoutTick;
```

Fires once per second while a timeout is active, counting down from the timeout duration to 1. Does NOT fire at 0 — `TimeoutEnded` handles the transition.

### `TimeoutEnded`

```csharp
event Action<Team /* endedTeam */>? TimeoutEnded;
```

Fires when the active timeout ends. Fires regardless of whether the plugin proceeds directly to another queued timeout or resumes the match.

### `TimeoutVoteStarted` / `TimeoutVoteCast` / `TimeoutVoteResult`

```csharp
event Action<Team>? TimeoutVoteStarted;
event Action<ulong /* voterSteamId */, bool /* voteYes */, Team>? TimeoutVoteCast;
event Action<Team, bool /* passed */>? TimeoutVoteResult;
```

Fires around the timeout-vote menu flow. The caller's implicit YES vote is fired through `TimeoutVoteCast` immediately after `TimeoutVoteStarted` — you never have to reconstruct the initial `1` yes from the started event.

**Snapshot pairs:** `GetRemainingTimeoutsCt()`, `GetRemainingTimeoutsT()`, plus `GetCurrentMatchState() == MatchState.Timeout`

---

## Surrender

### `SurrenderVoteStarted` / `SurrenderVoteCast` / `SurrenderVoteResult`

```csharp
event Action<Team>? SurrenderVoteStarted;
event Action<ulong /* voterSteamId */, bool /* voteYes */, Team>? SurrenderVoteCast;
event Action<Team, bool /* passed */>? SurrenderVoteResult;
```

Same shape as the timeout vote family. The caller's implicit YES fires through `SurrenderVoteCast` immediately after `SurrenderVoteStarted`. On a passing vote, the plugin proceeds through its normal reset flow; no separate "surrendered" event is fired.

A disconnect can resolve the vote on its own: the electorate is re-sized against the remaining team, so the last outstanding voter leaving fires `SurrenderVoteResult` there and then rather than at timer expiry. The same holds for `TimeoutVoteResult`.

**Snapshot pair:** `GetActiveSurrenderVoteTeam()`, `GetSurrenderVoteTally()`

---

## Vote kick

### `VoteKickStarted`

```csharp
event Action<Team, ulong /* targetSteamId */, ulong /* initiatorSteamId */>? VoteKickStarted;
```

Fires when a vote kick opens. Fires only once even when both CT and T can run a vote simultaneously (each side gets its own event). A server-wide vote kick carries `Team.None`; see [API Reference](API-Reference#server-wide-vote-kick).

### `VoteKickCast`

```csharp
event Action<VoteKickCastEventArgs>? VoteKickCast;
```

Fires whenever a vote is cast. Payload record:

```csharp
public sealed record VoteKickCastEventArgs(
    Team Team,
    ulong VoterSteamId,
    bool VoteYes,
    int CurrentYesCount,
    int CurrentTotalCast,
    int EligibleVotes);
```

The running tally in the payload lets consumers render a progress bar without a separate snapshot read. `EligibleVotes` is the bar to reach, so in a server-wide vote it is the ratio threshold rather than the size of the electorate.

### `VoteKickResult`

```csharp
event Action<Team, bool /* passed */>? VoteKickResult;
```

Fires when a vote kick resolves. A passing vote is followed by the target player getting kicked. Also fires with `passed: false` when the target disconnects mid-vote — there is nothing left to kick — and with `passed: true` when a disconnect leaves the remaining eligible voters already unanimous. In a server-wide vote a disconnect re-sizes the electorate and so re-derives the threshold, which can resolve the vote either way.

**Snapshot pair:** `GetVoteKickTargetCt()`, `GetVoteKickTargetT()`, `GetVoteKickTallyCt()`, `GetVoteKickTallyT()`, `GetVoteKickTargetServerWide()`, `GetVoteKickTallyServerWide()`

---

## Match end

### `MatchEnded`

```csharp
event Action<Team /* winningTeam */, int /* ctScore */, int /* tScore */>? MatchEnded;
```

Fires once when the competitive match ends via CS2's `EventCsWinPanelMatch`. Scores are read from `Core.Game.MatchData.CTScoreTotal` and `TerroristScoreTotal`; winner is derived from the higher score. A draw (equal scores) yields `Team.None` and CT-first score ordering.

`MatchState.Ended` is set just before this fires, so `MatchStateChanged(Match, Ended)` arrives first and either can serve as the clinch signal. It fires whether or not [phase progression is held](API-Reference#setphaseprogressionheld--isphaseprogressionheld); what the hold suppresses is the reset ten seconds later.

**Snapshot pair:** `GetMatchScore()`

---

## Menu requests

MixScrims owns the `!captain` and `!volunteer_captain` chat commands — argument parsing plus the `managemix` permission gate on `!captain`. A consumer plugin cannot re-register those names without a command collision, so instead MixScrims **announces the request** and steps aside.

**Both events are inert unless built-in menus are suppressed.** With suppression off, MixScrims handles the command itself exactly as it always has and neither event fires. Turn suppression on via `SetBuiltInMenusSuppressed(true)` or the `SuppressBuiltInMenus` config flag — see [API Reference — Presentation suppression](API-Reference#presentation-suppression).

Unlike every other event on this page, these are **transient requests rather than state changes**, so they have no snapshot pair. If your plugin loads after a request fired, the player simply retypes the command.

### `CaptainMenuRequested`

```csharp
event Action<ulong /* adminSteamId */, Team? /* side */>? CaptainMenuRequested;
```

Fires when an admin runs `!captain` and **all** of the following hold:

1. The sender is a live player (not console).
2. `DisableCaptains` is `false`.
3. Match state is `Warmup`, `MapLoading` or `MapChosen`.
4. The `managemix` permission check passed (enforced by the command registration).
5. If an argument was supplied it parsed as `t` or `ct`.
6. At least one eligible (non-captain) player is on the server.
7. `SuppressBuiltInMenus` is on.

`side` is the parsed team for `!captain ct` / `!captain t`, or `null` for the **bare** `!captain` form (which is only accepted while suppression is on — see [Commands](Commands)). A `null` side means your picker should ask for the team as well as the player.

**Terminate the flow at** `SetCtCaptain(steamId)` / `SetTCaptain(steamId)` — the admin-force setters, which is the right semantic here because `!captain` is an admin override.

```csharp
private void OnCaptainMenuRequested(ulong adminSteamId, Team? side)
{
    var admin = Core.PlayerManager.GetAllValidPlayers()
        .FirstOrDefault(p => p.SteamID == adminSteamId);
    if (admin == null) return;

    // side == null -> ask for the team first, then the player.
    ShowMyCaptainPicker(admin, side);
}

// ...later, when the admin clicks a name in your menu:
// _mixScrims.SetCtCaptain(chosenSteamId);
```

### `VolunteerCaptainMenuRequested`

```csharp
event Action<ulong /* playerSteamId */, Team? /* side */>? VolunteerCaptainMenuRequested;
```

Fires when a player runs `!volunteer_captain` and the sender is valid, `DisableCaptains` is `false`, the match state is `Warmup` / `MapLoading` / `MapChosen`, any supplied argument parsed, and `SuppressBuiltInMenus` is on. `side` follows the same rule as above.

**Terminate the flow at** [`VolunteerAsCaptain(steamId, team)`](API-Reference#volunteerascaptain), *not* `SetCtCaptain` / `SetTCaptain` — the volunteer driver runs the `AllowVolunteerCaptains` check, the slot-already-taken check, and the already-a-captain check, and messages the player in MixScrims' own localized strings when one fails. The force setters skip all of that.

When `side` is non-null your handler can forward immediately, reproducing the unsuppressed behaviour in one line:

```csharp
private void OnVolunteerCaptainMenuRequested(ulong steamId, Team? side)
{
    if (side is { } team)
    {
        _mixScrims!.VolunteerAsCaptain(steamId, team);
        return;
    }

    ShowMySideChooser(steamId); // -> VolunteerAsCaptain(steamId, chosenTeam)
}
```

### `MapVoteMenuRequested`

```csharp
event Action<ulong /* playerSteamId */>? MapVoteMenuRequested;
```

Fires when a player runs `!revote`, the sender is valid, the match state is `MapVoting`, and `SuppressBuiltInMenus` is on.

Without a handler `!revote` is a **silent no-op** under suppression — the built-in vote menu is gated off and nothing replaces it. If your consumer closes each player's vote menu once they cast (recommended, so a tally HUD sharing the anchor can show), this event is the only way back in.

**Terminate the flow at** [`CastMapVote(steamId, mapDisplayName)`](API-Reference#castmapvote). MixScrims records the previous pick and raises `MapVoteCast` with it, so re-votes move the tally correctly.

```csharp
private void OnMapVoteMenuRequested(ulong steamId)
{
    // NextTick: the command is still on the stack when this fires.
    Core.Scheduler.NextTick(() => OpenMapVoteMenu(steamId));
}
```

This is the one open path that can arrive **without** a preceding `MapVotingStarted` — a consumer that attached mid-vote has no map list cached. Re-read it from `GetVoteableMapDisplayNames()` (which returns the maps currently up for vote, not the full map pool) instead of no-opping on an empty cache.

---

## Payload record

Only one event uses a dedicated payload record — the rest stay on plain `Action<...>` delegates.

```csharp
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

**Related Pages:**

- [API Reference](API-Reference) — snapshot queries, match flow drivers, presentation suppression, every other member
- [API Integration](API-Integration) — why the surface is shaped this way
- [Controlling Match Flow](Controlling-Match-Flow) — driving votes, picks and sides from a consumer plugin
- [Replacing the Built-in UI](Replacing-The-Built-In-UI) — rendering the prompts yourself once the built-in menus are suppressed
- [Commands](Commands) — the chat commands behind the menu request events
- [Match Flow](Match-Flow) — the state machine that emits these events
