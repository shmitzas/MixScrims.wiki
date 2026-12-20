# Configuration

Created on first start in `addons/swiftlys2/configs/plugins/MixScrims/`:

| File | Holds |
|------|-------|
| `config.jsonc` | The settings on this page |
| `maps.jsonc` | The map pool — [Maps](Maps) |
| `discord_config.jsonc` | `!invite` webhooks — [Discord Invites](Discord-Invites) |

- Changes apply on save. **Restart needed** for `Commands`, `SuppressBuiltInMenus`, `SuppressBuiltInCenterHtml` and `PreventNotPickedPlayersFromJoiningOngoingMatch`.
- A key missing from the file keeps its default, and is written back into the file on the next start.
- A list, or a set of named entries such as `Commands`, replaces its default whole: a command left out of `Commands` has no aliases.

The server cvars for each phase are in `csgo/cfg/mixscrims/` — [Match Flow](Match-Flow#cfg-files).

---

## Default file

```jsonc
{
  "MixScrims": {
    "TestMode": false,
    "DetailedLogging": false,
    "GlobalServerPrefix": "[ [darkred]MixScrims [default]]",
    "MinimumReadyPlayers": 10,
    "RequireAllConnectedPlayersToBeReady": true,
    "AdminCommandsBypassPlayerLimit": false,
    "FaceitLikeDamageControl": true,
    "MoveOverflowPlayersToSpec": true,
    "DisallowVotePreviousMaps": 2,
    "DefaultVoteTimeSeconds": 30,
    "PickTimeoutSeconds": 90,
    "TimeoutDurationSeconds": 60,
    "Timeouts": 3,
    "SuppressBuiltInMenus": false,
    "SuppressBuiltInCenterHtml": false,
    "PreventNotPickedPlayersFromJoiningOngoingMatch": false,
    "KickPlayersNotInMatch": false,
    "SkipTeamPicking": false,
    "SkipKnifeRoundWhenPickingAndCaptainsDisabled": false,
    "AllowVolunteerCaptains": false,
    "SkipMapVoting": false,
    "DisableCaptains": false,
    "ResetOnCaptainLeave": true,
    "ShowReadyStatusInChat": true,
    "ShowReadyStatusInScoreboard": false,
    "ShowReadyStatusInCenterHtml": true,
    "HideReadyStatusInCenterWhenReady": false,
    "MovePlayersToSpecDuringTeamPicking": true,
    "ChatAnnouncementTimers": {
      "PlayersReadyStatus": 30,
      "CaptainsAnnouncements": 30,
      "CommandReminders": 320
    },
    "CommandRemindersLocalization": [ "timeout", "ready", "invite", "rtv" ],
    "HideCommandRemindersDuringPhases": {
      "ready": [ "PickingTeam", "KnifeRound", "Match", "Timeout" ],
      "rtv": [ "PickingTeam", "KnifeRound", "Match", "Timeout" ]
    },
    "VoteKick": {
      "Enabled": true,
      "VoteKickTime": 30,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 0.5
    },
    "Rtv": {
      "Enabled": false,
      "MinimumPlayersRequired": 1,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 0.5
    },
    "Surrender": {
      "Enabled": true,
      "VoteTimeSeconds": 0,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 1,
      "AutoPassTeamSize": 2
    },
    "TimeoutVote": {
      "Enabled": true,
      "VoteTimeSeconds": 0,
      "MinimumVotesRequired": 1,
      "VoteThresholdRatio": 0.8,
      "AutoPassTeamSize": 2
    },
    "AutoResetOnLeave": {
      "Enabled": false,
      "MinimumPlayersRequired": 10,
      "GracePeriodSeconds": 30
    },
    "PunishPlayerLeaves": false,
    "PlayerLeavePunishment": {
      "ServerCommand": "sw_ban {steamId} {duration} {reason}",
      "BanDurationMinutes": 15,
      "BanReason": "Leaving during a MixScrims match",
      "Sensitivity": 2,
      "WaitBeforePunishmentSeconds": 300
    },
    "Commands": {
      "mix": {
        "Permission": "managemix",
        "Aliases": []
      },
      "mix_reset": {
        "Permission": "managemix",
        "Aliases": [ "reset" ]
      },
      "mix_start": {
        "Permission": "managemix",
        "Aliases": [ "start" ]
      },
      "forceready": {
        "Permission": "managemix",
        "Aliases": [ "fr" ]
      },
      "forceunready": {
        "Permission": "managemix",
        "Aliases": [ "fur" ]
      },
      "captain": {
        "Permission": "managemix",
        "Aliases": [ "cap", "capt" ]
      },
      "map": {
        "Permission": "managemix",
        "Aliases": [ "changemap" ]
      },
      "maps": {
        "Permission": "managemix",
        "Aliases": [ "maplist" ]
      },
      "maplist_all": {
        "Permission": "managemix",
        "Aliases": [ "allmaps", "maps_all" ]
      },
      "ready": {
        "Permission": "",
        "Aliases": [ "r" ]
      },
      "unready": {
        "Permission": "",
        "Aliases": [ "u", "ur" ]
      },
      "revote": {
        "Permission": "",
        "Aliases": [ "rv" ]
      },
      "rtv": {
        "Permission": "",
        "Aliases": [ "rockthevote" ]
      },
      "timeout": {
        "Permission": "",
        "Aliases": [ "pause" ]
      },
      "surrender": {
        "Permission": "",
        "Aliases": [ "gg" ]
      },
      "invite": {
        "Permission": "",
        "Aliases": [ "inv" ]
      },
      "stay": {
        "Permission": "",
        "Aliases": [ "st" ]
      },
      "switch": {
        "Permission": "",
        "Aliases": [ "swap" ]
      },
      "volunteer_captain": {
        "Permission": "",
        "Aliases": [ "volcap", "selfcapt" ]
      },
      "votekick": {
        "Permission": "",
        "Aliases": [ "vk" ]
      }
    }
  }
}
```

---

## General

| Setting | Default | Description |
|---------|---------|-------------|
| `TestMode` | `false` | Bots count as ready, and warmup runs `staging_overrides.cfg`, which fills the server with bots. For testing |
| `DetailedLogging` | `false` | Extra console logging |
| `GlobalServerPrefix` | `"[ [darkred]MixScrims [default]]"` | Chat prefix. `""` = `server_prefix` from the translation file |

---

## Ready-up

| Setting | Default | Description |
|---------|---------|-------------|
| `MinimumReadyPlayers` | `10` | Ready players needed to start. Also the match size: picking stops at this many, and each team holds half |
| `RequireAllConnectedPlayersToBeReady` | `true` | With more than `MinimumReadyPlayers` connected, every one of them must be ready — spectators and bots too |
| `AdminCommandsBypassPlayerLimit` | `false` | `!forceready`, `!forceunready` and `!mix_start` work with fewer than `MinimumReadyPlayers` connected |
| `ShowReadyStatusInChat` | `true` | Ready count and not-ready names in chat, every `ChatAnnouncementTimers.PlayersReadyStatus` |
| `ShowReadyStatusInScoreboard` | `false` | **READY** / **NOT READY** clan tag. Applies from the next warmup |
| `ShowReadyStatusInCenterHtml` | `true` | Ready counter in the centre of the screen. Applies from the next warmup |
| `HideReadyStatusInCenterWhenReady` | `false` | Show the centre counter only to players who are not ready |

---

## Phases

Which phases run, and how — [Match Flow](Match-Flow).

| Setting | Default | Description |
|---------|---------|-------------|
| `MoveOverflowPlayersToSpec` | `true` | Without team picking, cap each team at half of `MinimumReadyPlayers` and move the rest to spectator |
| `DisallowVotePreviousMaps` | `2` | Recently played maps left out of the map vote. `0` still leaves out the last one — [Maps](Maps#map-vote) |
| `DefaultVoteTimeSeconds` | `30` | Map vote length. Also the surrender and timeout vote length while theirs is `0` |
| `PickTimeoutSeconds` | `90` | Seconds a captain has for each pick before a random player is picked for them. Warned 30 s before. `0` = no limit |
| `SkipTeamPicking` | `false` | No team picking: players keep the teams they are on |
| `SkipKnifeRoundWhenPickingAndCaptainsDisabled` | `false` | Start the match with no knife round and no side vote. Needs `DisableCaptains` and `SkipTeamPicking` both `true` |
| `AllowVolunteerCaptains` | `false` | Allow `!volunteer_captain` |
| `SkipMapVoting` | `false` | No map vote: the match is played on the current map |
| `DisableCaptains` | `false` | No captains, so no team picking, and the knife-round winners vote on the starting side |
| `ResetOnCaptainLeave` | `true` | A captain leaving during team picking resets to warmup. `false` draws a replacement and picking carries on |
| `MovePlayersToSpecDuringTeamPicking` | `true` | Move players to spectator until they are picked |

---

## Match

| Setting | Default | Description |
|---------|---------|-------------|
| `FaceitLikeDamageControl` | `true` | Teammates take no bullet, knife or Zeus damage. Grenades and fire still hurt |
| `TimeoutDurationSeconds` | `60` | Timeout length |
| `Timeouts` | `3` | Timeouts per team per match. Applies from the next match |
| `PreventNotPickedPlayersFromJoiningOngoingMatch` | `false` | From the knife round on, kick anyone who joins and is not playing — a player who left is kicked on return too. `false` puts them in spectator, free to take an open slot. Restart to apply |
| `KickPlayersNotInMatch` | `false` | Kick everyone not playing when the knife round starts and when the match starts |
| `PunishPlayerLeaves` | `false` | Ban players who leave a match — [PlayerLeavePunishment](#playerleavepunishment) |

---

## Built-in UI

For a plugin that draws its own — [Replacing the Built-in UI](Replacing-The-Built-In-UI).

| Setting | Default | Description |
|---------|---------|-------------|
| `SuppressBuiltInMenus` | `false` | Open none of the built-in [menus](Menus). Restart to apply |
| `SuppressBuiltInCenterHtml` | `false` | Send none of the [centre messages](Menus#centre-messages). Restart to apply |

With either on and no plugin drawing its replacement, the match stalls at the first prompt.

---

## ChatAnnouncementTimers

Seconds between chat messages. Applies from the next warmup.

| Setting | Default | Description |
|---------|---------|-------------|
| `PlayersReadyStatus` | `30` | Ready status, while `ShowReadyStatusInChat` is on |
| `CaptainsAnnouncements` | `30` | Captain names, during the second ready-up |
| `CommandReminders` | `320` | One command reminder |

---

## Command reminders

| Setting | Default | Description |
|---------|---------|-------------|
| `CommandRemindersLocalization` | `["timeout", "ready", "invite", "rtv"]` | Reminders shown in turn. Each names a `command_reminders.<name>` translation. `[]` = none |
| `HideCommandRemindersDuringPhases` | `ready` and `rtv` hidden from team picking on | Phases in which a reminder is not shown, as [`MatchState`](Match-Flow#phases) names |

```jsonc
{
  "MixScrims": {
    "HideCommandRemindersDuringPhases": {
      "ready": [ "PickingTeam", "KnifeRound", "Match", "Timeout" ],
      "rtv": [ "PickingTeam", "KnifeRound", "Match", "Timeout" ],
      "invite": [ "Match", "Timeout" ]
    }
  }
}
```

Adds `invite` to the defaults, so no invite reminder interrupts the match. Keep the `ready` and `rtv` lines: the entries in the file replace the defaults. Phase names are case-insensitive; an unknown one is ignored.

---

## VoteKick

`!votekick` — [Votes](Votes#vote-kick).

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Allow `!votekick` |
| `VoteKickTime` | `30` | Seconds the vote stays open |
| `MinimumVotesRequired` | `1` | Fewest Yes votes that pass a server-wide vote kick |
| `VoteThresholdRatio` | `0.5` | Share of the players on the server who must vote Yes in a server-wide vote kick |

The last two apply only while a plugin has made vote kick server-wide. A team vote kick needs every teammate.

---

## Rtv

`!rtv` — [Votes](Votes#rock-the-vote).

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `false` | Allow `!rtv` |
| `MinimumPlayersRequired` | `1` | Players on the server, bots excluded, before votes are accepted |
| `MinimumVotesRequired` | `1` | Fewest Yes votes that pass it |
| `VoteThresholdRatio` | `0.5` | Share of the players on the server who must vote |

---

## Surrender

`!surrender` — [Votes](Votes#surrender).

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Allow `!surrender` |
| `VoteTimeSeconds` | `0` | Seconds the vote stays open. `0` = `DefaultVoteTimeSeconds` |
| `MinimumVotesRequired` | `1` | Fewest Yes votes that pass it |
| `VoteThresholdRatio` | `1` | Share of the team who must vote Yes, caller included. `1` = everyone |
| `AutoPassTeamSize` | `2` | Teams this small or smaller surrender without a vote. `0` = always vote |

---

## TimeoutVote

The vote behind `!timeout` — [Votes](Votes#timeout). The timeout itself is `TimeoutDurationSeconds` and `Timeouts`.

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `true` | Allow `!timeout` |
| `VoteTimeSeconds` | `0` | Seconds the vote stays open. `0` = `DefaultVoteTimeSeconds` |
| `MinimumVotesRequired` | `1` | Fewest Yes votes that pass it |
| `VoteThresholdRatio` | `0.8` | Share of the team who must vote Yes, caller included. `0.8` = 4 of 5 |
| `AutoPassTeamSize` | `2` | Teams this small or smaller get the timeout without a vote. `0` = always vote |

---

## AutoResetOnLeave

Resets to warmup when a match no longer has the players to finish. Checked whenever a player leaves, except during warmup, the map change and the second ready-up.

| Setting | Default | Description |
|---------|---------|-------------|
| `Enabled` | `false` | Turn it on |
| `MinimumPlayersRequired` | `10` | Fewer players than this on CT and T, bots excluded, starts the countdown. `0` = never |
| `GracePeriodSeconds` | `30` | Seconds to wait for players to come back |

When the last player leaves, the reset waits for the next player to join.

---

## PlayerLeavePunishment

Needs `PunishPlayerLeaves: true`. A player who leaves is punished after `WaitBeforePunishmentSeconds` unless they are back by then. If the server is empty by then, nobody is punished.

| Setting | Default | Description |
|---------|---------|-------------|
| `ServerCommand` | `"sw_ban {steamId} {duration} {reason}"` | Console command to run. Your server needs a plugin that provides it |
| `BanDurationMinutes` | `15` | Replaces `{duration}` |
| `BanReason` | `"Leaving during a MixScrims match"` | Replaces `{reason}`, unquoted |
| `Sensitivity` | `2` | Phases in which leaving counts — below |
| `WaitBeforePunishmentSeconds` | `300` | Seconds a player has to come back |

| `Sensitivity` | Leaving counts during |
|---------------|-----------------------|
| `0` | The match and timeouts |
| `1` | Also the knife round and the starting-side choice |
| `2` | Also team picking |

Any other value punishes nobody.

---

## Commands

Aliases for each command, keyed by its name — [Commands](Commands#command-aliases). **Restart to apply.**

| Field | Default | Description |
|-------|---------|-------------|
| `Permission` | Per command | Not read. Every admin command needs `managemix` |
| `Aliases` | Per command | Extra names for the command. `[]` = none |
