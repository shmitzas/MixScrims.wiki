All commands support customizable aliases defined in configuration.

## Player Commands

| Command | Aliases | When Available | Description |
|---------|---------|----------------|-------------|
| `!ready` | `!r` | Warmup, Map Chosen | Mark yourself as ready |
| `!unready` | `!u`, `!ur` | Warmup, Map Chosen | Remove ready status |
| `!revote` | `!rv` | Map Voting | Change your map vote |
| `!rtv` | `!rockthevote` | Warmup | Vote to restart the map vote (rock the vote). Triggers when `ceil(humans * VoteThresholdRatio)` players have voted (default `0.5`, floored by `MinimumVotesRequired`). |
| `!timeout` | `!pause` | Match | Vote for team timeout (needs team size − 1 Yes votes) |
| `!surrender` | `!gg` | Match | Vote to surrender (unanimous — every teammate must vote Yes) |
| `!votekick <name>` | `!vk` | Match | Vote to kick a teammate (all other teammates must vote YES). A consumer can switch this server-wide, making it usable in any state against any player |
| `!invite` | `!inv` | Any time | Send Discord invite for more players |
| `!volunteer_captain` | `!volcap`, `!selfcapt` | Warmup, Map Chosen | Volunteer as captain (`!volcap ct` or `!volcap t`). The team argument is **optional** while built-in menus are suppressed — see the note below. |
| `!stay` | `!st` | Picking Starting Side | Keep sides after knife round (captain only) |
| `!switch` | `!swap` | Picking Starting Side | Swap sides after knife round (captain only) |

## Admin Commands

**Permission Required:** `managemix`

| Command | Aliases | Description |
|---------|---------|-------------|
| `!mix_reset` | `!reset` | Reset match to warmup, clear all state |
| `!mix_start` | `!start` | Force advance to next state (bypasses ready checks) |
| `!forceready` | `!fr` | Mark all players as ready |
| `!forceunready` | `!fur` | Mark all players as unready |
| `!captain <t/ct>` | `!cap`, `!capt` | Open menu to select captain for specified team. The team argument is **optional** while built-in menus are suppressed — see the note below. |
| `!map <mapname>` | `!changemap` | Change to specific map immediately |
| `!maps` | `!maplist` | Show voteable maps (excludes recent maps) |
| `!maplist_all` | `!allmaps`, `!maps_all` | Show all configured maps |

## Bare (arg-less) captain commands

`!captain` and `!volunteer_captain` normally require a `<t/ct>` team argument, and omitting it prints the usage message. That is unchanged for standard servers.

When a consumer plugin has enabled **built-in menu suppression** (`SuppressBuiltInMenus` config flag, or `IMixScrims.SetBuiltInMenusSuppressed(true)` at runtime), both commands additionally accept the **bare form**:

| Typed | Behaviour under suppression |
|-------|-----------------------------|
| `!captain ct` | Raises `CaptainMenuRequested(adminSteamId, Team.CT)` |
| `!captain` | Raises `CaptainMenuRequested(adminSteamId, null)` — the consumer's picker chooses the team too |
| `!volunteer_captain t` | Raises `VolunteerCaptainMenuRequested(playerSteamId, Team.T)` |
| `!volunteer_captain` | Raises `VolunteerCaptainMenuRequested(playerSteamId, null)` |

Under suppression the commands **announce** the request rather than acting on it — the consumer plugin renders the picker and completes the flow through the API. All existing validation still runs first: the `managemix` permission gate on `!captain`, the `DisableCaptains` check, and the Warmup / MapLoading / MapChosen state check. A player without permission never triggers the event.

If suppression is enabled with no consumer plugin subscribed, both commands become inert — the same as map voting, team picking and side selection already are under suppression. See [Events — Menu requests](Events#menu-requests) and [API Reference — Match flow drivers](API-Reference#match-flow-drivers).

## Customizing Commands

Edit `config.jsonc` to customize commands:

```jsonc
"Commands": {
  "ready": {
    "Permission": "",          // Empty = no permission required
    "Aliases": ["r", "rdy"]   // Add/remove aliases
  },
  "mix_reset": {
    "Permission": "managemix", // Require permission
    "Aliases": ["reset"]
  }
}
```
