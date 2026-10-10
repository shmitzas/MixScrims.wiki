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

Per-driver guards and rejection reasons: [API Reference — Match flow drivers](API-Reference#match-flow-drivers). Three properties hold across all of them:

- **No return value, no exception.** A driver whose preconditions fail is a silent no-op to you and a Warning in the server log. Confirm through the event, never through the call.
- **SteamID64 everywhere, `0` always rejected — and bots share SteamID `0`**, which is why picking has a slot-keyed overload. `GetUnpickedPlayers()` filters bots out; `GetUnpickedPlayerSlots()` keeps them. Build pick input from slots, or a `TestMode` lobby has nothing pickable and the phase stalls.
- **Suppression is orthogonal.** Drivers work whether or not MixScrims' built-in UI is on. [Suppressing it](Replacing-The-Built-In-UI#step-1--suppression) only makes your drivers the *sole* input path.

### Captains: two different doors

`VolunteerAsCaptain` runs the full `!volunteer_captain` eligibility chain — captains enabled, volunteering enabled, Warmup / MapLoading / MapChosen, slot free, not already a captain — and messages the player in chat on rejection. `SetCtCaptain` / `SetTCaptain` are admin-force setters that bypass every one of those checks and overwrite an existing captain. Pick the one whose authority model matches your caller.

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

Captains are independent of the rosters: nothing on this path elects one, so set them with `SetCtCaptain()` / `SetTCaptain()` if your flow needs them. And if the lobby should hold still while you seed, [hold phase progression](API-Reference#setphaseprogressionheld--isphaseprogressionheld) first — a ready check firing mid-seed can open map voting underneath you.

---

## Three calls that do less than they look

**`StartKnifeRound()` seals the pick rosters — but only out of team picking.** At the end of the pick phase it promotes the picked rosters to the playing ones and latches them for the match. From anywhere else it runs the knife round and leaves the rosters untouched, so a knife round staged earlier — a captain election before picking, say — does not consume the pick phase that follows. For a knife round with no plugin-side flow at all, call `SetMatchState(MatchState.KnifeRound)` and exec the knife cfg yourself.

**After a match, reset before changing map: `CancelMatch()` then `ChangeMap(...)`.** Only the reset clears the playing rosters, captains and ready list; `ChangeMap()` alone carries the finished match's rosters onto the new map. The state itself is safe either way — a map change out of `Ended` comes up in `Warmup`, not `Ended`, where RTV and `!ready` are both inert.

**Releasing `SetPhaseProgressionHeld(false)` does not re-run the decision it blocked.** The ready check is edge-triggered by `!ready`, `!unready` and disconnects, so a lobby that readied up while you held it stays exactly where it is on release. `ForceAllPlayersToReady()` will not nudge it — it only adds players who are not already ready, so against a fully-ready lobby it does nothing at all. Call `StartMapVoting()` or `StartTeamPicking()` yourself.

## Call on the game thread

Most of `IMixScrims` resolves a player through a CS2 native: the SteamID or slot you pass is looked up against the live player list, and the roster members walk `IPlayer` entries the engine owns. Off the game thread that lookup is an access violation, and .NET deliberately refuses to deliver a corrupted-state exception to a managed `catch` — so the process dies rather than your call failing. A `try`/`catch` around the call buys you nothing.

Anything arriving from outside the game loop is off-thread: an HTTP callback, a `Task.Run` body, a `System.Threading.Timer` callback, a Discord gateway event, an RCON reply. Marshal first.

```csharp
if (!Core.IsGameThread) { Core.Scheduler.NextTick(DoTheWork); return; }
```

**The two menu APIs answer this question differently.** A built-in SwiftlyS2 menu click (`Core.MenusAPI`) is dispatched through `Task.Run` and reaches your handler **off** the game thread. A CustomHUD menu click runs **inline on** the game thread. Check which your provider is rather than assuming.

Six drivers marshal internally and are safe to call from any thread: `CastMapVote`, `CastTimeoutVote`, `CastSurrenderVote`, `CastVoteKickVote`, `PickPlayerForTeam(BySlot)` and `ChooseStartingSide`. `VolunteerAsCaptain`, `SetCtCaptain(ulong)` and `SetTCaptain(ulong)` do **not** — they run synchronously, so the rule above applies to them in full. So does every snapshot query except `GetMapVoteTallies()`, `GetVoteableMapDisplayNames()` and `GetMapVoteSecondsRemaining()`, which read no native state and snapshot before returning.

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

Because those six drivers land on the **next game tick**, a snapshot query read immediately after one still returns the pre-call state:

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
