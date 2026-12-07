---
type: Reference
description: Design decisions evident in the li-connection-export code and AGENTS.md.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no build, no dependencies. Bump `@version`; update URLs point at raw `main`.
- Use the Voyager API the site itself uses, with the page session. Read-only.
- Keep the `ajax:` prefix in the csrf token.
- Dedupe by entity URN, so reruns do not duplicate rows.
- Cap at 4000 rows and add random 120-300 ms pacing to stay bounded.
- DOM fallback exists because Voyager response shapes change.
- Install steps live in the shared install guide; link it, do not duplicate.
- The `-userscript.user.js` copy exists [GUESS] for compatibility with the repo name `li-connection-export-userscript`.
