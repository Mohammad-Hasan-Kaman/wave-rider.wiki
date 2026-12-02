# Wave Rider — Wiki

![Wave Rider banner](https://raw.githubusercontent.com/Mohammad-Hasan-Kaman/wave-rider/main/assets/banner.jpg)

**Play it live:** https://wave-rider.mohammadhasankaman-xwoyo.arvanedge.ir/

Wave Rider (موج‌سوار) is a browser flying-adventure game built for the
ArvanCloud **Game On Edge** contest. A little firefly soars through a
magical neon cave: hold to rise, release to fall, dodge the crystal
pillars while your shots take down waves of cute monsters — then spend
their gems on a garden of power blocks.

One game, three proven loops fused together: one-button wave flight,
survivors-style auto-fire, and a block-puzzle Power Garden.

## Pages

- [[How to Play]] — controls, goal, hearts, wind, surges
- [[Stages and Bosses]] — all 12 stages, targets, bosses
- [[Scoring]] — the deterministic scoring formula
- [[Power Garden]] — block families, line clears, rewards
- [[Edge Architecture]] — what runs at the edge, and why
- [[API Score Submission]] — the score API and checkpoint verification
- [[Deployment]] — deploying the game on ArvanCloud Edge
- [[Development]] — local setup, tests, project structure
- [[FAQ]] — common questions

## Quick facts

- **12 stages**, bosses on stages 4, 8 and 12.
- **Deterministic scoring** — one formula, identical on client and server.
- **Verified scores** — every online score is replayed and recomputed on
  ArvanCloud Edge before it is accepted.
- **Leaderboards** — per-stage boards plus a global board.
- **No install, no account, no personal data.** Desktop, tablet, mobile.
- **UI in Persian (RTL, default) and English (LTR).**
- **63 automated tests** (`node:test`).

Repository: https://github.com/Mohammad-Hasan-Kaman/wave-rider