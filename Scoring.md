# Scoring

The scoring formula is deterministic and identical on the client and the
server — the whole formula, nothing else adds or multiplies points, ever.

## The formula

- **Kill:** the monster's fixed base points (see
  [[Stages and Bosses]]), × the Star multiplier, × the kill-combo
  multiplier, rounded. On screen a kill shows `+50`, or `50 ×1.25 = 63`
  while the combined multiplier is above ×1; the current multipliers and
  the live combo are always visible in the HUD.
- **Kill combo:** consecutive kills without taking a hit build a streak
  that multiplies kill points — streak 1–4: ×1, 5–9: ×1.25, 10–14: ×1.5,
  15–19: ×1.75, 20+: ×2. Any hit resets the streak (and the multiplier)
  to zero. Kills more than 200 ticks apart do not chain.
- **Near-miss:** threading past a crystal pillar with less than 40 units
  of clearance pays **+25**, once per pillar.
- **Gem:** +3 (big gem +10), × Star multiplier.
- **Garden line clear:** +250 per completed row/column, × Star
  multiplier; a Star-dominated clear pays an extra +150 per line.
- **Discarding a block:** +30, × Star multiplier. (All garden points —
  line clears, their Star bonus and discards — form the "garden bonuses"
  line of the result breakdown.)
- **Distance:** +1 per 14 world units flown. Never multiplied.
- **Star multiplier:** `1 + 0.05 × yellow (Star) cells` in the garden.

## Result breakdown

The result card breaks the total into exactly five lines, which always
sum to the total: **kill points + gem points + garden bonuses + distance
points + near-miss points**.

## Stars

Winning a stage earns 1–3 stars: 2 stars from 135% of the target score,
3 stars from 175%. Stars are stored per stage in `localStorage`.
