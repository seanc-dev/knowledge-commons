# Personas and interactions

Depends on foundations.md. Read that first.

---

## Personas

### Citizen
A layperson trying to understand a claim landscape before acting (voting, vaccinating their child, assessing a news story). Low technical capacity to evaluate sources directly. High stakes in being dismissed or manipulated. Primary read-user of the commons.

### Domain expert
A researcher, practitioner, or informed specialist. Capable of proposing claims, citing sources at depth, and defending position under rigorous challenge. Motivated by wanting their argument to travel on merit regardless of institutional position.

### Skeptic / challenger
Someone (expert or lay) who believes a held claim is weaker than presented, or that a contested claim deserves a hearing it isn't getting. Needs a protocol that lets them challenge *and be heard* without credential gatekeeping, while still being subject to the same rigour standards as anyone else.

### Journalist / researcher / synthesiser
Maps the claim landscape for external use (article, policy brief, curriculum). Needs the graph to surface structural properties: which claims are fragile, which have survived N challenges, where consensus is actually shifting.

### Arbiter agent
Certified non-human mediator of engagements. Not a persona in the human sense but a first-class actor in the system.

### Adversary
Bad-faith participant trying to launder a position, exhaust arbiters, flood the graph, or capture the curation layer. Assume they exist and are well-resourced. Design against them explicitly; don't assume good faith.

---

## Interaction boundaries

Three tiers, intentionally kept separate:

### Tier A — Human ↔ Commons (direct)
A human queries, proposes, or challenges the commons without an agent in between. The commons presents the graph directly. No synthesis beyond simple indexing / filtering.

This tier is the audit surface. If the agent-mediated tiers produce something surprising, a human can always drop to Tier A and inspect raw.

### Tier B — Human ↔ Personal Agent ↔ Commons
A human works through a personal agent that queries the commons on their behalf, synthesises results at their preferred granularity, and helps them formulate proposals or challenges. The personal agent is not an arbiter — it's a user-side tool. It does not have write authority on its own; the human ratifies submissions.

### Tier C — Agent ↔ Commons (arbiter)
Certified arbiter agents mediate engagements between challengers and defenders of a claim. They produce transcripts (L4), which are first-class nodes. They do not have authorial position; they judge according to the truth-finding protocol (L6).

**Lock proposal:** Tier A must always remain available. If at any point a user cannot drop to Tier A and see the raw graph, the system has failed a core trust invariant.

---

## User stories (first pass, non-exhaustive)

### Citizen stories

- As a citizen looking at a political candidate, I want to see where their stated positions have T1-T3 support and where they're T4/normative, so I can separate "this is factually wrong" from "I disagree with their values."
- As a citizen about to make a medical decision, I want to see which claims are evidence-strong but contested (values-load), which are evidence-weak but uncontested (underexamined), and which are straightforwardly well-established. I do not want a single "safe / unsafe" verdict.
- As a citizen who has been told "the science is settled," I want to be able to see the structure that settlement rests on — which specific studies, what their scope was, where the load-bearing edges are.
- As a citizen whose lived concern has been dismissed, I want a protocol that will hear my challenge if it's well-formed, without requiring me to have credentials.

### Domain expert stories

- As a researcher, I want to propose a claim with my sources and see it enter the graph at a confidence level that reflects the actual evidence, not my institutional position.
- As a researcher watching a field, I want to see which claims are fragile (few supporting edges, high contestedness) and flag them as research priorities.
- As a researcher whose work contradicts consensus, I want a protocol that will engage with my argument structurally rather than dismissing it because it's outside consensus.

### Skeptic / challenger stories

- As a challenger, I want to contest a claim via the engagement protocol and have the outcome (held / shifted / forked) recorded regardless of which way it went.
- As a challenger who loses, I want the transcript of why I lost preserved so future-me (or future challengers) don't have to re-run the argument from zero.
- As a challenger, I want confidence that the arbiter agent is in truth-finding mode, not consensus-preservation mode. I should be able to see the certification and audit history of the arbiter mediating my engagement.

### Journalist / synthesiser stories

- As a journalist, I want to query "claims in domain X where confidence has shifted materially in the last 12 months" and get a structured answer.
- As a journalist, I want to cite a specific node with a stable identifier such that if the node is superseded later, the history is visible from the citation.

### Adversary stories (designed against)

- As a bad-faith actor, I want to flood the graph with weak claims to exhaust arbiters. (Mitigation: cost/rate-limiting on proposals; arbiters triage.)
- As a bad-faith actor, I want to capture the source-curation layer for a topic. (Mitigation: L8 — curation is itself challengeable claims.)
- As a bad-faith actor, I want a certified arbiter I can influence. (Mitigation: L7 ongoing adversarial certification; de-certification is a real move.)
- As a bad-faith actor, I want to strip attribution and recombine arguments misleadingly. (Question: L5 is attribution-as-metadata — does that cut against or with this threat? Needs thinking.)

---

## Open product questions (for ratification before architecture)

1. **Does a claim require a proposer to be accountable in some way?** Pseudonymous? Staked? Fully anonymous? This is a tradeoff between L5 (travel on merit) and adversary-defence.
2. **What's the minimum viable engagement protocol?** Two-round steelman-then-judge? Something more elaborate? The simpler the better for v1, but too simple means it won't handle genuine disagreements.
3. **Who bootstraps the first claims and arbiter certifications?** The founding question for any commons. Can't be "us," can't be "nobody."
4. **Is there a global graph or federated graphs?** One commons for all domains vs topic-specific graphs with inter-graph linking. Has large downstream consequences for governance.
5. **What counts as a "domain"?** Physics is one thing; political ethics is another. Does the tier system need to vary by domain?
6. **How does the system handle genuinely normative T4 claims?** "Refuses to collapse, shows the claims" is the stated posture — but presented how? The interaction design here is load-bearing on whether the system is useful or just abdicates.

These are the ones where a wrong call early has high downstream cost. Worth time before moving on.
