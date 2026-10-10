Why the MixScrims API is shaped the way it is — what the shared interface promises you, where authority sits, and the reasoning behind suppression, the drivers and the thread rules. Read it once before you build against the API; the pages next to it are what you keep open while you work.

| Page | Answers |
|---|---|
| [API Reference](API-Reference) | *What* every member is — signatures, payloads, guards, return values |
| [Controlling Match Flow](Controlling-Match-Flow) | *How* your plugin drives votes, picks and sides, and reads the result back |
| [Replacing the Built-in UI](Replacing-The-Built-In-UI) | *How* your plugin renders the prompts once MixScrims' own are suppressed |
| [Events](Events) | Per-event semantics, ordering and snapshot pairings |

---

## One interface, one rule

Everything your plugin can do goes through a single shared interface registered under `"MixScrims.API"`. There is no second entry point and no cut-down version of it — a tournament controller, a Discord bridge and a custom UI plugin all get the same `IMixScrims`.

One rule shapes the whole thing: **MixScrims owns match state, and you own everything outside it.** The phase machine, the tallies, how big an electorate is, who picks next, when a phase ends — all of that stays inside the plugin. You watch it, ask it to change, and draw it. You never work it out yourself.

That is why the surface looks lopsided when you first read it. There are a lot of reads and very few writes, and the writes are fenced in. Anywhere you might reasonably be tempted to reimplement a rule, you are handed the exact entry point the built-in menu uses instead — so the rule only ever exists once.

Members get added, never changed or removed, so once your plugin compiles against the contract it keeps compiling. What happens *inside* a member is a different promise, though. Thread rules and deferral especially are worth re-reading rather than assuming, and the rest of this page is mostly about those.

## Getting hold of it, and how that goes wrong

The contract assembly ships inside MixScrims' own `resources/exports/` folder, and you reference it as a compile-time dependency that you deliberately keep out of your own build output.

That sounds fussy until you hit the reason. In .NET a type is identified by the assembly it came from, not by its name. Copy `MixScrims.Contract.dll` next to your plugin and you now have a *second* `IMixScrims` — identical in every visible way, and a completely unrelated type as far as the runtime is concerned. Nothing errors. The lookup just never matches, and your plugin behaves exactly as if MixScrims were not installed. It is one of the only failure modes here that gives you no log line at all.

The second trap is worse, because it takes the whole server with it. The CLR resolves the types a method mentions while it compiles that method — *before* the body runs, so before any `try` block inside it exists. If the contract assembly is missing, the `FileNotFoundException` lands at whoever **called** your acquire method, where your careful `catch` cannot see it. The host calls that an unhandled exception during load, and every plugin on the server goes down with yours.

So a safe acquire looks structurally different from an obvious one. The probe that asks whether the interface is registered must not mention the contract type at all. The code that does mention it sits in its own method, not inlined, reached only once the probe says yes. And every later method that touches the type — including something as innocent as a null check — carries the same hazard, so you gate those on a plain `bool` you set once.

None of this is really about MixScrims. It applies to any soft dependency whose assembly might legitimately be absent. [Controlling Match Flow](Controlling-Match-Flow#reference-the-contract-acquire-it-safely) has the working pattern.

## Why you ask instead of just setting it

Once the built-in menus are suppressed, there is no way left for a player to cast a vote or make a pick — you have taken the only input path away. The [match flow drivers](API-Reference#match-flow-drivers) are what you put back.

Each driver is a guarded pass-through to the very same internal handler the built-in menu button calls. Nothing downstream is duplicated: same tally, same event, same phase check, same transition. The guards in front only reject things the built-in UI could never have produced either — a vote from someone not on the voting team, a pick from someone who is not the active captain, a map that is not up for vote.

The alternative would be to expose the state as writable and let you compute outcomes yourself, and that has no clean failure mode. Two plugins would disagree about when a vote passes. One would get the electorate-shrinking rule subtly wrong. And MixScrims would have no way to tell a legitimate transition from a corrupted one.

The price is that drivers hand you **nothing back**. A driver cannot honestly report success as it returns, because success is decided by a pipeline that has not finished running yet. The matching event is your confirmation — and it is what you would have to rely on anyway if your plugin attached mid-match.

One pair of members looks like it overlaps with the pick driver and does not. `AddPlayerToPickedCtPlayers` and its siblings append to a list and stop there: no pick index, no event, no team move, no phase progression. They are for pre-seeding a roster that was decided somewhere else — an external matchmaker, say — before the phase runs at all.

## Why the hold is four decisions and not a mode

Suppression changes who draws a phase. [`SetPhaseProgressionHeld`](API-Reference#setphaseprogressionheld--isphaseprogressionheld) changes who ends one — it is what a consumer reaches for when it wants a different phase order, not a different skin.

The obvious design would have been a mode: a flag that makes MixScrims passive and hands the consumer the whole state machine. That was rejected, because "passive" has no honest definition here. A lot of what MixScrims does during a phase is not a decision at all — relaxing engine team limits before a side switch, keeping a player off a team they were not picked for, parking a round restart so a phase has time to run. Suspending that class of work does not hand you control, it hands you a broken server, and there is no line through it that a consumer could reason about.

So the flag names four specific decisions instead — the ready threshold, the knife result, the end of the pick ladder, and the post-match reset. Those four have something in common: each is a *choice about what happens next* that a consumer plausibly wants to make differently. Everything else carries on, because everything else is machinery rather than policy.

The cost of that honesty is that you have to know which four. Two things in particular look like progression and are not: `!rtv` still passes and still changes the map, and map voting still loads its winner at the deadline — because both are a *player* deciding, and the flag is about MixScrims deciding. The reference page lists them next to the four, and [Controlling Match Flow](Controlling-Match-Flow#own-the-whole-flow-holding-progression) walks each held decision with the signal you replace it with.

The other consequence is that three of the four leave you nothing to subscribe to. A decision MixScrims does not take raises no event announcing that it declined, so a held ready threshold, a sealed-but-stopped pick ladder and a skipped post-match reset are all observed by reading state rather than by waiting. That is the same reason every event has a snapshot pair, applied one level up.

## Why some calls land a tick late

CS2 natives are not thread-safe. Read one off the game thread and you get an access violation that kills the server process rather than failing your call, and a managed `try`/`catch` cannot catch it. So every member that resolves a player through a native needs the game thread.

The trouble is that your calls often arrive from somewhere else. An HTTP continuation, a `Task.Run` body, a Discord gateway event, an RCON reply — all off-thread by construction. So is a built-in SwiftlyS2 menu click, because `Core.MenusAPI` dispatches it through `Task.Run`. A CustomHUD menu click is the opposite: it runs inline on the game thread. Worth knowing which one you are in, because they give opposite answers.

The six drivers behind vote casting, picking and side selection are the ones most likely to be called from exactly those places, so they marshal for you: the guards run immediately, the handler runs on the next game tick. `VolunteerAsCaptain`, `SetCtCaptain(ulong)` and `SetTCaptain(ulong)` do not — they run synchronously, and the game-thread rule is yours to honour.

That deferral has one consequence you will notice. Read a snapshot on the line after a driver call and you get the state from *before* it, because the driver has not run yet. That value is correct inside the matching event, which is where it was meant to be read.

The four suppression members sit outside all of this. They only touch managed fields, so they are safe from any thread — and you must **not** marshal them. Defer an *enable* and you leave a window where MixScrims can still open a built-in menu; defer a *disable* during unload and the scheduler may drop it, stranding the server with no match-flow UI at all.

## Why you can always ask instead of listen

Events are not replayed. If your plugin loads late, hot-reloads, or reconnects after a hiccup, whatever already happened is simply gone — there is no backlog waiting to be drained.

Buffering them would raise questions about retention, ordering and staleness that have no good answer in the middle of a live match. So instead every event has a matching read that tells you the same thing as current state. The pairing is deliberate and complete: anything you could have learned from an event you missed, you can read instead.

Snapshot queries return zero or empty outside their own phase, so your hydration can read everything unconditionally without first working out where the match is. The only events with no snapshot pair are the three menu requests, and that is because they are transient asks rather than state — there is nothing to read, and the player can just retype the command.

One related thing to remember: MixScrims does **not** unsubscribe your handlers when your plugin unloads. Doing that would mean tracking subscription ownership across plugin boundaries, which the framework does not expose. Leaving it with you keeps one rule in one place — yours.

## Why bots change the shape of things

Every bot on a CS2 server reports SteamID `0`. They are indistinguishable from each other through any SteamID-keyed member — and from a player whose authentication has not finished yet.

This matters more than it sounds, because MixScrims lets bots be picked, and a `TestMode` lobby is mostly or entirely bots. A SteamID-keyed list has no way to represent them, so `GetUnpickedPlayers()` filters them out rather than handing you a run of identical zeroes.

That is the gap the slot-keyed pair fills. `GetUnpickedPlayerSlots()` and `PickPlayerForTeamBySlot()` work off the player slot, which identifies bots and humans alike, and already-picked detection compares slots so two bots cannot collide. Same reasoning explains `pickedSteamId` being `0` on `PlayerPickedForTeam` after a bot pick: treat that event as "the pool changed, go re-read it", not as an identity.

Captains stay SteamID-keyed, because a captain is effectively always human — MixScrims prefers humans when drawing one and only falls back to a bot when nothing else is available. And when a bot does end up holding a captain slot, MixScrims picks for it automatically and opens no menu at all, built-in or otherwise.

## Why suppression is off until you turn it on

When you replace MixScrims' in-game presentation, you want the built-in presentation to stop and nothing else about the match to change. [Suppression](API-Reference#presentation-suppression) is exactly that and nothing more: each gated site skips its menu or center-HTML call and carries on. Match logic is untouched. Chat announcements are deliberately left alone — they are the fallback that still tells players what is happening when everything visual is off.

Menus and center-HTML are two switches because they are two problems. You may well want to own the HUD and leave the menus alone, or the reverse.

Both default to off, because the failure modes are not symmetric. Suppression with a consumer attached is the point. Suppression *without* one leaves players staring at phases they cannot answer, and the match stalls. That same asymmetry is why the runtime switch and the config flag are not interchangeable even though they write the same value: a runtime call can only ever run from a plugin that loaded successfully, which makes *"no consumer, no suppression"* structural instead of something an operator has to remember. The config flags are still there for servers with no in-game UI at all, where a dashboard or a Discord lobby is the interface.

A runtime override sticks until MixScrims unloads, and reloading `config.jsonc` will not undo it — an admin editing some unrelated setting mid-match should not be able to yank the UI out from under an attached consumer. The matching obligation is yours: restore it in your own unload.

## Why three commands behave differently

`!captain`, `!volunteer_captain` and `!revote` start with a player typing something rather than with a phase transition. MixScrims owns those command names — the argument parsing, the state validation, and for `!captain` a permission gate — so you cannot register them yourself without colliding.

Suppressing them outright would mean a player types a valid command and gets silence. So instead each one runs its full validation chain and then raises a request event where it would have opened a menu. The gate stays in MixScrims; the drawing moves to you. The arg-less form of `!captain` and `!volunteer_captain` is only accepted in this mode, because only a consumer-rendered picker can ask for the side afterwards.

The flip side is that those three events do nothing with suppression off, and those three commands do nothing with suppression on and nobody listening.

---

See also: [API Reference](API-Reference) · [Controlling Match Flow](Controlling-Match-Flow) · [Replacing the Built-in UI](Replacing-The-Built-In-UI) · [Events](Events) · [Match Flow](Match-Flow) · [Configuration](Configuration)
