# Common Knowledge

An open-source, LLM-maintained public claim-graph intended as bedrock epistemic infrastructure. *Common Knowledge* is the working name; see [docs/charter.md](docs/charter.md) for rationale. Repository slug `knowledge-commons` is preserved for now.

Claims, confidence, dissent, scope conditions, and **outcomes-under-rigorous-engagement** (transcripts of attempted refutations and what moved / didn't) are all first-class objects. Downstream applications (agent-mediated democracy, representative "twins," voter-side probing agents) sit on top.

**Current state.** Design and bootstrap phase; single project lead (Sean Cassidy) under a real bandwidth constraint; no code yet. Bootstrap governance is committed structurally in [docs/foundations.md](docs/foundations.md) L13–L14: bootstrap-era artefacts are provisionally treated with named excavation mechanisms; leadership transition is publicly conditioned with peer-reviewer standing; recruitment criteria are published in advance. Collaborators welcome — particularly those whose disagreement with the design will be substantive.

This repo starts at product-shape, not architecture. Read in order:

1. [docs/charter.md](docs/charter.md) — purpose, non-goals, commitments, success and failure criteria. The "why" everything else implements.
2. [docs/foundations.md](docs/foundations.md) — the foundational locks. Load-bearing decisions; the rest falls out of them.
3. [docs/personas-and-interactions.md](docs/personas-and-interactions.md) — who uses the system, at what boundary, for what.
4. [docs/candidate-lifecycle.md](docs/candidate-lifecycle.md) — how a proposed claim moves from draft to resolution. Depends on foundations.
5. [docs/engagement-protocol.md](docs/engagement-protocol.md) — the two-stage (decomposition then arbitration) engagement architecture with context isolation, named anti-patterns, structured receipts, contest protocols as first-class arbitration outputs.
6. [docs/concerns-and-counters.md](docs/concerns-and-counters.md) — pressure-test scaffolding: concerns raised about the design, counters, residual risks honestly named.

Research and positioning:
- [docs/prior-art-chatgpt.pdf](docs/prior-art-chatgpt.pdf) — ChatGPT Deep Research landscape scan.
- [docs/prior-art-claude.md](docs/prior-art-claude.md) — Claude background-agent landscape scan.
- [docs/prior-art-synthesis.md](docs/prior-art-synthesis.md) — triangulation of the two, with implications for the paper.
- [docs/outreach.md](docs/outreach.md) — preferred approach for direct outreach; deferred until white paper skeleton exists.

Still to write (explicitly flagged):
- **Epistemic grounding doc** — default rubric, domain-specific variants, named rubric-level anti-patterns. Load-bearing; own conversation.
- **Account / identity model** — pseudonymous continuity, reputation curves, the minimum needed for stake-weighting and frivolous-challenge penalty to bite.
- **L9 certification framework design** — the social-contract structure among provider institutions.
- **White paper** — primary audience civic/governance; engineering/OSS secondary.

Nothing here is code yet. Everything here is contestable.
