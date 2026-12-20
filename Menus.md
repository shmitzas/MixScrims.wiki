# Menus

MixScrims opens a menu whenever a player has a choice to make. A menu closes once its choice is made.

---

## Menus

| Menu | Id | Opens for | When | Rows |
|------|----|-----------|------|------|
| **Vote for map** | `mixscrims.map-vote` | Every player | The map vote opens, or a player joins during it. `!revote` reopens it | The maps on offer, in random order |
| **Pick CT captain** / **Pick T captain** | `mixscrims.captain-pick` | The admin | `!captain ct` / `!captain t`, or **Captains** in **Match control** | **CT captain** and **T captain**, each with its holder — pick one to fill that side instead — then every player who is not a captain |
| **Pick CT teammate** / **Pick T teammate** | `mixscrims.team-pick` | The captain whose turn it is | Team picking | Players not yet picked. Cannot be closed |
| **Choose starting side** | `mixscrims.knife-side-pick` | The winning captain, or the whole winning team with `DisableCaptains` | After the knife round | **Switch**, **Stay**. Cannot be closed |
| **Vote for a timeout** | `mixscrims.timeout-vote` | The caller's teammates | `!timeout` | **Yes**, **No** |
| **Vote to surrender** | `mixscrims.surrender-vote` | The caller's teammates | `!surrender` | **Yes**, **No** |
| **Vote to kick** *player* | `mixscrims.vote-kick` | The caller's teammates, except the target | `!votekick` | **Yes**, **No** |
| **Match control** | `mixscrims.control` | The admin | `!mix` | The phase and ready count, then **Start match now**, **Hold phase changes**, **Reset to warmup**, **Force everyone ready**, **Force everyone unready**, **Captains**, **Block late joiners**, **Kick spectators**, **Change map**, **Map pool** |
| **Change map** | `mixscrims.change-map` | The admin | **Change map** in **Match control** | Every map in `maps.jsonc`. One loads it, as `!map` does |
| **Map pool** | `mixscrims.map-pool` | The admin | **Map pool** in **Match control** | Every map in `maps.jsonc`, as *Name (Id)*. Read-only |

What each vote needs to pass: [Votes](Votes).

**Match control** rows run their command with its checks and replies — **Start match now** is `!mix_start`, **Reset to warmup** `!mix_reset`, the force rows `!forceready` / `!forceunready`, **Captains** the `!captain` page. A row greys out only where its command cannot run at all: **Start match now** outside warmup, the map change and the second ready-up, the force rows outside warmup and the second ready-up, **Captains** outside those three or with `DisableCaptains`. Any other refusal, such as too few players, answers in chat. **Hold phase changes** stops the match moving on by itself ([Flow control](API-Reference#flow-control)). It switches on only in warmup, the second ready-up and the knife round, and off anywhere if it was switched on here: a hold a plugin set shows ✔ greyed out, and only that plugin releases it. Switched off in warmup or the second ready-up, the match moves on at once if enough players are ready; in the knife round, when the replaying knife round next ends. Anywhere else switching it off redoes nothing: a hold still on when team picking completes or 10 s after the match ends — **Start match now** carries a warmup hold into the match — leaves the match there until **Reset to warmup**, and the hold stays on through the reset. **Block late joiners** is `PreventNotPickedPlayersFromJoiningOngoingMatch`; **Kick spectators** kicks every human player outside the teams except you, once the teams are sealed at the knife round with a player, not only bots, on them. Both switches show a change another admin or a plugin makes while the panel is open. A player has one menu open at a time, so `!mix` refuses while your team-pick or starting-side menu is open.

---

## Centre messages

| Message | Shows |
|---------|-------|
| Ready counter, such as **[7/10]** and **Match flow will start when all players are ready!** | Warmup and the second ready-up — `ShowReadyStatusInCenterHtml`, `HideReadyStatusInCenterWhenReady` |
| **Timeout active**, with the seconds left | During a timeout |
| **Waiting for votes**, with the count so far | For 5 s after each vote kick vote |
| ***Team* have surrendered** | For the 10 s before the reset |

`SuppressBuiltInCenterHtml` turns all four off.

---

## Keys

Defaults: **Shift** up, **F** down, **E** select, **Tab** close.

Change them in SwiftlyS2's `configs/menus/menus.jsonc` (template: `menus.example.jsonc`), not in any MixScrims file:

| Block | Applies to |
|-------|------------|
| `"core.menu"` | Every menu |
| A menu id, such as `"mixscrims.map-vote"` | That menu |

Keys work with the `Buttons` input method. With `Chat`, players type `!1`, `!2`, …

---

## For plugin authors

Two ways to draw these menus your own way:

| Approach | How |
|----------|-----|
| A menu renderer | Keep the menus on and route their ids to your renderer: `"Renderer"` under the id in `configs/menus/menus.jsonc`. Draw each row from its id and `Tag` below and the [API](API-Reference), never from its label, which is translated. The only way to draw **Match control** |
| Your own menus | Turn MixScrims's menus off and follow [Replacing the Built-in UI](Replacing-The-Built-In-UI) |

A renderer id that is not registered when MixScrims builds the menu makes SwiftlyS2 refuse to build it, so route a menu only while your plugin is installed. For `mixscrims.map-vote`, `team-pick`, `knife-side-pick`, `timeout-vote`, `surrender-vote` and `vote-kick`, MixScrims logs a warning naming the menu and runs the phase without it — [what players can still do](Troubleshooting#without-a-menu). `mixscrims.captain-pick`, `control`, `change-map` and `map-pool` just do not open: MixScrims logs nothing, and SwiftlyS2 logs the error.

### Row data

`IMenu.Tag` and each component's `Id` and `Tag` (`MenuComponentBase.Tag`). Ids not listed are generated per menu.

| Menu | `IMenu.Tag` | Row | `Id` | `Tag` |
|------|-------------|-----|------|-------|
| `mixscrims.map-vote` | — | A map | — | `MapPoolEntry`, as `GetConfiguredMapPool()` returns it, or `null` for an entry with neither `Name` nor `Id` |
| `mixscrims.captain-pick` | `Team` being filled | **CT captain** / **T captain** | `slot-ct` / `slot-t` | `Team` |
| | | A player | — | `int` slot (`IPlayer.PlayerID`) |
| `mixscrims.team-pick` | — | A player | — | `int` slot |
| `mixscrims.knife-side-pick` | — | **Switch** / **Stay** | — | `bool` stay: `false` / `true` |
| `mixscrims.timeout-vote`, `mixscrims.surrender-vote` | — | **Yes** / **No** | — | `bool`: `true` / `false` |
| `mixscrims.vote-kick` | `Team` voting; `Team.None` server-wide | **Yes** / **No** | — | `bool`: `true` / `false` |
| `mixscrims.control` | — | The phase and ready count, in the header | `status` | — |
| | | Buttons | `start`, `reset`, `force-ready`, `force-unready`, `kick-spectators` | — |
| | | Toggles | `hold`, `lock-joining` | — |
| | | Submenus | `captains`, `change-map`, `map-pool` | — |
| `mixscrims.change-map`, `mixscrims.map-pool` | — | A map | — | `MapPoolEntry` |

| Read | For |
|------|-----|
| `GetMapVoteTallies()`, `GetMapVoteSecondsRemaining()` | Map vote counts, keyed by the row `Tag`'s `Name`, and time left |
| `GetPickOrder()`, `GetPickSecondsRemaining()`, `GetPickedCtPlayerSlots()` / `GetPickedTPlayerSlots()`, `GetActivePickingTeam()` | The pick ladder |
| `GetKnifeRoundWinner()`, `GetStartingSideSecondsRemaining()`, `GetStartingSideVoteTally()` | The starting-side choice |
| `GetTimeoutVoteTally()`, `GetSurrenderVoteTally()`, `GetVoteKickTallyCt()` / `…T()` / `…ServerWide()`, their `…SecondsRemaining` and `…Caller` | Ballots |
| `GetCurrentMatchState()`, `GetEffectiveReadyCount()`, `GetPlayersRequiredToStart()`, `IsPhaseProgressionHeld()`, `IsNewPlayerJoiningPrevented()` | **Match control** |

A control panel row's enabled state is `IMenuComponent.IsEnabled(session)`. SwiftlyS2 calls `IMenuRenderer.Render` on a background thread of its own, never the game thread, so take the `IMixScrims` reads and `IsEnabled` on the game thread and hand the results to your renderer.
