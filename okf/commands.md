---
type: Playbook
description: Checks for the region-select userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---
# Commands

No package.json, build or automated tests exist.

## Syntax check (verified 2026-12-07, Node v26.14.0)

```sh
node --check region-select.user.js && echo OK
```

Healthy output:

```text
OK
```

## Copies match

```sh
cmp region-select.user.js region-select-userscript.user.js && echo SAME
```

Healthy output: `SAME` (verified 2026-12-07).

## Manual test

See AGENTS.md "Test": open `netflix.com`, Alt+G, pick a region (change the dropdown; the default display is not a selection), Dry run shows `nv_geo` with verify and reload tags and the proxy note, Apply sets the cookie and reloads.
