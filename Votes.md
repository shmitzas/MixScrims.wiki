# Votes

Four player votes, each with its own section in [`config.jsonc`](Configuration).

| Vote | Command | When | Who votes | Passes with |
|------|---------|------|-----------|-------------|
| [Rock the vote](#rock-the-vote) | `!rtv` | Warmup | Every player, bots excluded | A share of the players — [Threshold](#threshold) |
| [Timeout](#timeout) | `!timeout` | Match | The caller's team | A share of the team |
| [Surrender](#surrender) | `!surrender` | Knife round, match | The caller's team | A share of the team |
| [Vote kick](#vote-kick) | `!votekick <player>` | Match | The caller's team, except the target | Every one of them |

- The caller's Yes is counted for them, and bots on the team vote Yes.
- A vote closes as soon as its result is settled, or when its time runs out.
- A player leaving re-counts the vote at once, which can settle it.

---

## Threshold

Yes votes needed = `players × VoteThresholdRatio`, rounded up, and at least `MinimumVotesRequired`. For a team vote, players is the whole team, caller included, and the result is capped at the team size.

| Team of 5, `VoteThresholdRatio` | Yes needed |
|---------------------------------|------------|
| `1` — surrender default | 5 |
| `0.8` — timeout default | 4 |
| `0.6` | 3 |
| `0.5` | 3 |

---

## Rock the vote

`!rtv` in warmup restarts the map vote. Off by default: set `Rtv.Enabled` to `true`.

- Votes count once `Rtv.MinimumPlayersRequired` players are on the server.
- Each player votes once. A voter who leaves takes their vote with them, which can pass it for the smaller server.
- With the defaults, 5 or 6 players need 3 votes, 7 need 4.

When it passes, a map vote opens without the current map, and the server stays in warmup on the map it picks.

---

## Timeout

`!timeout` (`!pause`) asks your team for a timeout. Each team has `Timeouts` per match.

- A passed vote pauses the match at the next freeze time, for `TimeoutDurationSeconds`.
- A team of `TimeoutVote.AutoPassTeamSize` or fewer gets the timeout without a vote.
- One timeout vote runs at a time, and one timeout can wait for the next round.
- A timeout won during the other team's timeout starts when that one ends.

---

## Surrender

`!surrender` (`!gg`) asks your team to concede, in the knife round or the match.

- A passed vote ends the match as a surrender, which CS2's end-of-match screen names, and returns to warmup 10 s later.
- A team of `Surrender.AutoPassTeamSize` or fewer surrenders without a vote. With the default `2`, a player alone or in a pair surrenders at once.
- One surrender vote runs at a time.

---

## Vote kick

`!votekick <player>` (`!vk`) asks your team to kick a teammate, during the match. The target is a name, part of a name, `#userid` or SteamID, and must match one player.

- Every teammate except the target must vote Yes: on a team of 5, all 4. One No fails it.
- Unfinished after `VoteKick.VoteKickTime`, it fails.
- CT and T can each run one at the same time.
- A target who leaves ends the vote.

The kicked player sees **Voted out by your team**. Progress shows in the centre of the screen.

### Server-wide

A plugin can make vote kick server-wide — [API Reference](API-Reference#vote-kick). Then:

| | Team vote | Server-wide |
|---|---|---|
| Phases | Match | All but the map change, the second ready-up and match end |
| Target | A teammate | Anyone |
| Who votes | The team, except the target | Every player, except the target and bots |
| Passes with | Every Yes | `VoteKick.VoteThresholdRatio`, at least `VoteKick.MinimumVotesRequired` |
| A No | Fails it | Fails it only once the remaining votes cannot reach the threshold |
