# MixScrims Match Flow Testing Guide

## Pre-Testing Setup

### Required Configuration
1. Set `MinimumReadyPlayers = 4` (for easier testing with bots)
2. Set `DetailedLogging = true` (monitor console for issues)
3. Have at least 4 players/bots available

### Quick Bot Setup
```
bot_add_ct
bot_add_ct
bot_add_t
bot_add_t
```

---

## Test Scenario 1: Default Flow (All Features Enabled)

**Config:**
```json
{
  "SkipTeamPicking": false,
  "SkipMapVoting": false,
  "DisableCaptains": false,
  "MinimumReadyPlayers": 4
}
```

### Steps:

1. **Warmup Phase**
   - [ ] Server starts in warmup
   - [ ] Type `!ready` with each player
   - [ ] Check: Ready counter shows [X/4]
   - [ ] Check: After 4 ready, map voting starts

2. **Map Voting Phase**
   - [ ] Map voting menu appears for all players
   - [ ] Vote for different maps
   - [ ] Check: Chat shows "[Player] voted for [Map] [X votes]"
   - [ ] Wait for vote timer to expire
   - [ ] Check: Winning map announced with vote count
   - [ ] Check: Map changes to voted map

3. **Map Chosen Phase (After Map Load)**
   - [ ] Players spawn in warmup
   - [ ] Check: After 30s, captains are announced
   - [ ] Check: "CT Captain is [Player]" and "T Captain is [Player]"
   - [ ] Type `!ready` with each player again
   - [ ] Check: Team picking starts when all ready

4. **Team Picking Phase**
   - [ ] Check: One captain gets picking menu
   - [ ] Check: Menu shows available players
   - [ ] Captain picks a player
   - [ ] Check: Picked player moves to captain's team
   - [ ] Check: Other captain's turn announced
   - [ ] Continue until all picked
   - [ ] Check: Knife round starts automatically

5. **Knife Round Phase**
   - [ ] Check: "Knife round started!" message
   - [ ] Check: Only knives available
   - [ ] Win the knife round with one team
   - [ ] Check: Winning team captain gets menu
   - [ ] Check: Menu shows "Switch" and "Stay" options

6. **Side Selection**
   - [ ] Captain selects "Switch" or "Stay"
   - [ ] Check: Choice announced in chat
   - [ ] Check: Teams swap if "Switch" selected
   - [ ] Check: Match starts automatically

7. **Match Phase**
   - [ ] Check: Match config loads (mp_restartgame, etc.)
   - [ ] Check: Teams are in correct sides
   - [ ] Play a few rounds
   - [ ] Test `!timeout` command
   - [ ] Check: Timeout countdown works
   - [ ] Test `!surrender` voting
   - [ ] Finish or surrender the match

---

## Test Scenario 2: SkipMapVoting = true

**Config:**
```json
{
  "SkipMapVoting": true,
  "SkipTeamPicking": false,
  "DisableCaptains": false
}
```

### Steps:

1. **Warmup Phase**
   - [ ] All players ready up
   - [ ] Check: Map voting is **skipped**
   - [ ] Check: State goes to `MapChosen` immediately
   - [ ] Check: **Current map stays loaded** (no map change)
   - [ ] Check: Team picking starts after 30s + all ready

2. **Continue Normal Flow**
   - [ ] Follow steps 4-7 from Scenario 1

**Expected:** No map voting, current map used, proceeds to team picking.

---

## Test Scenario 3: SkipTeamPicking = true

**Config:**
```json
{
  "SkipMapVoting": false,
  "SkipTeamPicking": true,
  "DisableCaptains": false
}
```

### Steps:

1. **Map Voting**
   - [ ] Follow steps 1-3 from Scenario 1

2. **Team Assignment (Auto)**
   - [ ] All players ready up
   - [ ] Check: Team picking is **skipped**
   - [ ] Check: Players stay on current teams (CT/T)
   - [ ] Check: Captains preserved if already assigned
   - [ ] Check: Overflow players moved to spec (if `MoveOverflowPlayersToSpec = true`)
   - [ ] Check: Knife round starts immediately

3. **Continue Normal Flow**
   - [ ] Follow steps 5-7 from Scenario 1

**Expected:** No interactive picking, players distributed by current team position.

---

## Test Scenario 4: DisableCaptains = true

**Config:**
```json
{
  "SkipMapVoting": false,
  "SkipTeamPicking": false,
  "DisableCaptains": true
}
```

### Steps:

1. **Map Voting**
   - [ ] Follow steps 1-3 from Scenario 1

2. **Map Chosen Phase**
   - [ ] Check: **No captain announcements** after map load
   - [ ] All players ready up
   - [ ] Check: Team picking phase **auto-skips**
   - [ ] Check: Players distributed by current team (MinimumReadyPlayers/2)

3. **Knife Round**
   - [ ] Win knife round with one team
   - [ ] Check: **All winning team players** get side-picking menu
   - [ ] Check: "All winning team players can vote with !stay or !switch - 30 seconds to vote!"
   - [ ] Each winning player types `!stay` or `!switch`
   - [ ] Check: "Your vote for [Choice] has been recorded!"
   - [ ] Wait for all votes or 30s timeout
   - [ ] Check: "Vote results: Switch: X | Stay: Y"
   - [ ] Check: **Most voted option is applied**

4. **Match Phase**
   - [ ] Check: Teams are on correct sides based on vote
   - [ ] Continue match

**Expected:** No captains, team voting for side selection, majority wins.

---

## Test Scenario 5: All Skips Enabled

**Config:**
```json
{
  "SkipMapVoting": true,
  "SkipTeamPicking": true,
  "DisableCaptains": true
}
```

### Steps:

1. **Speed Run Flow**
   - [ ] All players ready in warmup
   - [ ] Check: Map voting **skipped**, current map used
   - [ ] Check: State goes to `MapChosen`
   - [ ] All players ready again
   - [ ] Check: Team picking **skipped**, players stay on teams
   - [ ] Check: Knife round starts immediately
   - [ ] Win knife round
   - [ ] Check: Team voting starts (no captains)
   - [ ] Vote for side
   - [ ] Check: Match starts with voted side

**Expected:** Fastest possible flow to match, minimal user interaction.

---

## Test Scenario 6: Force Commands Validation

**Config:**
```json
{
  "MinimumReadyPlayers": 10
}
```

### Setup:
- Connect **only 6 players/bots** (less than MinimumReadyPlayers)

### Test Commands:

1. **!forceready**
   - [ ] Admin uses `!forceready`
   - [ ] Check: **Error: "Not enough players! Connected: 6/10"**
   - [ ] Check: Command does **not** force ready state
   - [ ] Add 4 more bots
   - [ ] Try `!forceready` again
   - [ ] Check: All players forced ready, flow proceeds

2. **!mix_start**
   - [ ] Remove bots (< 10 players)
   - [ ] Admin uses `!mix_start`
   - [ ] Check: **Error: "Not enough players! Connected: 6/10"**
   - [ ] Check: Knife round does **not** start
   - [ ] Add bots back
   - [ ] Try `!mix_start`
   - [ ] Check: Knife round starts immediately

3. **!forceunready**
   - [ ] With < 10 players
   - [ ] Admin uses `!forceunready`
   - [ ] Check: **Error: "Not enough players! Connected: 6/10"**

**Expected:** All force commands validate minimum player count before execution.

---

## Test Scenario 7: Edge Cases & Combinations

### A. SkipMapVoting + DisableCaptains
- [ ] Current map used
- [ ] No captains announced
- [ ] Team auto-assignment
- [ ] Team voting for sides

### B. Player Disconnect During Picking
- [ ] Start team picking
- [ ] Disconnect a player being picked
- [ ] Check: Plugin handles gracefully
- [ ] Check: No crash/freeze

### C. Captain Disconnect During Side Selection
**With DisableCaptains = false:**
- [ ] Win knife round
- [ ] Disconnect captain before choosing side
- [ ] Check: Timeout or auto-stay applied

**With DisableCaptains = true:**
- [ ] Win knife round
- [ ] Disconnect some voters
- [ ] Check: Votes counted from remaining players
- [ ] Check: Result applied correctly

### D. AllowVolunteerCaptains (if implemented)
- [ ] Players use `!volcap` or `!volunteer_captain`
- [ ] Check: Player becomes captain
- [ ] Check: Works with DisableCaptains = false

### E. RequireAllConnectedPlayersToBeReady
**Set to `true`:**
- [ ] Connect 12 players (MinimumReadyPlayers = 10)
- [ ] Only 10 ready up
- [ ] Check: Flow **does not** start (requires all 12)
- [ ] 11th player ready
- [ ] Check: Still waiting
- [ ] 12th player ready
- [ ] Check: Flow proceeds

**Set to `false`:**
- [ ] Connect 12 players (MinimumReadyPlayers = 10)
- [ ] Only 10 ready up
- [ ] Check: Flow **starts** immediately

---

## Test Scenario 8: Admin Commands

### Test Each Command:

1. **!mix_reset** or **!reset**
   - [ ] During any state
   - [ ] Check: Plugin resets to warmup
   - [ ] Check: All lists cleared (ready, picked, playing)

2. **!captain [player]** (admin)
   - [ ] Use during MapChosen state
   - [ ] Check: Player set as captain
   - [ ] Check: Team picking uses assigned captain

3. **!map [mapname]** or **!changemap**
   - [ ] Admin changes map manually
   - [ ] Check: Map loads correctly

4. **!maps** or **!maplist**
   - [ ] Check: Shows votable maps

5. **!maplist_all** or **!allmaps**
   - [ ] Check: Shows all configured maps (including non-votable)

---

## Test Scenario 9: Player Commands

### During Warmup/MapChosen:
1. **!ready** / **!r**
   - [ ] Player becomes ready
   - [ ] Check: Counter updates

2. **!unready** / **!u** / **!ur**
   - [ ] Player becomes unready
   - [ ] Check: Counter updates

### During Map Voting:
3. **!revote** / **!rv**
   - [ ] Change vote to different map
   - [ ] Check: Vote count updates

### During Match/Knife:
4. **!timeout** / **!pause**
   - [ ] Team votes for timeout
   - [ ] Check: Requires majority
   - [ ] Check: Timeout starts next round
   - [ ] Check: Countdown works

5. **!surrender** / **!gg**
   - [ ] Team votes to surrender
   - [ ] Check: Requires majority
   - [ ] Check: Match resets after surrender

### During Side Selection:
6. **!stay** / **!st**
   - [ ] Captain uses (DisableCaptains = false)
   - [ ] Check: Teams stay
   - [ ] Or all winning players vote (DisableCaptains = true)

7. **!switch** / **!swap**
   - [ ] Captain uses (DisableCaptains = false)
   - [ ] Check: Teams swap
   - [ ] Or all winning players vote (DisableCaptains = true)

### Anytime (if enabled):
8. **!invite** / **!inv**
   - [ ] Check: Discord webhook sent
   - [ ] Check: Cooldown (DiscordInviteDelayMinutes) enforced

9. **!volunteer_captain** / **!volcap** / **!selfcapt**
   - [ ] If AllowVolunteerCaptains = true
   - [ ] Check: Player becomes captain

---

## Test Scenario 10: Configuration Edge Cases

### A. MinimumReadyPlayers = Odd Number (e.g., 5)
- [ ] 5 players ready
- [ ] Check: Team picking works
- [ ] Check: Teams are balanced (2v3 or 3v2)
- [ ] Check: Overflow handling if MoveOverflowPlayersToSpec = true

### B. DisallowVotePreviousMaps
**Set to `2`:**
- [ ] Vote and play on `de_mirage`
- [ ] Reset and vote again
- [ ] Check: `de_mirage` not available
- [ ] Play on `de_dust2`
- [ ] Reset and vote again
- [ ] Check: Both `de_mirage` and `de_dust2` not available
- [ ] Play on `de_inferno`
- [ ] Reset and vote again
- [ ] Check: `de_mirage` becomes available again (oldest removed)

### C. DefaultVoteTimeSeconds
- [ ] Set to `10` seconds
- [ ] Start map voting
- [ ] Check: Vote closes after 10 seconds

### D. Timeouts Configuration
**Set `Timeouts = 2`:**
- [ ] Call timeout twice
- [ ] Check: Both work
- [ ] Try 3rd timeout
- [ ] Check: "Your team has 0/2 timeouts remaining!"

### E. TimeoutDurationSeconds
**Set to `30`:**
- [ ] Call timeout
- [ ] Check: Lasts 30 seconds
- [ ] Check: Countdown shows remaining time

---

## Test Scenario 11: Announcement Timer Configuration

### Test Disabling Individual Timers

**Config:**
```json
{
  "EnableReadyStatusAnnouncementTimer": false,
  "EnableCaptainAnnouncementTimer": false,
  "EnableCommandRemindersTimer": false
}
```

### Steps:

1. **Verify Announcements Disabled**
   - [ ] Start server and enter warmup
   - [ ] Wait for configured timer intervals
   - [ ] Check: No ready status announcements appear
   - [ ] Check: No captain announcements appear (during team pick)
   - [ ] Check: No command reminder announcements appear

2. **Re-enable Individual Timers**
   - [ ] Set `EnableReadyStatusAnnouncementTimer: true`
   - [ ] Reload config or restart
   - [ ] Check: Ready status announcements now work
   - [ ] Check: Other timers still disabled

### Test Captain Selection Delay

**Config:**
```json
{
  "CaptainSelectionDelaySeconds": 10
}
```

### Steps:

1. **Test Shorter Delay**
   - [ ] Complete map voting/loading
   - [ ] Enter MapChosen state after warmup
   - [ ] Check: Captains announced after 10 seconds (not 30)
   - [ ] Check: "Selecting captains in X seconds" countdown works

2. **Test Zero Delay**
   - [ ] Set `CaptainSelectionDelaySeconds: 0`
   - [ ] Enter MapChosen state
   - [ ] Check: Captains selected immediately
   - [ ] Check: No countdown messages appear

3. **Test Long Delay**
   - [ ] Set `CaptainSelectionDelaySeconds: 60`
   - [ ] Enter MapChosen state
   - [ ] Check: 60-second countdown starts
   - [ ] Check: Captains selected after full countdown

---

## Test Scenario 12: Localization

### English (en.jsonc)
- [ ] Set server locale to English
- [ ] Check all announcements use English keys
- [ ] Verify new keys:
  - `error.not_enough_players`
  - `announcement.knife_round.team_vote_started`
  - `announcement.knife_round.vote_results`
  - `command.side_vote.recorded`

### Portuguese (pt-BR.jsonc)
- [ ] Set server locale to Portuguese
- [ ] Check all announcements use Portuguese translations
- [ ] Verify translated keys work correctly

---

## Test Scenario 13: Performance & Stability

### Stress Tests:
1. **Rapid Ready/Unready**
   - [ ] Spam `!ready` and `!unready` quickly
   - [ ] Check: No crashes or duplicate entries

2. **Quick Captain Picking**
   - [ ] Pick players very quickly in team picking
   - [ ] Check: No double-picks or skipped players

3. **Simultaneous Votes**
   - [ ] All players vote at exact same time (map or side)
   - [ ] Check: All votes counted correctly

4. **Map Change During States**
   - [ ] Admin changes map during team picking
   - [ ] Check: Plugin resets properly
   - [ ] Check: No lingering state issues

---

## Test Scenario 14: Vote Kick System

**Config:**
```json
{
  "VoteKick": {
    "Enabled": true,
    "VoteKickTime": 30
  }
}
```

### Setup:
- Start a match with at least 4 players (real players or bots on the same team)

### Test Cases:

1. **Successful Kick (All Yes)**
   - [ ] Player A uses `!votekick PlayerB` during Match phase
   - [ ] Check: Chat announces vote started and the target name
   - [ ] Check: All teammates (except A and target B) receive YES/NO menu
   - [ ] All eligible voters click YES
   - [ ] Check: CenterHTML progress overlay updates after each vote
   - [ ] Check: After all YES votes, target is kicked from server
   - [ ] Check: Chat confirms kick result

2. **Cancelled by No Vote**
   - [ ] Player A uses `!votekick PlayerB`
   - [ ] One voter clicks NO
   - [ ] Check: Vote immediately cancelled (no waiting for timer)
   - [ ] Check: Chat announces vote failed
   - [ ] Check: Target is **not** kicked
   - [ ] Check: All menus closed for the team

3. **Timer Expiry**
   - [ ] Player A uses `!votekick PlayerB`
   - [ ] Let timer run out without all players voting
   - [ ] Check: Vote fails after `VoteKickTime` seconds
   - [ ] Check: Chat announces vote expired
   - [ ] Check: Target is **not** kicked

4. **Self-Kick Guard**
   - [ ] Player A uses `!votekick PlayerA` (own name)
   - [ ] Check: Error message — cannot kick yourself
   - [ ] Check: No vote started

5. **Wrong Phase Guard**
   - [ ] During Warmup or Team Picking, use `!votekick PlayerB`
   - [ ] Check: Error message — command only available during match
   - [ ] Check: No vote started

6. **Simultaneous CT and T Votes**
   - [ ] Start a vote on CT side against a CT player
   - [ ] Simultaneously start a vote on T side against a T player
   - [ ] Check: Both votes run independently without interfering
   - [ ] Check: Each team sees only their own CenterHTML progress

7. **One Active Vote Per Team**
   - [ ] Start a vote on CT side
   - [ ] While vote is in progress, another CT player tries `!votekick SomeoneElse`
   - [ ] Check: Error message — a vote is already in progress for this team
   - [ ] Check: Second vote is not started

8. **Disabled Config**
   - [ ] Set `VoteKick.Enabled: false`
   - [ ] Reload config/restart plugin
   - [ ] Check: `!votekick` command is unregistered / returns error
   - [ ] Check: `!vk` alias also unavailable

---

## Checklist Summary

After completing all scenarios, verify:

- [ ] **All modifiers work independently**
- [ ] **All modifier combinations work together**
- [ ] **Force commands validate player count**
- [ ] **Captain selection works (enabled/disabled)**
- [ ] **Captain selection delay configurable**
- [ ] **Announcement timers can be toggled independently**
- [ ] **Team voting works (DisableCaptains)**
- [ ] **Map voting/skipping works correctly**
- [ ] **Team picking/skipping works correctly**
- [ ] **Side selection works (captain/team vote)**
- [ ] **All player commands functional (including !votekick / !vk)**
- [ ] **All admin commands functional**
- [ ] **Vote kick: unanimous Yes kicks, single No cancels immediately**
- [ ] **Vote kick: timer expiry fails gracefully**
- [ ] **Vote kick: self-kick guard works**
- [ ] **Vote kick: CT/T votes are independent**
- [ ] **Localization keys display correctly**
- [ ] **No crashes or errors in console**
- [ ] **Edge cases handled gracefully**
- [ ] **Configuration changes respected**
- [ ] **Team picking/skipping works correctly**
- [ ] **Side selection works (captain/team vote)**
- [ ] **All player commands functional**
- [ ] **All admin commands functional**
- [ ] **Localization keys display correctly**
- [ ] **No crashes or errors in console**
- [ ] **Edge cases handled gracefully**
- [ ] **Configuration changes respected**

---

## Console Monitoring

**Watch for these during tests:**
- `DetailedLogging` messages showing flow transitions
- Any `[ERROR]` or `[CRITICAL]` messages
- Null reference exceptions
- State machine stuck messages
- Correct player counts logged
- Correct state transitions logged

---

## Final Verification

Before release, ensure:
1. [ ] All 14 test scenarios pass
2. [ ] No console errors during any test
3. [ ] All translations display correctly
4. [ ] Documentation updated with new features
5. [ ] Config example file updated
6. [ ] Changelog written with all fixes

**Estimated Testing Time:** 1-2 hours for comprehensive coverage
