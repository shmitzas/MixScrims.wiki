All commands support customizable aliases defined in configuration.

## Player Commands

| Command | Aliases | When available | What it does |
|---------|---------|----------------|--------------|
| `!ready` | `!r` | Warmup, MapChosen | Mark yourself as ready |
| `!unready` | `!u`, `!ur` | Warmup, MapChosen | Remove your ready status |
| `!revote` | `!rv` | While a map vote is open | Change your map vote |
| `!rtv` | `!rockthevote` | Warmup | Start the map vote early — see [Rock the vote](#rock-the-vote) |
| `!timeout` | `!pause` | Match | Vote for a team timeout (needs team size − 1 Yes votes) |
| `!surrender` | `!gg` | Match, KnifeRound | Vote to surrender — every teammate must vote Yes |
| `!votekick <name>` | `!vk` | Match | Vote to kick a teammate — see [Vote kick](#vote-kick) |
| `!invite` | `!inv` | Any state | Ask for more players through Discord |
| `!volunteer_captain <t/ct>` | `!volcap`, `!selfcapt` | Warmup, MapLoading, MapChosen | Volunteer as captain for that team |
| `!stay` | `!st` | PickingStartingSide | Keep sides after the knife round (captain only) |
| `!switch` | `!swap` | PickingStartingSide | Swap sides after the knife round (captain only) |

Four of these are off unless you enable them. `!rtv` needs `Rtv.Enabled`, `!votekick` needs
`VoteKick.Enabled`, `!invite` needs `EnableDiscordInvites`, and `!volunteer_captain` needs
`AllowVolunteerCaptains` with `DisableCaptains` off.

While a feature is off, alias registration is skipped for three of the four: `rtv`, `votekick`
and `volunteer_captain`. Their aliases are then unknown commands and only the full name is
typeable — `!rtv` does nothing at all, while `!votekick` and `!volunteer_captain` answer that
the feature is disabled.

`!invite` is the exception. Its aliases are registered regardless of `EnableDiscordInvites`, so
`!inv` keeps working and answers that invites are disabled.

### Rock the vote

`!rtv` passes once enough players have voted Yes. The threshold is:

```
max(Rtv.MinimumVotesRequired, ceil(humans × Rtv.VoteThresholdRatio))
```

`humans` counts connected non-bot players. Nothing is counted at all until at least
`Rtv.MinimumPlayersRequired` humans are connected.

With the defaults (`MinimumPlayersRequired: 1`, `MinimumVotesRequired: 1`,
`VoteThresholdRatio: 0.5`) five humans need 3 votes, six humans need 3, seven need 4.

### Vote kick

By default `!votekick` is a **team** vote during `Match`: every other teammate except the target
must vote Yes, and one No fails it immediately.

A consumer plugin can call `SetServerWideVoteKick(true)` to make it a server-wide vote instead,
usable in every state except `MapLoading`, `MapChosen`, `Reset` and `Ended`. See
[API Reference](API-Reference#server-wide-vote-kick).

## Admin Commands

**Permission required:** `managemix`

| Command | Aliases | When available | What it does |
|---------|---------|----------------|--------------|
| `!mix_reset` | `!reset` | Any state | Reset the match to warmup and clear all state |
| `!mix_start` | `!start` | Warmup, MapChosen, MapLoading | Start the match, bypassing ready checks |
| `!forceready` | `!fr` | Warmup, MapChosen | Mark all players as ready |
| `!forceunready` | `!fur` | Warmup, MapChosen | Mark all players as unready |
| `!captain <t/ct>` | `!cap`, `!capt` | Warmup, MapLoading, MapChosen | Open the captain picker for that team |
| `!map <mapname>` | `!changemap` | Any state | Change to a specific map immediately |
| `!maps` | `!maplist` | Any state | Show voteable maps (excludes recently played) |
| `!maplist_all` | `!allmaps`, `!maps_all` | Any state | Show all configured maps |

## Bare (arg-less) captain commands

`!captain` and `!volunteer_captain` normally require a `<t/ct>` team argument, and omitting it
prints the usage message. That is unchanged for standard servers.

When a consumer plugin has enabled **built-in menu suppression** (`SuppressBuiltInMenus` config
flag, or `IMixScrims.SetBuiltInMenusSuppressed(true)` at runtime), both commands additionally
accept the **bare form**:

| Typed | Behaviour under suppression |
|-------|-----------------------------|
| `!captain ct` | Raises `CaptainMenuRequested(adminSteamId, Team.CT)` |
| `!captain` | Raises `CaptainMenuRequested(adminSteamId, null)` — the consumer's picker chooses the team too |
| `!volunteer_captain t` | Raises `VolunteerCaptainMenuRequested(playerSteamId, Team.T)` |
| `!volunteer_captain` | Raises `VolunteerCaptainMenuRequested(playerSteamId, null)` |

Under suppression the commands **announce** the request rather than acting on it — the consumer
plugin renders the picker and completes the flow through the API.

Every normal check still runs first, so a player who could not use the command before cannot
trigger the event now:

- the `managemix` permission gate on `!captain`
- the `DisableCaptains` check
- the Warmup / MapLoading / MapChosen state check

If suppression is enabled with no consumer plugin subscribed, both commands do nothing — the
same as map voting, team picking and side selection already do under suppression. See
[Events — Menu requests](Events#menu-requests) and
[API Reference — Match flow drivers](API-Reference#match-flow-drivers).

## Customizing Commands

Edit `config.jsonc` to change which aliases trigger a command:

```jsonc
"Commands": {
  "ready": {
    "Permission": "",
    "Aliases": ["r", "rdy"]
  },
  "mix_reset": {
    "Permission": "managemix",
    "Aliases": ["reset"]
  }
}
```

**`Permission` is not currently honoured.** Only `Aliases` is read from this file. Each command's
permission is fixed in the plugin source, so editing `Permission` here changes nothing — use the
values in the Admin Commands table above.

The primary command name itself cannot be changed from config either. Renaming a key here only
breaks the alias lookup for that command.

Alias changes take effect on plugin reload, not on config save.
