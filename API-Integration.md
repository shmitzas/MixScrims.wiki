Why the MixScrims API is shaped the way it is — what the shared interface promises,
where authority sits, and the reasoning behind suppression, the drivers and the thread rules.
Read it once before you build against the API.

| Page | Answers |
|---|---|
| [API Reference](API-Reference) | *What* every member is — signatures, payloads, guards, return values |
| [Controlling Match Flow](Controlling-Match-Flow) | *How* your plugin drives votes, picks and sides, and reads the result back |
| [Replacing the Built-in UI](Replacing-The-Built-In-UI) | *How* your plugin renders the prompts once MixScrims' own are suppressed |
| [Events](Events) | Per-event semantics, ordering and snapshot pairings |

- [Where authority sits](#where-authority-sits)
- [Acquire the contract safely](#acquire-the-contract-safely)
- [Return values](#return-values)
- [Held decisions](#held-decisions)
- [Thread affinity](#thread-affinity)
- [Event replay](#event-replay)
- [Bots and SteamID 0](#bots-and-steamid-0)
- [Suppression](#suppression)
- [Player-initiated commands](#player-initiated-commands)
- [Glossary](#glossary)

---

## Where authority sits

The phase machine, the tallies, the eligible voters, who picks next, when a phase ends —
all of it stays inside MixScrims. You observe it, ask it to change, and draw it.

The surface is therefore mostly reads with a few guarded writes.
Wherever you might reimplement a rule, you are handed the entry point the built-in menu uses,
so the rule exists once.

Members are added, never changed or removed. What happens *inside* a member is a weaker
promise — thread rules especially.

## Acquire the contract safely

Two failure modes, both silent: a contract DLL you shipped yourself, and a contract DLL
that is not there at all. The second takes every plugin on the server down.

**A copied contract DLL is a different type.** .NET identifies a type by its assembly,
so shipping your own `MixScrims.Contract.dll` beside your plugin gives you a second
`IMixScrims` that the lookup will never match. No error, no log line — your plugin behaves
exactly as if MixScrims were not installed.

**A missing contract throws at your caller, not inside your `try`.** The CLR resolves a
method's type references while JIT-compiling it, before the body runs and therefore before any
`try` block in it exists. If the assembly is absent, the exception lands in whoever called your
acquire method and escapes your `catch`.

Three rules follow:

- The probe that asks whether the interface is registered must not name the contract type —
  not even to null a field of that type, because reading or writing a field resolves it.
- A method that does name the type carries `[MethodImpl(MethodImplOptions.NoInlining)]`
  whenever a method that runs regardless of availability calls it, so the JIT cannot lift the
  type reference up into that caller.
- Every later method that mentions the type — a null check included — gates on a plain `bool`
  set once.

An event handler needs no attribute of its own. It is reached only as a delegate built inside
the gated region, and a delegate target is never inlined into the method that creates it.

None of this is specific to MixScrims. It applies to any soft dependency whose assembly may
legitimately be absent.

### Reference the contract

Compile-time only, so nothing lands in your `publish/` output.
With the contract project in your solution:

```xml
<ItemGroup>
  <ProjectReference Include="..\MixScrims.Contract\MixScrims.Contract.csproj"
                    ExcludeAssets="runtime">
    <Private>false</Private>
  </ProjectReference>
</ItemGroup>
```

With only the shipped DLL, copied
from `csgo/addons/swiftlys2/plugins/MixScrims/resources/exports/`:

```xml
<ItemGroup>
  <Reference Include="MixScrims.Contract">
    <HintPath>$(MSBuildThisFileDirectory)MixScrims.Contract.dll</HintPath>
    <ExcludeAssets>runtime</ExcludeAssets>
    <Private>false</Private>
  </Reference>
</ItemGroup>
```

Either way, verify `MixScrims.Contract.dll` is **absent** from your build output.

### The acquire pattern

```csharp
using System;
using System.IO;
using System.Runtime.CompilerServices;
using Microsoft.Extensions.Logging;
using MixScrims.Contract;
using SwiftlyS2.Shared;
using SwiftlyS2.Shared.Plugins;

[PluginMetadata(
    Id = "MyPlugin",
    Version = "1.0.0",
    Name = "MyPlugin",
    Author = "you",
    Description = "Drives MixScrims."
)]
public sealed class MyPlugin : BasePlugin
{
    private const string MixScrimsKey = "MixScrims.API";

    private IMixScrims? _mixScrims;
    private volatile bool _mixScrimsAvailable;   // gate on this, never on the field

    public MyPlugin(ISwiftlyCore core) : base(core) { }

    public override void ConfigureSharedInterface(IInterfaceManager im) { }

    // Cold boot.
    public override void UseSharedInterface(IInterfaceManager im) => Acquire(im);

    // Hot reload, or MixScrims loading after you.
    public override void OnSharedInterfaceInjected(IInterfaceManager im) => Acquire(im);

    public override void Load(bool hotReload)
    {
        // Names no contract type: on a hot reload the fields are still stale here.
    }

    public override void OnAllPluginsLoaded()
    {
        if (!_mixScrimsAvailable)
        {
            Core.Logger.LogWarning("MixScrims.API unavailable - this plugin will do nothing.");
            return;
        }

        WireUp();
    }

    public override void Unload()
    {
        if (_mixScrimsAvailable) Unwire();
    }

    // The probe: names no contract type, so it JITs with MixScrims absent.
    private void Acquire(IInterfaceManager im)
    {
        bool registered;
        try { registered = im.HasSharedInterface(MixScrimsKey); }
        catch (Exception ex)
        {
            _mixScrimsAvailable = false;
            Core.Logger.LogWarning("HasSharedInterface threw: {Message}", ex.Message);
            return;
        }

        try
        {
            if (registered) AcquireInner(im);
            else ClearInner();
        }
        catch (Exception ex) when (ex is FileNotFoundException
                                      or TypeLoadException
                                      or BadImageFormatException)
        {
            _mixScrimsAvailable = false;
            Core.Logger.LogWarning("MixScrims.Contract is not loadable: {Message}", ex.Message);
        }
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private void AcquireInner(IInterfaceManager im)
    {
        im.TryGetSharedInterface<IMixScrims>(MixScrimsKey, out var api);
        _mixScrims = api;
        _mixScrimsAvailable = api != null;
    }

    // Nulling the field resolves the field's type, so this cannot sit in Acquire either.
    [MethodImpl(MethodImplOptions.NoInlining)]
    private void ClearInner()
    {
        _mixScrims = null;
        _mixScrimsAvailable = false;
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private void WireUp() => _mixScrims!.MatchStateChanged += OnMatchStateChanged;

    [MethodImpl(MethodImplOptions.NoInlining)]
    private void Unwire() => _mixScrims!.MatchStateChanged -= OnMatchStateChanged;

    // Reached only as a delegate built in WireUp, so it needs no attribute of its own.
    private void OnMatchStateChanged(MatchState oldState, MatchState newState)
        => Core.Logger.LogInformation("{Old} -> {New}", oldState, newState);
}
```

Availability is settled in `OnAllPluginsLoaded`, not `Load` — during `Load` the fields are
still stale on a hot reload. `IMixScrims` implements `IDisposable`, but MixScrims owns the
instance and disposes it; drop your reference and nothing more.

## Return values

A driver returns `void`. Success is decided by a pipeline that has not finished running
when the call returns, so the matching event is the confirmation — which is what you would rely
on anyway if your plugin attached mid-match.

`AddPlayerToPicked*Players` does not overlap with the pick driver: it appends to a list
and stops. Use it to seed a roster decided elsewhere, not to make a pick.

## Held decisions

[The hold flag](API-Reference#setphaseprogressionheld--isphaseprogressionheld) names four
specific decisions; everything else MixScrims does during a phase carries on. Two consequences:

- `!rtv` and map voting look like progression and are not, because in both a *player* decides.
- Three of the four raise no event — a decision MixScrims declines to take announces nothing.
  Read state instead.

## Thread affinity

CS2 natives are not thread-safe, and an off-thread call kills the server process rather
than failing in a way a `catch` can see — the rule, the per-member table and the four members
that must **not** be marshalled are in
[API Reference — Thread affinity](API-Reference#thread-affinity).

Calls often arrive from elsewhere: an HTTP continuation, a `Task.Run` body, a Discord gateway
event, an RCON reply. So does a click in the obsolete classic SwiftlyS2 menu, because
`Core.MenusAPI` dispatches it through `Task.Run`. A `Core.Menu` or CustomHUD click is the
opposite — inline on the game thread, until the handler's first `await`.

## Event replay

Events are not replayed. Load late, hot-reload or reconnect and whatever already happened is
gone. Every event instead has a matching [snapshot query](API-Reference#snapshot-queries)
reporting the same thing as current state. Those return zero or empty outside their own phase,
so hydration can read everything unconditionally.

The three menu-request events have no pair: they are transient asks rather than state,
and the player can retype the command.

MixScrims does **not** unsubscribe your handlers on unload.
The framework exposes no way to track subscription ownership across plugin boundaries,
so that obligation stays yours.

## Bots and SteamID 0

Every bot reports SteamID `0` — indistinguishable from each other, and from a player
whose authentication has not finished. MixScrims lets bots be picked and a `TestMode` lobby is
mostly bots, so this reaches the pick path directly.

The pick path therefore has a slot-keyed pair alongside the SteamID one,
and `GetUnpickedPlayers()` filters bots out rather than returning identical zeroes.
Read `pickedSteamId == 0` on `PlayerPickedForTeam` as "the pool changed, re-read it", not
as an identity.

Captains stay SteamID-keyed, because MixScrims prefers humans when drawing one.
A bot that does hold the slot picks automatically, with no menu at all.

## Suppression

Suppression is off by default. With a consumer attached it is the point; without one,
players stare at phases they cannot answer and the match stalls.
The config flags exist for servers whose interface is a dashboard or a Discord lobby.

A runtime override outlives a `config.jsonc` reload, so an admin editing an unrelated setting
cannot pull the UI out from under an attached consumer — see
[Presentation suppression](API-Reference#presentation-suppression). Restoring it in your own
`Unload` is the matching obligation.

## Player-initiated commands

`!captain`, `!volunteer_captain` and `!revote` start with a player typing rather than
with a phase transition, and MixScrims owns argument parsing, state validation and —
for `!captain` — the permission gate.

Each runs its full validation chain and then raises a request event where it would have opened
a menu. Their arg-less form is accepted only in this mode, because only a consumer-rendered
picker can ask for the side afterwards.

So those three events do nothing with suppression off, and those three commands do nothing
with suppression on and nobody listening.

## Glossary

- **Driver** — a `void` member that runs the same internal handler a built-in menu button does.
- **Snapshot query** — a read that reports as current state what an event reported as a change.
- **Hydration** — rebuilding your own state from snapshot queries on attach, because the events
  that already fired are not replayed.
- **Picked roster** — the working list a captain's picks append to during `PickingTeam`.
- **Playing roster** — the list the match actually runs on, copied from the picked roster
  when team picking is finalized.
- **Suppression** — a switch that skips MixScrims' own menu or center-HTML call at each of its
  sites, changing no match logic.
- **Held decision** — one of the four transitions `SetPhaseProgressionHeld(true)` stops
  MixScrims taking, leaving it to the consumer.

---

See also: [API Reference](API-Reference) · [Controlling Match Flow](Controlling-Match-Flow) ·
[Replacing the Built-in UI](Replacing-The-Built-In-UI) · [Events](Events) ·
[Match Flow](Match-Flow) · [Configuration](Configuration)
