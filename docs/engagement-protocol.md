# Engagement protocol

Depends on [foundations.md](foundations.md) (L1, L3, L6, L7, L8, L9) and [candidate-lifecycle.md](candidate-lifecycle.md). Read those first.

This doc locks **structural requirements** of the engagement protocol. The specific rubric for "steelmanned to a defined standard" and the exact deliberation mechanics inside the arbiter quorum are explicitly left open for the L9 social-contract framework to refine. The goal here is to make the protocol concrete enough to be implementable and testable without closing the parts that are genuinely research-frontier.

---

## Architecture: two stages, not one

Engagement is split into two distinct stages with strict context isolation between them:

```
[raw submission + rhetoric]
            │
            ▼
  ┌──────────────────────┐
  │  Decomposition stage │   ← certified decomposition agent(s)
  └──────────────────────┘
            │
            ▼
[evidence-tree] [stake declaration] [metadata]
            │
            ▼
  ┌──────────────────────┐
  │   Arbitration stage  │   ← certified arbiter quorum
  └──────────────────────┘
            │
            ▼
  [resolution + structured receipt + transcript]
```

**The arbiter quorum does not see the original rhetoric.** This is a hard constraint. Rhetoric-stripping is enforced by what does and does not travel across the stage boundary, not by arbiter vigilance. Original raw submission is preserved in the graph for audit and for decomposition-challenge processes, but does not enter the arbiter context window.

### Decomposition stage

**Inputs:**
- Raw submission (claim text, free-form argument, supporting sources)
- Optional stake declaration from the submitter (structured form — see below)

**Outputs:**
- **Evidence tree**: the argument decomposed into discrete claims, sources, and inferential links. Each node in the tree is typed (assertion, observation, citation, inference) and scoped.
- **Stake declaration** (structured, even if the submitter didn't provide one explicitly): who is stating it, lived relationship to the issue, cost-of-being-wrong, motivation. Rhetoric in the original submission is extracted and either mapped to evidence, mapped to stake, or discarded.
- **Metadata**: proposed tier, domain tags, proposed scope, proposed confidence dimensions (L5).

**Agents:** certified decomposition agents, drawn from the same social-contract framework as arbiters (L9) but scored on **faithfulness of decomposition** rather than fair-minded arbitration. These are different certifications.

**Decomposition is itself challengeable.** A `challenge-decomposition` raised by proposer, challenger, or third party triggers its own engagement on whether material was dropped, mischaracterised, or routed incorrectly.

### Arbitration stage

**Inputs:**
- Evidence tree, stake declaration, metadata (from decomposition stage)
- Engagement structure (who proposed, who challenged, what challenge types)
- Applicable rubric (default epistemic rubric or domain-specific variant)

**Outputs:**
- Resolution of one of the L6 types (accepted / rejected / forked / scope-narrowed-and-accepted / accepted-with-minority-report / unresolved-needs-more-evidence)
- **Contest protocol** (see below) — always present, always non-empty
- Structured receipt (see below)
- Transcript as first-class node (L4)

---

## Required round structure

The arbitration stage runs through defined rounds. Specific duration of each round is tier-varying and set empirically; the round *sequence* is fixed.

1. **Opening positions.** Proposer and challenger submit their structured cases (via their user-side agents) working from the decomposed evidence tree. No new rhetoric is introduced; what comes in is claims + evidence + inferential links.
2. **Counter-steelmen.** Each side produces an explicit steelman of the *other* side's position. This is an artefact, not just a mental exercise. Failure to produce a good-faith steelman is a signal the arbiter weights against the failing side.
3. **Arbiter clarification.** Arbiters ask structured clarification questions of each side. Questions and answers are part of the transcript.
4. **Final positions.** Each side offers their final structured case, accounting for counter-steelmen and clarifications.
5. **Arbiter deliberation.** The quorum deliberates. Whether deliberation is independent-then-aggregated or collaborative is L8-open (see below).
6. **Resolution and receipt.** Quorum produces resolution, structured receipt, and transcript.

---

## Named anti-patterns — arbiters must explicitly rule out in every resolution

Every resolution's structured receipt must explicitly assert that the resolution did not rely on any of these. Arbiters found to have produced resolutions that implicitly rely on an anti-pattern — caught during audit or challenge — incur de-certification risk (L9).

- **Credential-authority reliance.** The resolution was not driven by who was speaking but by what they said and how they evidenced it.
- **Tier-collapse.** The resolution did not fuse claims across tiers (L11). A T1 component and a T4 component remain separate.
- **Minority-report suppression.** If substantial unresolved dissent exists, it was preserved as a first-class artefact rather than averaged away.
- **Pattern-match to familiar shape.** The resolution engaged with the specific claim, not with its resemblance to a familiar contested position. Imported template responses are flagged.
- **Stake-content leakage into evidence weighting.** Stakes influenced engagement-handling (which they may, by design) but did not weight the evidence tree.
- **Rhetorical carry-over.** The arbiter resolution did not cite or rely on any content that should have been stripped at the decomposition stage. If such content is detectable in the receipt, the resolution is invalid and re-runs at a different quorum.
- **Consensus-preservation.** The resolution did not favour current consensus merely because it is current consensus; it engaged with the challenging evidence on merit.

Arbiters may add additional explicit assertions where relevant (e.g., "this resolution did not rely on oral-to-injection extrapolation" would be the kind of domain-specific anti-pattern that the L9 framework can introduce).

---

## Contest protocol (required arbitration output)

Every resolution carries a **contest protocol**: a structured statement of what would move the resolution, authored by the arbiter quorum. The contest protocol is a first-class artefact that travels with the claim.

**Always non-empty.** "No contest protocol uncovered" is not a valid output. Every claim in the commons — including T1 — remains contestable; what makes a claim T1 is how unlikely successful contestation is, not that contestation is impossible. Truth would admit of untouchable claims; knowledge is accretive, and the refusal-to-produce-verdicts commitment is inconsistent with a "nothing would move this" escape hatch.

### Three valid forms

1. **Specified.** Arbiters identify concrete evidence, methods, or observations that would move the resolution. Most common case. Example for an `accepted-with-minority-report`: "The minority position would move to accepted if evidence of [specific type] at [specified quality threshold] were produced; the majority position would move to rejected if [specified counter-observation] were demonstrated."

2. **Frontier-underdetermined** (a meta-protocol). Arbiters honestly report that the measurement apparatus, operational definitions, or conceptual framework required to diagnose the claim do not currently exist in the field. The protocol specifies **what would need to exist for a direct protocol to become specifiable.** Example: "This claim cannot currently carry a direct contest protocol because [operational definition X] is not established in the field. Contest this resolution by demonstrating that [X has been operationalised] or [measurement Y has become available]." This preserves contestability at the meta-level and gives future challengers a legitimate re-engagement path when the field advances.

3. **Process-failure: not a valid output.** If arbiters cannot produce either (1) or (2), this signals that the claim is under-specified (bounce to re-decomposition), the arbitration was inadequate (bounce to re-arbitration, typically with a larger quorum), or the claim is not well-formed enough to be in the graph at all. The lifecycle treats this as an auto-bounce condition rather than a terminal resolution.

### Guardrails against lazy use of frontier-underdetermined

Because form (2) could become a copout, it carries discipline:

- Requires explicit reasoning about *why* a direct protocol cannot be specified.
- Requires the meta-protocol to be concrete — "something, someday" is insufficient.
- Use of frontier-underdetermined is itself a queryable signal; patterns of over-use by particular arbiters is an audit signal for re-certification.
- "Frontier-underdetermined" on a claim where comparable claims in adjacent domains do carry direct protocols is prima-facie suspect and triggers scrutiny.

### Interaction with re-engagement

A contest protocol is prima-facie grounds for re-engagement: a challenger who can point to "the protocol specified that X would move the resolution; I am submitting X" has demonstrated legitimate grounds at a lower bar than open-ended re-engagement. This sharpens the frivolous-challenge vs. legitimate-challenge distinction in [candidate-lifecycle.md](candidate-lifecycle.md).

---

## Structured receipt format (minimum)

Every resolution produces a receipt containing:

- **Resolution type** (one of L6)
- **Contest protocol** (always non-empty; form 1 or form 2 per above)
- **Evidence tree nodes cited** with weight assigned to each
- **Stake declarations noted** (how they influenced engagement-handling, explicitly *not* resolution)
- **Anti-pattern assertions** (the named list above, each explicitly ruled out)
- **Reasoning chain** from evidence to resolution (not free-form explanation; structured)
- **Dissent record** if applicable (if resolution is accepted-with-minority-report, the minority position is fully preserved with its own reasoning chain)
- **Re-engagement conditions** (the contest protocol is the primary source of these; scope/tier triggers supplement it)

Receipts are queryable. A future participant can ask "show me resolutions where the credential-authority-reliance assertion was later overturned under audit" and learn about arbiter failure patterns over time.

---

## Divergence handling

When arbiters in a quorum produce different resolution types, this is a signal not a vote (L6). The divergence-handling sequence:

1. **Automatic escalation to larger quorum.** A new quorum of higher minimum size is drawn. Divergence among this quorum proceeds to step 2.
2. **Transform to unresolved-needs-more-evidence.** If the larger quorum also diverges, the resolution becomes unresolved, with the divergence itself recorded as structured output specifying what evidence types would resolve the divergence.
3. **Human review (for high-stakes claims only).** For T1 / T2 claims where divergence persists and the stakes justify the cost, a human review panel convenes. Human review is a last resort because it reintroduces the failure modes the commons is designed to avoid; it is preserved as a safety valve, not a routine step.

Divergence patterns across claims are themselves data: if particular arbiters systematically diverge from quorum majorities, that's an audit signal for re-certification.

---

## What is explicitly left open (for L9 social-contract iteration)

These are the design decisions that the provider social contract (L9) is expected to work out through its own research and refinement process. Naming them here so they are not silently assumed:

- **The specific rubric for "steelmanned to a defined standard."** What makes a steelman adequate? What specific failures invalidate it?
- **Independent-then-aggregated vs collaborative deliberation inside the quorum.** Different failure modes either way: independent avoids group-think but loses cross-pollination; collaborative may compound biases. Probably different tiers want different modes.
- **Exact thresholds for triggering divergence-escalation.** When does "different resolutions" become "meaningfully different"?
- **Domain-specific rubrics.** Physics arbitration probably differs materially from clinical-medicine arbitration or policy arbitration.
- **The catalogue of named anti-patterns.** The list above is v1. New anti-patterns will be surfaced by experience and should be addable (as challengeable claims about the protocol itself).
- **Round duration and tier-varying windows.** Empirical, set and revised based on actual engagement data.
- **Quorum-size curves by tier and stakes.**

---

## Invariants (not open for iteration)

These the protocol holds fixed regardless of how L9 evolves:

- The two-stage architecture (decomposition then arbitration, with context isolation).
- Anti-patterns are asserted in every receipt.
- Minority reports are preserved when substantial dissent exists.
- Contest protocol is always present and always non-empty; "no protocol uncovered" is not a valid output.
- Receipts are queryable and structured.
- Arbiters cannot have been parties to the underlying claim.
- Quorums span multiple certified providers.
- Human review exists but is a last resort, not a routine step.

Moving any of these requires amending [foundations.md](foundations.md), not amending this doc alone.
