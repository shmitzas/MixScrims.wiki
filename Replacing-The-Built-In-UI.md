Replace MixScrims' built-in Panorama menus and center-HTML with your own UI, end to end.

Condensed from **MixScrimsManager**, the layer running on `rampage.lt`. Every warning here is a bug that shipped.

**Read first:** [API Integration](API-Integration) — [suppression](API-Integration#presentation-suppression), [drivers](API-Integration#match-flow-drivers), [snapshots](API-Integration#snapshot-queries).

---

## The rule

> **MixScrims owns match state. You own pixels.**

| Do | Never |
|---|---|
| Subscribe to [events](Events), read [snapshots](API-Integration#snapshot-queries) | Call `SetMatchState()` to advance a phase |
| Route every click through a **driver** | Call `AddPlayerToPickedCtPlayers()` to pick someone |
| Cache only for rendering | Tally votes yourself |

A driver (`CastMapVote`, `PickPlayerForTeamBySlot`, `ChooseStartingSide`, …) is a pass-through to the handler the built-in button invokes, so tallies, events and phase transitions run unchanged. `AddPlayerToPicked*Players` only appends to a list — no pick index, no `PlayerPickedForTeam`, no phase advance.

---

## What you must replace

Thirteen surfaces. Ship fewer and that phase has no UI, so the match stalls.

| Surface | Opens on | Driver |
|---|---|---|
| Map vote ballot | `MapVotingStarted`, `MapVoteMenuRequested` | `CastMapVote()` |
| Team pick | `TeamPickingStarted`, `PlayerPickedForTeam` | `PickPlayerForTeamBySlot()` |
| Admin captain picker | `CaptainMenuRequested` | `SetCtCaptain()` / `SetTCaptain()` |
| Volunteer captain | `VolunteerCaptainMenuRequested` | `VolunteerAsCaptain()` |
| Starting side — captains on | `PickingStartingSideStarted` | `ChooseStartingSide()` |
| Starting side — `DisableCaptains` | `KnifeRoundWon` | `ChooseStartingSide()` |
| Timeout vote | `TimeoutVoteStarted` | `CastTimeoutVote()` |
| Surrender vote | `SurrenderVoteStarted` | `CastSurrenderVote()` |
| Vote kick | `VoteKickStarted` | `CastVoteKickVote()` |
| Ready counter *(HUD)* | 1 Hz tick + `PlayerReadyChanged` | — |
| Timeout countdown *(HUD)* | `TimeoutStarted` / `TimeoutTick` / `TimeoutEnded` | — |
| Vote-kick progress *(HUD)* | `VoteKickCast` | — |
| Surrender banner *(HUD)* | `SurrenderVoteResult` | — |

`!captain`, `!volunteer_captain` and `!revote` stay registered by MixScrims — it owns the permission gate, state check and argument parsing. Under suppression they raise the matching `*MenuRequested` event instead of opening a menu. **Never register them yourself.** A bare `!captain` arrives as `side == null`; render a side chooser.

---

## Step 1 — Suppression

Two booleans on the MixScrims side, both `false` by default.

| | Config flag | `SetBuiltIn*Suppressed(true)` |
|---|---|---|
| Applied | Once, at MixScrims load | When your plugin calls it |
| Your plugin fails to load | **UI gone, match stalls** | Never fires, MixScrims' UI stays |

**Use the runtime call; leave the config flags alone.** It can only execute from a live plugin, which makes *"no consumer ⇒ no suppression"* structural instead of something an operator must remember.

```csharp
_mixScrims.SetBuiltInMenusSuppressed(true);
_mixScrims.SetBuiltInCenterHtmlSuppressed(true);
```

The override is **sticky until MixScrims unloads** — a `config.jsonc` reload deliberately does not re-seed it, so no admin edit can take the UI back mid-match. The flip side: your `Unload` is the only thing that returns it ([Step 4](#step-4--wire-up)).

The config flags exist for servers with no in-game UI at all — an external dashboard or Discord-driven lobby.

Read the live values any time with `AreBuiltInMenusSuppressed()` / `IsBuiltInCenterHtmlSuppressed()`.

---

## Step 2 — Project setup

Contract DLLs are **provider-owned**: compile-time only. A shipped copy forks the type identity and `TryGetSharedInterface<T>` silently stops matching.

```xml
<Reference Include="MixScrims.Contract">
  <HintPath>$(MSBuildThisFileDirectory)MixScrims.Contract.dll</HintPath>
  <ExcludeAssets>runtime</ExcludeAssets>
  <Private>false</Private>
</Reference>
```

Copy it from `csgo/addons/swiftlys2/plugins/MixScrims/resources/exports/`; repeat for your HUD provider's contract.

- Mirror `SuppressBuiltInMenus` / `SuppressBuiltInCenterHtml` in your own config so an operator can A/B without editing two files.
- Define only translation keys MixScrims does **not** own. Shared keys (`menu.map_voting`, `menu.captain_pick`, `menu.team_picking`, `menu.side_picking`, `menu.timeout_vote`, `menu.surrender_vote`, `menu.votekick`) resolve from MixScrims first — [Rule 4](#rule-4--strip-markup).
- Split across partial-class files by surface: `EventBridge`, `MenuManager`, `HudManager`, `Helpers`.

> Examples use **CustomHUD** (`CustomHud.HudApi.v1` + `CustomHud.MenuApi.v1`). Nothing in the MixScrims half depends on it — for another provider only the rendering calls change.

---

## Step 3 — Acquire the interfaces

Both dependencies are **soft**. The CLR resolves a method's type references while JIT-compiling it, *before* its `try` block exists — so a missing contract DLL throws at the **caller's** frame and escapes any in-body `catch`.

Three-part split, required for **every** method that touches the typed field:

```csharp
private IMixScrims? _mixScrims;
private bool _mixScrimsAvailable;        // read this, never the field

private void TryAcquireMixScrims(IInterfaceManager im)
{
    // No reference to IMixScrims anywhere in this body.
    bool registered;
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

Call it from **both** `UseSharedInterface` (cold boot) and `OnSharedInterfaceInjected` (hot reload, or a provider that loaded after you).

`if (_mixScrims == null)` inside `OnAllPluginsLoaded` crashes the same way the acquire helper did — read the bool.

---

## Step 4 — Wire up

Decide availability in `OnAllPluginsLoaded`; during `Load` the fields are still stale on a hot reload.

```csharp
public override void OnAllPluginsLoaded()
{
    if (!_mixScrimsAvailable) return;                 // inert

    // Suppressing with nothing to replace it leaves NO match-flow UI at all.
    if (!_hudAvailable || !_menuAvailable) return;    // fail open

    WireUpInner();
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void WireUpInner()
{
    if (_wired) return;
    _wired = true;

    SubscribeMixScrimsEvents();
    Core.Event.OnClientDisconnected += OnClientDisconnected;
    _hudApi!.OnHudRespawned += OnHudRespawned;

    ApplySuppression(true);
    EnsureReadyHudTicker();
    RunOnGameThread(HydrateFromSnapshots);
}
```

That fail-open branch is the most important line in the file.

One method for both directions, so restore can never drift from apply:

```csharp
private void ApplySuppression(bool on)
{
    _mixScrims!.SetBuiltInMenusSuppressed(on && _cfg.SuppressBuiltInMenus);
    _mixScrims.SetBuiltInCenterHtmlSuppressed(on && _cfg.SuppressBuiltInCenterHtml);
}

public override void Unload()
{
    if (!_wired) return;
    _wired = false;

    UnsubscribeMixScrimsEvents();      // MixScrims does NOT auto-unsubscribe
    _hudApi!.OnHudRespawned -= OnHudRespawned;
    Core.Event.OnClientDisconnected -= OnClientDisconnected;

    RunOnGameThread(() => { CloseAllTrackedMenus(); ReleaseAllHuds(); });
    ApplySuppression(false);           // hand the UI back
}
```

### Hydrate on attach

You can attach mid-match. Renderers are snapshot-driven, so re-running them reproduces the current phase:

```csharp
private void HydrateFromSnapshots()
{
    // Nothing to paint for an empty server, and a HUD registered before anyone
    // connects is invisible to them. The join path re-runs this.
    if (!HumanPlayers().Any()) return;

    var state = _mixScrims!.GetCurrentMatchState();
    if (ShowsReadyHud(state)) RefreshReadyHud();

    if (state == MatchState.MapVoting)
    {
        _mapBallot = [.. _mixScrims.GetVoteableMapDisplayNames()];
        RefreshMapVoteHud();
        foreach (var p in HumanPlayers()) OpenMapVoteMenu(p.SteamID);
    }
    if (state == MatchState.PickingTeam)         OpenTeamPickMenuForActiveCaptain();
    if (state == MatchState.PickingStartingSide) OpenSidePickMenuFromSnapshot();

    if (_mixScrims.GetActiveTimeoutTeam() is { } team)
        ShowTimeoutHud(team, _mixScrims.GetActiveTimeoutRemainingSeconds());
}
```

---

## Four rules

Each was a shipped bug. They apply to every snippet in [Step 5](#step-5--surfaces).

### Rule 1 — Guard the game thread

HUD APIs are game-thread only and throw off-thread. MixScrims raises events from command / game-event dispatch, and its `SafeInvoke` **swallows the exception** — so the update vanishes with no error. Symptom: *chat updates, HUD doesn't; reconnecting fixes it.*

```csharp
if (!Core.IsGameThread) { Core.Scheduler.NextTick(RefreshReadyHud); return; }
```

One line per renderer entry point. Nested helpers inherit the thread.

### Rule 2 — Never drive from inside a click handler

Re-entering the menu manager from its own click dispatch is unsafe, and closing a menu is a native despawn. Hop to `NextTick` first.

### Rule 3 — Claim guard, released on open, never on close

`NextTick` leaves the menu interactive until a MixScrims event closes it, so a second click in that window drives the same action twice.

```csharp
private readonly HashSet<string> _pendingMenuActions = [];

private bool ClaimMenuAction(string key)
{
    if (_pendingMenuActions.Add(key)) return true;
    // Swallowed clicks are invisible in-game — the menu just stops responding.
    _logger.LogWarning("Menu action '{Key}' ignored: still in flight.", key);
    return false;
}

private void ReleaseMenuActions(string prefix)
    => _pendingMenuActions.RemoveWhere(k => k.StartsWith(prefix, StringComparison.Ordinal));
```

**The trap:** MixScrims raises its event *synchronously inside the drive call*, and your handler for that event closes the menu. Release on that close and the guard frees during click 1, so click 2's queued callback drives again:

```
A: claim → drive → event (sync) → your handler closes menu → release → return
B: claim succeeds AGAIN → drives a second time
```

Affects `CastMapVote`→`MapVoteCast`, `PickPlayerForTeamBySlot`→`PlayerPickedForTeam`, `ChooseStartingSide`→`StartingSideChosen`.

Release **only** on menu open, driver failure, or teardown. For each `ReleaseMenuActions` call site ask: *can the guarded action itself reach this line?* If yes, move it to open.

> Symptom: two identical chat lines both reading `[1 votes]`. The re-cast hits MixScrims' "already voted" path (−1 then +1), so the count never moves. **Identical tallies on repeated lines = a re-cast, not two voters.**

### Rule 4 — Strip markup

Panorama dialog vars render plain text; MixScrims' translations carry HTML tags and `[color]` chat tokens that come out literally.

```csharp
private static readonly Regex MarkupRegex = new(@"<[^>]*>|\[/?[A-Za-z]+\]", RegexOptions.Compiled);

internal static string Plain(string? v)
    => string.IsNullOrEmpty(v) ? "" : MarkupRegex.Replace(v, "").Trim();
```

Resolve through MixScrims' localizer first so both plugins stay in sync, then fall back to yours:

```csharp
private string Loc(ulong steamId, string key, params object[] args)
{
    var resolved = _mixScrims?.GetLocalizedString(steamId, key, args);
    if (!IsMissingTranslation(resolved, key)) return Plain(resolved);

    var own = args.Length == 0 ? Core.Localizer[key] : Core.Localizer[key, args];
    return IsMissingTranslation(own, key) ? Plain(key) : Plain(own);
}

// SwiftlyS2 echoes the key back on a miss, prefixed with the resolved language
// ("en.hud.ready.title") — comparing to the bare key treats every miss as a hit.
private static bool IsMissingTranslation(string? resolved, string key)
    => string.IsNullOrEmpty(resolved)
       || resolved == key
       || resolved.EndsWith('.' + key, StringComparison.Ordinal);
```

---

## Step 5 — Surfaces

### Ready counter

The hardest one. It must survive an `mp_restartgame` entity cull, a changelevel landing back in Warmup (which fires **no** state change), and joiners.

**A broadcast HUD must be re-registered, not repainted, when a client joins.** The client builds its Panorama panel from the entity's *creation* message, so `SetText` to someone who missed it lands on nothing, silently.

Permanent 1 Hz ticker, with the state gate **and** the lazy registration inside the tick:

```csharp
private void ReadyHudTick()
{
    var state = _mixScrims!.GetCurrentMatchState();
    if (!ShowsReadyHud(state)) { _readyHudViewers.Clear(); ReleaseReadyHud(); return; }

    var viewers = HumanPlayers().Select(p => p.SteamID).ToHashSet();
    var joined = viewers.Any(s => !_readyHudViewers.Contains(s));
    _readyHudViewers.Clear();
    foreach (var s in viewers) _readyHudViewers.Add(s);

    // Drop the handle so the NEXT tick re-registers with the joiner present.
    if (joined && _readyHud != null) { ReleaseReadyHud(); return; }

    RefreshReadyHud();
}

// Keep this one predicate — it was copy-pasted into four places once and drifted.
private static bool ShowsReadyHud(MatchState s)
    => s is MatchState.Warmup or MatchState.MapChosen;
```

```csharp
private void RefreshReadyHud()
{
    if (!Core.IsGameThread) { Core.Scheduler.NextTick(RefreshReadyHud); return; }

    EnsureReadyHudTicker();   // before registering, so a refusal is retried next tick
    _readyHud ??= _hudApi!.RegisterHud(ReadyHudKind, "countdown", HudAnchor.MiddleCenter);
    if (_readyHud == null) return;

    // GetReadyPlayers().Count is NOT a counter: bots share SteamID 0 and are never
    // in the ready list, so a TestMode lobby reads 0/10 while chat says 9/10.
    _hudApi.SetText(_readyHud, "countdown",
        $"{_mixScrims!.GetEffectiveReadyCount()}/{_mixScrims.GetPlayersRequiredToStart()}");
    _hudApi.SetVisible(_readyHud, true);

    // Per-player state outranks global in CS2, so a stale per-slot override
    // silently defeats SetVisible. Re-assert every tick.
    foreach (var p in HumanPlayers())
        _hudApi.SetVisibleForPlayer(_readyHud, p.SteamID, true);
}
```

`ReleaseReadyHud` must **not** cancel the ticker — it is the permanent driver and has to outlive the phase so it can bring the counter back next match. Cancel only at teardown.

`GetReadyPlayers()` / `IsPlayerReady()` stay correct for per-player questions, just never as a count.

### Map vote

```csharp
private void OpenMapVoteMenu(ulong steamId)
{
    if (_menuApi == null || steamId == 0 || _mapBallot.Count == 0) return;

    ReleaseMenuActions($"mapvote:{steamId}");   // here and nowhere else — Rule 3

    var builder = _menuApi.CreateBuilder()
        .SetLayout("menu")
        .SetTitle(Loc(steamId, "menu.map_voting"))
        .SetCloseOnDeath(false)
        .SetCloseOnRoundChange(false);

    for (var i = 0; i < _mapBallot.Count; i++)
    {
        var map = _mapBallot[i];                // capture per iteration
        builder.AddButton($"map_{i}", Plain(map), player =>
        {
            var voter = player.SteamID;
            Core.Scheduler.NextTick(() =>
            {
                if (!ClaimMenuAction($"mapvote:{voter}")) return;
                try { _mixScrims?.CastMapVote(voter, map); }
                catch (Exception ex) { _logger.LogWarning(ex, "CastMapVote failed."); }
            });
            return Task.CompletedTask;
        });
    }

    if (builder.Build().OpenForPlayer(steamId) == OpenResult.Ok)
        _mapVoteMenuTargets.Add(steamId);
}
```

- `mapDisplayName` must be the exact `DisplayName` from `maps.jsonc`. Matching is case-insensitive, but a map off the **current** ballot is rejected even though it exists in the file (`DisallowVotePreviousMaps`).
- Sort the tally by votes descending with **ballot index breaking ties**, or equally-voted rows shuffle between refreshes.
- Sharing an anchor with the ballot? Reveal *then* close on `MapVoteCast` — a `MenuClosed` handler re-evaluates visibility on the next tick.
- **`!revote` needs its own handler.** It is a silent no-op unless you answer `MapVoteMenuRequested`, and it is the one open path that can arrive with no preceding `MapVotingStarted` (you attached mid-vote) — re-read the ballot rather than no-opping on an empty cache.

### Team picking — slot-keyed only

**Bots are SteamID `0`**, so `GetUnpickedPlayers()` filters them out while MixScrims' own picker lists them. In a `TestMode` lobby the pool is mostly bots, so a SteamID-keyed menu renders **empty**, never opens, and stalls the phase.

```csharp
if (mix.GetActivePickingTeam() is not { } activeTeam) return;
var captainSteamId = (activeTeam == Team.CT ? mix.GetCtCaptain() : mix.GetTCaptain()) ?? 0;
var unpickedSlots = mix.GetUnpickedPlayerSlots().ToList();
if (captainSteamId == 0 || unpickedSlots.Count == 0) return;

ReleaseMenuActions("pick:");     // clears claims leaked by a pick that fired no event

var builder = _menuApi.CreateBuilder()
    .SetLayout("menu")
    .SetTitle(Loc(captainSteamId, "menu.team_picking", TeamShortLabel(captainSteamId, activeTeam)))
    // Mandatory and phase-blocking: a dismissible menu strands everyone.
    .SetClosableByUser(false);

foreach (var slot in unpickedSlots)
{
    var target = slot;
    builder.AddButton($"pick_{target}", PlayerNameBySlot(target), player =>
    {
        var captain = player.SteamID;
        Core.Scheduler.NextTick(() =>
        {
            // Keyed per slot: a rejected pick would otherwise leave the guard set
            // and silently swallow every remaining option.
            if (!ClaimMenuAction($"pick:{captain}:{target}")) return;
            DrivePickPlayer(captain, target);
        });
        return Task.CompletedTask;
    });
}
```

- `captainSteamId` stays a SteamID — captains are always human.
- Reopen for the next captain on `PlayerPickedForTeam`, via `NextTick`.
- `SetClosableByUser(false)` blocks dismissal, not eviction by another menu. Re-open from `MenuClosed`, deferred — a replacement fires `Closed` before the new menu opens.

> **Auto-pick is bot-captain only.** A human captain is always prompted, so if one *looks* auto-picked for, your menu came up empty.

### Captain + volunteer

Both events carry a nullable `side`; `null` means the bare command, so show a side chooser first.

| Flow | Event | Terminate at |
|---|---|---|
| `!captain` — admin force-set, bypasses every check | `CaptainMenuRequested` | `SetCtCaptain()` / `SetTCaptain()` |
| `!volunteer_captain` — full eligibility chain, chats its own rejections | `VolunteerCaptainMenuRequested` | `VolunteerAsCaptain()` |

The candidate list has exactly **one** disqualifier — already holding a captain slot:

```csharp
var candidates = HumanPlayers().Select(p => p.SteamID).ToList();
candidates.RemoveAll(sid => sid == 0 || sid == mix.GetCtCaptain() || sid == mix.GetTCaptain());
```

> Seeding from `GetReadyPlayers()` hides every un-readied player. Readiness is not a captain criterion, and `!captain` runs during Warmup when readiness is partial — so the truncated list looks correct whenever nobody has readied yet.

Confirm needs its own commit latch: `CaptainAssigned` is what closes your menu, and it **never fires on a no-op re-select**, so a second click drives the setter twice. Close *before* driving — the drivers fire `CaptainAssigned` synchronously.

> Open each step with `OpenForPlayer`, not as a submenu. A provider that treats an explicit close as "go back" resurrects the candidate picker after the flow has finished.

### Knife round + starting side

One driver, two modes:

| `DisableCaptains` | `ChooseStartingSide` behaviour |
|---|---|
| `false` | The winning captain's choice applies immediately |
| `true` | One vote from a winning-team player; majority wins once all have voted |

Who you prompt differs — and `PickingStartingSideStarted` **never fires** with captains disabled, because there is no captain to prompt:

```csharp
private void OnKnifeRoundWon(Team winner)
{
    ShowKnifeHud(winner);
    if (!_mixScrims!.GetCaptainsEnabled() && winner is Team.CT or Team.T)
        Core.Scheduler.NextTick(() => OpenSideVoteMenusForTeam(winner));
}

private void OnPickingStartingSideStarted(ulong captainSteamId)
    => Core.Scheduler.NextTick(() => OpenSidePickMenu(captainSteamId));
```

**Don't rely on the event alone.** It fires exactly once, and MixScrims skips it entirely if the captain's player ref went stale across the knife-round restart — stranding the phase with no prompt and no recovery. Add a state-driven path, idempotent so whichever lands first wins:

```csharp
if (current == MatchState.PickingStartingSide)
    // NextTick: the state is set BEFORE the winning captain is assigned.
    Core.Scheduler.NextTick(OpenSidePickMenuFromSnapshot);
else
    CloseSidePickMenu();   // also clears the open-once guard for the next match

private void OpenSidePickMenu(ulong steamId)
{
    if (!_sidePickMenuTargets.Add(steamId)) return;   // both paths race; first wins
    ReleaseMenuActions($"side:{steamId}");
    // Stay / Switch, each claiming "side:{chooser}" inside NextTick
}
```

`GetStartingSidePicker()` returns null for captains-disabled, a bot picker, or an inactive phase — that is "don't prompt", not an error.

### Timeout countdown

Register on `TimeoutStarted`, repaint one slot per `TimeoutTick` (1 Hz), release on `TimeoutEnded`. Cache `_timeoutTeam` / `_timeoutRemaining` for the respawn repaint.

```csharp
private void OnTimeoutStarted(Team team, int durationSeconds)
{
    // The <=2-player auto-pass path skips the vote entirely, so never assume
    // a vote preceded a timeout — clear stale vote UI here.
    CloseVoteMenus(VoteKind.Timeout);
    ReleaseVoteHud();
    ShowTimeoutHud(team, durationSeconds);
}
```

### Yes/No ballots — timeout · surrender · vote kick

One shape. Eligible voters are the team roster minus the vote-kick target; skip prompting anyone MixScrims already counted (the kick initiator auto-votes yes).

```csharp
var voters = HumanPlayersOnTeam(team)
    .Where(p => p.SteamID != targetSteamId)
    .Select(p => p.SteamID)
    .ToList();

session.Eligible = voters.Count;
session.Audience.UnionWith(voters);

foreach (var steamId in voters.Where(sid => sid != skipSteamId))
    OpenVoteMenu(kind, steamId);
```

**These three are team-private.** The tally — result included — must never reach the opposing team or spectators. The map vote is server-wide and unaffected.

**Authoritative counts differ per event:**

| Event | Source |
|---|---|
| `VoteKickCast` | `VoteKickCastEventArgs.CurrentYesCount` / `CurrentTotalCast` / `EligibleVotes` |
| `SurrenderVoteCast` | `GetSurrenderVoteTally()` → `(Yes, Cast, Eligible)` |
| `TimeoutVoteCast` | neither — count locally |

`Eligible` is the whole electorate on both getters, so `Cast / Eligible` is a safe denominator and `Cast` can never exceed it. (Timeout is the odd one out: it exposes no tally and its pass threshold sits one *below* its electorate, so a timeout legitimately closes before every ballot is in.)

**The electorate shrinks when a voter disconnects.** MixScrims re-sizes it and re-checks the outcome, so a vote the disconnect just settled resolves immediately rather than at timer expiry — and a vote kick whose *target* leaves closes on the spot. Mirror that in your own session state (see Step 6) or your denominator keeps a voter who can never answer, and with no further cast event to correct it, for the rest of the vote.

**Pick menus and the map ballot go stale on a disconnect too, and no event tells you.** There is no `PlayerDisconnected` event on the contract: MixScrims withdraws the leaver's map vote and re-sizes the pick pool from its own disconnect handler, but your UI only learns about it if you hook `Core.Event.OnClientDisconnected` yourself. Rebuild an open pick menu from `GetUnpickedPlayerSlots()` and re-read `GetMapVoteTallies()` there, **one tick later** so MixScrims has already run — and drop the leaver's slot explicitly, because a disconnecting player can still be listed during the event.

Close the caster's ballot so the tally can take the anchor, but leave un-answered voters' menus alone — re-opening one to restate a count despawns and respawns it mid-vote.

Two backstops:

- Leaving `MatchState.Match` clears every ballot. The `<=2`-player auto-pass raises a vote *start* with no *result*.
- A hard ceiling (longer than MixScrims' longest vote window, 30 s) on an undecided tally.

---

## Step 6 — Respawns, joins, disconnects

A HUD entity respawns on a map change, after a mid-map cull, and ~2 s after a client joins. **Every dialog var, class and anchor override is gone.** Re-emit everything, including any cache you keep to skip redundant writes:

```csharp
private void OnHudRespawned(string kindId)
{
    switch (kindId)
    {
        case ReadyHudKind: RefreshReadyHud(); break;

        case MapVoteHudKind:
            Array.Fill(_mapVoteFillClass, string.Empty);  // "already applied" cache
            _mapVoteWinnerRow = -1;
            _mapVotePickedRow.Clear();                    // per-player marks died too
            RefreshMapVoteHud();
            break;

        case TimeoutHudKind:
            if (_timeoutTeam is { } team) ShowTimeoutHud(team, _timeoutRemaining);
            break;
    }
}
```

That is why every renderer reads a snapshot or cached field rather than the event payload alone — the renderer *is* the re-apply path.

```csharp
private void OnClientDisconnected(IOnClientDisconnectedEvent ev)
{
    var steamId = Core.PlayerManager.GetPlayer(ev.PlayerId)?.SteamID ?? 0;
    if (steamId == 0) return;

    _menuApi?.CloseActiveMenu(steamId);
    _hudApi?.CloseAllForPlayer(steamId);
    ForgetPlayer(steamId);   // menu targets, vote sessions, claim keys
}
```

> `ForgetPlayer` must also **shrink any running vote's eligible count**, floored at the ballots already counted — MixScrims shrinks its own, and nothing else will correct yours if the leaver was the last outstanding voter. Skip the shrink once you have pinned a result: those numbers are final.

> `OnClientPutInServer` fires **before** the player is valid. A handler guarded with `!player.IsValid` never runs at all, because `IsValid` demands a pawn. Filter on `IsFakeClient` only, or drive join handling from a tick.

---

## Step 7 — Deploy

```
dotnet publish -c Release
```

Load order does not matter — `UseSharedInterface` / `OnSharedInterfaceInjected` / `OnAllPluginsLoaded` cover every sequence. Check the first boot:

```
Dependencies — MixScrims.API=True, CustomHud.HudApi.v1=True, CustomHud.MenuApi.v1=True
Suppression applied: menus=True, centerHtml=True
```

`MixScrims.API=False` ⇒ plugin inert, MixScrims keeps its UI. **Verify the contract DLLs are absent from `publish/`.**

---

## Checklist

- [ ] Suppression comes from `SetBuiltIn*Suppressed`, not MixScrims' config flags
- [ ] Contract DLLs absent from `publish/`
- [ ] Missing HUD provider ⇒ suppression **not** applied
- [ ] `Unload` restores suppression and detaches every handler
- [ ] Ready counter survives a changelevel back into Warmup, and is visible to a late joiner
- [ ] Ready numbers from `GetEffectiveReadyCount()` / `GetPlayersRequiredToStart()`
- [ ] Map vote opens for every human; `!revote` reopens it
- [ ] Team pick works in a bot-only `TestMode` lobby, and reopens for the next captain
- [ ] `!captain` / `!volunteer_captain` work bare **and** with a side argument
- [ ] Starting-side prompt appears with captains on (event), off (team vote), and when the event is skipped (snapshot)
- [ ] All three Yes/No ballots open, tally and resolve — and are **invisible to the other team**
- [ ] A vote that auto-passes without a result still clears its UI
- [ ] Double-clicking any button drives the action exactly once
- [ ] No string renders as `{s:slot}` or a raw `[color]` token

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| Chat count updates, HUD does not; reconnecting fixes it | Sync HUD call off the game thread, swallowed by MixScrims' `SafeInvoke`. Add the [Rule 1](#rule-1--guard-the-game-thread) guard. |
| HUD invisible to one player, fine for everyone else | They joined after the entity spawned and never built the panel. Re-register, do not repaint. |
| HUD stops updating mid-map with no error | `mp_restartgame` culled the entity. Drive registration from a ticker. |
| Two identical chat lines, identical tallies | Double-drive. The claim is being released on a close the action itself triggers — [Rule 3](#rule-3--claim-guard-released-on-open-never-on-close). |
| Team pick menu never opens on a test server | Built from `GetUnpickedPlayers()`; bots are SteamID `0` and filtered out. Use the slot-keyed surface. |
| Phase stalls after the knife round | `PickingStartingSideStarted` was skipped. Add the `GetStartingSidePicker()` snapshot path. |
| `!captain` does nothing | Either you registered the command yourself, or you are not handling `CaptainMenuRequested`. |
| `!revote` does nothing | `MapVoteMenuRequested` is unhandled. Under suppression it is a silent no-op. |
| A menu label shows `<font color=…>` or `[green]` literally | Markup reached a dialog var. Route it through `Plain()`. |
| A HUD slot shows a literal `{s:something}` | That slot was never written. Write `""` or hide it. |
| Captain candidate list is missing players | Seeded from `GetReadyPlayers()`. The only disqualifier is already being a captain. |

---

## Reference implementation

| File | Responsibility |
|---|---|
| `MixScrimsManager.cs` | Lifecycle, soft-dep acquisition, suppression, config |
| `Managers/EventBridge.cs` | Subscribe / unsubscribe, snapshot hydration, every handler |
| `Managers/MenuManager.cs` | Map vote, Yes/No ballots, team pick, side pick, claim guards |
| `Managers/CaptainFlow.cs` | `!captain` / `!volunteer_captain` multi-step flows |
| `Managers/HudManager.cs` | Ready counter, tallies, timeout, knife banner, respawn re-apply |
| `Shared/Helpers.cs` | `Plain()`, `Loc()`, game-thread marshalling, player lookups |

See also: [API Integration](API-Integration) · [Events](Events) · [Match Flow](Match-Flow) · [Configuration](Configuration)
