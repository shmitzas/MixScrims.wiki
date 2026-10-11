Drive MixScrims from another plugin — cast votes, make picks, choose sides, read match state — without replacing any UI.

This is the **input** side of the API. The neighbouring pages cover the rest:

| Page | Answers |
|---|---|
| [Match Flow](Match-Flow) | *What* the match states are, and how a match moves between them |
| **This page** | *How your plugin makes* those transitions happen, and reads the result back |
| [Replacing the Built-in UI](Replacing-The-Built-In-UI) | How to render the prompts a player clicks, once MixScrims' own are suppressed |
| [API Reference](API-Reference) | Every member — signatures, payloads, guards, return values |
| [API Integration](API-Integration) | Why the surface is shaped this way |

Typical consumers: a Discord bridge, a tournament controller, a web admin panel, an RCON tool. None of them replace a menu.

---

## MixScrims owns match state. You own everything outside it.

| Do | Never |
|---|---|
| Subscribe to [events](Events), read [snapshot queries](API-Reference#snapshot-queries) | Call `SetMatchState()` to skip a phase a player should decide |
| Route every decision through a **driver** | Call `AddPlayerToPickedCtPlayers()` to pick someone |
| Cache only what you render or report | Tally votes yourself |

A driver is a guarded pass-through to the same internal handler the built-in menu button invokes, so tallies, events and phase transitions run unchanged — authority never leaves MixScrims. `AddPlayerToPicked*Players` only appends to a list: no pick index, no `PlayerPickedForTeam`, no phase advance. It is the right tool for pre-seeding a roster from an external matchmaker and the wrong one for making a pick.

`SetMatchState()` is for a controller that owns the whole lifecycle — a tournament runner starting a match on a schedule. Using it to jump *past* a phase is how a match reaches the knife round with no captains and half a roster.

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

Per-driver guards and rejection reasons: [API Reference — Match flow drivers](API-Reference#match-flow-drivers). Three properties hold across all of them:

- **No return value, no exception.** A driver whose preconditions fail is a silent no-op to you and a Warning in the server log. Confirm through the event, never through the call.
- **SteamID64 everywhere, `0` always rejected — and bots share SteamID `0`**, which is why picking and the captain setters both have slot-keyed overloads. `GetUnpickedPlayers()` filters bots out; `GetUnpickedPlayerSlots()` keeps them. Build pick input from slots, or a `TestMode` lobby has nothing pickable and the phase stalls. The same applies to captains: `GetCtCaptain()` answers `0` for a bot, and the SteamID captain events never fire for one — use `GetCtCaptainSlot()` / `GetTCaptainSlot()` and the `BySlot` events.
- **Suppression is orthogonal.** Drivers work whether or not MixScrims' built-in UI is on. [Suppressing it](Replacing-The-Built-In-UI#step-1--suppression) only makes your drivers the *sole* input path.

### Captains: two different doors

`VolunteerAsCaptain` runs the full `!volunteer_captain` eligibility chain — captains enabled, volunteering enabled, Warmup / MapLoading / MapChosen, slot free, not already a captain — and messages the player in chat on rejection. `SetCtCaptain` / `SetTCaptain` are admin-force setters that bypass every one of those checks and overwrite an existing captain. Pick the one whose authority model matches your caller.

`SetCtCaptainBySlot` / `SetTCaptainBySlot` are the same admin-force door keyed on `IPlayer.PlayerID`. Use them when a bot may hold the slot, and when you need the call to **refuse** rather than substitute: an unresolvable slot logs an Error and leaves the slot as it was, where the SteamID pair replaces a resolved-but-invalid player with a random draw.

### Starting side: one driver, two modes

`ChooseStartingSide` routes to the same handler `!stay` / `!switch` use, so both captain modes work through one call — but *who you collect the choice from* differs:

| `DisableCaptains` | Behaviour | Prompt |
|---|---|---|
| `false` | The winning captain's choice applies immediately | The captain named by `PickingStartingSideStarted` |
| `true` | One vote per winning-team player; majority wins once all have voted | Every winning-team player, on `KnifeRoundWon` |

`PickingStartingSideStarted` **never fires** with captains disabled — there is no captain to prompt. It is also raised exactly once, and is skipped entirely if the captain's player reference went stale across the knife-round restart. Back it up with `GetStartingSidePicker()` when you observe `MatchStateChanged(_, PickingStartingSide)`, read on the tick *after* the state change (the state is set before the winning captain is assigned), and make your prompt idempotent so whichever path lands first wins.

### Seed a roster and start a match directly

An external matchmaker that already knows both line-ups needs none of the ready check, the map vote or the draft. Declare the rosters, then start:

```csharp
foreach (var steamId in ctSide) mix.AddPlayerToPlayingCtPlayers(steamId);
foreach (var steamId in tSide)  mix.AddPlayerToPlayingTPlayers(steamId);
mix.StartMatch();
```

Use the **playing** rosters, not the picked ones. The picked pair is the draft's working set — `StartKnifeRound()` promotes it to the playing pair at the end of the pick phase — and everything downstream reads the playing pair: the pre-match team move, `KickNotPlayingPlayers()`, the disconnect handler.

`AddPlayerToPlaying*Players` appends to a list and stops there; it moves nobody. **`StartMatch()` is what applies the rosters**: it moves each listed player onto their side, and moves every *other* connected human it finds on a team to Spectator. That second half is the one to remember — seed one side only, and the other team spectates its own match.

Three things to get right before the call:

- **Everyone must already be connected.** The add resolves the SteamID against the live player list; a miss logs an Error and silently drops that player from the roster. It is game-thread only for the same reason.
- **Add each player exactly once.** There is no duplicate check, so a retried seeding loop lists someone twice.
- **Bots cannot be seeded.** These members are SteamID-keyed and every bot reads `0`. A `TestMode` line-up has to come through the pick phase, which has a [slot-keyed path](#drivers).

Captains are not elected on this path, so set them with `SetCtCaptain()` / `SetTCaptain()` if your flow needs them. Do it **after** seeding, not before: called while the state is `KnifeRound` those setters append the captain to the playing roster themselves, and with no duplicate check on the adds you would list that player twice. And if the lobby should hold still while you seed, [hold phase progression](API-Reference#setphaseprogressionheld--isphaseprogressionheld) first — a ready check firing mid-seed can open map voting underneath you.

---

## Three calls that do less than they look

**`StartKnifeRound()` seals the pick rosters — but only out of team picking.** At the end of the pick phase it promotes the picked rosters to the playing ones and latches them for the match. From anywhere else it runs the knife round and leaves the rosters untouched, so a knife round staged earlier — a captain election before picking, say — does not consume the pick phase that follows. It still does the full round transition for you either way; [the timeline is in the reference](API-Reference#startkniferound), and `SetMatchState(MatchState.KnifeRound)` is the one that gives you the state and nothing else.

**After a match, change map with `ChangeMapAfterMatch(...)`.** It clears the playing rosters, captains and ready list and switches level in one step — `ChangeMap()` alone carries the finished match's rosters onto the new map, and `CancelMatch()` before it drops the server into warmup on the old one for the five seconds until the level goes. The state is safe on every path: a map change out of `Ended` comes up in `Warmup`, not `Ended`, where RTV and `!ready` are both inert. Both members only accept maps listed in `maps.jsonc`.

**Releasing `SetPhaseProgressionHeld(false)` does not re-run the decision it blocked.** The ready check is edge-triggered by `!ready`, `!unready` and disconnects, so a lobby that readied up while you held it stays exactly where it is on release. `ForceAllPlayersToReady()` will not nudge it — it only adds players who are not already ready, so against a fully-ready lobby it does nothing at all. Call `StartMapVoting()` or `StartTeamPicking()` yourself.

---

## Own the whole flow: holding progression

[`SetPhaseProgressionHeld(true)`](API-Reference#setphaseprogressionheld--isphaseprogressionheld) is for a consumer that wants to replace MixScrims' phase order, not just render it — a pickup-match driver that elects captains from a knife round before the draft, a tournament runner on its own schedule. MixScrims keeps running every phase; it stops making the decision that ends four of them, and you make it instead.

Each held decision leaves you a different problem. These are the four, in the order a match meets them.

### 1. The ready threshold — recompute it yourself

Held, the ready check does nothing and **raises no event of its own**, so there is no "lobby is ready" signal to subscribe to. Reproduce the decision from the pair that MixScrims uses:

```csharp
mix.PlayerReadyChanged += (_, _) => Core.Scheduler.NextTick(CheckLobby);

void CheckLobby()
{
    if (mix.GetCurrentMatchState() is not (MatchState.Warmup or MatchState.MapChosen)) return;
    if (mix.GetEffectiveReadyCount() < mix.GetPlayersRequiredToStart()) return;
    StartMyFlow();
}
```

`GetPlayersRequiredToStart()` already folds in `RequireAllConnectedPlayersToBeReady` and bots, so `>=` against `GetEffectiveReadyCount()` is the whole rule. Make `StartMyFlow()` idempotent — it is a threshold, so it can be crossed more than once.

**A disconnect can cross the threshold too**, by shrinking the denominator, and `PlayerReadyChanged` only fires for a leaver who was ready. Hook CS2's own disconnect event as well, and re-check on the next tick, after MixScrims has pruned its lists.

### 2. The knife round — end it from the `round_end` you caused

Held, the `round_end` that would have decided the knife round is ignored: no winner, no `KnifeRoundWon`, no state change. **CS2's round restart is deliberately left armed**, so the knife round replays unless you move the match on — parking a restart with no MixScrims phase left to release it freezes the server for an hour, which is the worse failure.

So drive the next phase from the same `round_end` your own end-condition produced. Do not wait for a later tick and do not let the round come back around.

While the state is `KnifeRound`, MixScrims is also doing things to your round that you are inheriting:

| Behaviour | Matters because |
|---|---|
| Nobody is respawned after freeze-time ends | A knife round you whittle down stays whittled |
| Captains cannot change team | Set captains *after* any team moves you need, or the move is rejected |
| Player money is zeroed at round start — for the **playing** rosters | Staged from `Warmup` those lists are empty, so nothing is zeroed. Your knife cfg owns it |
| Team-join validation runs against the playing rosters | Same: empty lists mean no validation to inherit |
| `FaceitLikeDamageControl` zeroes same-team damage | Opening `mp_friendlyfire` to whittle does nothing until you also call `SetFaceitLikeDamageControlSuppressed(true)` — see [Damage control suppression](API-Reference#damage-control-suppression). Capture the old value and write it back when the round ends |

### 3. The pick ladder — watch for the seal, not for the picks

Held, a completed ladder seals the rosters and stops. **Nothing is raised and the state stays `PickingTeam`**, so there is no completion event — and the ladder has **two exits**, only one of which involves a pick at all:

| Exit | Trigger | What you see |
|---|---|---|
| Threshold | The two picked rosters together reach `MinimumReadyPlayers` | A final `PlayerPickedForTeam` |
| Pool exhausted | A captain's turn opens with nobody left to pick | **Nothing** — no pick, no event |

The second strands anything that counts picks towards a threshold: the count never arrives. Both exits seal the rosters, though, so watch for that instead.

```csharp
mix.MatchStateChanged += (_, current) =>
{
    if (current == MatchState.PickingTeam) Core.Scheduler.NextTick(PollSeal);
};

void PollSeal()
{
    if (mix.GetCurrentMatchState() != MatchState.PickingTeam) return;   // phase left; stop
    if (!mix.IsTeamPickingFinalized()) { Core.Scheduler.NextTick(PollSeal); return; }

    mix.StartMatch();   // or StartKnifeRound()
}
```

[`IsTeamPickingFinalized()`](API-Reference#isteampickingfinalized) is the latch the seal sets, so it answers both exits and a lobby holding bots alike. Poll it for the whole phase rather than arming off an event: the pool-exhausted exit raises nothing, and a human ladder has no time bound worth guessing at. Leaving `PickingTeam` is what ends the wait.

**`GetActivePickingTeam()` is a turn indicator, not a ladder-end signal.** It is set before `TeamPickingStarted` fires and re-set by every prompt, and it does go null on both exits — but the seal is a tick behind it, so acting on the null is acting early.

**Do not call `StartMatch()` before the seal.** `StartMatch()` does not perform it — it applies rosters that are already sealed. Run early it finds the playing rosters holding nothing but the two captains, moves them, and spectates everyone else: a 1v1. `StartKnifeRound()` is safe at any point because it seals on the way through, and the seal is latched, so the queued one behind it is a no-op.

Sealing also fills any captain slot still empty, with a player of its choosing. And the threshold exit is a sum across both teams, so it cannot notice a lopsided split: if your flow can produce one — a captain replaced mid-draft, a roster you seeded — reconcile the two rosters yourself before starting the match. Measure that with [`GetPlayingCtPlayerSlots()` / `GetPlayingTPlayerSlots()`](API-Reference#roster-management), which count bots; the SteamID-keyed getters do not, so in a lobby holding bots they will report a split that is not there.

### 4. The post-match reset — the map change is yours

Held, the ten-second post-match reset does not run. The match sits in `Ended`, holding the finished rosters, until you move it. `MatchEnded` still fires and `Ended` is still entered, so you have both the signal and the final scores.

```csharp
mix.MatchEnded += (winner, ct, t) => Core.Scheduler.NextTick(() =>
{
    // Announces now; resets and switches level together five seconds later.
    if (!mix.ChangeMapAfterMatch(nextMap))   // must be a map from maps.jsonc
        mix.CancelMatch();                   // unknown map, or a change already in flight
});
```

The new map comes up in `Warmup` with the rosters, captains and ready list cleared — `Ended` is a dead end where RTV and `!ready` are both inert. The reset rides with the level change on purpose: it re-execs `warmup.cfg`, and running it any earlier respawns everyone into warmup on a map that is about to be discarded. Leaving the hold set across the map change is fine and keeps the next cycle yours; **clearing it in `Unload` is not optional**, or the server is stranded with no one driving it.

`nextMap` must name a `maps.jsonc` entry, by either `Name` or `Id`. If you pick it with a vote of your own, read the pool from [`GetConfiguredMapPool()`](API-Reference#getconfiguredmappool), which returns it during a match and whose entries feed straight back in; [`GetVoteableMapDisplayNames()`](API-Reference#map-voting) is the live vote and is empty when none is open. To run that vote **without** building a menu of your own, use [`StartDeferredMapVote()`](API-Reference#startdeferredmapvote) — it runs MixScrims' vote during live play and parks the winner for you. Plain `StartMapVoting()` loads the winning map at its own deadline.

### Captains leave, and MixScrims replaces them

Captain succession is **not** part of phase progression and runs while held. What it does depends on the state the captain left in, and in two of the four it picks the replacement for you:

| State | On captain disconnect |
|---|---|
| `PickingTeam` | Clears the slot and **restarts the whole draft**. `currentPickIndex` rewinds to 0, both captains re-raise `PlayerPickedForTeam`, and `TeamPickingStarted` fires again — set [`SetNextPickingTeam()`](API-Reference#setnextpickingteam--getnextpickingteam) again if the pick order was yours |
| `KnifeRound` · `MapChosen` · `Timeout` | **Promotes the first player on that side's playing roster** to captain, with no input from you. When that roster is empty it falls through to a random draw **scoped to that side's live players**, widening to the whole server only if that side is empty too — and preferring a human either way, widening past the side to find one. That fallback is the normal case for a knife round staged out of `Warmup`, where the only names on the playing rosters are the captains you set yourself |
| `PickingStartingSide` | Commits "stay" on the leaver's behalf and moves the match on |
| `Warmup` | Nothing. The slot keeps a reference to the departed player, and the getter reports `null` from then on |

All four raise `CaptainRemoved`, and the two that choose a replacement raise `CaptainAssigned` after it. If your plugin decides who captains, subscribe to both and re-assert your own choice — the replacement has already been made by the time you see it. **Subscribe to the `BySlot` pair instead if a bot can hold a captain slot**, because the SteamID pair stays silent for one and the succession above will happily promote a bot off the playing roster.

---

## Act before the match ends

A consumer that wants to do something *while the match is still running* — open its own next-map vote a few rounds out, warn a Discord channel, arm a post-match job — has `GetMatchScore()` for the live score and `MatchEnded` for the finish, and **nothing between them**. MixScrims raises no per-round event, so hook one of CS2's own round events and compare the score yourself.

The threshold you are comparing against is operator configuration, not API surface. `mp_maxrounds` is set in `mixscrims/match_start.cfg`, exec'd at [`StartMatch()`](API-Reference#match-flow-control), and `match_base.cfg` sets `mp_match_can_clinch 1` — so a team wins on taking more than half the rounds. Derive the clinch from the live cvar: `maxRounds / 2 + 1`.

**Read it at the moment you evaluate the threshold, not when the match starts.** `warmup.cfg` and `teampick.cfg` both set `mp_maxrounds 30`, and `match_start.cfg` is exec'd on a short delay *after* the state becomes `Match` — so a consumer that reads it on the `Match` transition gets `30`, derives a clinch of 16, and waits for a score that never arrives.

Two things will catch a trigger built on this:

- **Overtime moves the threshold.** `match_base.cfg` also ships `mp_overtime_enable 1` with `mp_overtime_maxrounds 6`, so a 12–12 regulation does not end at 13 — it runs overtime halves and the clinch moves out with each one. A trigger that fires once in regulation stays fired unless you re-arm it, and one that re-arms on every threshold crossing will fire again in every overtime.
- **A surrender skips it entirely.** `SurrenderCt()` / `SurrenderT()` and a passing surrender vote end the match from any score, so `MatchEnded` can arrive with your trigger never having run. Anything you were going to prepare mid-match needs a fallback at the end of it.

---

## Call on the game thread

Most of `IMixScrims` resolves a player through a CS2 native: the SteamID or slot you pass is looked up against the live player list, and the roster members walk `IPlayer` entries the engine owns. Off the game thread that lookup is an access violation, and .NET deliberately refuses to deliver a corrupted-state exception to a managed `catch` — so the process dies rather than your call failing. A `try`/`catch` around the call buys you nothing.

Anything arriving from outside the game loop is off-thread: an HTTP callback, a `Task.Run` body, a `System.Threading.Timer` callback, a Discord gateway event, an RCON reply. Marshal first.

```csharp
if (!Core.IsGameThread) { Core.Scheduler.NextTick(DoTheWork); return; }
```

**The two menu APIs answer this question differently.** A built-in SwiftlyS2 menu click (`Core.MenusAPI`) is dispatched through `Task.Run` and reaches your handler **off** the game thread. A CustomHUD menu click runs **inline on** the game thread. Check which your provider is rather than assuming.

**No driver marshals for you.** Every member that takes a SteamID — `CastMapVote`, `CastTimeoutVote`, `CastSurrenderVote`, `CastVoteKickVote`, `PickPlayerForTeam(BySlot)`, `ChooseStartingSide`, `VolunteerAsCaptain`, `SetCtCaptain`, `SetTCaptain`, `SetCt/TCaptainBySlot` — resolves that player on **your** thread before anything else happens, and resolving touches native state. Call them on the game thread. The same applies to every snapshot query except `GetMapVoteTallies()`, `GetVoteableMapDisplayNames()`, `GetMapVoteSecondsRemaining()` and `GetConfiguredMapPool()`, which read no native state and snapshot before returning.

The only members safe to call from any thread are the flag setters — `SetPhaseProgressionHeld`, `SetNextPickingTeam`, `SetBuiltInMenusSuppressed`, `SetBuiltInCenterHtmlSuppressed`, `SetFaceitLikeDamageControlSuppressed` — and those must **not** be marshalled, because a deferred write loses the race it exists to win.

Events are raised on the game thread, so a handler is already in the right place. Exceptions thrown out of one are caught and logged at Warning — which means **a mistake inside your handler disappears silently**. Keep handlers cheap and non-throwing.

### Carry primitives, never an `IPlayer`

An `IPlayer` is dependable only on the tick you obtained it. Across a marshal hop — or out of a field you stored it in a few ticks ago — the player may have disconnected and the handle may address nothing, which is the same access violation by a slower route. MixScrims guards against it internally: its roster helpers re-read the SteamID defensively so a disposed entry cannot throw out of a predicate.

Capture a primitive before the hop, re-resolve on the other side.

| Carry | Why |
|---|---|
| `IPlayer.PlayerID` — the slot | The stable key. Addresses bots and humans alike, and is what MixScrims compares rosters on |
| SteamID64 | Fine for humans. Every bot reads `0`, so it cannot address one |
| A name | Display only — two players can share one |
| `IPlayer` | **Never.** Re-resolve from the slot on the game thread |

---

## Read the result from the event, not the next line

The drivers apply their effect on the **next game tick**, so a snapshot query read immediately after one still returns the pre-call state:

```csharp
// Subscribe once. The tally is current inside the handler.
mix.MapVoteCast += (steamId, map, previous) => Publish(mix.GetMapVoteTallies());

mix.CastMapVote(steamId, mapName);
// Reading GetMapVoteTallies() on this line still returns the pre-vote counts.
```

Same ordering for `PlayerPickedForTeam` after a pick and `StartingSideChosen` after a side choice.

---

## Hydrate from snapshots on attach

Your plugin can load, hot-reload or reconnect mid-match, and missed events are not replayed. Every event has a matching [snapshot query](API-Reference#snapshot-queries), and all of them return empty / zero outside their own phase — so one routine, run once availability is settled and again on every reconnect, covers all of it:

```csharp
var state = mix.GetCurrentMatchState();                 // on the game thread
ReportReady(mix.GetEffectiveReadyCount(), mix.GetPlayersRequiredToStart());

if (state == MatchState.MapVoting)   ReportMapVote(mix.GetMapVoteTallies());
// A deferred vote raises no state change - mirror this on MapVotingStarted too.
if (state == MatchState.PickingTeam) ReportPickTurn(mix.GetActivePickingTeam());
if (mix.GetActiveTimeoutTeam() is { } team)
    ReportTimeout(team, mix.GetActiveTimeoutRemainingSeconds());
```

> **Counting ready players:** use `GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()` — the same pair MixScrims prints in chat, so the two can't disagree. `GetReadyPlayers().Count` is *not* a counter: bots share SteamID `0` and are never inserted into the ready list, so a `TestMode` lobby reports `0/10` against a chat line saying `9/10`. `GetMinimumReadyPlayers()` is the raw config value and ignores `RequireAllConnectedPlayersToBeReady`. `GetReadyPlayers()` / `IsPlayerReady()` stay correct for per-player questions.

**Vote denominators shrink.** When an eligible voter disconnects mid-vote, MixScrims re-sizes the electorate and re-checks the outcome, so a vote the disconnect just settled resolves immediately instead of at timer expiry. Mirror that in any tally you keep — there is no further cast event to correct it — and note that `TimeoutVoteCast` exposes no tally getter at all, so a timeout count has to be tracked locally.

---

## Reference the contract, acquire it safely

Contract DLLs are **provider-owned**: compile-time only. A shipped copy forks the type identity and `TryGetSharedInterface<T>` silently stops matching.

```xml
<Reference Include="MixScrims.Contract">
  <HintPath>$(MSBuildThisFileDirectory)MixScrims.Contract.dll</HintPath>
  <ExcludeAssets>runtime</ExcludeAssets>
  <Private>false</Private>
</Reference>
```

Copy it from `csgo/addons/swiftlys2/plugins/MixScrims/resources/exports/`, and verify it is **absent from your `publish/` output**.

Now acquire the interface. The CLR resolves a method's type references while JIT-compiling that method, *before* its `try` block exists, so a missing contract DLL throws at the **caller's** frame and escapes any in-body `catch` — taking every plugin on the server down with it. Use a three-part split, applied to **every** method that names the contract type:

```csharp
private IMixScrims? _mixScrims;
private bool _mixScrimsAvailable;        // read this, never the field

private void TryAcquireMixScrims(IInterfaceManager im)
{
    bool registered;                     // no reference to IMixScrims in this body
    try { registered = im.HasSharedInterface("MixScrims.API"); }
    catch { return; }
    if (!registered) return;

    try { AcquireMixScrimsInner(im); }
    catch (Exception ex) when (ex is FileNotFoundException or TypeLoadException
                                  or BadImageFormatException or MissingMemberException)
    {
        Core.Logger.LogWarning("MixScrims.Contract not loadable. ({Message})", ex.Message);
    }
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void AcquireMixScrimsInner(IInterfaceManager im)
{
    im.TryGetSharedInterface<IMixScrims>("MixScrims.API", out _mixScrims);
    _mixScrimsAvailable = _mixScrims != null;
}
```

Call it from **both** `UseSharedInterface` (cold boot) and `OnSharedInterfaceInjected` (hot reload, or a provider that loaded after you). Settle availability in `OnAllPluginsLoaded` — during `Load` the fields are still stale on a hot reload. Then gate on the bool everywhere: `if (_mixScrims == null)` inside a method that has no other reason to name the type crashes in exactly the same way the acquire helper did.

Finally, **detach in `Unload`**. MixScrims does not auto-unsubscribe, so every `+=` needs its `-=` there, alongside anything else you switched on. `IMixScrims` implements `IDisposable`, but MixScrims owns the instance and disposes it — drop your reference and nothing more.

---

See also: [API Reference](API-Reference) · [API Integration](API-Integration) · [Events](Events) · [Match Flow](Match-Flow) · [Replacing the Built-in UI](Replacing-The-Built-In-UI) · [Configuration](Configuration)
