Config file location: `csgo/addons/swiftlys2/plugins/MixScrims/config.jsonc`

## Main Configuration

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `TestMode` | `bool` | `false` | Enables test mode with staging overrides and bot support for development |
| `DetailedLogging` | `bool` | `true` | Enables verbose logging for debugging purposes |
| `GlobalServerPrefix` | `string` | `"[ [darkred]MixScrims [default]]"` | Global prefix for server messages |
| `MinimumReadyPlayers` | `int` | `10` | Minimum number of players required to be ready before a match can start |
| `RequireAllConnectedPlayersToBeReady` | `bool` | `true` | If true, all connected players must be ready. If false, only minimum required |
| `AdminCommandsBypassPlayerLimit` | `bool` | `false` | If true, admin commands (`!forceready`, `!forceunready`, `!mix_start`) bypass the `MinimumReadyPlayers` check |
| `FaceitLikeDamageControl` | `bool` | `true` | Reflects friendly fire damage back to the attacker (FACEIT-style) |
| `MoveOverflowPlayersToSpec` | `bool` | `true` | Automatically moves extra players (beyond 10) to spectator |
| `DisallowVotePreviousMaps` | `int` | `2` | Number of recently played maps to exclude from voting |
| `DefaultVoteTimeSeconds` | `int` | `30` | Duration of the map voting state in seconds. Also the fallback ballot length for the surrender and timeout votes when their own `VoteTimeSeconds` is left at `0` |
| `PickTimeoutSeconds` | `int` | `90` | Seconds a captain has to make each pick before a random eligible player is chosen for them. The captain is warned 30 seconds before it fires. `0` disables the backstop, and the ladder then waits indefinitely on an AFK captain. |
| `TimeoutDurationSeconds` | `int` | `60` | Duration of team timeouts in seconds |
| `Timeouts` | `int` | `3` | Number of timeouts available per team |
| `PreventNotPickedPlayersFromJoiningOngoingMatch` | `bool` | `false` | Prevents players who weren't picked from joining an ongoing match |
| `KickPlayersNotInMatch` | `bool` | `false` | Automatically kicks players who are not participating in the match (not picked or spectating) |
| `SkipTeamPicking` | `bool` | `false` | Skips the team picking state and assigns teams randomly |
| `SkipKnifeRoundWhenPickingAndCaptainsDisabled` | `bool` | `false` | Starts the match directly once teams are assigned, with no knife round. Only takes effect when `DisableCaptains` **and** `SkipTeamPicking` are both `true` — on any other setup the knife round still runs. **Cost:** the captainless whole-team starting-side vote happens after the knife round, so enabling this gives that vote up as well. Starting sides are whatever team assignment produced, and nothing re-decides them. |
| `AllowVolunteerCaptains` | `bool` | `false` | Allows players to volunteer themselves as captains |
| `SkipMapVoting` | `bool` | `false` | Skips map voting and uses the first configured map |
| `DisableCaptains` | `bool` | `false` | Completely disables the captain system |
| `ResetOnCaptainLeave` | `bool` | `true` | What happens when a captain disconnects **during team picking**. `true` resets the mix back to warmup; `false` draws a replacement captain and continues the ladder, resetting only if no replacement can be found. Has no effect in warmup or mid-match, where captain succession is unchanged. |
| `ShowReadyStatusInChat` | `bool` | `true` | Displays player ready status in the chat |
| `ShowReadyStatusInScoreboard` | `bool` | `true` | Displays player ready status in the scoreboard |
| `ShowReadyStatusInCenterHtml` | `bool` | `true` | Displays player ready status in center HTML panel |
| `HideReadyStatusInCenterWhenReady`| `bool` | `false` | Hides CenterHTML display of ready/not ready players when a player is already ready |
| `MovePlayersToSpecDuringTeamPicking` | `bool` | `true` | Moves unpicked players to spectator during the team picking state |
| `ChatAnnouncementTimers` | `object` | See [AnnouncementTimers](#announcementtimers-object) | Configuration for automated chat announcement intervals |
| `CommandRemindersLocalization` | `array` | `["timeout", "ready", "invite", "rtv"]` | List of localization keys for commands to remind players about |
| `HideCommandRemindersDuringPhases` | `object` | See [HideCommandRemindersDuringPhases](#hidecommandremindersduringphases-object) | Per-reminder list of match states in which the reminder is suppressed |
| `VoteKick` | `object` | See [VoteKickConfig](#votekickconfig-object) | Configuration for the in-game teammate vote kick system |
| `Rtv` | `object` | See [RtvConfig](#rtvconfig-object) | Configuration for the warmup `!rtv` (rock the vote) command |
| `Surrender` | `object` | See [SurrenderConfig](#surrenderconfig-object) | Configuration for the in-match `!surrender` team vote |
| `TimeoutVote` | `object` | See [TimeoutVoteConfig](#timeoutvoteconfig-object) | Configuration for the `!timeout` team vote. The timeout itself is tuned by `TimeoutDurationSeconds` / `Timeouts` |
| `AutoResetOnLeave` | `object` | See [AutoResetOnLeaveConfig](#autoresetonleaveconfig-object) | Configuration for automatically resetting the match when players leave |
| `PunishPlayerLeaves` | `bool` | `false` | Enables the player leave punishment system |
| `PlayerLeavePunishment` | `object` | See [LeavePunishment](#leavepunishment-object) | Configuration for player leave punishment settings |
| `Commands` | `object` | See [Commands](#commands-object) | Dictionary of command configurations with permissions and aliases |
| `SuppressBuiltInMenus` | `bool` | `false` | When true, MixScrims skips every place it would open a built-in `Core.Menu` menu so a consumer plugin can render its own UI. This also makes `!captain` / `!volunteer_captain` raise `CaptainMenuRequested` / `VolunteerCaptainMenuRequested` instead of acting, and accept a bare arg-less form. Only enable this with a consumer plugin attached. See [API Reference — Presentation suppression](API-Reference#presentation-suppression). |
| `SuppressBuiltInCenterHtml` | `bool` | `false` | When true, MixScrims skips every `SendCenterHTML` broadcast (ready counter, timeout timer, vote-kick progress, surrender banner). Same opt-in pattern. |

## Maps Configuration

**Config file location:** `csgo/addons/swiftlys2/plugins/MixScrims/maps.jsonc`

The map pool is configured in a separate file under the `MapsConfig` section.

```jsonc
{
  "MapsConfig": {
    "Maps": [
      { "Name": "Mirage", "Id": "de_mirage" },
      { "Name": "Dust 2", "Id": "de_dust2" },
      { "Name": "Cache", "Id": "3070596702" },
      // { "Name": "Train", "Id": "de_train" },   <- commented out, so it is not in rotation
      { "Name": "Nuke", "Id": "de_nuke" }
    ]
  }
}
```

## MapDetails Object

Each entry in the `Maps` array uses the following properties:

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | `""` | Friendly name displayed to players in menus (e.g. `Mirage`) |
| `Id` | `string` | *(none)* | The map's identifier: an official CS2 map name (`de_mirage`) or a workshop item ID (`3070596702`). Omit it to use `Name` as the identifier |

**`Id` decides how the map loads.** A value that is all digits is a workshop item and loads with `host_workshop_map`; anything else is an official map name and loads with `changelevel`. A workshop ID may be written bare (`"3070596702"`) or prefixed (`"ws:3070596702"`) — both resolve to the same item.

Omitting `Id` falls back to `Name`, so `{ "Name": "de_nuke" }` is a complete entry for an official map. An entry with neither is unusable: it is logged as an error at startup and dropped from both the vote menu and the map pool.

`Name` is the string players see and the string a map vote is cast against, so give each entry a distinct one.

**To take a map out of rotation, comment its entry out.** `maps.jsonc` is JSON-with-comments, so a `//` in front of an entry is all it takes and the entry stays in the file ready to restore. There is no per-entry voteable flag; a `CanBeVoted` left over from an older config is ignored, which means a map you had excluded from voting is back in the vote until you comment it out.

Note the two are not equivalent: `CanBeVoted: false` kept the map loadable with `!map`, whereas a commented-out entry is not in the pool at all, so `!map` refuses it as well.

### Default Map Pool

The default configuration includes the following maps:
- Mirage, Dust2, Inferno, Anubis, Overpass, Ancient, Ancient Night, Nuke, Vertigo

> A `maps.jsonc` written against the older `MapName` / `DisplayName` / `WorkshopId` properties does not convert itself. Those keys are ignored, leaving every entry blank, so the file has to be rewritten by hand into the shape above. MixScrims logs an error at startup naming the file and the expected shape when it finds such entries.

**Config file location:** `csgo/addons/swiftlys2/plugins/MixScrims/discord_config.jsonc`

Discord invites are configured in a separate file with support for rich embeds.

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `EnableDiscordInvites` | `bool` | `true` | Enables or disables the Discord invite feature |
| `DiscordInviteDelayMinutes` | `int` | `5` | Cooldown period (in minutes) between Discord invite command uses |
| `Invites` | `array` | See [DiscordInvite](#discordinvite-object) | List of Discord webhook configurations |

## Discord Configuration

### DiscordInvite Object

Array of Discord webhook configurations with embed support. Each invite object contains:

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `WebhookUrl` | `string` | `"https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN"` | Discord webhook URL |
| `Username` | `string` | `"MixScrims Bot"` | Bot username displayed in Discord |
| `AvatarUrl` | `string` | `"https://i.imgur.com/SXwCE1e.png"` | Bot avatar URL |
| `Content` | `string` | `"@here **We need more players!**"` | Message content with role mentions |
| `Embed` | `object` | See [Embed](#embed-object) | Rich embed configuration |

### Embed Object

Rich embed configuration for Discord invites:

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Title` | `string` | `"Players Needed for Mix"` | Embed title |
| `Description` | `string` | `"We're looking for **{0} more player(s)**..."` | Embed description. `{0}` = players needed |
| `Color` | `string` | `"29F24B"` | Embed color in hex format (without #) |
| `Footer` | `string` | `"React quickly - match starts..."` | Embed footer text |
| `Fields` | `array` | See [EmbedField](#embedfield-object) | Array of embed fields |

### EmbedField Object

Embed field configuration:

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Name` | `string` | `":bar_chart: Status"` | Field name with emoji support |
| `Value` | `string` | `"**{0}** player(s) needed"` | Field value. `{0}` = players needed |
| `Inline` | `bool` | `true` | Whether the field should be inline |

## AnnouncementTimers Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `PlayersReadyStatus` | `int` | `30` | Interval (in seconds) for announcing player ready status in chat |
| `CaptainsAnnouncements` | `int` | `30` | Interval (in seconds) for announcing captain-related information |
| `CommandReminders` | `int` | `320` | Interval (in seconds) for sending command reminders to players |

## HideCommandRemindersDuringPhases Object

Maps each reminder key (from `CommandRemindersLocalization`) to a list of match states in which that reminder should NOT be broadcast. Reminders absent from this dict are always broadcast. Unknown state names are silently ignored, so it's safe to hand-edit `config.jsonc`.

State names are `MatchState` enum values — see the [Match States](Match-Flow#match-states) table on the Match Flow page for the full list of valid states. Matching is case-insensitive.

**Default:**

```jsonc
"HideCommandRemindersDuringPhases": {
  "ready": ["PickingTeam", "KnifeRound", "Match", "Timeout"],
  "rtv":   ["PickingTeam", "KnifeRound", "Match", "Timeout"]
}
```

With the defaults, `!ready` and `!rtv` reminders are hidden during team picking, the knife round, the live match, and timeouts (neither command is usable in those states). `!timeout` and `!invite` are always broadcast. If every reminder is suppressed for the current state, no reminder message is sent that tick.

## LeavePunishment Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `ServerCommand` | `string` | `"sw_ban {steamId} {duration} {reason}"` | Command to execute when punishing a player. Variables: `{steamId}`, `{duration}`, `{reason}` |
| `BanDurationMinutes` | `int` | `15` | Duration of the ban in minutes |
| `BanReason` | `string` | `"Leaving during a MixScrims match"` | Reason displayed for the ban |
| `Sensitivity` | `int` | `2` | Determines which states trigger punishment. `0` = Match/Timeout only, `1` = +Knife/Side Pick, `2` = +Team Pick (all states) |
| `WaitBeforePunishmentSeconds` | `int` | `300` | Time to wait (in seconds) before punishing a disconnected player |

## AutoResetOnLeaveConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `false` | Enables automatic match reset when too many players leave during a match |
| `MinimumPlayersRequired` | `int` | `10` | Minimum number of players that must remain connected to avoid an auto-reset. `0` disables the player count check, which makes the whole feature inert — MixScrims logs a startup warning when `Enabled` is `true` and this is left at `0`. |
| `GracePeriodSeconds` | `int` | `10` | Time to wait (in seconds) after a player leaves before checking whether to reset |

## VoteKickConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `true` | Enables or disables the `!votekick` command entirely |
| `VoteKickTime` | `int` | `30` | Time in seconds before an active vote kick expires if not all eligible players have voted |

> **How it works:** The initiating player automatically votes YES. All other teammates (excluding the target) must **unanimously** vote YES within the time limit for the kick to pass. Any NO vote immediately fails the vote. Bots automatically vote YES. Only one active vote per team is allowed at a time, but CT and T teams may each run a vote simultaneously.

## RtvConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `false` | Enables or disables the `!rtv` (and `!rockthevote` alias) command entirely. When `false` the alias is not registered and the primary command silently no-ops. |
| `MinimumPlayersRequired` | `int` | `1` | Minimum number of non-bot players that must be connected before any RTV vote will be accepted. |
| `MinimumVotesRequired` | `int` | `1` | Floor on the YES-vote threshold. The effective threshold is `max(MinimumVotesRequired, ceil(humans * VoteThresholdRatio))`. |
| `VoteThresholdRatio` | `double` | `0.5` | Fraction of connected non-bot players whose YES votes are required to pass. With the default `0.5` and 5 humans the threshold is 3; with 6 humans it stays 3; with 7 humans it is 4. |

> **How it works:** `!rtv` is only usable during Warmup. Each player can vote YES at most once; re-running the command yields an "already voted" message. Bots are excluded from both the voter set and the human count. When the threshold is reached the match transitions to the Map Voting state via the standard `StartMapVotingPhase` flow. If a voter disconnects their vote is dropped and the threshold is re-checked against the new human count, which can immediately pass the RTV if enough humans left. The voter set is cleared on plugin reset, on Warmup map load, and after a successful RTV.

## SurrenderConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `true` | Enables or disables the `!surrender` (and `!gg` alias) command entirely. |
| `VoteTimeSeconds` | `int` | `0` | Seconds the ballot stays open. `0` falls back to `DefaultVoteTimeSeconds`. |
| `MinimumVotesRequired` | `int` | `1` | Floor on the YES-vote threshold. |
| `VoteThresholdRatio` | `double` | `1.0` | Fraction of the **whole team** whose YES votes carry the surrender, as `max(MinimumVotesRequired, ceil(teamSize * ratio))`, clamped to the team size. The default `1.0` is unanimous, which is what surrender always required. On a 5-man team `0.8` needs 4, `0.6` needs 3 and `0.5` needs 3. |
| `AutoPassTeamSize` | `int` | `2` | Teams at or below this size surrender without a ballot — with the caller's own YES counted there is nobody left to put it to. `0` always opens a vote. |

> **How it works:** `!surrender` is usable during Match and Knife Round. The caller's YES is counted automatically and they are not prompted, so the electorate is the team including them. Bots vote YES automatically. The vote closes the moment the outcome is settled rather than waiting out the timer — once the YES count reaches the threshold, or once enough NO votes make it unreachable. A voter disconnecting re-sizes the electorate and can settle the vote immediately.

## TimeoutVoteConfig Object

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `Enabled` | `bool` | `true` | Enables or disables the `!timeout` (and `!pause` alias) command entirely. |
| `VoteTimeSeconds` | `int` | `0` | Seconds the ballot stays open. `0` falls back to `DefaultVoteTimeSeconds`. |
| `MinimumVotesRequired` | `int` | `1` | Floor on the YES-vote threshold. |
| `VoteThresholdRatio` | `double` | `0.8` | Fraction of the **whole team** whose YES votes carry the timeout, same formula as `SurrenderConfig`. The default `0.8` is "everyone but one" on the 5-man teams this plugin is built around, which is what the timeout vote always required. On other team sizes it no longer tracks team−1 exactly — a 10-man team needs 8 rather than 9. |
| `AutoPassTeamSize` | `int` | `2` | Teams at or below this size take the timeout without a ballot. `0` always opens a vote. |

> **How it works:** Same electorate and early-close rules as the surrender vote. The length and number of timeouts stay on `TimeoutDurationSeconds` and `Timeouts`; this section only governs the vote that calls one.

## Commands Object

Dictionary of command configurations. Each command has a key (command name) and a `CommandInfo` object:

### CommandInfo Properties

| Variable | Type | Description |
|----------|------|-------------|
| `Permission` | `string` | Required permission to use the command (empty string = no permission required) |
| `Aliases` | `array` | List of alternative command names that trigger the same command |

### Default Commands

| Command | Permission | Aliases | Description |
|---------|------------|---------|-------------|
| `mix_reset` | `managemix` | `reset` | Resets the match state |
| `mix_start` | `managemix` | `start` | Manually starts the match |
| `forceready` | `managemix` | `fr` | Forces a player to ready status |
| `forceunready` | `managemix` | `fur` | Forces a player to unready status |
| `captain` | `managemix` | `cap`, `capt` | Sets a player as captain |
| `map` | `managemix` | `changemap` | Changes the map |
| `maps` | `managemix` | `maplist` | Shows the available maps |
| `maplist_all` | `managemix` | `allmaps`, `maps_all` | Shows every configured map, including recently played ones |
| `ready` | _(none)_ | `r` | Marks player as ready |
| `unready` | _(none)_ | `u`, `ur` | Marks player as unready |
| `revote` | _(none)_ | `rv` | Allows player to change their map vote |
| `rtv` | _(none)_ | `rockthevote` | Votes during warmup to restart the map vote (rock the vote, gated by `Rtv.Enabled`) |
| `timeout` | _(none)_ | `pause` | Calls a team timeout |
| `surrender` | _(none)_ | `gg` | Initiates team surrender vote |
| `invite` | _(none)_ | `inv` | Sends Discord invite for more players |
| `stay` | _(none)_ | `st` | Votes to stay on the same side after knife round |
| `switch` | _(none)_ | `swap` | Votes to switch sides after knife round |
| `volunteer_captain` | _(none)_ | `volcap`, `selfcapt` | Volunteers to be a captain (if `AllowVolunteerCaptains` is enabled) |
| `votekick` | _(none)_ | `vk` | Initiates a team vote to kick a teammate (if `VoteKick.Enabled` is true) |
