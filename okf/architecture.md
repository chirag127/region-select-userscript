---
type: Reference
description: Structure and data flow of region-select.user.js.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
---
# Architecture

One IIFE in `region-select.user.js`. `@grant none`, `@run-at document-start`, `@noframes`, `@match *://*/*`.

- Data tables: `REGIONS`, `KNOWN` (host to cookies, note, optional `proxyHint`), `IPLOCK`, `GATE_SIGNALS`, `STALE_STORAGE_RE`.
- `state` holds host (without `www.`), region, snapshot and applied flag.
- `hostConf()` looks up `KNOWN[host]`, then a parent host for subdomains.
- `currentPlan()` builds rows of planned and previous cookie values (dry run).
- `apply()` snapshots old values, calls `setCookie`, clears matching localStorage/sessionStorage keys, reloads after 1 s if any cookie has `reloadAfter`.
- `reset()` restores or deletes snapshotted cookies and reloads.
- `boot()` injects styles, adds the chip (shown only on known hosts), re-attaches it via MutationObserver, and binds Alt+G guarded by `isTyping()`.
- The snapshot lives in memory only; after the apply reload, Reset reports "Nothing to reset yet." [GUESS: inferred from code, not tested].
