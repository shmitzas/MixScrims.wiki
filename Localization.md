MixScrims supports multiple languages through Swiftly's JSONC-based localization system.

---

## Requirements

The language code must match CS2's language system exactly. Anything else falls back to English.

**Translation Files Location:**
```
csgo/addons/swiftlys2/plugins/MixScrims/resources/translations/
├── en.jsonc          # English (default)
├── lt.jsonc          # Lithuanian
├── pt-BR.jsonc       # Portuguese (Brazil)
├── zh-CN.jsonc       # Simplified Chinese
└── [cs2-lang].jsonc  # Your CS2-supported language
```

Swiftly automatically detects player language from Steam/CS2 settings.

---

## Translation Keys

All translation keys are in `en.jsonc`. Main categories:

- **server_prefix** - Chat message prefix
- **announcement.*** - Ready status, captains, timeouts, map voting, state changes, team
  picking, knife round, surrender, vote kick
- **command.*** - Command responses
- **command_reminders.*** - Periodic reminders
- **error.*** - Error messages
- **info.*** - Disconnects, clan tags, center messages
- **menu.*** - Voting and picking menus

**147 keys.** Refer to en.jsonc for the complete list.

---

## Format Rules

### Colors

| Family | Codes |
|--------|-------|
| Red | `[red]`, `[darkred]`, `[lightred]` |
| Green | `[green]`, `[lime]`, `[olive]` |
| Blue | `[blue]`, `[lightblue]`, `[darkblue]`, `[bluegrey]` |
| Yellow / orange | `[yellow]`, `[lightyellow]`, `[gold]`, `[orange]` |
| Purple | `[purple]`, `[lightpurple]`, `[magenta]` |
| Neutral | `[default]`, `[white]`, `[grey]`, `[gray]`, `[silver]` |

That is every code SwiftlyS2 accepts; `[grey]` and `[gray]` are the same colour. The header
comment inside `en.jsonc` lists a shorter set and omits `[orange]`, which the file itself uses
23 times — the table above is the one to trust.

Only eight of the codes appear in the shipped `en.jsonc` at all: `[default]` (144 uses),
`[lime]` (63), `[red]` (62), `[gold]` (30), `[lightblue]` (24), `[orange]` (23), `[darkred]`
(2) and `[grey]` (2). The other fourteen are available but unused.

### Placeholders
Use `{0}`, `{1}`, `{2}`, etc. - must match en.jsonc exactly.

### HTML Tags
Some center messages use HTML.
See [Swiftly HTML Styling Documentation](https://swiftlys2.net/docs/guides/html-styling/)

---

## Creating a Translation

1. **Verify CS2 supports your language** - Check CS2 settings
2. **Copy en.jsonc** as template
3. **Rename** to CS2 language code (e.g., `de.jsonc`, `fr.jsonc`)
4. **Translate values only** - Keep all keys unchanged
5. **Preserve placeholders** - Same count and order as en.jsonc
6. **Keep color codes** - Copy exactly from en.jsonc
7. **Save as UTF-8 without BOM**
8. **Test in-game** with CS2 language set correctly

### Example

```jsonc
{
  // ❌ Wrong - placeholders reordered, [default] dropped
  "announcement.ready_status": "[[lime]{1}/[red]{0}] Spieler bereit"

  // ✅ Correct - only the text is translated
  "announcement.ready_status": "[[red]{0}[default]/[lime]{1}[default]] Spieler bereit"
}
```

---

## Command Reminders

Entries are bare key names - the `command_reminders.` prefix is added at lookup.

```jsonc
"CommandRemindersLocalization": ["timeout", "ready", "invite", "rtv"]
```

---

## Translation file not loading

Everything else is on the [Troubleshooting](Troubleshooting) page; this one symptom is specific
to translations.

- Verify CS2 supports the language, and that the filename is the exact CS2 code
- The file belongs in `resources/translations/`, next to `en.jsonc`
- Restart the server or reload the plugin — translations are read at load

---

**Related:** [Troubleshooting](Troubleshooting) | [Configuration](Configuration) |
[Contributing](Contributing) | [Installation](Installation)
