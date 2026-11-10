# Installation

## Requirements

- SwiftlyS2 1.5.0 or newer
- For leave punishment only: a plugin that provides the ban command in `PlayerLeavePunishment.ServerCommand`, `sw_ban` by default
- For `!invite` only: a Discord webhook — [Discord Invites](Discord-Invites)

---

## Steps

1. Unzip the release into `addons/swiftlys2/plugins/`.
2. Copy `addons/swiftlys2/plugins/MixScrims/cfg/mixscrims/` to `csgo/cfg/mixscrims/`.
3. Grant admins the `managemix` permission: list their SteamID64s under `Permissions.Players` in SwiftlyS2's `configs/permissions.jsonc`, or use your admin plugin.
4. Restart the server.

Without step 2 the server's rules never change between warmup, the knife round and the match.

---

## Where things are

| What | Path |
|------|------|
| Plugin | `addons/swiftlys2/plugins/MixScrims/` |
| Config | `addons/swiftlys2/configs/plugins/MixScrims/` — `config.jsonc`, `maps.jsonc`, `discord_config.jsonc`, created on first start |
| Phase cfg files | `csgo/cfg/mixscrims/` — [Match Flow](Match-Flow#cfg-files) |
| Translations | `addons/swiftlys2/plugins/MixScrims/resources/translations/` |
| API contract | `addons/swiftlys2/plugins/MixScrims/resources/exports/MixScrims.Contract.dll` |

---

## Verify

| Check | Expect |
|-------|--------|
| `!ready` | **… is now ready!**, and the ready counter in the centre of the screen |
| The warmup timer | Paused, so warmup never ends on its own |
| `!mix_reset`, as an admin | **… reset Mix!** |

To run a whole match without ten players, set `TestMode` to `true`: bots fill the server and count as ready. Set it back before a real match.

---

## Updating

Replace the plugin folder and restart. Your config files are kept, and settings new in the release are added to them with their defaults. Then:

- Copy the release's cfg files over `csgo/cfg/mixscrims/` if they changed, and reapply your own edits.
- Reapply your translation edits: the update replaces those files.
