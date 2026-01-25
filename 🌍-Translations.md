The plugin supports multiple languages through JSON localization files.

### Translation Files

Located in `resources/translations/`:
- `en.jsonc` - English (default)
- Add more languages by creating new files (e.g., `lt.jsonc`, `pl.jsonc`)

### Adding New Language

1. Copy `en.jsonc` to new language file
2. Translate all string values
3. Keep keys unchanged
4. Swiftly will auto-detect available languages

### Color Codes

Messages support color codes:
```
[default], [darkred], [green], [lightyellow], [lightblue], 
[olive], [lime], [red], [purple], [grey], [yellow], [gold], 
[silver], [blue], [darkblue], [bluegrey], [magenta], [lightred]
```

Example:
```json
"serverPrefix": "[ [darkred]MyServer [default]]"
```
