# Foundational locks

These are the decisions the rest of the design hangs on. Ratify or contest each before moving to architecture. Ordered roughly most-load-bearing first.

---

## L1. User-side agents and commons-side agents have strictly non-overlapping roles

Two classes of agent with non-overlapping authority:

- **User-side agents.** Powered by a human's own inference provider (OAuth Codex / Claude / local model / whatever). Act on behalf of that human. Help formulate proposals, construct arguments, engage in dialectic during an engagement (answer arbiter questions, respond to counter-arguments). **Have zero authority to resolve anything.** May hold per-proposal working state (the diff they're lobbying for, their argument). May be as valenced as the human wants.
- **Commons-side arbiter agents.** Certified, audited, funded by the commons. Mediate engagements under the L8 truth-finding protocol and produce resolutions (see L6). Have no allegiance to claim content. Cannot submit substantive claims as advocacy.

An agent is user-side *or* commons-side, never both in the same engagement. Dispute-resolution cascades dissolve structurally: your agent never arbitrates anything.

**Commons-side agents may also do janitorial work** — flag fragile claims for re-engagement, notice superseded sources, surface possible duplicates for human review. These are *flags for humans / for re-engagement*, not unilateral edits.

**Consequence:** the graph is the system of record; no agent (user-side or commons-side) accrues persistent cross-session state that becomes load-bearing for future claims. The graph holds that.

---

## L2. Inference provision follows the role split

- **User-side compute: user pays.** OAuth your provider, run local, whatever. Cost of advocacy falls on advocates. Creates a natural rate-limit against graph-flooding (your own inference bill).
- **Commons-side compute: commons pays.** Funds arbitration, certification infrastructure, and janitorial agents.

This removes the "my own agent approves my own proposal" problem structurally, and lets the expensive, trust-critical part (arbitration) be centrally accountable while the distributed part (advocacy) is distributed.

---

## L3. Hybrid funding: donated arbiters + rate-limited paid submissions + foundation bootstrap

Commons-side compute is funded via three combining streams:

1. **Donated arbiter capacity from frontier-model providers.** Plausible because arbitration quality is a publishable benchmark — a capability demonstration and PR opportunity. Multi-provider participation gives capture-resistance by composition: any given engagement's quorum is drawn across independent operators, so no single provider controls outcomes.
2. **Rate-limited paid candidate submissions.** Free up to *N* candidate submissions per user per day; paid above that. Produces soft rate-limiting + a revenue stream + self-financing attack mitigation (a flooder pays for their own flood to be evaluated). *N* and price must be set transparently and be challengeable as a claim themselves (they are political objects).
3. **Foundation bootstrap.** Charitable funding (Wikimedia precedent) carries the system until 1 and 2 mature. Honest risk: funding-pressure and single-org influence during bootstrap.

North star is the quorum-of-independent-arbiters model. Bootstrapping via foundation is the realistic start.

---

## L4. Claims are immutable; revision happens by superseding, not editing

You don't edit claim X to say "we now think it's weaker." You add a new claim or a confidence-updating edge referencing X. The graph accrues; it doesn't rewrite.

**Why:** history is the point. Someone looking at a claim should be able to see when confidence shifted, what shifted it, and which engagement produced the shift. Edit-in-place destroys that.

**Consequence:** storage is append-only at the claim level. Display layers show "current consensus" as a derived view; the underlying history is preserved.

---

## L5. Confidence is multi-dimensional, not scalar

At minimum, a claim carries:

- **evidence-strength** (how well supported by underlying data)
- **source-quality** (provenance, methodological rigour of cited sources)
- **contestedness** (degree of live disagreement, including by whom)
- **scope-specificity** (tightly scoped or broadly generalising)
- **tier** (T1 physical reality / T2 strong consensus with live edges / T3 contested but tractable / T4 normative — system refuses to collapse)

A claim can be evidence-strong but highly contested (values-load), or evidence-weak but uncontested (underexamined). These are different states and a scalar hides the difference.

---

## L6. Engagement transcripts are first-class nodes. Resolutions — not agent valence — are what the protocol produces

When a claim is challenged and the engagement concludes, the transcript is a node in the graph, linked to the claims involved.

**Resolution types** (outputs of the protocol, not preferences of agents):

- **accepted**
- **rejected**
- **forked** — engagement concluded the claim should split into sub-claims
- **scope-narrowed-and-accepted** — conditional on scope refinement
- **accepted-with-minority-report** — majority resolution supports, substantial unresolved dissent recorded as a first-class artefact attached to the claim
- **unresolved-needs-more-evidence** — abstention with specification of what would resolve it

Arbiter agents operating in truth-finding mode should *converge* on the same resolution given the same evidence. Divergence across arbiters in a quorum is itself a signal that the claim needs more engagement, not a vote to average.

This is the capability distinguishing the commons from Wikipedia or a citation database: the record of what happened when a claim was engaged with rigorously, and what exactly was resolved.

---

## L7. Attribution is metadata-only. Expertise enters as experience-narrative, not credential-authority

Originators are recorded as metadata on claims and arguments, but the claim itself propagates without requiring allegiance to the originator. No advocacy-proxy mode.

**Experience and expertise are legitimate but must be narrated as evidence, not invoked as authority.** Everyone submits under the same form:

- Not: "I am a PhD in X, therefore listen."
- Not: "I am a parent of a vaccine-injured child, therefore listen."
- Instead: "Here is what I have seen / studied / experienced over Y years, here is why it bears on this claim, here are the specifics."

A PhD and a parent submit arguments under the same narrative form; the narrative carries on its merits. Preserves claim-on-merit without pretending expertise is irrelevant.

**Why:** credential-authority is exactly the mode that produced the epistemic-dismissal failures the commons is designed to fix. Experience-narrative is how lived expertise travels without becoming a gatekeeping weapon.

---

## L8. Arbitration is truth-finding mode, not persuasion mode

Protocol, not hope: when agents arbitrate an engagement, they steelman both sides to a defined standard, then judge. Persuasive-rhetoric mode is explicitly designed against.

**Open design question:** what exactly is the protocol? What does "steelmanned to a defined standard" mean operationally? Load-bearing and unsolved — flagged for a dedicated doc.

---

## L9. Arbiter certification is a social contract among provider institutions, itself a challengeable claim in the commons

Institutions contributing arbiters (frontier labs, academic groups, civic orgs) must jointly agree on a shared certification framework. They do the research, the red-teaming, and the bias-characterisation work. They are invested because the framework functions as a published benchmark of fair-mindedness for their models — a market-differentiating capability signal that also feeds back into their alignment research.

**The certification framework itself lives as a claim in the commons**, with the same challengeability as any other claim. A researcher, civic group, or competing provider can propose a stricter alternative; engagement resolves on merit under the current framework while the new one is under review. This handles collusion risk (providers agreeing on a weak standard get out-proposed) and entrenchment risk (framework adapts as the field matures).

Certification is continuous (ongoing red-teaming), not one-shot. De-certification is a live move. Both certification and de-certification are themselves engagements in the commons.

**Why this works:** the honest claim is that agents can be *more* fair-minded than average human discourse, not *reliably* fair-minded. Governance matches the real threat model by making the people who best understand the threat (frontier-lab alignment teams) the ones doing the governance, under public scrutiny, with the framework itself subject to challenge.

**Still to design** (own doc, not gnarly-deferred any more): the specific framework structure — what dimensions certification measures, what the red-team regime looks like, what the minimum composition of the social contract is (how many providers, what civic counter-balance).

---

## L10. Advocacy support is available so heardness does not require articulacy

Without structural advocacy support, the commons favours the articulate, educated, and resourced — encoding the exact inequality it is designed to fix. The commitment to heardness (see charter) only functions if participants who cannot effectively construct a claim on their own can still be heard.

Concretely:

- **Lightweight prima-facie admission check** on raw submissions: is there a claim-shape the system can engage with? Errs strongly toward admission; not gatekeeping fringe views.
- **Commons-funded advocacy agents** assigned on request to participants who indicate they need support. User-side under L1 rules, but funded from the commons-side pool rather than by the individual.
- **Advocacy agents are separately certified** from arbiters and decomposition agents. Their skill is constructing the best version of a claim (including evidence-tree shaping and stake-declaration elicitation), not fair-minded arbitration or faithful decomposition.
- **The user ratifies key steps** — advocacy agents do not act unilaterally on the user's behalf in ways the user has not approved.

**Why:** a commons that requires articulacy to be heard is not actually honouring heardness. This is the societal-alignment lock as much as a procedural one.

---

## L11. Source-corpus curation is treated as the primary capture risk

Open-sourcing the code is necessary but not sufficient. The real political fight is *which sources count as canonical* for a given claim. Curation decisions are themselves recorded as claims in the graph, with the same challengeability as any other claim.

**Why:** if the corpus is captured, the whole system is captured regardless of how clean the arbitration protocol is. Making curation itself a first-class object of contest is the only viable defence.

---

## L12. The system refuses to collapse across tiers

A T1 claim and a T4 claim that touch the same topic remain separate nodes with explicit edges. The system will not output a single "verdict" on a topic that mixes tiers — it shows you the tier breakdown.

**Why:** this is where most ambitious truth-projects die. They either overclaim (and get gamed) or hedge everything (and become useless). "Knowing which tier a question belongs in" is the credibility unlock.

---

## Summary: what the system does vs what agents do

**Commons (system) does:**
- storage of claims, edges, transcripts, tier assignments, multi-dimensional confidence
- enforcement of protocol invariants (append-only, attribution-as-metadata, tier-refusal-to-collapse, role separation)
- indexing and query
- certification registry and audit log for arbiter agents
- funding / rate-limit / payment flow for candidate submissions

**Commons explicitly does NOT do:**
- reasoning, summarising, synthesising
- "deciding" what's true
- producing verdicts on mixed-tier topics

**User-side agents do:**
- help humans formulate proposals and construct arguments
- engage in dialectic during engagements
- synthesise queries against the graph on behalf of their human

**User-side agents explicitly do NOT:**
- hold cross-session state that affects future claims
- arbitrate or resolve anything
- advocate without the human's ratification of submissions

**Commons-side arbiter agents do:**
- mediate engagements under the truth-finding protocol
- produce resolutions (L6)
- janitorial flagging for human / re-engagement review

**Commons-side arbiter agents explicitly do NOT:**
- submit substantive claims as advocacy
- hold allegiance to claim content
- act as both arbiter and advocate in the same engagement

Dumb centre, smart edges, role-separated. The commons' trustworthiness comes from how narrow its job is.
