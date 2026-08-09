# 0004 — The song pool is a floor, not a ceiling

**Date:** 2026-08-09 · **Decided by:** Joyce

## Decision

RAG grounds Claude in the pool; Claude is expected to **reach past it**. The
pool is a starting point and a fallback, not the menu.

The prompt says *"pick **or refine** from these"* (plan.md §3a) — and "refine"
is doing real work in that sentence. Suggestions from outside the pool are the
intended behaviour, not a bug.

## Why

**Pool-only would make the reliability layer pointless.** If every suggestion
comes from a pre-verified pool, nothing can be hallucinated — so Search
verification and the three-way retry split have nothing to do. The part of this
project that makes it engineering rather than a wrapper would be dead code.

**And 15–20 songs runs out in about three sessions.** plan.md's own example
vibe — *"something like Gaga but not Gaga"* — is a discovery request that a
fixed pool cannot answer.

## Rejected — Pixie as a curated mixtape mascot

Pool-only is a legitimate product: every song real by construction,
vibe-matched by hand, zero hallucination risk. Rejected because Claude stops
choosing songs and becomes a tag translator — a filter could do the rest. It's
a smaller product than the one plan.md describes.

## How we'd catch the failure

A **100% pass rate is the warning sign**, not the goal — it most likely means
Claude is reciting the pool. The tell is variety, and it's countable:

```
20 test vibes × 5 suggestions = 100 suggestions
unique songs across all 100 = ?
```

- ~17 unique → reciting the pool. Degenerate.
- ~60 unique → using it as a floor. Working.

So the eval tracks **two** automatic numbers that catch opposite failures:
pass rate (hallucination) and unique-song count (parroting).

## Caveat

At 15–20 songs, expect fairly pool-heavy behaviour in v1 regardless. The real
test of this is v2's 100-song pool.
