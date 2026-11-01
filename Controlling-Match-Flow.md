- [Division of responsibility](#division-of-responsibility)
- [Drivers](#drivers)
- [Call semantics](#call-semantics)
- [Holding phase progression](#holding-phase-progression)
- [Act before the match ends](#act-before-the-match-ends)
- [Call on the game thread](#call-on-the-game-thread)
- [Reading results](#reading-results)
- [Hydrate from snapshots on attach](#hydrate-from-snapshots-on-attach)
- [Acquire the contract](#acquire-the-contract)

Drive MixScrims from another plugin — cast votes, make picks, choose sides, read match state —
without replacing any UI. Typical consumers: a Discord bridge, a tournament controller,
a web admin panel, an RCON tool. None of them replace a menu.

This is the **input** side of the API. The neighbouring pages cover the rest:

| Page | Answers |
|---|---|
| [Match Flow](Match-Flow) | What the match states are, and how a match moves between them |
| **This page** | How your plugin makes those transitions happen, and reads the result |
| [Replacing the Built-in UI](Replacing-The-Built-In-UI) | How to render the prompts a player clicks |
| [API Reference](API-Reference) | Every member — signatures, payloads, guards, return values |
| [API Integration](API-Integration) | Why the surface is shaped this way |

---

## Division of responsibility

MixScrims owns match state. Your plugin owns everything outside it.

| Do | Never |
|---|---|
| Subscribe to [events](Events), read [snapshot queries](API-Reference#snapshot-queries) | Call `SetMatchState()` to skip a phase a player should decide |
| Route every decision through a **driver** | Call `AddPlayerToPickedCtPlayers()` to pick someone |
| Cache only what you render or report | Tally votes yourself |

A **driver** is a guarded pass-through to the same internal handler the built-in menu button
invokes, so tallies, events and phase transitions run unchanged.
Authority never leaves MixScrims.

`AddPlayerToPicked*Players` only appends to a list — no pick index, no `PlayerPickedForTeam`,
no phase advance. Use it to pre-seed a roster from an external matchmaker, never to make a pick.

`SetMatchState()` is for a controller that owns the whole lifecycle, such as a tournament
runner starting a match on a schedule. Using it to jump *past* a phase is how a match reaches
the knife round with no captains and half a roster.

---

## Drivers

| Intent | Driver | Confirmed by |
|---|---|---|
| Vote for a map | `CastMapVote(steamId, mapDisplayName)` | `MapVoteCast` |
| Answer a timeout vote | `CastTimeoutVote(steamId, yes)` | `TimeoutVoteCast` |
| Answer a surrender vote | `CastSurrenderVote(steamId, yes)` | `SurrenderVoteCast` |
| Answer a vote kick | `CastVoteKickVote(steamId, team, yes)` | `VoteKickCast` |
| Pick a player | `PickPlayerForTeamBySlot(captainSteamId, slot)` | `PlayerPickedForTeam` |
| Choose the starting side | `ChooseStartingSide(steamId, stay)` | `StartingSideChosen` |
| Volunteer as captain | `VolunteerAsCaptain(steamId, team)` | `CaptainAssigned` |
| Force a captain (admin) | `SetCtCaptain()` / `SetTCaptain()` | `CaptainAssigned` |
| Force a captain by slot | `SetCtCaptainBySlot()` / `SetTCaptainBySlot()` | `CaptainAssignedBySlot` |

Per-driver guards and rejection reasons:
[API Reference — Match flow drivers](API-Reference#match-flow-drivers).
Three properties hold across all of them.

**No return value, no exception.** A driver whose preconditions fail is a silent no-op to you
and a Warning in the server log. Confirm through the event, never through the call.

**SteamID64 everywhere, and `0` is always rejected.** Bots share SteamID `0`, which is why
picking and the captain setters both have slot-keyed overloads:

- `GetUnpickedPlayers()` filters bots out; `GetUnpickedPlayerSlots()` keeps them.
  Build pick input from slots, or a `TestMode` lobby has nothing pickable and the phase stalls.
- `GetCtCaptain()` answers `0` for a bot, and the SteamID captain events never fire for one.
  Use `GetCtCaptainSlot()` / `GetTCaptainSlot()` and the `BySlot` events instead.

**Suppression is independent.** Drivers work whether or not MixScrims' built-in UI is on.
[Suppressing it](Replacing-The-Built-In-UI#step-1--suppression) only makes your drivers the
*sole* input path.

### Captain entry points

There are two entry points, with different authority models:

- `VolunteerAsCaptain` runs the full `!volunteer_captain` eligibility chain — captains enabled,
  volunteering enabled, Warmup / MapLoading / MapChosen, slot free, not already a captain —
  and messages the player in chat on rejection.
- `SetCtCaptain` / `SetTCaptain` are admin-force setters that bypass every one of those checks
  and overwrite an existing captain.

`SetCtCaptainBySlot` / `SetTCaptainBySlot` are the same admin-force setters keyed
on `IPlayer.PlayerID`. Use them when a bot may hold the slot, or when you need the call
to **refuse** rather than substitute: an unresolvable slot logs an Error and leaves the slot
as it was, where the SteamID pair replaces a resolved-but-invalid player with a random draw.

### Starting side

`ChooseStartingSide` routes to the same handler `!stay` / `!switch` use, so both captain modes
work through one call — but *who you collect the choice from* differs:

| `DisableCaptains` | Behaviour | Prompt |
|---|---|---|
| `false` | The winning captain's choice applies immediately | The captain named by `PickingStartingSideStarted` |
| `true` | One vote per winning-team player; majority wins once all have voted | Every winning-team player, on `KnifeRoundWon` |

`PickingStartingSideStarted` **never fires** with captains disabled — there is no captain
to prompt. It is also raised exactly once, and is skipped entirely if the captain's player
reference went stale across the knife-round restart. Back it up with `GetStartingSidePicker()`:

- Read it when you observe `MatchStateChanged(_, PickingStartingSide)`.
- Read on the tick *after* the state change — the state is set before the winning captain is assigned.
- Make your prompt idempotent, so whichever path lands first wins.

### Seed a roster and start a match directly

An external matchmaker that already knows both line-ups needs none of the ready check,
the map vote or the draft. Declare the rosters, then start:

```csharp
using System.Collections.Generic;
using MixScrims.Contract;

static class SeedRosterExample
{
    // Game thread only: each add resolves the SteamID against the live player list.
    static void SeedAndStart(IMixScrims mix, IReadOnlyList<ulong> ctSide, IReadOnlyList<ulong> tSide)
    {
        foreach (var steamId in ctSide) mix.AddPlayerToPlayingCtPlayers(steamId);
        foreach (var steamId in tSide)  mix.AddPlayerToPlayingTPlayers(steamId);
        mix.StartMatch();
    }
}
```

Use the **playing** rosters, not the picked ones. The picked pair is the draft's working set —
`StartKnifeRound()` copies it onto the playing pair when team picking is finalized —
and everything downstream reads the playing pair: the pre-match team move,
`KickNotPlayingPlayers()`, the disconnect handler.

`AddPlayerToPlaying*Players` appends to a list and stops there; it moves nobody.
**`StartMatch()` is what applies the rosters**: it moves each listed player onto their side,
and moves every *other* connected human it finds on a team to Spectator.
That second half is the one to remember — seed one side only, and the other team spectates its
own match.

Three things to get right before the call:

- **Everyone must already be connected.** The add resolves the SteamID against the live player
  list; a miss logs an Error and silently drops that player from the roster.
  It is game-thread only for the same reason.
- **Add each player exactly once.** There is no duplicate check, so a retried seeding loop
  lists someone twice.
- **Bots cannot be seeded.** These members are SteamID-keyed and every bot reads `0`.
  A `TestMode` line-up has to come through the pick phase, which has a
  [slot-keyed path](#drivers).

Captains are not elected on this path, so set them with `SetCtCaptain()` / `SetTCaptain()`
if your flow needs them. Do it **after** seeding, not before: called while the state is
`KnifeRound` those setters append the captain to the playing roster themselves, and with no
duplicate check on the adds you would list that player twice.
And if the lobby should hold still while you seed, first
[hold phase progression](API-Reference#setphaseprogressionheld--isphaseprogressionheld) —
a ready check firing mid-seed can open map voting underneath you.

---

## Call semantics

Three things that catch callers out.

**`StartKnifeRound()` finalizes team picking — but only when called out of that phase.**

- At the end of the pick phase it copies the picked rosters onto the playing rosters,
  finalizing team picking for the match.
- From anywhere else it runs the knife round and leaves the rosters untouched, so a knife round
  staged earlier — a captain election before picking, say — does not consume the pick phase
  that follows.
- Either way it performs the full round transition;
  [the timeline is in the reference](API-Reference#startkniferound).
  `SetMatchState(MatchState.KnifeRound)` sets the state and nothing else.

**After a match, change map with `ChangeMapAfterMatch(...)`.**

- It clears the playing rosters, captains and ready list and switches level in one step.
- `ChangeMap()` alone carries the finished match's rosters onto the new map.
- `CancelMatch()` before it drops the server into warmup on the old map for the five seconds
  until the level goes.
- The state is safe on every path: a map change out of `Ended` comes up in `Warmup`, where RTV
  and `!ready` work again. In `Ended` both do nothing.
- Both members only accept maps listed in `maps.jsonc`.

**Releasing `SetPhaseProgressionHeld(false)` does not re-run the decision it blocked** —
call `StartMapVoting()` or `StartTeamPicking()` yourself. Why, and why
`ForceAllPlayersToReady()` does not restart it either:
[API Reference — SetPhaseProgressionHeld](API-Reference#setphaseprogressionheld--isphaseprogressionheld).

---

## Holding phase progression

[`SetPhaseProgressionHeld(true)`](API-Reference#setphaseprogressionheld--isphaseprogressionheld)
is for a consumer that wants to replace MixScrims' phase order, not just render it —
a pickup-match driver that elects captains from a knife round before the draft, or a tournament
runner on its own schedule.

MixScrims keeps running every phase. It stops making the decision that ends four of them,
and you make it instead. Each held decision leaves a different problem; these are the four,
in the order a match meets them.

### 1. The ready threshold

Held, the ready check does nothing and **raises no event of its own**, so there is no "lobby is
ready" signal to subscribe to. Reproduce the decision from the pair that MixScrims uses:

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared;

// Core is your plugin's BasePlugin.Core.
sealed class ReadyThresholdExample(ISwiftlyCore Core)
{
    public void Watch(IMixScrims mix)
    {
        mix.PlayerReadyChanged += (_, _) => Core.Scheduler.NextTick(CheckLobby);

        void CheckLobby()
        {
            if (mix.GetCurrentMatchState() is not (MatchState.Warmup or MatchState.MapChosen)) return;
            if (mix.GetEffectiveReadyCount() < mix.GetPlayersRequiredToStart()) return;
            StartMyFlow();
        }
    }

    void StartMyFlow() { /* your next phase */ }
}
```

`GetPlayersRequiredToStart()` already folds in `RequireAllConnectedPlayersToBeReady` and bots,
so `>=` against `GetEffectiveReadyCount()` is the whole rule. Make `StartMyFlow()` idempotent —
it is a threshold, so it can be crossed more than once.

**A disconnect can cross the threshold too**, by shrinking the denominator,
and `PlayerReadyChanged` only fires for a leaver who was ready. Hook CS2's own disconnect event
as well, and re-check on the next tick, after MixScrims has pruned its lists.

### 2. The knife round

Held, the `round_end` that would have decided the knife round is ignored:
no winner, no `KnifeRoundWon`, no state change. **CS2's round restart is deliberately left
to run**, so the knife round replays unless you move the match on.
Suppressing that restart instead, with no MixScrims phase left to release it, would freeze the
server for an hour.

So drive the next phase from the same `round_end` your own end-condition produced.
Do not wait for a later tick, and do not let the round come back around.

While the state is `KnifeRound`, MixScrims is also doing things to your round that you inherit:

| Behaviour | Matters because |
|---|---|
| Nobody is respawned after freeze-time ends | Players eliminated during the round stay out of it |
| Captains cannot change team | Set captains *after* any team moves, or the move is rejected |
| Player money is zeroed at round start, for the **playing** rosters | Staged from `Warmup` those lists are empty, so your knife cfg owns it |
| Team-join validation runs against the playing rosters | Same: empty lists mean no validation to inherit |
| `FaceitLikeDamageControl` zeroes same-team damage | Opening `mp_friendlyfire` is not enough on its own — see below |

To eliminate players with friendly fire during the round, two steps are needed:

1. Call `SetFaceitLikeDamageControlSuppressed(true)` —
   see [Damage control suppression](API-Reference#damage-control-suppression).
2. Capture the old `mp_friendlyfire` value and write it back when the round ends.

### 3. Team picking

Held, a completed pick sequence finalizes team picking and stops.
**Nothing is raised and the state stays `PickingTeam`**, so there is no completion event —
and the sequence has **two exits**, only one of which involves a pick at all:

| Exit | Trigger | What you see |
|---|---|---|
| Threshold | The two picked rosters together reach `MinimumReadyPlayers` | A final `PlayerPickedForTeam` |
| Pool exhausted | A captain's turn opens with nobody left to pick | **Nothing** — no pick, no event |

The second exit leaves anything that counts picks towards a threshold with no way to continue:
the count never arrives. Both exits finalize team picking, so watch for that instead.

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared;

// Core is your plugin's BasePlugin.Core.
sealed class HeldPickPhaseExample(ISwiftlyCore Core)
{
    public void DriveHeldPickPhase(IMixScrims mix)
    {
        mix.MatchStateChanged += (_, current) =>
        {
            if (current == MatchState.PickingTeam) Core.Scheduler.NextTick(PollPickingFinalized);
        };

        void PollPickingFinalized()
        {
            if (mix.GetCurrentMatchState() != MatchState.PickingTeam) return;   // phase left; stop
            if (!mix.IsTeamPickingFinalized())
            {
                Core.Scheduler.NextTick(PollPickingFinalized);
                return;
            }

            mix.StartMatch();   // or StartKnifeRound()
        }
    }
}
```

[`IsTeamPickingFinalized()`](API-Reference#picking-phase) is the one-way flag that goes true
when team picking is finalized, so it answers both exits and a lobby holding bots alike.
Poll it for the whole phase rather than subscribing to an event: the pool-exhausted exit
raises nothing, and a human draft has no time bound worth guessing at. Leaving `PickingTeam`
is what ends the wait.

**`GetActivePickingTeam()` is a turn indicator, not a completion signal.** It is set
before `TeamPickingStarted` fires and re-set by every prompt, and it does go null on both
exits — but team picking is finalized a tick behind it, so acting on the null is acting early.

**Do not call `StartMatch()` before team picking is finalized.** It does not finalize it —
it applies the playing rosters that finalizing has already filled. Called early it finds those
rosters holding nothing but the two captains, moves them, and spectates everyone else: a 1v1.
`StartKnifeRound()` is safe at any point because it finalizes on the way through, and the flag
is one-way, so a second attempt queued behind it is a no-op.

Two more things finalizing does:

- It fills any captain slot still empty, with a player of its choosing.
- The threshold exit sums across both teams, so it cannot notice uneven team sizes.

If your flow can produce uneven teams — a captain replaced mid-draft, a roster you seeded —
reconcile the two rosters yourself before starting the match. Measure with
[`GetPlayingCtPlayerSlots()` / `GetPlayingTPlayerSlots()`](API-Reference#playing-rosters),
which count bots.
The SteamID-keyed getters do not, so in a lobby holding bots they report a split that is not there.

### 4. The post-match reset

Held, the ten-second post-match reset does not run. The match sits in `Ended`, holding the
finished rosters, until you move it. `MatchEnded` still fires and `Ended` is still entered,
so you have both the signal and the final scores.

```csharp
using MixScrims.Contract;
using SwiftlyS2.Shared;

// Core is your plugin's BasePlugin.Core.
sealed class EndOfMatchExample(ISwiftlyCore Core)
{
    // nextMap must name a maps.jsonc entry, by either Name or Id.
    public void DriveEndOfMatch(IMixScrims mix, string nextMap)
    {
        mix.MatchEnded += (winner, ct, t) => Core.Scheduler.NextTick(() =>
        {
            // Announces now; resets and switches level together five seconds later.
            if (!mix.ChangeMapAfterMatch(nextMap))
                mix.CancelMatch();   // unknown map, or a change already in flight
        });
    }
}
```

The new map comes up in `Warmup` with the rosters, captains and ready list cleared.
`Ended` is a dead end, where RTV and `!ready` both do nothing.
The reset rides with the level change on purpose: it re-execs `warmup.cfg`, and running it any
earlier respawns everyone into warmup on a map that is about to be discarded.

Leaving the hold set across the map change is fine and keeps the next cycle yours.
**Clearing it in `Unload` is not optional**, or the server is left with no one driving it.

`nextMap` must name a `maps.jsonc` entry, by either `Name` or `Id`.
If you pick it with a vote of your own:

- Read the pool from [`GetConfiguredMapPool()`](API-Reference#getconfiguredmappool),
  which returns it during a match and whose entries feed straight back in.
- [`GetVoteableMapDisplayNames()`](API-Reference#map-voting) is the live vote, and is empty
  when none is open.
- To run that vote **without** building a menu of your own,
  use [`StartDeferredMapVote()`](API-Reference#startdeferredmapvote) — it runs MixScrims' vote
  during live play and stores the winning map for you. Plain `StartMapVoting()` loads the
  winning map at its own deadline.

### Captain succession

Captain succession is **not** part of phase progression and runs while held.
What it does depends on the state the captain left in, and in two of the four it picks the
replacement for you:

| State | On captain disconnect |
|---|---|
| `PickingTeam` | Clears the slot and **restarts the whole draft** — see below |
| `KnifeRound` · `MapChosen` · `Timeout` | **Promotes the first player on that side's playing roster** — see below |
| `PickingStartingSide` | Commits "stay" on the leaver's behalf and moves the match on |
| `Warmup` | Nothing. The slot keeps a reference to the departed player, and the getter reports `null` from then on |

On a restarted draft, `currentPickIndex` rewinds to 0, both captains re-raise
`PlayerPickedForTeam`, and `TeamPickingStarted` fires again.
Set [`SetNextPickingTeam()`](API-Reference#setnextpickingteam--getnextpickingteam) again
if the pick order was yours.

When promotion finds that side's playing roster empty, it falls back in this order:

1. A random draw scoped to that side's live players.
2. The whole server, if that side is empty too.
3. A human either way — it widens past the side to find one.

That fallback is the normal case for a knife round staged out of `Warmup`, where the only names
on the playing rosters are the captains you set yourself.

All four raise `CaptainRemoved`, and the two that choose a replacement raise `CaptainAssigned`
after it. If your plugin decides who captains, subscribe to both and re-assert your own
choice — the replacement has already been made by the time you see it.
**Subscribe to the `BySlot` pair instead if a bot can hold a captain slot**, because the
SteamID pair stays silent for one and the succession above will happily promote a bot off the
playing roster.

---

## Act before the match ends

A consumer that wants to do something *while the match is still running* —
open its own next-map vote a few rounds out, warn a Discord channel, queue a post-match job —
has `GetMatchScore()` for the live score and `MatchEnded` for the finish, and **nothing between
them**. MixScrims raises no per-round event, so hook one of CS2's own round events and compare
the score yourself.

The round limit is operator configuration, not API surface: read `mp_maxrounds` from the live
cvar, and see [Configuration](Configuration). With `mp_match_can_clinch 1` a team
**clinches** — wins outright — on taking more than half of it, so the number you compare
against is `mp_maxrounds / 2 + 1`.

Three things will catch a trigger built on this:

- **Read the cvar when you evaluate the threshold, not on the `Match` transition.**
  `match_start.cfg` is exec'd on a short delay *after* the state becomes `Match`,
  and `warmup.cfg` / `teampick.cfg` set their own value until then — so an early read derives a
  clinch the score never reaches.
- **Overtime moves the threshold.** `match_base.cfg` ships `mp_overtime_enable 1`,
  so a tied regulation runs overtime halves and the clinch moves out with each one.
  A trigger that fires once stays fired unless you reset it; one that resets on every crossing
  fires again in every overtime.
- **A surrender skips it entirely.** `SurrenderCt()` / `SurrenderT()` and a passing surrender
  vote end the match from any score, so `MatchEnded` can arrive with your trigger never having
  run. Anything you prepare mid-match needs a fallback at the end of it.

---

## Call on the game thread

Most of `IMixScrims` resolves a player through a CS2 native, so an off-thread call kills the
process rather than failing in a way you can catch. The per-member rules are in
[API Reference — Thread affinity](API-Reference#thread-affinity).

Anything arriving from outside the game loop is off-thread: an HTTP callback, a `Task.Run`
body, a `System.Threading.Timer` callback, a Discord gateway event, an RCON reply.
Switch threads first.

```csharp
if (!Core.IsGameThread) { Core.Scheduler.NextTick(DoTheWork); return; }
```

Three consequences for a consumer plugin:

- **No driver switches threads for you.** Every member taking a SteamID resolves that player
  on **your** thread before anything else happens, and resolving touches native state.
- **The menu APIs differ.** A click in the obsolete classic SwiftlyS2 menu (`Core.MenusAPI`)
  is dispatched through `Task.Run` and reaches your handler **off** the game thread.
  A `Core.Menu` or CustomHUD click runs **inline on** it, up to the handler's first `await`.
  Check which your provider is.
- **Do not switch threads for the flag setters.** `SetPhaseProgressionHeld`,
  `SetNextPickingTeam` and the three suppression setters are safe from any thread,
  and a deferred write loses the race it exists to win.

Events are raised on the game thread, so a handler is already in the right place.
Exceptions thrown out of one are caught and logged at Warning, which means **a mistake inside
your handler disappears silently**. Keep handlers cheap and non-throwing.

### Carry primitives, never an `IPlayer`

An `IPlayer` is dependable only on the tick you obtained it. Across a thread switch —
or out of a field you stored it in a few ticks ago — the player may have disconnected and the
handle may address nothing, which is the same access violation by a slower route.

Capture a primitive before the switch, re-resolve on the other side.

| Carry | Why |
|---|---|
| `IPlayer.PlayerID` — the slot | The stable key. Addresses bots and humans alike, and is what MixScrims compares rosters on |
| SteamID64 | Fine for humans. Every bot reads `0`, so it cannot address one |
| A name | Display only — two players can share one |
| `IPlayer` | **Never.** Re-resolve from the slot on the game thread |

---

## Reading results

The drivers apply their effect on the **next game tick**, so a snapshot query read immediately
after one still returns the pre-call state:

```csharp
using System.Collections.Generic;
using MixScrims.Contract;

static class ReadResultsExample
{
    static void SubscribeAndVote(IMixScrims mix, ulong steamId, string mapName)
    {
        // Subscribe once, at startup. The tally is already current inside the handler.
        mix.MapVoteCast += (voterSteamId, map, previous) => Publish(mix.GetMapVoteTallies());

        mix.CastMapVote(steamId, mapName);
        // Reading GetMapVoteTallies() on this line still returns the pre-vote counts.
    }

    static void Publish(IReadOnlyDictionary<string, int> tallies) { /* render or report */ }
}
```

Same ordering for `PlayerPickedForTeam` after a pick and `StartingSideChosen` after a side choice.

---

## Hydrate from snapshots on attach

Your plugin can load, hot-reload or reconnect mid-match, and missed events are not replayed,
so rebuild your state from snapshot queries on attach — [hydration](API-Integration#glossary).
Every event has a matching [snapshot query](API-Reference#snapshot-queries), and all of them
return empty / zero outside their own phase — so one routine, run once availability is settled
and again on every reconnect, covers all of it:

```csharp
using System.Collections.Generic;
using MixScrims.Contract;
using SwiftlyS2.Shared.Players;

static class HydrateExample
{
    static void Hydrate(IMixScrims mix)
    {
        var state = mix.GetCurrentMatchState();                 // on the game thread
        ReportReady(mix.GetEffectiveReadyCount(), mix.GetPlayersRequiredToStart());

        if (state == MatchState.MapVoting)   ReportMapVote(mix.GetMapVoteTallies());
        // A deferred vote raises no state change - mirror this on MapVotingStarted too.
        if (state == MatchState.PickingTeam) ReportPickTurn(mix.GetActivePickingTeam());
        if (mix.GetActiveTimeoutTeam() is { } team)
            ReportTimeout(team, mix.GetActiveTimeoutRemainingSeconds());
    }

    static void ReportReady(int ready, int required) { /* render or report */ }
    static void ReportMapVote(IReadOnlyDictionary<string, int> tallies) { }
    static void ReportPickTurn(Team? picking) { }
    static void ReportTimeout(Team team, int remainingSeconds) { }
}
```

> **Counting ready players:** use `GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()` —
> the same pair MixScrims prints in chat, so the two can't disagree.
> `GetReadyPlayers().Count` is *not* a counter: bots share SteamID `0` and are never inserted
> into the ready list, so a `TestMode` lobby reports `0/10` against a chat line saying `9/10`.
> `GetMinimumReadyPlayers()` is the raw config value and ignores
> `RequireAllConnectedPlayersToBeReady`. `GetReadyPlayers()` / `IsPlayerReady()` stay correct
> for per-player questions.

**Vote denominators shrink.** When an eligible voter disconnects mid-vote, MixScrims re-sizes
the set of eligible voters and re-checks the outcome, so a vote the disconnect just settled
resolves immediately instead of at timer expiry.

Mirror that in any tally you keep — there is no further cast event to correct it.
Note that `TimeoutVoteCast` exposes no tally getter at all, so a timeout count has
to be tracked locally.

---

## Acquire the contract

Referencing `MixScrims.Contract` and acquiring `IMixScrims` without taking the server down is on
[API Integration — Acquire the contract safely](API-Integration#acquire-the-contract-safely).

---

See also: [API Reference](API-Reference) · [API Integration](API-Integration) ·
[Events](Events) · [Match Flow](Match-Flow) ·
[Replacing the Built-in UI](Replacing-The-Built-In-UI) · [Configuration](Configuration)
