---
type: Reference
description: Design decisions evident in the region-select code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---
# Decisions

- Single file, zero dependencies, `@grant none`: the script runs with the page origin.
- Broad `@match`: it is a cross-region tool; the chip shows only on `KNOWN` hosts, Alt+G works everywhere.
- Client-trust only: IP-locked hosts get a "you need a proxy" note instead of a fake unlock.
- Never auto-apply: dry run first, apply is user-triggered, old values are snapshotted.
- The Alt+G hotkey is guarded by `isTyping()`; the Escape close handler is not.
- Risk is gray (licensing, not consumer rights); the tool writes only cookies the page already reads.
- TikTok India is better served by tiktok-india-unlock-userscript.
