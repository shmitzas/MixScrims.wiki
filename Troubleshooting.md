Each heading below is the symptom you see on the server. Find yours, then work down the list
under it.

If you are still setting the plugin up, read [Installation](Installation) first — most problems
here are a step that was skipped.

## Your config edits have no effect

Almost always the wrong directory. MixScrims reads **`configs/plugins/`**, not `plugins/`:

```
csgo/addons/swiftlys2/configs/plugins/MixScrims/config.jsonc   <- correct
csgo/addons/swiftlys2/plugins/MixScrims/config.jsonc           <- never read
```

The second path is where the DLL lives. A `config.jsonc` placed next to the DLL is ignored, and
the plugin keeps using the real file in `configs/` — so your edits appear to vanish.

Older versions of this wiki printed the wrong path. If you followed it, move your file.

## You changed an alias and the old one still works

Alias changes need a **plugin reload**, not just a config save.

Most of `config.jsonc` reloads live when you save it. Command names and aliases are bound once
at load, so they stay as they were until MixScrims is reloaded or the server restarts.

The server console prints a warning on every save saying as much.

## The plugin does not load at all

No MixScrims messages, no commands.

1. Confirm the DLL is at `csgo/addons/swiftlys2/plugins/MixScrims/MixScrims.dll`.
2. Confirm the .NET 10 runtime is installed — SwiftlyS2 needs it and will not load managed
   plugins without it.
3. Read the server console from the top. A plugin that fails to load says so at startup, and
   the message names the cause.

## No config files were created

MixScrims writes `config.jsonc`, `maps.jsonc` and `discord_config.jsonc` on its first successful load.

1. If the plugin did not load, nothing is written — fix that first.
2. Check that the server process can write to
   `csgo/addons/swiftlys2/configs/plugins/`. On Linux this is usually the wrong owner on the directory.
3. Start the server fully. A map change alone does not re-run plugin load.

You can also copy the example from [Configuration](Configuration#example-configjsonc) and save
it yourself.

## A chat command does nothing

1. **Check the state.** Most commands only work in certain states. `!timeout` is `Match` only,
   `!stay` and `!switch` are `PickingStartingSide` only. See [Commands](Commands).
2. **Check the feature flag.** `!votekick`, `!invite` and `!volunteer_captain` each reply
   "disabled" when their setting is off. `!rtv` is the one exception — with `Rtv.Enabled`
   off it returns silently, so no reply at all is the symptom.
3. **Check the alias.** `!vk`, `!volcap`, `!selfcapt` and `!rockthevote` are only registered
   while their feature is on, so they read as unknown commands. `!inv` stays registered
   regardless. The full command name always works.
4. **Check the prefix.** Commands are typed in chat with `!`.
5. **For admin commands, check the permission.** `sw_perms <steamid64>` should list `managemix`.

## Players are ready but the match never starts

1. Compare the number of ready players against `MinimumReadyPlayers`.
2. If `RequireAllConnectedPlayersToBeReady` is `true`, *everyone* connected must ready up —
   including a spectator who just joined to watch.
3. As an admin, `!forceready` readies everyone, and `!mix_start` starts the match outright.

Turn on `"DetailedLogging": true` to see the ready check run in the console.

## Server settings do not change between states

The `.cfg` files are missing or in the wrong place. All seven belong in `csgo/cfg/mixscrims/`.

Test one by hand in the server console:

```
exec mixscrims/warmup.cfg
```

If that prints an error, the file is not where the server expects it. If it works but MixScrims
still has no effect, check the console during a state change — each state execs its own file.

## `!invite` posts nothing to Discord

1. `EnableDiscordInvites` must be `true` in `discord_config.jsonc`.
2. The cooldown may still be running. `DiscordInviteDelayMinutes` defaults to 5.
3. Test the webhook URL on its own:

   ```bash
   curl -X POST -H "Content-Type: application/json" \
     -d '{"content": "Test message"}' \
     YOUR_WEBHOOK_URL
   ```

   No message in Discord means the URL is wrong or the webhook was deleted there. Make a new one
   and paste it in again.
4. The game server needs outbound internet access to reach `discord.com`.

## The Discord message shows `{0}` instead of a number

`{0}` is only replaced in six places: `Content`, and the embed's `Title`, `Description`,
`Footer`, plus each field's `Name` and `Value`.

Anywhere else — `WebhookUrl`, `Username`, `AvatarUrl`, `Color`, `Inline` — it is left as typed.

There is no `{1}`. If you wrote one expecting a connect address, replace it with the address itself.

## Leavers are never punished

1. `PunishPlayerLeaves` must be `true`.
2. **Check `Sensitivity`.** Only `0`, `1` and `2` do anything. Any other number punishes in no
   state at all, while the feature still looks enabled. See
   [Configuration](Configuration#leavepunishment-object).
3. The state matters. At the default `Sensitivity` of `2`, leaving during warmup or map voting
   is not punished.
4. `WaitBeforePunishmentSeconds` defaults to 300 — a player who reconnects within five minutes
   is not punished.
5. `ServerCommand` must be a command your server actually has. The default assumes a Swiftly ban
   plugin. Test it by hand:

   ```
   sw_ban 76561198012345678 15 "Test ban"
   ```

## Still stuck

Turn on detailed logging and reproduce the problem:

```jsonc
"DetailedLogging": true
```

The console then prints each state change, ready check and vote as it happens. Turn it back off
afterwards — it is noisy on a busy server.
