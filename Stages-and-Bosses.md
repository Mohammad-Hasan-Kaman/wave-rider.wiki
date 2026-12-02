# Stages and Bosses

The main mode is **12 stages**, each harder than the last: faster scroll,
denser spawns, new monster types, narrower cave, more pillars, stronger
wind. Every stage has the same goal — reach the finish gate with at least
the target score before the time runs out.

| # | Stage | Target | Distance | Time cap | Wind | Boss |
|---|---|---|---|---|---|---|
| 1 | Calm Cave — غار آرام | 665 | 850 m | ~85 s | 0.05 | — |
| 2 | Wind Tunnel — تونل باد | 1,610 | 1,134 m | ~104 s | 0.08 | — |
| 3 | Sharp Turns — پیچ‌های تند | 1,260 | 1,417 m | ~123 s | 0.14 | — |
| 4 | Waking Pillars — ستون‌های بیدار | 1,400 | 1,701 m | ~142 s | 0.18 | **Boss** |
| 5 | Bat Rain — باران خفاش | 2,660 | 2,079 m | ~161 s | 0.21 | — |
| 6 | Deep Rift — شکاف عمیق | 3,010 | 2,457 m | ~180 s | 0.24 | — |
| 7 | Gem Storm — طوفان گوهر | 3,990 | 2,835 m | ~198 s | 0.27 | — |
| 8 | Dark Spiral — مارپیچ تاریک | 5,670 | 3,213 m | ~217 s | 0.29 | **Boss** |
| 9 | Gale — تندباد | 6,230 | 3,591 m | ~236 s | 0.31 | — |
| 10 | Monster Den — لانه غول‌ها | 6,790 | 4,158 m | ~265 s | 0.33 | — |
| 11 | Final Rush — شتاب نهایی | 7,770 | 4,725 m | ~293 s | 0.35 | — |
| 12 | Heart of the Cave — قلب غار | 9,240 | 5,292 m | ~321 s | 0.36 | **Boss** |

## Monsters

| Monster | Base points | Behaviour |
|---|---|---|
| Slime | 10 | Slow; two shots |
| Bat | 20 | Flutters; one shot |
| Dart | 15 | Very fast, zigzags; one shot |
| Splitter | 30 | Bursts into two small slimes when killed |
| Brute | 50 | Big and tough; sometimes drops a **heart** pickup (+1 life) |
| Boss (Final Boss) | 200 | Guards the finish of stages 4, 8 and 12; very tough, always drops a **heart** pickup |

## Bosses

Stages 4, 8 and 12 each guard their finish with one boss: 26 HP, worth
200 points, spawning once — 2,200 units before the finish gate — with a
warning banner. Killing it drops a heart plus four gems and two big gems.
A Brute drops a heart with a 35% chance.

There is no endless mode and no daily challenge. Progress, best scores
and stars persist in `localStorage`.
