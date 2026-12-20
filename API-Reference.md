# API Reference

Every member of `IMixScrims`. Key: `MixScrims.API`. See [API Integration](API-Integration) to attach, and [Replacing the Built-in UI](Replacing-The-Built-In-UI) to draw the menus yourself.

The contract only grows: a plugin built against an older `MixScrims.Contract.dll` keeps working with a newer MixScrims.

---

## Thread affinity

Most members read live player state, so they must run on the game thread. Off it, the server crashes instead of throwing.

| Members | Game thread |
|---------|-------------|
| Everything not listed below | **Required** |
| `GetMapVoteTallies`, `GetVoteableMapDisplayNames`, `GetConfiguredMapPool`, `GetMapVoteSecondsRemaining` | Not required |
| `SetBuiltInMenusSuppressed`, `SetBuiltInCenterHtmlSuppressed`, `AreBuiltInMenusSuppressed`, `IsBuiltInCenterHtmlSuppressed`, `SetPhaseProgressionHeld`, `IsPhaseProgressionHeld`, `SetNextPickingTeam`, `GetNextPickingTeam` | Not required, and do not defer them: a write a tick late misses the decision it was meant to change |

Events are raised synchronously, on whichever thread made the change. `TimeoutVote*`, `SurrenderVote*` and `VoteKick*` can come straight from a chat command, off the game thread, and a member you call off it raises its events there too. A handler that touches the game checks `Core.IsGameThread` and uses `Core.Scheduler.NextTick` otherwise; a missed one shows up as a menu that never opens, because a throwing handler is logged at Warning and skipped.

Keep an `IPlayer` no longer than the tick you got it on. Keep its `PlayerID` and look the player up again.

---

## Types

```csharp
public enum MatchState
{
    Ended, KnifeRound, MapChosen, MapLoading, MapVoting, Match,
    PickingStartingSide, PickingTeam, Timeout, Reset, Warmup
}

public enum PluginState { Staging, Production }   // Staging = TestMode on

public sealed record MapPoolEntry(string Name, string Id)
{
    public bool IsWorkshop { get; }   // derived from Id
}

public sealed record VoteKickCastEventArgs(
    Team Team, ulong VoterSteamId, bool VoteYes,
    int CurrentYesCount, int CurrentTotalCast, int EligibleVotes);
```

The phase behind each `MatchState`: [Match Flow](Match-Flow#phases). `Team` is SwiftlyS2's; MixScrims uses `CT`, `T`, and `None` for a draw or a server-wide vote kick.

SteamIDs are SteamID64, and every bot reads `0`. The `…Slot` members use `IPlayer.PlayerID` instead, which tells bots apart.

---

## Events

| Event | Signature | Raised when |
|-------|-----------|-------------|
| `MatchStateChanged` | `Action<MatchState, MatchState>` | The state changes: old, new |
| `PluginStateChanged` | `Action<PluginState, PluginState>` | Production and Staging swap: old, new |
| `PlayerReadyChanged` | `Action<ulong, bool>` | A player readies, unreadies or leaves while ready |
| `CaptainAssigned` / `CaptainRemoved` | `Action<Team, ulong>` | A captain slot fills or empties. On a replacement, removed comes first. Never for a bot |
| `CaptainAssignedBySlot` / `CaptainRemovedBySlot` | `Action<Team, int>` | The same by slot (`IPlayer.PlayerID`), bots included. On a replacement, removed comes first |
| `TeamPickingStarted` | `Action<Team>` | Team picking opens, with the team that picks first |
| `PlayerPickedForTeam` | `Action<Team, ulong, int>` | A player is picked: team, SteamID, 1-based pick number. Captains are picks 1 and 2 |
| `MapVotingStarted` | `Action<IReadOnlyList<string>, int>` | A map vote opens: map names in menu order, seconds |
| `MapVoteCast` | `Action<ulong, string, string?>` | A map vote is cast or changed: voter, map, previous map |
| `MapVotingEnded` | `Action<string, int>` | A map vote ends: winner, its votes. `0` = drawn at random |
| `KnifeRoundStarted` | `Action` | The knife round starts, about 2 s before players spawn |
| `KnifeRoundWon` | `Action<Team>` | The knife round is decided |
| `PickingStartingSideStarted` | `Action<ulong>` | The winning captain's choice opens. Not with captains disabled or a bot captain |
| `StartingSideChosen` | `Action<Team>` | The side the knife-round winners start on is settled |
| `TimeoutStarted` | `Action<Team, int>` | A timeout goes live: team, seconds |
| `TimeoutTick` | `Action<int>` | Every second of a timeout, counting down to 1 |
| `TimeoutEnded` | `Action<Team>` | A timeout ends |
| `TimeoutVoteStarted` / `SurrenderVoteStarted` | `Action<Team>` | A ballot opens. Not for a team small enough to skip it |
| `TimeoutVoteCast` / `SurrenderVoteCast` | `Action<ulong, bool, Team>` | A vote: voter, Yes, team. The caller's own Yes follows `…Started` at once |
| `TimeoutVoteResult` / `SurrenderVoteResult` | `Action<Team, bool>` | The ballot closes: team, passed |
| `VoteKickStarted` | `Action<Team, ulong, ulong>` | A vote kick opens: team, target, caller |
| `VoteKickCast` | `Action<VoteKickCastEventArgs>` | A vote kick vote, with the running tally |
| `VoteKickResult` | `Action<Team, bool>` | A vote kick closes: team, passed |
| `MatchEnded` | `Action<Team, int, int>` | The match ends: winner, CT score, T score |
| `CaptainMenuRequested` | `Action<ulong, Team?>` | `!captain` while menus are suppressed: admin, side or `null` |
| `VolunteerCaptainMenuRequested` | `Action<ulong, Team?>` | `!volunteer_captain` while menus are suppressed: player, side or `null` |
| `MapVoteMenuRequested` | `Action<ulong>` | A player is due the map vote menu while menus are suppressed: when the vote opens, on joining during it, on `!revote` |

- Nothing is replayed. A plugin that attaches late reads the current state from the members below.
- `MatchEnded` arrives after the state is already `Ended`, while the scores are still readable.
- Bot votes count, but raise no `…Cast`.
- `StartingSideChosen` is not raised when nobody chooses: an empty team vote, or a winning captain who left.
- MixScrims does not unsubscribe you. Remove every handler in your `Unload`.

---

## Match state

| Member | Description |
|--------|-------------|
| `MatchState GetCurrentMatchState()` | The current state |
| `void SetMatchState(MatchState state)` | Sets the state and nothing else: no cfg, no menus, no round restart |
| `PluginState GetCurrentPluginState()` | Production or Staging |
| `void SetPluginState(PluginState state)` | Sets it until the next `config.jsonc` save, which re-derives it from `TestMode` |

---

## Ready-up

| Member | Description |
|--------|-------------|
| `IReadOnlyList<ulong> GetReadyPlayers()` | Ready players. Never bots |
| `int GetEffectiveReadyCount()` | Ready count as MixScrims counts it, bots included while `TestMode` is on |
| `int GetPlayersRequiredToStart()` | The count `GetEffectiveReadyCount()` must reach, for the players connected now |
| `int GetMinimumReadyPlayers()` | `MinimumReadyPlayers` |
| `bool GetRequireAllConnectedPlayersToBeReady()` | `RequireAllConnectedPlayersToBeReady` |
| `bool IsPlayerReady(ulong steamId)` | Whether the player is ready |
| `void ForceAllPlayersToReady()` / `ForceAllPlayersToUnready()` | `!forceready` / `!forceunready`, without the player-count check |

Call the two force members in warmup or the second ready-up only: elsewhere every player they touch is told the command can't be used.

---

## Captains and team names

| Member | Description |
|--------|-------------|
| `ulong? GetCtCaptain()` / `GetTCaptain()` | The captain's SteamID. `0` = a bot, `null` = none |
| `int? GetCtCaptainSlot()` / `GetTCaptainSlot()` | The captain's slot, bots included |
| `ulong? GetStartingSidePicker()` | The knife-round winners' captain. `null` with captains disabled, a bot captain, or before the knife round ends |
| `void SetCtCaptain(ulong steamId)` / `SetTCaptain(ulong steamId)` | `!captain`: replaces the captain, with none of the volunteer checks. Unlike the `!captain` page, neither checks the phase nor refuses the other team's captain. An unknown SteamID is logged and ignored |
| `void SetCtCaptainBySlot(int slot)` / `SetTCaptainBySlot(int slot)` | The same by slot, so a bot can captain |
| `string GetCtTeamName()` / `GetTTeamName()` | The team's display name |
| `void SetCounterTerroristsTeamName(string name)` / `SetTerroristsTeamName(string name)` | Sets it. `""` restores `COUNTER-TERRORISTS` / `TERRORISTS` |

The captain setters move nobody. A captain set before team picking joins that team's picks when picking starts, and picking renames both teams after their captains.

---

## Map vote and map changes

| Member | Description |
|--------|-------------|
| `void StartMapVoting()` | Opens the map vote from any state. At its end MixScrims loads the winner |
| `bool StartDeferredMapVote(int voteSeconds)` | Opens a map vote that changes no state and loads nothing. `0` or less = `DefaultVoteTimeSeconds`. `false` with no maps to offer, or a vote already open |
| `bool EndDeferredMapVote()` | Closes a deferred vote now, announcing the winner once. `false` when none was open |
| `bool IsDeferredMapVoteRunning()` | Whether a deferred vote is open |
| `IReadOnlyDictionary<string, int> GetMapVoteTallies()` | Votes per map name. Kept after the vote ends, until the next one opens |
| `IReadOnlyList<string> GetVoteableMapDisplayNames()` | The maps on offer, in menu order. Empty with no vote open |
| `int GetMapVoteSecondsRemaining()` | Seconds left. `0` with no vote open |
| `string? GetPlayerMapVote(ulong steamId)` | The map the player voted for, or `null` |
| `IReadOnlyList<MapPoolEntry> GetConfiguredMapPool()` | Every `maps.jsonc` entry, in file order, in any state. Recently played maps included |
| `void ChangeMap(string mapName = "", string workshopId = "")` | `!map`: by `Name`, `Id` or Workshop ID from `maps.jsonc`, 5 s later. Keeps rosters, captains and ready marks |
| `bool ChangeMapAfterMatch(string mapName, int announceSeconds = 5)` | Announces the map now; after `announceSeconds`, resets to warmup and loads it. `false` when the map is not in `maps.jsonc` |

| Rule | Why |
|------|-----|
| Collect a result with `StartDeferredMapVote`, not `StartMapVoting` | `StartMapVoting` always loads the winner, held or not; moving the state off `MapVoting` abandons it with no `MapVotingEnded` |
| `ChangeMap` and `ChangeMapAfterMatch` are refused while the state is `MapLoading` or `MapChosen` | A second map command during a change is a known CS2 crash |
| After a match, use `ChangeMapAfterMatch` | `ChangeMap` carries the finished match's rosters and captains onto the new map |
| Re-read `GetConfiguredMapPool()` when you need it | `maps.jsonc` reloads on save |

Every `MapPoolEntry` loads with `ChangeMap(entry.Id)`, Workshop or not.

A map's name in these members and in the map vote events is its `Name`, or its `Id` when it has none — the same as `MapPoolEntry.Name`.

---

## Team picking

| Member | Description |
|--------|-------------|
| `void StartTeamPicking()` | Opens team picking, drawing any missing captain. With `SkipTeamPicking` or `DisableCaptains`, assigns the teams instead |
| `Team? GetActivePickingTeam()` | The team picking now, or `null` |
| `int GetCurrentPickIndex()` | The last pick's number. Captains are 1 and 2 |
| `IReadOnlyList<Team> GetPickOrder()` | The team of every pick after the captains, in order: those made, then those to come. Empty outside team picking and once the teams are sealed |
| `int GetPickTimeoutSeconds()` | `PickTimeoutSeconds`. `0` = no limit |
| `int GetPickSecondsRemaining()` | Seconds left on the current pick. `0` with no pick timer running |
| `IReadOnlyList<ulong> GetUnpickedPlayers()` | Players still to pick, bots excluded. Empty outside team picking |
| `IReadOnlyList<int> GetUnpickedPlayerSlots()` | The same as slots, bots included |
| `bool IsTeamPickingFinalized()` | Whether this match's teams are sealed |
| `void SetNextPickingTeam(Team? team)` / `Team? GetNextPickingTeam()` | Who picks first next time, instead of the coin toss. `null` restores the toss |

The next toss uses up `SetNextPickingTeam` — including the restart after a captain leaves — so set it before every draft. A draft that never reaches the toss leaves it pending. Any `Team` but `CT` or `T` is ignored.

---

## Rosters

Two lists per team. The **picked** rosters fill during team picking and empty when it seals; the **playing** rosters are the teams the match runs on.

| Member | Description |
|--------|-------------|
| `List<ulong> GetPickedCtPlayers()` / `GetPickedTPlayers()` | The picked rosters, bots excluded |
| `IReadOnlyList<int> GetPickedCtPlayerSlots()` / `GetPickedTPlayerSlots()` | The same as slots, in the same order, bots included |
| `void AddPlayerToPickedCtPlayers(ulong steamId)` / `AddPlayerToPickedTPlayers(…)` | Appends to the list |
| `void RemovePlayerFromPickedCtPlayers(ulong steamId)` / `RemovePlayerFromPickedTPlayers(…)` | Removes from the list |
| `List<ulong> GetPlayingCtPlayers()` / `GetPlayingTPlayers()` | The playing rosters, bots excluded |
| `IReadOnlyList<int> GetPlayingCtPlayerSlots()` / `GetPlayingTPlayerSlots()` | The same as slots, bots included |
| `void AddPlayerToPlayingCtPlayers(ulong steamId)` / `AddPlayerToPlayingTPlayers(…)` | Appends to the list |
| `void RemovePlayerFromPlayingCtPlayers(ulong steamId)` / `RemovePlayerFromPlayingTPlayers(…)` | Removes from the list |
| `void KickNotPlayingPlayers(string? reason = "")` | Kicks every player on neither playing roster. Bots stay |
| `void KickNotPickedPlayers(string? reason = "")` | Kicks every player on neither picked roster. Bots stay |
| `void PreventNewPlayersJoining(bool value = false)` | Sets `PreventNotPickedPlayersFromJoiningOngoingMatch` until you change it or MixScrims unloads |
| `bool IsNewPlayerJoiningPrevented()` | Its current value |

| Rule | Why |
|------|-----|
| The list members move nobody and advance nothing | `PickPlayerForTeam` and `StartMatch` do that |
| Kick with `KickNotPlayingPlayers` once picking has sealed | The picked rosters are empty by then, so `KickNotPickedPlayers` kicks everyone |
| Expect a leaver to vanish from all four lists | A player who leaves is removed from every roster |

An empty `reason` kicks with **You were kicked by MixScrims plugin**.

---

## Knife round and match

| Member | Description |
|--------|-------------|
| `void StartWarmup()` | The warmup state and cfg. Clears nothing |
| `void CancelMatch()` | `!mix_reset`, applied on the next tick |
| `void StartKnifeRound()` | Starts a knife round. From team picking it also seals the teams |
| `void StartMatch()` | Starts the match: playing rosters onto their sides, everyone else to spectator |
| `(int Ct, int T) GetMatchScore()` | The live score. `(0, 0)` when unavailable |
| `Team? GetKnifeRoundWinner()` | The side the knife-round winners are on. `null` outside the starting-side choice |
| `int GetStartingSideSecondsRemaining()` | Seconds left to choose the starting side. `0` outside the choice and once a side is chosen |
| `(int Switch, int Stay, int Eligible) GetStartingSideVoteTally()` | The side vote with captains disabled. `Eligible` is the winning team's players it waits on. `(0, 0, 0)` with captains on or no vote open |

`StartMatch` with empty playing rosters moves everyone to spectator. `SetMatchState(MatchState.KnifeRound)` gives the state alone — no cfg and no round restart.

---

## Timeouts and surrender

| Member | Description |
|--------|-------------|
| `int GetRemainingTimeoutsCt()` / `GetRemainingTimeoutsT()` | Timeouts left this match |
| `Team? GetActiveTimeoutTeam()` | The team on timeout, or `null` |
| `int GetActiveTimeoutRemainingSeconds()` | Seconds left. `0` with none running |
| `void StartTimeoutCt()` / `StartTimeoutT()` | Starts a timeout now, or queues it behind the running one. No vote, no count check |
| `void StopTimeout()` | Ends the running timeout. With none running, it still sets the state to `Match` |
| `Team? GetActiveTimeoutVoteTeam()` | The team voting on a timeout, or `null` |
| `(int Yes, int Cast, int Eligible) GetTimeoutVoteTally()` | The open timeout ballot. `Eligible` is the Yes votes needed. `(0, 0, 0)` with none open |
| `int GetTimeoutVoteSecondsRemaining()` / `GetSurrenderVoteSecondsRemaining()` | Seconds left on that ballot. `0` with none open |
| `ulong? GetTimeoutVoteCaller()` / `GetSurrenderVoteCaller()` | Who called that ballot, or `null` with none open |
| `Team? GetActiveSurrenderVoteTeam()` | The team voting to surrender, or `null` |
| `(int Yes, int Cast, int Eligible) GetSurrenderVoteTally()` | The open ballot. `Eligible` is the Yes votes needed. `(0, 0, 0)` with none open |
| `void SurrenderCt()` / `SurrenderT()` | Ends the match as that team's surrender, and resets 10 s later |

---

## Vote kick

| Member | Description |
|--------|-------------|
| `ulong? GetVoteKickTargetCt()` / `GetVoteKickTargetT()` | That team's target, or `null` |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyCt()` / `GetVoteKickTallyT()` | That team's ballot. `Eligible` is the team minus the target, every one of whom must vote Yes |
| `void SetServerWideVoteKick(bool enabled)` | Makes `!votekick` server-wide — [Votes](Votes#server-wide). Off until set, then until MixScrims unloads |
| `bool IsServerWideVoteKick()` | Whether it is server-wide |
| `ulong? GetVoteKickTargetServerWide()` | The server-wide target, or `null` |
| `(int Yes, int Cast, int Eligible) GetVoteKickTallyServerWide()` | The server-wide ballot. `Eligible` is the Yes votes needed |
| `int GetVoteKickSecondsRemaining(Team team)` | Seconds left on that team's vote kick, `Team.None` for the server-wide one. `0` with none open |
| `ulong? GetVoteKickCaller(Team team)` | Who started that vote kick, or `null` with none open |

---

## Drivers

Each does what the matching built-in menu button does, so tallies, events and phase changes follow as normal.

| Member | Description |
|--------|-------------|
| `void CastMapVote(ulong steamId, string mapDisplayName)` | A map vote, for a name `GetVoteableMapDisplayNames()` lists |
| `void CastTimeoutVote(ulong steamId, bool voteYes)` | A vote in the open timeout ballot, by a member of that team |
| `void CastSurrenderVote(ulong steamId, bool voteYes)` | A vote in the open surrender ballot, by a member of that team |
| `void CastVoteKickVote(ulong steamId, Team team, bool voteYes)` | A vote in that team's vote kick. `Team.None` = server-wide |
| `void PickPlayerForTeam(ulong captainSteamId, ulong pickedSteamId)` | The picking captain's pick |
| `void PickPlayerForTeamBySlot(ulong captainSteamId, int pickedSlot)` | The same by slot, so a bot can be picked |
| `void VolunteerAsCaptain(ulong steamId, Team team)` | `!volunteer_captain`, with its checks and chat replies |
| `void ChooseStartingSide(ulong steamId, bool stay)` | `!stay` / `!switch`: the winning captain's choice, or one team vote with captains disabled |

| Rule | Why |
|------|-----|
| A call that fails its checks does nothing, and logs a Warning | There is no return value: the matching event is your confirmation |
| The checks run at once, the action on the next tick | A read on the next line still sees the old state |
| `VolunteerAsCaptain` acts at once | It shares the command's checks, which reply in chat |
| SteamID `0` is always refused | Every bot reads `0`: use the slot members |
| Of two picks in one tick, the second is dropped | It is no longer that team's turn |
| The starting side is settled once per phase | A second Switch would swap the sides back |

Drivers work whether or not the built-in menus are suppressed.

---

## Flow control

Holding progression stops MixScrims making five decisions, leaving each to you. Every phase still runs.

| Member | Description |
|--------|-------------|
| `void SetPhaseProgressionHeld(bool held)` / `bool IsPhaseProgressionHeld()` | Hold or release |

| Decision | Not held | Held |
|----------|----------|------|
| Enough players ready | Opens the map vote, or team picking | Nothing |
| Team picking complete | Seals the teams and starts the knife round | Seals the teams only |
| Knife round won | Opens the starting-side choice | Nothing: the knife round replays until you move on |
| 10 s after the match ends | Resets and reloads the map | Nothing: the state stays `Ended` |
| 10 s after a surrender | Resets to warmup | Nothing, once the state is `Ended`, `MapLoading` or `MapChosen` |

`!rtv`, the end of a map vote, and every member you call are not held.

An admin's **Hold phase changes** switch in [Match control](Menus) never releases a hold a plugin set.

| Rule | Why |
|------|-----|
| Release the hold in your `Unload` | Held with nobody driving, the match never moves |
| After releasing, start the next phase yourself | Releasing does not re-run a decision it skipped |
| Do not nudge a ready lobby with `ForceAllPlayersToReady()` | It adds only players who are not ready, so a full lobby re-runs nothing |

---

## Presentation suppression

| Member | Description |
|--------|-------------|
| `void SetBuiltInMenusSuppressed(bool suppressed)` / `bool AreBuiltInMenusSuppressed()` | The built-in [menus](Menus) off or on |
| `void SetBuiltInCenterHtmlSuppressed(bool suppressed)` / `bool IsBuiltInCenterHtmlSuppressed()` | The [centre messages](Menus#centre-messages) off or on |
| `void SetFaceitLikeDamageControlSuppressed(bool suppressed)` / `bool IsFaceitLikeDamageControlSuppressed()` | The teammate-damage block off while set, whatever `FaceitLikeDamageControl` says |

- `SuppressBuiltInMenus` and `SuppressBuiltInCenterHtml` seed the first two at load. A call overrides them until MixScrims unloads; a config reload does not undo it.
- Suppression changes no game logic and keeps every chat message.
- With menus suppressed, `!captain`, `!volunteer_captain` and `!revote` raise their `…MenuRequested` event instead of opening a menu, and the first two also accept no side.

---

## Config values

| Member | Description |
|--------|-------------|
| `bool GetCaptainsEnabled()` | `!DisableCaptains` |
| `bool GetSkipTeamPickingEnabled()` | `SkipTeamPicking` |
| `bool GetKnifeRoundEnabled()` | Whether team picking leads into a knife round. `false` when `SkipKnifeRoundWhenPickingAndCaptainsDisabled`, `DisableCaptains` and `SkipTeamPicking` are all `true` |
| `bool GetSkipMapVotingEnabled()` | `SkipMapVoting` |
| `bool GetAllowVolunteerCaptainsEnabled()` | `AllowVolunteerCaptains` |
| `int GetTimeoutDurationSeconds()` | `TimeoutDurationSeconds` |
| `int GetTotalTimeoutsPerTeam()` | `Timeouts` |
| `int GetDefaultVoteTimeSeconds()` | `DefaultVoteTimeSeconds` |

---

## Punishment queue

| Member | Description |
|--------|-------------|
| `List<ulong> GetPlayersWaitingForPunishment(ulong steamId)` | Every queued SteamID. The argument is ignored |
| `void AddPlayerToWaitingForPunishmentList(ulong steamId)` | Queues a ban: `ServerCommand` runs after `WaitBeforePunishmentSeconds` unless they are back. Works with `PunishPlayerLeaves` off |
| `void RemovePlayerFromWaitingForPunishmentList(ulong steamId)` | Cancels a queued ban |

---

## Localization

| Member | Description |
|--------|-------------|
| `string GetLocalizedString(ulong steamId, string key, params object[] args)` | A MixScrims translation, in the player's language while they are connected, otherwise the server's. The key itself on failure |
