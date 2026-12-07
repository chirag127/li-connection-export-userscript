---
type: Architecture
description: Structure and data flow of the single-file LinkedIn connection export userscript.
tags: [userscript, linkedin, voyager, export]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `li-connection-export.user.js`, v1.0.0, `@grant none`, matches `https://www.linkedin.com/mynetwork/*`.
- A blue chip (bottom right) or Alt+E toggles a panel. Alt+E is ignored while focus is in an input or textarea.
- `run()` pages `/voyager/api/relationships/connections?count=40&start=N` with `credentials: "include"`.
- Headers: `csrf-token` from the JSESSIONID cookie (quotes stripped, `ajax:` prefix kept), `x-restli-protocol-version: 2.0.0`, normalized JSON accept.
- Response: URNs in `data["*elements"]` (or `data.elements`), profiles in `included`, joined by `entityUrn`.
- Row: `{id, name, headline, url}`. Dedupe by `id`. Stops on empty page, Stop, or 4000 rows. Waits 120-300 ms between pages.
- On HTTP error it stops and points to the DOM fallback.
- `domFallback()` scrolls up to 200 times, reads `a[href*="/in/"]` links, dedupes by URL, stops when height stops growing.
- Export: CSV (`name,headline,url`, all fields quoted), JSON (all rows), Copy (profile URLs, one per line).
- Panel shows the newest 200 rows and is draggable by its header.

Note: a code comment says the `ajax:` prefix is removed; the code keeps it, which matches AGENTS.md.
