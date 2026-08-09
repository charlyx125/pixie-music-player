# Pixie — Project Plan

A cute AI music-mascot side project: gesture-driven cassette picker, LLM-powered vibe interpretation, Spotify playback. Built to be fun _and_ to demonstrate real agentic-reliability engineering (not a thin LLM wrapper) — now extended with retrieval-augmented generation and a lightweight eval harness.

---

## 1. Concept

- User summons pixie (tap icon or Siri Shortcut → opens web app).
- Pixie greets, offers today's "cassette tapes" (Spotify's top-hits playlist).
- User can ask for more / describe a vibe ("something like Gaga but not Gaga").
- Claude interprets the vibe → **retrieves relevant candidates from the tagged fallback pool first** → generates/refines suggestions grounded in those real options → each is verified against Spotify's Search API before ever reaching the user.
- User picks a song (or grabs a cassette via hand gesture, v2) → pixie plays it via Spotify Web Playback SDK.
- Pixie shows a wait/loading state while song spins up, confirms once actually playing (not just "API said ok").

**Design philosophy:** the LLM call is the easy half. The reliability layer around it — retrieval grounding, verifying suggestions exist, confirming playback actually started, handling ambiguity, timing out gracefully — is what makes this a real system, not a wrapper.

---

## 2. Tech pieces

| Piece                 | Tool                                                                                              | Notes                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Wake / open           | iOS Shortcut or tap-to-open button                                                                | True custom Siri response inside a web app needs native dev — out of scope                                                        |
| Gesture control       | MediaPipe Hands (browser, webcam)                                                                 | v2 — detects grab/swipe gestures                                                                                                  |
| **Retrieval (RAG)**   | **Local tagged fallback pool (~15-20 songs, v1)**                                                 | **See §3a. Retrieval source doubles as the v1 fallback pool — no separate dataset**                                               |
| Vibe reasoning        | Claude API (tool use / function calling)                                                          | Suggests/refines candidates from retrieved context, not blind generation                                                          |
| Song lookup           | Spotify Search API                                                                                | Verifies Claude's suggestions actually exist                                                                                      |
| "Top 5" list          | Spotify Get Playlist endpoint, pointed at an official curated playlist (e.g. Today's Top Hits ID) | Spotify's own top-tracks/recommendations/new-releases endpoints are dead for new apps (deprecated Nov 2024, further cut Feb 2026) |
| Playback              | Spotify Web Playback SDK                                                                          | Requires user's own Spotify Premium login (OAuth)                                                                                 |
| Playback confirmation | SDK `player_state_changed` event                                                                  | Push-based — don't poll; treat as the "did it actually start" signal                                                              |
| Auth                  | Standard OAuth, `.env` for keys                                                                   | Anyone forking the project uses their own Spotify + Claude keys                                                                   |
| **Eval harness**      | **Manual script, fixed test set (v1)**                                                            | **See §3c. Automated regression on every prompt change is v2, not v1**                                                            |

---

## 3. User / data flow

```mermaid
flowchart TD
    A[User opens pixie] --> B[Pixie greets: what would you like to listen to?]
    B --> C{User choice}
    C -->|See today's tapes| D[Fetch Spotify curated top-hits playlist]
    C -->|Describe a vibe| E[Retrieve relevant subset from tagged fallback pool]

    D --> G[Show 5 cassettes]

    E --> E1[Send vibe + retrieved candidates to Claude as grounding context]
    E1 --> F{Vibe description usable?}
    F -->|Vague/nonsense| F1[Pixie asks a follow-up question]
    F1 --> F2{User wants to clarify or say 'surprise me'?}
    F2 -->|Clarify| E
    F2 -->|Surprise me| H[Claude picks/refines candidates from retrieved list]
    F -->|Usable| H

    H --> I[Verify each candidate against Spotify Search, one at a time]
    I --> J{Exists on Spotify?}
    J -->|No| K{Whose problem is it?}
    K -->|User's own vague/unusual ask| L[No results — ask user to reword]
    K -->|Claude suggested something unfindable| M[Feed back to Claude: try another from retrieved list. Max 2 retries per slot, then 'no match']
    J -->|Yes, but region-blocked| N[Tell user: found it, not available in your region — want another?]
    J -->|Yes, available| O[Add to verified list, show status: 'verifying...']

    O --> G

    G --> P[User selects a song]
    P --> Q[Send play command to Spotify Web Playback SDK]
    Q --> R[Pixie shows cute wait animation/message]
    R --> S{player_state_changed fires within timeout?}
    S -->|Yes, playing| T[Pixie confirms: enjoy!]
    S -->|No, timeout| U[Fail loud: something didn't start — try again?]
```

### 3a. Retrieval (RAG) design — v1

**Why this counts as real RAG, not just verification:** the existing reliability layer (Search API check) verifies output _after_ generation. Retrieval grounds the model _before_ generation — Claude picks from a real, known-good candidate set rather than generating blind from training data, which should reduce hallucination rate at the source.

- **Source (v1):** the same ~15-20 song fallback pool already scoped for v1, tagged by vibe/genre/mood. No new dataset — the pool does double duty as both fallback and retrieval source.
- **Retrieval step:** given a vibe description, do a simple tag/keyword match against the pool (no vector embeddings needed at this scale — that's v2+ territory if the pool grows to hundreds/thousands of songs).
- **Prompt construction:** feed the retrieved candidates into Claude's prompt explicitly — "here are songs tagged as matching this vibe: [list] — pick or refine from these, or explain if none fit."
- **Fallback if retrieval finds nothing relevant:** Claude can still generate from its own knowledge, but that suggestion goes through the existing (stricter) verification path — same three-way retry logic as before, since it's now unverified-by-retrieval.

### 3b. Existing reliability layer (unchanged from prior plan)

- **Three-way retry split:** hallucination (Claude suggested something that doesn't exist) / transient (Spotify API blip) / refusal (Claude declines) — each handled differently, max 2 retries per slot.
- **Dual-source playback confirmation:** trust `player_state_changed`, not just the "200 OK" from the play command — same shape as the AUD-110 "verify the action took" pattern.
- **Proactive token refresh, rate-limit backoff:** react to Spotify's 429s rather than self-imposing an arbitrary request cap.

### 3c. Eval harness — v1

**Purpose:** confirm retrieval grounding actually reduces bad suggestions, and catch regressions when the prompt or retrieval logic changes.

- **Test set:** ~15-20 fixed vibe descriptions, mix of clear ("upbeat 2000s pop") and ambiguous ("something like Gaga but not Gaga").
- **Per test case, log:** vibe input → retrieved candidates → Claude's suggestions → verification pass/fail per suggestion.
- **Metric:** pass rate (suggestions that verify successfully) across the fixed set.
- **Run cadence (v1):** manual — run it yourself after any prompt or retrieval change, compare pass rate to the last run.
- **Not in v1:** automated CI-style regression running on every commit — that's v2.

---

## 4. v1 / v2 scope boundary

**v1 (build first — smaller, fully complete slice):**

- Tap/click cassette selection (no gesture control)
- ~15-20 song fallback pool, tagged by vibe — doubles as retrieval source
- RAG retrieval step wired into the prompt (§3a)
- Minimal UI: text + static image, no animation
- Full existing reliability logic (§3b)
- Manual eval script against fixed test set (§3c)

**v2 (defer, do not build yet):**

- MediaPipe hand-gesture control
- Expand fallback/retrieval pool to ~100 songs (consider embeddings-based retrieval if tag-matching stops scaling)
- Pixie animations
- iOS Shortcut / Siri wake integration
- Automated regression eval on every prompt change
