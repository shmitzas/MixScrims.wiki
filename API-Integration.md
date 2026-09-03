MixScrims provides a comprehensive API for other Swiftly plugins to integrate with and control match functionality. The API allows external plugins to monitor match states, manage teams, control match flow, and interact with the player system.

**Contract version:** `MixScrims.Contract` **v2.6.0** (plugin **v1.17.0+**).

The v2.6.0 addition is:

- **`GetStartingSidePicker()`** — snapshot pair for `PickingStartingSideStarted`, so the side prompt survives a missed event. See [Captains + team names](#captains--team-names).

The v2.5.0 addition is:

- **`GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()`** — the bot-aware numerator/denominator pair behind MixScrims' own ready announcement. See [Ready system](#ready-system).

The v2.4.0 addition is:

- **`MapVoteMenuRequested`** — raised by `!revote` while menus are suppressed, so a consumer-owned ballot can be reopened. Without it `!revote` is a silent no-op under suppression. See [Events](Events).

The v2.3.0 addition is:

- **Slot-keyed pick surface** — `GetUnpickedPlayerSlots()` / `PickPlayerForTeamBySlot()`. Bots have SteamID `0`, so they are invisible to the SteamID-keyed pick methods even though MixScrims' own pick menu lists them. Required for `TestMode` lobbies. See [Picking bots](#picking-bots-slot-keyed-surface).

The v2.2.0 addition is:

- **`ChooseStartingSide`** — drive the post-knife-round side pick from your own UI. Works for both the captain-decides and `DisableCaptains` team-vote modes. See [ChooseStartingSide](#choosestartingside).

The v2.1.0 additions are:

- **Match flow drivers** — cast votes and drive team picking from your own UI, which is what makes menu suppression usable. Documented below in [Match Flow Drivers](#match-flow-drivers).
- **Menu request events** — `CaptainMenuRequested` / `VolunteerCaptainMenuRequested`, so a consumer can own the `!captain` / `!volunteer_captain` UX without fighting command registration. See [Events](Events).

The v2.0.0 additions are:

- **Events** — react to state changes without polling. See [Events](Events) for the full reference.
- **Snapshot queries** — read the same state a consumer would otherwise miss between events. Documented below in [Snapshot Queries](#snapshot-queries).
- **Built-in presentation suppression** — replace MixScrims' in-game menus / center-HTML with your own UI. Documented below in [Presentation Suppression](#presentation-suppression).
- **Config value getters** — read the currently-effective config for mode-aware rendering.

Every method on the v1.x surface is preserved verbatim — v2.0.0, v2.1.0 and v2.2.0 are **backward-compatible additive releases**. The shared interface key stays `"MixScrims.API"`, so existing consumers keep working with zero code change.

**Key Capabilities:**
- Monitor and control match states and flow
- Manage team composition and captains
- Control timeouts and surrenders  
- Handle player assignments and punishment queues
- Integrate custom matchmaking or tournament systems
- **New in v2.0.0** — subscribe to lifecycle events, read snapshot queries, and suppress the built-in UI
- **New in v2.1.0** — feed votes and team picks back in from your own menus

---

## Setup

**1. Reference the contract DLL in your plugin:**
```
csgo/addons/swiftlys2/plugins/MixScrims/resources/exports/MixScrims.Contract.dll
```

**2. Get the API instance:**
```csharp
using MixScrims.Contract;

public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    
    public MyPlugin(ISwiftlyCore core) : base(core)
    {
    }
    
    public override void UseSharedInterface(IInterfaceManager interfaceManager)
    {
        if (interfaceManager.HasSharedInterface("MixScrims.API"))
        {
            try
            {
                _mixScrims = interfaceManager.GetSharedInterface<IMixScrims>("MixScrims.API");
            }
            catch (Exception ex)
            {
                Logger.LogError($"Failed to get MixScrims API: {ex.Message}");
            }
        }
    }
    
    public override void Unload()
    {
        // API implements IDisposable - managed by Swiftly
        _mixScrims = null;
    }
}
```

**Note:** The API interface implements `IDisposable`, but disposal is automatically managed by the Swiftly framework. You only need to set your reference to null when your plugin unloads.

---

## Available Methods

### State Management

#### Get Current Match State
```csharp
MatchState currentState = _mixScrims.GetCurrentMatchState();
```

Returns the current match state:

| State | Description |
|-------|-------------|
| `Warmup` | Players readying up |
| `MapVoting` | Voting for map |
| `MapLoading` | Map is loading |
| `MapChosen` | Map loaded, players readying |
| `PickingTeam` | Captains picking teams |
| `KnifeRound` | Knife round active |
| `PickingStartingSide` | Choosing sides after knife |
| `Match` | Competitive match in progress |
| `Timeout` | Team timeout active |
| `Ended` | Match finished |
| `Reset` | Match resetting |

#### Set Match State
```csharp
_mixScrims.SetMatchState(MatchState.Warmup);
```

Manually sets the match to a specific state. Use with caution as this bypasses normal state transition logic.

#### Get Current Plugin State
```csharp
PluginState pluginState = _mixScrims.GetCurrentPluginState();
```

Returns the plugin mode:

| State | Description | Config |
|-------|-------------|--------|
| `Production` | Normal mode | `TestMode: false` |
| `Staging` | Test mode with bots | `TestMode: true` |

#### Set Plugin State
```csharp
_mixScrims.SetPluginState(PluginState.Production);
```

Changes the plugin operational mode between Production and Staging.

---

### Team Configuration

#### Set Team Names
```csharp
_mixScrims.SetCounterTerroristsTeamName("Team Alpha");
_mixScrims.SetTerroristsTeamName("Team Bravo");
```

Sets custom display names for CT and T teams. Useful for tournaments or custom team identifiers.

#### Set Team Captains
```csharp
_mixScrims.SetCtCaptain(76561198012345678);
_mixScrims.SetTCaptain(76561198087654321);
```

Assigns specific players as team captains using their Steam ID64.

---

### Match Flow Control

#### Start Warmup
```csharp
_mixScrims.StartWarmup();
```

Initiates the warmup state where players ready up before match start.

#### Start Map Voting
```csharp
_mixScrims.StartMapVoting();
```

Begins the map voting process, presenting the configured map pool to players.

#### Start Team Picking
```csharp
_mixScrims.StartTeamPicking();
```

Initiates the team selection state where captains pick players for their teams.

#### Start Knife Round
```csharp
_mixScrims.StartKnifeRound();
```

Begins the knife round to determine which team chooses starting sides.

#### Start Match
```csharp
_mixScrims.StartMatch();
```

Starts the competitive match with live rounds and scoring enabled.

#### Cancel Match
```csharp
_mixScrims.CancelMatch();
```

Immediately cancels the current match and resets all match state.

#### Change Map
```csharp
// Official map
_mixScrims.ChangeMap("de_mirage");

// Workshop map
_mixScrims.ChangeMap(workshopId: "123456789");
```

Changes to a specified map. Provide workshop ID for workshop maps, leave empty for official maps.

---

### Timeout & Surrender

#### Team Timeouts
```csharp
_mixScrims.StartTimeoutCt();  // Start CT timeout
_mixScrims.StartTimeoutT();   // Start T timeout
_mixScrims.StopTimeout();     // Stop active timeout
```

Controls team tactical timeouts during matches.

#### Team Surrender
```csharp
_mixScrims.SurrenderCt();  // CT team surrenders
_mixScrims.SurrenderT();   // T team surrenders
```

Forces immediate surrender for the specified team, ending the match.

---

### Player Management

#### Ready Status Control
```csharp
_mixScrims.ForceAllPlayersToReady();
_mixScrims.ForceAllPlayersToUnready();
```

Overrides all player ready states. Useful for admin control or testing.

#### Player Removal
```csharp
// Kick players not in the active match
_mixScrims.KickNotPlayingPlayers("Not in active match");

// Kick players not picked during team selection
_mixScrims.KickNotPickedPlayers("Not selected for teams");
```

Removes players based on their match participation status. Optional reason parameter included in kick message.

#### Join Prevention
```csharp
_mixScrims.PreventNewPlayersJoining(true);  // Block new joins
_mixScrims.PreventNewPlayersJoining(false); // Allow new joins
```

Controls whether new players can join during an active match. Automatically disabled when match ends.

---

### Picked Players (Team Selection State)

#### Counter-Terrorists Picked Players
```csharp
// Get list of picked CT players
List<ulong> ctPicked = _mixScrims.GetPickedCtPlayers();

// Add player to CT picked list
_mixScrims.AddPlayerToPickedCtPlayers(76561198012345678);

// Remove player from CT picked list
_mixScrims.RemovePlayerFromPickedCtPlayers(76561198012345678);
```

Manages the list of players selected for CT team during the picking state.

> ⚠️ **Roster list manipulation only.** `AddPlayerToPickedCtPlayers` / `RemovePlayerFromPickedCtPlayers` push and pop the roster list and nothing else — they do **not** move the player onto the team, advance `currentPickIndex`, fire `PlayerPickedForTeam`, or progress the phase to the knife round. That's the right tool for pre-seeding rosters from an external matchmaker, and the wrong tool for a custom pick menu. To drive team picking from your own UI, use [`PickPlayerForTeam`](#match-flow-drivers).

#### Terrorists Picked Players
```csharp
// Get list of picked T players
List<ulong> tPicked = _mixScrims.GetPickedTPlayers();

// Add player to T picked list
_mixScrims.AddPlayerToPickedTPlayers(76561198087654321);

// Remove player from T picked list
_mixScrims.RemovePlayerFromPickedTPlayers(76561198087654321);
```

Manages the list of players selected for T team during the picking state.

> ⚠️ **Roster list manipulation only** — same caveat as the CT list above. Use [`PickPlayerForTeam`](#match-flow-drivers) to drive picking from a custom menu.

---

### Playing Players (Active Match)

#### Counter-Terrorists Playing Players
```csharp
// Get list of active CT players in match
List<ulong> ctPlaying = _mixScrims.GetPlayingCtPlayers();

// Add player to active CT roster
_mixScrims.AddPlayerToPlayingCtPlayers(76561198012345678);

// Remove player from active CT roster
_mixScrims.RemovePlayerFromPlayingCtPlayers(76561198012345678);
```

Manages the roster of players actively participating for CT team during the match.

> ⚠️ **Roster list manipulation only** — `AddPlayerToPlayingCtPlayers` / `RemovePlayerFromPlayingCtPlayers` do not move the player or alter the match phase.

#### Terrorists Playing Players
```csharp
// Get list of active T players in match
List<ulong> tPlaying = _mixScrims.GetPlayingTPlayers();

// Add player to active T roster
_mixScrims.AddPlayerToPlayingTPlayers(76561198087654321);

// Remove player from active T roster
_mixScrims.RemovePlayerFromPlayingTPlayers(76561198087654321);
```

Manages the roster of players actively participating for T team during the match.

> ⚠️ **Roster list manipulation only** — same caveat as the CT roster above.

---

### Punishment System

#### Punishment Queue Management
```csharp
// Get players awaiting punishment
List<ulong> awaitingPunishment = _mixScrims.GetPlayersWaitingForPunishment(76561198012345678);

// Add player to punishment queue
_mixScrims.AddPlayerToWaitingForPunishmentList(76561198012345678);

// Remove player from punishment queue
_mixScrims.RemovePlayerFromWaitingForPunishmentList(76561198012345678);
```

Manages the queue of players who disconnected during a match and are awaiting punishment based on configured leave punishment settings.

---

## Events

*(v2.0.0+)*

Consumer plugins can subscribe to lifecycle events instead of polling. The full reference lives on the dedicated [Events](Events) page; below is the summary and subscription pattern.

### Subscription pattern

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared.Players;

public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;

    public override void UseSharedInterface(IInterfaceManager interfaceManager)
    {
        if (!interfaceManager.HasSharedInterface("MixScrims.API")) return;
        _mixScrims = interfaceManager.GetSharedInterface<IMixScrims>("MixScrims.API");

        _mixScrims.MatchStateChanged += OnMatchStateChanged;
    }

    public override void Unload()
    {
        // IMPORTANT: MixScrims does NOT auto-unsubscribe your handlers.
        // Detach explicitly here.
        if (_mixScrims != null)
            _mixScrims.MatchStateChanged -= OnMatchStateChanged;
    }

    private void OnMatchStateChanged(MatchState oldState, MatchState newState)
    {
        // Handlers run on the main game thread. Cheap and non-throwing.
        Logger.LogInformation("State: {Old} -> {New}", oldState, newState);
    }
}
```

**Rules of engagement:**

- Every event fires on the **main game thread** as a side-effect of the mutation that triggered it.
- Exceptions in your handler are caught + logged — one bad subscriber can't crash MixScrims — but repeatedly-throwing handlers appear as warnings in the plugin log.
- Detach subscriptions in your `Unload`. MixScrims deliberately does NOT auto-unsubscribe.
- Payloads are plain `Action<...>` delegates. Only `VoteKickCast` uses a dedicated payload record (`VoteKickCastEventArgs`).

### Event catalogue

| Event | Payload | Fires when |
|-------|---------|------------|
| `MatchStateChanged` | `(MatchState oldState, MatchState newState)` | `SetMatchState` transitions the match state |
| `PluginStateChanged` | `(PluginState oldState, PluginState newState)` | Plugin mode flips between Production and Staging |
| `PlayerReadyChanged` | `(ulong steamId, bool isReady)` | Player readies / unreadies during Warmup / MapChosen |
| `CaptainAssigned` | `(Team team, ulong newCaptainSteamId)` | Captain slot is filled |
| `CaptainRemoved` | `(Team team, ulong oldCaptainSteamId)` | Captain slot is vacated |
| `TeamPickingStarted` | `(Team startingTeam)` | PickingTeam phase begins (coin-toss decided) |
| `PlayerPickedForTeam` | `(Team team, ulong pickedSteamId, int pickIndex)` | Player is added to a picked-team roster |
| `MapVotingStarted` | `(IReadOnlyList<string> mapDisplayNames, int deadlineSeconds)` | Map voting phase opens |
| `MapVoteCast` | `(ulong voterSteamId, string mapDisplayName, string? previousMapDisplayName)` | Player casts or changes a map vote |
| `MapVotingEnded` | `(string winningMapDisplayName, int winningVoteCount)` | Map vote closes |
| `KnifeRoundStarted` | `()` | Match transitions into KnifeRound |
| `KnifeRoundWon` | `(Team winningTeam)` | Knife round is decided |
| `PickingStartingSideStarted` | `(ulong winningCaptainSteamId)` | Winning captain's side-selection menu opens (captain mode only) |
| `StartingSideChosen` | `(Team keepSide)` | Winning team's post-swap side is decided (fires in both captain + team-vote paths) |
| `TimeoutStarted` | `(Team team, int durationSeconds)` | Timeout goes live (queued timeouts fire this when they run) |
| `TimeoutTick` | `(int remainingSeconds)` | Once per second during a timeout (10, 9, 8, …, 1) |
| `TimeoutEnded` | `(Team endedTeam)` | Active timeout ends |
| `TimeoutVoteStarted` | `(Team team)` | Timeout vote opens |
| `TimeoutVoteCast` | `(ulong voterSteamId, bool voteYes, Team team)` | Timeout vote is cast (caller's implicit YES fires immediately after `TimeoutVoteStarted`) |
| `TimeoutVoteResult` | `(Team team, bool passed)` | Timeout vote resolves |
| `SurrenderVoteStarted` | `(Team team)` | Surrender vote opens |
| `SurrenderVoteCast` | `(ulong voterSteamId, bool voteYes, Team team)` | Surrender vote is cast |
| `SurrenderVoteResult` | `(Team team, bool passed)` | Surrender vote resolves |
| `VoteKickStarted` | `(Team team, ulong targetSteamId, ulong initiatorSteamId)` | Vote kick opens |
| `VoteKickCast` | `VoteKickCastEventArgs` — see below | Vote kick vote is cast |
| `VoteKickResult` | `(Team team, bool passed)` | Vote kick resolves |
| `MatchEnded` | `(Team winningTeam, int ctScore, int tScore)` | Competitive match ends via CS2 `EventCsWinPanelMatch` |
| `CaptainMenuRequested` *(v2.1.0)* | `(ulong adminSteamId, Team? side)` | `!captain` passes validation **and** built-in menus are suppressed |
| `VolunteerCaptainMenuRequested` *(v2.1.0)* | `(ulong playerSteamId, Team? side)` | `!volunteer_captain` passes validation **and** built-in menus are suppressed |
| `MapVoteMenuRequested` *(v2.4.0)* | `(ulong playerSteamId)` | `!revote` passes validation **and** built-in menus are suppressed |

`VoteKickCastEventArgs` (dedicated record because the payload has more than three fields):

```csharp
public sealed record VoteKickCastEventArgs(
    Team Team,
    ulong VoterSteamId,
    bool VoteYes,
    int CurrentYesCount,
    int CurrentTotalCast,
    int EligibleVotes);
```

See [Events](Events) for per-event semantics, ordering guarantees, and worked examples.

---

## Snapshot queries

*(v2.0.0+)*

Every event has a matching snapshot query so consumers that connect / hot-reload AFTER the event fired can catch up without waiting for the next fire. All methods return sensible zero / empty values when the queried state isn't active — safe to call from any state.

### Ready system

| Method | Returns |
|--------|---------|
| `IReadOnlyList<ulong> GetReadyPlayers()` | Currently-ready **human** players (SteamID64) |
| `int GetEffectiveReadyCount()` *(v2.5.0)* | Ready count as the plugin counts it — **bots included** while `TestMode` is on |
| `bool IsPlayerReady(ulong steamId)` | Whether the given SteamID is marked ready |
| `int GetMinimumReadyPlayers()` | `MinimumReadyPlayers` config value (raw) |
| `int GetPlayersRequiredToStart()` *(v2.5.0)* | Resolved denominator — honours `RequireAllConnectedPlayersToBeReady` and counts bots |
| `bool GetRequireAllConnectedPlayersToBeReady()` | Config flag of the same name |

> **Building a ready counter?** Use **`GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()`**. That pair is exactly what MixScrims prints in its own `announcement.ready_status` line, so your HUD can't disagree with chat.
>
> `GetReadyPlayers().Count` is *not* a counter: bots all share SteamID 0 and are deliberately never inserted into the ready list, so a TestMode lobby reads `0/10` while chat says `9/10`. Likewise `GetMinimumReadyPlayers()` is the raw config value and ignores `RequireAllConnectedPlayersToBeReady`.
>
> `GetReadyPlayers()` / `IsPlayerReady()` remain correct for per-player questions (captain candidacy, "is *this* player ready").

### Captains + team names

| Method | Returns |
|--------|---------|
| `ulong? GetCtCaptain()` | Current CT captain SteamID or null |
| `ulong? GetTCaptain()` | Current T captain SteamID or null |
| `ulong? GetStartingSidePicker()` *(v2.6.0)* | Captain entitled to pick the starting side, or null (captains disabled / bot picker / phase inactive) |
| `string GetCtTeamName()` | Currently-set CT team display name (or `COUNTER-TERRORISTS` default) |
| `string GetTTeamName()` | Currently-set T team display name (or `TERRORISTS` default) |

### Match score

| Method | Returns |
|--------|---------|
| `(int Ct, int T) GetMatchScore()` | Live team scores from `Core.Game.MatchData.CTScoreTotal` / `TerroristScoreTotal`. `(0, 0)` when game rules are unavailable. |

### Map voting

| Method | Returns |
|--------|---------|
| `IReadOnlyDictionary<string, int> GetMapVoteTallies()` | Map display name → vote count. Empty outside MapVoting. |
| `IReadOnlyList<string> GetVoteableMapDisplayNames()` | Current ballot in menu order. Empty outside MapVoting. |
| `int GetMapVoteSecondsRemaining()` | Seconds left on the deadline (0 outside MapVoting or after expiry). |
| `string? GetPlayerMapVote(ulong steamId)` | Map the player currently backs, or null. |

### Picking phase

| Method | Returns |
|--------|---------|
| `Team? GetActivePickingTeam()` | Whose turn to pick, or null outside PickingTeam. |
| `IReadOnlyList<ulong> GetUnpickedPlayers()` | Still-unpicked SteamIDs during PickingTeam. **Excludes bots** (SteamID `0`) — use `GetUnpickedPlayerSlots()` to build a pick menu. |
| `IReadOnlyList<int> GetUnpickedPlayerSlots()` | Still-unpicked player slots during PickingTeam, **bots included**. |
| `int GetCurrentPickIndex()` | 1-based pick counter (captains' implicit self-picks = 1 and 2). 0 outside the phase. |

### Timeout

| Method | Returns |
|--------|---------|
| `int GetActiveTimeoutRemainingSeconds()` | Seconds left on the active timeout. 0 outside Timeout. |
| `Team? GetActiveTimeoutTeam()` | Team on the active timeout, or null. |
| `int GetRemainingTimeoutsCt()` | CT timeouts left (starts at `Timeouts` config). |
| `int GetRemainingTimeoutsT()` | T timeouts left. |

### Vote kick

| Method | Returns |
|--------|---------|
| `ulong? GetVoteKickTargetCt()` | CT vote-kick target or null. |
| `ulong? GetVoteKickTargetT()` | T vote-kick target or null. |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyCt()` | CT vote-kick tally. All three are 0 when idle. |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyT()` | T vote-kick tally. |

### Surrender vote

| Method | Returns |
|--------|---------|
| `Team? GetActiveSurrenderVoteTeam()` | Team on the active surrender vote, or null. |
| `(int Yes, int Cast, int Eligible) GetSurrenderVoteTally()` | Vote tally. `(0, 0, 0)` when idle. |

### Localization pass-through

| Method | Returns |
|--------|---------|
| `string GetLocalizedString(ulong steamId, string key, params object[] args)` | Resolves against MixScrims' own translation files. When `steamId` matches a connected player, their preferred locale is used; otherwise server default. |

### Config value getters

| Method | Returns |
|--------|---------|
| `bool GetCaptainsEnabled()` | `!DisableCaptains` |
| `bool GetSkipTeamPickingEnabled()` | `SkipTeamPicking` |
| `bool GetSkipMapVotingEnabled()` | `SkipMapVoting` |
| `bool GetAllowVolunteerCaptainsEnabled()` | `AllowVolunteerCaptains` |
| `int GetTimeoutDurationSeconds()` | `TimeoutDurationSeconds` |
| `int GetTotalTimeoutsPerTeam()` | `Timeouts` |
| `int GetDefaultVoteTimeSeconds()` | `DefaultVoteTimeSeconds` |

---

## Match flow drivers

*(v2.1.0+)*

Suppressing the built-in menus removes the only way a player could cast a vote or make a pick. These six drivers are the replacement input path.

Each one is a **guarded pass-through** to the exact internal handler the built-in menu button invokes, so the entire downstream pipeline runs identically — tallies update, events fire, the phase progresses. Authority stays inside MixScrims; nothing is re-implemented on the consumer side.

**Universal rules:**

- Every driver is a **no-op** when its preconditions aren't met. Nothing throws back into your callback, and no state is corrupted.
- Rejections are logged **server-side at Warning level** with the reason. There is no return value — if you need to know whether a call landed, subscribe to the corresponding event (or read the matching snapshot query).
- All SteamIDs are SteamID64 (`ulong`). A `0` SteamID is always rejected.
- Drivers do **not** require menu suppression. They work whether or not the built-in UI is on — suppression just makes them the *only* input path.

### `CastMapVote`

```csharp
void CastMapVote(ulong steamId, string mapDisplayName);
```

Casts or changes a player's map vote. `mapDisplayName` is the map's `DisplayName` from `maps.jsonc` — the same strings `GetVoteableMapDisplayNames()` and `MapVotingStarted` hand you. Matching is case-insensitive.

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.MapVoting` |
| Map name | Null / whitespace |
| Player | SteamID unknown or player disconnected |
| Ballot | The map isn't on the **current** ballot (a map excluded by `DisallowVotePreviousMaps` is rejected even though it exists in `maps.jsonc`) |

**Fires on success:** `MapVoteCast(voterSteamId, mapDisplayName, previousMapDisplayName)` — after tallies update, so `GetMapVoteTallies()` inside your handler already reflects the new count.

### `CastTimeoutVote` / `CastSurrenderVote`

```csharp
void CastTimeoutVote(ulong steamId, bool voteYes);
void CastSurrenderVote(ulong steamId, bool voteYes);
```

Answers the in-flight timeout / surrender vote. Both votes are per-team and only one of each can be open at a time — the team is implied by `GetActiveTimeoutTeam()` / `GetActiveSurrenderVoteTeam()`, so there is no `team` parameter.

| Guard | No-op when |
|-------|-----------|
| Vote open | No timeout / surrender vote is currently in progress |
| Player | SteamID unknown or player disconnected |
| Team | The player isn't on the team the vote is running for |
| Duplicate | The player already voted (the vote initiator counts — their implicit YES is seeded at vote start) |

**Fires on success:** `TimeoutVoteCast` / `SurrenderVoteCast`, then `TimeoutVoteResult` / `SurrenderVoteResult` once every eligible voter has answered.

### `CastVoteKickVote`

```csharp
void CastVoteKickVote(ulong steamId, Team team, bool voteYes);
```

Answers a vote kick. Unlike the two above, `team` is an explicit parameter because CT and T can run vote kicks **simultaneously**.

| Guard | No-op when |
|-------|-----------|
| Team | Not `Team.CT` or `Team.T` |
| Vote open | That team has no vote kick in progress |
| Player | SteamID unknown or player disconnected |
| Team membership | The player isn't on `team` |
| Duplicate | The player already voted for that team's kick |

**Fires on success:** `VoteKickCast(VoteKickCastEventArgs)`, then `VoteKickResult` when the vote resolves. A single NO fails the kick immediately.

### `PickPlayerForTeam`

```csharp
void PickPlayerForTeam(ulong captainSteamId, ulong pickedSteamId);
```

**This is what a consumer-built pick menu must call.** It runs the full pipeline: appends to the picked roster, increments the pick index, fires `PlayerPickedForTeam`, moves the player onto the team, checks the pick-complete threshold (`MinimumReadyPlayers`) to advance into the knife round, and otherwise prompts the next captain.

The team is derived from `GetActivePickingTeam()` — you don't pass it, and you can't pick out of turn.

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.PickingTeam` |
| Turn | No team is currently picking |
| Captain | `captainSteamId` isn't the captain of the active picking team |
| Player | `pickedSteamId` unknown or disconnected |
| Already picked | The player is already on either picked roster |
| Name ambiguity | The picked player has an empty name, or a duplicate in-game name that would make the underlying name-based lookup route the pick to the wrong player |

**Fires on success:** `PlayerPickedForTeam(team, pickedSteamId, pickIndex)`, then either `KnifeRoundStarted` (picking complete) or nothing further (next captain is prompted).

Contrast with `AddPlayerToPickedCtPlayers` / `AddPlayerToPickedTPlayers`, which append to the roster list and stop there — see the warning under [Picked Players](#picked-players-team-selection-state).

### Picking bots (slot-keyed surface)

*(v2.3.0+)*

```csharp
IReadOnlyList<int> GetUnpickedPlayerSlots();
void PickPlayerForTeamBySlot(ulong captainSteamId, int pickedSlot);
```

**Bots have a SteamID of `0`.** That makes them indistinguishable from each other — and from an unauthenticated player — through any SteamID-keyed method, so `GetUnpickedPlayers()` filters them out entirely. MixScrims' own pick menu builds from `GetPlayers()` and therefore *does* list bots.

The practical consequence: in a `TestMode` staging lobby the pickable pool is mostly (or entirely) bots, so a consumer-built pick menu driven by `GetUnpickedPlayers()` renders **empty** and never opens, stalling the picking phase once the built-in menus are suppressed.

Use the slot-keyed pair instead. `IPlayer.PlayerID` (the player slot) uniquely identifies bots and humans alike:

```csharp
foreach (var slot in _mixScrims.GetUnpickedPlayerSlots())
{
    var name = Core.PlayerManager.GetPlayer(slot)?.Name ?? $"#{slot}";
    menu.AddButton($"pick_{slot}", name, p =>
    {
        _mixScrims.PickPlayerForTeamBySlot(p.SteamID, slot);
        return Task.CompletedTask;
    });
}
```

`captainSteamId` stays a SteamID because captains are always human — `PickRandomCaptain` prefers humans and only draws a bot when the pool is bot-only.

Guards and pipeline are identical to `PickPlayerForTeam`; only the pick target's key differs. Already-picked detection compares slots rather than SteamIDs, so two bots can't collide on `0`.

> **Auto-pick is bot-captain only.** When the active captain is a bot, MixScrims picks a random player itself and never opens a menu — built-in or consumer. Human captains are always prompted. If a human captain appears to be auto-picked for, the cause is an empty consumer menu (see above), not an auto-pick path.

### `VolunteerAsCaptain`

```csharp
void VolunteerAsCaptain(ulong steamId, Team team);
```

Runs the same eligibility chain as the `!volunteer_captain` chat command — both paths call one shared internal validator, so they can't drift apart.

| Guard | No-op when |
|-------|-----------|
| Player | SteamID unknown or player disconnected |
| Team | Not `Team.CT` or `Team.T` |
| Captains enabled | `DisableCaptains` is `true` |
| Match state | Not `Warmup` / `MapLoading` / `MapChosen` |
| Volunteering enabled | `AllowVolunteerCaptains` is `false` |
| Slots | Both captain slots already filled, or the requested slot is taken |
| Already captain | The player already holds either captain slot |

Rejections also message the player in chat using MixScrims' own localized strings, matching the chat-command experience.

**Distinct from `SetCtCaptain` / `SetTCaptain`**, which are admin-force setters that bypass every check above and overwrite an existing captain.

**Fires on success:** `CaptainRemoved` (only if a captain was being replaced), then `CaptainAssigned(team, steamId)`.

### `ChooseStartingSide`

*(v2.2.0+)*

```csharp
void ChooseStartingSide(ulong steamId, bool stay);
```

Records a starting-side choice after the knife round. Routes to the same internal handler the `!stay` / `!switch` chat commands and the built-in side-pick menu use, so **both captain modes work through one call**:

| `DisableCaptains` | Behaviour |
|-------------------|-----------|
| `false` (default) | The winning captain's choice applies immediately — sides swap or hold, and `StartingSideChosen` fires. |
| `true` | The call is recorded as **one vote** from a winning-team player. Once every valid winning-team player has voted, the majority wins and `StartingSideChosen` fires. |

| Guard | No-op when |
|-------|-----------|
| Match state | Not `MatchState.PickingStartingSide` |
| Player | SteamID unknown or player disconnected |
| Eligibility | Not the winning captain (captains enabled), or not on the winning team (captains disabled) |

`stay: true` keeps the current sides; `stay: false` swaps them.

**Fires on success:** `StartingSideChosen(keptSide)` — immediately in captain mode, or once the team vote completes in `DisableCaptains` mode.

> **Which players to prompt.** With captains enabled, wait for `PickingStartingSideStarted(captainSteamId)` and prompt only that captain. With `DisableCaptains` the event **never fires** — prompt every winning-team player on `KnifeRoundWon(winner)` instead, gating on `GetCaptainsEnabled() == false`.
>
> **Don't rely on the event alone.** It is raised exactly once, and MixScrims skips the raise entirely if the captain's player ref went stale across the knife-round restart — leaving the phase with no prompt and no way to recover. Also drive the prompt from `GetStartingSidePicker()` when you see `MatchStateChanged(_, PickingStartingSide)`, and make opening idempotent so whichever path lands first wins. Read it on the tick *after* the state change: MixScrims sets the state before assigning the winning captain.

### Worked example: consumer-owned map vote menu

```csharp
public override void OnSharedInterfaceInjected(IInterfaceManager interfaceManager)
{
    if (_mixScrims == null) return;

    _mixScrims.SetBuiltInMenusSuppressed(true);
    _mixScrims.MapVotingStarted += OnMapVotingStarted;
}

private void OnMapVotingStarted(IReadOnlyList<string> ballot, int deadlineSeconds)
{
    foreach (var player in Core.PlayerManager.GetAllValidPlayers())
    {
        if (player.IsFakeClient) continue;

        var steamId = player.SteamID;
        var builder = Core.MenusAPI.CreateBuilder()
            .Design.SetMenuTitle("<font color='lightblue'>Pick a map</font>")
            .SetAutoCloseDelay(deadlineSeconds);

        foreach (var map in ballot)
        {
            var choice = map; // capture per-iteration
            var button = new ButtonMenuOption(choice);
            button.Click += async (s, a) =>
            {
                _mixScrims!.CastMapVote(steamId, choice);
                await ValueTask.CompletedTask;
            };
            builder.AddOption(button);
        }

        Core.MenusAPI.OpenMenuForPlayer(player, builder.Build());
    }
}
```

---

## Presentation suppression

*(v2.0.0+)*

Consumer plugins that want to render the same information through a richer UI — a CustomHUD preset, an external dashboard, a Discord bot — can suppress the built-in in-game presentation entirely. Two levers, both opt-in.

### Config flags

Add either or both to your `config.jsonc`:

```jsonc
{
    "MixScrims": {
        // Skip every Core.MenusAPI.OpenMenuForPlayer site — captain admin menu,
        // knife-round side pick, map vote, team pick, surrender / timeout / vote-kick.
        "SuppressBuiltInMenus": false,

        // Skip every SendCenterHTML broadcast — ready-status counter, timeout timer,
        // vote-kick progress, surrender success banner.
        "SuppressBuiltInCenterHtml": false
    }
}
```

Both default to `false`. Neither suppresses chat announcements (the plugin still uses the chat prefix + colored keys) — the flags are strictly for menus and CenterHTML.

### Runtime override

The runtime API lets a consumer plugin flip suppression on / off after boot:

```csharp
void SetBuiltInMenusSuppressed(bool suppressed);
void SetBuiltInCenterHtmlSuppressed(bool suppressed);
bool AreBuiltInMenusSuppressed();
bool IsBuiltInCenterHtmlSuppressed();
```

Runtime `SetBuiltIn*` calls override the config until MixScrims unloads. A config edit does NOT re-seed the flags — the runtime override is sticky.

**Typical setup:**

```csharp
public override void OnSharedInterfaceInjected(IInterfaceManager interfaceManager)
{
    if (_mixScrims == null) return;
    _mixScrims.SetBuiltInMenusSuppressed(true);
    _mixScrims.SetBuiltInCenterHtmlSuppressed(true);
}

public override void Unload()
{
    // Optional: restore MixScrims' UI when your consumer unloads first.
    if (_mixScrims != null)
    {
        _mixScrims.SetBuiltInMenusSuppressed(false);
        _mixScrims.SetBuiltInCenterHtmlSuppressed(false);
    }
}
```

Menu sites gated by `SuppressBuiltInMenus`:

- Admin `!captain` selection menu
- Knife-round side-picking menu (winner captain path)
- Knife-round side-picking menu (`DisableCaptains` team-vote path)
- Map voting menu (every eligible player)
- Team-picking captain menu (each pick turn)
- Timeout vote menu
- Surrender vote menu
- Vote kick menu

> **Suppression changes two chat commands (v2.1.0).** While `SuppressBuiltInMenus` is on, `!captain` and `!volunteer_captain` stop acting and instead raise `CaptainMenuRequested` / `VolunteerCaptainMenuRequested` so your plugin can render the picker. Both commands also accept a **bare, arg-less form** in that mode (`side` arrives as `null`). Terminate those flows at `SetCtCaptain` / `SetTCaptain` and `VolunteerAsCaptain` respectively.
>
> Consequence: enabling `SuppressBuiltInMenus` **without** a consumer plugin subscribed leaves `!captain` and `!volunteer_captain` inert — same as map voting, team picking and side selection already were under suppression. Suppression is only meaningful with a consumer attached.

CenterHTML sites gated by `SuppressBuiltInCenterHtml`:

- Ready-status counter (`DisplayReadyAndNotReadyPlayersInCenterHtml`)
- Timeout countdown (`BroadcastRemainingTimeoutTime`)
- Vote-kick progress (`SendVoteKickProgressCenterHtml`)
- Surrender success banner (`Surrender`)

---

## Usage Examples

### Basic: React to state changes (v2.0.0)

Instead of polling `GetCurrentMatchState()` on every command, subscribe to `MatchStateChanged`:

```csharp
public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    private bool _matchActive;

    public MyPlugin(ISwiftlyCore core) : base(core)
    {
    }

    public override void UseSharedInterface(IInterfaceManager interfaceManager)
    {
        if (interfaceManager.HasSharedInterface("MixScrims.API"))
        {
            try
            {
                _mixScrims = interfaceManager.GetSharedInterface<IMixScrims>("MixScrims.API");
                _mixScrims.MatchStateChanged += OnMatchStateChanged;
                _matchActive = _mixScrims.GetCurrentMatchState() == MatchState.Match;
            }
            catch (Exception ex)
            {
                Logger.LogError($"Failed to get MixScrims API: {ex.Message}");
            }
        }
    }

    public override void Unload()
    {
        // MixScrims does NOT auto-unsubscribe your handlers. Detach explicitly.
        if (_mixScrims != null)
            _mixScrims.MatchStateChanged -= OnMatchStateChanged;
    }

    private void OnMatchStateChanged(MatchState oldState, MatchState newState)
    {
        _matchActive = newState == MatchState.Match;
        Logger.LogInformation($"MixScrims state: {oldState} -> {newState}");
    }

    public void OnPlayerCommand(CCSPlayerController player, string command)
    {
        if (_matchActive)
        {
            player.PrintToChat("This command is disabled during matches");
            return;
        }

        // Your command logic here
    }
}
```

The initial `GetCurrentMatchState()` read handles hot-reload: if your plugin loads mid-match, `_matchActive` is seeded correctly and every subsequent transition is delivered via the event.

### Advanced: Custom Team Assignment

```csharp
public class CustomTeamPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    
    // Custom logic to assign teams based on rank/skill
    public void AssignBalancedTeams(List<ulong> players)
    {
        if (_mixScrims == null) return;
        
        // Sort players by skill (your custom logic)
        var sortedPlayers = SortPlayersBySkill(players);
        
        // Assign teams in alternating fashion
        for (int i = 0; i < sortedPlayers.Count; i++)
        {
            if (i % 2 == 0)
                _mixScrims.AddPlayerToPickedCtPlayers(sortedPlayers[i]);
            else
                _mixScrims.AddPlayerToPickedTPlayers(sortedPlayers[i]);
        }
        
        // Set custom team names
        _mixScrims.SetCounterTerroristsTeamName("High Skill");
        _mixScrims.SetTerroristsTeamName("Medium Skill");
        
        // Skip picking state and start match
        _mixScrims.StartKnifeRound();
    }
}
```

### Advanced: Match Automation

```csharp
public class MatchAutomationPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    private Timer? _autoStartTimer;
    
    // Automatically start match when 10 players ready
    public void CheckAutoStart()
    {
        if (_mixScrims == null) return;
        
        var state = _mixScrims.GetCurrentMatchState();
        
        if (state == MatchState.Warmup)
        {
            // Get all connected players
            var players = Utilities.GetPlayers();
            
            if (players.Count >= 10)
            {
                // Force everyone ready and start voting
                _mixScrims.ForceAllPlayersToReady();
                _mixScrims.StartMapVoting();
            }
        }
    }
    
    // Handle player disconnections during match
    public void OnPlayerDisconnect(CCSPlayerController player)
    {
        if (_mixScrims == null) return;
        
        var state = _mixScrims.GetCurrentMatchState();
        var steamId = player.SteamID;
        
        // If player was in active match, add to punishment queue
        if (state == MatchState.Match)
        {
            var ctPlayers = _mixScrims.GetPlayingCtPlayers();
            var tPlayers = _mixScrims.GetPlayingTPlayers();
            
            if (ctPlayers.Contains(steamId) || tPlayers.Contains(steamId))
            {
                _mixScrims.AddPlayerToWaitingForPunishmentList(steamId);
                Logger.LogInfo($"Player {steamId} added to punishment queue");
            }
        }
    }
}
```

### Advanced: Tournament Mode

```csharp
public class TournamentPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    
    // Setup tournament match with predefined teams
    public void SetupTournamentMatch(string ctTeamName, List<ulong> ctPlayers, 
                                      string tTeamName, List<ulong> tPlayers,
                                      string mapName)
    {
        if (_mixScrims == null) return;
        
        // Set team names
        _mixScrims.SetCounterTerroristsTeamName(ctTeamName);
        _mixScrims.SetTerroristsTeamName(tTeamName);
        
        // Assign players to teams
        foreach (var player in ctPlayers)
            _mixScrims.AddPlayerToPickedCtPlayers(player);
        
        foreach (var player in tPlayers)
            _mixScrims.AddPlayerToPickedTPlayers(player);
        
        // Set captains (first player in each team)
        if (ctPlayers.Count > 0)
            _mixScrims.SetCtCaptain(ctPlayers[0]);
        if (tPlayers.Count > 0)
            _mixScrims.SetTCaptain(tPlayers[0]);
        
        // Prevent random joins during tournament
        _mixScrims.PreventNewPlayersJoining(true);
        
        // Change to tournament map
        _mixScrims.ChangeMap(mapName);
        
        // Start knife round
        _mixScrims.StartKnifeRound();
    }
    
    // Admin force end match
    public void EndTournamentMatch(string reason)
    {
        if (_mixScrims == null) return;
        
        Server.PrintToChatAll($"[Tournament] Match ended: {reason}");
        _mixScrims.CancelMatch();
        _mixScrims.PreventNewPlayersJoining(false);
    }
}
```

---

## Best Practices & Tips

### Null Checking
Always verify the API instance is available before using it:
```csharp
if (_mixScrims == null)
{
    Logger.LogWarning("MixScrims API not available");
    return;
}
```

### State Validation
Check the current match state before performing operations:
```csharp
var state = _mixScrims.GetCurrentMatchState();
if (state != MatchState.Match)
{
    // Operation only valid during active match
    return;
}
```

### Steam ID Format
All player-related methods use Steam ID64 (ulong):
```csharp
ulong steamId = player.SteamID; // Correct format
_mixScrims.AddPlayerToPickedCtPlayers(steamId);
```

### Respect Match Integrity
- Avoid state changes during critical states (knife round, active rounds)
- Use `SetMatchState()` sparingly - prefer built-in flow methods
- Don't interrupt timeouts or surrender votes
- Validate player counts before team operations

### Integration Safety
- Hook into MixScrims state transitions, don't force them
- Disable conflicting plugin features during matches
- Log all API interactions for debugging
- Handle exceptions gracefully to prevent plugin crashes

### Common Patterns

**Check if match is in progress:**
```csharp
bool isMatchActive = matchState == MatchState.Match 
                  || matchState == MatchState.Timeout;
```

**Check if teams are being formed:**
```csharp
bool isTeamFormation = matchState == MatchState.PickingTeam 
                    || matchState == MatchState.MapChosen;
```

**Check if match is competitive state:**
```csharp
bool isCompetitive = matchState == MatchState.KnifeRound 
                  || matchState == MatchState.Match 
                  || matchState == MatchState.Timeout 
                  || matchState == MatchState.PickingStartingSide;
```

### Performance Considerations
- Cache match state if checking frequently:
  ```csharp
  private MatchState _cachedState;
  private DateTime _lastStateCheck;
  
  public MatchState GetCachedState()
  {
      if ((DateTime.Now - _lastStateCheck).TotalSeconds > 5)
      {
          _cachedState = _mixScrims.GetCurrentMatchState();
          _lastStateCheck = DateTime.Now;
      }
      return _cachedState;
  }
  ```

- Batch player operations when possible:
  ```csharp
  // Add multiple players at once
  foreach (var steamId in playerList)
      _mixScrims.AddPlayerToPickedCtPlayers(steamId);
  ```

### Debugging
Enable detailed logging to monitor API interactions:
```csharp
Logger.LogInfo($"Current match state: {_mixScrims.GetCurrentMatchState()}");
Logger.LogInfo($"CT Players: {string.Join(", ", _mixScrims.GetPlayingCtPlayers())}");
Logger.LogInfo($"T Players: {string.Join(", ", _mixScrims.GetPlayingTPlayers())}");
```

### Compatibility
- API is stable across minor MixScrims updates
- Test with your target MixScrims version
- Check for API interface existence before use
- Handle API not available gracefully in your plugin

---

## API Reference Summary

| Category | Methods / Events |
|----------|------------------|
| **v2.1.0 — Match flow drivers** | `CastMapVote()`, `CastTimeoutVote()`, `CastSurrenderVote()`, `CastVoteKickVote()`, `PickPlayerForTeam()`, `VolunteerAsCaptain()` — see [Match Flow Drivers](#match-flow-drivers) |
| **v2.2.0 — Starting side driver** | `ChooseStartingSide()` — see [ChooseStartingSide](#choosestartingside) |
| **v2.3.0 — Slot-keyed pick surface** | `GetUnpickedPlayerSlots()`, `PickPlayerForTeamBySlot()` — see [Picking bots](#picking-bots-slot-keyed-surface) |
| **v2.4.0 — Map-vote menu request** | `MapVoteMenuRequested` — see [Events](Events) |
| **v2.5.0 — Bot-aware ready counter** | `GetEffectiveReadyCount()`, `GetPlayersRequiredToStart()` — see [Ready system](#ready-system) |
| **v2.6.0 — Starting-side snapshot** | `GetStartingSidePicker()` — see [Captains + team names](#captains--team-names) |
| **v2.1.0 — Menu request events** | `CaptainMenuRequested`, `VolunteerCaptainMenuRequested` — see [Events](Events) |
| **v2.0.0 — Events** | `MatchStateChanged`, `PluginStateChanged`, `PlayerReadyChanged`, `CaptainAssigned`, `CaptainRemoved`, `TeamPickingStarted`, `PlayerPickedForTeam`, `MapVotingStarted`, `MapVoteCast`, `MapVotingEnded`, `KnifeRoundStarted`, `KnifeRoundWon`, `PickingStartingSideStarted`, `StartingSideChosen`, `TimeoutStarted`, `TimeoutTick`, `TimeoutEnded`, `TimeoutVoteStarted`, `TimeoutVoteCast`, `TimeoutVoteResult`, `SurrenderVoteStarted`, `SurrenderVoteCast`, `SurrenderVoteResult`, `VoteKickStarted`, `VoteKickCast`, `VoteKickResult`, `MatchEnded` — see [Events](Events) |
| **v2.0.0 — Snapshots** | `GetReadyPlayers()`, `IsPlayerReady()`, `GetMinimumReadyPlayers()`, `GetRequireAllConnectedPlayersToBeReady()`, `GetCtCaptain()`, `GetTCaptain()`, `GetCtTeamName()`, `GetTTeamName()`, `GetMatchScore()`, `GetMapVoteTallies()`, `GetVoteableMapDisplayNames()`, `GetMapVoteSecondsRemaining()`, `GetPlayerMapVote()`, `GetActivePickingTeam()`, `GetUnpickedPlayers()`, `GetCurrentPickIndex()`, `GetActiveTimeoutRemainingSeconds()`, `GetActiveTimeoutTeam()`, `GetRemainingTimeoutsCt()`, `GetRemainingTimeoutsT()`, `GetVoteKickTargetCt()`, `GetVoteKickTargetT()`, `GetVoteKickTallyCt()`, `GetVoteKickTallyT()`, `GetActiveSurrenderVoteTeam()`, `GetSurrenderVoteTally()`, `GetLocalizedString()` |
| **v2.0.0 — Suppression** | `SetBuiltInMenusSuppressed()`, `SetBuiltInCenterHtmlSuppressed()`, `AreBuiltInMenusSuppressed()`, `IsBuiltInCenterHtmlSuppressed()` |
| **v2.0.0 — Config getters** | `GetCaptainsEnabled()`, `GetSkipTeamPickingEnabled()`, `GetSkipMapVotingEnabled()`, `GetAllowVolunteerCaptainsEnabled()`, `GetTimeoutDurationSeconds()`, `GetTotalTimeoutsPerTeam()`, `GetDefaultVoteTimeSeconds()` |
| **State Management** | `GetCurrentMatchState()`, `SetMatchState()`, `GetCurrentPluginState()`, `SetPluginState()` |
| **Team Configuration** | `SetCounterTerroristsTeamName()`, `SetTerroristsTeamName()`, `SetCtCaptain()`, `SetTCaptain()` |
| **Match Flow** | `StartWarmup()`, `StartMapVoting()`, `StartTeamPicking()`, `StartKnifeRound()`, `StartMatch()`, `CancelMatch()`, `ChangeMap()` |
| **Timeout & Surrender** | `StartTimeoutCt()`, `StartTimeoutT()`, `StopTimeout()`, `SurrenderCt()`, `SurrenderT()` |
| **Player Management** | `ForceAllPlayersToReady()`, `ForceAllPlayersToUnready()`, `KickNotPlayingPlayers()`, `KickNotPickedPlayers()`, `PreventNewPlayersJoining()` |
| **CT Picked Players** | `GetPickedCtPlayers()`, `AddPlayerToPickedCtPlayers()`, `RemovePlayerFromPickedCtPlayers()` |
| **T Picked Players** | `GetPickedTPlayers()`, `AddPlayerToPickedTPlayers()`, `RemovePlayerFromPickedTPlayers()` |
| **CT Playing Players** | `GetPlayingCtPlayers()`, `AddPlayerToPlayingCtPlayers()`, `RemovePlayerFromPlayingCtPlayers()` |
| **T Playing Players** | `GetPlayingTPlayers()`, `AddPlayerToPlayingTPlayers()`, `RemovePlayerFromPlayingTPlayers()` |
| **Punishment System** | `GetPlayersWaitingForPunishment()`, `AddPlayerToWaitingForPunishmentList()`, `RemovePlayerFromWaitingForPunishmentList()` |

---

## Support & Resources

- **Source Code**: [GitHub Repository](https://github.com/shmitzas/MixScrims-SwiftlyS2)
- **Issue Tracker**: Report bugs or request features on GitHub Issues
- **Documentation**: Full wiki available in repository

For plugin development questions, refer to the [Swiftly Plugin Development Guide](https://github.com/swiftly-solution/swiftly).
