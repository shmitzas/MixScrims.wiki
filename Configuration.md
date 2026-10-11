MixScrims reads three files from `csgo/addons/swiftlys2/configs/plugins/MixScrims/`:

| File | Section | Contents |
|------|---------|----------|
| `config.jsonc` | `MixScrims` | Match rules, timers, votes, commands |
| `maps.jsonc` | `MapsConfig` | The map pool |
| `discord_config.jsonc` | `DiscordConfig` | `!invite` webhooks |

All three are created with defaults the first time the plugin loads. Server `.cfg` files live
somewhere else entirely — see [Installation](Installation).

- [Main Configuration](#main-configuration)
- [Example config.jsonc](#example-configjsonc)
- [Maps Configuration](#maps-configuration)
- [MapDetails Object](#mapdetails-object)
- [Discord Configuration](#discord-configuration)
- [AnnouncementTimers Object](#announcementtimers-object)
- [HideCommandRemindersDuringPhases Object](#hidecommandremindersduringphases-object)
- [LeavePunishment Object](#leavepunishment-object)
- [AutoResetOnLeaveConfig Object](#autoresetonleaveconfig-object)
- [VoteKickConfig Object](#votekickconfig-object)
- [RtvConfig Object](#rtvconfig-object)
- [Commands Object](#commands-object)

## Main Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `TestMode` | `bool` | `false` | Uses staging overrides and allows bots, for development |
| `DetailedLogging` | `bool` | `false` | Verbose logging for debugging |
| `GlobalServerPrefix` | `string` | `"[ [darkred]MixScrims [default]]"` | Prefix on every server message |
| `MinimumReadyPlayers` | `int` | `10` | Ready players needed before a match can start |
| `RequireAllConnectedPlayersToBeReady` | `bool` | `true` | `true` = everyone connected must ready up |
| `AdminCommandsBypassPlayerLimit` | `bool` | `false` | Lets admin commands ignore `MinimumReadyPlayers` |
| `FaceitLikeDamageControl` | `bool` | `true` | Zeroes same-team bullet, knife and shock damage |
| `MoveOverflowPlayersToSpec` | `bool` | `true` | Caps each side at `MinimumReadyPlayers / 2` when team picking is skipped — see below |
| `DisallowVotePreviousMaps` | `int` | `2` | Recently played maps excluded from voting |
| `DefaultVoteTimeSeconds` | `int` | `30` | Length of the map vote |
| `TimeoutDurationSeconds` | `int` | `60` | Length of a team timeout |
| `Timeouts` | `int` | `3` | Timeouts available per team |
| `PreventNotPickedPlayersFromJoiningOngoingMatch` | `bool` | `false` | Blocks unpicked players from joining a live match |
| `KickPlayersNotInMatch` | `bool` | `false` | Kicks players who are not in the match |
| `SkipTeamPicking` | `bool` | `false` | Assigns teams randomly instead of picking |
| `SkipKnifeRoundWhenPickingAndCaptainsDisabled` | `bool` | `false` | Skips the knife round. Needs three flags — see below |
| `AllowVolunteerCaptains` | `bool` | `false` | Lets players volunteer as captain |
| `SkipMapVoting` | `bool` | `false` | Uses the first configured map, no vote |
| `DisableCaptains` | `bool` | `false` | Turns the captain system off completely |
| `ShowReadyStatusInChat` | `bool` | `true` | Shows ready status in chat |
| `ShowReadyStatusInScoreboard` | `bool` | `false` | Shows ready status on the scoreboard |
| `ShowReadyStatusInCenterHtml` | `bool` | `true` | Shows ready status in the centre panel |
| `HideReadyStatusInCenterWhenReady` | `bool` | `false` | Hides the centre panel from players already ready |
| `MovePlayersToSpecDuringTeamPicking` | `bool` | `true` | Moves unpicked players to spectator while picking |
| `ChatAnnouncementTimers` | `object` | See [AnnouncementTimers](#announcementtimers-object) | How often each announcement repeats |
| `CommandRemindersLocalization` | `array` | `["timeout", "ready", "invite", "rtv"]` | Which command reminders to cycle through |
| `HideCommandRemindersDuringPhases` | `object` | See [HideCommandRemindersDuringPhases](#hidecommandremindersduringphases-object) | States in which a reminder is suppressed |
| `VoteKick` | `object` | See [VoteKickConfig](#votekickconfig-object) | The `!votekick` system |
| `Rtv` | `object` | See [RtvConfig](#rtvconfig-object) | The warmup `!rtv` command |
| `AutoResetOnLeave` | `object` | See [AutoResetOnLeaveConfig](#autoresetonleaveconfig-object) | Auto-reset when players leave |
| `PunishPlayerLeaves` | `bool` | `false` | Turns the leave punishment system on |
| `PlayerLeavePunishment` | `object` | See [LeavePunishment](#leavepunishment-object) | How leavers are punished |
| `Commands` | `object` | See [Commands](#commands-object) | Command aliases |
| `SuppressBuiltInMenus` | `bool` | `false` | Hides every built-in menu — see below |
| `SuppressBuiltInCenterHtml` | `bool` | `false` | Hides every built-in centre panel — see below |

### Overflow players

`MoveOverflowPlayersToSpec` is read only on the path that skips team picking. There each side
is filled to `MinimumReadyPlayers / 2` and everyone past the cap is left off the roster, which
puts them in spectator for the match.

It does nothing during a captain draft — captains pick every player in the pool. The separate
cap that stops a late joiner overfilling a team during a live match is always on and is not
governed by this key.

### Skipping the knife round

`SkipKnifeRoundWhenPickingAndCaptainsDisabled` only takes effect when all **three** of these are
`true` — itself, `DisableCaptains`, and `SkipTeamPicking`. On any other combination the knife
round still runs.

It costs you more than the knife round. The captainless starting-side vote happens *after* the
knife round, so skipping one skips both. Sides stay as team assignment produced them and nothing
re-decides them.

### Suppressing the built-in UI

`SuppressBuiltInMenus` makes MixScrims skip every menu it would normally open, so a consumer
plugin can draw its own. `!captain` and `!volunteer_captain` then raise
`CaptainMenuRequested` / `VolunteerCaptainMenuRequested` instead of acting, and accept a bare
form with no team argument.

`SuppressBuiltInCenterHtml` does the same for every centre-panel broadcast: the ready counter,
the timeout timer, vote kick progress and the surrender banner.

**Only turn either on with a consumer plugin attached.** With nothing listening, those parts of
the UI simply disappear. See
[API Reference — Presentation suppression](API-Reference#presentation-suppression).

`FaceitLikeDamageControl` has a similar escape hatch: a consumer plugin can switch it off for a
phase of its own through
[`SetFaceitLikeDamageControlSuppressed`](API-Reference#damage-control-suppression).

## Example config.jsonc

Every key, at its default value. Delete anything you do not want to change — missing keys fall
back to these values.

```jsonc
{
  "MixScrims": {
    "TestMode": false,
    "DetailedLogging": false,
    "GlobalServerPrefix": "[ [darkred]MixScrims [default]]",

    "MinimumReadyPlayers": 10,
    "RequireAllConnectedPlayersToBeReady": true,
    "AdminCommandsBypassPlayerLimit": false,
    "FaceitLikeDamageControl": true,
    "MoveOverflowPlayersToSpec": true,

    "DisallowVotePreviousMaps": 2,
    "DefaultVoteTimeSeconds": 30,
    "TimeoutDurationSeconds": 60,
    "Timeouts": 3,

    "PreventNotPickedPlayersFromJoiningOngoingMatch": false,
    "KickPlayersNotInMatch": false,
    "SkipTeamPicking": false,
    "SkipKnifeRoundWhenPickingAndCaptainsDisabled": false,
    "AllowVolunteerCaptains": false,
    "SkipMapVoting": false,
    "DisableCaptains": false,

    "ShowReadyStatusInChat": true,
    "ShowReadyStatusInScoreboard": false,
    "ShowReadyStatusInCenterHtml": true,
    "HideReadyStatusInCenterWhenReady": false,
    "MovePlayersToSpecDuringTeamPicking": true,

    "ChatAnnouncementTimers": {
      "PlayersReadyStatus": 30,
      "CaptainsAnnouncements": 30,
      "CommandReminders": 320
    },

    // Bare keys. The "command_reminders." prefix is added automatically.
    "CommandRemindersLocalization": ["timeout", "ready", "invite", "rtv"],

    "HideCommandRemindersDuringPhases": {
      "ready": ["PickingTeam", "KnifeRound", "Match", "Timeout"],
      "rtv": ["PickingTeam", "KnifeRound", "Match", "Timeout"]
    },

    "VoteKick": {
      "Enabled": true,
      "VoteKickTime": 30,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 0.5
    },

    "Rtv": {
      "Enabled": false,
      "MinimumPlayersRequired": 1,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 0.5
    },

    "AutoResetOnLeave": {
      "Enabled": false,
      "MinimumPlayersRequired": 0,
      "GracePeriodSeconds": 30
    },

    "PunishPlayerLeaves": false,
    "PlayerLeavePunishment": {
      "ServerCommand": "sw_ban {steamId} {duration} {reason}",
      "BanDurationMinutes": 15,
      "BanReason": "Leaving during a MixScrims match",
      "Sensitivity": 2,
      "WaitBeforePunishmentSeconds": 300
    },

    "SuppressBuiltInMenus": false,
    "SuppressBuiltInCenterHtml": false,

    // Only "Aliases" is read. "Permission" is ignored - see Commands Object below.
    "Commands": {
      "mix_reset": { "Permission": "managemix", "Aliases": ["reset"] },
      "ready": { "Permission": "", "Aliases": ["r"] }
      // ...the remaining 17 commands follow the same shape.
    }
  }
}
```

## Maps Configuration

**File:** `csgo/addons/swiftlys2/configs/plugins/MixScrims/maps.jsonc`, section `MapsConfig`.

```jsonc
{
  "MapsConfig": {
    "Maps": [
      { "Name": "Mirage", "Id": "de_mirage" },
      { "Name": "Dust 2", "Id": "de_dust2" },
      { "Name": "Cache", "Id": "3070596702" },
      { "Name": "Train", "Id": "de_train", "CanBeVoted": false }
    ]
  }
}
```

### Default Map Pool

Mirage, Dust2, Inferno, Anubis, Overpass, Ancient, Ancient Night, Nuke, Vertigo.

### Upgrading from an older maps.jsonc

**Older files do not convert themselves.** If your `maps.jsonc` uses `MapName`, `DisplayName` or
`WorkshopId`, those keys are ignored and every entry loads blank. Rewrite the file into the shape
above by hand.

MixScrims logs an error at startup naming the file and the expected shape when it finds such entries.

## MapDetails Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | `""` | Friendly name shown to players in menus |
| `Id` | `string` | *(falls back to `Name`)* | Official map name or workshop item ID |
| `CanBeVoted` | `bool` | `true` | Whether this map appears in the voting menu |

`Id` decides how the map loads. It is a workshop map when it starts with `ws:` or is a plain
number; anything else is an official map name. `Name` is never used to make that decision.

```jsonc
{
  "MapsConfig": {
    "Maps": [
      { "Name": "Mirage",  "Id": "de_mirage"      },  // changelevel de_mirage
      { "Name": "Cache",   "Id": "3070596702"     },  // host_workshop_map 3070596702
      { "Name": "Cache",   "Id": "ws:3070596702"  },  // identical to the line above
      { "Name": "de_nuke"                         },  // no Id, so Name is the identifier
      { "CanBeVoted": true                        }   // neither Name nor Id - dropped at startup
    ]
  }
}
```

An entry with neither `Name` nor `Id` is logged as an error and dropped from both the vote menu
and the map pool.

`Name` is the string players see and the string a vote is cast against, so give each entry a
distinct one.

## Discord Configuration

**File:** `csgo/addons/swiftlys2/configs/plugins/MixScrims/discord_config.jsonc`, section
`DiscordConfig`.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `EnableDiscordInvites` | `bool` | `true` | Turns the `!invite` command on |
| `DiscordInviteDelayMinutes` | `int` | `5` | Cooldown between uses of `!invite` |
| `Invites` | `array` | See [DiscordInvite](#discordinvite-object) | One entry per webhook |

Every entry in `Invites` is posted when a player runs `!invite`. See
[Installation](Installation) for a complete working file.

### The {0} placeholder

`{0}` is replaced with the number of players still needed to reach `MinimumReadyPlayers`.

It is substituted in exactly six places: `Content`, the embed's `Title`, `Description` and
`Footer`, and every field's `Name` and `Value`. It is **not** substituted into `WebhookUrl`,
`Username`, `AvatarUrl`, `Color` or `Inline`.

There is no `{1}`. To show a connect address, write it into the text yourself.

### DiscordInvite Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `WebhookUrl` | `string` | `"https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN"` | Discord webhook URL |
| `Username` | `string` | `"MixScrims Bot"` | Bot username displayed in Discord |
| `AvatarUrl` | `string` | `"https://i.imgur.com/SXwCE1e.png"` | Bot avatar URL |
| `Content` | `string` | `"@here **We need more players!**"` | Message content with role mentions |
| `Embed` | `object` | See [Embed](#embed-object) | Rich embed configuration |

### Embed Object

| Variable | Type | Model default | Shipped value | Description |
|----------|------|---------------|---------------|-------------|
| `Title` | `string` | `""` | `"Players Needed for Mix"` | Embed title |
| `Description` | `string` | `""` | `"We're looking for **{0} more player(s)** to start the match!…"` | Embed body text |
| `Color` | `string` | `"000000"` | `"29F24B"` | Hex colour, no leading `#` |
| `Footer` | `string` | `""` | `"React quickly - match starts when we have enough players!"` | Embed footer text |
| `Fields` | `array` | empty | Two example fields | See [EmbedField](#embedfield-object) |

The two columns answer different questions. **Model default** is what an `Embed` contains when
you add one by hand and leave the key out. **Shipped value** is what MixScrims writes into
`discord_config.jsonc` on its first load — so a fresh install starts with a filled-in green
example embed rather than a blank one.

### EmbedField Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | `""` | Field heading, emoji allowed |
| `Value` | `string` | `""` | Field body, emoji allowed |
| `Inline` | `bool` | `true` | Place the field beside its neighbours |

Same split as above: these are the model defaults. The two fields in the shipped file carry
real text — a player-count status field and a `steam://` connect link.

## AnnouncementTimers Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `PlayersReadyStatus` | `int` | `30` | Seconds between ready-status announcements |
| `CaptainsAnnouncements` | `int` | `30` | Seconds between captain announcements |
| `CommandReminders` | `int` | `320` | Seconds between command reminders |

## HideCommandRemindersDuringPhases Object

Maps a reminder key to the match states in which that reminder is **not** broadcast. Reminders
absent from this object are always broadcast.

```jsonc
"HideCommandRemindersDuringPhases": {
  "ready": ["PickingTeam", "KnifeRound", "Match", "Timeout"],
  "rtv":   ["PickingTeam", "KnifeRound", "Match", "Timeout"]
}
```

The keys are the same bare keys you put in `CommandRemindersLocalization`. The values are
`MatchState` names, matched case-insensitively — see [Match States](Match-Flow#match-states) for
the full list. An unknown state name is ignored rather than rejected, so hand-editing is safe.

With the defaults above, `!ready` and `!rtv` reminders are hidden during team picking, the knife
round, the live match and timeouts, because neither command works in those states. `!timeout`
and `!invite` are always broadcast.

If every reminder is suppressed for the current state, no reminder is sent that tick.

### Reminder keys are bare

`CommandRemindersLocalization` holds **bare keys**, not full translation keys. The
`command_reminders.` prefix is added when the text is looked up.

```jsonc
"CommandRemindersLocalization": ["timeout", "ready"]   // correct
```

Writing `"command_reminders.ready"` makes MixScrims look up
`command_reminders.command_reminders.ready`, which does not exist. Each key needs a matching
`command_reminders.<key>` entry in your translation files — see [Localization](Localization).

## LeavePunishment Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `ServerCommand` | `string` | `"sw_ban {steamId} {duration} {reason}"` | Command run to punish the player |
| `BanDurationMinutes` | `int` | `15` | Length of the ban |
| `BanReason` | `string` | `"Leaving during a MixScrims match"` | Reason shown for the ban |
| `Sensitivity` | `int` | `2` | Which states count as leaving — see below |
| `WaitBeforePunishmentSeconds` | `int` | `300` | Grace period for the player to rejoin |

`ServerCommand` accepts three placeholders: `{steamId}`, `{duration}` and `{reason}`.

### Sensitivity

| Value | Player is punished for leaving during |
|-------|---------------------------------------|
| `0` | Match, Timeout |
| `1` | KnifeRound, PickingStartingSide, Match, Timeout |
| `2` | PickingTeam, KnifeRound, PickingStartingSide, Match, Timeout |
| anything else | **nothing — no state is punished at all** |

The last row is a trap. A typo such as `3` or `-1` silently turns punishment off everywhere
while `PunishPlayerLeaves` still reads `true`. Only `0`, `1` and `2` are valid.

## AutoResetOnLeaveConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `false` | Reset the match when too many players leave |
| `MinimumPlayersRequired` | `int` | `0` | Players who must stay connected. `0` disables the check |
| `GracePeriodSeconds` | `int` | `30` | Wait after a leave before deciding to reset |

## VoteKickConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `true` | Turns `!votekick` on |
| `VoteKickTime` | `int` | `30` | Seconds before an unfinished vote expires |
| `MinimumVotesRequired` | `int` | `1` | Server-wide mode only — floor on the Yes threshold |
| `VoteThresholdRatio` | `double` | `0.5` | Server-wide mode only — fraction of humans needed |

`VoteKick.MinimumVotesRequired` and `VoteKick.VoteThresholdRatio` are read **only** in
server-wide mode. A team vote is unanimous and has no threshold to tune. They share their names
with `Rtv.MinimumVotesRequired` and `Rtv.VoteThresholdRatio`, but the two pairs are independent —
retuning one does not move the other.

### Default: a team vote

- The player who starts the vote votes Yes automatically.
- Every other teammate except the target must vote Yes before the timer runs out.
- One No fails the vote immediately.
- Bots vote Yes automatically.
- One vote per team at a time; CT and T can each run one at once.
- Available during `Match`.

### Server-wide mode

A consumer plugin can call `SetServerWideVoteKick(true)`. The vote then goes to every human on
the server, not one team, and passes on the ratio threshold above instead of unanimity.

- Available in every state except `MapLoading`, `MapChosen`, `Reset` and `Ended`.
- Bots neither vote nor count towards the threshold.
- The target is still excluded from the eligible voters.

See [API Reference](API-Reference#server-wide-vote-kick).

## RtvConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `false` | Turns `!rtv` on |
| `MinimumPlayersRequired` | `int` | `1` | Humans needed before any vote is accepted |
| `MinimumVotesRequired` | `int` | `1` | Floor on the Yes threshold |
| `VoteThresholdRatio` | `double` | `0.5` | Fraction of humans whose Yes votes pass the vote |

While `Enabled` is `false` the `!rockthevote` alias is not registered and `!rtv` itself does nothing.

### How the threshold works

`!rtv` is usable during `Warmup` only. Two gates have to pass:

1. At least `MinimumPlayersRequired` humans are connected. Below that, no vote is accepted.
2. Yes votes reach `max(MinimumVotesRequired, ceil(humans × VoteThresholdRatio))`.

`humans` counts connected non-bot players. Bots are excluded from both the voter set and the
count. With the default ratio of `0.5`: 5 humans need 3 votes, 6 humans need 3, 7 humans need 4.

Other behaviour:

- Each player votes Yes at most once; running the command again says "already voted".
- Reaching the threshold moves the match to Map Voting.
- A voter who disconnects loses their vote, and the threshold is re-checked against the smaller
  human count — which can pass the vote immediately.
- The voter set is cleared on plugin reset, on warmup map load, and after a successful RTV.

## Commands Object

A dictionary keyed by command name. Each entry is a `CommandInfo`.

| Variable | Type | Description |
|----------|------|-------------|
| `Aliases` | `array` | Extra names that trigger the same command |
| `Permission` | `string` | **Not read.** See below |

**`Permission` is not currently honoured.** Only `Aliases` is taken from this file. Each
command's permission is fixed in the plugin source, so editing `Permission` here changes
nothing. The key is still written into the generated config, which is why it looks editable.

Alias changes take effect on plugin reload, not on config save.

### Default aliases

| Command | Aliases |
|---------|---------|
| `mix_reset` | `reset` |
| `mix_start` | `start` |
| `forceready` | `fr` |
| `forceunready` | `fur` |
| `captain` | `cap`, `capt` |
| `map` | `changemap` |
| `maps` | `maplist` |
| `maplist_all` | `allmaps`, `maps_all` |
| `ready` | `r` |
| `unready` | `u`, `ur` |
| `revote` | `rv` |
| `rtv` | `rockthevote` |
| `timeout` | `pause` |
| `surrender` | `gg` |
| `invite` | `inv` |
| `stay` | `st` |
| `switch` | `swap` |
| `volunteer_captain` | `volcap`, `selfcapt` |
| `votekick` | `vk` |

Aliases for `rtv`, `votekick` and `volunteer_captain` are only registered while their feature
flag is on. With the flag off, the alias does not exist at all.

For what each command does, who may run it and when, see [Commands](Commands).

