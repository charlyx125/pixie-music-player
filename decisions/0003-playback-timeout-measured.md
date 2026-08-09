# 0004 — Playback timeout is measured, not guessed

**Date:** 2026-08-09 · **Decided by:** Joyce

## Decision

Slice 1b logs milliseconds from _play command sent_ → `player_state_changed` on
every play. After ~20 plays spread across different times and network
conditions, the timeout = **slowest observed + headroom**.

**Until then: 5000 ms, marked PROVISIONAL in code.** It must not survive into
v1 unmeasured.

## Why not just pick a number

There is no official Spotify figure — neither the SDK docs nor the community
threads have one. The standard practice is to anchor a timeout to the
dependency's observed p99 rather than a round guess.

## What makes the measurement valid

- **Log the first play of a session separately.** It has to register the
  browser as a Spotify device first, so it's slower than every play after it
  and would otherwise poison the sample.
- **Spread the plays out.** Twenty plays in one minute on good wifi measures
  one moment, not the range.

## Why other users wouldn't change the number

Latency here is dominated by local device registration, browser, and wifi — not
Spotify's load. Spotify already serves hundreds of millions; five more users is
noise. But the sample is valid _for this machine and connection_, and would
need re-measuring if the app ever ran on other people's.

## Rejected

**Fixing 5s and moving on.** Faster, but lets a placeholder quietly become the
real number — which CLAUDE.md explicitly warns against.

## Sources

- [Spotify Web Playback SDK docs](https://developer.spotify.com/documentation/web-playback-sdk)
- [spotify/web-playback-sdk issue #113](https://github.com/spotify/web-playback-sdk/issues/113)
- [Redis — P99 latency](https://redis.io/blog/p99-latency/)
