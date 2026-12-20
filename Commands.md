# Commands

Chat: `!ready` (or `/ready`, silent). Console: `sw_ready`.

A command typed in the wrong phase answers **can't be used at this moment** — [Match Flow](Match-Flow#phases).

---

## Player commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `!ready` | `!r` | Mark yourself ready, in warmup and the second ready-up |
| `!unready` | `!u`, `!ur` | Take your ready mark back |
| `!invite` | `!inv` | Ask for players on Discord — [Discord Invites](Discord-Invites) |
| `!rtv` | `!rockthevote` | Vote to restart the map vote, in warmup. Off by default — [Votes](Votes#rock-the-vote) |
| `!revote` | `!rv` | Reopen the map vote menu |
| `!volunteer_captain <t\|ct>` | `!volcap`, `!selfcapt` | Take that team's captain slot while it is free, before team picking. Off by default — `AllowVolunteerCaptains` |
| `!stay` | `!st` | After the knife round, keep the sides. Winning captain only |
| `!switch` | `!swap` | After the knife round, swap the sides. Winning captain only |
| `!timeout` | `!pause` | Ask your team for a timeout, in the match — [Votes](Votes#timeout) |
| `!surrender` | `!gg` | Ask your team to surrender, in the knife round or match — [Votes](Votes#surrender) |
| `!votekick <player>` | `!vk` | Ask your team to kick a teammate, in the match — [Votes](Votes#vote-kick) |

With `DisableCaptains`, `!stay` and `!switch` are the winning team's votes.

---

## Admin commands

Permission: `managemix`.

| Command | Aliases | Description |
|---------|---------|-------------|
| `!mix` | — | Open **Match control**: the match's admin actions in one menu — [Menus](Menus). Not from the console |
| `!mix_reset` | `!reset` | Back to warmup, clearing captains, teams and votes. Any phase |
| `!mix_start` | `!start` | Start the match now on the current teams: no map vote, picking or knife round. Warmup and the second ready-up |
| `!forceready` | `!fr` | Mark everyone ready. Warmup and the second ready-up |
| `!forceunready` | `!fur` | Clear everyone's ready mark |
| `!captain <t\|ct>` | `!cap`, `!capt` | Choose a captain from a menu that shows both slots, opened on that team, before team picking. Not from the console |
| `!map <map>` | `!changemap` | Load a map from the pool, by `Name` or `Id`, in 5 s — [Maps](Maps#admin-commands) |
| `!maps` | `!maplist` | List the maps the next vote offers |
| `!maplist_all` | `!allmaps`, `!maps_all` | List the whole pool |

`!mix_start`, `!forceready` and `!forceunready` refuse with fewer than `MinimumReadyPlayers` connected, unless `AdminCommandsBypassPlayerLimit` is on.

---

## Command aliases

The `Commands` section of [`config.jsonc`](Configuration#commands) holds each command's aliases. **Restart after editing.**

```jsonc
{
  "MixScrims": {
    "Commands": {
      "ready": {
        "Permission": "",
        "Aliases": [ "r", "rdy" ]
      }
    }
  }
}
```

Adds `!rdy` beside `!r`. Edit the entry in your file rather than pasting this over the section: a command missing from `Commands` keeps its name but loses its aliases.

| To | Do |
|----|----|
| Change aliases | Edit `Aliases`. `[]` = none |
| Change a permission | Map the command, such as `sw_mix_reset`, to a new permission in SwiftlyS2's `configs/command_overrides.jsonc`. `Permission` here is not read. **Match control** rows follow `sw_mix`, not their own command's entry |

- Command names themselves cannot change.
- `!rtv`, `!votekick` and `!volunteer_captain` get their aliases only if their feature is on at start.
