# Prior-Art Synthesis and Triangulation

*Synthesis of two independent landscape scans commissioned against the same brief: `prior-art-chatgpt.pdf` (ChatGPT Deep Research) and `prior-art-claude.md` (Claude background agent). This doc is the working commentary on top of both — what we can treat as established, what each run surfaced distinctively, what's in tension, and what it means for the white paper and for our design.*

---

## Executive note

Both runs independently conclude: **no existing project combines (a) structured claim-decomposition, (b) LLM-mediated arbitration, and (c) principled refusal-to-produce-verdicts in a durable civic substrate.** We are not making a false originality claim on that combination.

Both runs also independently conclude that **the stronger risk is not prior-art collision but rediscovering the field's already-realised failure modes under a new technical stack.** This framing should set the tone of the white paper: the novelty is in the combination, the discipline is in engaging head-on with why each prior attempt failed rather than waving past it.

---

## Strong agreement across both runs

These points are load-bearing for the white paper. Treat as established.

1. **Arbital is the canonical post-mortem.** Both runs lean on it hard. The Andreev write-up states the thing most projects avoid saying: the epistemic-labour demand was too high relative to immediate user reward, and no MVP/user-acquisition discipline rescued the project from its founder's perfectionism. Direct relevance: single-visionary projects in this space routinely fail on delivery, not vision.

2. **The two-sided content-acquisition trap is the dominant killer.** Arbital, the Underlay, Compendium, Debategraph, Argunet, and Kialo's consumer product all died (or pivoted to captive audiences) on the supply side. People will read structured claims. They will not author them at the density required, for the rewards offered. LLM-maintained decomposition is specifically a response to this — the single strongest positioning argument we have.

3. **Open systems reintroduce hidden editors.** Kialo → moderators. Pol.is/vTaiwan → g0v facilitators + ministry participation officers. Community Notes → algorithm + eligibility rules + bridging. Wikidata → a 0.8% editor core producing ~95% of manual edits. The design choice is not "hierarchy or no hierarchy" but **explicit vs. covert hierarchy.** Systems that pretend to flatness produce covert authority with no vocabulary for contesting it.

4. **Consensus mechanisms work on narrow, source-checkable, or administratively-tractable disputes. They fail on polarised, identity-charged, or fast-moving claims.** Community Notes: works on obvious corrections, fails on breaking conflict and polarised takes. vTaiwan: worked on digital-regulatory compromises, stalled when topics were more identity-charged. Metaculus: only handles resolvable questions. This is the strongest empirical argument for our refusal-to-produce-verdicts rule — it is not a philosophical flourish; it is the only honest stance outside source-checkable terrain.

5. **Power-user concentration is a default equilibrium, not a corner case.** Assume 1% produces >80% if the system succeeds. Design the arbitration and curation layers assuming this, not around an ideal of participatory flatness.

6. **Institutional buy-in determines whether artefacts are consequential or decorative.** vTaiwan produced legislation only when ministries showed up. Without a theory of downstream uptake — by journalists, researchers, educators, litigants, public agencies — even a well-structured graph produces "beautifully structured irrelevance" (ChatGPT's phrase).

7. **Funding and governance realign curation power.** Neither run could find a single prior-art project where "neutral public infrastructure dependent on a single sponsor" survived the sponsor's departure or pivot. The Underlay / KFG is the most recent and closest example.

8. **The Underlay is the closest conceptual antecedent and the clearest warning.** Strong substrate idea, provenance-aware, federated, institution-neutral. No durable user base. Being sunset in 2025. Both runs flag this as the project most like us that died, and the absence of a public post-mortem is itself a gap.

9. **Wikimedia's model scales because it bans original adjudication.** A claim-graph that preserves first-class dissent, decision transcripts, and live negotiation is leaving the most stable part of that design space. We need to be honest about the governance overhead this generates.

10. **Adversarial collaboration produces durable artefacts but doesn't scale.** Useful as a design constraint (pre-commitment protocols, shared operational definitions) rather than a reusable platform model.

---

## What each run surfaced distinctively

### Claude run — distinctive contributions

- **Closed-loop failure mode explicitly named.** LLM-maintained decomposition risks its own outputs training the next generation of decomposers — errors sediment as structure. No prior art faces this at scale. This is a real design problem our protocol doc does not yet address.
- **Quantitative vulnerability bounds for Community Notes.** arXiv 2511.02615 (Nov 2025): 12% indiscriminate bad raters → collapse; 20% coordinated → targeted asymmetric suppression; 5% sufficient in polarised populations. Usable design numbers for our engagement-protocol defences.
- **Wikidata power-user concentration** quantified (Müller-Birn et al.): 0.8% → 80%.
- **LiquidFeedback super-voter study** (arXiv 1503.07723): empirical Shapley/Banzhaf power concentration, with the "they vote with majority so it's fine" rebuttal flagged as weak because alignment is tautological within pre-aligned clusters.
- **Karpathy LLM-wiki trajectory flagged as the near-term convergence risk.** OmegaWiki / Rowboat / tonbistudio/llm-wiki are research/personal tools now, but the trajectory points to civic variants in the 2026-27 window. Has implications for publication timing.
- **Ten cross-cutting failure patterns**, organised by pattern rather than project — useful scaffolding for the white paper's "why prior attempts failed" section.

### ChatGPT run — distinctive contributions

- **The 2025 Community Notes AI Note Writer API + 2026 field evaluation.** This is the single most important finding ChatGPT surfaced that Claude's run treated only briefly. LLM-written notes performing at least as well as human-written under the platform's own rating process is the closest live empirical test of "LLM-mediated arbitration can work at scale." It directly strengthens our thesis and should be foregrounded in the paper. *(We should verify the 2026 citation before publication — this may be a preprint.)*
- **vTaiwan × OpenAI democratic-inputs (2023)** as the closest civic analogue: Pol.is-style statement decomposition + initial LLM analysis + explicit split of strong-consensus items from contentious ones. Much closer to our design than the Pol.is-alone framing we'd been using. We should engage with this specifically rather than just citing Pol.is.
- **Hybrid human-AI argument-map research (arXiv 2604.02592, 2024)** — the closest representational precursor. Prototype-stage but directly relevant.
- **Jason Hsu's 2023 statement** that vTaiwan hasn't been used for major decisions since 2018, and that legislators didn't take outputs seriously because they were non-binding. Specific, attributable, load-bearing.
- **Argunet → Argdown migration (2018)** as an explicit attempt to simplify the representational grammar. Evidence that the IBIS family itself knew its formalism was the barrier.
- **NewsGuard FTC lawsuit** — concrete evidence that credibility-infrastructure becomes a regulatory and political battleground fast. Foreshadows what our system will face if it succeeds.
- **Orphaned annotations** in Hypothes.is as a specific technical frailty of mutable-referent annotation systems. Has implications for our provenance model — if claims reference sources, what happens when sources mutate?
- **Constructive design insight: "pre-registered contest protocols."** The observation that the most valuable claim-graph objects may not be verdicts but *pre-registered statements of what evidence would move which side, what would count as decisive, and what remains underdetermined.* This is a sharp reading of what adversarial collaboration actually contributes, and it aligns with and strengthens our "outcomes-under-rigorous-engagement" commitment. **This should become a first-class concept in the white paper.**
- **The sturdier promise framing.** "A white paper for this project should probably not promise 'fixing discourse' or 'moving beliefs' in the abstract. The sturdier proposition is that the system can produce indexed, challengeable, source-linked, contest-preserving objects that are more reusable than threads and less falsely settled than encyclopaedic prose." This is a better articulation of our success claim than what's currently in the charter.

---

## Tensions and their resolution

- **Community Notes effect-size disagreement.** ChatGPT cites ~15.3% overall reshare reduction; Claude cites ~62% (Chuai et al.) for reshares of misleading posts *when notes are shown*. These are different measurements. The 62% is conditional on note-display; the 15.3% is marginal across all posts, reflecting the coverage gap (most helpful notes don't display fast enough). Cite both — they jointly characterise the mechanism.

- **Kialo scale.** ChatGPT treats "2M+ contributions / 18k debates" at face value; Claude reads the "1M Kialo Edu users" figure more sceptically as registration vs. engagement. Both are right. Use ChatGPT's primary figures but Claude's framing that the durable product is education, not ambient civic participation.

- **Hypothes.is scale.** ChatGPT: 300+ institutions, 3M+ annotators, 95M+ annotations, 120k+ courses. Claude: 0.3% of Canvas courses, 0.9% of users. Not contradictory — different slices. The first is absolute; the second is penetration of the LMS market. Use both.

- **Community Notes framing.** ChatGPT foregrounds the 2025 AI Note Writer as the closest operational hybrid to our design. Claude notes it but doesn't foreground. **ChatGPT is right.** This is the most important single empirical precedent for our thesis and should be lifted forward.

---

## Implications for the white paper

### What to foreground

1. **The LLM-decomposition answer to the supply-side problem** is our core positioning claim. Every prior attempt died or pivoted on content acquisition. We're the first design that credibly attacks it.

2. **The novelty claim** (decomposition + LLM arbitration + refusal-to-produce-verdicts as a combined substrate) is defensible but needs to be bounded: acknowledge Community Notes' AI Note Writers as the closest operational hybrid, vTaiwan-OpenAI as the closest civic precedent, arXiv 2604.02592 as the closest representational precursor. Claim the combination, not any one ingredient.

3. **Refusal-to-produce-verdicts, positively framed.** Every system in the landscape that tried to produce verdicts on contested claims either failed or became coarser (source-level ratings instead of claim-level). The refusal is not philosophical modesty; it is the empirical finding that verdict production *at this problem's contested edge* does not scale.

4. **Pre-registered contest protocols as first-class artefacts.** Adopt ChatGPT's formulation — "what would move which side, what would count as decisive, what remains underdetermined" — as an explicit feature of the engagement protocol. This sharpens our "outcomes-under-rigorous-engagement" commitment into something operational.

### What to engage with directly (not skirt)

- **The Underlay** — closest conceptual antecedent, recently dead. Paper should say why we think we survive where it didn't. Honest answer: LLM-maintained decomposition (which it didn't have) + a governance model we haven't fully specified yet.
- **Arbital** — paper should demonstrate we understand the post-mortem, particularly the content-acquisition trap and the founder-perfectionism deadlock.
- **vTaiwan × OpenAI** — closest civic precedent; engage with what they did and where our design diverges.
- **Community Notes vulnerability results** — cite the Nov 2025 thresholds as the quantitative benchmark we design against.
- **Wikimedia's "no original adjudication" rule** — acknowledge we are deliberately taking on the harder design space it refused.

### What to promise (and not promise)

- **Promise:** indexed, challengeable, source-linked, contest-preserving objects. Durable artefacts that compound rather than being re-argued from zero. Structural heardness. Legible dissent.
- **Don't promise:** fixing discourse, moving beliefs, resolving contested questions, replacing any existing institution.

---

## Implications for our own design (things to tighten)

### Open issues the research surfaced that our current docs don't address

1. **The closed-loop LLM-training failure mode** (Claude run). Our protocol doc has no defence against decomposition errors sedimenting into structure, and the system's own outputs training the next generation of decomposers. Candidate defences: (i) human-auditable decomposition with explicit versioning; (ii) challenge-decomposition as a first-class challenge type (already in `candidate-lifecycle.md` — verify it covers this); (iii) arbiter-composition diversity including models not trained on the commons' own outputs.

2. **Mutable-referent / orphaned-source problem** (ChatGPT). Our provenance model doesn't yet specify what happens when a cited source mutates. Wikimedia's solution (cite article versions) should probably be adopted as a baseline.

3. **Pre-registered contest protocols** as first-class artefacts need to be added to the engagement-protocol doc, probably as a specific output type or required field in resolution transcripts.

4. **Community Notes bridging as a mechanism we could incorporate** for certain resolution types. Not as verdict-generator — as a surface for detecting cross-cluster agreement that arbitration should be attentive to.

5. **Timing pressure from the Karpathy LLM-wiki trajectory.** If civic variants appear in the 2026-27 window, our window to establish the design vocabulary publicly is narrower than the "sleep on it" strategic discussion assumed. Not a reason to rush, but a reason to not sit on the white paper.

---

## Gaps the triangulation leaves unresolved

1. **The Underlay post-mortem.** Neither run has one. Danny Hillis / Joel Gustafson / Travis Rich may be reachable via KFG's June 2025 wind-down — direct outreach would be more valuable than more research.

2. **vTaiwan × OpenAI democratic-inputs operational detail.** ChatGPT flagged it; we don't have enough to engage deeply yet. A targeted third pass or direct outreach to the project team (Audrey Tang's circle) would help.

3. **The 2026 Community Notes AI Note Writer field evaluation citation.** ChatGPT references it; the date looks future or preprint. Verify specific citation before using.

4. **Debategraph current operational status.** Both runs flag as unclear. If it's actually still active, it's a near-peer; worth five minutes of direct check.

5. **Our.News / NewsGuard / Ground News recent regulatory / legal trajectory.** ChatGPT flagged the NewsGuard FTC lawsuit; worth pulling thread on how credibility-infrastructure is being politicised, because we will face the same pressure.

---

## Next step

Draft the white paper structure. Proposed outline (to iterate):

1. The problem: why current epistemic infrastructure fails at scale on contested claims.
2. Prior art and realised failure modes — the ten patterns, organised by pattern, naming the projects.
3. The design: charter commitments, twelve locks, two-stage engagement protocol with anti-patterns. At white-paper abstraction, not repo depth.
4. Worked example: adjuvant aluminium, demonstrating what a graph-resident claim with live dissent and scope conditions looks like.
5. Implementation path and governance.
6. Open questions and how to contest them.
7. Call — what commitment is being asked of the reader and of whom.

Primary audience locked: civic/governance. Engineering/OSS secondary.
