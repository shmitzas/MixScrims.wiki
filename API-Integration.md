# 🔌 API Integration

MixScrims provides a simple API for other Swiftly plugins to check the current match and plugin state.

---

## Setup

**1. Reference the contract DLL in your plugin:**
```
csgo/addons/swiftly/plugins/MixScrims/resources/exports/MixScrims.Contract.dll
```

**2. Get the API instance:**
```csharp
using MixScrims.Contract;

public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    
    public MyPlugin(ISwiftlyCore core) : base(core)
    {
    }
    
    public override void UseSharedInterface(IInterfaceManager interfaceManager)
    {
        if (interfaceManager.HasSharedInterface("MixScrims.API"))
        {
            try
            {
                _mixScrims = interfaceManager.GetSharedInterface<IMixScrims>("MixScrims.API");
            }
            catch (Exception ex)
            {
                // Handle error - API not available
            }
        }
    }
}
```

---

## Available Methods

### Get Current Match State
```csharp
MatchState currentState = _mixScrims.GetCurrentMatchState();
```

Returns the current match phase:

| State | Description |
|-------|-------------|
| `Warmup` | Players readying up |
| `MapVoting` | Voting for map |
| `MapLoading` | Map is loading |
| `MapChosen` | Map loaded, players readying |
| `PickingTeam` | Captains picking teams |
| `KnifeRound` | Knife round active |
| `PickingStartingSide` | Choosing sides after knife |
| `Match` | Competitive match in progress |
| `Timeout` | Team timeout active |
| `Ended` | Match finished |
| `Reset` | Match resetting |

### Get Current Plugin State
```csharp
PluginState pluginState = _mixScrims.GetCurrentPluginState();
```

Returns the plugin mode:

| State | Description | Config |
|-------|-------------|--------|
| `Production` | Normal mode | `TestMode: false` |
| `Staging` | Test mode with bots | `TestMode: true` |

---

## Usage Example

```csharp
public class MyPlugin : BasePlugin
{
    private IMixScrims? _mixScrims;
    
    public MyPlugin(ISwiftlyCore core) : base(core)
    {
    }
    
    public override void UseSharedInterface(IInterfaceManager interfaceManager)
    {
        if (interfaceManager.HasSharedInterface("MixScrims.API"))
        {
            try
            {
                _mixScrims = interfaceManager.GetSharedInterface<IMixScrims>("MixScrims.API");
            }
            catch (Exception ex)
            {
                // Handle error
            }
        }
    }
    
    public void OnPlayerCommand(CCSPlayerController player, string command)
    {
        if (_mixScrims == null) return;
        
        var matchState = _mixScrims.GetCurrentMatchState();
        
        // Block certain commands during active match
        if (matchState == MatchState.Match)
        {
            player.PrintToChat("This command is disabled during matches");
            return;
        }
        
        // Your command logic here
    }
}
```

---

## Tips

- Always check if `_mixScrims` is not null before using it
- Use the API to disable conflicting features during matches
- Respect the competitive integrity of active matches
