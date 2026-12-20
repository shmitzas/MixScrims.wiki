# Match Flow

A match moves through these phases by itself. `!mix_reset` returns to warmup from any of them; `!mix_start` jumps straight to the match on the current teams.

---

## Phases

| Phase | `MatchState` | What happens | Ends when |
|-------|--------------|--------------|-----------|
| Warmup | `Warmup` | Players type `!ready` | Enough players are ready — [Ready-up](#ready-up) |
| Map vote | `MapVoting` | Everyone gets the **Vote for map** menu | `DefaultVoteTimeSeconds` pass — [Maps](Maps#map-vote) |
| Map change | `MapLoading` | The winning map loads 5 s after the vote | The map has loaded |
| Second ready-up | `MapChosen` | Everyone types `!ready` again. Captains are drawn 30 s in | Enough players are ready |
| Team picking | `PickingTeam` | Captains take turns to pick | `MinimumReadyPlayers` players are picked, captains included |
| Knife round | `KnifeRound` | One round, knives only | A team wins it. A timed-out or drawn round goes to a random team |
| Starting side | `PickingStartingSide` | The winning captain picks **Stay** or **Switch** | A side is picked, or 30 s pass: Stay |
| Match | `Match` | MR12 with overtime | The match ends, or a team surrenders |
| Timeout | `Timeout` | The match is paused for one team | `TimeoutDurationSeconds` pass |
| Match end | `Ended` | The final scoreboard | 10 s pass: the map reloads into warmup |

`Reset` is the dead end a map vote with no maps left leads to — [Troubleshooting](Troubleshooting#match-flow).

A surrender returns to warmup 10 s after the vote passes. A map vote started by `!rtv` returns to warmup on the new map, not to the second ready-up.

---

## Ready-up

Warmup and the second ready-up both end when `MinimumReadyPlayers` players are ready. With `RequireAllConnectedPlayersToBeReady` on, and more than that connected, everyone connected must be ready — spectators and bots too.

| Connected | `RequireAllConnectedPlayersToBeReady` | Ready needed |
|-----------|---------------------------------------|--------------|
| 8 | either | 10 — the match cannot start |
| 12 | `true` | 12 — then 10 are picked to play |
| 12 | `false` | 10 |

Ready status shows in chat, in the centre of the screen and, optionally, as a scoreboard tag — [Configuration](Configuration#ready-up). A player who leaves loses their ready mark. With `TestMode` on, bots count as ready.

---

## Captains

Each team gets one captain before team picking, filled in this order:

1. An admin's `!captain <t|ct>`, or **Captains** in `!mix`, which replaces whoever holds the slot.
2. A player's `!volunteer_captain <t|ct>`, while the slot is free and `AllowVolunteerCaptains` is on.
3. A random draw 30 s into the second ready-up, or when team picking starts if that comes first. Players are preferred over bots.

Both are announced in chat every `ChatAnnouncementTimers.CaptainsAnnouncements` until team picking, which renames the teams after them. `DisableCaptains` removes captains, and team picking with them.

| A captain who leaves during | Is replaced by |
|------------------------------|----------------|
| The second ready-up, the knife round, a timeout | A teammate, or a random draw |
| Team picking | Nobody: the mix resets to warmup. `ResetOnCaptainLeave: false` draws a replacement and picking carries on |
| The starting-side choice | Nobody: the sides stay |

---

## Team picking

A coin toss decides which captain picks first; they then pick one player at a time, in turn, from the **Pick CT teammate** / **Pick T teammate** menu.

- Players wait in spectator until picked (`MovePlayersToSpecDuringTeamPicking`).
- A captain who does not pick within `PickTimeoutSeconds` gets a random player, after a warning 30 s before.
- A bot captain picks at random, straight away.
- Picking stops at `MinimumReadyPlayers` players. Anyone left over watches from spectator.

`SkipTeamPicking` keeps players on the teams they joined instead. With `MoveOverflowPlayersToSpec`, each team keeps half of `MinimumReadyPlayers` and the rest go to spectator.

---

## Knife round and starting side

The knife round has no money, no pistols and a 1:55 round clock. Captains cannot change team during it.

| `DisableCaptains` | Who picks the starting side |
|-------------------|-----------------------------|
| `false` | The winning captain, from the **Choose starting side** menu or with `!stay` / `!switch`. 30 s, then Stay |
| `true` | The whole winning team votes, menu or `!stay` / `!switch`. 30 s, or until everyone has voted. More Switch than Stay votes swaps the sides; anything else keeps them |

A bot captain always switches. `SkipKnifeRoundWhenPickingAndCaptainsDisabled` skips both the knife round and the vote.

---

## Leaving and joining

| Event | Phase | What happens |
|-------|-------|--------------|
| A player leaves | Any | Their ready mark and vote are dropped. Votes in progress are re-counted |
| A player leaves | Set by `PlayerLeavePunishment.Sensitivity` | Banned after `WaitBeforePunishmentSeconds`, if `PunishPlayerLeaves` is on and they do not return — [Configuration](Configuration#playerleavepunishment) |
| Too many leave | All but warmup, the map change and the second ready-up | Reset to warmup after `GracePeriodSeconds`, if `AutoResetOnLeave` is on — [Configuration](Configuration#autoresetonleave) |
| A player joins | Warmup, map vote, second ready-up | Placed on the smaller team. During a map vote they get the menu too |
| A player joins | Team picking | Waits in spectator and can be picked |
| A player joins | Knife round on | Lands in spectator. Can join a team holding fewer than half of `MinimumReadyPlayers` |

`PreventNotPickedPlayersFromJoiningOngoingMatch` kicks that last joiner instead — including a player who left the match and is coming back.

---

## Skipping phases

| Goal | Setup |
|------|-------|
| Play the current map | `SkipMapVoting: true` |
| Keep the teams players joined, with captains and a knife round | `SkipTeamPicking: true` |
| No captains: teams as they stand, knife round, team side vote | `DisableCaptains: true` |
| Teams as they stand, straight into the match | `DisableCaptains`, `SkipTeamPicking` and `SkipKnifeRoundWhenPickingAndCaptainsDisabled` all `true` |
| One match now, on the current teams | `!mix_start` |

---

## cfg files

Each phase runs a file from `csgo/cfg/mixscrims/`. Edit them to change the game rules; MixScrims only runs them.

| File | Runs | Sets |
|------|------|------|
| `match_base.cfg` | Once per map, in warmup | Every match rule no other file changes: halftime, overtime (MR3), economy |
| `warmup.cfg` | Warmup and the second ready-up | Endless warmup, free weapons, all-talk |
| `teampick.cfg` | Team picking | Ends warmup. The round stays paused while captains pick |
| `knife_round.cfg` | Knife round | Knives and armour only, 1:55 round |
| `match_start.cfg` | Match start | MR12, $800 start money, friendly fire |
| `staging_overrides.cfg` | Warmup, with `TestMode` on | Fills the server to 10 with bots |
| `production_overrides.cfg` | Warmup, with `TestMode` off | Kicks all bots |

A missing file leaves the previous phase's settings in place.
