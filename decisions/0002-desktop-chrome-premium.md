# 0005 — Desktop-only, Chrome, Spotify Premium

**Date:** 2026-08-09 · **Decided by:** Joyce

## Decision

Pixie is a **desktop app, run in Chrome, on a Spotify Premium account.** Not a
phone app.

## Why it came up

The Web Playback SDK — the piece that actually plays audio — has four ways to
fail:

| Failure                                | Fixable?                                   |
| -------------------------------------- | ------------------------------------------ |
| Requires Spotify Premium               | Not in code. Joyce has Premium ✅          |
| Doesn't run in mobile browsers at all  | Not fixable — desktop-only sidesteps it ✅ |
| Needs browser DRM support              | Yes — use Chrome ✅                        |
| OAuth redirect URI / scopes fiddliness | Yes — config ✅                            |

All four are cleared, so **playback is no longer a project-threatening risk.**
It can still break during Slice 1b, but only in fixable ways.

## What this avoids

plan.md describes summoning Pixie by tap or Siri Shortcut, which reads
phone-shaped. Had it been a phone app, the Web Playback SDK would have been
unusable and the design would have had to change: Pixie becomes a _remote
control_ (Spotify Connect API telling an already-running Spotify app what to
play) rather than being the player itself. **Not needed now** — but that's the
fallback if this ever goes to phones.
