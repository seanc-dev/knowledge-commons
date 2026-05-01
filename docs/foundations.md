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

## L10. Advocacy support is available so heardness does not require articulacy — symmetrically across submission and challenge

Without structural advocacy support, the commons favours the articulate, educated, and resourced — encoding the exact inequality it is designed to fix. The commitment to heardness (see charter) only functions if participants who cannot effectively construct a claim *or a structured challenge* on their own can still be heard.

Concretely:

- **Lightweight prima-facie admission check** on raw submissions: is there a claim-shape the system can engage with? Errs strongly toward admission; not gatekeeping fringe views.
- **Commons-funded advocacy agents** assigned on request to participants who indicate they need support. User-side under L1 rules, but funded from the commons-side pool rather than by the individual.
- **Symmetry across submission and challenge.** Advocacy support is available on the same terms to participants constructing structured challenges as to participants constructing claims. Without this symmetry, heardness quietly favours proposers (who arrive with claims they want made) over challengers (who arrive with concerns about claims already in the graph). Particularly load-bearing because contest-protocol-grounded challenges (see [candidate-lifecycle.md](candidate-lifecycle.md)) carry automatic prima-facie validity but are most accessible to sophisticated challengers — the inarticulate challenger needs advocacy to access the carveout.
- **Advocacy agents are separately certified** from arbiters and decomposition agents. Their skill is constructing the best version of a claim *or challenge* (including evidence-tree shaping and stake-declaration elicitation), not fair-minded arbitration or faithful decomposition.
- **The user ratifies key steps** — advocacy agents do not act unilaterally on the user's behalf in ways the user has not approved.

**Why:** a commons that requires articulacy to be heard is not actually honouring heardness. Asymmetry between submission-side and challenge-side advocacy would tilt the commons toward the people who already arrive with claims, against the people who arrive with concerns. This is the societal-alignment lock as much as a procedural one.

---

## L11. Source-corpus curation is treated as the primary capture risk

Open-sourcing the code is necessary but not sufficient. The real political fight is *which sources count as canonical* for a given claim. Curation decisions are themselves recorded as claims in the graph, with the same challengeability as any other claim.

**Why:** if the corpus is captured, the whole system is captured regardless of how clean the arbitration protocol is. Making curation itself a first-class object of contest is the only viable defence.

---

## L12. The system refuses to collapse across tiers

A T1 claim and a T4 claim that touch the same topic remain separate nodes with explicit edges. The system will not output a single "verdict" on a topic that mixes tiers — it shows you the tier breakdown.

**Why:** this is where most ambitious truth-projects die. They either overclaim (and get gamed) or hedge everything (and become useless). "Knowing which tier a question belongs in" is the credibility unlock.

---

## L13. Bootstrap is structurally distinguishable and provisionally treated

The bootstrap period is structurally distinguishable from steady state. V1 resolutions, framework decisions, and recruitment choices are treated as provisional during this window, with named mechanisms for excavating their biases that activate as the commons matures. Provisionality is a first-class fact, not an apology.

**Mechanisms** (the lock commits to having mechanisms of this shape; specifics are open for refinement and themselves first-class claims in the commons):

- **Bootstrap-era marker on every arbitration resolved during v1.** A temporal/contextual fact, not a quality flag. Once steady state begins, bootstrap-era resolutions do not get the same re-engagement protection that steady-state resolutions do; the marker is prima-facie grounds for re-engagement at a lower bar. The marker is permanent record of when a resolution was made; it does not degrade quality once steady-state validation has confirmed a resolution holds.
- **Scheduled re-engagement cadence for a sampled fraction of bootstrap-era resolutions, triggered automatically when steady state begins.** Drift detected by this process is itself signal. Sampling strategy (random, stratified by domain/tier/contestedness) is open for design; the commitment to having a sampled re-engagement regime is the lock.
- **Independent framework-drift probes running during bootstrap and continuing after.** Staffed by parties not party to bootstrap arbitration. Probes **audit** L9 (the certification framework); they do not replace it. Findings are first-class claims in the commons. Probe staffing explicitly includes distributed external participants — independent researchers, civic-tech contributors, sceptics from adjacent communities — alongside certified institutions. Making the audit surface broadly participable serves the heardness commitment by giving sceptics structural standing.

**Why this works.** L13 closes a leverage point that exists when bootstrap quality is uncertain: if provisionality and excavation mechanisms are committed structurally, "the v1 framework was shaped by the lead's biases" stops being a capture-relevant attack, because the mechanism for excavating those biases is already running on a schedule. The deeper structural answer to first-bias-becomes-structural is not "trust the lead" but "commit to the excavation regime publicly and run it on time."

**Connects to:** L9 (probes audit certification framework), L14 (excavating bootstrap-era artefacts is paired with exiting bootstrap-era governance), and concerns-and-counters #1 (closed-loop residual is partly what L13 addresses structurally).

---

## L14. Bootstrap governance is publicly committed, peer-reviewed, and time-boxed

The project lead's role in the bootstrap window is structurally distinct from steady-state and evolves through named states on publicly committed conditions. As the lead's contribution shifts from singular arbitration toward creative-judgment, recruitment, and review, the threat surface relocates from "lead's biases enter individual resolutions" to "lead's patterns shape the substrate within which arbitration happens" — a more structurally consequential layer, not less, because framework drift is subtler than arbitration-pattern drift. Bootstrap governance commits to mechanisms that hold the lead accountable through the transition, not on the lead's good faith.

**Three states of lead's role:**

1. **Creative-judgment lead with multi-arbiter v1 reviewed by lead.** Bootstrap entry state. Lead recruits v1 arbiters, contributes creative-judgment to framework decisions, and reviews v1 arbitrations.
2. **Reviewer-without-veto.** Lead's role narrows to non-binding review and continued framework input. Peer reviewers and arbiters can override lead's reviews.
3. **Peer-among-peers.** Lead operates under the same standing as any other framework-contributing peer. Bootstrap window is closed.

**Mechanisms:**

- **Public, committed conditions for state transitions.** Composite: time-bound + commons-state-bound + peer-reviewer assessment. The specifics are open for design; the commitment to publish conditions in advance is the lock.
- **Conditions are not set by lead alone.** Peer reviewers have standing on the timeline, and "still in bootstrap" is itself a contestable claim in the commons. This is the structural check on the lead extending the window indefinitely. The maxim is structural: if the timeline feels comfortable to the lead, it is too long — operationally meaningful only because standing-to-challenge sits with parties other than the lead.
- **Public recruitment criteria for v1 arbiters, published before recruitment begins.** Criteria specifically address epistemic-homogeneity risk: aim for arbiters whose disagreements with the lead are productive, not only whose alignments are. Recruitment criteria are themselves first-class claims, contestable through standard machinery.
- **V1 arbiter identities and recruitment paths publicly documented.**
- **Peer reviewers named publicly as part of the bootstrap commitment.** Drawn from varied backgrounds so disagreements with the lead are substantive, not stylistic. Formal standing to call out pattern drift in lead's framework decisions, recruitment choices, and review behaviour. Peer-review of framework-layer decisions is harder than reviewing arbitrations because framework drift is subtler — the surface is explicitly designed for this.
- **Bidirectional review standing, made easy and low-cost to invoke.** Arbiters can flag lead's reviews as pattern-drift in lead, with formal standing equivalent to lead's standing on their reviews. Bidirectional flagging must be made easy and low-cost to invoke, not nominally available — soft-authority pressure dominates if invocation has friction. The mechanism is designed for invocation, not against it.
- **Bandwidth honestly disclosed.** Lead's available bandwidth shapes what can be held in the bootstrap window; underpromise-and-deliver is structurally safer than overpromise-and-slip. Slippage in civic-bedrock infrastructure leaves vacuums other actors fill. Naming the constraint publicly invites the right kind of help.

**Why this works.** Lead's role is most structurally consequential when its drift is hardest to detect — at the framework, recruitment, and review layers. The mechanisms above match the threat: peer-reviewers with substantive disagreement, bidirectional standing made easy to invoke, recruitment criteria published in advance, transition conditions not set by lead alone. Bootstrap is named as bootstrap, and exited on conditions other people have standing to assert.

**Connects to:** L13 (excavating bootstrap-era artefacts is paired with exiting bootstrap-era governance), L9 (peer reviewers and v1 arbiters draw from a related but not identical pool to L9 certification), L10 (advocacy support extends to peer-reviewers' constructions of pattern-drift challenges if needed).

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
