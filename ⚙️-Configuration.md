Configuration is stored in `config.jsonc` (generated on first load).

### Configuration Options

```jsonc
{
  "MixScrims": {
    // Discord webhook configuration for player invites
    "DiscordInviteWebhooks": [
      {
        "Message": "<@&role_id> +{0} players needed ||| `connect {1}`",
        "WebhookUrl": "https://discord.com/api/webhooks/..."
      }
    ],
    
    // Delay between Discord invites (minutes)
    "DiscordInviteDelayMinutes": 5,
    
    // Minimum players required to start match
    "MinimumReadyPlayers": 10,
    
    // Skip team picking phase and use teams as they are at the start of the knife round (useful if you predefine which player plays in which team before the team picking starts)
    "SkipTeamPicking": false,
    
    // Move overflow players  to spectator. By default team limit is 5 players (calculated by MinimumReadyPlayers/2)
    "MoveOverflowPlayersToSpec": true,
    
    // Number of recent maps to exclude from voting
    "DisallowVotePreviousMaps": 2,
    
    // Default voting time for map votes (seconds)
    "DefaultVoteTimeSeconds": 30,
    
    // Timeout duration (seconds)
    "TimeoutDurationSeconds": 60,
    
    // Number of timeouts per team
    "Timeouts": 3,
    
    // Enable test mode (uses staging configs)
    "TestMode": false,

    // Enable verbose (detailed) logging
    "DetailedLogging": true,
    
    // Announcement timer intervals (seconds)
    "ChatAnnouncementTimers": {
      "PlayersReadyStatus": 30,
      "CaptainsAnnouncements": 30,
      "CommandReminders": 320
    },
    
    // Localization keys for command reminders (reminders are configured in language files)
    "CommandRemindersLocalization": [
      "timeout",
      "ready",
      "invite"
    ],
    
    // Enable punishment for players who leave during match
    "PunishPlayerLeaves": false,
    
    // Player leave punishment configuration
    "PlayerLeavePunishment": {
      "ServerCommand": "sw_ban {steamId} {reason} {duration}",
      "BanDurationMinutes": 15,
      "BanReason": "Leaving during a MixScrims match",
      "Sensitivity": 2,
      "WaitBeforePunishmentSeconds": 300
    },
    
    // Allow players to volunteer as captains instead of random selection
    "AllowVolunteerCaptains": false,
    
    // Command configuration (permission and aliases)
    "Commands": {
      "mix_reset": { "Permission": "managemix", "Aliases": ["reset"] },
      "mix_start": { "Permission": "managemix", "Aliases": ["start"] },
      "forceready": { "Permission": "managemix", "Aliases": ["fr"] },
      "captain": { "Permission": "managemix", "Aliases": ["cap", "capt"] },
      "map": { "Permission": "managemix", "Aliases": ["changemap"] },
      "maps": { "Permission": "managemix", "Aliases": ["maplist"] },
      "maplist_all": { "Permission": "managemix", "Aliases": ["allmaps", "maps_all"] },
      "ready": { "Permission": "", "Aliases": ["r"] },
      "unready": { "Permission": "", "Aliases": ["u", "ur"] },
      "revote": { "Permission": "", "Aliases": ["rv"] },
      "timeout": { "Permission": "", "Aliases": ["pause"] },
      "invite": { "Permission": "", "Aliases": ["inv"] },
      "stay": { "Permission": "", "Aliases": ["st"] },
      "switch": { "Permission": "", "Aliases": ["swap"] },
      "volunteer_captain": { "Permission": "", "Aliases": ["volcap", "selfcapt"] }
    },
    
    // Map pool configuration
    "Maps": [
      {
        "MapName": "de_mirage",
        "DisplayName": "Mirage",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_dust2",
        "DisplayName": "Dust2",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_inferno",
        "DisplayName": "Inferno",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_anubis",
        "DisplayName": "Anubis",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_overpass",
        "DisplayName": "Overpass",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_ancient",
        "DisplayName": "Ancient",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_ancient_night",
        "DisplayName": "Ancient Night",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_nuke",
        "DisplayName": "Nuke",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      },
      {
        "MapName": "de_vertigo",
        "DisplayName": "Vertigo",
        "WorkshopId": "",
        "CanBeVoted": true,
        "IsWorkshopMap": false
      }
    ]
  }
}
```

### Map Configuration

Each map entry supports:

| Property | Type | Description |
|----------|------|-------------|
| `MapName` | string | Technical map name (e.g., "de_dust2") |
| `DisplayName` | string | Friendly display name (e.g., "Dust2") |
| `WorkshopId` | string | Workshop ID if workshop map |
| `CanBeVoted` | bool | Can be voted for in map voting |
| `IsWorkshopMap` | bool | Whether it's a workshop map |

### Player Leave Punishment Configuration

The plugin can automatically punish players who leave during critical match phases to discourage abandonment.

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `PunishPlayerLeaves` | bool | `false` | Enable/disable punishment system |
| `ServerCommand` | string | `sw_ban {steamId} {reason} {duration}` | Command template to execute |
| `BanDurationMinutes` | int | `15` | Duration of punishment in minutes |
| `BanReason` | string | `Leaving during a MixScrims match` | Reason displayed to player |
| `Sensitivity` | int | `2` | When punishment triggers (0-2) |
| `WaitBeforePunishmentSeconds` | int | `300` | Grace period before punishment applies (5 minutes) |

#### Sensitivity Levels

- **0 (Lowest)** - Only punish during active match
  - `Match` - Competitive match is in progress
  - `Timeout` - Team timeout is active
- **1 (Medium)** - Punish during knife round, side selection, and match
  - `KnifeRound` - Knife round phase
  - `PickingStartingSide` - Winner choosing sides
  - `Match` - Competitive match is in progress
  - `Timeout` - Team timeout is active
- **2 (Highest)** - Punish during team picking, knife round, side selection, and match
  - `PickingTeam` - Captains picking players
  - `KnifeRound` - Knife round phase
  - `PickingStartingSide` - Winner choosing sides
  - `Match` - Competitive match is in progress
  - `Timeout` - Team timeout is active

#### Grace Period

The `WaitBeforePunishmentSeconds` setting provides a grace period before punishment is applied. This allows players who accidentally disconnect or have brief connection issues to rejoin without being punished. Default is 300 seconds (5 minutes).

- If a player disconnects and doesn't return within the grace period, they will be punished
- The grace period only applies if punishment is enabled and sensitivity conditions are met
- Useful to avoid punishing players with temporary connection issues

#### Command Variables

The `ServerCommand` supports these placeholders:
- `{steamId}` - Player's SteamID64
- `{reason}` - Configured ban reason
- `{duration}` - Ban duration in minutes

**Example commands:**
```jsonc
// Swiftly ban command
"ServerCommand": "sw_ban {steamId} {reason} {duration}"

// CSS ban command
"ServerCommand": "css_ban {steamId} {duration} {reason}"

// Custom command
"ServerCommand": "custom_punish {steamId} {duration}"
```

### Discord Webhook Variables

The Discord message supports these variables:
- `{0}` - Number of players needed
- `{1}` - Server connection command (auto-populated)
