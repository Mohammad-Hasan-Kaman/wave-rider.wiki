# Development

## Requirements

- Node.js (standard library only — the project has **no dependencies**).
- A browser, for playing the game. No build step for the game itself.

## Quick start

```sh
npm run build:worker   # builds edge/worker.js from edge/worker.src.js + shared core
npm run build:deploy   # builds edge/worker.deploy.js (statics + API in one file)
npm test               # 63 automated tests (node:test)
npm start              # dev server on http://localhost:8787
```

The dev server serves the static game from `public/` and mounts the exact
production Edge worker under `/api/*`, so local behaviour matches
deployment. Against a real store:

```sh
STORE_URL=... STORE_TOKEN=... npm start
```

## Project structure

```
public/            Static game (no build step, ES modules, Canvas)
  js/core.js       Shared deterministic engine: stage table, cave
                   generation, wave physics, monster/gem simulation,
                   Power Garden, scoring. Pure — no DOM, no fetch, no
                   Math.random, fixed 60-tick step.
  js/game.js       Canvas rendering, particles, input, fixed-tick driver
  js/ui.js         Screens, stage select, HUD, garden overlay, leaderboard
  js/api.js        Independent API client layer (configurable base URL)
  js/i18n.js       FA (default, RTL) + EN string tables
  js/audio.js      WebAudio sound effects (synthesised, no files)
  js/storage.js    localStorage: settings, stage progress, anonymous id
edge/
  worker.src.js    Edge application source (handlers, validation, storage)
  worker.js        GENERATED single file — paste this into the Arvan panel
  worker.deploy.js GENERATED bundle: statics + API in one Edge app
server/
  dev-server.mjs   Local server: static files + the real worker under /api/*
  serve-deploy.mjs Local server for the deploy bundle (statics + API, one app)
  wr-kv/           The production leaderboard store (Node stdlib service,
                   systemd unit; runs on the VPS behind mhkaman.com/wr-kv/)
scripts/
  build-worker.mjs Inlines core.js into worker.src.js -> edge/worker.js
  build-deploy.mjs Builds the single-app deploy bundle
tests/             node:test suite + bots that play the game end-to-end
docs/              API.md, DEPLOYMENT.md, DATABASE.md
assets/            banner.jpg + screenshots used in the README
```

## Tests

`npm test` runs 63 automated tests (`node:test`), including bots that
play the game end to end. The shared core is pure and deterministic, so
the same run can be replayed exactly by the client, the worker and the
tests.

## The deterministic core

Everything that decides a run lives in `public/js/core.js`: the stage
table, cave generation, wave physics, monster/gem simulation, the Power
Garden and scoring. It has no DOM, no fetch and no `Math.random`, and
steps at a fixed 60 ticks per second. The Edge worker inlines the same
file, so the client and the server can never disagree about a run — which
is what makes [[API Score Submission|score verification]] possible.
