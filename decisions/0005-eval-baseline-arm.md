# 0005 — The eval runs a RAG-off baseline arm

**Date:** 2026-08-09 · **Decided by:** Joyce

## Decision

The eval (Slice 6) runs the **same fixed vibe set twice**:

| Arm         | What Claude gets                             |
| ----------- | -------------------------------------------- |
| RAG **on**  | the vibe **+** retrieved songs from the pool |
| RAG **off** | the vibe only — Claude generates from memory |

Both arms report pass rate and unique-song count. The vibe set must be
identical across arms or the comparison means nothing.

## Why

A lone pass rate is uninterpretable. _"82% of suggestions were real"_ — 82%
against what? The off arm is the control, and it turns a number into a claim:

```
RAG on:   82 / 100 real
RAG off:  61 / 100 real
→ grounding cut invented songs from 39 to 18
```

It also does a second job we only realised after
[0004](0004-pool-is-a-floor.md): it's how you tell whether Claude is genuinely
reaching past the pool or would have suggested those songs anyway.

## Rejected

**Pass rate alone**, as literally specified in plan.md §3c. Cheaper — one run
instead of two — but it tracks change over time without ever establishing
whether RAG works in the first place.

## Reading the result

Small gaps are noise, not evidence. Claude's output varies between runs, so
82% vs 79% proves nothing; re-run before believing a narrow margin. 82% vs 61%
is real.

## Note

This extends plan.md §3c, which specifies pass rate only. plan.md should be
updated to match.
