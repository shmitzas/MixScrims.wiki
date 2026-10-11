
This guide walks you through installing MixScrims on your Counter-Strike 2 server.

- [Prerequisites](#prerequisites)
- [Step 1 — Download the plugin](#step-1--download-the-plugin)
- [Step 2 — Install the plugin files](#step-2--install-the-plugin-files)
- [Step 3 — Install the server config files](#step-3--install-the-server-config-files)
- [Step 4 — Start the server](#step-4--start-the-server)
- [Step 5 — Configure the plugin](#step-5--configure-the-plugin)
- [Step 6 — Grant admin permissions](#step-6--grant-admin-permissions)
- [Step 7 — Test the installation](#step-7--test-the-installation)
- [Discord invites](#discord-invites)
- [Verification checklist](#verification-checklist)
- [Next steps](#next-steps)
- [Updating MixScrims](#updating-mixscrims)
- [Uninstalling](#uninstalling)

## Prerequisites

**Required:**

- A Counter-Strike 2 dedicated server, Windows or Linux
- [SwiftlyS2](https://github.com/swiftly-solution/swiftly), installed and loading plugins
- The .NET 10 runtime, which SwiftlyS2 needs — usually installed alongside it

**Optional:** a Discord webhook, if you want the `!invite` command. Everything else works
without it.

## Step 1 — Download the plugin

Download the latest release ZIP from the
[Releases page](https://github.com/Shmitzas/MixScrims-SwiftlyS2/releases) and extract it.

To build it yourself instead, see [Building](Building).

## Step 2 — Install the plugin files

Copy the extracted files so your server looks like this:

```
csgo/
└── addons/
    └── swiftlys2/
        ├── configs/
        │   └── plugins/
        │       └── MixScrims/
        │           ├── config.jsonc          (created on first load)
        │           ├── maps.jsonc            (created on first load)
        │           └── discord_config.jsonc  (created on first load)
        └── plugins/
            └── MixScrims/
                ├── MixScrims.dll
                ├── MixScrims.deps.json
                └── resources/
                    ├── exports/
                    │   └── MixScrims.Contract.dll
                    └── translations/
                        ├── en.jsonc
                        ├── lt.jsonc
                        ├── pt-BR.jsonc
                        └── zh-CN.jsonc
```

You only copy the `plugins/MixScrims/` side. The three files under `configs/` are written by
the plugin itself the first time it loads.

`MixScrims.Contract.dll` is the shared API other plugins build against. Leave it where it is
even if you have no such plugin.

## Step 3 — Install the server config files

MixScrims execs a CS2 config file at each stage of a match. All seven ship inside the release
ZIP, under `MixScrims/cfg/mixscrims/` — the same folder you copied the plugin files from in
Step 2. Copy them to `csgo/cfg/mixscrims/`:

```
csgo/
└── cfg/
    └── mixscrims/
        ├── warmup.cfg
        ├── teampick.cfg
        ├── knife_round.cfg
        ├── match_base.cfg
        ├── match_start.cfg
        ├── staging_overrides.cfg
        └── production_overrides.cfg
```

Without these, the server's settings never change between warmup, the knife round and the live match.

## Step 4 — Start the server

Start CS2 with SwiftlyS2 loaded. On the first start MixScrims writes its three config files,
loads the translations, and puts the match into warmup.

Watch the server console as it starts. SwiftlyS2 prints a line per plugin it loads, so you
should see MixScrims named there. If a plugin fails to load, the error appears at that same
point and names the cause.

## Step 5 — Configure the plugin

Open `csgo/addons/swiftlys2/configs/plugins/MixScrims/`.

| File | What you change here |
|------|----------------------|
| `config.jsonc` | Match rules, timers, votes, command aliases |
| `maps.jsonc` | Your map pool |
| `discord_config.jsonc` | `!invite` webhooks |

There are around 35 settings. The defaults run a normal 5v5 mix, so the three below are the
only ones most servers must change before a first match — everything else is tuning. See
[Configuration](Configuration) for the full list, and
[Configuration — Example config.jsonc](Configuration#example-configjsonc) for every key at its
default value.

```jsonc
{
  "MixScrims": {
    // How many ready players start a match.
    "MinimumReadyPlayers": 10,
    // true = every connected player must ready up, not just the first 10.
    "RequireAllConnectedPlayersToBeReady": true,
    // true = !forceready and !mix_start ignore the number above.
    "AdminCommandsBypassPlayerLimit": false
  }
}
```

```jsonc
{
  "MapsConfig": {
    "Maps": [
      { "Name": "Mirage", "Id": "de_mirage" },
      { "Name": "Dust 2", "Id": "de_dust2" },
      // Use a workshop item ID as the Id to load a workshop map.
      { "Name": "Cache", "Id": "3070596702" }
    ]
  }
}
```

Most of `config.jsonc` applies as soon as you save it. Command aliases are the exception — they
stay as they were until the plugin is reloaded.

## Step 6 — Grant admin permissions

Admin commands need the `managemix` permission.

```
sw_addperm 76561198012345678 managemix
```

Check it afterwards:

```
sw_perms 76561198012345678
```

Both are SwiftlyS2 commands, run from the server console or RCON. See the
[Swiftly documentation](https://github.com/swiftly-solution/swiftly) for how it manages
permissions and groups.

## Step 7 — Test the installation

Quick check — connect to the server and type `!ready` in chat. Your ready status should appear.

Full check, without waiting for ten people:

1. Set `"TestMode": true` in `config.jsonc`. This allows bots and uses the staging overrides.
2. Restart the server.
3. Join with a couple of players, or add bots.
4. Ready up with `!ready`.
5. Work through a map vote, team picking, the knife round and the match start.

Turn `TestMode` back off before you run a real match.


---

## Discord invites

`!invite` posts a message to one or more Discord webhooks asking for more players. Skip this
section if you do not want the feature.

### Create a webhook

1. Discord server settings → **Integrations** → **Webhooks**
2. **New Webhook**, name it, choose the channel it posts to
3. **Copy Webhook URL**

### Edit discord_config.jsonc

Everything below is one `Invites` entry. Add more entries to post to several channels at once.

```jsonc
{
  "DiscordConfig": {
    "EnableDiscordInvites": true,
    "DiscordInviteDelayMinutes": 5,
    "Invites": [
      {
        "WebhookUrl": "https://discord.com/api/webhooks/123456789/abcdefghijklmnop",
        "Username": "MixScrims Bot",
        "AvatarUrl": "https://i.imgur.com/SXwCE1e.png",
        "Content": "<@&987654321> **We need more players!**",
        "Embed": {
          "Title": "Players Needed for Mix",
          "Description": "We're looking for **{0} more player(s)** to start the match!",
          "Color": "29F24B",
          "Footer": "Match starts as soon as we have enough players.",
          "Fields": [
            {
              "Name": ":bar_chart: Status",
              "Value": "**{0}** player(s) needed",
              "Inline": true
            },
            {
              "Name": ":satellite: Connect",
              "Value": "`connect 192.168.1.100:27015`",
              "Inline": true
            }
          ]
        }
      }
    ]
  }
}
```

`Color` is a hex colour with no leading `#`. `Inline` places a field beside its neighbours
rather than on its own line.

### The {0} placeholder

`{0}` becomes the number of players still needed to reach `MinimumReadyPlayers`.

It is replaced in six places only: `Content`, the embed's `Title`, `Description` and `Footer`,
and each field's `Name` and `Value`. Everywhere else — `WebhookUrl`, `Username`, `AvatarUrl`,
`Color`, `Inline` — it is left exactly as typed.

**There is no `{1}`.** Write your server's connect address into the text yourself, as in the
`:satellite: Connect` field above.

### Mention a role

Turn on **User Settings → Advanced → Developer Mode**, then **Server Settings → Roles**,
right-click the role and **Copy ID**. Put it in `Content` as `<@&ROLE_ID>`.

### Test it

1. Join the server without filling it.
2. Type `!invite`.
3. Check the Discord channel, and that the role ping worked.
4. Type `!invite` again straight away — it should be refused until
   `DiscordInviteDelayMinutes` has passed.

---

## Troubleshooting

Something not working? See [Troubleshooting](Troubleshooting).

---

## Verification checklist

Work through this once before your first real match:

- [ ] MixScrims is named in the console at startup, with no error after it
- [ ] `config.jsonc`, `maps.jsonc` and `discord_config.jsonc` exist under `configs/plugins/`
- [ ] All seven `.cfg` files are in `csgo/cfg/mixscrims/`
- [ ] `!ready` works in chat
- [ ] `managemix` is granted, and `!mix_reset` works
- [ ] The map vote appears
- [ ] Team picking works
- [ ] The match starts
- [ ] `!invite` posts to Discord, if you configured it

## Next steps

- Tune the plugin in [Configuration](Configuration)
- Learn the command set in [Commands](Commands)
- Understand the states a match moves through in [Match Flow](Match-Flow)
- Translate the chat messages in [Localization](Localization)

---

## Updating MixScrims

1. **Back up your configs.**

   ```bash
   cp -r csgo/addons/swiftlys2/configs/plugins/MixScrims ~/mixscrims-config-backup
   ```

2. **Download the new release** from the
   [Releases page](https://github.com/Shmitzas/MixScrims-SwiftlyS2/releases).

3. **Stop the server.** Replacing a loaded DLL while CS2 is running will not work.

4. **Replace the plugin files**, overwriting the old ones.

   ```bash
   unzip -o MixScrims.zip -d csgo/addons/swiftlys2/plugins/
   ```

   Leave `configs/plugins/MixScrims/` alone — your settings live there.

5. **Check the changelog** for breaking changes, then compare your `config.jsonc` against the
   new defaults and add any new keys you want.

6. **Start the server** and watch the console for errors.

## Uninstalling

1. **Stop the server.**

2. **Delete the plugin.**

   ```bash
   rm -rf csgo/addons/swiftlys2/plugins/MixScrims
   ```

3. **Delete the configs and server cfgs**, if you are not coming back.

   ```bash
   rm -rf csgo/addons/swiftlys2/configs/plugins/MixScrims
   rm -rf csgo/cfg/mixscrims
   ```

4. **Start the server.**

---

**Related pages:** [Configuration](Configuration) · [Commands](Commands) ·
[Troubleshooting](Troubleshooting) · [Building](Building) · [Features](Features)
