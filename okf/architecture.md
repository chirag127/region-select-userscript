---
type: Reference
description: Structure and data flow of region-select.user.js.
tags: [userscript, architecture]
generated: {by: claude-code, at: 2026-12-07}
---
# Architecture

One IIFE in `region-select.user.js`. `@grant none`, `@run-at document-start`, `@noframes`, `@match *://*/*`.

- Data tables: `REGIONS`, `KNOWN` (host to cookies, note, optional `proxyHint`), `IPLOCK`, `GATE_SIGNALS`, `STALE_STORAGE_RE`.
- `state` holds host (`location.host`, so including any port, with a leading `www.` stripped), snapshot, region, busy, route and applied flag.
- `hostConf()` looks up `KNOWN[host]`, then a parent host for subdomains. `ipLocked()` uses `IPLOCK[state.host]` (exact match only), then `hostConf()?.proxyHint`; so `player.vimeo.com` gets no proxy note.
- `currentPlan()` builds rows of planned and previous cookie values (dry run).
- `apply()` snapshots old values, calls `setCookie`, clears matching localStorage/sessionStorage keys, reloads after 1 s if any cookie has `reloadAfter`.
- `reset()` restores or deletes snapshotted cookies and reloads.
- `setCookie` writes on `location.hostname` and the last two host labels (`co.uk` on `bbc.co.uk`, which browsers reject); `delCookie` clears only `hostname` and `.hostname`, so parent-domain cookies survive Reset.
- `boot()` injects styles, adds the chip (shown only on known hosts), re-attaches it via MutationObserver, and binds Alt+G guarded by `isTyping()`. The Escape handler `keys()` is bound only while the panel is open and is not guarded by `isTyping()`.
- The snapshot lives in memory only; Apply reloads after 1 s when any cookie has `reloadAfter` (all entries except `bbc.co.uk`), after which Reset reports "Nothing to reset yet." (from the code).
- `state.region` starts `null` and is set only by the select's `onchange` (or a valid two-letter custom ISO), so the default-displayed "United States" is not selected until the user changes the dropdown; Dry run and Apply then report "Pick a region first." (checked against the code 2026-12-07).
