# Troubleshooting

`DetailedLogging: true` in `config.jsonc` logs every phase change, ready check and vote. Warnings and errors always print.

---

## Startup

| Problem | Cause | Solution |
|---------|-------|----------|
| MixScrims does not load | SwiftlyS2 older than 1.5.0 | Update SwiftlyS2 |
| MixScrims does not load | `config.jsonc` is not valid JSON | Fix it. `//` comments are allowed |
| Config edits are ignored | Edited a copy outside `addons/swiftlys2/configs/plugins/MixScrims/` | Edit the files there |
| A setting change did nothing | It applies on restart or at the next warmup | See [Configuration](Configuration) |
| Warning on every save: `MixScrims: config.jsonc reloaded (command names stay bound until plugin reload).` | — | Expected. `maps.jsonc` and `discord_config.jsonc` log their own `reloaded` line |
| Error: `maps.jsonc: 9 map entries carry neither "Name" nor "Id"` | `maps.jsonc` is in the format used before 1.12.0 | Rewrite each entry as `{ "Name": "Mirage", "Id": "de_mirage" }` — [Maps](Maps) |
| Warning at start: `Config: AutoResetOnLeave.Enabled is true but AutoResetOnLeave.MinimumPlayersRequired is 0` | At `0`, the reset never fires | Set it, usually to `MinimumReadyPlayers` |
| The server's rules never change between phases | The cfg files are not in `csgo/cfg/mixscrims/` | Copy them — [Installation](Installation#steps) |

---

## Ready-up

| Problem | Cause | Solution |
|---------|-------|----------|
| Everyone typed `!ready` and nothing happens | With more than `MinimumReadyPlayers` connected, all must be ready — spectators and bots too | `!forceready`, kick the bots, or set `RequireAllConnectedPlayersToBeReady` to `false` |
| Nothing starts with a few players | Fewer than `MinimumReadyPlayers` are connected | Lower it, or `!invite` |
| `!forceready` or `!mix_start` answers **Not enough players!** | Fewer than `MinimumReadyPlayers` are connected | Set `AdminCommandsBypassPlayerLimit` to `true` |
| No **READY** tags on the scoreboard | `ShowReadyStatusInScoreboard` is `false` | Set it `true`. Applies from the next warmup |
| The **READY** tag blinks off | Another plugin, such as VipCore or K4-Guilds, writes clan tags | Expected: MixScrims rewrites it every second |

---

## Match flow

| Problem | Cause | Solution |
|---------|-------|----------|
| **No maps found!** at the map vote, then nothing happens | No map left to offer: all were played within `DisallowVotePreviousMaps`, or `maps.jsonc` is empty | Add maps or lower `DisallowVotePreviousMaps`, then `!mix_reset` |
| The vote never offers the map just played | `DisallowVotePreviousMaps`. `0` still leaves out the last map | Expected — [Maps](Maps#map-vote) |
| A blank button in the map vote | A map entry has an `Id` but no `Name` | Give it a `Name` |
| **Critical error - Captains cannot be assigned** | Fewer than two players to draw captains from | Expected on an empty server |
| Team picking resets to warmup | A captain left, with `ResetOnCaptainLeave` on | Expected, or set it `false` |
| A captain holds up team picking | `PickTimeoutSeconds` is `0` | Set it |
| The knife round goes to a random team | The round timed out or drew | Expected |
| **You are not the victorious team captain!** | Only the winning captain picks the side | Expected |
| The match resets part-way | `AutoResetOnLeave`: too few players stayed | Expected, or turn it off |
| A player joining mid-match is kicked: **Match started and you were not picked** | `PreventNotPickedPlayersFromJoiningOngoingMatch` or `KickPlayersNotInMatch` | Expected — including a player returning after a disconnect |
| **CT team is full!** mid-match | That team already holds half of `MinimumReadyPlayers` | Expected |
| The server misbehaves after `!map` mid-match | `!map` keeps the phase | `!mix_reset` first |
| Menus never open, and the match stalls | `SuppressBuiltInMenus` is on with no plugin drawing them | Set it `false` and restart |

---

## Votes

| Problem | Cause | Solution |
|---------|-------|----------|
| `!rtv` gives no reply | `Rtv.Enabled` is `false` | Set it `true` |
| `!timeout` or `!surrender` gives no reply | A vote of that kind is already open, for either team | Wait for it to close |
| **Timeout is already pending for the next round!** | A timeout is waiting for the next round | Expected |
| **Your team has 0/3 timeouts remaining!** | The team has used its `Timeouts` | Expected |
| A vote kick fails at once | A teammate voted No | Expected |
| A team surrenders without a vote | It has `Surrender.AutoPassTeamSize` players or fewer | Expected, or set it `0` |

---

## Commands

| Problem | Cause | Solution |
|---------|-------|----------|
| An admin command is refused | Missing `managemix` | Grant it |
| Changing `Permission` did nothing | It is not read | Use SwiftlyS2's `configs/command_overrides.jsonc` — [Commands](Commands#command-aliases) |
| An alias change did nothing | Aliases are read at start | Restart |
| An alias stopped working | Its command is missing from `Commands` | Add it back |
| `!vk`, `!volcap` or `!rockthevote` is an unknown command | Its feature was off at start | Turn it on and restart |
| `!captain` from the console does nothing | It opens a menu, so it needs a player | Use it in game |
| Menu keys feel reversed | Since 1.12.3, menus use SwiftlyS2's keys: **Shift** up, **F** down | Rebind them — [Menus](Menus#keys) |

---

## Discord and messages

| Problem | Cause | Solution |
|---------|-------|----------|
| `!invite` posts nothing | Wrong `WebhookUrl`, or the server cannot reach `discord.com`. The console logs Discord's status code | Fix the URL or the firewall |
| Discord shows `{0}` | `{0}` works only in `Content`, `Title`, `Description`, `Footer` and each field's `Name` and `Value` | Move it |
| The **Connect** link goes nowhere | It still reads `ip:port` | Put in your address — [Discord Invites](Discord-Invites#setup) |
| Chat names **ExampleServer** | The shipped placeholder | Edit the translation files — [Localization](Localization#editing-messages) |
| Messages ignore a player's own language | MixScrims uses the server's language | Expected. Set `Language` in SwiftlyS2's `configs/core.jsonc` |
| Translation edits are gone after an update | The update replaced the files | Keep a copy and reapply it |

---

## Leavers

| Problem | Cause | Solution |
|---------|-------|----------|
| Leavers are never punished | `PunishPlayerLeaves` is `false` | Set it `true` |
| Leavers are never punished | `PlayerLeavePunishment.Sensitivity` is not `0`, `1` or `2` | Fix it |
| Some leavers are not punished | They left in a phase `Sensitivity` leaves out | Raise it |
| Some leavers are not punished | They came back within `WaitBeforePunishmentSeconds`, or the server was empty by then | Expected |
| Leavers are never banned | `ServerCommand` names a command the server does not have | Install a ban plugin, or change it. Test it in the console first |
