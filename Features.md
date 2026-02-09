MixScrims provides a complete suite of features for running professional-quality PUG matches on your CS2 server.

## Core Features

### Full In-Game Match Management
Everything is managed directly on the server through chat commands and menus. No external panels, websites, or third-party services required. Players can start, manage, and complete matches entirely within the game.

### Automated Match Flow
The plugin handles the entire match lifecycle automatically:
- **Warmup** - Players join and ready up
- **Map Voting** - Democratic map selection
- **Captain Selection** - Random or manual captain assignment
- **Team Picking** - Captains alternate picking players
- **Knife Round** - Determine starting sides
- **Competitive Match** - Full CS2 competitive rules

Each phase transitions smoothly to the next, with clear announcements and instructions for players.

### Team Timeout System
Teams can call tactical timeouts during matches:
- Requires majority team vote to activate
- Configurable number of timeouts per team (default: 3)
- Adjustable timeout duration (default: 60 seconds)
- Vote initiated with `!timeout` or `!pause` command
- Prevents abuse through voting system

### Surrender System
Teams can vote to end the match early:
- Requires majority team vote
- Ends match immediately if passed
- Useful for unbalanced matches or when players need to leave
- Initiated with `!surrender` or `!ff` command

### Player Leave Punishment
Discourage match abandonment with automatic punishment:
- Configurable sensitivity levels (match only, knife round+, team picking+)
- Grace period before punishment applies (default: 5 minutes)
- Customizable ban commands and durations
- Helps maintain match integrity
- See [Configuration](Configuration#player-leave-punishment-configuration) for details

### Discord Integration
Keep your community informed with webhook notifications:
- Send invites when server needs more players
- Configurable webhook messages with role mentions
- Server connect info included automatically
- Cooldown system prevents spam (default: 5 minutes)
- Multiple webhook support for different Discord servers/channels
- Initiated with `!invite` or `!inv` command

### Map Voting System
Democratic map selection with smart features:
- All ready players vote for preferred map
- Configurable voting duration (default: 30 seconds)
- Players can change votes with `!revote` command
- Recent maps excluded from voting (configurable)
- Supports both official and workshop maps
- Vote results announced in real-time

### Captain System
Flexible team leader selection:
- **Random Selection** - System picks two captains automatically
- **Manual Selection** - Admins choose specific players with `!captain` command
- **Volunteer System** - Players can volunteer with `!volunteer_captain` (if enabled)
- Team names automatically set to captain names
- Can be completely disabled if preferred

### Knife Round
Fair side selection through skill-based competition:
- Knife-only warmup round
- Winning team captain chooses starting side
- Options: `!stay` to keep sides or `!switch` to swap
- Menu-based selection available
- Creates competitive atmosphere from the start

### Auto-Configuration
Server automatically executes appropriate configs for each phase:
- `warmup.cfg` - Initial warmup and post-map-change warmup
- `teampick.cfg` - Team picking phase
- `knife_round.cfg` - Knife round specific settings
- `match_start.cfg` - Competitive match configuration
- `staging_overrides.cfg` - Test mode additions (bots, etc.)
- `production_overrides.cfg` - Production environment settings

All configs are fully customizable to match your server preferences.

### Highly Configurable
Extensive JSON configuration with options for:
- Match requirements (minimum players, ready requirements)
- Phase control (skip map voting, skip team picking, disable captains)
- Captain selection timing (configurable delay)
- Timeout and surrender settings
- Discord webhook configuration
- Player punishment settings
- Command aliases and permissions
- Map pool management
- Announcement timers (with independent enable/disable toggles)
- And much more...

See the [Configuration](Configuration) page for complete details.

### Multi-Language Support
Built-in localization system:
- English and Portuguese (Brazilian) included
- Easy to add new languages
- Color code support in messages
- Consistent terminology across all phases
- All player-facing text is translatable

See [Localization](Localization) for adding new languages.

### API Contract
Integration support for other plugins:
- `IMixScrims` interface for state monitoring
- Events for match and plugin state changes
- Current state queries
- See [API Integration](API-Integration) for details

## Phase Control Options

MixScrims allows you to customize which phases run:

### Skip Map Voting
Set `SkipMapVoting: true` to bypass map voting and use:
- Random map from pool
- First map in configuration
- Useful for servers that want to set specific maps

### Skip Team Picking
Set `SkipTeamPicking: true` to bypass team picking phase and use:
- Random team assignment
- Players stay on teams they join
- Faster match starts

### Disable Captains
Set `DisableCaptains: true` to remove captain system entirely:
- No captain selection
- Works with or without team picking
- Teams named by side (CT/T) instead of captain names

### Allow Volunteer Captains
Set `AllowVolunteerCaptains: true` to let players volunteer:
- Players use `!volunteer_captain <t/ct>` to volunteer
- Volunteers take priority over random selection
- Must specify which team to captain

## Testing Features

### Test Mode
Enable `TestMode: true` for development and testing:
- Loads staging config with bots
- Lower player requirements
- Detailed logging enabled
- Quick testing of match flow

### Detailed Logging
Enable `DetailedLogging: true` for verbose debug output:
- State transitions logged
- Player actions tracked
- Useful for troubleshooting
- Can be enabled independently of test mode

## Match Quality Features

### FACEIT-Style Damage Control
Enable `FaceitLikeDamageControl: true` for:
- Friendly fire damage reflection
- Prevents intentional team damage
- Mirrors FACEIT competitive environment

### Overflow Player Management
Enable `MoveOverflowPlayersToSpec: true` to:
- Automatically move extra players (beyond 10) to spectator
- Keeps team balance
- Prevents overfilled teams

### Ready Requirements
Configure how matches start:
- `MinimumReadyPlayers` - Minimum players needed (default: 10)
- `RequireAllConnectedPlayersToBeReady` - If true, ALL connected players must ready, not just minimum count
- Prevents matches starting with AFK players

---

## Feature Summary Table

| Feature | Configurable | Can Skip | Default State |
|---------|--------------|----------|---------------|
| Match Management | ✅ Yes | ❌ No | Always Active |
| Warmup/Ready System | ✅ Yes | ❌ No | Always Active |
| Map Voting | ✅ Yes | ✅ Yes | Active |
| Captain Selection | ✅ Yes | ✅ Yes | Active |
| Team Picking | ✅ Yes | ✅ Yes | Active |
| Knife Round | ❌ No | ❌ No | Always Active |
| Competitive Match | ✅ Yes | ❌ No | Always Active |
| Team Timeouts | ✅ Yes | ✅ Yes | Active |
| Surrender Voting | ✅ Yes | ❌ No | Always Active |
| Discord Integration | ✅ Yes | ✅ Yes | Disabled |
| Player Punishment | ✅ Yes | ✅ Yes | Disabled |
| Volunteer Captains | ✅ Yes | ✅ Yes | Disabled |
| Multi-Language | ✅ Yes | ❌ No | Always Active |
| API Contract | ❌ No | ❌ No | Always Active |

---

**Next Steps:**
- Learn about [Match Flow](Match-Flow) to understand phase transitions
- Review [Commands](Commands) for player and admin commands
- Configure features in [Configuration](Configuration)
