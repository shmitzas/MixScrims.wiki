All commands support customizable aliases defined in configuration.

## Player Commands

| Command | Aliases | When Available | Description |
|---------|---------|----------------|-------------|
| `!ready` | `!r` | Warmup, Map Chosen | Mark yourself as ready |
| `!unready` | `!u`, `!ur` | Warmup, Map Chosen | Remove ready status |
| `!revote` | `!rv` | Map Voting | Change your map vote |
| `!rtv` | `!rockthevote` | Warmup | Vote to restart the map vote (rock the vote). Triggers when `ceil(humans * VoteThresholdRatio)` players have voted (default `0.5`, floored by `MinimumVotesRequired`). |
| `!timeout` | `!pause` | Match | Vote for team timeout (requires majority) |
| `!surrender` | `!gg` | Match | Vote to surrender (requires majority) |
| `!votekick <name>` | `!vk` | Match | Vote to kick a teammate (all other teammates must vote YES) |
| `!invite` | `!inv` | Any time | Send Discord invite for more players |
| `!volunteer_captain` | `!volcap`, `!selfcapt` | Warmup, Map Chosen | Volunteer as captain (`!volcap ct` or `!volcap t`) |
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
| `!captain <t/ct>` | `!cap`, `!capt` | Open menu to select captain for specified team |
| `!map <mapname>` | `!changemap` | Change to specific map immediately |
| `!maps` | `!maplist` | Show voteable maps (excludes recent maps) |
| `!maplist_all` | `!allmaps`, `!maps_all` | Show all configured maps |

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

## Admin Commands

**Permission Required:** `managemix`

| Command | Aliases | Description |
|---------|---------|-------------|
| `!mix_reset` | `!reset` | Reset match to warmup, clear all state |
| `!mix_start` | `!start` | Force advance to next state (bypasses ready checks) |
| `!forceready` | `!fr` | Mark all players as ready |
| `!forceunready` | `!fur` | Mark all players as unready |
| `!captain <t/ct>` | `!cap`, `!capt` | Open menu to select captain for specified team |
| `!map <mapname>` | `!changemap` | Change to specific map immediately |
| `!maps` | `!maplist` | Show voteable maps (excludes recent maps) |
| `!maplist_all` | `!allmaps`, `!maps_all` | Show all configured maps |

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
