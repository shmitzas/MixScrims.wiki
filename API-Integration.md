Why the MixScrims API is shaped the way it is — what the shared interface promises you, where authority sits, and the reasoning behind suppression, the drivers and the thread rules. Read it once before you build against the API; the pages next to it are what you keep open while you work.

| Page | Answers |
|---|---|
| [API Reference](API-Reference) | *What* every member is — signatures, payloads, guards, return values |
| [Controlling Match Flow](Controlling-Match-Flow) | *How* your plugin drives votes, picks and sides, and reads the result back |
| [Replacing the Built-in UI](Replacing-The-Built-In-UI) | *How* your plugin renders the prompts once MixScrims' own are suppressed |
| [Events](Events) | Per-event semantics, ordering and snapshot pairings |

---

## MixScrims owns match state

The phase machine, the tallies, the electorate, who picks next, when a phase ends — all of it stays inside the plugin. You observe it, ask it to change, and draw it.

That is why the surface is lopsided: many reads, few writes, and the writes fenced. Wherever you might be tempted to reimplement a rule, you are handed the entry point the built-in menu uses instead, so the rule exists once.

Members are added, never changed or removed. What happens *inside* a member is a weaker promise — thread rules especially.

## Acquiring the contract has two traps

Both are silent. The second takes the whole server with it.

**A copied contract DLL is a different type.** .NET identifies a type by its assembly, so shipping `MixScrims.Contract.dll` beside your plugin gives you a second `IMixScrims` that the lookup will never match. No error, no log line — your plugin behaves exactly as if MixScrims were not installed. Reference it compile-time only, from MixScrims' own `resources/exports/`.

**A missing contract throws at your caller, not inside your `try`.** The CLR resolves a method's type references while JIT-compiling it, before the body runs and therefore before any `try` block in it exists. If the assembly is absent, the exception lands in whoever called your acquire method, escapes your `catch`, and the host takes every plugin on the server down with yours.

So the probe that asks whether the interface is registered must not name the contract type; the code that does name it sits in its own non-inlined method; and every later method mentioning the type — a null check included — gates on a plain `bool` set once. [Working pattern](Controlling-Match-Flow#reference-the-contract-acquire-it-safely).

None of this is specific to MixScrims. It applies to any soft dependency whose assembly may legitimately be absent.

## Drivers return nothing on purpose

A driver cannot honestly report success as it returns, because success is decided by a pipeline that has not finished running yet. The matching event is the confirmation — and it is what you would have to rely on anyway if your plugin attached mid-match.

Writable state was the alternative, and it has no clean failure mode: two plugins would disagree about when a vote passes, one would get the electorate-shrinking rule subtly wrong, and MixScrims could not tell a legitimate transition from a corrupted one.

`AddPlayerToPicked*Players` looks like it overlaps with the pick driver and does not — it appends to a list and stops. That is for seeding a roster decided somewhere else, not for making a pick.

## The hold names four decisions, not a mode

A passive mode has no honest definition here. Much of what MixScrims does during a phase is machinery rather than policy — relaxing engine team limits before a side switch, keeping a player off a team they were not picked for, parking a round restart so a phase has time to run. Suspending that class of work does not hand you control, it hands you a broken server.

So [the flag](API-Reference#setphaseprogressionheld--isphaseprogressionheld) names four specific decisions instead, each a choice about what happens next that a consumer plausibly makes differently. Everything else carries on.

Two costs follow. You have to know which four — `!rtv` and map voting both look like progression and are not, because both are a *player* deciding. And three of the four leave nothing to subscribe to, since a decision MixScrims declines to take raises no event announcing it. You read state instead, which is the snapshot-pairing rule applied one level up.

## Natives are not thread-safe

Read one off the game thread and you get an access violation that kills the server process rather than failing your call. .NET refuses to deliver a corrupted-state exception to a managed `catch`, so a `try`/`catch` around the call buys nothing.

Your calls often arrive from somewhere else: an HTTP continuation, a `Task.Run` body, a Discord gateway event, an RCON reply. So does a built-in SwiftlyS2 menu click, because `Core.MenusAPI` dispatches it through `Task.Run`. A CustomHUD click is the opposite — inline on the game thread. Worth knowing which you are in, because they answer oppositely.

Which members need the game thread, and the four that must **not** be marshalled, are in [Thread affinity](API-Reference#thread-affinity).

## Events are not replayed

Load late, hot-reload, or reconnect after a hiccup and whatever already happened is gone. Buffering raises retention, ordering and staleness questions with no good answer mid-match, so instead every event has a matching [snapshot query](API-Reference#snapshot-queries) that reports the same thing as current state.

They return zero or empty outside their own phase, so hydration can read everything unconditionally without first working out where the match is. The three menu-request events have no pair because they are transient asks rather than state — there is nothing to read, and the player can retype the command.

MixScrims does **not** unsubscribe your handlers on unload. Tracking subscription ownership across plugin boundaries is not something the framework exposes, so that obligation stays yours.

## Bots share SteamID 0

Every bot reports `0` — indistinguishable from each other, and from a player whose authentication has not finished. That matters more than it sounds, because MixScrims lets bots be picked and a `TestMode` lobby is mostly or entirely bots.

So the pick path has a slot-keyed pair alongside the SteamID one, and `GetUnpickedPlayers()` filters bots out rather than handing you a run of identical zeroes. Read `pickedSteamId == 0` on `PlayerPickedForTeam` as "the pool changed, re-read it", not as an identity.

Captains stay SteamID-keyed: a captain is effectively always human, since MixScrims prefers humans when drawing one. A bot that does hold the slot picks automatically, with no menu at all.

## Suppression defaults off

The failure modes are not symmetric. Suppression with a consumer attached is the point; without one, players stare at phases they cannot answer and the match stalls.

A runtime call can only ever run from a plugin that loaded successfully, which makes *"no consumer, no suppression"* structural instead of something an operator has to remember. The config flags exist for servers whose interface is a dashboard or a Discord lobby rather than anything in-game.

A runtime override outlives a `config.jsonc` reload — an admin editing an unrelated setting mid-match should not yank the UI out from under an attached consumer. Restoring it in your own unload is the matching obligation.

## Three commands are player-initiated

`!captain`, `!volunteer_captain` and `!revote` start with a player typing rather than with a phase transition, and MixScrims owns those names — argument parsing, state validation, and for `!captain` a permission gate.

Suppressing them outright would mean a valid command produces silence, so each runs its full validation chain and then raises a request event where it would have opened a menu. The gate stays here; the drawing moves to you. Their arg-less form is accepted only in this mode, because only a consumer-rendered picker can ask for the side afterwards.

The flip side is that those three events do nothing with suppression off, and those three commands do nothing with suppression on and nobody listening.

---

See also: [API Reference](API-Reference) · [Controlling Match Flow](Controlling-Match-Flow) · [Replacing the Built-in UI](Replacing-The-Built-In-UI) · [Events](Events) · [Match Flow](Match-Flow) · [Configuration](Configuration)
