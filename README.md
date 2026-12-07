> Maintained in [chirag127/region-select-userscript](https://github.com/chirag127/region-select-userscript). [Install](https://raw.githubusercontent.com/chirag127/region-select-userscript/main/region-select.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# 🌍 Region & Geo Unlock

Override the **region** a site reads from its **own cookie** on any host that trusts a
client-side signal — with a per-site cookie table, a "you need a proxy" notice for
IP-locked services, and **dry-run → apply → reset**. No proxy, no tunnel, no build.

> A region gate is one of two things. **(1) Client-trust** — the service picks its catalog
> from a cookie/header on every request; a userscript can write that cookie. **(2) IP-lock** —
> the service refuses outright for the source IP; no cookie helps, only a proxy or relay.
> This tool does **(1)** and is honest about **(2)**. TikTok India is the proven case, but it's
> better served by the [TikTok mirror handoff](https://github.com/chirag127/tiktok-india-unlock-userscript) —
> this is the general cookie-override path for everything else.

## Install

First read the shared **[userscript install guide](https://github.com/chirag127/userscript-install-guide)**
(how to set up ScriptCat / Tampermonkey). Then click:

**[Install region-select.user.js](https://raw.githubusercontent.com/chirag127/region-select-userscript/main/region-select.user.js)**

## Use

Open a site that has a region cookie. A 🌍 chip appears on hosts with a known override
(press **Alt+G** anywhere to open the panel; **Escape** closes it while it is open). On a host
with no `KNOWN` entry, Dry run and Apply only tell you to add the host to `KNOWN` in the script;
the panel has no UI to add per-site entries.

| Button | What it does |
|--------|--------------|
| **Dry run** | Shows the exact cookies that would be set (`name=value`, the previous value, and `verify`/`reload` tags) and any "you need a proxy" note. **No page change.** |
| **Apply** | Snapshots the old values (in memory), writes each cookie on `location.hostname` and on the last two labels of the host (e.g. `netflix.com`; on `bbc.co.uk` that is `co.uk`, a public suffix the browser rejects), removes `localStorage`/`sessionStorage` keys matching `STALE_STORAGE_RE`, and reloads after 1 s if a cookie has `reloadAfter`. |
| **Reset** | Restores the snapshotted values (or deletes the cookie if it wasn't there before) and reloads. Works only in the same page session as Apply: the snapshot is in memory, so after Apply's reload Reset reports "Nothing to reset yet." Delete only clears `location.hostname` and `.`+`location.hostname`, so a cookie Apply wrote on the parent domain (e.g. `netflix.com` from `www.netflix.com`) survives. |

Pick a **region** from the preset list, or enter a **Custom ISO** (two letters). Netflix,
Spotify, Disney+ and Vimeo take the ISO directly. Amazon (`i18n-prefs`/`glow-locale`) is
hardcoded to `en_US` and BBC (`editionid`) to `uk`, whatever region you pick.

The dropdown shows **United States** first, but no region is selected until the dropdown fires a change event (checked against the code 2026-12-07): Dry run and Apply say "Pick a region first." until you choose an option. To use US, pick another region and then US again.

## Method

| Step | Source |
|------|--------|
| Classify | client-trust (cookie) vs IP-lock (source IP); the tool only does client-trust and says so for IP-lock |
| Cookie table | `KNOWN[host]` → `{ name, value(iso), reloadAfter, verify }` + optional `proxyHint`; subdomains fall back to the parent host; the `IPLOCK` lookup is exact-match only, so e.g. `player.vimeo.com` gets no proxy note (vimeo has no `proxyHint`) |
| Apply | snapshot previous values (memory only) → set cookies on `location.hostname` + last two host labels → remove `localStorage`/`sessionStorage` keys matching `STALE_STORAGE_RE` → reload after 1 s if `reloadAfter` |
| Reset | restore the snapshot (delete on `hostname` and `.hostname` only if it was empty) → reload; no snapshot survives a reload |
| Gate detect | `GATE_SIGNALS` regex over the page text → "gate signal detected" hint |

`@grant none` - everything runs with the page's own origin.

## Run and test

There is no build and no dependency. The script runs in a userscript manager.

- Syntax check: `node --check region-select.user.js` (prints nothing on success).
- Manual test: open a `KNOWN` host such as `netflix.com`, press **Alt+G**, pick a region, run **Dry run**, then **Apply** and check the cookie after the reload. Reset cannot be tested after a reloading Apply (snapshot lost); test it on `bbc.co.uk`, whose entry does not reload.

## Configuration

Edit the constants at the top of `region-select.user.js`, then bump `@version`:

- `REGIONS`: preset ISO codes in the dropdown.
- `KNOWN`: per-host cookie table.
- `IPLOCK`: hosts that need a proxy.
- `GATE_SIGNALS` and `STALE_STORAGE_RE`: page-text and storage-key patterns. `STALE_STORAGE_RE` is over-broad: `regi` also matches unrelated keys such as `register`, `registration` or `registeredUser`, and Apply removes them.

## Project layout

| Path | Purpose |
|------|---------|
| `region-select.user.js` | The userscript (install target). |
| `region-select-userscript.user.js` | Byte-identical copy under the old name. |
| `AGENTS.md` | Agent rules. |
| `okf/` | Knowledge bundle. |

## Limitations

- **IP-locked services won't unlock with a cookie.** Netflix, Disney+ and most CDNs gate on
  source IP. The `proxyHint`/`IPLOCK` note tells you a proxy is the real fix; the tool will
  not pretend otherwise.
- **Cookie names change.** The `KNOWN` table is best-effort and marked `verify` where the exact
  cookie wasn't re-confirmed. Add or edit entries (and bump `@version`) as sites change.
- Some services re-derive the region server-side after a short while, or on login; the
  cookie only steers the catalog until then.
- The broad `@match *://*/*` is intentional; the chip only appears on known hosts, and the
  panel opens with `Alt+G` on any host, but without a `KNOWN` entry it can only report that none exists.

## Risk

**Gray: licensing deals, not consumer rights.** The tool only writes a cookie the page already
reads; it does **not** bypass a server check, decrypt DRM, or route around a source-IP gate.
Respect each service's terms and where you're entitled to access its catalog.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).

## License

[MIT](LICENSE) © 2026 chirag127
