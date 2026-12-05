# MiniDampen reference

Version 1.0.6. Interface versions: 120107, 120105, 120100 (retail only).

## What it does

Shows a team alive-count, the current dampening percentage, and (in solo shuffle) your
round record, while you are in an arena. One draggable display, stacked top to bottom: a
counts row (or the round record), a solo shuffle round line, then a dampening row. Each row
draws a single string, centred as a unit.

## Facts

| Item | Value |
| --- | --- |
| Author | Verz |
| Saved variables | MiniDampenDB |
| Slash commands | /minidampen, /mdampen, /md (see Slash commands below) |
| Options location | Game options -> AddOns -> MiniDampen |
| Bundled libraries | MiniFramework |

## How it works

- Runs only in an arena: `IsInInstance` reports `"arena"` and the active match state is not
  `Inactive`, so the display stays up over the results screen. Leaving the arena unregisters
  every event and cancels the poll ticker. A small bootstrap frame stays permanently registered for
  `PLAYER_ENTERING_WORLD`, `ZONE_CHANGED_NEW_AREA`, and `PVP_MATCH_STATE_CHANGED`, everywhere
  including the open world, a battleground, or a raid, purely to re-check whether to open the
  gate; nothing else about the addon runs outside an arena.
- Polls twice a second for alive/dead (`UnitIsDeadOrGhost` on `player`, `party1`, `party2`,
  `arena1`, `arena2`, `arena3`) and the dampening aura (spell 110310). An opponent counts as
  hidden, not dead, 1.5 seconds after an `ARENA_OPPONENT_UPDATE` "unseen" for it, unless a
  "seen" arrives first; the alive count itself only ever moves on an actual death.
- Solo shuffle round record: the record comes off the two top-center UI widgets the client
  already draws, one carrying `Round: X/Y` and one carrying `Wins: N`. Read on
  `UPDATE_UI_WIDGET`, `PVP_MATCH_STATE_CHANGED`, and `PVP_MATCH_COMPLETE`, and only while the
  client calls the match a solo shuffle. Widgets are matched on the shape of their text rather
  than their id, since ids move between patches, and only widgets Blizzard is actually showing
  are considered. Where two widgets share a shape, the ids the pair was captured under decide;
  where they cannot, the whole reading is refused and the last accepted record stays on screen.
- Every round but the last comes off the widgets. The client draws no wins widget until the
  first win, so a missing one reads as zero wins in any round. Rounds finished is the highest of
  `round - 1`, the wins count, and the rounds already booked plus any win newly credited since
  the last reading, so a win landing mid round counts another round finished, a win credited
  before the round number moves is never counted twice, and the loss count never drops. It never
  exceeds the round number itself. The wins widget never takes the final round, since a match
  that completes has no post-round window for it to update in, so that round is booked from the
  server's own scoreboard instead. The board is asked for once, at the first `Complete` reading,
  and read whatever arrives, either right away or once `UPDATE_BATTLEFIELD_SCORE` brings it; it is
  never asked for twice. A board that will not read, or whose whole total does not add up to the
  rounds the widgets say were played, leaves the final round unbooked, and the record holds at the
  five-round figure rather than guessing at the split. A match somebody left part way through never
  reaches the board at all; it counts only the rounds that were actually played.
- Nothing about the record is saved between sessions. After a `/reload` it is read back off the
  widgets, the same way it was read the first time.
- Dims Blizzard's own top-center arena widgets while in scope, restoring exactly the alpha
  it found beforehand rather than always setting 1.
- `Enabled = false` keeps the whole feature dormant, including while already in an arena.

### Positioning

- Drag the display with the left mouse button to move it; every row moves together and none can
  be positioned separately. Click Test in the settings panel to show it everywhere with sample
  data and unlock dragging, for positioning it outside a match.
- The display is only draggable while test mode is on; clicking Test again locks it back down.
- While testing, the counts row alternates every 10 seconds between the alive counts and a
  sample solo shuffle round record, so both can be previewed outside the match type that
  produces them.
- While testing every row is drawn regardless, and the dampening row reads a fixed 50%, so
  the display is positioned at the full size it can reach.
- The dampening row hides itself whenever there is nothing readable to show, leaving no gap
  behind it.

### Slash commands

- `/minidampen`, `/mdampen`, `/md`: opens the settings panel.
- `/minidampen dampening <percent>`: forces the dampening row to a bracket-marked value
  from 0 to 999, out of range clamped rather than rejected, until cleared. Ignored the
  moment a real match is in scope, so a forgotten preview can never be mistaken for what a
  live match is actually reading.
- `/minidampen dampening clear`: clears a forced value.

### Display

Each row is centred independently on the display:

```
     3 vs 3
Dampening 10%
```

The counts row colours each side by who it is rather than by how many are left: your team's
count always reads green, the enemy's always red.

Solo shuffle swaps the top row for the round record, with the round line below it. The win
count is drawn green, the loss count red. The round line's own `6/6` reads yellow, apart from
its "Round" label. The record row carries no fraction of its own, since a shuffle is always
six rounds and the win/loss count alone already says enough.

```
  2W - 3L
 Round 6/6
Dampening 30%
```

## Settings

Single options panel. Panel description reads "Shows a team alive-count, the current
dampening percentage, and your solo shuffle round record in arena."

| Setting | Type | Default | Notes |
| --- | --- | --- | --- |
| Enabled | checkbox | on | Master switch. Off means the gate never opens. |
| Hide Blizzard | checkbox | on | Dims Blizzard's own top-center arena widgets while in scope. |
| Font size | slider | 16 | 10-24, applies to every row. |
| Font | dropdown | Game Default | The face every row draws in. Lists the client's own faces plus anything another addon has registered with LibSharedMedia-3.0. |
| Outline | dropdown | Outline | None, Outline, or Thick outline. |
| Numbers only | checkbox | off | Drops the words, so the round line reads `4/6` and dampening reads `50%`. |
| Dampening only | checkbox | off | Hides the alive count, the round record, and the round line, leaving the dampening row. Test mode previews the same. |

The panel header also carries two buttons: Test toggles test mode (sample data, draggable),
and Reset to Defaults restores every setting above and the display's position, after a
confirmation prompt.

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Nothing shows in an arena | Check "Enabled". Click Test briefly to confirm the rows exist and draw with sample data. |
| Dampening row is missing entirely | The dampening aura was unreadable this session (absent, secret, or not a number); the row hides rather than showing a blank or a zero. |
| Enemy alive count seems to skip an opponent | Either it has been continuously out of sight for 1.5 seconds, drawn hidden without changing the count, or it disconnected or left and Blizzard cleared its visibility override, drawn the same way but this time subtracted from the count and marked with `?` since it can no longer be confirmed alive. A departed ally is handled the same way. |
| Round record is missing in a solo shuffle | Either the client has not called the match a shuffle yet, or the two widgets could not be read. Both recover on their own once the client answers. |
| Record is stuck one round short at the results screen | The board refused to book the final round, most often because it had not yet been credited when it was read. The record holds at the five-round figure rather than guessing at the split. |
| Cannot move the display | Test mode is off. Click Test in the settings panel first. |
| Blizzard's own arena widgets are gone | Expected while "Hide Blizzard" is on and you are in scope; they return to whatever alpha MiniDampen found them at on leaving, so they can come back dimmed if another addon had already dimmed them. |
