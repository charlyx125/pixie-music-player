# Decisions

One decision per file.

**What belongs here:** a choice with a **rejected alternative** — the
road not taken and why. If there's no alternative that lost, it's documentation,
not a decision, and it belongs in `build.md` or `plan.md` instead.

**What lives elsewhere:**

- **Open questions** → [build.md §3](../build.md). That's the queue; this is
  the archive.
- **Build order and slice contents** → [build.md](../build.md).
- **What Pixie is** → [plan.md](../plan.md).

If a decision gets overturned, mark it `Superseded by NNNN` at the top rather
than deleting it. The reasoning is the point.

| #                                         | Decision                                  | Rejected                          |
| ----------------------------------------- | ----------------------------------------- | --------------------------------- |
| [0001](0001-stack.md)                     | Python server, TypeScript browser         | TS-everywhere, Java, Scala, C++   |
| [0002](0002-desktop-chrome-premium.md)    | Desktop-only, Chrome, Premium             | Phone app via Spotify Connect     |
| [0003](0003-playback-timeout-measured.md) | Playback timeout is measured, not guessed | Fixing 5s and moving on           |
| [0004](0004-pool-is-a-floor.md)           | The song pool is a floor, not a ceiling   | Pixie as a curated mixtape mascot |
| [0005](0005-eval-baseline-arm.md)         | The eval runs a RAG-off baseline arm      | Pass rate alone, per plan.md §3c  |
