- [Getting Started](#getting-started)
- [Making Code Changes](#making-code-changes)
- [Adding Translations](#adding-translations)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Pull Request Tips](#pull-request-tips)
- [Getting Help](#getting-help)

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
- Comment what the code cannot say itself - a constraint that lives in another file, or why
  a particular value was chosen. Not what the next line already says.

### Commands File Structure

Each command is its own `.cs` file inside `src/Commands/Admin/` or `src/Commands/Player/`.
Every file declares a single `public partial class MixScrims` with one command handler method:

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
    ├── Rtv.cs               # !rtv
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
3. Add a config entry to `Config.Commands` with the command's aliases. Do **not** rely on
   `CommandInfo.Permission` — it is never read; the permission comes from the third argument of
   the `[Command]` attribute on the handler, e.g.
   `[Command("mix_start", false, "managemix", HelpText = "…")]`

### Testing

Before submitting:
1. Build successfully: `dotnet build -c Release`
2. Enable `"TestMode": true` in config and test your changes
3. Walk the [Testing Guide](Testing-Guide)
4. Make sure you didn't break existing features

---

## Adding Translations

Follow [Localization](Localization#creating-a-translation), then open a PR with your
`resources/translations/[cs2-code].jsonc` file.

---

## Reporting Bugs

**Before reporting**, check if the issue already exists in
[GitHub Issues](https://github.com/Shmitzas/MixScrims-SwiftlyS2/issues).

**Include in your report:**
- What happened vs what you expected
- Steps to reproduce the issue
- Plugin version, Swiftly version, CS2 version
- Any error messages from console
- Relevant config settings

---

## Suggesting Features

Have an idea? Open a
[GitHub Discussion](https://github.com/Shmitzas/MixScrims-SwiftlyS2/discussions) or Issue describing:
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

Thank you for contributing! 🎉
