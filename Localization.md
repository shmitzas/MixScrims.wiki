# Localization

MixScrims's chat, centre-screen and menu text is in `addons/swiftlys2/plugins/MixScrims/resources/translations/`, one `.jsonc` file per language.

- Every player sees the server's language — `Language` in SwiftlyS2's `configs/core.jsonc` — whatever their game is set to.
- Files are read at start. **Restart after editing.**
- An update replaces these files. Keep a copy of your changes.

---

## Languages

| File | Language |
|------|----------|
| `en.jsonc` | English |
| `lt.jsonc` | Lithuanian |
| `pt-BR.jsonc` | Portuguese (Brazil) |
| `zh-CN.jsonc` | Chinese (Simplified) |

---

## Editing messages

Change the text after the colon and keep the key. Three messages name a placeholder server:

| Key | Shipped text |
|-----|--------------|
| `command.invite` | **… sent an invite to ExampleServer Discord** |
| `command_reminders.invite` | **Use !invite to send an invitation to ExampleServer Discord!** |
| `error.no_maps_configured` | **No maps found! Contact ExampleServer admins!** |

```jsonc
{
  "command.invite": "[lime]{0} [default]sent an invite to [lightblue]My Server Discord"
}
```

- `{0}`, `{1}`, … are filled in by MixScrims. Keep all of them, in any order.
- Colour tags such as `[lime]` and `[default]` are listed in SwiftlyS2's [chat styling guide](https://swiftlys2.net/docs/guides/chat-and-html-styling).
- Keys starting `info.center.` and `announcement.surrender.success.` are centre-screen HTML, so they use `<span>` tags instead.

| Keys | Text |
|------|------|
| `announcement.*` | Phase and vote announcements in chat |
| `command.*`, `error.*` | Replies to commands |
| `command_reminders.*` | The rotating reminders |
| `menu.*` | Menu titles, the **Yes** / **No** and **Switch** / **Stay** buttons, the captain slot rows, and **Match control**'s rows and phase names |
| `info.clan_tag.*` | Scoreboard tags: **READY**, **NOT READY**, **Captain CT**, **Captain T** |
| `info.kick_reason.*` | What a kicked player sees |
| `info.center.*` | Centre-screen counters |
| `server_prefix` | The chat prefix, while `GlobalServerPrefix` is `""` |

---

## Command reminders

`CommandRemindersLocalization` in [`config.jsonc`](Configuration#command-reminders) lists the reminders by name; each name is a `command_reminders.<name>` key. To add one, add the key to the translation file and the name to the list.

`command_reminders.reset` advertises a `!vote_reset` command MixScrims does not have. Leave it off the list.

---

## Adding a language

1. Copy `en.jsonc` to a file named for SwiftlyS2's [language code](https://swiftlys2.net/docs/development/translations#language-codes), such as `de.jsonc`.
2. Translate the values. Keep every key, placeholder, colour tag and HTML tag.
3. Save as UTF-8.
4. Set `Language` in `configs/core.jsonc` to the code, and restart.
