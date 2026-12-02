# FAQ

## Where can I play it?

Right in the browser, no install: https://wave-rider.mohammadhasankaman-xwoyo.arvanedge.ir/

## Do I need an account?

No. No account, no install, no personal data. Scores are stored under an
anonymous id kept in your browser's `localStorage`.

## Is it really one button?

Yes — hold to rise, release to fall. Mouse, touch or `Space`. There is
also an optional pointer-follow control in Settings (the orb eases toward
the pointer), and the Power Garden uses taps/clicks.

## How many stages are there?

12. Each has a target score and a time cap; winning unlocks the next one
and earns 1–3 stars. Bosses guard the finish of stages 4, 8 and 12. See
[[Stages and Bosses]].

## How does scoring work?

One deterministic formula, identical on client and server — see
[[Scoring]]. The result card breaks your total into five lines (kills,
gems, garden bonuses, distance, near-miss) that always sum to the total.

## Can scores be cheated?

No — every online score is replayed and recomputed on ArvanCloud Edge
before it is accepted; the recomputed score must match the claim exactly.
See [[Edge Architecture]] and [[API Score Submission]].

## Does it work offline?

Yes. The game is fully playable offline; online, scores are verified at
the edge and appear on the leaderboards.

## Which languages does the UI support?

Persian (RTL, default) and English (LTR).

## Where is the leaderboard data stored?

Scores persist through wr-kv, a small KV-over-REST service on the VPS
behind `https://mhkaman.com/wr-kv/` (see the repository's
`docs/DATABASE.md`). The Edge worker has no built-in database, so the
store is a separate adapter. In local development the game uses a
clearly-labelled in-memory adapter and scores do not persist.

## How do I deploy my own copy?

See [[Deployment]] — build `edge/worker.deploy.js` with
`npm run build:deploy` and paste it into an ArvanCloud Edge Computing
app. The same file is attached to every
[release](https://github.com/Mohammad-Hasan-Kaman/wave-rider/releases).

## Who made it?

**Mohammad Hasan Kaman** — https://mhkaman.com — for the ArvanCloud
Game On Edge contest. MIT licensed.
