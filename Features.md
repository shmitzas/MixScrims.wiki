- [Core Features](#core-features)
  - [Full In-Game Match Management](#full-in-game-match-management)
  - [Automated Match Flow](#automated-match-flow)
  - [Team Timeout System](#team-timeout-system)
  - [Surrender System](#surrender-system)
  - [Vote Kick System](#vote-kick-system)
  - [Player Leave Punishment](#player-leave-punishment)
  - [Auto Reset on Leave](#auto-reset-on-leave)
  - [Discord Integration](#discord-integration)
  - [Map Voting System](#map-voting-system)
  - [Rock the Vote](#rock-the-vote)
  - [Captain System](#captain-system)
  - [Knife Round](#knife-round)
  - [Auto-Configuration](#auto-configuration)
  - [Configuration Options](#configuration-options)
  - [Command System & Permissions](#command-system--permissions)
  - [Chat Announcement System](#chat-announcement-system)
  - [Multi-Language Support](#multi-language-support)
  - [Plugin API](#plugin-api)
- [State Control Options](#state-control-options)
- [Testing Features](#testing-features)
- [Match Quality Features](#match-quality-features)
- [Feature Summary Table](#feature-summary-table)

## Core Features

### Full In-Game Match Management
Everything is managed directly on the server through chat commands and menus. No external
panels, websites, or third-party services required. Players can start, manage, and complete
matches entirely within the game.

### Automated Match Flow
The plugin handles the entire match lifecycle automatically:
- **Warmup** - Players join and ready up
- **Map Voting** - Democratic map selection
- **Captain Selection** - Random or manual captain assignment
- **Team Picking** - Captains alternate picking players
- **Knife Round** - Determine starting sides
- **Competitive Match** - Full CS2 competitive rules

Every transition is automatic. [Match Flow](Match-Flow) lists what each state requires of
players and which server config it execs.

### Team Timeout System
Teams can call tactical timeouts during matches:
- Vote threshold is a configurable fraction of the team, defaulting to `0.8` — "everyone but
  one" on a 5-man team, which is what it always required
- Configurable number of timeouts per team (default: 3)
- Adjustable timeout duration (default: 60 seconds)
- Vote initiated with `!timeout` or `!pause` command
- Tuned through [`TimeoutVote`](Configuration#timeoutvoteconfig-object): `Enabled`,
  `VoteTimeSeconds`, `MinimumVotesRequired`, `VoteThresholdRatio`, `AutoPassTeamSize`

### Surrender System
Teams can vote to end the match early with `!surrender` / `!gg`:
- Vote threshold is a configurable fraction of the team, defaulting to `1.0` — unanimous,
  which is what it always required
- Available during the knife round and the live match
- Ends the match immediately if it passes
- Tuned through [`Surrender`](Configuration#surrenderconfig-object): `Enabled`,
  `VoteTimeSeconds`, `MinimumVotesRequired`, `VoteThresholdRatio`, `AutoPassTeamSize`

### Vote Kick System
Remove disruptive players from an active match through team consensus:
- Available during the Match state by default
- Calling player nominates a teammate for removal
- All other teammates must vote **Yes** to proceed — unanimous agreement required
- A single **No** vote immediately cancels the kick
- Timer-based vote window (configurable via `VoteKickTime`, default: 30 seconds)
- CenterHTML progress overlay updates in real-time after each vote cast
- CT and T teams can run simultaneous, independent votes
- Players cannot initiate a vote against themselves
- Spectators and bots are excluded
- Initiated with `!votekick <name>` or `!vk <name>` command
- Can be disabled via `VoteKick.Enabled: false`
- A consumer plugin may switch the vote server-wide
  ([`SetServerWideVoteKick`](API-Reference#server-wide-vote-kick)), dropping the Match-state and
  same-team restrictions. It then runs in every state except `MapLoading`, `MapChosen`, `Reset`
  and `Ended`, and passes on a ratio of the players present instead of unanimity

### Player Leave Punishment
Discourage match abandonment with automatic punishment:
- Configurable sensitivity levels (match only, knife round+, team picking+)
- Grace period before punishment applies (default: 5 minutes)
- Customizable ban commands and durations
- See [Configuration](Configuration#leavepunishment-object) for details

### Auto Reset on Leave
Ends a match that no longer has the players to finish it, instead of leaving it half-empty:
- Off by default (`AutoResetOnLeave.Enabled`)
- Triggers when the non-bot players across the CT and T rosters together drop below
  `MinimumPlayersRequired` (default: 10). At `0` the check can never trip — MixScrims logs
  a startup warning in that case
- Warns in chat and waits out `GracePeriodSeconds` (default: 30) before acting, so a
  reconnect cancels the reset
- Skipped during Warmup, Map Loading and Map Chosen; active in every other state
- If the last human leaves, the reset is deferred to the next player's join, because an empty
  server hibernates and timers stop firing
- See [Configuration](Configuration#autoresetonleaveconfig-object) for details

### Captain Leaving During Team Picking
A captain who disconnects mid-pick used to strand the ladder:
- `ResetOnCaptainLeave` (default: `true`) resets the mix back to warmup and says so in chat
- Set it to `false` to draw a replacement captain and continue the ladder instead; the mix only
  resets then if no replacement can be found at all
- Applies to team picking only. Captain succession during warmup and mid-match is unchanged

### Pick Timeout
An AFK captain strands the ladder exactly as a disconnected one does, so each pick is bounded:
- `PickTimeoutSeconds` (default: 90) per pick; `0` disables the backstop
- The captain is warned in chat 30 seconds before it fires
- On expiry a random eligible player is picked for them and the ladder continues normally
- The auto-pick goes through the same path a manual pick does, so consumer plugins see an
  ordinary `PlayerPickedForTeam`

### Discord Integration
`!invite` posts to every webhook configured in `discord_config.jsonc`:
- Send invites when server needs more players
- **Rich Discord embeds** with customizable colors, fields, and formatting
- Configurable webhook messages with role mentions
- `{0}` is the only placeholder, and it becomes the number of players still needed. There is no
  `{1}` — a connect address has to be written into the text yourself. See
  [Configuration](Configuration#the-0-placeholder)
- Cooldown system prevents spam (default: 5 minutes)
- Multiple webhook support for different Discord servers/channels
- Configured in separate `discord_config.jsonc` file, and on by default (`EnableDiscordInvites`)
- Initiated with `!invite` or `!inv` command

### Map Voting System
The pool comes from `maps.jsonc` and the vote runs once warmup ends:
- All ready players vote for preferred map
- Configurable voting duration (default: 30 seconds)
- Players can change votes with `!revote` command
- Recent maps automatically excluded from voting (configurable count, default: 2 maps)
- Supports both official and workshop maps
- Individual maps can be taken out of rotation by commenting their entry out in `maps.jsonc`
- Vote results announced in real-time
- Custom display names for map presentation

### Rock the Vote
Players can bring the map vote forward from warmup with `!rtv` / `!rockthevote`:
- Off by default (`Rtv.Enabled`); while off the command does nothing and the
  `!rockthevote` alias is never registered
- Usable during Warmup only
- Needs `Rtv.MinimumPlayersRequired` humans connected (default: 1) before any vote counts
- Passes at `max(MinimumVotesRequired, ceil(humans × VoteThresholdRatio))` Yes votes — half
  the humans on the server by default
- Bots are excluded from both the voter set and the human count
- One vote per player; running the command again answers "already voted"
- A voter who disconnects loses their vote, and the lower threshold is re-checked — which can
  pass the vote there and then
- Passing moves the match to Map Voting, with the running map excluded from the menu
- See [Configuration](Configuration#rtvconfig-object) for details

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
- Round clock running out (or a draw) picks a random winner, so the match never stalls
- Options: `!stay` to keep sides or `!switch` to swap
- Menu-based selection available

### Auto-Configuration
Seven config files ship with the plugin, and the server executes the right one at each stage:
- `warmup.cfg` - Initial warmup and post-map-change warmup
- `teampick.cfg` - Team picking state
- `knife_round.cfg` - Knife round specific settings
- `match_base.cfg` - Match settings no phase config overrides, exec'd once per map load
- `match_start.cfg` - Competitive match configuration
- `staging_overrides.cfg` - Test mode additions (bots, etc.)
- `production_overrides.cfg` - Production environment settings

See [Installation](Installation) for where they go.

### Configuration Options
Extensive JSON configuration with options for:
- Match requirements (minimum players, ready requirements)
- State control (skip map voting, skip team picking, disable captains)
- Timeout count and duration
- Discord webhook configuration
- Player punishment settings
- Command aliases
- Map pool management
- Chat announcement intervals (three independent timers, in seconds — not on/off toggles)
- Ready status display options (scoreboard/center HTML)
- Match access control (prevent unpicked players from joining)

The keys this page leans on most, at their defaults:

```jsonc
{
  "MixScrims": {
    "MinimumReadyPlayers": 10,
    "DefaultVoteTimeSeconds": 30,
    "Timeouts": 3,
    "TimeoutDurationSeconds": 60,
    "SkipMapVoting": false,
    "SkipTeamPicking": false,
    "DisableCaptains": false,
    "SkipKnifeRoundWhenPickingAndCaptainsDisabled": false,
    "FaceitLikeDamageControl": true
  }
}
```

Every key is documented in [Configuration](Configuration#main-configuration).

### Command System & Permissions
Flexible command management with built-in permission support:
- **Permission-Based Access** - Admin commands are gated behind the `managemix` permission
- **Command Aliases** - Multiple aliases per command (e.g., `!r`, `!ready` both work)
- **8 Admin Commands** - Match control, captain assignment, map changes, force ready
- **11 Player Commands** - Ready/unready, voting, RTV, timeouts, surrenders, vote kicks, invites
- **Configurable Aliases** - `Aliases` is the only part of a command you can edit in
  `config.jsonc`. The primary command name cannot be changed there, and the `Permission` key is
  not read at all — each command's permission is fixed in the plugin source. See
  [Commands](Commands#customizing-commands)
- Integrates with Swiftly's permission system

Default admin permission: `managemix` for all administrative commands. Full list in
[Commands](Commands).

### Chat Announcement System
Automated timed reminders keep players informed:
- **Ready Status Announcements** - Periodic updates on who needs to ready
  (configurable interval, default: 30s)
- **Captain Announcements** - Regular reminders during captain selection state
  (configurable interval, default: 30s)
- **Command Reminders** - Helpful reminders about available commands like `!timeout`, `!ready`,
  `!invite` (configurable interval, default: 320s)
- **Per-State Suppression** - Hide individual reminders during specific match states via
  `HideCommandRemindersDuringPhases` (e.g., don't nag about `!ready` during a live match). See
  [Configuration](Configuration#hidecommandremindersduringphases-object).
- **Customizable Intervals** - Each announcement type has independent timing controls
- **Localized Reminders** - Specify which commands to remind about via localization keys
- Automatically pauses when not relevant to current match state

### Multi-Language Support
Built-in localization system:
- English, Lithuanian, Portuguese (Brazilian) and Simplified Chinese included
- Easy to add new languages
- Color code support in messages
- All player-facing text is translatable

See [Localization](Localization) for adding new languages.

### Plugin API
Other Swiftly plugins drive and observe a match through the `IMixScrims` shared interface:
**32 events and 112 methods** (145 callable, counting the inherited `Dispose()`).

**Match control** — read and set the match state, drive every transition, pause with timeouts,
force a surrender, cancel a match, and change to an official or workshop map.

**Teams and players** — set team names, assign captains, manage the picked and playing
rosters, force ready states, kick unpicked players, and hold the punishment queue.

Match states are listed in [Match Flow](Match-Flow#match-states). See
[API Reference](API-Reference#member-index) for every member grouped by category,
[Events](Events) for the event list, and [API Integration](API-Integration) for how the
surface fits together.

## State Control Options

Map voting, team picking, captains and the knife round can each be turned off.

| Setting | Effect |
|---------|--------|
| `SkipMapVoting` | Uses the first configured map, no vote |
| `SkipTeamPicking` | Assigns teams randomly |
| `DisableCaptains` | Teams named by side instead of by captain |
| `AllowVolunteerCaptains` | Players claim a slot with `!volunteer_captain <t/ct>` |
| `SkipKnifeRoundWhenPickingAndCaptainsDisabled` | Starts the match once teams are assigned |

The last one takes effect only when `DisableCaptains` and `SkipTeamPicking` are both true,
and it gives up starting-side selection with it. Defaults and full descriptions are in
[Configuration](Configuration#main-configuration); [Match Flow](Match-Flow) covers what each
state does.

## Testing Features

`TestMode` loads the staging config with bots and lowers player requirements.
`DetailedLogging` adds verbose state and action output. The two are independent — see
[Configuration](Configuration#main-configuration).

## Match Quality Features

### FACEIT-Style Damage Control
Enable `FaceitLikeDamageControl: true` for:
- Same-team bullet, knife and shock damage zeroed
- Prevents intentional team damage
- Mirrors FACEIT competitive environment

It applies in every match state, including the knife round. A consumer plugin that needs
same-team damage to land for a phase of its own — settling a knife round where everyone still
alive is on one team is the usual case — switches it off and back on through
[`SetFaceitLikeDamageControlSuppressed`](API-Reference#damage-control-suppression).

### Overflow Player Management
`MoveOverflowPlayersToSpec` caps each side at `MinimumReadyPlayers / 2` when teams are assigned
automatically, so extra players land in spectator instead of overfilling a team. On by default —
see [Configuration](Configuration#main-configuration).

### Match Access Control
`PreventNotPickedPlayersFromJoiningOngoingMatch` kicks any player who is not on the picked
roster when they join a match that has moved past team picking, so the roster stays as picking
left it. Off by default — see [Configuration](Configuration#main-configuration).

### Ready Status Display
Multiple options for showing player ready states:
- **Scoreboard Display** - Set `ShowReadyStatusInScoreboard: true` to show ready indicators
  next to player names
- **Center HTML Panel** - Set `ShowReadyStatusInCenterHtml: true` for a central ready status widget
- Both can be enabled simultaneously or disabled entirely
- Provides visual feedback during warmup state

### Ready Requirements
Configure how matches start:
- `MinimumReadyPlayers` - Minimum players needed (default: 10)
- `RequireAllConnectedPlayersToBeReady` - If true, ALL connected players must ready, not just
  minimum count
- `AdminCommandsBypassPlayerLimit` - If true, admins can use `!forceready`, `!forceunready`,
  and `!mix_start` even when fewer than `MinimumReadyPlayers` are connected (default: false)
- Prevents matches starting with AFK players

---

## Feature Summary Table

| Feature | Configurable | Can Skip | Default State |
|---------|--------------|----------|---------------|
| Match Management | ✅ Yes | ❌ No | Always Active |
| Warmup/Ready System | ✅ Yes | ❌ No | Always Active |
| Map Voting | ✅ Yes | ✅ Yes | Active |
| Rock the Vote | ✅ Yes | ✅ Yes | Disabled |
| Captain Selection | ✅ Yes | ✅ Yes | Active |
| Team Picking | ✅ Yes | ✅ Yes | Active |
| Knife Round | ✅ Yes | ✅ Yes | Active |
| Competitive Match | ✅ Yes | ❌ No | Always Active |
| Team Timeouts | ✅ Yes | ✅ Yes | Active |
| Surrender Voting | ✅ Yes | ✅ Yes | Active |
| Discord Integration | ✅ Yes | ✅ Yes | Active |
| Player Punishment | ✅ Yes | ✅ Yes | Disabled |
| Auto Reset on Leave | ✅ Yes | ✅ Yes | Disabled |
| Volunteer Captains | ✅ Yes | ✅ Yes | Disabled |
| Match Access Control | ✅ Yes | ✅ Yes | Disabled |
| Ready Status Display | ✅ Yes | ✅ Yes | Active |
| Chat Announcements | ✅ Yes | ✅ Yes | Active |
| Vote Kick | ✅ Yes | ✅ Yes | Active |
| Command System (19 commands) | ✅ Yes | ❌ No | Always Active |
| Multi-Language | ✅ Yes | ❌ No | Always Active |
| Plugin API (112 methods, 32 events) | ❌ No | ❌ No | Always Active |

---

**Next Steps:**
- Learn about [Match Flow](Match-Flow) to understand state transitions
- Review [Commands](Commands) for player and admin commands
- Configure features in [Configuration](Configuration)
