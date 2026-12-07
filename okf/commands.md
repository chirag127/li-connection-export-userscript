---
type: Reference
description: Local checks and in-page actions for li-connection-export.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check (verified 2026-12-07)

```sh
node --check li-connection-export.user.js
```

Healthy output: nothing, exit code 0. This does not test live-site behavior.

## Copy parity check (verified 2026-12-07)

```sh
cmp li-connection-export.user.js li-connection-export-userscript.user.js && echo SAME
```

Healthy output: `SAME`.

## In-page actions

Open My Network, Connections. Press the chip or Alt+E.

- Run: pages the API. Healthy status: `done: <n> connections`.
- Stop: ends the loop after the current page.
- DOM fallback: healthy status `DOM fallback finished: <n>`.
- CSV / JSON: download `connections.csv` / `connections.json`.
- Copy: profile URLs to the clipboard.

Error status looks like `stopped: HTTP <code> (use the DOM fallback below)`.
