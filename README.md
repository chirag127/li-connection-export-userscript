> Maintained in [chirag127/li-connection-export-userscript](https://github.com/chirag127/li-connection-export-userscript). [Install](https://raw.githubusercontent.com/chirag127/li-connection-export-userscript/main/li-connection-export.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# LinkedIn Connection Export

Exports connections to CSV or JSON with name, headline and profile URL, paging the Voyager API.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/li-connection-export-userscript/main/li-connection-export.user.js
```

## Usage

Open My Network → Connections, press the ⤓ chip (Alt+E), Run, then export.

## Limits

- Voyager shapes change; a DOM fallback button is included
- Capped at 4000 rows
- Headlines are whatever the card exposes

## Risk

Gray: reads your own data through the site API.

## Development

- No build and no dependencies. `li-connection-export.user.js` is the product.
- `li-connection-export-userscript.user.js` is a byte-identical copy.
- Syntax check: `node --check li-connection-export.user.js` (no output means OK).
- Live behavior needs a manual check on a matching LinkedIn page.

## Configuration

Constants in the script: `PAGE = 40` rows per request, `MAX = 4000` rows. No settings UI.

## Layout

- `li-connection-export.user.js` - the userscript
- `li-connection-export-userscript.user.js` - identical copy
- `AGENTS.md` - agent rules
- `okf/` - knowledge bundle

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).
