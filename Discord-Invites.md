# Discord Invites

`!invite` posts to one or more Discord webhooks asking for players. `discord_config.jsonc` (in `addons/swiftlys2/configs/plugins/MixScrims/`) holds the messages.

- Changes apply on save.
- `{0}` becomes the number of players still needed to reach `MinimumReadyPlayers`.

---

## Setup

1. In Discord, open **Server Settings** → **Integrations** → **Webhooks** → **New Webhook**, choose the channel, then **Copy Webhook URL**.
2. Paste it over the placeholder `WebhookUrl` in `discord_config.jsonc`.
3. Replace `ip:port` in the **Connect** field with your server's address. MixScrims does not fill it in.
4. In game, with fewer than `MinimumReadyPlayers` connected, type `!invite`.

To ping a role, put `<@&ROLE_ID>` in `Content`. With Discord's Developer Mode on, right-click the role under **Server Settings** → **Roles** → **Copy Role ID**.

---

## Default file

```jsonc
{
  "DiscordConfig": {
    "EnableDiscordInvites": true,
    "DiscordInviteDelayMinutes": 5,
    "Invites": [
      {
        "WebhookUrl": "https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN",
        "Username": "MixScrims Bot",
        "AvatarUrl": "https://i.imgur.com/SXwCE1e.png",
        "Content": "@here **We need more players!**",
        "Embed": {
          "Title": "Players Needed for Mix",
          "Description": "We're looking for **{0} more player(s)** to start the match!\n\nJoin now and get ready to play!",
          "Footer": "React quickly - match starts when we have enough players!",
          "Color": "29F24B",
          "Fields": [
            {
              "Name": ":bar_chart: Status",
              "Value": "**{0}** player(s) needed",
              "Inline": true
            },
            {
              "Name": ":satellite: Connect",
              "Value": "[Click here to connect](steam://run/730//+connect ip:port)",
              "Inline": true
            }
          ]
        }
      }
    ]
  }
}
```

---

## DiscordConfig

| Setting | Default | Description |
|---------|---------|-------------|
| `EnableDiscordInvites` | `true` | Allow `!invite` |
| `DiscordInviteDelayMinutes` | `5` | Minutes between invites, for the whole server |
| `Invites` | One sample message | Messages to post, one per webhook. `[]` = none |

One `!invite` posts every entry. It is refused while the cooldown runs, and once `MinimumReadyPlayers` players are connected.

### Invites

A field left out of an entry takes the default below.

| Field | Default | Description |
|-------|---------|-------------|
| `WebhookUrl` | `""` | The webhook to post to |
| `Username` | `""` | Name to post as. `""` = the webhook's own |
| `AvatarUrl` | `""` | Avatar to post with. `""` = the webhook's own |
| `Content` | `""` | Text above the embed |
| `Embed` | Empty | The card below the text — [Invites.Embed](#invitesembed) |

### Invites.Embed

An embed with no title, description, footer or fields is not sent.

| Field | Default | Description |
|-------|---------|-------------|
| `Title` | `""` | Heading |
| `Description` | `""` | Body text |
| `Footer` | `""` | Small text at the bottom |
| `Color` | `"000000"` | Side-bar colour, as hex without `#`. Anything else leaves it uncoloured |
| `Fields` | `[]` | Extra rows, each a `Name`, a `Value` and `Inline`: `true`, the default, sits beside the previous field |

`{0}` is replaced in `Content`, `Title`, `Description`, `Footer` and each field's `Name` and `Value`. There is no other placeholder.

---

## In game

| Player sees | When |
|-------------|------|
| **… sent an invite to ExampleServer Discord** | It was posted. Rename the server in the [translation files](Localization#editing-messages) |
| **Invite already sent. Next invite in …** | The cooldown is running |
| **No need to send an invite** | `MinimumReadyPlayers` players are already connected |
| **Discord invites are disabled!** | `EnableDiscordInvites` is `false` |
| **No Discord invite webhooks are configured!** | `Invites` is empty |

A post Discord rejects is logged in the console with its status code; players still see the first line.
