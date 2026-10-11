- [How to use this guide](#how-to-use-this-guide)
- [Baseline test config](#baseline-test-config)
- [Section 1 — Server startup and plugin load](#section-1--server-startup-and-plugin-load)
- [Section 2 — Warmup state](#section-2--warmup-state)
- [Section 3 — Admin captain assignment](#section-3--admin-captain-assignment)
- [Section 4 — Map voting state](#section-4--map-voting-state)
- [Section 4.5 — Rock the vote (RTV)](#section-45--rock-the-vote-rtv)
- [Section 5 — MapChosen ready state](#section-5--mapchosen-ready-state)
- [Section 6 — Team picking state](#section-6--team-picking-state)
- [Section 7 — Knife round state](#section-7--knife-round-state)
- [Section 8 — Match state](#section-8--match-state)
- [Section 9 — Timeouts](#section-9--timeouts)
- [Section 10 — Surrender](#section-10--surrender)
- [Section 11 — Vote kick](#section-11--vote-kick)
- [Section 12 — Player disconnect scenarios](#section-12--player-disconnect-scenarios)
- [Section 13 — Player team change scenarios](#section-13--player-team-change-scenarios)
- [Section 14 — Admin commands](#section-14--admin-commands)
- [Section 15 — Volunteer captains](#section-15--volunteer-captains)
- [Section 16 — Player leave punishment](#section-16--player-leave-punishment)
- [Section 16.5 — Auto reset on leave](#section-165--auto-reset-on-leave)
- [Section 17 — Display and announcement settings](#section-17--display-and-announcement-settings)
- [Section 18 — Skip flags](#section-18--skip-flags)
- [Section 19 — Map configuration](#section-19--map-configuration)
- [Section 20 — TestMode and DetailedLogging](#section-20--testmode-and-detailedlogging)
- [Section 21 — Discord invites](#section-21--discord-invites)
- [Section 22 — State machine integrity](#section-22--state-machine-integrity)
- [Section 23 — Command aliases and permissions](#section-23--command-aliases-and-permissions)
- [Section 24 — Localization](#section-24--localization)
- [Section 25 — Full end-to-end run](#section-25--full-end-to-end-run)
- [Console snippets](#console-snippets)

## How to use this guide

Every step below is something you can see from a running server — a chat line, a scoreboard
tag, a menu, or a console line. Nothing asks you to inspect plugin internals.

Two readers: an admin confirming a fresh install behaves, and a contributor confirming a
change broke nothing. Both work the same way — tick boxes.

- **Start small.** Sections 1–3 are the minimum setup and sanity checks. Do them first.
- **Work top-to-bottom within a section.** Later steps depend on earlier ones.
- **Copy the section you are testing** into an issue or a scratch file and tick as you go.
- **Run with `DetailedLogging: true`.** Several steps read a console line that only prints
  with it on.
- Commands, aliases and the states each one is legal in live in [Commands](Commands). Config
  keys and their defaults live in [Configuration](Configuration).

## Baseline test config

Set this in `config.jsonc` before starting, and override per section where a section says so.
Config lives in `csgo/addons/swiftlys2/configs/plugins/MixScrims/`.

```jsonc
{
  "TestMode": true,
  "DetailedLogging": true,
  "GlobalServerPrefix": "[ [darkred]MixScrims [default]]",
  "MinimumReadyPlayers": 4,
  "RequireAllConnectedPlayersToBeReady": false,
  "AdminCommandsBypassPlayerLimit": true,
  "SkipMapVoting": false,
  "SkipTeamPicking": false,
  "SkipKnifeRoundWhenPickingAndCaptainsDisabled": false,
  "DisableCaptains": false,
  "AllowVolunteerCaptains": false,
  "FaceitLikeDamageControl": true,
  "MoveOverflowPlayersToSpec": true,
  "MovePlayersToSpecDuringTeamPicking": true,
  "DisallowVotePreviousMaps": 2,
  "Timeouts": 3,
  "TimeoutDurationSeconds": 15,
  "DefaultVoteTimeSeconds": 30,
  "SuppressBuiltInMenus": false,
  "SuppressBuiltInCenterHtml": false,
  "ShowReadyStatusInChat": true,
  "ShowReadyStatusInScoreboard": true,
  "ShowReadyStatusInCenterHtml": true,
  "HideReadyStatusInCenterWhenReady": false,
  "ChatAnnouncementTimers": {
    "PlayersReadyStatus": 30,
    "CaptainsAnnouncements": 30,
    "CommandReminders": 320
  },
  "CommandRemindersLocalization": ["timeout", "ready", "invite", "rtv"],
  "HideCommandRemindersDuringPhases": {
    "ready": ["PickingTeam", "KnifeRound", "Match", "Timeout"],
    "rtv": ["PickingTeam", "KnifeRound", "Match", "Timeout"]
  },
  "PunishPlayerLeaves": false,
  "PlayerLeavePunishment": {
    "ServerCommand": "sw_ban {steamId} {duration} {reason}",
    "BanDurationMinutes": 15,
    "BanReason": "Leaving during a MixScrims match",
    "Sensitivity": 2,
    "WaitBeforePunishmentSeconds": 300
  },
  "PreventNotPickedPlayersFromJoiningOngoingMatch": false,
  "KickPlayersNotInMatch": false,
  "VoteKick": {
    "Enabled": true,
    "VoteKickTime": 30,
    "MinimumVotesRequired": 1,
    "VoteThresholdRatio": 0.5
  },
  "Rtv": {
    "Enabled": true,
    "MinimumPlayersRequired": 1,
    "MinimumVotesRequired": 1,
    "VoteThresholdRatio": 0.5
  },
  "AutoResetOnLeave": {
    "Enabled": false,
    "MinimumPlayersRequired": 0,
    "GracePeriodSeconds": 30
  }
}
```

`AdminCommandsBypassPlayerLimit: true` is here so `!forceready` and `!mix_start` still work on a
lobby below `MinimumReadyPlayers` — without it both refuse and print a "not enough players" error.

**Eight entries above differ from the shipped defaults on purpose; everything else is at its
shipped value.** Shipped value in brackets: `TestMode` (`false`), `DetailedLogging` (`false`),
`MinimumReadyPlayers` (`10`), `RequireAllConnectedPlayersToBeReady` (`true`),
`AdminCommandsBypassPlayerLimit` (`false`), `TimeoutDurationSeconds` (`60`), `Rtv.Enabled`
(`false`) and `ShowReadyStatusInScoreboard` (`false`). `Rtv.Enabled` is on so Section 4.5 has
something to test and Section 23 has something to turn off; `ShowReadyStatusInScoreboard` is on so
the clan-tag steps in 2a, 7a and 13a actually do something instead of silently passing.
`AutoResetOnLeave` is left at its shipped values so the baseline behaves as a stock install does;
Section 16.5 overrides all three.

Add ten bots quickly:

```
bot_add_ct; bot_add_ct; bot_add_ct; bot_add_ct; bot_add_ct
bot_add_t; bot_add_t; bot_add_t; bot_add_t; bot_add_t
```

**Ready counter and bots — read this before any step that quotes a count.** The counter is the
`[x/y] players ready` chat line, and the same pair in the centre overlay. Under `TestMode: true`
every connected **bot counts as implicitly ready**, so `x` is *humans who typed `!ready`, plus
every connected bot* — with the ten bots above and nobody readied up it reads `10/4`, not `0/4`.
`y` is `MinimumReadyPlayers` (4 here) unless `RequireAllConnectedPlayersToBeReady` is on, in which
case it is the connected player count once that exceeds the minimum.

Steps below therefore say **"the ready counter resets"** rather than quoting `0/4`, because the bot
half depends on how many are connected. Confirm a reset two ways, both bot-proof: the ready-status
chat line names **every** human under "not ready", and `!ready` is accepted rather than answering
"already ready". Run `bot_kick` first whenever you want the plain `0/4` reading — the steps that
require it say so.

---

## Section 1 — Server startup and plugin load

**Goal:** Confirm the plugin loads without errors and warmup begins.

- [ ] Start CS2 server with the plugin installed.
- [ ] Console shows no `[ERROR]` or `[CRITICAL]` lines during load.
- [ ] With `DetailedLogging: true`, console prints `Starting warmup` and then `Loading warmup
  configuration`. A line beginning `LoadWarmupConfig:` is a **failure** notice — it only prints
  when the engine was unavailable and a cfg was skipped.
- [ ] `match_base.cfg` executes once per map: console prints `LoadMatchBaseConfig: applying
  match_base.cfg on <map>`, and `cash_player_bomb_defused` reads `300`. No other cfg sets that
  cvar, so its value is what confirms the exec.
- [ ] Run `!mix_reset` → `warmup.cfg` is applied again but the `LoadMatchBaseConfig:` line does
  **not** print a second time. Change map and it prints once more.
- [ ] `warmup.cfg` executes — type `mp_warmuptime` in console and confirm the value the cfg
  sets, not the stock default.
- [ ] `staging_overrides.cfg` executes about 3 seconds later when `TestMode: true`;
  `production_overrides.cfg` executes instead when `TestMode: false`.
- [ ] Console prints `SetMatchState: ... -> Warmup`. That line is how you confirm the state at
  any point in this guide; it prints on every transition while `DetailedLogging` is on.
- [ ] The ready-status chat line fires **immediately** when warmup starts, then every
  `ChatAnnouncementTimers.PlayersReadyStatus` seconds (baseline 30). It needs at least one
  not-ready human connected; on an empty server nothing prints.
- [ ] A command reminder fires **immediately** as well, then every
  `ChatAnnouncementTimers.CommandReminders` seconds (baseline 320). Do not sit waiting five
  minutes for the first one — it has already gone out.
- [ ] With `ShowReadyStatusInCenterHtml: true`, the centre HTML overlay appears and updates each second.

---

## Section 2 — Warmup state

**Goal:** Verify the ready system, player joining, and auto-balance.

### 2a — Ready / Unready commands

- [ ] Player types `!ready` (or alias `!r`) → **all** players see the ready confirmation in chat,
  and the ready counter goes up by one. Scoreboard prefix updates if
  `ShowReadyStatusInScoreboard: true`.
- [ ] Same player types `!ready` again → only they see an "already ready" error, and the counter
  does not move.
- [ ] Player types `!unready` (or aliases `!u`, `!ur`) → chat confirms unready, counter drops by
  one, scoreboard prefix removed.
- [ ] Player types `!unready` when already unready → "already unready" error, counter unchanged.
- [ ] CenterHTML overlay (if enabled) updates within 1 second to reflect the new count.
- [ ] Either command typed outside Warmup / MapChosen (during a Match, say) → the sender gets an
  invalid-state error and the ready counter is untouched.

### 2b — Minimum player threshold (`MinimumReadyPlayers`)

**Run `bot_kick` first.** Under `TestMode: true` every bot counts as ready, so with the ten
baseline bots connected the threshold is already met and the first human `!ready` trips the
transition before you can count anything. These steps want four humans and no bots.

**With `RequireAllConnectedPlayersToBeReady: false`:**
- [ ] With `MinimumReadyPlayers: 4`, ready all 4 humans → the counter reads `4/4` and voting (or
  the next state) triggers immediately.
- [ ] Repeat with only 3 of them ready → the counter stays at `3/4` and no `SetMatchState` line prints.
- [ ] Admin command `!forceready` (`!fr`) marks all connected players ready and triggers the transition.
- [ ] Admin command `!forceunready` (`!fur`) unmarks everyone — the counter returns to `0/4`.

**With `RequireAllConnectedPlayersToBeReady: true`:**
- [ ] Even with the minimum count met, the transition does not happen until **every** connected
  player is ready.
- [ ] A new player joining resets the gate (they must also ready up).

### 2c — Player connect during Warmup

- [ ] Player joins → automatically placed in spectator first (after 2-second delay).
- [ ] Then assigned to the team with fewer players (CT or T, alternating).
- [ ] Player is respawned on assignment.
- [ ] If `MoveOverflowPlayersToSpec: true` and both teams have `MinimumReadyPlayers / 2` players,
  additional joiners stay in spectator.
- [ ] Joining player can `!ready` and be counted.

### 2d — Team auto-balance on join (tie-breaker)

- [ ] With 2 CT and 2 T players, the next joiner alternates to whichever team the **previous**
  auto-join did NOT go to (CT → T → CT …).

### 2e — `!maps` and `!maplist_all` admin commands

- [ ] `!maps` (`!maplist`) prints the voteable map pool.
- [ ] `!maplist_all` (`!allmaps`, `!maps_all`) prints all configured maps regardless of
  `CanBeVoted`.

---

## Section 3 — Admin captain assignment

**Goal:** Confirm `!captain` sets captains before team picking starts.

`!captain` takes a **side**, not a player name, and opens a menu of eligible players. It is also
the one admin command the server console cannot run.

- [ ] Admin types `!captain ct` → a menu of every connected player opens for that admin. Pick
  someone → all players see a chat line naming the admin and the new CT captain.
- [ ] Admin types `!captain t` → same for the T side.
- [ ] Admin types `!captain` with no argument → usage error, no menu.
- [ ] Admin types `!captain mid` (anything other than `t` / `ct`) → same usage error.
- [ ] Run `!captain ct` from the server console → refused; console logs that only a live player
  can set a captain.
- [ ] Open the menu a second time → the player already holding a captain slot is not listed.
- [ ] Try `!captain ct` during PickingTeam or Match → invalid-state error. It is legal only in
  Warmup, MapLoading and MapChosen.
- [ ] With `DisableCaptains: true` → `!captain ct` prints a "captains are disabled" error.
- [ ] Captains set this way survive the MapChosen → PickingTeam transition: the same two names
  are announced when picking starts, and each is already on their own side's picked list (the
  first pick menu does not offer them).

---

## Section 4 — Map voting state

**Goal:** Verify the map vote menu, vote registration, revote, and winner selection.

### 4a — Vote menu display

- [ ] Chat announces that map voting has started, and console prints
  `SetMatchState: ... -> MapVoting`.
- [ ] Each connected non-bot player receives the map voting menu.
- [ ] Menu contains only maps with `CanBeVoted: true` that are not excluded by
  `DisallowVotePreviousMaps`.
- [ ] Map order in menu is randomised on each vote start.
- [ ] Bots do **not** receive the menu (they are skipped).

### 4b — Voting

- [ ] Player clicks a map → chat shows "[Player] voted for [Map] [1 votes]".
- [ ] Second player votes for the same map → "[Map] [2 votes]".
- [ ] Player uses `!revote` (alias `!rv`) → previous vote removed, menu reopened.
- [ ] After revote, the player picks a **different** map → chat announces the new map with its
  tally. Let the vote resolve: the map they left ends one vote lower than it stood before the
  revote, so the vote moved rather than being counted twice.
- [ ] Player attempts `!revote` outside MapVoting state → error "invalid state".

### 4c — Vote resolution

- [ ] Vote timer expires (`DefaultVoteTimeSeconds`) → map with most votes announced.
- [ ] All players close their menu on announcement.
- [ ] Map load begins (state transitions to `MapLoading`).
- [ ] "Map loading" announcement fires every 15 seconds until map loads.
- [ ] **Tie scenario:** Two maps end on the same highest vote count → the one whose **first** vote
  was cast earliest wins. Have player A vote map X, then B vote map Y, then C vote map X, then D
  vote map Y — 2–2, and X is announced.
- [ ] **Zero votes:** Nobody votes → a random eligible map is announced with a vote count of `0`
  and loads normally.

### 4d — `DisallowVotePreviousMaps`

The history is written when a match **starts**, not when it ends, and `!mix_reset` does not clear
it — so seed it in a couple of minutes instead of playing two matches. From Warmup, per map:
`!mix_start`, then `!mix_reset`, then `!map <next map>`. Repeat.

- [ ] Start on `de_mirage` and seed it, then seed `de_dust2` that way (with
  `DisallowVotePreviousMaps: 2`).
- [ ] Next vote: menu does **not** include `de_mirage` or `de_dust2`.
- [ ] Seed one more map the same way, then open another vote: `de_mirage` reappears (oldest entry
  rolls off the history list).
- [ ] Seed a **workshop** map → it is kept out of later votes too. History records the configured
  entry rather than the engine's internal map name.
- [ ] With `DisallowVotePreviousMaps: 0` → every votable map is offered on every vote, including
  the one just played.

### 4e — The current map in the vote pool

Only an **RTV-triggered** vote drops the running map. The ordinary vote — the one that opens when
enough players ready up — offers it like any other entry, and it leaves the pool only once 4d's
history has recorded it as played. Section 4.5b is the RTV side of this.

- [ ] Open an ordinary vote during warmup, before any match has run on this map → the menu
  **does** list the map currently loaded.
- [ ] Vote for it and let the vote resolve → it is announced as the winner, the map reloads, and
  the server comes up in MapChosen.
- [ ] Carry an `!rtv` on that same map instead (Section 4.5b) → that vote's menu omits it. Same
  map, same config; the only difference is what opened the vote.
- [ ] Repeat the RTV case on a **workshop** map, with its `Id` written either bare
  (`"3070596702"`) or prefixed (`"ws:3070596702"`) → omitted in both cases. The engine names a
  workshop map by an internal name, so the match is made on the workshop ID instead.
- [ ] Repeat the RTV case on a stock map (`de_dust2`) → still omitted, matched by name.
- [ ] With a single-entry `maps.jsonc`, carry an `!rtv` on that map → the one entry is still
  offered; the vote does not collapse back to Warmup.

---

## Section 4.5 — Rock the vote (RTV)

**Config:** `Rtv.Enabled: true`. The shipped default is `false`, and with it off `!rtv` is still
typeable but does nothing at all — see Section 23.

**Goal:** Verify RTV collects votes during Warmup, carries at the right bar, and restarts the map
vote without advancing the match.

`!rtv` (alias `!rockthevote`) is **Warmup-only**. The bar is
`max(Rtv.MinimumVotesRequired, ceil(humans * Rtv.VoteThresholdRatio))`, recomputed from the humans
connected at the moment each vote lands. Bots cannot vote and are left out of the bar as well, so
a bot-heavy server does not put it out of reach. On the baseline (`1` and `0.5`) four humans need
two votes.

Every step assumes exactly four connected humans unless it says otherwise. Bots may be present.

### 4.5a — Casting a vote

- [ ] A player types `!rtv` → **all** players see "<name> voted to rock the vote [1/2 votes]".
- [ ] The same player types `!rtv` again → only they see "You have already voted to rock the
  vote.", and no new announcement goes out.
- [ ] That same player types `!rockthevote` → "already voted" again, confirming the alias routes
  into the same vote rather than opening a second one.

### 4.5b — The bar is reached

- [ ] Add five more bots with `bot_add_ct`, then have a second human type `!rtv` → the line still
  reads `[2/2 votes]`. The bar counts humans only, so no bot count moves the denominator.
- [ ] Chat immediately follows with "Rock the vote passed — restarting map vote!" and the map vote
  menu opens for everyone.
- [ ] Console prints `SetMatchState: Warmup -> MapVoting`.
- [ ] The **currently running map is absent** from the menu. A vote reached the ordinary way
  (everyone readying up) offers it — compare against 4e.
- [ ] Let the vote resolve → the winning map and its vote count are announced and the map loads.
- [ ] After the load the server is back in **Warmup**, not MapChosen: console prints
  `SetMatchState: ... -> Warmup`, the ready counter resets (no human is listed as ready) and
  `!ready` is accepted. With bots connected under `TestMode` that first `!ready` carries the
  threshold on the spot and opens an ordinary map vote — expected, not a fault.
- [ ] Type `!rtv` on the new map → the line reads `[1/2 votes]`. The previous voter set did not
  survive the map change.

### 4.5c — Below the player minimum

- [ ] Set `Rtv.MinimumPlayersRequired: 6`, reload the plugin, connect 4 humans and type `!rtv` →
  only the sender sees "Not enough players to rock the vote. Need at least 6 players, currently
  4." Nothing is announced to anyone else.
- [ ] The same player types `!rtv` a second time → the same "not enough players" message, **not**
  "already voted". The refused attempt stored no vote.
- [ ] Bring the count to 6 humans → `!rtv` is accepted and announces `[1/3 votes]`.

### 4.5d — Tuning the bar

- [ ] `Rtv.VoteThresholdRatio: 1.0` with 4 humans → the first line reads `[1/4 votes]` and the
  vote carries only once all four have typed it.
- [ ] `Rtv.MinimumVotesRequired: 3` with `Rtv.VoteThresholdRatio: 0.5` and 4 humans → the line
  reads `[1/3 votes]`. The ratio's 2 is floored up to the minimum.
- [ ] `Rtv.MinimumVotesRequired: 1`, `Rtv.VoteThresholdRatio: 0.5`, one human alone on the server
  → a single `!rtv` carries on the spot.

### 4.5e — Wrong state

- [ ] `!rtv` during MapVoting, MapChosen, PickingTeam, KnifeRound, Match or Timeout → the sender
  gets an invalid-state error naming `rtv`. Nothing is announced and no vote is stored.
- [ ] Return to Warmup with `!mix_reset`, then type `!rtv` → accepted, and the line reads
  `[1/2 votes]` rather than resuming an earlier count.

### 4.5f — Disconnects during an open vote

- [ ] One human votes (`[1/2 votes]`), then **that voter** disconnects → nothing is announced and
  the vote does not carry.
- [ ] A different human now types `!rtv` → the line reads `[1/2 votes]`, not `[2/2]`. The leaver's
  vote went with them.
- [ ] Reconnect the player who just left — four humans again — then clear the vote with
  `!mix_reset`. One human votes (`[1/2 votes]`), then disconnect a human who did **not** vote →
  nothing is announced.
- [ ] A third human types `!rtv` → the line reads `[2/2 votes]` and the vote carries. The earlier
  vote survived a non-voter leaving, and the bar dropped to 2 with only three humans left.

---

## Section 5 — MapChosen ready state

**Goal:** Verify the second ready state after the map loads.

- [ ] After map load, console prints `SetMatchState: ... -> MapChosen`. Warmup config executes again.
- [ ] The ready counter resets — the warmup ready list does not carry over, so every human is
  named under "not ready" again.
- [ ] Players must `!ready` again to start team picking.
- [ ] `MinimumReadyPlayers` and `RequireAllConnectedPlayersToBeReady` rules apply exactly as in Warmup.
- [ ] A repeating chat line names the current CT and T captains, or says each is not chosen yet.
  It repeats every `ChatAnnouncementTimers.CaptainsAnnouncements` seconds.
- [ ] Enough players ready up → captains are announced and picking starts. There is **no**
  "selecting captains in X seconds" countdown; captains are chosen at the moment picking begins.
- [ ] Captains set earlier with `!captain`, or claimed with `!volunteer_captain`, are the ones
  announced. Any slot still empty is filled at random from the players present.

---

## Section 6 — Team picking state

**Goal:** Validate the pick menu flow, alternation, and edge cases.

**Config:** `SkipTeamPicking: false`, `DisableCaptains: false`

### 6a — State start

- [ ] `teampick.cfg` executes.
- [ ] Game pauses.
- [ ] With `MovePlayersToSpecDuringTeamPicking: true`, unpicked players are moved to spectator.
  With it `false`, they stay where they are.
- [ ] Team names on the scoreboard become the captain names (e.g. `team_Alice`, `team_Bob`).
- [ ] The round restarts and players respawn on their sides **before** any menu appears — no pick
  menu on a round that is still ending.
- [ ] One captain receives the pick menu first, about three seconds in (random CT or T to start).
- [ ] The match stays paused for the whole draft.
- [ ] A bot-captained lobby (`TestMode`) completes the draft on its own and reaches the knife
  round; no menu is left open.

### 6b — Picking flow

- [ ] Captain selects a player → that player joins the captain's side, and the menu reopens for
  the opposing captain.
- [ ] Picks alternate CT ↔ T after each selection.
- [ ] A captain cannot pick the opposing captain — that captain is not in the menu.
- [ ] When all non-captain players are distributed, Knife Round starts automatically.
- [ ] If `MoveOverflowPlayersToSpec: true` and a team is full (`MinimumReadyPlayers / 2` per
  side), extra players go to spectator.

### 6c — Captain disconnects during picking

- [ ] CT captain disconnects → a replacement captain is announced from the players already picked
  for CT, and picking restarts.
- [ ] T captain disconnects → same for T side.
- [ ] Both captains disconnect simultaneously → console logs the failure and the plugin returns
  to Warmup rather than hanging.

### 6d — Non-captain player disconnects during picking

- [ ] Player in the unpicked pool disconnects → they vanish from the next pick menu and the
  remaining picks continue normally.
- [ ] Player listed in the **open** pick menu disconnects → the captain's menu is rebuilt without
  them; no button for a player who already left.
- [ ] The **last** unpicked player disconnects while the menu is open → the knife round starts on
  its own, without the captain clicking anything.
- [ ] Two players connect with the **same in-game name** → both can be picked, and picking one
  does not consume the other's slot.

---

## Section 7 — Knife round state

**Goal:** Confirm knife-only config, winner detection, and side-selection prompt.

### 7a — State start

- [ ] `knife_round.cfg` executes (knife only, no C4).
- [ ] Everyone who was picked is alive on their captain's side; nobody who was picked is left in spectator.
- [ ] Pre-match announcement timers stop — no more ready-status or captain chat lines. **Command
  reminders keep running**; 17h covers which of them stay visible here.
- [ ] Entered straight from Warmup by an API consumer (skipping PickingTeam) → the ready-count
  centre HUD and the ready-status chat lines stop too.
- [ ] Scoreboard ready clan-tags (`[READY]` / `[NOT READY]`) are removed.
- [ ] Any open pick menus for captains are closed.
- [ ] If `KickPlayersNotInMatch: true` → spectating non-participants are kicked.

### 7b — Knife round play

- [ ] Confirm C4 is not given to T side (check `mp_give_player_c4 0`).
- [ ] Players can only use knives; rifles/pistols not spawned.
- [ ] Round ends by team elimination.
- [ ] Let the round clock run out → chat says the time ran out and the winner is picked at
  random, then the normal winner line and the side-pick prompt appear. The server does not stall
  (no `!mix_reset` needed).

### 7c — Side selection — Captain mode (`DisableCaptains: false`)

The side-pick timeout is a fixed 30 seconds. It is not `DefaultVoteTimeSeconds` and changing that
key will not move it.

- [ ] Winning team's captain receives the Stay / Switch menu.
- [ ] All players see "CT/T team won the knife round" announcement.
- [ ] All players see "Waiting for [captain] to `!switch` or `!stay`" announcement.
- [ ] **Bot captain:** automatically selects "Switch" (hardcoded fallback).
- [ ] Captain clicks **Stay**, or types `!stay` (`!st`) → chat announces the captain chose to
  stay and the match starts on the current sides.
- [ ] Captain clicks **Switch**, or types `!switch` (`!swap`) → chat announces the switch, teams
  swap sides, match starts.
- [ ] A player who is **not** the winning captain types `!stay` → "you are not the captain"
  error, nothing happens.
- [ ] Captain does not pick within 30 s → match starts on the current sides (Stay) and the
  Stay / Switch menu disappears from the captain's screen.
- [ ] Captain disconnects during side selection → the match starts on the current sides
  immediately (no hang).

### 7d — Side selection — Team vote mode (`DisableCaptains: true`)

This vote also runs on a fixed 30-second timer, independent of `DefaultVoteTimeSeconds`.

- [ ] Winning team all receive the Stay / Switch menu.
- [ ] "All winning team players can vote with `!stay` or `!switch` — 30 seconds to vote"
  announcement shown to all.
- [ ] A player votes → only they see "your vote for Switch/Stay has been recorded", and their
  menu closes.
- [ ] A player on the **losing** team votes → "not the winning team" error, their vote is not counted.
- [ ] Last outstanding voter answers → the vote closes at once, without waiting out the 30 s.
- [ ] On close, chat prints `Vote results: Switch: N | Stay: M`. The two numbers add up to the
  number of players who voted, counting nobody twice.
- [ ] A player who votes again with `!stay` / `!switch` **replaces** their earlier vote — chat
  confirms a second time and the result line still counts them once.
- [ ] Majority wins. A **tie resolves to Stay**: with two Switch and two Stay votes, the match
  starts on the current sides.
- [ ] 30-second timer expires with votes outstanding → the vote resolves on the votes cast, and
  the Stay / Switch menu disappears for every winning-team player who had not voted.

---

## Section 8 — Match state

**Goal:** Validate in-match behaviour, halftime, and end-of-match reset.

### 8a — Match start

- [ ] `match_start.cfg` executes.
- [ ] The "match started" announcement is shown to all.
- [ ] All playing players are on their designated CT / T sides.
- [ ] Pre-match announcement timers stay stopped.
- [ ] Scoreboard clan tags cleared.
- [ ] Teammate colours assigned (no duplicates within a team).
- [ ] If `KickPlayersNotInMatch: true` → spectating non-participants kicked.
- [ ] With `DisallowVotePreviousMaps` ≥ 1, the map being played is absent from the **next** map
  vote menu — that is how you confirm it was recorded as played.

### 8b — Halftime

- [ ] At halftime, every player ends up on the opposite side.
- [ ] **Nobody is dumped to spectator** across the swap — count the scoreboard before and after.
- [ ] Team names follow their players to the new side.
- [ ] Overtime period boundaries behave the same way: sides swap, roster intact.
- [ ] A player who reconnects during the swap window lands on the correct post-swap side rather
  than in spectator.

### 8c — Match end / auto-reset

- [ ] Match ends normally (one team wins the match).
- [ ] Win panel shown for ~10 seconds.
- [ ] Plugin resets to Warmup after the 10-second delay and reloads the current map.
- [ ] The ready counter resets, captains are reported as not chosen, and no pick or vote menu is
  left open.
- [ ] Announcement timers restart.

### 8d — Friendly fire (FaceitLikeDamageControl)

**With `FaceitLikeDamageControl: true`:**
- [ ] Player deals 50 damage to a teammate → dealer receives 50 damage reflected back.
- [ ] Teammate HP is **not** reduced.

**With `FaceitLikeDamageControl: false`:**
- [ ] Standard friendly fire rules from `match_start.cfg` apply (no reflection).

---

## Section 9 — Timeouts

**Goal:** Verify timeout votes, queueing, and timer accuracy.

### 9a — Starting a timeout vote

**With team size > 2:**
- [ ] Player types `!timeout` (`!pause`) during Match → vote menu opened for all teammates except
  the caller.
- [ ] Caller auto-votes Yes.
- [ ] Bots auto-vote Yes.
- [ ] Vote progress shown in chat: "X yes, Y no out of Z".
- [ ] Required votes shown equals team size − 1.
- [ ] Team size − 1 Yes votes reached → timeout starts immediately (vote timer cancelled).
- [ ] Two players vote No → vote fails immediately ("timeout vote failed" message), no pause.
- [ ] Vote timer expires (`DefaultVoteTimeSeconds`) below the threshold → vote fails.

**With team size ≤ 2:**
- [ ] `!timeout` auto-passes without showing a menu.

### 9b — Timeout execution

- [ ] On pass: game pauses, "CT/T timeout started" announcement shown to all.
- [ ] Remaining timeouts shown to the calling team: "X/Y timeouts remaining".
- [ ] Countdown broadcasts fire during timeout.
- [ ] After `TimeoutDurationSeconds`, timeout ends: "Timeout ended" message, game resumes.
- [ ] State reverts from `Timeout` → `Match`.

### 9c — Timeout counter enforcement

**With `Timeouts: 3`:**
- [ ] Use all 3 timeouts on one team → a fourth `!timeout` shows "0/3 remaining" and no vote starts.
- [ ] Other team's timeout counter is independent.

### 9d — Timeout queueing

- [ ] CT timeout active; T team calls `!timeout` → T timeout queued: "T timeout queued" message.
- [ ] CT timeout ends → if in freeze time, the T timeout starts immediately; otherwise it is
  marked pending for the next freeze time.
- [ ] "T timeout pending" announcement shown.
- [ ] Round starts → pending timeout fires.
- [ ] Both teams queue simultaneously (queue is FIFO, handles duplicates).

### 9e — `!timeout` outside Match state

- [ ] During Warmup, `!timeout` → error "invalid state for command".

---

## Section 10 — Surrender

**Goal:** Verify surrender vote mechanics and state transition.

### 10a — Starting a surrender vote

**With team size > 2:**
- [ ] Player types `!surrender` (`!gg`) during Match → surrender menu opened for teammates.
- [ ] Caller auto-votes Yes (1 yes from the start).
- [ ] Bots auto-vote Yes.
- [ ] Vote progress: "X yes, Y no out of Z" shown to team.
- [ ] Required votes shown equals the full team size.
- [ ] All Yes → `Surrender` state entered immediately, opposing team wins.
- [ ] Any No → vote fails and announced, match continues.
- [ ] Vote timer expires (`DefaultVoteTimeSeconds`) below unanimous → vote fails.

**With team size ≤ 2:**
- [ ] `!surrender` auto-passes without menu.

### 10b — Surrender state

- [ ] Chat announces which team surrendered.
- [ ] Plugin transitions to Warmup after the standard post-match delay.

### 10c — `!surrender` legal states

- [ ] `!surrender` during the **knife round** → the vote starts normally. Match and KnifeRound are
  both legal.
- [ ] During Warmup / MapVoting / PickingTeam → invalid-state error, no vote.
- [ ] A spectator types `!surrender` during a match → "not in a team" error, no vote.

---

## Section 11 — Vote kick

**Goal:** Verify the vote kick mechanics inside an active match.

### 11a — Starting a vote kick

- [ ] During Match, `!votekick PlayerName` (`!vk PlayerName`) → chat announces "vote started
  against PlayerName".
- [ ] All eligible teammates (excluding caller and target) receive Yes/No menu.
- [ ] Caller auto-votes Yes (1 yes from the start).
- [ ] Bots auto-vote Yes.
- [ ] CenterHTML progress overlay appears immediately and updates after each vote.

### 11b — All Yes — kick passes

- [ ] All eligible voters click Yes → target is kicked from server.
- [ ] Chat to team: "PlayerName was kicked by vote".
- [ ] Vote timer cancelled — nothing further is announced when `VoteKickTime` would have elapsed.
- [ ] A second `!votekick` immediately afterwards starts a fresh vote rather than erroring with
  "a vote is already in progress".

### 11c — Any No — immediate failure

- [ ] One voter clicks No → vote cancelled immediately (no waiting for timer).
- [ ] Chat: "vote to kick PlayerName failed".
- [ ] All open Yes/No menus closed for the team.
- [ ] Target is **not** kicked.

### 11d — Timer expiry

- [ ] Nobody else votes; wait `VoteKick.VoteKickTime` seconds (baseline 30) → vote fails.
- [ ] Chat: "vote to kick PlayerName failed".
- [ ] Target not kicked, and a fresh `!votekick` is accepted straight away.

### 11e — Guard conditions (should all produce errors, no vote started)

- [ ] `!votekick` against self → error "cannot kick yourself".
- [ ] `!votekick` with no name → usage error.
- [ ] `!votekick` with a name matching nobody → "invalid target" error.
- [ ] `!votekick` with a name matching two players → "ambiguous target" error.
- [ ] `!votekick` during Warmup / MapVoting / PickingTeam / KnifeRound → invalid-state error.
  By default the vote is Match-only.
- [ ] `!votekick` while another vote for that team is already in progress → error "vote already
  in progress".
- [ ] `!votekick` targeting a player on the **opposite** team → "not your teammate" error.
- [ ] A spectator calling `!votekick` → "not in a team" error.

### 11f — Only one eligible voter

- [ ] Caller is the only teammate besides the target → vote auto-passes immediately (no menu
  shown), target kicked.

### 11g — Simultaneous CT and T votes

- [ ] Start a vote on CT side; simultaneously start a vote on T side.
- [ ] Both run independently, CenterHTML for each team shows only their own progress.
- [ ] Resolving one vote (pass or fail) does not affect the other.

### 11h — Disabled config

- [ ] Set `VoteKick.Enabled: false`, reload/restart.
- [ ] `!votekick` → the command still exists and answers "vote kick is disabled on this server".
  No vote starts.
- [ ] `!vk` → unknown command. Aliases for a disabled feature are not registered at all.

### 11i — `MinimumVotesRequired` and `VoteThresholdRatio`

Both keys bite only while a consumer plugin has switched vote kick server-wide through the shared
API. The stock team vote is unanimous and has no threshold to tune, and no config key or command
turns server-wide mode on — so on a plain install the thing to confirm is that these two do
nothing. The defaults mirror `Rtv` so the two bars match out of the box; they are still separate
knobs, and retuning RTV must not move this one.

- [ ] Set `VoteKick.MinimumVotesRequired: 5` and `VoteKick.VoteThresholdRatio: 1.0`, reload the
  plugin, then run 11a on a team of four → the vote still needs every eligible teammate and no
  more, and the counts read exactly as they did on the baseline.
- [ ] Set both far below the baseline (`1` and `0.1`), reload, run 11a again → still unanimous.
  Neither value moves a team vote in either direction.
- [ ] Change `Rtv.MinimumVotesRequired` / `Rtv.VoteThresholdRatio` instead and re-run 11a → the
  vote kick is unchanged. The two features do not share a bar.

---

## Section 12 — Player disconnect scenarios

**Goal:** Verify graceful handling of disconnects in every state.

### 12a — Disconnect during Warmup / MapVoting / MapChosen

- [ ] Ready player disconnects → chat announces them unready and the ready counter drops by one.
- [ ] Count falls below threshold → the state does **not** regress (no automatic un-start).
- [ ] Player rejoins → treated as a new joiner and must `!ready` again; the counter does not
  recover on its own.
- [ ] Player who already voted for a map disconnects → that map's tally drops by one, visible on
  the next vote line.
- [ ] A new player connects into the leaver's slot and votes → their vote is counted as a first
  vote, not as a change of mind (no other map's tally moves).

### 12b — Disconnect during Team Picking

- [ ] Non-captain player disconnects → they vanish from the pick menu and from whichever side had
  picked them; picking continues.
- [ ] **CT captain disconnects** → picking restarts from scratch: a new CT captain is announced,
  the CT team name changes to their name, and the first pick menu opens again.
- [ ] **T captain disconnects** → same for T side.

The open-pick-menu cases — a listed player leaving, and the last unpicked player leaving — are
covered by 6d rather than repeated here.

### 12c — Disconnect during Knife Round

- [ ] Non-captain playing player disconnects → their side is one player down and the round continues.
- [ ] **CT captain disconnects** → chat announces a new CT captain, taken from the remaining CT players.
- [ ] **T captain disconnects** → same for T side.

### 12d — Disconnect during PickingStartingSide

- [ ] Winning captain (knife winner) disconnects → the match starts on the current sides
  immediately (no hang).
- [ ] `DisableCaptains: true`, the last winning-team player who had not voted disconnects → the
  vote resolves immediately instead of running the 30 s timer out.
- [ ] `DisableCaptains: true`, a player votes and then disconnects → their vote no longer counts
  toward Switch/Stay or toward closing the vote.

### 12e — Disconnect during Match / Timeout

- [ ] Player disconnects → their side plays a man down; nobody else is moved.
- [ ] If `PunishPlayerLeaves: true` and the state is punishable for the configured sensitivity
  → the player is queued for punishment (see Section 16).
- [ ] Match continues normally with fewer players.

### 12f — Rapid disconnect/reconnect

- [ ] Player disconnects and reconnects within 1 second → the ready counter moves by exactly one,
  and chat shows a single unready line rather than two.
- [ ] Their side's player count drops by exactly one, not two.

---

## Section 13 — Player team change scenarios

**Goal:** Confirm `jointeam` interception works correctly in each state.

### 13a — During Warmup / MapVoting / MapChosen

- [ ] Player opens team selection (F3/F4 or console `jointeam 2` / `jointeam 3`) → the change is allowed.
- [ ] A freshly joined player is auto-balanced to the smaller team rather than the one they picked.
- [ ] Player is respawned immediately after assignment.
- [ ] Their scoreboard ready prefix clears on the team change (if
  `ShowReadyStatusInScoreboard: true`).

### 13b — During PickingTeam

- [ ] An unpicked spectating player types `jointeam 3` → blocked, and they see "you can't join
  the CT team because you are not in the CT players list". They stay in spectator.
- [ ] Same with `jointeam 2` → the matching T-side message.
- [ ] A player who **has** been picked for CT types `jointeam 3` → allowed, no error.
- [ ] A captain types the command for the **opposite** side → blocked with that side's
  join-denied message.

### 13c — During Match

- [ ] **`PreventNotPickedPlayersFromJoiningOngoingMatch: false`** (default) → a player who is not
  in the match and tries to take a slot is forced back to spectator with a "slot unavailable" message.
- [ ] **`PreventNotPickedPlayersFromJoiningOngoingMatch: true`** → the same player is kicked with
  the "not picked" reason instead.
- [ ] A legitimate playing player who reconnects is **not** kicked and lands back on their own side.
- [ ] A playing player who uses auto-select is put back on their own side, not the emptier one.

### 13d — During Match with `KickPlayersNotInMatch: true`

- [ ] At match start, all non-playing spectators are kicked immediately.
- [ ] At knife round start, the same kick applies.
- [ ] Legitimate playing players are **not** kicked.

---

## Section 14 — Admin commands

**Goal:** Validate all admin-only commands work correctly.

Permission is `managemix` for every command here. The states each one is legal in are listed in
[Commands](Commands).

- [ ] `!mix_reset` (`!reset`) — from any state, the plugin returns to Warmup: the ready counter
  resets, captains report as not chosen, warmup config reloads, announcement timers restart.
- [ ] `!mix_start` (`!start`) — from Warmup, the match starts immediately with the current sides,
  skipping the knife round.
- [ ] `!mix_start` during **MapVoting, PickingTeam, KnifeRound or Match** → invalid-state error,
  nothing happens. It is legal only in Warmup, MapChosen and MapLoading.
- [ ] `!forceready` (`!fr`) in Warmup or MapChosen → chat announces who forced it, the ready
  counter jumps to full, and the next state begins.
- [ ] `!forceunready` (`!fur`) → the ready counter resets; run `bot_kick` first and it reads `0/4`.
- [ ] Either force command outside Warmup / MapChosen → invalid-state error.
- [ ] With `AdminCommandsBypassPlayerLimit: false` and fewer than `MinimumReadyPlayers` connected,
  `!forceready` and `!mix_start` both refuse with a "not enough players" error.
- [ ] `!captain ct` / `!captain t` — see Section 3.
- [ ] `!map de_mirage` (`!changemap`) — changes to that map. The name must exist in `maps.jsonc`;
  anything else gives a "map not found" error.
- [ ] `!maps` (`!maplist`) — prints the voteable map list.
- [ ] `!maplist_all` (`!allmaps`, `!maps_all`) — prints all configured maps.
- [ ] Non-admin player attempts any of the above → denied by the `managemix` permission check.
- [ ] Every admin command above runs from the server console or RCON **except `!captain`**, which
  refuses and logs that only a live player can set a captain.

---

## Section 15 — Volunteer captains

**Goal:** Confirm a player can claim a captain slot themselves, that a claimed slot survives into
picking, and that both disable switches refuse the command.

**Config:** `AllowVolunteerCaptains: true`, `DisableCaptains: false`

- [ ] During Warmup, MapLoading or MapChosen, a player types `!volunteer_captain ct`
  (`!volcap ct`, `!selfcapt ct`) → all players see the chat line naming them as CT captain.
- [ ] Another player types `!volunteer_captain t` → same for the T side.
- [ ] When team picking starts, those two are the announced captains — no random pick happens.
- [ ] If only one volunteer exists, that slot is theirs and the other is filled at random.
- [ ] A second player volunteers for a side already taken → they get "captains are chosen
  already"; the first volunteer keeps the slot.
- [ ] The player already holding the CT slot types `!volunteer_captain ct` again → "you are
  already the CT captain" error.
- [ ] A player volunteers once both slots are filled → "captains are chosen already" error.
- [ ] `!volunteer_captain` with no argument, or with anything other than `t` / `ct` → usage error
  naming the correct form.
- [ ] `!volunteer_captain ct` during PickingTeam, KnifeRound or Match → invalid-state error. It is
  legal only in Warmup, MapLoading and MapChosen.

**With `AllowVolunteerCaptains: false`:**
- [ ] `!volunteer_captain ct` → "volunteering is disabled" error; the command still exists.
- [ ] `!volcap` and `!selfcapt` → unknown command. Aliases for a disabled feature are not registered.

**With `DisableCaptains: true`:**
- [ ] `!volunteer_captain ct` → "captains are disabled" error, regardless of
  `AllowVolunteerCaptains`.

---

## Section 16 — Player leave punishment

**Goal:** Confirm a leaver is queued in exactly the states the configured sensitivity covers, and
that the ban command fires with every placeholder substituted.

**Config:** `PunishPlayerLeaves: true`

With `DetailedLogging: true` the console says which way each leave went — either the punishment
is queued, or a line naming the state that did not meet the configured sensitivity.

### 16a — Sensitivity levels

**Sensitivity 0 (Match / Timeout only):**
- [ ] Player leaves during Match → added to punishment queue.
- [ ] Player leaves during Timeout → added to punishment queue.
- [ ] Player leaves during KnifeRound → **not** punished.
- [ ] Player leaves during PickingTeam → **not** punished.

**Sensitivity 1 (+ KnifeRound / PickingStartingSide):**
- [ ] Player leaves during KnifeRound → added to punishment queue.
- [ ] Player leaves during PickingStartingSide → added to punishment queue.
- [ ] Player leaves during PickingTeam → **not** punished.

**Sensitivity 2 (+ PickingTeam) — the default:**
- [ ] Player leaves during PickingTeam → added to punishment queue.
- [ ] All states from lower sensitivities also trigger punishment.

**Any other value:**
- [ ] Set `Sensitivity: 3` → a player leaving in **any** state is never punished. Only `0`, `1`
  and `2` do anything.

### 16b — Punishment execution

- [ ] After `WaitBeforePunishmentSeconds` (default 300), the configured `ServerCommand` runs with
  `{steamId}`, `{duration}` and `{reason}` substituted — watch the console for the command.
- [ ] Player reconnects within the grace period → no command is issued when the timer elapses.
- [ ] `PlayerLeavePunishment.BanDurationMinutes` appears in place of `{duration}`.
- [ ] `PlayerLeavePunishment.BanReason` appears in place of `{reason}`.

**With `PunishPlayerLeaves: false`:**
- [ ] Player leaves during a match → no ban command is issued, and the console logs that leave
  punishment is disabled.

---

## Section 16.5 — Auto reset on leave

**Config:** `AutoResetOnLeave.Enabled: true`, `AutoResetOnLeave.MinimumPlayersRequired: 4`,
`AutoResetOnLeave.GracePeriodSeconds: 15`

**Goal:** Verify the match resets itself once too few players are left, and only then.

Two things to know before starting. The feature ships **off**, and `MinimumPlayersRequired` ships
as **`0`** — a head count can never fall below zero, so enabling the feature while leaving that
key at `0` produces one that never fires. 16.5h covers that case; every other step needs a real number.

The head count is **playing humans**: CT and T only, bots excluded, spectators excluded. It is
re-checked on every disconnect and on every join into a live match, and is skipped entirely in
Warmup, MapLoading and MapChosen.

### 16.5a — Grace period starts, then fires

- [ ] Reach Match with exactly 4 playing humans. Disconnect one → chat shows "Warning: Only 3/4
  players remain! Match will reset in 15s if players don't rejoin."
- [ ] Nobody rejoins. 15 seconds later → chat shows "Match reset! Too few players remained for too
  long.", and the plugin returns to Warmup: the ready counter resets, captains report as not
  chosen and the announcement timers restart — the same end state as `!mix_reset` in Section 14.
- [ ] Console prints `SetMatchState: ... -> Warmup`.

### 16.5b — Cancelled by a rejoin

- [ ] Reach Match with 4 playing humans and disconnect one → the warning line appears.
- [ ] Before the 15 seconds elapse, a player joins CT or T → chat shows "Auto-reset cancelled -
  enough players are back!" and the match carries on. The "Match reset!" line never appears.
- [ ] Disconnect one again → the warning appears a second time, so the timer re-arms after a
  cancellation.

### 16.5c — One warning per grace period

- [ ] With the warning already showing, disconnect a second player → **no** second warning line is
  printed, and the reset still lands 15 seconds after the **first** departure rather than
  restarting the countdown from the second.

### 16.5d — States it does and does not act in

- [ ] Disconnect a player during Warmup, MapLoading or MapChosen → no warning line and no reset,
  whatever the head count. The check is skipped in those three states.
- [ ] Reach KnifeRound with 4 playing humans and disconnect one → the warning line appears.
- [ ] Call a timeout during Match, then disconnect a player while the Timeout runs → the warning
  line appears.

### 16.5e — Timer dropped by a reset or a map change

- [ ] With the warning showing, run `!mix_reset` → the plugin returns to Warmup, and when the 15
  seconds elapse **neither** the "Match reset!" nor the "Auto-reset cancelled" line is printed.
- [ ] Reach Match again and disconnect one player to raise the warning, then run `!map de_mirage`
  → on the new map neither of those two lines appears.

### 16.5f — Last player leaves

**Override:** `AutoResetOnLeave.GracePeriodSeconds: 60`

- [ ] Reach Match with 4 playing humans and disconnect all four → the warning appears on the first
  departure and nothing further is printed.
- [ ] The server is now empty of humans. Connect one player → they land in **Warmup** rather than
  in the abandoned match, and the ready counter is reset (they are listed as not ready). With
  `DetailedLogging: true` the console prints that the first-join reset flag was set.
- [ ] The 60-second grace period does not apply here — the reset happens on that join, however
  long the server sat empty.

### 16.5g — Interaction with leave punishment

The two are independent and neither gates the other: one leaver can be queued for a ban **and**
start the reset countdown. Which lands depends only on the two timers.

**`PunishPlayerLeaves: true`, `PlayerLeavePunishment.WaitBeforePunishmentSeconds: 300`,
`AutoResetOnLeave.GracePeriodSeconds: 15`:**
- [ ] Reach Match with 4 playing humans and disconnect one → the warning line appears, and with
  `DetailedLogging: true` the console logs the punishment being queued.
- [ ] 15 seconds later the reset fires. Keep watching the console for the full 300 seconds → the
  ban command is **never** issued. A reset clears the pending punishment queue.

**`PlayerLeavePunishment.WaitBeforePunishmentSeconds: 10`,
`AutoResetOnLeave.GracePeriodSeconds: 60`:**
- [ ] Same disconnect → the ban command runs in the console at about 10 seconds, well before the
  reset at 60.

### 16.5h — `MinimumPlayersRequired: 0`

- [ ] Set `AutoResetOnLeave.MinimumPlayersRequired: 0` (the shipped default) with
  `AutoResetOnLeave.Enabled: true`, reload the plugin, reach Match, then disconnect players one at
  a time down to a single player → no warning line is ever printed and no reset happens.

---

## Section 17 — Display and announcement settings

**Goal:** Confirm every display and announcement toggle changes what a player sees, in both positions.

### 17a — `ShowReadyStatusInChat`

**`true` (default):**
- [ ] Periodic chat messages list ready and not-ready players.
- [ ] Interval matches `ChatAnnouncementTimers.PlayersReadyStatus`.

**`false`:**
- [ ] No periodic ready-status chat messages.

### 17b — `ShowReadyStatusInScoreboard`

Ships **`false`**; the baseline turns it on. The prefixes are translation strings rather than
config values — `[READY]` and `[NOT READY]` in `en`.

**`true` (the baseline):**
- [ ] Ready players carry `[READY]` in their clan tag, re-asserted about once a second so another
  plugin writing to the same tag cannot keep it blanked.
- [ ] Unready players carry `[NOT READY]`.
- [ ] Bots never get a tag, whatever `TestMode` says about their ready state.
- [ ] Tags cleared at Knife Round start and Match start.

**`false` (shipped):**
- [ ] No clan tag modification at any point.

### 17c — `ShowReadyStatusInCenterHtml`

**`true` (default):**
- [ ] Center HTML overlay visible to all players during Warmup / MapChosen.
- [ ] Updates every 1 second.

**`false`:**
- [ ] No center HTML overlay.

### 17d — `HideReadyStatusInCenterWhenReady`

**`true`:**
- [ ] Player marks ready → their own center HTML display disappears (others still see it).

**`false` (default):**
- [ ] Center HTML visible to all regardless of ready status.

### 17e — `GlobalServerPrefix`

- [ ] Change prefix in config (e.g. `"[ [green]TestServer [default]]"`) → all plugin chat
  messages use the new prefix.
- [ ] Empty string → messages appear without prefix.

### 17f — Announcement timer intervals

Every one of these fires **once immediately** when the timers are (re)started, then on its
interval. `!mix_reset` restarts them, which is the quick way to re-arm after an edit.

- [ ] `ChatAnnouncementTimers.PlayersReadyStatus: 10` → ready-status chat fires every 10 seconds.
- [ ] `ChatAnnouncementTimers.CommandReminders: 30` → command reminders fire every 30 seconds.
- [ ] `ChatAnnouncementTimers.CaptainsAnnouncements: 15` → the captain line during MapChosen fires
  every 15 seconds.
- [ ] Once the knife round starts, the ready-status and captain lines stop — wait out both
  intervals and confirm neither appears again. **Command reminders keep running**; 17g and 17h
  cover what they print there.

### 17g — Reminder content (`CommandRemindersLocalization`)

The list names which `command_reminders.*` translation keys get cycled — one per tick, in order,
starting over once every entry has been used. Reload the plugin after each edit, and set
`ChatAnnouncementTimers.CommandReminders: 10` first so you are not waiting out 320 seconds a tick.

- [ ] Baseline list (`timeout`, `ready`, `invite`, `rtv`) in Warmup → four different reminder
  lines cycle in that order, then repeat from the top.
- [ ] Cut the list to `["timeout"]` → only the timeout reminder ever appears.
- [ ] Add `"reset"` → the `!vote_reset` reminder joins the cycle. It ships as a translation key
  but is deliberately absent from the default list.
- [ ] Add a name with no matching key (e.g. `"nosuchthing"`) → that tick prints the raw
  `en.command_reminders.nosuchthing` marker instead of a sentence, and the cycle carries on.
- [ ] Empty the list to `[]` → no reminder lines at all, and nothing else about warmup changes.

### 17h — Reminder suppression per phase (`HideCommandRemindersDuringPhases`)

Keys are reminder names from `CommandRemindersLocalization`; values are match-state names, matched
without regard to case. A reminder with no entry is shown in every phase, and an unrecognised
phase name is ignored rather than treated as an error.

- [ ] Keep the shipped mapping (`ready` and `rtv` hidden in `PickingTeam`, `KnifeRound`, `Match`
  and `Timeout`). Reach Match and wait out the reminder interval → only the `timeout` and
  `invite` lines appear; `!ready` and `!rtv` are never advertised mid-match.
- [ ] Return to Warmup → all four reminders cycle again.
- [ ] Add `"timeout": ["Warmup"]` → the timeout reminder stops appearing during Warmup and comes
  back once the match starts.
- [ ] Give every reminder a list covering the current phase → no reminder line prints at all
  while you are in it.
- [ ] Put a nonsense phase name in a list (e.g. `"ready": ["Banana"]`) → the plugin loads with no
  error line and the `ready` reminder shows everywhere.

### 17i — Built-in presentation suppression

`SuppressBuiltInMenus` and `SuppressBuiltInCenterHtml` exist so a consumer plugin can draw the
same information through a richer surface. With no consumer installed they are a plain "show
nothing" switch, which is what makes them testable here. Both ship `false`.

**`SuppressBuiltInMenus: true`:**
- [ ] Ready up into a map vote → chat still announces the vote and it still resolves on its timer,
  but **no vote menu opens** for anyone. `!revote` is still accepted and opens nothing either.
- [ ] Reach team picking with two **human** captains → they are announced and the match stays
  paused, but no pick menu opens for either, and the draft does not advance. `!mix_reset` to get out.
- [ ] Win a knife round → the Stay / Switch announcement still goes out and the 30-second timer
  still resolves to Stay, but no menu appears for the captain. `!stay` / `!switch` still work.
- [ ] `!captain ct` → no menu opens for the admin, and no usage error is printed.
- [ ] `!votekick <name>` during Match → the vote starts and announces, but the Yes/No menu never
  opens; it resolves on `VoteKick.VoteKickTime`.
- [ ] Set it back to `false` → every one of those menus opens again.

**`SuppressBuiltInCenterHtml: true`:**
- [ ] Warmup with `ShowReadyStatusInCenterHtml: true` → **no** centre overlay appears. The
  ready-status chat line is unaffected.
- [ ] Call a timeout → no centre countdown overlay, though the chat announcements still fire.
- [ ] Start a vote kick → no centre progress overlay; its chat lines are unchanged.
- [ ] Set it back to `false` → all three overlays return.

---

## Section 18 — Skip flags

**Goal:** Confirm each skip flag removes its phase without stranding the state machine, alone and
in combination.

### 18a — `SkipMapVoting: true`

- [ ] After enough players ready in Warmup, the next state is `MapChosen` with no voting menu.
- [ ] Server stays on the current map.
- [ ] MapChosen ready state starts normally.
- [ ] The map still counts as played: it is absent from the next vote once voting is re-enabled
  (with `DisallowVotePreviousMaps` ≥ 1).

### 18b — `SkipTeamPicking: true`

- [ ] After MapChosen ready state, captains are still selected (random or volunteer) and announced.
- [ ] No pick menu is shown; players on CT/T at map start stay on those sides.
- [ ] `MoveOverflowPlayersToSpec` still applies (excess players in spectator).
- [ ] Knife round starts immediately.

### 18c — `DisableCaptains: true`

- [ ] No captain is ever announced, and `!captain` / `!volunteer_captain` both error out.
- [ ] Team names stay `COUNTER-TERRORISTS` / `TERRORISTS`.
- [ ] Teams are taken from whichever side each player is already on when picking would have
  started; no pick menu appears.
- [ ] Side selection after the knife round is a **team vote** rather than a captain menu — see 7d.
- [ ] All players on the winning knife-round team receive the Stay / Switch menu.
- [ ] Majority wins; a tie resolves to Stay.

### 18d — Combination: `SkipMapVoting: true` + `SkipTeamPicking: true`

- [ ] Warmup → MapChosen → Knife Round → Match, with no menus shown at all and no error lines in console.

### 18e — Combination: `SkipMapVoting: true` + `DisableCaptains: true`

- [ ] Warmup ready → MapChosen ready → auto-assign teams → Knife Round → team vote for sides → Match.

### 18f — Skipping the knife round

`SkipKnifeRoundWhenPickingAndCaptainsDisabled` only takes effect when all **three** of it,
`DisableCaptains` and `SkipTeamPicking` are `true`.

- [ ] All three `true` → the match starts as soon as teams are assigned; there is no knife round
  and no Stay / Switch prompt.
- [ ] Turn off either `DisableCaptains` or `SkipTeamPicking` → the knife round runs as normal.

---

## Section 19 — Map configuration

**Goal:** Confirm `maps.jsonc` entries are offered, loaded and changed to as configured, and that
a malformed file says so at startup.

### 19a — `CanBeVoted: false` on a map

- [ ] Map with `CanBeVoted: false` does not appear in the voting menu.
- [ ] `!maps` does **not** list it. `!maplist_all` **does** list it.
- [ ] Admin `!map de_excluded_map` can still change to it.

### 19b — Workshop map (numeric `Id`)

- [ ] Map appears in vote menu with its `Name`.
- [ ] On selection, `nextlevel <Id>` then `host_workshop_map <Id>` are executed (check console).
- [ ] Same entry written as `"ws:<Id>"` loads the identical map.
- [ ] An official map instead executes `nextlevel <Id>` then `changelevel <Id>`.
- [ ] An entry omitting `Id` loads by its `Name`, and one omitting `CanBeVoted` is votable.
- [ ] A `maps.jsonc` still written as `MapName` / `DisplayName` / `WorkshopId` logs an error at
  startup naming the file and the expected shape.

### 19c — All maps excluded from vote

- [ ] Set all maps to `CanBeVoted: false` → the vote cannot open: chat says no maps are
  configured, console logs the error, and the plugin returns to Warmup.

---

## Section 20 — TestMode and DetailedLogging

**Goal:** Confirm the staging / production split and the verbosity switch, and that neither one
changes how a match actually plays.

### 20a — `TestMode: true`

- [ ] Console prints `SetPluginState: Production -> Staging` on load.
- [ ] `staging_overrides.cfg` executes about 3 seconds into warmup — confirm by reading back a
  cvar that file sets.
- [ ] Bots count toward the ready total: on the baseline (`MinimumReadyPlayers: 4`) with the ten
  bots connected, the ready line reads `10/4` before any human has typed `!ready`, and `11/4`
  once one has.

### 20b — `TestMode: false`

- [ ] Console prints no `-> Staging` line; the plugin stays in `Production`.
- [ ] `production_overrides.cfg` executes instead.
- [ ] Bots no longer count toward the ready total: the same lobby reads `0/4` until a human
  readies up, and `1/4` after.

### 20c — `DetailedLogging: true`

- [ ] Console is verbose: every `SetMatchState` transition is logged with the current ready and
  roster counts.
- [ ] Player actions (ready, pick, vote, disconnect cleanup) each log a line naming the player.

### 20d — `DetailedLogging: false`

- [ ] Console shows only warnings and errors. No `SetMatchState` lines, no per-player lines.
- [ ] Nothing else about the plugin's behaviour changes — run Section 25 with it off and confirm
  the match completes.

---

## Section 21 — Discord invites

**Goal:** Confirm the invite webhook fires, rate-limits itself, and refuses in each guarded case
without taking the server down with it.

**Config:** `discord_config.jsonc` with `EnableDiscordInvites: true` and at least one valid
webhook under `Invites`. Keep the lobby below `MinimumReadyPlayers` — `!invite` refuses once the
server already has enough players.

- [ ] Player types `!invite` (`!inv`) → the webhook fires, the message appears in the configured
  channel, and all players see the invite confirmation in chat.
- [ ] The message names how many more players are needed, matching
  `MinimumReadyPlayers` minus the current count.
- [ ] A second `!invite` straight away → the caller sees "invite already sent, next invite in
  Xmin Ys" and no second webhook fires. The window is `DiscordInviteDelayMinutes`.
- [ ] Wait out that window → `!invite` works again.
- [ ] Fill the server to `MinimumReadyPlayers` → `!invite` answers that no more players are
  needed and sends nothing.
- [ ] Set `EnableDiscordInvites: false` → `!invite` answers that invites are disabled.
- [ ] Empty the `Invites` list → `!invite` answers that no webhooks are configured.
- [ ] Point a webhook at an unreachable URL → the plugin logs an error and the server keeps
  running; the player still sees the normal confirmation.

---

## Section 22 — State machine integrity

**Goal:** Confirm no state can get stuck or enter an invalid transition.

- [ ] `!mix_reset` during MapVoting → every vote menu closes, Warmup starts cleanly, and the vote
  timer never fires afterwards.
- [ ] `!mix_reset` during PickingTeam (mid-pick) → captain menus close, team names revert, Warmup starts.
- [ ] `!mix_reset` during an active Timeout → the game unpauses and Warmup starts.
- [ ] `!mix_reset` during an active surrender vote → menus close, Warmup starts, and the vote
  never resolves afterwards.
- [ ] `!mix_reset` during an active vote kick → menus close for both teams, nobody is kicked, and
  a fresh vote is accepted after the next match starts.
- [ ] `!mix_start` during MapVoting → refused with an invalid-state error; the vote carries on untouched.
- [ ] Rapid `!ready` spam from many players at once → the ready counter never exceeds the number
  of distinct players who typed it.
- [ ] Map change triggered externally (a plain `map` command, or another plugin) mid-match → the
  plugin comes up in Warmup on the new map, announcement timers restart, and no vote or pick menu
  survives the change.

---

## Section 23 — Command aliases and permissions

**Goal:** Confirm aliases work and permissions are enforced.

The full command list, its aliases and the states each one is legal in live in
[Commands](Commands). Work down that table rather than a copy of it here.

- [ ] Every alias in that table produces the same result as its primary command.
- [ ] Each admin command is blocked for a player without `managemix`, with a denial message.
- [ ] A player without `managemix` can still use every player command.

### Feature-gated commands

`!rtv`, `!votekick`, `!volunteer_captain` and `!invite` each need their feature enabled. Turning
one off unregisters its **aliases** but leaves the primary command typeable.

- [ ] `Rtv.Enabled: false` → `!rockthevote` is an unknown command, and `!rtv` does nothing at all
  (no message).
- [ ] `VoteKick.Enabled: false` → `!vk` is unknown; `!votekick` answers "vote kick is disabled".
- [ ] `AllowVolunteerCaptains: false` → `!volcap` is unknown; `!volunteer_captain` answers
  "volunteering is disabled".
- [ ] `EnableDiscordInvites: false` → `!inv` still works (it is not gated at registration) and
  `!invite` answers that invites are disabled.

### Custom aliases (config override)

- [ ] Change an alias in `config.jsonc` (e.g. `"ready": { "Aliases": ["go"] }`).
- [ ] Restart or reload the **plugin** — command names and aliases are bound at load and do not
  pick up a live config save.
- [ ] New alias `!go` works; the replaced `!r` no longer does.

---

## Section 24 — Localization

**Goal:** Confirm every key renders in all four shipped languages.

Four translation files ship: `en`, `lt`, `pt-BR` and `zh-CN`. They live in
`plugins/MixScrims/resources/translations/`, not with the config files.

- [ ] Run a full match in `en` — every chat, menu and center HTML message appears in English.
- [ ] Repeat in `lt` — Lithuanian.
- [ ] Repeat in `pt-BR` — Brazilian Portuguese.
- [ ] Repeat in `zh-CN` — Simplified Chinese.
- [ ] No raw key string (e.g. `command.ready`) and no language-prefixed string (e.g.
  `en.command.ready`) appears anywhere. Either means a missing key.
- [ ] Keys that take arguments substitute correctly — player names, vote counts and remaining
  times all appear in the sentence rather than as `{0}`.
- [ ] The four files have the same key set. A key present in `en` and missing elsewhere shows up
  as the prefixed form above when that language is selected.
- [ ] Vote kick renders in all four: start a vote and confirm the started, passed and failed
  lines, the Yes/No menu title and the kick reason are all translated.

---

## Section 25 — Full end-to-end run

**Goal:** Complete one full match from startup to post-match reset on the baseline config,
verifying every state transition in sequence.

- [ ] **1. Startup** — Plugin loads, Warmup begins, `warmup.cfg` executes.
- [ ] **2. Warmup** — 4+ players ready. State transitions to MapVoting.
- [ ] **3. MapVoting** — Players vote. Timer expires or all vote. Winner announced. Map loads.
- [ ] **4. MapChosen** — Players ready again. Captains selected after delay.
- [ ] **5. PickingTeam** — Captains alternate picks until teams are full. State transitions to KnifeRound.
- [ ] **6. KnifeRound** — `knife_round.cfg` active. Round played to completion.
- [ ] **7. PickingStartingSide** — Winner captain receives menu. Selects Stay or Switch.
- [ ] **8. Match** — `match_start.cfg` active. MR12 match plays. Timeout and surrender available.
- [ ] **9. Match End** — Win panel shown. After 10 seconds, plugin auto-resets.
- [ ] **10. Warmup (again)** — All state clean. Announcement timers restarted. No stale data.

---

## Console snippets

```
// Add 10 bots quickly
bot_add_ct; bot_add_ct; bot_add_ct; bot_add_ct; bot_add_ct
bot_add_t; bot_add_t; bot_add_t; bot_add_t; bot_add_t

// Check current map
host_map

// Verify warmup config loaded
mp_warmuptime

// Verify knife round config loaded
mp_give_player_c4

// Force a round end (for testing transitions)
mp_restartgame 1

// Switch to a specific map manually
map de_mirage
```
