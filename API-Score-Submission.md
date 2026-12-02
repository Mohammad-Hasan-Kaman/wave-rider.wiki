# API — Score Submission

Base: same origin as the game (the Edge app is bound to the site's
route), or any base set in the client via `window.ONEHOP_API_BASE`. All
responses are JSON. Errors use `{ "ok": false, "error": "<code>" }`.

Current rules version: **7.0.0**.

## GET /api/health

Reports live configuration.

```json
{ "ok": true, "rulesVersion": "7.0.0", "store": "rest" | "memory",
  "ai": true | false, "time": "2026-11-30T00:00:00.000Z" }
```

`store: "memory"` means the development adapter is active (scores do not
persist across restarts). `ai` is true only when the optional message
adapter is configured.

## POST /api/score

Submits a finished stage run for validation. The server replays the input
log with the shared deterministic core under the stage's own parameters
and stores the run only if the run is valid and the recomputed score
equals `claimedScore` exactly.

Request:

```json
{ "mode": "stage",
  "stage": 3,
  "seed": 1234567890,
  "inputs": [
    { "tick": 12, "type": "hold", "down": true },
    { "tick": 640, "type": "place", "offer": 0, "x": 0, "y": 0, "rot": 1 },
    { "tick": 640, "type": "discard", "offer": 1 },
    { "tick": 640, "type": "resume" }
  ],
  "checkpoints": [
    { "tick": 400, "state": { "...": "simulation snapshot" }, "hash": 123456789 }
  ],
  "claimedScore": 886,
  "playerId": "p-xxxxxxxx",
  "playerName": "Display name",
  "nonce": "unique-per-submission"
}
```

Each stage's seed is a deterministic hash of the stage id and a fixed
salt, computed by the shared core; a run submitted with any other seed is
rejected. Input rules: `tick` is a non-negative integer ≤ 1 800 000 and
ticks must be non-decreasing across the log. `place` needs `offer` 0–2,
`x`/`y` inside the 6×6 garden and `rot` 0–3. At most 6000 inputs; body
≤ 768 KB.

### Checkpoint verification

A full replay of a long run costs more than one edge isolate's
per-request budget (measured live: a ~1200-tick replay completed, a
~2500-tick replay returned 500), so the client records a snapshot of the
whole simulation state every 400 ticks and sends it as `checkpoints`.
The worker verifies a few short segments instead of the whole log:

- the **first** segment (fresh run → first checkpoint);
- the **last two** segments (second-to-last checkpoint → last checkpoint,
  last checkpoint → finish);
- **one middle** segment, picked with server-side entropy (store token +
  nonce + server time), when the tick budget allows it.

A segment is verified by resuming the simulation from its start snapshot
and replaying only that segment's inputs: a middle segment must land
exactly on the submitted checkpoint (same tick, same state hash) without
finishing early, and the final segment must finish the run. The bar is
the same as a full replay: the recomputed score must equal `claimedScore`
exactly.

Checkpoint rules the worker enforces: at most 60 checkpoints; ticks
strictly increasing; gaps of 400 ticks (800 when a level-up spans a
multiple); first checkpoint within 800 ticks; the final segment must
finish within 800 ticks of the last checkpoint. Runs **without**
checkpoints are still accepted, but only by full replay, capped at 1000
inputs — anything longer must send checkpoints (`413 replay-too-large`).

Responses:

- `200 { "ok": true, "verified": true, "score": 886, "rank": 3, "won": true, "stars": 2 }`
- `400` validation errors: `bad-mode`, `bad-stage`, `bad-player`,
  `bad-nonce`, `bad-inputs`, `bad-score`, `bad-seed`, `bad-input`,
  `bad-input-order`, `seed-mismatch`, `bad-checkpoints`, `bad-checkpoint`,
  `bad-json`, `body-too-large`
- `409 { "error": "replay-detected" }` — nonce already consumed
- `413 { "error": "replay-too-large" }` — a long run submitted without
  checkpoints (over the 1000-input full-replay cap); resubmit with
  checkpoints
- `422 { "error": "run-invalid" }` — the log is impossible
- `422 { "error": "score-mismatch" }` — replayed score ≠ claimed score
- `422 { "error": "checkpoint-mismatch" }` — a checkpoint's hash does not
  match its state, or a replayed segment does not land on the checkpoint
  it claims to reach
- `429 { "error": "rate-limited" }` — more than 20 submissions/min per IP
- `503 { "error": "store-full" }` — nonce store cap reached

## GET /api/leaderboard

Global board (`?scope=total&playerId=<id>`): for each player, the sum of
their best score on every stage. Top 50. With `playerId`, also returns
the caller's own standing.

```json
{ "ok": true, "scope": "total",
  "entries": [{ "playerId": "p-…", "name": "…", "score": 5210, "stages": 7 }],
  "mine": { "rank": 2, "best": 5210 } }
```

One stage's board (`?scope=stage&stage=<1..12>&playerId=<id>`): best
score per player on that stage, top 50.

```json
{ "ok": true, "scope": "stage", "stage": 3,
  "entries": [{ "playerId": "p-…", "name": "…", "score": 1250,
                "kills": 23, "gems": 31, "level": 3 }],
  "mine": { "rank": 2, "best": 1250 } }
```
