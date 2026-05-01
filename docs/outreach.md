# Outreach

Preferred approach for direct outreach to people whose work has shaped the landscape the commons is entering. All outreach deferred until a white paper skeleton exists — a cold email with "we've written this up and would value your read" lands differently from "tell us why your project died" or "what do you think of this idea we haven't fleshed out."

This doc is the log of intended outreach: who, why, what we're asking for, when, and draft notes. Actual conversations get summarised back into the relevant design docs and [prior-art-synthesis.md](prior-art-synthesis.md) as they happen.

---

## Principles

1. **Have something concrete to share.** A written white paper with explicit commitments, locks, and acknowledged open questions is a gift to the reader; a vague pitch is a tax.
2. **Be explicit about what we're asking for.** Read? Critique? Introduction? Adoption? Funding? Different asks require different framings.
3. **Credit prior work specifically, not generically.** "Your post-mortem on X shaped our design of Y" is substantive; "your work has been inspirational" is padding.
4. **Expect a "no" and make it easy to give.** People are busy. A no-reply is not a failure; it is data.
5. **Never imply we are running a competitive or adjacent project to theirs without saying so directly.**
6. **If a conversation produces substantive design input, credit it explicitly in the relevant doc.** The commons is a contributory artefact; attribution is cheap.

---

## Target 1 — The Underlay team

**Who.** Danny Hillis, Joel Gustafson, Travis Rich, and others associated with the Underlay via MIT Knowledge Futures Group (KFG). KFG announced in June 2025 that it was pausing its Platform and winding down PubPub Legacy by end of 2026.

**Why.** The Underlay is the closest conceptual antecedent to the commons: federated provenance-carrying claim-graph intended as public knowledge infrastructure. It recently died operationally. No public post-mortem exists. The gap in the record is large and load-bearing — both prior-art research runs flagged it.

**Purpose of outreach.**
- Understand why the software tooling stalled specifically, versus the conceptual work that was clearly strong.
- Learn which of our design commitments they would have made differently with hindsight.
- Open a relationship that may be valuable in the Inspiral/civic-infrastructure path later.

**Ask.** 30-45 minute conversation, or written response if preferred. Three specific questions:
1. What, in retrospect, killed the tooling effort — the hardest single factor?
2. If you were designing a successor today, which of the Underlay's founding commitments would you keep and which would you drop?
3. Is there a public post-mortem you would have written but haven't, and would you be willing to share the outline informally?

**Timing.** After white paper skeleton exists. The ask lands as "we're doing something in a nearby space and your experience would sharpen it" rather than "tell us why your thing failed."

**Draft notes.** Email should lead with specific acknowledgement of the Underlay's design (federated graph, provenance, institutional neutrality) as having shaped ours, attach or link the white paper, then the three questions above. Keep under 300 words. Signed by Sean.

---

## Target 2 — Audrey Tang's circle / vTaiwan-OpenAI democratic-inputs team

**Who.** Audrey Tang and the g0v / vTaiwan-adjacent civic-tech community in Taiwan; the team that ran the 2023 vTaiwan × OpenAI democratic-inputs work (Pol.is + LLM analysis + explicit consensus/contentious split).

**Why.** The closest live civic analogue to our design combines three of the ingredients we're combining: structured statement decomposition, LLM analysis layer, and explicit separation of consensus items from contested ones. Understanding what worked, what didn't, and how they would describe the gap between their work and ours is essential positioning for the white paper — and potentially for the Inspiral / Taiwan path Sean has flagged.

**Purpose of outreach.**
- Get a positioning read: is our design adjacent to, competitive with, or complementary to what they've built?
- Understand operationally what worked and what didn't in the 2023 democratic-inputs work specifically (versus vTaiwan more broadly, which has public retrospectives).
- Open the relationship that could lead to the Inspiral / Taiwan pathway if the positioning is complementary.

**Ask.** Start with a written read of the white paper — specific-paragraph feedback rather than conversation, because it's a lower-cost ask and because Tang's calendar is famously hard. Offer a conversation as follow-up if they're interested.

**Timing.** After Underlay conversation has happened (or confirmed not-happening), so we can characterise our learning from both. Targeted question for Tang's circle: how do they read our position relative to theirs?

**Draft notes.** Lead with specific acknowledgement of the 2023 democratic-inputs work (not generic "your work on vTaiwan"). Frame as the next iteration on problems Tang's circle has encountered, not as competing or replacement infrastructure — the commons builds on what they learned and credits that explicitly. Two specific commitments to lead with as the distinguishing claims relative to the vTaiwan / Pol.is precedent:

- **L7 (experience-narrative over credential-authority)** addresses the digital-divide critique of vTaiwan, where less digitally-comfortable participants felt marginalised in consultations that resolved against their interests. Common Knowledge's commitment to symmetric advocacy support (L10) and narrative-form argument is the structural answer to that critique.
- **Multi-dimensional L5 confidence + L6 dissent-as-first-class resolution types** address the binary-clustering tendency in Pol.is that obscures nuance in contested topics. Common Knowledge's refusal to collapse contested topics into single positions, and its explicit `accepted-with-minority-report` resolution type, are the structural answers.

The framing is: "we built on what you learned, here is where we landed, where would you push." Lighter ask than positioning-debate, and the more accurate framing. Ask: "is this adjacent, competitive, or complementary from your reading?" Signed by Sean.

---

## Target 3 — Inspiral Foundation contacts

**Who.** Sean's pre-existing connections at Inspiral Foundation.

**Why.** The strategic-launch path Sean has previously flagged. Inspiral's mission and network overlap meaningfully with the civic-epistemic-infrastructure framing of the commons, and they have institutional credibility and reach we would want to borrow for early circulation.

**Purpose of outreach.**
- Read + interest: does this resonate with where they're thinking about going?
- Positioning: where would a commons of this type sit relative to their existing work?
- Potential pathway: do they see a way to circulate this within their network at the right tier of commitment?

**Ask.** Written read of the white paper, then a conversation to discuss positioning and possible pathway. Explicit that no funding is being requested at this stage — the ask is intellectual engagement, not resources.

**Timing.** After Audrey Tang conversation has happened (or been declined), so we can characterise how the civic-infrastructure community is reading the design. Inspiral is the first "decision to circulate" target rather than a research/positioning target.

**Draft notes.** Sean's existing relationships determine the appropriate framing. This doc defers to that. The important thing is to be explicit that the commons is a long-term project being shared early for intellectual engagement, not a fundraising pitch or a seeking-institutional-home pitch.

---

## Not currently planned

Intentionally held back until later, for reasons noted:

- **Frontier model providers (Anthropic, OpenAI, Google DeepMind, Meta AI).** L3 donated-arbiter funding depends on these institutions eventually opting in. Outreach deferred until after civic-community validation, so the proposition arrives with institutional backing rather than as a standalone technical pitch.
- **Academic institutions and epistemic-democracy researchers.** Landemore, Fishkin, Tetlock, Mellers, and their circles are potential allies. Outreach deferred until after Underlay and Tang conversations have happened, so we can position the commons against the existing academic literature rather than re-introducing it from scratch.
- **Journalism and fact-checking organisations.** The commons is adjacent to but not in competition with this space. Outreach deferred until the white paper is public and we have a clearer read on how the civic-infrastructure community positions us.
- **Existing structured-disagreement projects (Kialo, Pol.is/CompDem, Debategraph if still active).** Outreach would be a courtesy rather than a research ask; defer until the paper is public and we can lead with "we've engaged with your work here: [citation]" rather than asking them to educate us.

---

## Log

No outreach initiated yet. Entries will be added as conversations happen, with summaries of what was learned and links to design-doc updates made in response.
