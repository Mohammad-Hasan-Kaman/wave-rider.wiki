# Edge Architecture

The game is one ArvanCloud Edge app (`edge/worker.deploy.js`): the same
isolate serves the page and the API, so there is no origin server in the
request path at all.

## Static serving is one map lookup

The page, CSS, JS and favicon are embedded in the bundle as strings; a
static request is a path lookup plus a `Response` build — no file reads,
no parsing, no per-request computation. Versioned asset URLs
(`file?v=<content-hash>`) are served with
`Cache-Control: public, max-age=31536000, immutable`, so repeat visits
never re-download or even re-validate them; the HTML pages (which carry
the versioned URLs) get `max-age=300`, so a redeploy reaches everyone
within five minutes without any purge. API responses carry
`Cache-Control: no-store`.

## Score verification runs at the edge

A run is fully described by `(seed, input log)`. The client submits the
log; the Edge worker verifies it with the exact same simulation under the
stage's parameters and accepts the score only if the recomputed value
matches the claim **exactly**. Impossible logs are rejected, each
submission nonce can be used once, and submissions are rate-limited.

A full replay of a long run costs more than one edge isolate's
per-request budget (measured live: a ~1200-tick replay completed, a
~2500-tick replay returned 500), so the client also records a snapshot of
the whole simulation state every 400 ticks and sends it with the score.
The worker verifies a few short segments instead of the whole log — the
first segment, the last two, and one middle segment picked with
server-side entropy — and a segment only counts if the replay lands
exactly on the submitted checkpoint (same tick, same state hash) or
finishes the run. Short runs without checkpoints are still verified by a
full replay (capped at 1000 inputs). See [[API Score Submission]] for the
protocol and the error codes.

## The leaderboard runs at the edge too

Per-stage boards are stored per stage (best per player), and the global
total is **precomputed** — every accepted submission refreshes
`scores:total` from the stage list already in hand, so reading the total
board costs a single store fetch instead of twelve parallel ones (the
twelve-read aggregation survives only as a fallback when the precomputed
key is missing). Only the durable bytes live elsewhere: the worker reads
and writes them through the wr-kv KV-over-REST service (one small file
per key on the VPS, behind `https://mhkaman.com/wr-kv/`).

## Score submission is one round-trip

The worker's `POST /submit` endpoint on wr-kv checks and consumes the
nonce, appends the entry and refreshes the precomputed total in a single
store request. The earlier path needed three sequential round-trips and
exceeded the edge isolate's ~3 s per-request budget, so wins were stored
but their acknowledgement was lost. A replayed nonce returns 409, a full
store 503.
