# Menus

MixScrims opens a menu whenever a player has a choice to make. A menu closes once its choice is made.

---

## Menus

| Menu | Id | Opens for | When | Rows |
|------|----|-----------|------|------|
| **Vote for map** | `mixscrims.map-vote` | Every player | The map vote opens, or a player joins during it. `!revote` reopens it | The maps on offer, in random order |
| **Pick CT captain** / **Pick T captain** | `mixscrims.captain-pick` | The admin | `!captain ct` / `!captain t` | Every player who is not a captain |
| **Pick CT teammate** / **Pick T teammate** | `mixscrims.team-pick` | The captain whose turn it is | Team picking | Players not yet picked. Cannot be closed |
| **Choose starting side** | `mixscrims.knife-side-pick` | The winning captain, or the whole winning team with `DisableCaptains` | After the knife round | **Switch**, **Stay**. Cannot be closed |
| **Vote for a timeout** | `mixscrims.timeout-vote` | The caller's teammates | `!timeout` | **Yes**, **No** |
| **Vote to surrender** | `mixscrims.surrender-vote` | The caller's teammates | `!surrender` | **Yes**, **No** |
| **Vote to kick** *player* | `mixscrims.vote-kick` | The caller's teammates, except the target | `!votekick` | **Yes**, **No** |

What each vote needs to pass: [Votes](Votes).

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

To draw these in your own plugin, turn them off and follow [Replacing the Built-in UI](Replacing-The-Built-In-UI).
