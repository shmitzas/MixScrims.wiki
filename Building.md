This guide will help you build the MixScrims plugin from source code.

---

## Prerequisites

Before you start, make sure you have:
- **Git** - To clone the repository ([Download Git](https://git-scm.com/downloads))
- **.NET 10 SDK** - To build the project ([Download .NET](https://dotnet.microsoft.com/download))
- **Code Editor** - Visual Studio, Rider, or VS Code (optional, but helpful)

---

## Quick Start

### 1. Get the Code

Open your terminal and run:

```bash
git clone https://github.com/Shmitzas/MixScrims-SwiftlyS2.git
cd MixScrims-SwiftlyS2
```

### 2. Build the Project

```bash
dotnet build -c Release
```

### 3. Publish the Plugin

```bash
dotnet publish -c Release
```

---

## Where to Find Your Files

After publishing, you'll find your plugin files at:

**Main plugin folder:**
```
MixScrims/build/publish/MixScrims/
```

**What's included:**
- Plugin DLL files in the main folder
- Server configs in `cfg/mixscrims/`
- Translation files in `resources/translations/`
- API contract in `resources/exports/MixScrims.Contract.dll`

---

## Development Setup

### Working with the Code

1. **Open the project** in your preferred editor:
   - Visual Studio: Open `MixScrims-SwiftlyS2.sln`
   - VS Code: Open the folder
   - Rider: Open the solution file

2. **Make your changes** to the code

3. **Test your changes** by building: `dotnet build`

4. **Publish when ready**: `dotnet publish -c Release`

### Applying Changes

Rebuild, publish, copy the output over the plugin folder on your server, then restart it.

`config.jsonc`, `maps.jsonc` and `discord_config.jsonc` are re-read when the file changes, so
config edits need no restart. Command names and aliases stay bound until the plugin reloads.

---

## Common Issues

Build-time problems only. Anything that goes wrong once the plugin is on a server is on the
[Troubleshooting](Troubleshooting) page.

**"dotnet command not found"**
- Make sure .NET 10 SDK is installed
- Restart your terminal after installing

**Build errors**
- Make sure you're in the project folder
- Check that all dependencies are restored: `dotnet restore`

**Need help?**
- Check the [GitHub Issues](https://github.com/Shmitzas/MixScrims-SwiftlyS2/issues)
- Ask in [GitHub Discussions](https://github.com/Shmitzas/MixScrims-SwiftlyS2/discussions)

---

## Next Steps

After building:
1. Copy the `MixScrims` folder from `build/publish/` to your server's Swiftly plugins directory
2. Configure the plugin (see [Configuration](Configuration))
3. Restart your server
