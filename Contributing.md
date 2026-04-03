Thank you for your interest in contributing to MixScrims! This guide covers the essentials to get you started.

---

## Ways to Contribute

- **Report Bugs** - Help identify issues
- **Suggest Features** - Propose new functionality
- **Submit Code** - Fix bugs or add features
- **Add Translations** - Support new languages
- **Improve Documentation** - Clarify or expand docs

---

## Getting Started

### Setup

1. **Fork and Clone**
   - Fork the [repository](https://github.com/Shmitzas/MixScrims-SwiftlyS2)
   - Clone your fork: `git clone https://github.com/YOUR_USERNAME/MixScrims-SwiftlyS2.git`

2. **Install Requirements**
   - .NET 10 SDK
   - IDE (Visual Studio, Rider, or VS Code)

3. **Build the Project**
   ```bash
   dotnet build -c Release
   ```

---

## Making Code Changes

### Basic Workflow

1. **Create a branch**
   ```bash
   git checkout -b fix/my-bugfix
   ```

2. **Make your changes**
   - Look at existing code for examples
   - Keep changes focused and simple
   - Test your changes

3. **Commit and push**
   ```bash
   git add .
   git commit -m "Fix: description of what you fixed"
   git push origin fix/my-bugfix
   ```

4. **Create Pull Request**
   - Go to GitHub and click "Pull Request"
   - Describe what you changed and why
   - Wait for review

### Code Style

Follow the existing code patterns you see in the project:

- **Classes and Methods**: `PascalCase`
- **Private fields**: `_camelCase` 
- **Local variables**: `camelCase`
- Put opening braces on new lines
- Add comments for complex logic

**Example:**
```csharp
public class MatchManager
{
    private readonly ILogger _logger;

    public void StartMatch()
    {
        var playerCount = GetPlayerCount();
        // Logic here
    }
}
```

### Commands File Structure

Each command is its own `.cs` file inside `src/Commands/Admin/` or `src/Commands/Player/`. Every file declares a single `public partial class MixScrims` with one command handler method:

```
src/Commands/
├── Admin/
│   ├── MixReset.cs          # !mix_reset
│   ├── MixStart.cs          # !mix_start
│   ├── ForceReady.cs        # !forceready
│   ├── ForceUnready.cs      # !forceunready
│   ├── Captain.cs           # !captain
│   ├── Map.cs               # !map
│   ├── Maps.cs              # !maps
│   └── MaplistAll.cs        # !maplist_all
└── Player/
    ├── Ready.cs             # !ready
    ├── Unready.cs           # !unready
    ├── Revote.cs            # !revote
    ├── Timeout.cs           # !timeout
    ├── Surrender.cs         # !surrender
    ├── Stay.cs              # !stay
    ├── Switch.cs            # !switch
    ├── Invite.cs            # !invite
    ├── VolunteerCaptain.cs  # !volunteer_captain
    └── VoteKick.cs          # !votekick
```

When adding a new command:
1. Create a new `.cs` file in the appropriate subdirectory
2. Register the handler in `commandHandlers` dict inside `RegisterCommands()` in `src/Main.cs`
3. Add a config entry to `Config.Commands` with aliases and permissions

### Testing

Before submitting:
1. Build successfully: `dotnet build -c Release`
2. Enable `"TestMode": true` in config and test your changes
3. Make sure you didn't break existing features

---

## Adding Translations

1. **Copy the English file**
   ```bash
   cp resources/translations/en.jsonc resources/translations/YOUR_LANG.jsonc
   ```

2. **Translate the values**
   - Keep all keys the same
   - Translate only the text values
   - Keep placeholders like `{0}`, `{1}` unchanged
   - Keep color codes like `[red]`, `[green]`

3. **Test in-game**
   - Change your Steam language
   - Verify messages display correctly

4. **Submit PR** with your translation file

---

## Reporting Bugs

**Before reporting**, check if the issue already exists in [GitHub Issues](https://github.com/Shmitzas/MixScrims-SwiftlyS2/issues).

**Include in your report:**
- What happened vs what you expected
- Steps to reproduce the issue
- Plugin version, Swiftly version, CS2 version
- Any error messages from console
- Relevant config settings

---

## Suggesting Features

Have an idea? Open a [GitHub Discussion](https://github.com/Shmitzas/MixScrims-SwiftlyS2/discussions) or Issue describing:
- What problem it solves
- How it would work
- Who would benefit from it

---

## Pull Request Tips

### Good PR Titles
✅ `Fix: Timeout not working in overtime`  
✅ `Add: German translation`  
✅ `Improve: Ready check logic`  

❌ `Fixed bug`  
❌ `Update`  
❌ `Changes`

### In Your PR Description
- Explain what you changed and why
- Mention how you tested it
- Link related issues if any

---

## Getting Help

- Check the wiki documentation first
- Search [existing issues](https://github.com/Shmitzas/MixScrims-SwiftlyS2/issues)
- Ask in [GitHub Discussions](https://github.com/Shmitzas/MixScrims-SwiftlyS2/discussions)

---

## Code of Conduct

- Be respectful and constructive
- Maintainers are volunteers - be patient
- Help others when you can

Thank you for contributing! 🎉
