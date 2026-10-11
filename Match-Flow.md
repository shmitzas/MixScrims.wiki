- [Overview](#overview)
- [Match States](#match-states)
- [State Details](#state-details)
- [Events Within a State](#events-within-a-state)
- [State Monitoring](#state-monitoring)
- [Related Pages](#related-pages)

MixScrims manages matches through a series of distinct states, each with specific purposes
and behaviors.

## Overview

```
Warmup → Map Voting → Map Loading → Map Chosen → Picking Team →
Knife Round → Picking Starting Side → Match → Ended → Reset

Match ⇄ Timeout
```

The top chain is the happy path. `Timeout` is a real state that `Match` leaves and re-enters
when a team's timeout vote passes — see [section 9](#9-timeout).

Map voting, team picking, captains and the knife round can each be skipped. The settings
that do it, and what each one costs, are in [Configuration](Configuration#main-configuration).

---

## Match States

The full set of values in the `MatchState` enum. These are the exact string names accepted by
config keys such as `HideCommandRemindersDuringPhases` (matching is case-insensitive).
See the [State Details](#state-details) section below for what each state does.

| State | Description |
|-------|-------------|
| `Warmup` | Players readying up |
| `MapVoting` | Voting for map |
| `MapLoading` | Map is loading |
| `MapChosen` | Map loaded, players readying |
| `PickingTeam` | Captains picking teams |
| `KnifeRound` | Knife round active |
| `PickingStartingSide` | Choosing sides after knife |
| `Match` | Competitive match in progress |
| `Timeout` | Team timeout active |
| `Ended` | Match finished, resetting to warmup |
| `Reset` | Match resetting |

---

## State Details

### 1. WARMUP

**State:** `MatchState.Warmup`  
**Config:** `warmup.cfg`

Players join, ready up, and are reminded periodically until the ready requirements are met.
Captains are also chosen here — see [Captain Selection](#captain-selection).

**Ready Requirements:**
- `MinimumReadyPlayers` (default: 10) players must be ready
- With `RequireAllConnectedPlayersToBeReady`, every connected player must ready instead

**Commands:** `!ready`, `!unready`, `!invite`, `!rtv` (when `Rtv.Enabled`) and
`!volunteer_captain` (when `AllowVolunteerCaptains`), plus `!forceready`, `!forceunready`,
`!captain`, `!mix_start` and `!mix_reset` for admins.
See [Commands](Commands).

**Transitions To:** Map Voting (or Team Picking if `SkipMapVoting` is true)

---

### 2. MAP VOTING

**State:** `MatchState.MapVoting`  
**Skippable:** Yes (`SkipMapVoting` config)

Ready players vote for a map from a menu. The window is 30 seconds by default
(`DefaultVoteTimeSeconds`) and the map with the most votes wins. A player who connects
mid-vote is shown the menu a couple of seconds after joining.

**Available Maps:**
- Only maps with `CanBeVoted: true` are included
- Recently played maps excluded (`DisallowVotePreviousMaps`)
- The map currently being played is excluded, unless it is the only one left in the pool
- Both official and workshop maps supported

**Commands:** `!revote` changes a vote; `!map`, `!maps` and `!maplist_all` for admins.
See [Commands](Commands).

**Transitions To:** Map Loading

---

### 3. MAP LOADING

**State:** `MatchState.MapLoading`

The server changes to the voted map, players reconnect, and `warmup.cfg` is executed on the
new map. Nothing is required of players.

**Commands:** `!mix_start` and `!mix_reset` for admins — the latter cancels and returns to
warmup. See [Commands](Commands).

**Transitions To:** Map Chosen

---

### 4. MAP CHOSEN

**State:** `MatchState.MapChosen`  
**Config:** `warmup.cfg`

Players ready up again on the new map under the same requirements as warmup, which confirms
everyone loaded successfully.

**Commands:** `!ready`, `!unready` and `!volunteer_captain`, plus `!forceready`,
`!forceunready`, `!mix_start` and `!captain` for admins. See [Commands](Commands).

**Transitions To:** Picking Team (captains are assigned first unless `DisableCaptains` is set)

---

### 5. PICKING TEAM

**State:** `MatchState.PickingTeam`  
**Config:** `teampick.cfg`  
**Skippable:** Yes (`SkipTeamPicking` config)

Captains alternate picking players. Non-captains wait in spectator until picked, and the
match stays paused for the whole draft. Picking opens a few seconds after the round
restarts, so nobody picks over a round that is still ending.

**Picking Order:** a random captain picks first, then the two alternate until every player
in the pool is assigned. `MoveOverflowPlayersToSpec` has no effect on a draft — it caps
rosters only on the `SkipTeamPicking` path, described in
[Configuration](Configuration#overflow-players).

**Commands:** captains pick from a menu; `!mix_reset` for admins. `!mix_start` does **not**
work here — it is accepted only in Warmup, MapChosen and MapLoading, because past picking the
rosters are sealed. See [Commands](Commands).

**Transitions To:** Knife Round, or straight to Match when the knife round is skipped

---

### 6. KNIFE ROUND

**State:** `MatchState.KnifeRound`  
**Config:** `knife_round.cfg`  
**Skippable:** Yes, but only when all three of `SkipKnifeRoundWhenPickingAndCaptainsDisabled`,
`DisableCaptains` and `SkipTeamPicking` are enabled

A knife-only round decides which team picks the starting side. If the round clock runs out,
or the round is drawn, a random team is declared the winner so the match never stalls.

**When Skipped:** the match starts immediately after teams are assigned. Side selection goes
with it, including the whole-team vote captainless servers would otherwise get — starting
sides are whatever team assignment produced.

**Commands:** `!surrender` is allowed here; `!mix_reset` for admins.
See [Commands](Commands).

**Transitions To:** Picking Starting Side (or Match when skipped)

---

### 7. PICKING STARTING SIDE

**State:** `MatchState.PickingStartingSide`

The winning captain chooses whether to keep the current sides or swap. Teams are
repositioned on that choice and the match config is loaded afterwards.

**Commands:** `!stay`, `!switch`, or the menu; `!mix_reset` for admins.
See [Commands](Commands).

**Transitions To:** Match

---

### 8. MATCH

**State:** `MatchState.Match`  
**Config:** `match_start.cfg`

The competitive match. Timeouts, surrender votes and vote kicks are all available, and
FACEIT-style damage control applies when configured.

**Match Rules:**
- Round limit is whatever `mp_maxrounds` is set to in `match_start.cfg`; the shipped file sets
  `24`, the standard MR12 format
- Win condition follows from it — first to 13 rounds at `mp_maxrounds 24`
- Overtime available (if configured in `match_start.cfg`)

**Commands:** `!timeout`, `!surrender` and `!votekick`; `!mix_reset` for admins.
See [Commands](Commands).

**Can Transition To:** Timeout, or Ended — on a completed match or a passed surrender vote

---

### 9. TIMEOUT

**State:** `MatchState.Timeout`

The match pauses for the calling team's timeout and resumes automatically when it expires.

**Timeout Rules:**
- Each team gets 3 timeouts by default (`Timeouts`)
- Each one lasts 60 seconds by default (`TimeoutDurationSeconds`)
- Can only be called at round start
- Requires team size − 1 Yes votes — all but one teammate must agree

**Commands:** `!mix_reset` force-ends the timeout and resets the match.
See [Commands](Commands).

**Transitions To:** Match

---

### 10. ENDED

**State:** `MatchState.Ended`

The match has completed naturally or via surrender. Set when CS2 raises the end-of-match win
panel, which makes it the signal a consumer watches for the clinch — see
[Events](Events#match-end) for its ordering against `MatchEnded`.

**What Happens:**
- Match results displayed
- Server returns to warmup after ten seconds
- A player who disconnects in that window is not punished for leaving

**Transitions To:** Reset, then Warmup

---

### 11. RESET

**State:** `MatchState.Reset`

The teardown between one match and the next: plugin state is reset and the current map
reloaded, landing in Warmup. Entered automatically ten seconds after `Ended`, and by
`!mix_reset` from any other state.

**Commands:** `!mix_reset` enters it from anywhere. See [Commands](Commands).

**Transitions To:** Warmup

---

## Events Within a State

Two things players think of as phases are not `MatchState` values.

### Captain Selection

Captains are chosen during `Warmup` and `MapChosen`, not in a state of their own. Volunteers
take priority when `AllowVolunteerCaptains` is set, otherwise selection is random among the
ready players, and an admin can override with `!captain <t/ct>`. Team names are set to the
captain names and announced. Skippable with `DisableCaptains`.

### Surrender

A team votes with `!surrender` / `!gg`, available during `KnifeRound` and `Match`. The vote
is unanimous — a single No cancels it — and a passing vote ends the match immediately,
moving straight to `Ended` with the opposing team as the winner.

---

## State Monitoring

Other plugins can monitor match states via the API:

```csharp
using MixScrims.Contract;

// Signature matches the shipped API — see Events for the full delegate list.
_mixScrims.MatchStateChanged += (MatchState oldState, MatchState newState) =>
{
    Logger.LogInformation($"State: {oldState} -> {newState}");
};
```

The event delegate is `event Action<MatchState, MatchState>?`, so both handler arguments are
the enum values in that order (old first, new second). Detach with `-=` in your `Unload` —
MixScrims does not auto-unsubscribe.

---

## Related Pages

- [Commands](Commands) — every command, and which states accept it
- [Configuration](Configuration) — the settings that skip or reshape these states
- [Events](Events) — full event reference: state, ready, captains, map voting, knife,
  timeout, surrender, vote kick, match end
- [API Reference](API-Reference) — snapshot queries and presentation suppression
- [Controlling Match Flow](Controlling-Match-Flow) — how a consumer plugin *drives* these
  transitions, rather than what they are
