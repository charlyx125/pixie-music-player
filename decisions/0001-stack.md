# 0004 — Python server, TypeScript browser

**Date:** 2026-08-09 · **Decided by:** Joyce

## Decision

- **Browser:** TypeScript + React + Vite
- **Server:** Python + FastAPI + pydantic

## Why there is a server at all

The Claude API key and Spotify client secret cannot live in the browser —
anyone can read them in devtools. Key custody forces a server.

Split of responsibilities:

| Browser                       | Server                      |
| ----------------------------- | --------------------------- |
| UI, cassette list, vibe input | Claude calls                |
| Web Playback SDK (audio)      | Spotify Search verification |
|                               | Eval script                 |

## Why TypeScript in the browser

Not a preference — a constraint. The Spotify **Web Playback SDK** is browser
JavaScript and runs nowhere else. Note this applies only to _playback_; the
Spotify **Web API** (Search, playlists) is plain HTTP and any language can call
it, which is why it lives on the server.

## Why Python on the server

Anthropic ships an official SDK for both languages, so SDK availability alone
doesn't decide it. Python wins on what surrounds the SDK:

- **pydantic** validates Claude's structured tool-use output and fails loudly
  on a malformed suggestion — that's Slice 2's entire job.
- The eval and embeddings ecosystem is Python-first, which is where v2 goes.

## Rejected

- **TypeScript everywhere.** One language, one toolchain — genuinely simpler.
  Rejected because pydantic and the eval ecosystem are worth the second
  toolchain, given Joyce is fluent in both.
- **Java.** Viable — strong types, official SDK, models the retry split well.
  Too much ceremony per change for a project this size.
- **Scala.** Its sealed traits/ADTs would model `found | not_found | error` and
  the three-way retry split better than anything else considered — the compiler
  would refuse to let a case go unhandled. Rejected for slow compiles and a
  near-absent LLM ecosystem. **Worth stealing anyway:** model those states as
  explicit typed unions, not booleans or nullable fields.
- **C++.** No official SDK; HTTP/JSON/OAuth all by hand. Buys execution speed,
  which this project never needs.

## The general principle

Nothing here is CPU-bound — every slow moment is network wait on Spotify or
Claude. So the language should optimise for ecosystem and iteration speed, not
execution speed.
