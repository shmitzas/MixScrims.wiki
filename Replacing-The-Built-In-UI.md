# Replacing the Built-in UI

How to draw MixScrims's menus and centre messages in your own plugin — a Panorama HUD, a web panel, a Discord lobby. Start from an acquired `IMixScrims`: [API Integration](API-Integration).

MixScrims keeps the match logic. Your plugin draws, and every button it draws ends in a [driver](API-Reference#drivers).

To keep MixScrims's menus and only change how they look, write a menu renderer instead — [Menus](Menus#for-plugin-authors). That is also the only way to draw `!mix`'s **Match control**, which opens nothing while menus are suppressed.

---

## 1. Turn the built-in UI off

```csharp
Mix.SetBuiltInMenusSuppressed(true);
Mix.SetBuiltInCenterHtmlSuppressed(true);
```

Call these once your own UI is ready — every dependency acquired — and pass `false` in `Unload`. Use the calls, not `SuppressBuiltInMenus` in `config.jsonc`: if your plugin fails to load, the calls never run and MixScrims keeps its menus, whereas the config flag would leave the match with none.

With menus suppressed, `!captain`, `!volunteer_captain` and `!revote` raise a `…MenuRequested` event instead of opening a menu. Never register those commands yourself.

---

## 2. Draw every surface

A menu you leave out stalls its phase until its timer runs out, leaving players only their chat commands — [Without a menu](Troubleshooting#without-a-menu).

| Surface | Open on | For | Close on | Driver |
|---------|---------|-----|----------|--------|
| Map vote | `MapVoteMenuRequested` | That player | `MapVotingEnded` | `CastMapVote` |
| Admin captain picker | `CaptainMenuRequested` | The admin | Their choice | `SetCtCaptain` / `SetTCaptain` |
| Volunteer captain | `VolunteerCaptainMenuRequested` | The player | Their choice | `VolunteerAsCaptain` |
| Team pick | `TeamPickingStarted`, and a tick after each `PlayerPickedForTeam` | The captain of `GetActivePickingTeam()` | `PlayerPickedForTeam` | `PickPlayerForTeamBySlot` |
| Starting side, captains on | `PickingStartingSideStarted` | That captain | `StartingSideChosen` | `ChooseStartingSide` |
| Starting side, captains off | `KnifeRoundWon` | Every player on the winning team | `StartingSideChosen` | `ChooseStartingSide` |
| Timeout vote | `TimeoutVoteStarted` | The team, except the caller | `TimeoutVoteResult` | `CastTimeoutVote` |
| Surrender vote | `SurrenderVoteStarted` | The team, except the caller | `SurrenderVoteResult` | `CastSurrenderVote` |
| Vote kick | `VoteKickStarted` | The team, except the caller and target. Everyone with `Team.None` | `VoteKickResult` | `CastVoteKickVote` |
| Ready counter | `PlayerReadyChanged`, and once a second | Everyone, in `Warmup` and `MapChosen` | Leaving those states | — |
| Timeout countdown | `TimeoutStarted`, `TimeoutTick` | Everyone | `TimeoutEnded` | — |
| Vote kick progress | `VoteKickCast` | The vote's voters | `VoteKickResult` | — |

`MapVoteMenuRequested` comes for each player when a vote opens, for a player who joins during it, and on `!revote`. Tell the two starting-side cases apart with `GetCaptainsEnabled()`.

---

## 3. Follow MixScrims's rules

| Rule | Why |
|------|-----|
| Build the team-pick menu from `GetUnpickedPlayerSlots()` | Bots read SteamID `0`, so a SteamID menu is empty in a bot lobby and the phase stalls |
| Read the next picker a tick after `PlayerPickedForTeam` | Inside the handler, `GetActivePickingTeam()` still names the team that just picked |
| Give the team-pick and side menus no close key | The phase waits on them, for up to `PickTimeoutSeconds` or 30 s |
| A bot captain needs no menu | MixScrims picks and chooses for it |
| On a `null` side, ask for one before anything else | It is the bare `!captain` or `!volunteer_captain` |
| Offer every connected player as a captain except the current two | That is all `!captain` excludes; readiness does not count |
| Also close vote menus when the state leaves `Match` | `!mix_reset` ends a vote without its result event |
| Read the timeout ballot from `GetTimeoutVoteTally()` | Bots' Yes votes count but raise no `TimeoutVoteCast`, so counting the events comes up short |
| Fill a vote kick bar on `Yes / Eligible` | Server-wide, `Eligible` is the Yes votes needed and `Cast` can pass it |
| Rebuild an open pick menu and map tally a tick after a player leaves | MixScrims drops the leaver from both without an event |
| Show a team's ballot and tally to that team only | The built-in timeout, surrender and team vote kick tallies go to that team only |
| Strip `[color]` tags and HTML from `GetLocalizedString` results | MixScrims's text carries chat markup a HUD prints as-is |
| Do the drawing on the game thread | A handler that throws is skipped, so an off-thread draw never appears — [Thread affinity](API-Reference#thread-affinity) |

---

## Checklist

- [ ] Suppression comes from the `SetBuiltIn…Suppressed` calls, and only once your UI is ready
- [ ] `Unload` restores suppression and removes every handler
- [ ] The map vote opens for everyone, for late joiners and on `!revote`
- [ ] Team picking works in a `TestMode` lobby of bots
- [ ] `!captain` and `!volunteer_captain` work with and without a side
- [ ] The starting side can be chosen with captains on and off
- [ ] Timeout, surrender and vote kick ballots open, count and close, for one team only
- [ ] A `!mix_reset` mid-vote closes every vote menu
- [ ] Ready numbers come from `GetEffectiveReadyCount()` and `GetPlayersRequiredToStart()`
- [ ] No text shows a raw `[color]` tag or `{0}`
