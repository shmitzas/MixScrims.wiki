- [Overview](#overview)
- [Quick-start subscribe example](#quick-start-subscribe-example)
- [Lifecycle events](#lifecycle-events)
  - [`MatchStateChanged`](#matchstatechanged)
  - [`PluginStateChanged`](#pluginstatechanged)
- [Ready system](#ready-system)
  - [`PlayerReadyChanged`](#playerreadychanged)
- [Captains](#captains)
  - [`CaptainAssigned` / `CaptainRemoved`](#captainassigned--captainremoved)
  - [`CaptainAssignedBySlot` / `CaptainRemovedBySlot`](#captainassignedbyslot--captainremovedbyslot)
- [Team picking](#team-picking)
  - [`TeamPickingStarted`](#teampickingstarted)
  - [`PlayerPickedForTeam`](#playerpickedforteam)
- [Map voting](#map-voting)
  - [`MapVotingStarted`](#mapvotingstarted)
  - [`MapVoteCast`](#mapvotecast)
  - [`MapVotingEnded`](#mapvotingended)
- [Knife round + side selection](#knife-round--side-selection)
  - [`KnifeRoundStarted`](#kniferoundstarted)
  - [`KnifeRoundWon`](#kniferoundwon)
  - [`PickingStartingSideStarted`](#pickingstartingsidestarted)
  - [`StartingSideChosen`](#startingsidechosen)
- [Timeout](#timeout)
  - [`TimeoutStarted`](#timeoutstarted)
  - [`TimeoutTick`](#timeouttick)
  - [`TimeoutEnded`](#timeoutended)
  - [`TimeoutVoteStarted` / `TimeoutVoteCast` / `TimeoutVoteResult`](#timeoutvotestarted--timeoutvotecast--timeoutvoteresult)
- [Surrender](#surrender)
  - [`SurrenderVoteStarted` / `SurrenderVoteCast` / `SurrenderVoteResult`](#surrendervotestarted--surrendervotecast--surrendervoteresult)
- [Vote kick](#vote-kick)
  - [`VoteKickStarted`](#votekickstarted)
  - [`VoteKickCast`](#votekickcast)
  - [`VoteKickResult`](#votekickresult)
- [Match end](#match-end)
  - [`MatchEnded`](#matchended)
- [Menu requests](#menu-requests)
  - [`CaptainMenuRequested`](#captainmenurequested)
  - [`VolunteerCaptainMenuRequested`](#volunteercaptainmenurequested)
  - [`MapVoteMenuRequested`](#mapvotemenurequested)
- [Payload record](#payload-record)

MixScrims exposes a set of C# events on `IMixScrims` so consumer plugins can react to state
changes without polling. This page is the reference for every event;
see [API Reference](API-Reference) for the rest of the member surface and [API
Integration](API-Integration) for how it fits together.

## Overview

- All events fire on the **main game thread** as a synchronous side-effect of the state
  mutation that triggered them.
- **Most** events have a matching snapshot query on `IMixScrims`, so a consumer that attaches
  after one fired can catch up without waiting for the next fire.
  See [API Reference — Snapshot queries](API-Reference#snapshot-queries). Six have none:
  the three [menu request](#menu-requests) events, which are transient requests rather
  than state, plus [`MapVotingEnded`](#mapvotingended), [`KnifeRoundWon`](#kniferoundwon)
  and [`StartingSideChosen`](#startingsidechosen), whose results stop being queryable once
  they have fired.
- Unhandled exceptions inside a subscriber are **caught and logged** — a bad handler cannot
  crash MixScrims — but repeatedly-throwing handlers will show up in the plugin log
  as warnings.
- Payloads are plain `Action<...>` delegates. When the natural payload has more than three
  fields, a dedicated record is used instead. Currently only `VoteKickCast` uses a record
  (`VoteKickCastEventArgs`).
- MixScrims does **not** unsubscribe your handlers on plugin unload.
  Subscribe once from `OnAllPluginsLoaded`, which is where availability has settled —
  `UseSharedInterface` / `OnSharedInterfaceInjected` only acquire the reference, and during
  `Load` it is still stale on a hot reload. Unsubscribe explicitly in your `Unload`.

The thread and exception rules above apply to **every** entry on this page and are not restated
per event. Per-member thread rules are in [API Reference —
Thread affinity](API-Reference#thread-affinity).

---

## Quick-start subscribe example

Acquire `_mixScrims` first — see [API Integration — Acquire the contract
safely](API-Integration#acquire-the-contract-safely), which is the only safe way to do it.
Then subscribe:

```csharp
using Microsoft.Extensions.Logging;
using MixScrims.Contract;
using SwiftlyS2.Shared;
using SwiftlyS2.Shared.Players;   // IPlayer, Team
using SwiftlyS2.Shared.Plugins;   // BasePlugin

public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;

    public MyPlugin(ISwiftlyCore core) : base(core) { }

    // Load and Unload are abstract on BasePlugin, so both must be overridden.
    public override void Load(bool hotReload)
    {
        // Names no contract type: acquisition happens in UseSharedInterface /
        // OnSharedInterfaceInjected, and the field is still stale here on a hot reload.
    }

    public override void OnAllPluginsLoaded() => SubscribeMixScrimsEvents();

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

    // The three handlers wired above are defined in the section covering their event.

    // Your own UI entry points, stubbed so the handlers below compile as written.
    // Real implementations: Replacing the Built-in UI.
    private void ShowMyCaptainPicker(IPlayer admin, Team? side) { }
    private void ShowMySideChooser(ulong steamId) { }
    private void OpenMapVoteMenu(ulong steamId) { }
}
```

Every **handler** example below belongs to that same class and is defined exactly once, so
dropping them into the class above yields one file that compiles against
`MixScrims.Contract`. The one-line `event …;` blocks and the
[payload record](#payload-record) are not part of that file: they are the contract's own
declarations, reproduced for reference, and a consumer never writes them.

---

## Lifecycle events

### `MatchStateChanged`

```csharp
event Action<MatchState, MatchState>? MatchStateChanged;
```

Fires when the match state transitions between two distinct `MatchState` values.
Every transition raises it — none is silent. Not fired on no-op transitions.

```csharp
private void OnMatchStateChanged(MatchState oldState, MatchState newState)
{
    if (newState == MatchState.Match)
        Core.Logger.LogInformation("Match is live.");

    // Several phases can be left without raising their own result event, so this
    // is also the teardown trigger for any phase UI you opened.
    if (oldState == MatchState.MapVoting)
        Core.Logger.LogInformation("Map voting left; clear any vote UI here.");
}
```

**Snapshot pair:** `GetCurrentMatchState()`

### `PluginStateChanged`

```csharp
event Action<PluginState, PluginState>? PluginStateChanged;
```

Fires when the plugin operational mode changes between `Production` and `Staging`.
Not fired on no-op transitions.

```csharp
private void OnPluginStateChanged(PluginState oldState, PluginState newState)
{
    // Staging is the mode to gate anything that writes outside the server on,
    // so re-read it here rather than once at load.
    bool reportResults = newState == PluginState.Production;
    Core.Logger.LogInformation("Plugin {Old} -> {New}, reporting={Reporting}",
        oldState, newState, reportResults);
}
```

**Snapshot pair:** `GetCurrentPluginState()`

---

## Ready system

### `PlayerReadyChanged`

```csharp
event Action<ulong /* steamId */, bool /* isReady */>? PlayerReadyChanged;
```

Fires when a player's ready status changes during `Warmup` or `MapChosen`.
Bots in TestMode are treated as implicitly ready and never fire this event.
Fires once per player during `!forceready` / `!forceunready`.

```csharp
private void OnPlayerReadyChanged(ulong steamId, bool isReady)
{
    if (_mixScrims == null) return;

    int ready = _mixScrims.GetEffectiveReadyCount();
    int required = _mixScrims.GetPlayersRequiredToStart();
    Core.Logger.LogInformation("{SteamId} ready={IsReady} ({Ready}/{Required})",
        steamId, isReady, ready, required);
}
```

**Snapshot pair:** `GetReadyPlayers()`, `IsPlayerReady(steamId)`

For a ready *counter*, use `GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()` instead —
bots are never in `GetReadyPlayers()`. See [Ready system](API-Reference#ready-system).

---

## Captains

### `CaptainAssigned` / `CaptainRemoved`

```csharp
event Action<Team, ulong /* newCaptainSteamId */>? CaptainAssigned;
event Action<Team, ulong /* oldCaptainSteamId */>? CaptainRemoved;
```

Fires whenever a captain slot is filled or vacated. If a captain is replaced, `CaptainRemoved`
fires FIRST for the outgoing player, then `CaptainAssigned` fires for the incoming one.
No-op assignments (same SteamID on the same team) don't refire either event.

> **Neither fires for a bot captain.** Both are gated on a non-zero SteamID and every bot reads
> `0`. Use the slot-keyed pair below.

```csharp
private void OnCaptainAssigned(Team team, ulong newCaptainSteamId)
    => Core.Logger.LogInformation("{Team} captain is now {SteamId}", team, newCaptainSteamId);

private void OnCaptainRemoved(Team team, ulong oldCaptainSteamId)
{
    // A replacement raises Removed before Assigned, so re-read the slot instead
    // of treating this as "the team now has no captain".
    ulong? current = team == Team.CT
        ? _mixScrims?.GetCtCaptain()
        : _mixScrims?.GetTCaptain();

    Core.Logger.LogInformation("{Team} captain {Old} left; slot now {Current}",
        team, oldCaptainSteamId, current);
}
```

**Snapshot pair:** `GetCtCaptain()`, `GetTCaptain()`

### `CaptainAssignedBySlot` / `CaptainRemovedBySlot`

```csharp
event Action<Team, int /* newCaptainSlot */>? CaptainAssignedBySlot;
event Action<Team, int /* oldCaptainSlot */>? CaptainRemovedBySlot;
```

Slot-keyed companions carrying `IPlayer.PlayerID`, which identifies bots and humans alike.
Same ordering rule: on a replacement, `CaptainRemovedBySlot` fires
before `CaptainAssignedBySlot`. A re-assignment that lands on the same slot refires neither.

These fire for **every** captain change, humans included, so a consumer that needs bot captains
should subscribe to this pair **instead of** the SteamID one rather than alongside it —
taking both delivers a human captain twice.

```csharp
private void OnCaptainAssignedBySlot(Team team, int slot)
{
    // The slot alone is not renderable, and resolving it reads native state, so
    // this handler is game-thread only.
    string name = Core.PlayerManager.GetPlayer(slot)?.Name ?? $"#{slot}";
    Core.Logger.LogInformation("{Team} captain is now {Name}", team, name);
}
```

**Snapshot pair:** `GetCtCaptainSlot()`, `GetTCaptainSlot()`

---

## Team picking

### `TeamPickingStarted`

```csharp
event Action<Team /* startingTeam */>? TeamPickingStarted;
```

Fires once at the start of the `PickingTeam` phase, after the coin toss picks which captain
goes first.

It fires at phase entry, which is **about three seconds before the built-in pick menu opens** —
that menu waits for the round the phase restarts into, so captains pick after respawning.
A replacement UI opening on this event therefore appears during the restart.
Open it from the `round_start` that follows if you want the same timing.

```csharp
private void OnTeamPickingStarted(Team startingTeam)
{
    // Re-read the turn on the next tick rather than trusting the payload alone:
    // a captain disconnect restarts the draft and raises this again.
    Core.Scheduler.NextTick(() =>
    {
        Team? turn = _mixScrims?.GetActivePickingTeam();
        Core.Logger.LogInformation("Draft open: starting={Starting} turn={Turn}",
            startingTeam, turn);
    });
}
```

**Snapshot pair:** `GetActivePickingTeam()`

### `PlayerPickedForTeam`

```csharp
event Action<Team, ulong /* pickedSteamId */, int /* pickIndex */>? PlayerPickedForTeam;
```

Fires whenever a player is added to a picked-team roster.
`pickIndex` is the 1-based sequence within the whole picking phase;
captains' implicit self-picks occupy indices 1 and 2.

> **`pickedSteamId` is `0` for a bot** and cannot identify the pick.
> Treat it as a "re-read the pool" trigger: `GetUnpickedPlayerSlots()` is slot-keyed,
> includes bots, and is already updated when this fires.

```csharp
private void OnPlayerPickedForTeam(Team team, ulong pickedSteamId, int pickIndex)
{
    if (_mixScrims == null) return;

    IReadOnlyList<int> stillPickable = _mixScrims.GetUnpickedPlayerSlots();
    Core.Logger.LogInformation("Pick {Index} went to {Team}; {Left} left in the pool",
        pickIndex, team, stillPickable.Count);
}
```

**Snapshot pair:** `GetPickedCtPlayers()`, `GetPickedTPlayers()`, `GetCurrentPickIndex()`,
`GetUnpickedPlayers()`, `GetUnpickedPlayerSlots()`

---

## Map voting

### `MapVotingStarted`

```csharp
event Action<IReadOnlyList<string> /* mapDisplayNames */, int /* deadlineSeconds */>? MapVotingStarted;
```

Fires once when a map vote opens, in either mode. `mapDisplayNames` are in menu order;
`deadlineSeconds` mirrors `DefaultVoteTimeSeconds`, or the length passed
to [`StartDeferredMapVote()`](API-Reference#startdeferredmapvote).

```csharp
private readonly List<string> _ballot = [];

private void OnMapVotingStarted(IReadOnlyList<string> mapDisplayNames, int deadlineSeconds)
{
    // Cache the ballot: MapVoteMenuRequested can arrive with no MapVotingStarted
    // before it, when your plugin attached mid-vote.
    _ballot.Clear();
    _ballot.AddRange(mapDisplayNames);

    Core.Logger.LogInformation("Vote open: {Count} maps, {Seconds}s",
        _ballot.Count, deadlineSeconds);
}
```

**Snapshot pair:** `GetVoteableMapDisplayNames()`, `GetMapVoteSecondsRemaining()`

> **A deferred vote raises this with no `MatchStateChanged`**, because it takes no state.
> Key your vote UI off this event,
> and off [`IsDeferredMapVoteRunning()`](API-Reference#map-voting) when hydrating mid-vote.

### `MapVoteCast`

```csharp
event Action<ulong /* voterSteamId */, string /* mapDisplayName */, string? /* previousMapDisplayName */>? MapVoteCast;
```

Fires whenever a player casts (or changes) a map vote. `previousMapDisplayName` is null
on first vote, populated on `!revote` / menu re-pick.

```csharp
private void OnMapVoteCast(ulong voterSteamId, string mapDisplayName, string? previousMapDisplayName)
{
    if (_mixScrims == null) return;

    // The tally is already current here, so read it rather than incrementing a
    // count of your own — a re-vote moves two entries, not one.
    _mixScrims.GetMapVoteTallies().TryGetValue(mapDisplayName, out int votes);
    Core.Logger.LogInformation("{Voter}: {Previous} -> {Map}, now on {Votes}",
        voterSteamId, previousMapDisplayName ?? "nothing", mapDisplayName, votes);
}
```

**Snapshot pair:** `GetMapVoteTallies()`, `GetPlayerMapVote(steamId)`

### `MapVotingEnded`

```csharp
event Action<string /* winningMapDisplayName */, int /* winningVoteCount */>? MapVotingEnded;
```

Fires once when the map vote closes. `winningVoteCount` is 0 when the winner was picked
at random due to zero votes.

```csharp
private string? _deferredWinner;

private void OnMapVotingEnded(string winningMapDisplayName, int winningVoteCount)
{
    _ballot.Clear();

    // A deferred vote changes no state and loads no map, so store the winning map
    // and apply it yourself later, typically with ChangeMapAfterMatch().
    _deferredWinner = winningMapDisplayName;

    Core.Logger.LogInformation("Winner {Map} with {Votes} votes",
        winningMapDisplayName, winningVoteCount);
}
```

> **This fires only when a vote actually picks a map.** Tear down on `MatchStateChanged`
> leaving `MatchState.MapVoting` as well:
>
> - Every other exit — auto-reset on leave, `!mix_reset`, an admin `!map`, no maps configured —
>   raises nothing, so a UI torn down only here stays on screen for the rest of the map.
> - The winning path sets `MapChosen` *before* raising this event, so defer that teardown
>   briefly or it kills the results display.

> **For a [deferred vote](API-Reference#startdeferredmapvote) this is the only signal**,
> and the state is untouched — no `MapChosen`, no map load. It fires exactly once:
> at the deadline, or **inline**
> from [`EndDeferredMapVote()`](API-Reference#enddeferredmapvote), so a handler that stores the
> winning map has already run by the time that call returns.

---

## Knife round + side selection

### `KnifeRoundStarted`

```csharp
event Action? KnifeRoundStarted;
```

Fires once when the plugin transitions into `MatchState.KnifeRound`.

Out of [`StartKnifeRound()`](API-Reference#startkniferound) that is at the *top* of the call,
roughly two seconds before the round actually restarts and players spawn into it.
Treat it as "a knife round is being set up", and hang anything that needs live players off a
CS2 round event instead.

```csharp
private void OnKnifeRoundStarted()
{
    // No payload, and nobody has spawned yet — so this is a "set up the knife
    // round" signal, not a point at which players can be touched.
    MatchState state = _mixScrims?.GetCurrentMatchState() ?? MatchState.Reset;
    Core.Logger.LogInformation("Knife round being set up (state={State})", state);
}
```

**Snapshot pair:** `GetCurrentMatchState()` — `MatchState.KnifeRound` is
the state this announces.

### `KnifeRoundWon`

```csharp
event Action<Team /* winningTeam */>? KnifeRoundWon;
```

Fires when the knife round is decided. A knife round that ends on the clock, or in a draw,
still raises it — with a winner MixScrims picked at random.

**Not raised at all while [phase progression is
held](API-Reference#setphaseprogressionheld--isphaseprogressionheld)**, along
with `PickingStartingSideStarted` and `StartingSideChosen`: the consumer owns the knife result
in that mode, and MixScrims resolves nothing.

```csharp
private void OnKnifeRoundWon(Team winningTeam)
{
    if (_mixScrims == null) return;

    // With captains disabled there is no PickingStartingSideStarted to wait for,
    // so this is the only signal that the side choice is now open.
    bool teamVotes = !_mixScrims.GetCaptainsEnabled();
    Core.Logger.LogInformation("{Winner} won the knife round; teamVote={TeamVotes}",
        winningTeam, teamVotes);
}
```

### `PickingStartingSideStarted`

```csharp
event Action<ulong /* winningCaptainSteamId */>? PickingStartingSideStarted;
```

Fires when the winning captain's side-selection menu opens.
**Does not fire** when `DisableCaptains` is true — subscribe to `StartingSideChosen` instead in
that mode.

Drive the prompt from the snapshot as well as the event. It fires once and is skipped outright
when the captain's player reference is stale, so an event-only consumer can miss the phase
permanently. See [`ChooseStartingSide`](API-Reference#choosestartingside).

```csharp
private void OnPickingStartingSideStarted(ulong winningCaptainSteamId)
{
    // Prompt idempotently: MatchStateChanged(_, PickingStartingSide) has to open
    // the same prompt, for the case where this event is skipped entirely.
    ulong? picker = _mixScrims?.GetStartingSidePicker();
    Core.Logger.LogInformation("Side pick open for {Captain} (snapshot={Picker})",
        winningCaptainSteamId, picker);
}
```

**Snapshot pair:** `GetStartingSidePicker()`

### `StartingSideChosen`

```csharp
event Action<Team /* keepSide */>? StartingSideChosen;
```

Fires when the winning team's post-swap side is decided.
`keepSide` is the side the winning team plays for the rest of the match.

- **Captain path:** fires from `StayStartingSides` / `SwitchStartingSides` based
  on the captain's choice.
- **Team-vote path (`DisableCaptains`):** fires from the same helper based on the winning
  team's majority vote.

```csharp
private void OnStartingSideChosen(Team keepSide)
{
    if (_mixScrims == null) return;

    // keepSide is the side the winners hold for the rest of the match, so the
    // matching name getter is the one keyed on that side.
    string winnerName = keepSide == Team.CT
        ? _mixScrims.GetCtTeamName()
        : _mixScrims.GetTTeamName();

    Core.Logger.LogInformation("Winners stay {Side} as {Name}", keepSide, winnerName);
}
```

**Snapshot pair:** none — nothing on the contract reports which side the knife winner kept,
so this is the sixth event on the [no-pair list](#overview). `GetMatchScore()` returns
`(Ct, T)` and `GetStartingSidePicker()` returns the captain who was entitled to choose, going
null once they have; neither recovers `keepSide`. Cache the payload if you need it later.

---

## Timeout

### `TimeoutStarted`

```csharp
event Action<Team, int /* durationSeconds */>? TimeoutStarted;
```

Fires when a timeout actually goes live. Queued timeouts fire this event when they eventually
run, not when they get queued.

```csharp
private Team? _timeoutTeam;
private int _timeoutRemaining;

private void OnTimeoutStarted(Team team, int durationSeconds)
{
    // Cache both: a HUD entity respawn has to be repainted from somewhere, and
    // the payload is gone by then.
    _timeoutTeam = team;
    _timeoutRemaining = durationSeconds;

    Core.Logger.LogInformation("{Team} timeout for {Seconds}s", team, durationSeconds);
}
```

**Snapshot pair:** `GetActiveTimeoutTeam()`, `GetActiveTimeoutRemainingSeconds()`

### `TimeoutTick`

```csharp
event Action<int /* remainingSeconds */>? TimeoutTick;
```

Fires once per second while a timeout is active, counting down from the timeout duration to 1.
Does NOT fire at 0 — `TimeoutEnded` handles the transition.

```csharp
private void OnTimeoutTick(int remainingSeconds)
{
    // Cache it: a HUD entity respawn mid-timeout has to be repainted from
    // somewhere, and the next tick is up to a second away.
    _timeoutRemaining = remainingSeconds;

    if (remainingSeconds % 10 == 0)
        Core.Logger.LogInformation("Timeout: {Seconds}s left", remainingSeconds);
}
```

**Snapshot pair:** `GetActiveTimeoutRemainingSeconds()`

### `TimeoutEnded`

```csharp
event Action<Team /* endedTeam */>? TimeoutEnded;
```

Fires when the active timeout ends. Fires regardless of whether the plugin proceeds directly
to another queued timeout or resumes the match.

```csharp
private void OnTimeoutEnded(Team endedTeam)
{
    // The payload is the only thing that still names the team: both snapshot
    // reads already report "no timeout" by the time this fires.
    _timeoutTeam = null;
    _timeoutRemaining = 0;

    Core.Logger.LogInformation("{Team} timeout over; {Ct}/{T} left",
        endedTeam, _mixScrims?.GetRemainingTimeoutsCt(), _mixScrims?.GetRemainingTimeoutsT());
}
```

**Snapshot pair:** `GetActiveTimeoutTeam()`, `GetActiveTimeoutRemainingSeconds()` —
both read "no timeout" (null, `0`) once it has ended, so they tell a late attacher the phase is
over but not which team held it.

### `TimeoutVoteStarted` / `TimeoutVoteCast` / `TimeoutVoteResult`

```csharp
event Action<Team>? TimeoutVoteStarted;
event Action<ulong /* voterSteamId */, bool /* voteYes */, Team>? TimeoutVoteCast;
event Action<Team, bool /* passed */>? TimeoutVoteResult;
```

Fires around the timeout-vote menu flow. The caller's implicit YES vote is fired through
`TimeoutVoteCast` immediately after `TimeoutVoteStarted` — you never have to reconstruct the
initial `1` yes from the started event.

```csharp
private int _timeoutVoteYes;

private void OnTimeoutVoteStarted(Team team)
{
    // Start at zero: the opener's implicit YES arrives as its own
    // TimeoutVoteCast straight after this, so seeding 1 would double it.
    _timeoutVoteYes = 0;
    Core.Logger.LogInformation("{Team} timeout vote open for {Seconds}s",
        team, _mixScrims?.GetDefaultVoteTimeSeconds());
}

private void OnTimeoutVoteCast(ulong voterSteamId, bool voteYes, Team team)
{
    // This is the one vote family with no tally getter, so the count has to be
    // kept here — and shrunk yourself when an eligible voter disconnects.
    if (voteYes) _timeoutVoteYes++;
    Core.Logger.LogInformation("{Team}: {Voter} voted {Vote}, {Yes} yes so far",
        team, voterSteamId, voteYes, _timeoutVoteYes);
}
```

**Snapshot pair:** nothing reads the vote itself — there is no tally getter and no "a vote is
open" flag, which is why the handler above keeps its own count.
`GetRemainingTimeoutsCt()` / `GetRemainingTimeoutsT()` and
`GetCurrentMatchState() == MatchState.Timeout` answer only what a passing vote *produced* — a
timeout running, or one already spent. Neither distinguishes that from a `StartTimeoutCt()`
driver call or the ≤2-player auto-pass that skips the vote outright, and neither says anything
while a vote is still open.

---

## Surrender

### `SurrenderVoteStarted` / `SurrenderVoteCast` / `SurrenderVoteResult`

```csharp
event Action<Team>? SurrenderVoteStarted;
event Action<ulong /* voterSteamId */, bool /* voteYes */, Team>? SurrenderVoteCast;
event Action<Team, bool /* passed */>? SurrenderVoteResult;
```

Same shape as the timeout vote family. The caller's implicit YES fires through
`SurrenderVoteCast` immediately after `SurrenderVoteStarted`.
On a passing vote, the plugin proceeds through its normal reset flow; no separate "surrendered"
event is fired.

**`*VoteStarted` is only raised once a ballot is actually going to open.** The small-team
auto-pass (`AutoPassTeamSize`) and the "nobody on the team" bail both return before it, so a
started event is always followed by a matching `*VoteResult` and a consumer's ballots can never
be stranded open. It also means `GetSurrenderVoteTally()` already reports its final `Eligible`
by the time the started event lands, so the implicit YES arriving next reads as `1/N` rather
than `1/1`. The same holds for the timeout vote.

A disconnect can resolve the vote on its own: the set of eligible voters is re-sized against
the remaining team, so the last outstanding voter leaving fires `SurrenderVoteResult` there and
then rather than at timer expiry. The same holds for `TimeoutVoteResult`.

> **Thread affinity.** These three families (`Timeout*`, `Surrender*`, `VoteKick*`) are the only
> events raised straight out of a player chat command, so unlike the state-transition events they
> can arrive off the game thread. Marshal before touching menus, HUDs or entities — see
> [Thread affinity](API-Reference#thread-affinity).

```csharp
private void OnSurrenderVoteResult(Team team, bool passed)
{
    // There is no separate "surrendered" event — a pass runs straight into
    // MixScrims' reset flow, so this is the only signal either outcome produces.
    Core.Logger.LogInformation("{Team} surrender vote {Outcome}",
        team, passed ? "passed" : "failed");
}
```

**Snapshot pair:** `GetActiveSurrenderVoteTeam()`, `GetSurrenderVoteTally()`

---

## Vote kick

### `VoteKickStarted`

```csharp
event Action<Team, ulong /* targetSteamId */, ulong /* initiatorSteamId */>? VoteKickStarted;
```

Fires when a vote kick opens. Fires only once even when both CT and T can run a vote
simultaneously (each side gets its own event). A server-wide vote kick carries `Team.None`;
see [API Reference](API-Reference#server-wide-vote-kick).

```csharp
private void OnVoteKickStarted(Team team, ulong targetSteamId, ulong initiatorSteamId)
{
    if (_mixScrims == null) return;

    // Team.None is the server-wide vote, which is put to every human rather than
    // one side — so it is also the only one with its own target getter.
    ulong? target = team == Team.None
        ? _mixScrims.GetVoteKickTargetServerWide()
        : team == Team.CT ? _mixScrims.GetVoteKickTargetCt() : _mixScrims.GetVoteKickTargetT();

    Core.Logger.LogInformation("Vote kick ({Team}) on {Target} by {Initiator}; snapshot={Snapshot}",
        team, targetSteamId, initiatorSteamId, target);
}
```

**Snapshot pair:** `GetVoteKickTargetCt()`, `GetVoteKickTargetT()`,
`GetVoteKickTargetServerWide()` — the target is recoverable, the initiator is not exposed.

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

The running tally in the payload lets consumers render a progress bar without a separate
snapshot read. `EligibleVotes` is the **pass threshold**, and the two vote
scopes report it differently:

- **Team vote:** the number of eligible voters, which is also the threshold, because a team
  vote has to be unanimous.
- **Server-wide vote:** the computed YES count needed to pass.
  The number of eligible voters is not exposed.

```csharp
private void OnVoteKickCast(VoteKickCastEventArgs e)
{
    // EligibleVotes is the pass threshold, so it is what a progress bar counts
    // towards — not the number of eligible voters.
    Core.Logger.LogInformation("Vote kick {Team}: {Yes}/{Needed} yes, {Cast} cast",
        e.Team, e.CurrentYesCount, e.EligibleVotes, e.CurrentTotalCast);
}
```

**Snapshot pair:** `GetVoteKickTallyCt()`, `GetVoteKickTallyT()`,
`GetVoteKickTallyServerWide()`

### `VoteKickResult`

```csharp
event Action<Team, bool /* passed */>? VoteKickResult;
```

Fires when a vote kick resolves. A passing vote is followed by the target player getting
kicked. Also fires with `passed: false` when the target disconnects mid-vote —
there is nothing left to kick — and with `passed: true` when a disconnect leaves the remaining
eligible voters already unanimous. In a server-wide vote a disconnect re-sizes the set of
eligible voters and so re-derives the threshold, which can resolve the vote either way.

```csharp
private void OnVoteKickResult(Team team, bool passed)
{
    // Reached by three routes — the tally landing, the target disconnecting, and
    // a voter leaving — so tear the vote UI down here rather than on a tally.
    Core.Logger.LogInformation("Vote kick ({Team}) {Outcome}",
        team, passed ? "passed" : "failed");
}
```

**Snapshot pair:** `GetVoteKickTargetCt()`, `GetVoteKickTargetT()`, `GetVoteKickTallyCt()`,
`GetVoteKickTallyT()`, `GetVoteKickTargetServerWide()`, `GetVoteKickTallyServerWide()`

---

## Match end

### `MatchEnded`

```csharp
event Action<Team /* winningTeam */, int /* ctScore */, int /* tScore */>? MatchEnded;
```

Fires once when the competitive match ends via CS2's `EventCsWinPanelMatch`.
Scores are read from `Core.Game.MatchData.CTScoreTotal` and `TerroristScoreTotal`;
winner is derived from the higher score. A draw (equal scores) yields `Team.None` and CT-first
score ordering.

`MatchState.Ended` is set just before this fires, so `MatchStateChanged(Match, Ended)` arrives
first; either one tells you the match is over. It fires whether or not [phase progression is
held](API-Reference#setphaseprogressionheld--isphaseprogressionheld).
What the hold suppresses is the reset ten seconds later.

```csharp
private void OnMatchEnded(Team winningTeam, int ctScore, int tScore)
{
    Core.Logger.LogInformation("Final {Ct}:{T}, winner {Winner}",
        ctScore, tScore, winningTeam);

    // With progression held, Ended is a dead end until you move the match on.
    if (_deferredWinner is { } nextMap)
        Core.Scheduler.NextTick(() => { _mixScrims?.ChangeMapAfterMatch(nextMap); });
}
```

**Snapshot pair:** `GetMatchScore()`

---

## Menu requests

MixScrims owns the `!captain` and `!volunteer_captain` chat commands — argument parsing plus
the `managemix` permission gate on `!captain`. A consumer plugin cannot re-register those names
without a command collision, so MixScrims **announces the request** and does not handle the
command itself.

**Both events do nothing unless built-in menus are suppressed.** With suppression off,
MixScrims handles the command itself exactly as it always has and neither event fires.
Turn suppression on via `SetBuiltInMenusSuppressed(true)` or the `SuppressBuiltInMenus` config
flag — see [API Reference — Presentation suppression](API-Reference#presentation-suppression).

These three are **transient requests rather than state changes**, so they have no snapshot
pair. They are not the only events without one — see the [Overview](#overview) for the other
three, which lack a pair for the opposite reason: they report a result that stops being
queryable the moment it has fired. If your plugin loads after a request fired,
the player simply retypes the command.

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

`side` is the parsed team for `!captain ct` / `!captain t`, or `null` for the **bare**
`!captain` form (which is only accepted while suppression is on — see [Commands](Commands)).
A `null` side means your picker should ask for the team as well as the player.

Finish the flow with `SetCtCaptain(steamId)` / `SetTCaptain(steamId)`.
`!captain` is an admin override, so the admin-force setters are the correct pair here.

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

Fires when a player runs `!volunteer_captain` and the sender is valid, `DisableCaptains` is
`false`, the match state is `Warmup` / `MapLoading` / `MapChosen`, any supplied argument
parsed, and `SuppressBuiltInMenus` is on. `side` follows the same rule as above.

Finish the flow with [`VolunteerAsCaptain(steamId, team)`](API-Reference#volunteerascaptain),
not `SetCtCaptain` / `SetTCaptain`. The volunteer [driver](API-Integration#glossary) runs the
`AllowVolunteerCaptains` check, the slot-already-taken check and the already-a-captain check,
and messages the player in MixScrims' own localized strings when one fails.
The force setters skip all of that.

When `side` is non-null your handler can forward immediately, reproducing the unsuppressed
behaviour in one line:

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

Fires when a player runs `!revote`, the sender is valid, the match state is `MapVoting`,
and `SuppressBuiltInMenus` is on.

Without a handler `!revote` is a **silent no-op** under suppression — the built-in vote menu is
gated off and nothing replaces it. If your consumer closes each player's vote menu once they
cast (recommended, so a tally HUD sharing the anchor can show), this event is the only
way back in.

Finish the flow with [`CastMapVote(steamId, mapDisplayName)`](API-Reference#castmapvote).
MixScrims records the previous pick and raises `MapVoteCast` with it, so re-votes move the
tally correctly.

```csharp
private void OnMapVoteMenuRequested(ulong steamId)
{
    // NextTick: the command is still on the stack when this fires.
    Core.Scheduler.NextTick(() => OpenMapVoteMenu(steamId));
}
```

This is the one open path that can arrive **without** a preceding `MapVotingStarted` —
a consumer that attached mid-vote has no map list cached.
Re-read it from `GetVoteableMapDisplayNames()` (which returns the maps currently up for vote,
not the full map pool) instead of no-opping on an empty cache.

---

## Payload record

Only one event carries a dedicated payload record — the rest stay on plain
`Action<...>` delegates.

That record is `VoteKickCastEventArgs`, declared by the contract in the `MixScrims.Contract`
namespace and shown in full under [`VoteKickCast`](#votekickcast), which is also where
`EligibleVotes` is explained: it is the pass threshold, and the two vote scopes derive it
differently. It is the contract's type, so a consumer never declares it — just
`using MixScrims.Contract;`.

---

**Related pages:** [API Reference](API-Reference) — every other member ·
[Controlling Match Flow](Controlling-Match-Flow) — driving votes, picks and sides ·
[Replacing the Built-in UI](Replacing-The-Built-In-UI) — rendering the prompts yourself
