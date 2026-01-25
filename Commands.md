### Player Commands

All player commands support aliases defined in the configuration.

| Command | Aliases | Description | Available During |
|---------|---------|-------------|------------------|
| `!ready` | `!r` | Mark yourself as ready to start | Warmup, Map Chosen |
| `!unready` | `!u`, `!ur` | Mark yourself as not ready | Warmup, Map Chosen |
| `!revote` | `!rv` | Change your map vote | Map Voting |
| `!timeout` | `!pause` | Call a team timeout (requires team vote) | Match |
| `!invite` | `!inv` | Send Discord invite to get more players | Anytime |
| `!volunteer_captain` | `!volcap`, `!selfcapt` | Volunteer to be captain (if enabled) | Warmup, Map Chosen |
| `!stay` | `!st` | Keep current sides after knife round | Picking Starting Side |
| `!switch` | `!swap` | Switch sides after knife round | Picking Starting Side |

#### Command Details

**`!ready` / `!r`**
- Marks you as ready to participate in the match
- Server announces when players ready up
- Match proceeds when minimum players are ready
- Periodic reminders sent to unready players

**`!unready` / `!u` / `!ur`**
- Removes your ready status
- Use if you need to step away temporarily

**`!revote` / `!rv`**
- Opens the map voting menu again during voting phase
- Change your vote before time expires
- Previous vote is automatically removed

**`!timeout` / `!pause`**
- Initiates a team vote for timeout
- Requires majority of team to agree
- Teams have 3 timeouts by default (configurable)
- Timeout lasts 60 seconds by default (configurable)
- Can be called at start of any round during match

**`!invite` / `!inv`**
- Sends webhook message to configured Discord channels
- Has cooldown to prevent spam (5 minutes default)
- Shows how many players needed
- Only works if server is not full

**`!volunteer_captain` / `!volcap` / `!selfcapt`**
- Volunteer yourself as a team captain
- Usage: `!volunteer_captain <t/ct>` or `!volcap ct` or `!selfcapt t`
- Only works if `AllowVolunteerCaptains` is enabled in config
- Must specify which team (CT or T) you want to captain for
- Available during Warmup, Map Loading, or Map Chosen state before automatic captain selection

**`!stay` / `!st`**
- Winning knife round captain keeps current team sides
- Only available to winning captain
- Alternative to menu selection

**`!switch` / `!swap`**
- Winning knife round captain swaps team sides
- Only available to winning captain
- Alternative to menu selection

---

### Admin Commands

Admin commands require the `managemix` permission.

| Command | Aliases | Permission | Description |
|---------|---------|------------|-------------|
| `!mix_reset` | `!reset` | `managemix` | Force reset entire match to warmup |
| `!mix_start` | `!start` | `managemix` | Force start match (skip to knife round) |
| `!forceready` | `!fr` | `managemix` | Mark all players as ready |
| `!captain <t/ct>` | `!cap`, `!capt` | `managemix` | Open menu to select team captain |
| `!map <mapname>` | `!changemap` | `managemix` | Change to specified map |
| `!maps` | `!maplist` | `managemix` | List all voteable maps |
| `!maplist_all` | `!allmaps`, `!maps_all` | `managemix` | List all configured maps |

#### Admin Command Details

**`!mix_reset` / `!reset`**
- Immediately resets the entire match state
- Returns to warmup phase
- Clears all team assignments and votes
- Changes map to default (de_mirage)
- Use when match needs to restart

**`!mix_start` / `!start`**
- Bypasses warmup and ready checks
- Immediately starts team picking/knife round
- Use when enough players are present but not readied

**`!forceready` / `!fr`**
- Marks all connected players as ready
- Advances match to next phase
- Only works in Warmup or Map Chosen states

**`!captain <t/ct>` / `!cap` / `!capt`**
- Opens menu to manually select captain for specified team
- Usage: `!captain ct` or `!captain t`
- Shows list of available players
- Only works during Map Chosen state

**`!map <mapname>` / `!changemap`**
- Immediately changes to specified map
- Usage: `!map mirage` or `!map de_mirage`
- Map must be in configuration
- Resets match state on map change

**`!maps` / `!maplist`**
- Shows maps that can currently be voted for
- Excludes recently played maps (based on config)

**`!maplist_all` / `!allmaps` / `!maps_all`**
- Shows all maps in configuration
- Includes non-voteable maps
