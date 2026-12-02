# How to Play

## Goal

Reach the finish gate with at least the **target score**, before the time
runs out. Winning a stage unlocks the next one and earns **1–3 stars**
(2 stars from 135% of the target, 3 from 175%).

## Controls

| Input | Action |
|---|---|
| Hold mouse / touch / `Space` | Rise |
| Release | Fall |
| Move the mouse (Settings → pointer-follow control) | The orb eases toward the pointer |
| Tap a block, tap a garden cell | Place the block (level-up screen) |
| Rotate button or `R` key | Turn the selected block — hover it first to preview the rotated shape as a ghost |
| Skip button | Trade the selected block for +30 points |

The game screen fills the whole browser viewport; a fullscreen button sits
in the HUD.

## Flight

The firefly has real momentum — strong rise/fall accelerations, weak
damping (it overshoots) and high speed caps, so control is about timing,
not casual tapping. The collision radius stays smaller than the drawn orb,
and there are still **3 hearts**: touching a wall, a pillar or a monster
costs one heart and a brief invincibility window.

## Wind

Deterministic wind bands push the orb up or down (shown by the HUD wind
arrow, streaks on screen and a banner), and the direction flips every
band — band 1 pushes down, band 2 up, and so on, so the next gust can be
read from the one before it. Gusts are capped below the fall acceleration,
so the wind can slow a descent to a hover but never trap the orb against
a wall. Stage 1 has only a whisper of wind, so a first-timer still learns
in near-calm air.

## Surges

Twice per stage — at 30% and again at 75% of its length — a denser
monster wave arrives with a pillar cluster and a warning banner, and
spawns run twice as fast for 1200 units.

## Combat

The firefly auto-fires at the nearest monster — you only steer. Kills drop
gems; gems fill an XP bar and trigger level-ups, which open the
[[Power Garden]]. See [[Scoring]] for what each kill and gem is worth.

## After a run

The result card breaks your total into five lines (kills, gems, garden
bonuses, distance, near-miss) that always sum to the total. After a win it
offers a **Next Stage** button (on stage 12, a replay instead). Your
progress, best scores and stars persist in `localStorage`.
