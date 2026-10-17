MixScrims manages matches through a series of distinct states, each with specific purposes and behaviors. Understanding this flow helps you configure the plugin effectively and troubleshoot issues.

## Overview

```
Warmup → Map Voting → Map Loading → Map Chosen → Captain Selection → 
Team Picking → Knife Round → Side Selection → Match → [Timeout/Surrender] → End
```

Some states can be skipped via configuration (see [Features](Features#state-control-options)).

---

## Match States

The full set of values in the `MatchState` enum. These are the exact string names accepted by config keys such as `HideCommandRemindersDuringPhases` (matching is case-insensitive). See the [State Details](#state-details) section below for what each state does.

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

The initial state where players join and prepare for the match.

**What Happens:**
- Players connect to the server
- Players mark themselves ready using `!ready` command
- Server announces ready status periodically (configurable interval)
- Unready players receive reminders
- Match starts when ready requirements are met

**Ready Requirements:**
- Minimum player count must be met (`MinimumReadyPlayers`, default: 10)
- If `RequireAllConnectedPlayersToBeReady` is true: ALL connected players must ready
- If `RequireAllConnectedPlayersToBeReady` is false: Only minimum count needs to ready

**Player Actions:**
- `!ready` / `!r` - Mark yourself ready
- `!unready` / `!u` / `!ur` - Remove ready status
- `!invite` / `!inv` - Send Discord invite (if configured)

**Admin Actions:**
- `!forceready` / `!fr` - Mark all players ready
- `!forceunready` / `!fur` - Mark all players unready
- `!mix_start` / `!start` - Force advance to next state
- `!mix_reset` / `!reset` - Reset match to warmup

**Transitions To:** Map Voting (or Team Picking if `SkipMapVoting` is true)

---

### 2. MAP VOTING

**State:** `MatchState.MapVoting`  
**Skippable:** Yes (`SkipMapVoting` config)

Democratic map selection where players vote for their preferred map.

**What Happens:**
- Voting menu opens for all ready players
- A player who connects while the vote is already running is shown the vote menu too, a couple of seconds after they join
- 30-second voting window (configurable via `DefaultVoteTimeSeconds`)
- Players can change votes using `!revote`
- Real-time vote count displayed
- Map with most votes wins
- Recent maps excluded based on `DisallowVotePreviousMaps` setting

**Available Maps:**
- Every entry in `maps.jsonc` (comment an entry out to take it out of rotation)
- Recently played maps excluded (configurable count)
- The map currently being played is excluded, unless it is the only one left in the pool
- Both official and workshop maps supported

**Player Actions:**
- Vote via menu
- `!revote` / `!rv` - Change vote

**Admin Actions:**
- `!map <mapname>` - Override and change to specific map
- `!maps` - Show voteable maps
- `!maplist_all` - Show all configured maps

**Transitions To:** Map Loading

---

### 3. MAP LOADING

**State:** `MatchState.MapLoading`

Server changes to the selected map.

**What Happens:**
- Server changes to voted map
- Warmup config executed on new map
- Players automatically reconnect
- Brief loading period

**Player Actions:** None (automatic)

**Admin Actions:**
- `!mix_reset` - Cancel and reset to warmup

**Transitions To:** Map Chosen

---

### 4. MAP CHOSEN

**State:** `MatchState.MapChosen`  
**Config:** `warmup.cfg`

Players ready up again after map change.

**What Happens:**
- New map has loaded
- Players must ready up again (same as initial warmup)
- Same ready requirements apply
- Ensures all players loaded successfully

**Player Actions:**
- `!ready` / `!r` - Mark ready on new map
- `!unready` / `!u` / `!ur` - Remove ready status
- `!volunteer_captain <t/ct>` - Volunteer as captain (if enabled)

**Admin Actions:**
- `!forceready` / `!fr` - Mark all ready
- `!mix_start` - Force advance
- `!captain <t/ct>` - Manually select captain

**Transitions To:** Captain Selection (or Team Picking if captains disabled)

---

### 5. CAPTAIN SELECTION

**State:** `MatchState.Warmup` (captains selected during warmup)  
**Skippable:** Yes (`DisableCaptains` config)

Two team captains are chosen to lead their teams.

**What Happens:**
- Two captains selected for CT and T teams
- Selection method depends on configuration:
  - Volunteers take priority (if `AllowVolunteerCaptains` is true)
  - Random selection from ready players (default)
  - Admin manual selection (using `!captain` command)
- Team names set to captain names
- Server announces captains to all players
- Periodic reminders displayed

**Player Actions:**
- `!volunteer_captain <t/ct>` - Volunteer as captain (if enabled)

**Admin Actions:**
- `!captain <t/ct>` - Open menu to manually select captain
- `!mix_start` - Force advance to team picking

**Transitions To:** Team Picking (or Knife Round if `SkipTeamPicking` is true)

---

### 6. TEAM PICKING

**State:** `MatchState.PickingTeam`  
**Config:** `teampick.cfg`  
**Skippable:** Yes (`SkipTeamPicking` config)

Captains alternate picking players for their teams.

**What Happens:**
- All non-captain players moved to spectator
- Random captain picks first
- Captains alternate: CT → T → CT → T...
- Pick menu shows available players
- Players automatically moved to picked team
- Continues until all players assigned
- Extra players moved to spectator (if `MoveOverflowPlayersToSpec` is true)
- Each pick is bounded by `PickTimeoutSeconds` (default: 90). The captain is warned 30 seconds
  before it expires, then a random eligible player is picked for them
- A captain who disconnects here resets the mix by default; set `ResetOnCaptainLeave` to `false`
  to draw a replacement and continue instead

**Picking Order:**
1. Random captain picks first player
2. Other captain picks one player
3. First captain picks one player
4. Continue alternating until complete

**Player Actions:**
- None (captains control via menu)
- Wait in spectator until picked

**Captain Actions:**
- Select players from menu

**Admin Actions:**
- `!mix_reset` - Reset match
- `!mix_start` - Force advance (auto-assigns remaining players)

**Transitions To:** Knife Round (or straight to Match when the knife round is skipped — see below)

---

### 7. KNIFE ROUND

**State:** `MatchState.KnifeRound`  
**Config:** `knife_round.cfg`  
**Skippable:** Yes, but only when all three of `SkipKnifeRoundWhenPickingAndCaptainsDisabled`, `DisableCaptains` and `SkipTeamPicking` are enabled

Knife-only round to determine which team gets to choose starting side.

**What Happens:**
- Match starts with knife-only restrictions
- First round of the match
- Team that wins the round gets to choose starting side
- If the round clock runs out (or the round is drawn), a random team is declared the winner and side selection proceeds as normal
- Winning captain gets side selection menu
- Adds competitive element to match start

**When Skipped:**
- The match starts immediately after teams are assigned
- Side Selection is skipped with it, including the whole-team vote that captainless servers would otherwise get — starting sides are whatever team assignment produced

**Player Actions:**
- Play knife round normally
- Only knives available

**Admin Actions:**
- `!mix_reset` - Reset entire match

**Transitions To:** Picking Starting Side (or Match when skipped)

---

### 8. PICKING STARTING SIDE

**State:** `MatchState.PickingStartingSide`

Winning knife round captain chooses which side to start on.

**What Happens:**
- Winning team's captain receives menu
- Two options available: Stay or Switch
- Stay = Keep current sides
- Switch = Swap to opposite side
- Teams repositioned based on choice
- Match config loaded after selection

**Captain Actions:**
- `!stay` / `!st` - Keep current sides
- `!switch` / `!swap` - Swap sides
- Or select from menu

**Admin Actions:**
- `!mix_reset` - Reset match

**Transitions To:** Match

---

### 9. MATCH

**State:** `MatchState.Match`  
**Config:** `match_start.cfg`

The competitive match state.

**What Happens:**
- Full competitive CS2 match begins
- Standard competitive rules apply
- Team timeouts available
- Surrender voting available
- FACEIT-style damage control (if configured)
- Match runs until completion or admin intervention

**Match Rules:**
- Standard CS2 MR12 format (24 rounds max)
- Win condition: First to 13 rounds
- Overtime available (if configured in match_start.cfg)

**Player Actions:**
- `!timeout` / `!pause` - Call team timeout vote
- `!surrender` / `!gg` - Vote to surrender
- `!votekick <name>` / `!vk <name>` - Call a vote to kick a teammate (unanimous Yes required; any No cancels immediately; CT and T can vote simultaneously)

**Admin Actions:**
- `!mix_reset` - Force reset to warmup
- Standard CS2 admin commands available

**Can Transition To:**
- Timeout (temporary)
- Ended (match completes)
- Surrender (if vote passes)

---

### 10. TIMEOUT

**State:** `MatchState.Timeout`

Team has called a tactical timeout.

**What Happens:**
- Match pauses
- Timeout timer starts (default: 60 seconds)
- Teams can discuss strategy
- Timeout count decremented for calling team
- Match resumes automatically when timeout expires
- Requires team size − 1 Yes votes to initiate

**Timeout Rules:**
- Each team gets 3 timeouts by default (configurable via `Timeouts`)
- Each timeout lasts 60 seconds (configurable via `TimeoutDurationSeconds`)
- Can only be called at round start
- Requires team size − 1 Yes votes (all but one teammate must agree)

**Player Actions:**
- Use timeout period for strategy discussion

**Admin Actions:**
- `!mix_reset` - Force end timeout and reset match

**Transitions To:** Match (returns to match after timeout ends)

---

### 11. SURRENDER

**State:** Match ends → `MatchState.Ended`

Team has voted to surrender the match.

**What Happens:**
- Team initiates surrender vote
- Every player in the team must agree
- Match ends immediately if vote passes
- Opposing team wins
- Match resets to warmup

**Surrender Rules:**
- Unanimous team vote — a single No cancels it
- Ends match immediately
- No score requirements
- Available at any point during match

**Player Actions:**
- `!surrender` / `!ff` - Vote to surrender
- Vote yes/no on team vote

**Admin Actions:**
- `!mix_reset` - Reset match (cancels vote)

**Transitions To:** Ended → Warmup (after reset)

---

### 12. ENDED

**State:** `MatchState.Ended`

Match has completed naturally or via surrender. Set when CS2 raises the end-of-match win panel, which makes it the signal a consumer watches for the clinch. The state is set first, so `MatchStateChanged(Match, Ended)` arrives before `MatchEnded` — which follows immediately with the final scores, while they are still readable.

**What Happens:**
- Match results displayed
- Server returns to warmup after ten seconds
- A player who disconnects in that window is not punished for leaving
- Players can start new match

**Transitions To:** Warmup (automatic reset or admin command)

---

## State Transition Diagram

```
                          ┌─────────────┐
                          │   WARMUP    │◄──────────────┐
                          └──────┬──────┘               │
                                 │                      │
                    ┌────────────▼────────────┐         │
                    │    MAP VOTING           │         │
                    │  (Can Skip)             │         │
                    └────────────┬────────────┘         │
                                 │                      │
                          ┌──────▼──────┐               │
                          │ MAP LOADING │               │
                          └──────┬──────┘               │
                                 │                      │
                          ┌──────▼──────┐               │
                          │ MAP CHOSEN  │               │
                          └──────┬──────┘               │
                                 │                      │
                    ┌────────────▼────────────┐         │
                    │  CAPTAIN SELECTION      │         │
                    │  (Can Disable)          │         │
                    └────────────┬────────────┘         │
                                 │                      │
                    ┌────────────▼────────────┐         │
                    │   TEAM PICKING          │         │
                    │   (Can Skip)            │         │
                    └────────────┬────────────┘         │
                                 │                      │
                          ┌──────▼──────┐               │
                          │ KNIFE ROUND │               │
                          └──────┬──────┘               │
                                 │                      │
                    ┌────────────▼────────────┐         │
                    │ PICKING STARTING SIDE   │         │
                    └────────────┬────────────┘         │
                                 │                      │
                     ┌───────────▼───────────┐          │
                     │       MATCH           │          │
                     │  ┌─────────────────┐  │          │
                     │  │ Team Timeout    │  │          │
                     │  │ Team Surrender  │  │          │
                     │  └─────────────────┘  │          │
                     └───────────┬───────────┘          │
                                 │                      │
                          ┌──────▼──────┐               │
                          │    ENDED    │───────────────┘
                          └─────────────┘
                                 
                   Admin can !mix_reset at any time
                   to return to WARMUP state
```

---

## Configuration Impact on Flow

Different configuration options affect the match flow:

| Configuration | Effect on Flow |
|--------------|----------------|
| `SkipMapVoting: true` | Warmup → Team Picking (skips voting & map loading) |
| `SkipTeamPicking: true` | Captain Selection → Knife Round (random teams) |
| `DisableCaptains: true` | No captain selection state (random or fixed teams) |
| `AllowVolunteerCaptains: true` | Players can volunteer before random selection |
| `PunishPlayerLeaves: true` | Player disconnects trigger punishment in certain states |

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

The event delegate is `event Action<MatchState, MatchState>?`, so both handler arguments are the enum values in that order (old first, new second). Detach with `-=` in your `Unload` — MixScrims does not auto-unsubscribe.

**See Also:**

- [Events](Events) — full event reference (state, ready, captains, map voting, knife, timeout, surrender, vote kick, match end)
- [API Reference](API-Reference) — snapshot queries and presentation suppression
- [Controlling Match Flow](Controlling-Match-Flow) — how a consumer plugin *drives* these transitions, rather than what they are

---

**Related Pages:**
- [Commands](Commands) - Commands available in each state
- [Configuration](Configuration) - Configure state behavior
- [API Reference](API-Reference) - Monitor states programmatically
- [Controlling Match Flow](Controlling-Match-Flow) - Advance states from your own plugin
