- [What you must replace](#what-you-must-replace)
- [Step 1 — Suppression](#step-1--suppression)
- [Step 2 — Project setup](#step-2--project-setup)
- [Step 3 — Wire up](#step-3--wire-up)
  - [Hydrate on attach](#hydrate-on-attach)
- [Four rules](#four-rules)
  - [Rule 1 — Guard the game thread](#rule-1--guard-the-game-thread)
  - [Rule 2 — Never drive from inside a click handler](#rule-2--never-drive-from-inside-a-click-handler)
  - [Rule 3 — Claim guard](#rule-3--claim-guard)
  - [Rule 4 — Strip markup](#rule-4--strip-markup)
- [Step 4 — Surfaces](#step-4--surfaces)
  - [Ready counter](#ready-counter)
  - [Map vote](#map-vote)
  - [Team picking](#team-picking)
  - [Captain + volunteer](#captain--volunteer)
  - [Knife round + starting side](#knife-round--starting-side)
  - [Timeout countdown](#timeout-countdown)
  - [Yes/No votes — timeout · surrender · vote kick](#yesno-votes--timeout--surrender--vote-kick)
- [Step 5 — Respawns, joins, disconnects](#step-5--respawns-joins-disconnects)
- [Step 6 — Deploy](#step-6--deploy)
- [Checklist](#checklist)
- [Troubleshooting](#troubleshooting)
- [Suggested file layout](#suggested-file-layout)

Replace MixScrims' built-in Panorama menus and center-HTML with your own UI.
MixScrims owns match state, you own what is drawn, and every button you draw ends
in a **driver** — a guarded `IMixScrims` member that runs the same internal handler a built-in
menu button does ([glossary](API-Integration#glossary)) — so never advance a phase or tally a
vote yourself ([Division of
responsibility](Controlling-Match-Flow#division-of-responsibility)).

---

## What you must replace

Thirteen surfaces, numbered below. Ship fewer and that phase has no UI, so the match stalls.

| # | Surface | Opens on | Driver |
|---|---|---|---|
| 1 | Map vote menu | `MapVotingStarted`, `MapVoteMenuRequested` | `CastMapVote()` |
| 2 | Team pick | `TeamPickingStarted`, `PlayerPickedForTeam` | `PickPlayerForTeamBySlot()` |
| 3 | Admin captain picker | `CaptainMenuRequested` | `SetCtCaptain()` / `SetTCaptain()` |
| 4 | Volunteer captain | `VolunteerCaptainMenuRequested` | `VolunteerAsCaptain()` |
| 5 | Starting side — captains on | `PickingStartingSideStarted` | `ChooseStartingSide()` |
| 6 | Starting side — `DisableCaptains` | `KnifeRoundWon` | `ChooseStartingSide()` |
| 7 | Timeout vote | `TimeoutVoteStarted` | `CastTimeoutVote()` |
| 8 | Surrender vote | `SurrenderVoteStarted` | `CastSurrenderVote()` |
| 9 | Vote kick | `VoteKickStarted` | `CastVoteKickVote()` |
| 10 | Ready counter *(HUD)* | 1 Hz tick + `PlayerReadyChanged` | — |
| 11 | Timeout countdown *(HUD)* | `TimeoutStarted` / `TimeoutTick` / `TimeoutEnded` | — |
| 12 | Vote-kick progress *(HUD)* | `VoteKickCast` | — |
| 13 | Surrender banner *(HUD)* | `SurrenderVoteResult` | — |

`!captain`, `!volunteer_captain` and `!revote` stay registered by MixScrims —
it owns the permission gate, state check and argument parsing.
Under suppression they raise the matching `*MenuRequested` event instead of opening a menu.
**Never register them yourself.** A bare `!captain` arrives as `side == null`;
render a side chooser.

---

## Step 1 — Suppression

Two booleans on the MixScrims side, both `false` by default.

| Question | Config flag | `SetBuiltIn*Suppressed(true)` |
|---|---|---|
| When does it apply? | Once, at MixScrims load | When your plugin calls it |
| What if your plugin fails to load? | **UI gone, match stalls** | Never fires, MixScrims' UI stays |

**Use the runtime call; leave the config flags alone.** It can only execute from a live plugin,
which makes *"no consumer ⇒ no suppression"* structural instead of something an
operator must remember.

```csharp
_mixScrims.SetBuiltInMenusSuppressed(true);
_mixScrims.SetBuiltInCenterHtmlSuppressed(true);
```

The override is **sticky until MixScrims unloads** — a `config.jsonc` reload deliberately does
not re-seed it, so no admin edit can take the UI back mid-match. The flip side:
your `Unload` is the only thing that returns it ([Step 3](#step-3--wire-up)).
Read the live values any time with `AreBuiltInMenusSuppressed()` /
`IsBuiltInCenterHtmlSuppressed()`.

The config flags exist for servers with no in-game UI at all — an external dashboard
or Discord-driven lobby.

---

## Step 2 — Project setup

Reference `MixScrims.Contract` and acquire `IMixScrims` as described under [API Integration —
Acquire the contract safely](API-Integration#acquire-the-contract-safely).

**Your HUD provider's contract is a second soft dependency** — same `ExcludeAssets` / `Private`
reference, same acquire helper, same `_available` bool.
Both must be settled before [Step 3](#step-3--wire-up) decides whether to suppress anything.

- Mirror `SuppressBuiltInMenus` / `SuppressBuiltInCenterHtml` in your own config so an operator
  can A/B without editing two files.
- Define only translation keys MixScrims does **not** own. Shared keys (`menu.map_voting`,
  `menu.captain_pick`, `menu.team_picking`, `menu.side_picking`, `menu.timeout_vote`,
  `menu.surrender_vote`, `menu.votekick`) resolve from MixScrims first —
  [Rule 4](#rule-4--strip-markup).

> Examples use **CustomHUD** (`CustomHud.HudApi.v1` + `CustomHud.MenuApi.v1`).
> Nothing in the MixScrims half depends on it — for another provider only the rendering calls
> change.

---

## Step 3 — Wire up

Decide availability in `OnAllPluginsLoaded`; during `Load` the fields are still stale on a hot
reload. When a dependency is missing, **fail open** — leave MixScrims' own UI in place rather
than suppressing it with nothing to replace it. One `ApplySuppression` for both directions
keeps restore from drifting away from apply.

```csharp
using System.Runtime.CompilerServices;   // MethodImpl / MethodImplOptions

public override void OnAllPluginsLoaded()
{
    if (!_mixScrimsAvailable) return;                 // does nothing without MixScrims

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

Your plugin can attach mid-match, so **hydrate**: rebuild your UI from the current state
instead of waiting for the next event. `HydrateFromSnapshots` re-runs every renderer against
[snapshot queries](API-Reference#snapshot-queries).

1. Ready HUD, when `ShowsReadyHud(state)`.
2. In `MapVoting` — **or whenever [`IsDeferredMapVoteRunning()`](API-Reference#map-voting) is
   true, which a state check alone will miss** — re-read `GetVoteableMapDisplayNames()`,
   then repaint the tally and open a vote menu per human.
3. In `PickingTeam` / `PickingStartingSide`, open the matching menu from the snapshot.
4. Timeout HUD, whenever `GetActiveTimeoutTeam()` is non-null.

**Bail out on an empty server.** There is nothing to paint, and a HUD registered before anyone
connects is invisible to everyone who arrives later — the join path re-runs this.

---

## Four rules

These apply to every snippet in [Step 4](#step-4--surfaces).

### Rule 1 — Guard the game thread

HUD APIs are game-thread only and throw off-thread — and because MixScrims catches a throwing
event handler and logs it at Warning rather than rethrowing, **the update vanishes with no
error at the call site**. Symptom: *chat updates, HUD doesn't; reconnecting fixes it.*

```csharp
if (!Core.IsGameThread) { Core.Scheduler.NextTick(RefreshReadyHud); return; }
```

One line per renderer entry point. Nested helpers inherit the thread.
The matching rule for calls *into* MixScrims is
[here](Controlling-Match-Flow#call-on-the-game-thread) — note that the two menu APIs dispatch
clicks on opposite threads.

### Rule 2 — Never drive from inside a click handler

Re-entering the menu manager from its own click dispatch is unsafe, and closing a menu is a
native despawn. Hop to `NextTick` first.

### Rule 3 — Claim guard

A **claim guard** is a set of in-flight action keys: a click adds its key, and a click
whose key is already present is dropped. You need one because your click handler defers
by a tick and the driver it calls lands a tick after that — so the menu stays interactive for
at least two ticks past the first click, and a second click in that window drives the same
action again.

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

**The trap:** the MixScrims event that confirms the action is also what your handler uses
to close the menu. Release the claim on that close and the guard expires *with* the action it
was protecting instead of outliving it, so the next click drives a second time.
It affects `CastMapVote`→`MapVoteCast`, `PickPlayerForTeamBySlot`→`PlayerPickedForTeam`
and `ChooseStartingSide`→`StartingSideChosen`.

Release **only** on menu open, driver failure, or teardown.
Check every `ReleaseMenuActions` call site: if the guarded action can itself reach that line,
move the release to menu open.

> Symptom: two identical chat lines both reading `[1 votes]`.
> The re-cast hits MixScrims' "already voted" path (−1 then +1), so the count never moves.
> **Identical tallies on repeated lines = a re-cast, not two voters.**

### Rule 4 — Strip markup

Panorama dialog vars render plain text; MixScrims' translations carry HTML tags and `[color]`
chat tokens that come out literally. Resolve through MixScrims' localizer first so both plugins
stay in sync, then fall back to yours:

```csharp
using System.Text.RegularExpressions;

private static readonly Regex MarkupRegex = new(@"<[^>]*>|\[/?[A-Za-z]+\]", RegexOptions.Compiled);
internal static string Plain(string? v) => string.IsNullOrEmpty(v) ? "" : MarkupRegex.Replace(v, "").Trim();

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
    => string.IsNullOrEmpty(resolved) || resolved == key
       || resolved.EndsWith('.' + key, StringComparison.Ordinal);
```

---

## Step 4 — Surfaces

### Ready counter

This one has to survive three things: an `mp_restartgame` entity **cull** (CS2 deleting the HUD
entity), a changelevel landing back in Warmup (which fires **no** state change), and joiners.

**A broadcast HUD must be re-registered, not repainted, when a client joins.** The client
builds its Panorama panel from the entity's *creation* message, so `SetText` to someone who
missed it lands on nothing, silently.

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

`ReleaseReadyHud` must **not** cancel the ticker — the ticker is permanent and has to outlive
the phase so it can bring the counter back next match. Cancel only at teardown.

### Map vote

```csharp
private void OpenMapVoteMenu(ulong steamId)
{
    if (_menuApi == null || steamId == 0 || _mapVoteOptions.Count == 0) return;

    ReleaseMenuActions($"mapvote:{steamId}");   // here and nowhere else — Rule 3

    var builder = _menuApi.CreateBuilder()
        .SetLayout("menu")
        .SetTitle(Loc(steamId, "menu.map_voting"))
        .SetCloseOnDeath(false)
        .SetCloseOnRoundChange(false);

    for (var i = 0; i < _mapVoteOptions.Count; i++)
    {
        var map = _mapVoteOptions[i];           // capture per iteration
        builder.AddButton($"map_{i}", Plain(map), player =>
        {
            var voter = player.SteamID;
            Core.Scheduler.NextTick(() =>
            {
                if (!ClaimMenuAction($"mapvote:{voter}")) return;
                _mixScrims?.CastMapVote(voter, map);
            });
            return Task.CompletedTask;
        });
    }

    if (builder.Build().OpenForPlayer(steamId) == OpenResult.Ok)
        _mapVoteMenuTargets.Add(steamId);
}
```

- `mapDisplayName` must be the exact `Name` from `maps.jsonc`. Matching is case-insensitive,
  but a map that is not **currently up for vote** is rejected even though it exists in the file
  (`DisallowVotePreviousMaps`).
- Sort the tally by votes descending with **menu order breaking ties**, or equally-voted rows
  shuffle between refreshes.
- Sharing an anchor with the vote menu? Reveal *then* close on `MapVoteCast` —
  a `MenuClosed` handler re-evaluates visibility on the next tick.
- **`!revote` needs its own handler.** It is a silent no-op unless you answer
  `MapVoteMenuRequested`, and it is the one open path that can arrive with no preceding
  `MapVotingStarted` (you attached mid-vote) — re-read the votable maps rather than no-opping
  on an empty cache.

### Team picking

**Build this menu from slots, never SteamIDs.** Bots are SteamID `0`, so `GetUnpickedPlayers()`
filters them out while MixScrims' own picker lists them.
In a `TestMode` lobby the pool is mostly bots, so a SteamID-keyed menu renders **empty**,
never opens, and stalls the phase.

`TeamPickingStarted` fires at phase entry, roughly three seconds before the built-in menu would
open — that menu waits for the round the phase restarts into.
Open yours from the following `round_start` to match, or from the event to appear sooner.

Same builder shape as the map vote, with four differences: the slot-keyed pool,
a non-dismissible menu, a per-slot claim key, and a captain who is always a SteamID.

```csharp
private void OpenTeamPickMenu()
{
    if (_menuApi == null || _mixScrims == null) return;
    if (_mixScrims.GetActivePickingTeam() is not { } activeTeam) return;

    ulong captainSteamId = (activeTeam == Team.CT
        ? _mixScrims.GetCtCaptain()
        : _mixScrims.GetTCaptain()) ?? 0;

    List<int> unpickedSlots = _mixScrims.GetUnpickedPlayerSlots().ToList();
    if (captainSteamId == 0 || unpickedSlots.Count == 0) return;

    ReleaseMenuActions("pick:");   // clears claims leaked by a pick that fired no event

    var builder = _menuApi.CreateBuilder()
        .SetLayout("menu")
        .SetTitle(Loc(captainSteamId, "menu.team_picking"))
        .SetCloseOnDeath(false)
        .SetCloseOnRoundChange(false)
        .SetClosableByUser(false);  // a dismissible menu blocks the phase for everyone

    foreach (int slot in unpickedSlots)
    {
        string label = Core.PlayerManager.GetPlayer(slot)?.Name ?? $"Slot {slot}";

        builder.AddButton($"pick_{slot}", Plain(label), _ =>
        {
            Core.Scheduler.NextTick(() =>
            {
                // Keyed per slot: one guard for the whole menu would stay set after a
                // rejected pick and swallow every remaining option.
                if (!ClaimMenuAction($"pick:{captainSteamId}:{slot}")) return;
                _mixScrims?.PickPlayerForTeamBySlot(captainSteamId, slot);
            });
            return Task.CompletedTask;
        });
    }

    builder.Build().OpenForPlayer(captainSteamId);
}
```

- `captainSteamId` stays a SteamID — captains are always human.
- Reopen for the next captain on `PlayerPickedForTeam`, via `NextTick`.
- `SetClosableByUser(false)` blocks the player dismissing the menu.
  It does **not** block **eviction** — another menu opening in the same anchor and replacing
  this one. Re-open from `MenuClosed`, deferred, because a replacement fires `Closed`
  before the new menu opens.
- `Core.PlayerManager.GetPlayer()` reads native state, so this whole method is game-thread
  only — [Rule 1](#rule-1--guard-the-game-thread).

> **Auto-pick is bot-captain only.** A human captain is always prompted, so if one *looks*
> auto-picked for, your menu came up empty.

### Captain + volunteer

Both events carry a nullable `side`; `null` means the bare command, so show a
side chooser first.
The two flows terminate in [different drivers](Controlling-Match-Flow#captain-entry-points) —
`!captain` force-sets and bypasses every check, `!volunteer_captain` runs the full eligibility
chain and chats its own rejections.

The candidate list has exactly **one** disqualifier — already holding a captain slot:

```csharp
using SwiftlyS2.Shared.Players;   // IPlayer

// Game-thread only: HumanPlayers() reads native state — Rule 1.
private List<ulong> CaptainCandidates()
{
    if (_mixScrims == null) return [];

    ulong? ctCaptain = _mixScrims.GetCtCaptain();
    ulong? tCaptain = _mixScrims.GetTCaptain();

    List<ulong> candidates = HumanPlayers().Select(p => p.SteamID).ToList();
    candidates.RemoveAll(sid => sid == 0 || sid == ctCaptain || sid == tCaptain);
    return candidates;
}

// The shared helper the ready-counter and Yes/No-vote snippets also call.
private List<IPlayer> HumanPlayers()
    => Core.PlayerManager.GetAllPlayers()
        .Where(p => p.IsValid && !p.IsFakeClient && p.SteamID != 0)
        .ToList();
```

> Seeding from `GetReadyPlayers()` hides every un-readied player.
> Readiness is not a captain criterion, and `!captain` runs during Warmup when readiness is
> partial — so the truncated list looks correct whenever nobody has readied yet.

Confirm needs its own **commit latch** — a one-way flag set when the choice is submitted,
so a second click is ignored. `CaptainAssigned` is what closes your menu and it **never fires
on a no-op re-select**, so without the latch a second click drives the setter twice.
Both of these drivers run synchronously rather than deferring, so close your menu
before driving.

> Open each step with `OpenForPlayer`, not as a submenu.
> A provider that treats an explicit close as "go back" resurrects the candidate picker
> after the flow has finished.

### Knife round + starting side

One driver, [two modes](Controlling-Match-Flow#starting-side).
Who you prompt differs, and `PickingStartingSideStarted` **never fires** with captains
disabled, because there is no captain to prompt.

```csharp
private readonly HashSet<ulong> _sidePickMenuTargets = [];

private void OnKnifeRoundWon(Team winner)
{
    ShowKnifeHud(winner);

    // Captains disabled: the whole winning team votes, so there is no
    // PickingStartingSideStarted to wait for.
    if (_mixScrims is { } mix && !mix.GetCaptainsEnabled() && winner is Team.CT or Team.T)
        Core.Scheduler.NextTick(() => OpenSideVoteMenusForTeam(winner));
}

private void OnPickingStartingSideStarted(ulong captainSteamId)
    => Core.Scheduler.NextTick(() => OpenSidePickMenu(captainSteamId));

// Don't rely on the event alone: it fires exactly once, and MixScrims skips it when the
// captain's player reference went stale across the knife-round restart, leaving the phase
// with no prompt. This state-driven path is idempotent, so whichever lands first wins.
private void OnMatchStateChanged(MatchState oldState, MatchState newState)
{
    if (newState == MatchState.PickingStartingSide)
        // NextTick: the state is set BEFORE the winning captain is assigned.
        Core.Scheduler.NextTick(OpenSidePickMenuFromSnapshot);
    else if (oldState == MatchState.PickingStartingSide)
        CloseSidePickMenu();   // also clears the open-once guard for the next match
}

private void OpenSidePickMenuFromSnapshot()
{
    // Null for captains-disabled, a bot picker, or an inactive phase. That is
    // "don't prompt", not an error.
    if (_mixScrims?.GetStartingSidePicker() is { } captainSteamId)
        OpenSidePickMenu(captainSteamId);
}

private void OpenSidePickMenu(ulong steamId)
{
    if (!_sidePickMenuTargets.Add(steamId)) return;   // both paths race; first wins
    ReleaseMenuActions($"side:{steamId}");
    // Build Stay / Switch here, each claiming "side:{steamId}" inside NextTick before
    // calling _mixScrims.ChooseStartingSide(steamId, stay).
}

private void CloseSidePickMenu()
{
    foreach (ulong steamId in _sidePickMenuTargets) _menuApi?.CloseActiveMenu(steamId);
    _sidePickMenuTargets.Clear();
}
```

`ShowKnifeHud` and `OpenSideVoteMenusForTeam` are yours: the knife-result banner, and the
per-player Stay / Switch menus opened for every member of the winning team when
captains are disabled.

### Timeout countdown

Register on `TimeoutStarted`, repaint one slot per `TimeoutTick` (1 Hz), release
on `TimeoutEnded`, and cache `_timeoutTeam` / `_timeoutRemaining` for the respawn repaint.
Clear any stale vote UI in the same handler: the `<=2`-player auto-pass path skips the vote
entirely, so never assume a vote preceded a timeout.

### Yes/No votes — timeout · surrender · vote kick

One shape. Eligible voters are the team roster minus the vote-kick target;
skip prompting anyone MixScrims already counted (the kick initiator auto-votes yes).

```csharp
using SwiftlyS2.Shared.Players;   // IPlayer, Team

private enum VoteKind { Timeout, Surrender, VoteKick }

private sealed class VoteSession
{
    public int Eligible;
    // These three run inside one team, so the audience is the cap on who may
    // ever see the tally — result included.
    public readonly HashSet<ulong> Audience = [];
}

private readonly Dictionary<VoteKind, VoteSession> _voteSessions = [];

// targetSteamId is the vote-kick target (0 for the other two). skipSteamId is a voter
// MixScrims already counted — still eligible, but never prompted.
private void StartVote(VoteKind kind, Team team, ulong targetSteamId, ulong skipSteamId = 0)
{
    if (_menuApi == null) return;

    var session = new VoteSession();
    _voteSessions[kind] = session;

    List<ulong> voters = HumanPlayersOnTeam(team)
        .Where(p => p.SteamID != targetSteamId)
        .Select(p => p.SteamID)
        .ToList();

    session.Eligible = voters.Count;
    session.Audience.UnionWith(voters);

    foreach (ulong steamId in voters.Where(sid => sid != skipSteamId))
        OpenVoteMenu(kind, steamId);
}

// Team comes from the CONTROLLER, not the pawn: a player who self-specs while alive keeps the
// old pawn TeamNum for several rounds, so a pawn read shows a vacated slot as still occupied.
private List<IPlayer> HumanPlayersOnTeam(Team team)
    => HumanPlayers().Where(p => p.Controller is { IsValid: true } c && c.Team == team).ToList();

// Yours: one Yes/No menu for one player, each button claiming "vote:{kind}:{steamId}"
// inside NextTick before calling the matching Cast*Vote driver.
private void OpenVoteMenu(VoteKind kind, ulong steamId) { /* ... */ }
```

**These three are team-private.** The tally — result included — must never reach the opposing
team or spectators. The map vote is server-wide and unaffected.

**Authoritative counts differ per event:**

| Event | Source |
|---|---|
| `VoteKickCast` | `VoteKickCastEventArgs.CurrentYesCount` / `CurrentTotalCast` / `EligibleVotes` |
| `SurrenderVoteCast` | `GetSurrenderVoteTally()` → `(Yes, Cast, Eligible)` |
| `TimeoutVoteCast` | neither — count locally |

`Eligible` means two different things, and which one you got decides the numerator your bar
has to use:

- **Surrender, and a *team* vote kick** (`Team.CT` / `Team.T`): the full count of eligible
  voters, which is also the pass bar — both votes are unanimous and a single NO ends them
  on the spot. `Cast` can never exceed it, so `Yes / Eligible` and `Cast / Eligible` are both
  safe denominators.
- **A server-wide vote kick** (`Team.None`, after `SetServerWideVoteKick(true)`): the computed
  YES threshold — `max(MinimumVotesRequired, ceil(eligibleVoters × VoteThresholdRatio))`, clamped
  to the number of eligible voters. That number itself is **not exposed**, and a NO is only an
  absent YES rather than a veto, so `Cast` counts ballots the threshold never covered and can
  overshoot it. Fill on `Yes / Eligible` only.

Drawing `Cast / Eligible` for both is the trap: it is right for the team vote and overflows on
the server-wide one. `Yes / Eligible` is correct for every variant, which is what MixScrims'
own center-HTML uses for the server-wide case.

**Timeout is the exception, and it will catch a shared progress bar.** It exposes no tally
at all, and its pass threshold sits one *below* the number of eligible voters —
so a timeout legitimately closes before every vote is in.
Count it locally, and do not assume the bar has to fill.

**The eligible-voter count also shrinks when a voter disconnects**, and your copy must shrink
with it — see [Controlling Match
Flow](Controlling-Match-Flow#hydrate-from-snapshots-on-attach).
A vote kick whose *target* leaves closes on the spot.

**Pick menus and the map vote go stale on a disconnect too, and no event tells you.** There is
no `PlayerDisconnected` event on the contract: MixScrims withdraws the leaver's map vote
and re-sizes the pick pool from its own disconnect handler, but your UI only learns about it
if you hook `Core.Event.OnClientDisconnected` yourself.
Rebuild an open pick menu from `GetUnpickedPlayerSlots()` and re-read `GetMapVoteTallies()`
there, **one tick later** so MixScrims has already run — and drop the leaver's slot explicitly,
because a disconnecting player can still be listed during the event.

Close the caster's vote menu so the tally can take the anchor, but leave un-answered voters'
menus alone — re-opening one to restate a count despawns and respawns it mid-vote.

Add two **backstops**, each a last-resort cleanup for a vote that never produced a result:

- Leaving `MatchState.Match` clears every vote menu. The `<=2`-player auto-pass raises a vote
  *start* with no *result*.
- Every undecided tally gets a hard deadline longer than
  `GetDefaultVoteTimeSeconds()` (default 30).

---

## Step 5 — Respawns, joins, disconnects

A HUD entity respawns on a map change, after a mid-map cull, and ~2 s after a client joins.
**Every dialog var, class and anchor override is gone.** Re-emit everything, including any
cache you keep to skip redundant writes:

```csharp
// Case labels need a compile-time constant, so these are const, not fields.
// RefreshReadyHud() registers against the same ReadyHudKind.
private const string ReadyHudKind = "myplugin.ready";
private const string MapVoteHudKind = "myplugin.mapvote";
private const string TimeoutHudKind = "myplugin.timeout";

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

That is why every renderer reads a snapshot or cached field rather than the event payload
alone — the renderer *is* the re-apply path.

Disconnects need their own teardown, because there is no MixScrims event for one:

```csharp
using SwiftlyS2.Shared.Events;   // IOnClientDisconnectedEvent

private void OnClientDisconnected(IOnClientDisconnectedEvent ev)
{
    var steamId = Core.PlayerManager.GetPlayer(ev.PlayerId)?.SteamID ?? 0;
    if (steamId == 0) return;

    _menuApi?.CloseActiveMenu(steamId);
    _hudApi?.CloseAllForPlayer(steamId);
    ForgetPlayer(steamId);   // menu targets, vote sessions, claim keys
}
```

> `ForgetPlayer` must also **shrink any running vote's eligible count**, floored at the votes
> already counted — MixScrims shrinks its own, and nothing else will correct yours
> if the leaver was the last outstanding voter. Skip the shrink once you have pinned a result:
> those numbers are final.

> **Do not hang a teardown off a result event alone.** `MapVotingEnded` fires only when a vote
> picks a map, and the yes/no votes have auto-pass paths that raise a start with no result —
> an abandoned phase then leaves your panel registered for the rest of the map,
> and it reappears for anyone who reconnects. Tear down on `MatchStateChanged` leaving the
> phase too, and give every tally a deadline as the last resort.

> `OnClientPutInServer` fires **before** the player is valid.
> A handler guarded with `!player.IsValid` never runs at all, because `IsValid` demands a pawn.
> Filter on `IsFakeClient` only, or drive join handling from a tick.

---

## Step 6 — Deploy

Load order does not matter — `UseSharedInterface` / `OnSharedInterfaceInjected` /
`OnAllPluginsLoaded` cover every sequence. `dotnet publish -c Release`, then check
the first boot:

```
Dependencies — MixScrims.API=True, CustomHud.HudApi.v1=True, CustomHud.MenuApi.v1=True
Suppression applied: menus=True, centerHtml=True
```

`MixScrims.API=False` ⇒ your plugin does nothing and MixScrims keeps its UI.
**Verify the contract DLLs are absent from `publish/`.**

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
- [ ] Starting-side prompt appears with captains on (event), off (team vote), and when the
  event is skipped (snapshot)
- [ ] All three Yes/No votes open, tally and resolve — and are **invisible to the other team**
- [ ] A vote that auto-passes without a result still clears its UI
- [ ] Double-clicking any button drives the action exactly once
- [ ] No string renders as `{s:slot}` or a raw `[color]` token

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| Chat count updates, HUD does not; reconnecting fixes it | Sync HUD call off the game thread. Add the [Rule 1](#rule-1--guard-the-game-thread) guard |
| HUD invisible to one player, fine for everyone else | They joined after the entity spawned and never built the panel. Re-register, do not repaint. |
| HUD stops updating mid-map with no error | `mp_restartgame` culled the entity. Drive registration from a ticker. |
| Two identical chat lines, identical tallies | Double-drive. The claim is being released on a close the action itself triggers — [Rule 3](#rule-3--claim-guard). |
| Team pick menu never opens on a test server | Built from `GetUnpickedPlayers()`; bots are SteamID `0` and filtered out. Use the slot-keyed surface. |
| Phase stalls after the knife round | `PickingStartingSideStarted` was skipped. Add the `GetStartingSidePicker()` snapshot path. |
| `!captain` does nothing | Either you registered the command yourself, or you are not handling `CaptainMenuRequested`. |
| `!revote` does nothing | `MapVoteMenuRequested` is unhandled. Under suppression it is a silent no-op. |
| A menu label shows `<font color=…>` or `[green]` literally | Markup reached a dialog var. Route it through `Plain()`. |
| A HUD slot shows a literal `{s:something}` | That slot was never written. Write `""` or hide it. |
| Captain candidate list is missing players | Seeded from `GetReadyPlayers()`. The only disqualifier is already being a captain. |
| A driver call appears to do nothing | It is a no-op, logged server-side at Warning. Check the reason, then [confirm through the event](Controlling-Match-Flow#drivers). |

---

## Suggested file layout

Thirteen surfaces in one class becomes unreadable fast.
One partial-class file per concern keeps each thread guard and claim key next to
the code it protects:

1. **Lifecycle** — soft-dep acquisition, suppression, config.
2. **Event bridge** — subscribe / unsubscribe, hydration, every handler.
3. **Menu manager** — map vote, yes/no votes, team pick, side pick, claim guards.
4. **Captain flow** — the `!captain` / `!volunteer_captain` multi-step flows.
5. **HUD manager** — ready counter, tallies, timeout, knife banner, respawn re-apply.
6. **Helpers** — `Plain()`, `Loc()`, game-thread switching, player lookups.

---

See also: [Controlling Match Flow](Controlling-Match-Flow) · [API Reference](API-Reference) ·
[API Integration](API-Integration) · [Events](Events) · [Match Flow](Match-Flow) ·
[Configuration](Configuration)
