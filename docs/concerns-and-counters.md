# Concerns and counters

Pressure-test scaffolding for the commons. Each entry names a concern raised about the design (by us, by readers, by adversarial reviewers, by the prior-art research surfaced in [prior-art-synthesis.md](prior-art-synthesis.md)), the best argument behind it, the counter the design offers, the residual risk that remains, and the mitigation — with an honest note when the residual is non-zero.

This doc is itself challengeable. New concerns are welcome and should be added as entries. A concern being listed here does not mean it is resolved; several entries will carry non-trivial residuals that the design explicitly accepts as the cost of the commitments it makes.

Format per entry:

- **Concern** — the short statement
- **Argument** — why it bites
- **Counter** — what the design does about it
- **Residual** — what remains unresolved
- **Mitigation** — structural or procedural response to the residual

---

## 1. LLM-decomposition closed-loop failure

**Concern.** If decomposition is LLM-maintained, the system's own outputs become training signal for the next generation of decomposers, and systematic errors in decomposition get sedimented as structure. Over time the commons becomes self-confirming: its own decomposition style trains the models that maintain it, and the errors embedded in that style become invisible to the very agents that would need to detect them.

**Argument.** This is a form of epistemic closed loop that no prior claim-graph project has faced at scale. LLM-wiki prior art (Karpathy pattern, OmegaWiki, Rowboat) is too new and too small for drift to have been observed, and Wikidata's equivalent — humans trained on the Wikipedia corpus then editing Wikidata — has documented quality issues that mirror the concern.

**Counter.**
1. The commons does not train its own LLMs; it calls frontier models. Training signal is external, not internal; the commons is one data source among many.
2. L9 multi-provider quorum composition means any given arbitration draws on different models from different training regimes. Single-model drift is structurally broken.
3. `challenge-decomposition` is a first-class challenge type (see [candidate-lifecycle.md](candidate-lifecycle.md)): any specific decomposition can be contested and forced back to re-decomposition. Errors that sediment can also be excavated.
4. The deepest resolution: **decomposition style itself is subject to the commons' process.** If the style has systematic biases, those biases become first-class claims in the commons, challengeable through the same machinery. The meta-level self-correction is the proper defence.

**Residual.** Non-zero. Blind spots that no one has articulated cannot be challenged. Someone has to notice and name a category-level bias before it can be submitted as a claim. This is the time-lag-plus-articulation problem, and it is a limit of every epistemic system (including scientific communities), not a design failure specific to this one. The commons cannot do better than "make contestation structurally possible at every level, including the meta-level" and accept that unarticulated blind spots persist until someone articulates them.

**Mitigation.**
- L9 certification explicitly requires arbiter-composition diversity including models not over-exposed to the commons' own corpus. (Necessary; passive — degrades over time as more models train on more public data, so cannot be the whole answer.)
- **Active adversarial probing on a specified cadence.** Probes are designed and executed by parties with no exposure to the commons' decomposition corpus, with cadence and independence requirements specified by the L9 framework rather than left as "periodic." Probe results are first-class claims in the commons, contestable through standard machinery. The probe regime is the same one named in L13 (independent framework-drift probes) — one regime, two structural roles.
- **Distributed external probers** — independent researchers, civic-tech contributors, sceptics from adjacent communities — are explicitly part of probe staffing alongside certified institutions. Making the audit surface broadly participable serves the heardness commitment by giving sceptics structural standing.
- Meta-level claims about systematic bias in decomposition are expected to arise and should be handled with the same machinery as any other contested claim — no special carveout.
- **L13 (bootstrap provisionality)** addresses the residual from a different angle: bootstrap-era decomposition style is provisionally treated, with scheduled re-engagement of a sampled fraction of bootstrap-era resolutions when steady state begins. Drift detected by this process is itself signal, raised as first-class claims.

---

## 2. Mutable-referent / orphaned-source problem

**Concern.** Claims cite sources; sources are often web-hosted and mutable; cited pages can change content or vanish, leaving the claim attached to something other than what was cited when the resolution was reached. Hypothes.is surfaced this as "orphaned annotations"; Wikipedia has an ongoing problem with dead citations.

**Argument.** A claim-graph whose provenance can silently erode under the claim is not a durable epistemic substrate. The integrity of the engagement transcript depends on what was cited continuing to mean what it meant at the time of arbitration.

**Counter.**
- Citation model follows the Wikimedia pattern: cite specific versions / timestamps / hashes of sources, not just URLs.
- Commons-side janitorial agents detect source supersession (L-janitorial; see [candidate-lifecycle.md](candidate-lifecycle.md)) and can raise supersession challenges when a cited source has been retracted, materially updated, or disappeared.
- The engagement transcript preserves the arbiter-visible content of cited sources at arbitration time as an immutable part of the record, not as a live link.

**Residual.** Low. Some claims will cite sources that were never archivable (e.g., a verbal statement in a legislative hearing with no transcript). For these, the evidence tree should flag the non-archivable nature at decomposition time rather than silently accept it.

**Mitigation.** Decomposition-stage requirement to flag non-archivable evidence; arbiter treatment of non-archivable evidence is an L9-framework responsibility.

---

## 3. Supply-side collapse (the trap that killed prior art)

**Concern.** Every prior structured-disagreement project (Arbital, Compendium, Debategraph, the Underlay, Kialo's consumer product) failed on the supply side: users would not author well-structured claims at the density required for the system to be useful. A system that requires humans to do heavy representational work in open settings is fighting the historical record.

**Argument.** Arbital's post-mortem is the cleanest statement: "almost nobody was willing to put in the serious effort required to improve online debate, even among a highly self-selected rationalist audience." Kialo pivoted to education because adults would not sustain it voluntarily. Hypothes.is made the same pivot.

**Counter.** LLM-maintained decomposition is a structural response to this failure mode. The user submits claim + argument + sources in natural form; decomposition agents produce the structured artefact. The marginal cost of a well-structured claim drops by orders of magnitude. This is the single largest design advantage over prior art and the strongest positioning claim for the commons.

**Residual.** Non-zero but bounded. Decomposition-quality depends on the frontier-model state-of-the-art. Adversarial submissions designed to confuse decomposition agents are a new attack surface not present in human-only systems. Prompt injection, decomposition-manipulation, and rhetoric-that-survives-stripping are categories of attack the engagement protocol must anticipate.

**Mitigation.**
- `challenge-decomposition` exists specifically to handle decomposition-stage errors (see [candidate-lifecycle.md](candidate-lifecycle.md)).
- Decomposition-stage failures are a named anti-pattern (rhetorical carry-over) arbiters must rule out.
- Adversarial-decomposition resistance is an L9-framework responsibility; domain-specific rubrics will need to harden against domain-specific adversarial patterns.

---

## 4. Funding-source aligns with curation

**Concern.** Every prior "neutral public infrastructure" project that depended on a single sponsor bent toward that sponsor's priorities or collapsed when the sponsor departed: Metaculus (Open Phil), NewsGuard (health-industry clients), vTaiwan (Audrey Tang in government), the Underlay (MIT Press / Media Lab grant engine). Funding is not neutral even when donors are well-intentioned; it shapes which claims get arbitrated, which rubrics get domain-specific variants, and which categories get janitorial attention.

**Argument.** A knowledge commons that claims to be civic infrastructure but depends on a single funder is structurally vulnerable to exactly this pattern. Wikimedia is the one demonstrated counter-example in the landscape, and only because its donation base is globally distributed.

**Counter.**
- L3 hybrid funding model: donated arbiter capacity from multiple provider institutions + rate-limited paid submissions + foundation bootstrap. No single funder pays the full operational cost.
- L11 source-corpus curation is treated as a first-class claim, contestable through the commons' own machinery.
- L9 social-contract framework distributes certification authority across provider institutions, not any single one.

**Residual.** Significant. The commons will be vulnerable to funding-aligned curation until its donation base resembles Wikimedia's — widely distributed, individually small, and institutionally independent. In the bootstrap phase, foundation funding is necessarily concentrated. The question is whether the structural defences (multi-provider quorum, challengeable curation, open protocol) hold long enough for a broader funding base to develop.

**Mitigation.**
- Bootstrap funding sources should be diversified across foundations with demonstrably different priorities, not concentrated.
- The relationship between any single funder and any curation decision should be publicly documented and auditable by the commons' own process.
- This concern is itself a first-class claim and an ongoing audit responsibility.

---

## 5. Power-user capture

**Concern.** Every structured-knowledge system in the prior-art record has developed a power-user tier that produces a disproportionate share of content and exercises disproportionate influence: Wikidata (0.8% → 80%), LiquidFeedback super-voters, Kialo moderators, Pol.is facilitators, Community Notes' contribution eligibility. A commons that denies this will have hidden hierarchy; a commons that plans for it can have legible hierarchy.

**Argument.** Power-user concentration is a default equilibrium, not a corner case. Designing around an imagined flatness produces covert authority.

**Counter.**
- Attribution is metadata-only (L7). Power-users have no structural advantage in claim-weighting; they have participation volume and institutional familiarity, not authority.
- All arbitration is done by certified arbiters, not by users. Power-users cannot become informal arbiters.
- Janitorial work is done by commons-side agents, not by power-users.
- Contribution volume is queryable and public. If a small group is producing most of the structure in a domain, that pattern is visible.

**Residual.** Moderate. Even without structural authority, power-users set norms through volume: the decompositions they submit, the challenges they raise, and the re-engagements they initiate shape what the commons looks like in a given domain. This is a soft influence that cannot be fully neutralised.

**Mitigation.**
- Participation metrics and domain-contribution distributions are exposed by default.
- The concern of power-user norm-setting is itself a first-class claim that can be raised within any domain.
- L9 certification framework includes arbiter-composition diversity across provider institutions, which breaks any single-power-user-circle capture of arbitration.

---

## Entries yet to be written

These concerns surfaced in the prior-art scans or our own conversations and deserve full entries. Listed here so they are not forgotten.

- **Fast-moving crisis response.** Structured engagement is slow by design. Community Notes' election-misinformation gap is the cautionary case. What does the commons do when viral claims need response within hours?
- **Cold-start dynamics.** Every system in the landscape needed a seeding strategy. What is ours?
- **Jurisdictional and legal exposure.** NewsGuard's FTC lawsuit shows that credibility-adjacent infrastructure becomes a legal target quickly. What legal regime does the commons operate under, and what protects contributors?
- **Engagement-metric creep / mission drift to B2B.** Kialo → Kialo Edu, Hypothes.is → classroom annotation. How does the commons stay civic-public under commercial pressure?
- **Refusal-to-produce-verdicts under institutional pressure.** Users, funders, and journalists will want verdicts. Every prior system eventually produced something verdict-shaped. What specifically holds the refusal?
