# 📦 Installation

This guide walks you through installing MixScrims on your Counter-Strike 2 server.

---

## Prerequisites

Before installing MixScrims, ensure you have:

### Required

✅ **Counter-Strike 2 Dedicated Server**
- Windows or Linux supported
- Running CS2 dedicated server software

✅ **SwiftlyS2 Plugin Framework**
- Latest version of [SwiftlyS2](https://github.com/swiftly-solution/swiftly)
- Properly installed and working
- Verify Swiftly is working before proceeding

✅ **.NET 10 Runtime**
- Required by SwiftlyS2
- Usually included with Swiftly installation

### Optional

📱 **Discord Webhook** (for player invites)
- Discord server with webhook access
- Not required for basic functionality

---

## Installation Steps

### Step 1: Download Plugin

**Option A: Download Release (Recommended)**

1. Go to the [Releases page](https://github.com/Shmitzas/MixScrims-SwiftlyS2/releases)
2. Download the latest release ZIP file
3. Extract the ZIP file

**Option B: Build from Source**

See the [Building](Building) page for instructions on building from source.

---

### Step 2: Install Plugin Files

Extract or copy the plugin files to your Swiftly plugins directory:

```
csgo/
└── addons/
    └── swiftlys2/
        ├── configs/
        │   └── plugins/
        │       └── MixScrims/
        │           └── config.jsonc (generated when plugin is loaded)
        └── plugins/
            └── MixScrims/
                ├── MixScrims.dll
                ├── MixScrims.deps.json
                └── resources/
                    ├── exports/
                    │   └── MixScrims.Contract.dll (shared API)
                    └── translations/
                        └── en.jsonc
```

**Directory Structure:**
- Plugin DLL and dependencies in `plugins/MixScrims/`
- Configuration in `configs/plugins/MixScrims/`
- Shared API export in `plugins/MixScrims/resources/exports/`
- Translation files in `plugins/MixScrims/resources/translations/`

---

### Step 3: Install Server Config Files

MixScrims requires CS2 config files for each match phase.

**Create directory:**
```
csgo/
└── cfg/
    └── mixscrims/
        ├── warmup.cfg
        ├── teampick.cfg
        ├── knife_round.cfg
        ├── match_start.cfg
        ├── staging_overrides.cfg
        └── production_overrides.cfg
```

**Config Files Location in Plugin:**
- Included in plugin build at `csgo_configs/`
- Copy these to `csgo/cfg/mixscrims/`

#### Example Config Files

Create these files in `csgo/cfg/mixscrims/`:

**warmup.cfg**
```
// Warmup settings
mp_warmup_start
mp_warmuptime 9999
mp_warmup_pausetimer 1
mp_freezetime 0
sv_alltalk 1
mp_team_timeout_max 0
```

**teampick.cfg**
```
// Team picking settings
mp_freezetime 0
sv_alltalk 1
mp_limitteams 0
mp_autoteambalance 0
```

**knife_round.cfg**
```
// Knife round settings
mp_give_player_c4 0
mp_free_armor 2
mp_startmoney 0
mp_buytime 0
mp_buy_anywhere 0
```

**match_start.cfg**
```
// Competitive match settings
mp_warmup_end
mp_maxrounds 24
mp_overtime_enable 1
mp_overtime_maxrounds 6
mp_startmoney 800
mp_roundtime 1.92
mp_roundtime_defuse 1.92
mp_freezetime 15
mp_buytime 20
mp_team_timeout_max 3
mp_team_timeout_time 60
sv_alltalk 0
```

**staging_overrides.cfg**
```
// Test mode settings
bot_add_ct
bot_add_ct
bot_add_ct
bot_add_ct
bot_add_ct
bot_add_t
bot_add_t
bot_add_t
bot_add_t
bot_add_t
mp_ignore_round_win_conditions 0
```

**production_overrides.cfg**
```
// Production settings
bot_kick
mp_ignore_round_win_conditions 0
```

---

### Step 4: First Server Start

Start your CS2 server with Swiftly loaded.

**What Happens:**
1. Swiftly loads MixScrims plugin
2. Plugin generates default `config.jsonc`
3. Plugin loads translation files
4. Match system initializes in warmup state

**Check Server Console:**
```
[MixScrims] Plugin loaded successfully
[MixScrims] Configuration loaded
[MixScrims] Match state: Warmup
```

---

### Step 5: Configure Plugin

Edit the generated configuration file:

**Config Location:** `csgo/addons/swiftlys2/configs/plugins/MixScrims/config.jsonc`

**Essential Settings to Configure:**

```jsonc
{
  "MixScrims": {
    // Match requirements
    "MinimumReadyPlayers": 10,
    "RequireAllConnectedPlayersToBeReady": true,
    
    // Discord integration (optional)
    "EnableDiscordInvites": true,
    "DiscordInviteWebhooks": [
      {
        "Message": "<@&YOUR_ROLE_ID> +{0} players needed ||| `connect YOUR_IP:PORT`",
        "WebhookUrl": "YOUR_WEBHOOK_URL_HERE"
      }
    ],
    
    // Map pool (customize as needed)
    "Maps": [
      { "MapName": "de_mirage", "DisplayName": "Mirage", "CanBeVoted": true },
      { "MapName": "de_dust2", "DisplayName": "Dust2", "CanBeVoted": true },
      // Add more maps...
    ]
  }
}
```

See [Configuration](Configuration) page for complete configuration details.

---

### Step 6: Set Admin Permissions

Grant admin permissions for managing matches.

**Permission Required:** `managemix`

**Grant Permission (example):**
```
# In server console or RCON
sw_addperm <steamid64> managemix
```

**Verify Permission:**
```
sw_perms <steamid64>
```

Refer to [Swiftly documentation](https://github.com/swiftly-solution/swiftly) for detailed permission management.

---

### Step 7: Test Installation

**Basic Test:**
1. Connect to server
2. Type `!ready` in chat
3. Verify ready status appears

**Full Test (requires 10 players or TestMode):**
1. Enable TestMode: `"TestMode": true` in config
2. Restart server
3. Join with at least 2 players (or use bots)
4. Ready up with `!ready`
5. Test map voting
6. Test team picking
7. Test match flow

---

## Discord Integration Setup

Optional but recommended for community servers.

### Step 1: Create Discord Webhook

1. Open your Discord server settings
2. Go to **Integrations** → **Webhooks**
3. Click **New Webhook**
4. Name it (e.g., "CS2 MixScrims")
5. Select target channel
6. Copy webhook URL

### Step 2: Configure Webhook

Edit `config.jsonc`:

```jsonc
"EnableDiscordInvites": true,
"DiscordInviteWebhooks": [
  {
    "Message": "<@&ROLE_ID> Need {0} more players! `connect IP:PORT`",
    "WebhookUrl": "https://discord.com/api/webhooks/123456789/abcdefghijklmnop"
  }
],
"DiscordInviteDelayMinutes": 5
```

**Message Variables:**
- `{0}` - Number of players needed (auto-populated)
- `{1}` - Server connect command (auto-populated)

**Example Messages:**
```jsonc
// Ping a role
"Message": "<@&987654321> +{0} players needed ||| `connect 192.168.1.100:27015`"

// Multiple roles
"Message": "<@&111111> <@&222222> Join mix! {0} slots ||| {1}"

// Simple message
"Message": "MixScrims starting! Need {0} more players: {1}"
```

### Step 3: Get Role IDs

**Enable Developer Mode in Discord:**
1. User Settings → Advanced → Developer Mode (ON)

**Get Role ID:**
1. Server Settings → Roles
2. Right-click role → Copy ID
3. Use in message as `<@&ROLE_ID>`

### Step 4: Test Webhook

1. Join server (not full)
2. Type `!invite` in game
3. Check Discord channel for message
4. Verify role ping works
5. Test cooldown by trying again immediately

---

## Troubleshooting

### Plugin Not Loading

**Symptoms:** No MixScrims messages, commands don't work

**Solutions:**
1. Verify Swiftly is properly installed
2. Check file permissions on plugin files
3. Review server console for error messages
4. Ensure .NET 10 runtime is installed
5. Check plugin is in correct directory: `csgo/addons/swiftly/plugins/MixScrims/`

**Check Console:**
```
[Swiftly] Loading plugin: MixScrims
[MixScrims] Plugin loaded successfully
```

---

### Config Not Generating

**Symptoms:** No config.jsonc file created

**Solutions:**
1. Ensure plugin loaded successfully (check console)
2. Check write permissions on plugin directory
3. Start server fully (not just map change)
4. Look for error messages in console

**Manual Creation:**
- Copy template from [Configuration](Configuration) page
- Save as `config.jsonc` in `csgo/addons/swiftlys2/configs/plugins/MixScrims/`

---

### Commands Not Working

**Symptoms:** Chat commands have no effect

**Solutions:**
1. Verify plugin is loaded
2. Check command aliases in config
3. Ensure you're using correct prefix (!)
4. For admin commands, verify permissions
5. Check match state (some commands only work in certain states)

**Test Basic Command:**
```
!ready
```
Should announce ready status.

---

### Match Not Starting

**Symptoms:** Players ready but match doesn't advance

**Solutions:**
1. Check minimum ready player count: `MinimumReadyPlayers`
2. Verify `RequireAllConnectedPlayersToBeReady` setting
3. Ensure enough players are connected
4. Check server console for errors
5. Use `!forceready` (admin) to bypass ready checks

**Debug:**
Enable detailed logging:
```jsonc
"DetailedLogging": true
```

---

### Config Files Not Executing

**Symptoms:** Server settings don't change during phases

**Solutions:**
1. Verify configs exist in `csgo/cfg/mixscrims/`
2. Check file permissions (read access required)
3. Test configs manually: `exec mixscrims/warmup`
4. Review config file syntax (no errors)
5. Check server console for exec messages

**Test Config:**
```
// In server console
exec mixscrims/warmup
```

---

### Discord Webhooks Not Working

**Symptoms:** `!invite` command doesn't send Discord messages

**Solutions:**
1. Verify `EnableDiscordInvites: true`
2. Check webhook URL is correct (no typos)
3. Test webhook URL in browser or Postman
4. Ensure webhook hasn't been deleted in Discord
5. Check server has internet access
6. Verify cooldown hasn't been reached

**Test Webhook Manually:**
```bash
# Using curl (Linux)
curl -X POST -H "Content-Type: application/json" \
  -d '{"content": "Test message"}' \
  YOUR_WEBHOOK_URL
```

---

### Player Punishment Not Working

**Symptoms:** Players leave but aren't punished

**Solutions:**
1. Verify `PunishPlayerLeaves: true`
2. Check `ServerCommand` is valid for your setup
3. Ensure Sensitivity level is appropriate
4. Verify grace period hasn't expired
5. Test punishment command manually
6. Check server has required ban plugin (e.g., Swiftly ban system)

**Test Command:**
```
// In console
sw_ban 76561198012345678 15 "Test ban"
```

---

## Verification Checklist

After installation, verify everything works:

- [ ] Plugin loads without errors
- [ ] Configuration file generated
- [ ] Server configs in correct location
- [ ] `!ready` command works
- [ ] Admin permissions granted
- [ ] Admin commands work (`!mix_reset`)
- [ ] Discord webhooks send messages (if configured)
- [ ] Map voting appears
- [ ] Team picking works
- [ ] Match starts successfully

---

## Next Steps

Once installed, you should:

1. **Review Configuration** - Customize settings in [Configuration](Configuration)
2. **Learn Commands** - Familiarize yourself with [Commands](Commands)
3. **Understand Match Flow** - Read [Match Flow](Match-Flow) documentation
4. **Test with TestMode** - Enable `TestMode: true` for testing
5. **Configure Map Pool** - Add/remove maps as needed
6. **Set Up Discord** - Configure webhooks for community engagement

---

## Updating MixScrims

To update to a newer version:

1. **Backup Current Config**
   ```
   # Copy config.jsonc to safe location
   ```

2. **Download New Version**
   - Get latest release from GitHub

3. **Stop Server**
   ```
   # Shut down CS2 server
   ```

4. **Replace Plugin Files**
   ```
   # Extract new files to plugins/MixScrims/
   # Overwrite existing DLL and dependencies
   ```

5. **Merge Configuration**
   - Compare old config with new default
   - Add any new settings
   - Preserve your customizations

6. **Start Server**
   - Test functionality
   - Check for errors

7. **Review Changelog**
   - Check for breaking changes
   - Update configs as needed

---

## Uninstalling

To remove MixScrims:

1. **Stop Server**

2. **Remove Plugin Directory**
   ```
   # Delete csgo/addons/swiftly/plugins/MixScrims/
   ```

3. **Remove Config Files (optional)**
   ```
   # Delete csgo/cfg/mixscrims/
   ```

4. **Start Server**

---

**Related Pages:**
- [Configuration](Configuration) - Configure the plugin
- [Building](Building) - Build from source
- [Commands](Commands) - Available commands
- [Features](Features) - Plugin capabilities
