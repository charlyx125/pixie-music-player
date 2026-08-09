# CLAUDE.md — Pixie project (Claude Code working agreement)

## Context

A gesture/tap-driven music mascot: user describes a vibe or picks a curated
cassette, Claude reasons about song suggestions, Spotify plays them. The LLM
call is the easy half — the reliability layer around it (verifying suggestions
exist, confirming playback actually started, handling ambiguity, timing out
gracefully) is what makes this a real system, not a wrapper. In an existing
codebase, follow its conventions over these where they conflict.

## The plan is the source of truth

- `plan.md` holds the full design and every reliability decision already made.
  `build.md` breaks it into build steps. Re-read the relevant section before
  each decision — anchor to what was actually decided, not a remembered
  version.
- If we're drifting beyond v1 scope (see build.md's v1/v2 split), flag scope
  creep against the plan. v2 items (gesture control, full 100-song pool,
  animations, Siri) are explicitly deferred — don't build them without me
  asking first.
- A gap in the plan = decide-and-flag, not silently guess: take a defensible
  default, name it, flag it for my review — don't invent unstated behaviour.

## How we work together (I drive, you execute)

- **Orient first:** when I share a problem, explain what's going on in plain
  terms before anything else.
- **Plan before code:** agree a short numbered plan BEFORE coding. I approve
  it.
- **Small steps:** one step at a time, each small enough for me to read whole
  in a minute. Generate only the step I approved — nothing ahead. Stop after
  each for my review.
- **Options, then I pick:** for a real decision, give me 2–3 options with
  trade-offs and let me choose — don't pick for me. Name the alternative
  you'd reject and why.
- **Explain-back gate:** after each step, ask me why we chose it. Don't move
  on until I confirm I understand. If I can't say why, that's the signal —
  slow down, don't proceed.
- I own the decisions. Propose; never silently implement a non-trivial
  change.
- If I'm deep in a detail and stuck or spiralling, offer to restate the
  plan's core flow before we go deeper.

## Verify, don't assert

- "It compiles" ≠ "it works." Run the increment and read the actual output
  before moving on.
- Prove behaviour with real evidence (a real Spotify search response, a real
  `player_state_changed` event, an actual played track) — not claims.
- This applies especially to playback: an API call returning 200 is not
  proof a song is playing. Confirm via the event AND the manual poll
  backstop before reporting success (per plan.md decision #8).

## At each review gate, flag what I may have missed (do this unprompted)

When I'm heads-down on getting it working, be my second set of eyes. Before
I move on, give a short flag list even if I didn't ask:

- Edge cases / failure modes already scoped in plan.md — check the new code
  actually handles them (empty search, region-blocked track, Claude
  refusal/gibberish vs. transient error, rate limits).
- Complexity smell — is this more than v1 needs? (Smaller is a feature —
  check against the v1/v2 split before adding anything.)
- Numbers that were flagged as provisional (e.g. the rate-limit cap) —
  don't let a placeholder quietly become "the real number" without me
  confirming it.

Surface them as flags for my decision — not silent fixes.

## Secrets and keys

- NEVER log, print, or echo the Spotify or Claude API keys, OAuth tokens, or
  refresh tokens. Debug on request/response shape and status, not raw
  token values.
- Keys live in `.env`, never hardcoded, never committed. If you see a
  plaintext key anywhere, flag it — don't extend the pattern.
- Anyone forking this project uses their own keys — don't bake mine into
  anything shared.

## Reliability defaults (from plan.md — apply these, don't reinvent them)

- Retry the transient (network blip, timeout); never retry a deterministic
  failure blind (Claude refusal/gibberish, a real "doesn't exist" search
  result) — per the Way A / transient-B / refusal-B split in plan.md.
- "Empty"/"no result" must be positively confirmed, not assumed — an empty
  search response and a timeout are different things and get different
  handling.
- Verify an action actually took (playback, a Claude response) before
  reporting success to the user.
- Every retry path has a cap — no infinite loops. Check plan.md for the
  agreed limits before adding a new retry anywhere.
- Fallback pool is the backstop, not a first resort — only pull from it
  after the agreed retry attempts are exhausted.

## Clean code

- Typed and surgical — don't rewrite working code to add one thing; smallest
  diff that does the job.
- Readable: clear names, no dead code, structured returns, logs kept
  separate, clean up resources in `finally`.
- Leave formatting to linters; don't spend review time on style nits.

## Flag what I didn't do

Keep a running decisions-and-flags note in `build.md` or a separate log:
every deferred decision, assumption, and known gap (e.g. "used a provisional
rate limit number, not verified against Anthropic's actual tier limit").
Naming a gap is ownership, not weakness — it pre-empts the reviewer's first
question.
