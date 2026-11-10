# API Integration

How to build a plugin that reads or drives MixScrims. Shared-interface key: `MixScrims.API`. Every member is in the [API Reference](API-Reference).

---

## 1. Reference the contract

`MixScrims.Contract.dll` ships in the release under `resources/exports/`.

```xml
<Reference Include="MixScrims.Contract">
  <HintPath>path\to\MixScrims.Contract.dll</HintPath>
  <Private>false</Private>
</Reference>
```

`Private="false"` is required. A second copy of the contract is a second `IMixScrims` type, and the lookup never matches it — with no error. Check `MixScrims.Contract.dll` is not in your build output.

---

## 2. Isolate the contract types

Your plugin must load on a server without MixScrims. The CLR resolves the types a method names when it compiles that method, so a missing contract throws in the **caller's** frame, where a `try`/`catch` inside the method never sees it.

1. Only one file names a `MixScrims.Contract` type. Make it a `partial` of your plugin class.
2. Every method in that file that touches a contract type is `[MethodImpl(MethodImplOptions.NoInlining)]` — except event handlers, which are only ever reached as delegates.
3. The field holding the API is typed `object?`. Everywhere else reads a plain `bool`.
4. The `try`/`catch` goes at the call site.

---

## 3. Acquire the API

Not in `Load` — the shared interface is not ready there.

```csharp
private bool _mixAvailable;

public override void UseSharedInterface(IInterfaceManager im) => Acquire(im);
public override void OnSharedInterfaceInjected(IInterfaceManager im) => Acquire(im);

private void Acquire(IInterfaceManager im)
{
    try
    {
        _mixAvailable = im.HasSharedInterface("MixScrims.API") && AcquireMix(im);
    }
    catch (Exception ex)
    {
        _mixAvailable = false;
        Core.Logger.LogDebug(ex, "MyPlugin: the MixScrims contract could not be loaded.");
    }
}
```

Both overrides, because the handshake re-runs on every plugin load and unload. `HasSharedInterface` names no contract type, so a server without MixScrims never compiles `AcquireMix` at all.

In the bridge file:

```csharp
public partial class MyPlugin
{
    private object? _mix;   // IMixScrims

    private IMixScrims Mix => (IMixScrims)_mix!;

    [MethodImpl(MethodImplOptions.NoInlining)]
    private bool AcquireMix(IInterfaceManager im)
    {
        im.TryGetSharedInterface<IMixScrims>("MixScrims.API", out var api);
        _mix = api;
        return api is not null;
    }
}
```

Assign on every call, a miss included: a reference kept from before a reload points at a disposed instance.

A MixScrims older than your contract has the interface but not its newest members, and calling a missing one throws in your caller. When you need a recent member, check for it first:

```csharp
[MethodImpl(MethodImplOptions.NoInlining)]
private static bool MixHas(params string[] members)
    => members.All(name => typeof(IMixScrims).GetMember(name).Length > 0);
```

---

## 4. Subscribe and catch up

Subscribe from `OnAllPluginsLoaded`, which runs once availability has settled, and unsubscribe in `Unload`.

```csharp
public override void OnAllPluginsLoaded()
{
    if (!_mixAvailable)
    {
        Core.Logger.LogWarning("MyPlugin: MixScrims is not installed, so this plugin is idle.");
        return;
    }

    SubscribeMix();
}

public override void Unload()
{
    if (_mixAvailable) UnsubscribeMix();
}
```

In the bridge file, handlers included:

```csharp
[MethodImpl(MethodImplOptions.NoInlining)]
private void SubscribeMix()
{
    Mix.MatchStateChanged += OnMatchStateChanged;
    Mix.MatchEnded += OnMatchEnded;
    ApplyState(Mix.GetCurrentMatchState());   // events are not replayed
}

[MethodImpl(MethodImplOptions.NoInlining)]
private void UnsubscribeMix()
{
    Mix.MatchStateChanged -= OnMatchStateChanged;
    Mix.MatchEnded -= OnMatchEnded;
}

private void OnMatchStateChanged(MatchState from, MatchState to) => ApplyState(to);
private void OnMatchEnded(Team winner, int ctScore, int tScore) { }
private void ApplyState(MatchState state) { }
```

A plugin loaded mid-match has missed every earlier event, so it reads the current state once subscribed. Every event has a member that reports the same thing — [API Reference](API-Reference#events).

---

## 5. Call on the game thread

Most members need the game thread, and events can arrive off it — [Thread affinity](API-Reference#thread-affinity).

```csharp
private void RunOnGameThread(Action action)
{
    if (Core.IsGameThread) action();
    else Core.Scheduler.NextTick(action);
}
```

Wrap every call into MixScrims from a timer, task, HTTP reply or chat command, and every handler that opens a menu or touches a player. Carry SteamIDs or slots across the hop, never an `IPlayer`.

---

## 6. Drive the match

Drivers act as a player clicking a built-in menu, and report through events, not return values — [Drivers](API-Reference#drivers).

A vote for the next map during the match, loaded when it ends. In the bridge file, with `OnMapVotingEnded` subscribed like the handlers above:

```csharp
private string? _nextMap;

[MethodImpl(MethodImplOptions.NoInlining)]
private void StartNextMapVote() => Mix.StartDeferredMapVote(30);

private void OnMapVotingEnded(string winner, int votes) => _nextMap = winner;

private void OnMatchEnded(Team winner, int ctScore, int tScore)
{
    if (_nextMap is not null) Mix.ChangeMapAfterMatch(_nextMap);
}
```

A deferred vote changes no state and loads nothing, and `ChangeMapAfterMatch` takes the place of MixScrims's own post-match reload.

To own a transition MixScrims would otherwise make, hold phase progression — [Flow control](API-Reference#flow-control). While held, every one of its decisions is yours.

---

## Checklist

- [ ] `MixScrims.Contract.dll` is referenced with `Private="false"` and is not in the build output
- [ ] Only one file names a contract type, and its methods are `NoInlining`
- [ ] The API is acquired in both `UseSharedInterface` and `OnSharedInterfaceInjected`, never in `Load`
- [ ] Every acquire assigns the field, a miss included
- [ ] Newer members are checked for before use
- [ ] Handlers are subscribed in `OnAllPluginsLoaded` and removed in `Unload`
- [ ] The current state is read on attach
- [ ] Calls into MixScrims, and handlers that touch the game, run on the game thread
- [ ] No `IPlayer` is kept past its tick
- [ ] A driver's result is read from its event
- [ ] A held phase progression and any suppression are released in `Unload`
