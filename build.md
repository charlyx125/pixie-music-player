# build.md — Pixie build steps

Companion to `plan.md`. **plan.md is the source of truth for _what_ Pixie is
and every reliability decision. This file is _what order we build it in_, and
what counts as done for each step.** Settled choices with a rejected
alternative live in [`decisions/`](decisions/).

## How to use this file

- One slice at a time, in order. Each has a **Done when** line requiring _real
  evidence_ — a logged API response, an actual event, an actual played track.
  "It compiles" is not done.
- Don't start the next slice until the current one's evidence exists.
- Every assumption, deferred call, and known gap goes in **§3** — including
  provisional numbers.

## Build order

Prove each external dependency works _standalone_ first, then join.

```
1. Spotify  ─┐
2. Claude   ─┼─→ 4. Join: retrieval → Claude → verify ─→ 5. + playback + UI ─→ 6. Eval
3. Songs    ─┘
```

Slices 1–3 don't depend on each other and can be built in any order. 4–5 are
the joins.

**Why:** each external piece can fail for reasons we don't control. Finding
that out while it's isolated tells you _which_ piece broke; finding out during
integration doesn't. _Rejected:_ reasoning-first with playback last — faster
feedback and an earlier eval number, but it defers the environmental unknowns
to the end, which is the opposite of de-risking.

**Stack:** Python + FastAPI + pydantic on the server, TypeScript + React + Vite
in the browser — see [decisions/0001](decisions/0001-stack.md).

---

## 1. v1 build slices

### Slice 0 — Repo skeleton + secrets hygiene

**Goal:** it is impossible to commit a key, and impossible to start the app
with a missing one.

- `.gitignore` covering `.env` (done).
- `.env.example` with key _names_ only, no values.
- Config loader that reads keys once and throws a named error listing which key
  is missing. Never logs a value.

**Done when:** `git check-ignore -v .env` resolves to the rule, and starting
with a key removed prints `Missing SPOTIFY_CLIENT_SECRET` and exits — no
partial startup, no value echoed.

---

### Slice 1 — Spotify, standalone

Two capabilities, one dependency. Nothing here knows Claude exists.

**1a — Search: "does this song exist?"**

- Client-credentials auth. Proactive token refresh _before_ expiry, not
  refresh-on-401.
- 429 backoff honouring Spotify's `Retry-After`. No self-imposed request
  ceiling — retries are capped, throughput isn't.
- Returns a **structured three-way result**: `found` / `not_found` / `error`.
  `not_found` must be a positively confirmed empty result set — never inferred
  from a timeout or an exception.

_Done when:_ logged real responses for (a) a track that exists, (b) a
plausible-but-nonexistent track, (c) a forced network failure — producing three
_different_ structured results, not two.

**1b — Playback: play a hardcoded song and prove it started.**

- User OAuth (Premium), scopes for streaming + playback state.
- Web Playback SDK play command.
- **Dual-source confirmation:** the `player_state_changed` event **and** a
  manual poll backstop. A 200 from the play command is not success.
- **Log the latency** of every play, first-play-of-session separately — this is
  how the timeout gets its real number
  ([decisions/0003](decisions/0003-playback-timeout-measured.md)). Provisional
  5000 ms until then.

_Done when:_ a real track plays through the speakers, with the
`player_state_changed` payload **and** the poll result both logged; and a
forced timeout shows the loud-failure path.

---

### Slice 2 — Claude, standalone

Nothing here knows Spotify exists. Takes a vibe string (and later the retrieved
songs), returns structured suggestions.

- Structured output via tool use, validated by pydantic — a suggestion is a
  typed object, not prose we parse.
- Classify every response into: `suggestions` / `refusal_or_gibberish` /
  `transient_error`. These drive different retry behaviour in Slice 4 —
  **getting this classification right is the point of this slice.**

**Done when:** logged real Claude responses for a clear vibe, an ambiguous
vibe, and a nonsense vibe — and each classifier label is correct by inspection.
A refusal must not be labelled `transient_error`.

---

### Slice 3 — Song pool + retrieval (RAG)

No network at all. Pure data and a filter.

- **Pool:** ~15–20 songs, typed, each with `title`, `artist`, `tags[]`. Shape
  check runs on load. This one dataset does double duty: retrieval source
  (plan.md §3a) _and_ fallback backstop (§3b).
- **Retrieval:** `retrieve(vibe)` returns the matching subset by tag/keyword
  match. No embeddings — that's v2.
- An empty retrieval result is a **valid, positively-returned result**, not an
  error.

**Done when:** pool loads and passes the shape check; the tag vocabulary is
printed once so we can eyeball it's coherent (no one-off tags); and ~5
hand-written vibes each return a subset a human agrees with, while a nonsense
vibe returns an explicit empty list.

---

### Slice 4 — Join: retrieval → Claude → verify

The reliability core. Nothing reaches the user unverified.

- Vibe → retrieval (3) → Claude prompt with the retrieved songs as grounding
  context: _"here are songs tagged as matching this vibe: [list] — pick or
  refine from these, or explain if none fit."_ The pool is a floor, not a
  ceiling ([decisions/0004](decisions/0004-pool-is-a-floor.md)).
- Each suggestion verified against Search (1a), **in parallel**, one result
  slot each (see OPEN-3).
- **Three-way retry split, max 2 retries per slot:**
  - **Hallucination** (Search says it doesn't exist) → feed back to Claude, ask
    for another from the retrieved songs.
  - **Transient** (network blip / timeout / 5xx) → retry the same request.
  - **Refusal / gibberish** → do **not** retry blind; surface a follow-up
    question to the user.
- Region-blocked ≠ not found — found-but-unavailable is its own outcome and
  says so.
- If retrieval returned nothing, Claude may generate from its own knowledge, but
  that output is marked ungrounded and takes the same (strict) path.
- **Fallback pool only after retries are exhausted** — never a first resort.

**Done when:** each of the three branches is exercised by a forced failure, and
the logs show: correct branch taken, cap of 2 respected, no infinite loop, and
fallback pulled only post-exhaustion.

---

### Slice 5 — Join: verified songs → playback, + minimal UI

The smallest thing a user can actually tap.

- Fetch the curated top-hits playlist, show 5 cassettes (see RISK-1 — confirm
  the endpoint is reachable _before_ building on it).
- Vibe input box → Slice 4, showing a "verifying…" state per slot.
- Tap/click a cassette → Slice 1b playback.
- Text + one static image. **No animation, no gestures** (both v2).

**Done when:** a real playlist response renders 5 cassettes, and a click on one
results in an actually-playing track confirmed by both sources.

---

### Slice 6 — Eval script (manual run)

**Goal:** confirm RAG grounding actually reduces bad suggestions.

- Fixed set of ~15–20 vibe descriptions, mix of clear and ambiguous.
- Run the set **twice** — RAG on and RAG off
  ([decisions/0005](decisions/0005-eval-baseline-arm.md)).
- Per case log: vibe → retrieved songs → Claude's suggestions → verification
  pass/fail per suggestion.
- Two metrics, catching opposite failures
  ([decisions/0004](decisions/0004-pool-is-a-floor.md)):
  - **Pass rate** — how many suggestions are real songs. Catches hallucination.
  - **Unique-song count** — distinct songs across all suggestions. Catches
    Claude reciting the pool instead of reaching past it.
- Quality — _do these songs actually suit the vibe?_ — stays a human read. No
  counter answers it. (LLM-as-judge would, but it's v2 and needs its own
  validation.)
- **Manual run only.** Automated regression is v2.

**Done when:** one real run produces both numbers, written into §4 with the
date so the next run has something to compare against.

---

## 2. v2 — deferred. Do not build.

Nothing here gets built without Joyce asking explicitly. If a v1 slice starts
reaching for one of these, that's scope creep — stop and flag it.

- MediaPipe hand-gesture control replacing tap/click
- Expand pool to ~100 songs (and consider embeddings-based matching if
  tag-matching stops scaling)
- Pixie animations
- iOS Shortcut / Siri wake integration
- Automated regression running of the eval script on every prompt change
- LLM-as-judge scoring for suggestion _quality_ (needs the judge validated
  against Joyce's own read before its scores mean anything)

Canonical v1/v2 split lives in [plan.md §4](plan.md). This is a working copy —
if they diverge, plan.md wins.

---

## 3. Open questions & risks

**The queue. One at a time, most blocking first.** Settled items move to
[`decisions/`](decisions/).

### Open

- **OPEN-1 — "Whose problem is it?" has no runtime rule.** plan.md §3 branches
  on _user's vague ask_ vs _Claude suggested something unfindable_, but never
  says how the code tells them apart. **Blocks Slice 4.**
- **OPEN-2 — Which curated playlist ID.** **Blocks Slice 5.** See RISK-1.
- **OPEN-3 — plan.md and the build disagree on verification.** We're building
  parallel verification (per Joyce's v1 scope); [plan.md §3](plan.md) flowchart
  still reads _"one at a time."_ plan.md is the source of truth, so either that
  line gets updated or the build changes. Not urgent, but it can't quietly
  settle itself.

### Risks

- **RISK-1 — The curated-playlist endpoint may not be reachable.** plan.md
  notes Spotify killed top-tracks/recommendations/new-releases for new apps
  (Nov 2024, further cuts Feb 2026). The plan routes around this via Get
  Playlist against an editorial playlist — but editorial playlist access has
  _also_ been restricted for new apps. **Verify with one real request before
  Slice 5**, not during it. If it's dead, Slice 5 needs a different cassette
  source and that's a plan.md change.

## 4. Eval history

_(empty — first entry lands after Slice 6)_
