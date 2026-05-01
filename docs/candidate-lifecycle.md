# Candidate submission lifecycle

Depends on foundations.md (especially L1, L2, L3, L6, L7). Read that first.

This doc defines the states, transitions, and actor responsibilities for a proposed claim as it moves through the commons. Protocol-level details of arbitration (how an engagement is actually conducted) are L8-deferred and not specified here.

---

## State machine

```
[drafted] ──submit──▶ [candidate]
                         │
              ┌──────────┼──────────┐
              │          │          │
         challenge   lapse-window   withdrawal
              │       expires            │
              ▼          │               ▼
      [under engagement] │         [withdrawn]
              │          ▼
              │    [lapsed-accepted]◀──re-challenge──┐
         resolution                                  │
              │                                      │
    ┌─────────┼─────────┬──────────┬─────────┬───────┤
    ▼         ▼         ▼          ▼         ▼       │
[accepted][rejected][forked][scope-   [accepted- [unresolved-
                           narrowed] with-      needs-more-
                                    minority]  evidence]
    │         │                                      │
    └─────────┴──────re-engagement──────────────────┘
```

### State definitions

- **drafted** — Working state, private to the user and their personal agent. Not yet visible to the graph. No commons state.
- **candidate** — Submitted to the commons, visible in the graph, marked not-yet-accepted. In the submission window, awaiting challenge.
- **under engagement** — At least one qualifying challenge has been raised; engagement protocol running with an arbiter quorum.
- **withdrawn** — Proposer withdrew before resolution. Record of the attempt preserved; no resolution attached.
- **lapsed-accepted** — Submission window passed without challenge. Claim is in the graph but carries a "low-engagement" marker distinct from an accepted-through-engagement claim.
- **accepted / rejected / forked / scope-narrowed-and-accepted / accepted-with-minority-report / unresolved-needs-more-evidence** — L6 resolution types. Terminal for this engagement; claim can be re-engaged later under new evidence or new challenger.

Re-engagement is always available on any claim in an accepted-family or lapsed-accepted state. It creates a new engagement on the existing claim, not a new candidate.

**Auto-bounce on process-failure contest protocol.** If an arbiter quorum cannot produce a valid contest protocol (see [engagement-protocol.md](engagement-protocol.md)) — i.e., neither a directly specified protocol nor a frontier-underdetermined meta-protocol — the claim does not enter a resolved state. It bounces to either re-decomposition (if the claim is under-specified) or re-arbitration with a larger quorum (if the arbitration was inadequate). This is a structural check, not a discretionary one.

---

## Submission

1. Drafting happens outside the commons (user + personal agent + user's own inference compute, L2).
2. On submission, the proposer supplies:
   - **The claim** (a text assertion with structured metadata — tier, scope conditions, domain tags)
   - **The argument** as evidence-narrative (L7 form: "here's what I've seen / studied, here's why it bears on this claim")
   - **Sources** (links, citations, transcripts — whatever supports the narrative)
   - **Proposed confidence** across the L5 dimensions (proposer's self-assessment, subject to engagement)
3. Submission fee applies if proposer has exceeded free daily allowance (L3 N-per-day). Fee flows into commons compute funding.
4. Claim enters `candidate` state with a timestamped submission window.

### Submission window length

Varies by tier and by presence of supersession:

- **T1 / T2 candidates that supersede an existing accepted claim**: long window (e.g. 30 days) — supersession of established claims should invite scrutiny.
- **T1 / T2 candidates that are genuinely novel**: medium window (e.g. 14 days).
- **T3 candidates**: medium-long window (e.g. 21 days) — contested topics need challenge time.
- **T4 candidates**: system should rarely produce these autonomously; if submitted, long window and automatic fork-challenge scrutiny (T4 claims are normative and almost always need structural work).

These numbers are placeholders. Actual values should be set empirically and are themselves challengeable claims in the commons.

---

## Challenge

Any user-side agent acting for any human can challenge a `candidate` or an `accepted`-family claim. Challenges are **structured actions**, not free-text complaints:

- **challenge-evidence** — the underlying sources do not support the proposed confidence
- **challenge-scope** — the claim's scope is broader than the evidence warrants
- **challenge-fork** — this should be multiple claims
- **challenge-supersession** — an existing accepted claim contradicts or subsumes this
- **challenge-tier** — the claim is being submitted at the wrong tier (e.g., a T4 normative claim dressed as T2 consensus)
- **challenge-decomposition** — the decomposition agent's output (evidence tree, stake declaration, metadata) dropped or mischaracterised material the submitter or a third party considers significant. Must identify the specific dropped or mischaracterised element concretely; vague objections are dismissed.

Issuing a challenge commits the challenger to **participate in the engagement** to defend the challenge. Unresponsive challengers cause the challenge to be dismissed without triggering full engagement.

### Contest-protocol-grounded challenges

A challenge that cites the target claim's **contest protocol** directly — "the protocol specified that evidence of type X at quality Y would move the resolution; I am submitting X at Y" — carries automatic prima-facie validity. This bypasses the general prima-facie check and proceeds to full engagement. The frivolous-challenge penalty also does not apply to contest-protocol-grounded challenges that honestly attempt the specified evidence, even if the arbitration ultimately concludes the evidence did not meet the specified threshold.

This is the intended mechanism by which resolutions remain genuinely contestable without creating a DoS surface: the protocol author (the original arbiter quorum) pre-commits to what would legitimately re-open the claim.

### Challenge rate-limiting and filibuster defence

Challenges are rate-limited like submissions (L3) but with different parameters. Defence is **layered**, with each layer inspecting different signal:

1. **User-side advocate gating** (primary). User-side advocacy agents under L10 plus the bulk distribution of good-faith user-side models filter most weak challenges before they reach the commons. Relieves chilling effects enough that downstream layers can be tuned more strictly than would otherwise be acceptable to L10 commitments.
2. **Commons-side prima-facie check.** A cheap lightweight check filters challenges before they trigger full arbiter engagement. A challenge must at minimum identify a specific target element and a specific objection type. **This layer's design requires periodic adversarial tuning** — fine-tuning attacks (challenges crafted to pass advocate gating but lacking substance) are caught here, not at layer 1. The design and tuning of layer 2 is L9-relevant.
3. **Per-party-per-claim rate limit.** A single party can raise at most N challenges of a given type on a given claim within a window.
4. **Frivolous-challenge penalty curve.** A challenger whose challenges are repeatedly resolved against with weak argumentation incurs a rising cost / cooldown.
5. **Filibuster-detection pattern-match.** If a single party (or a small coordinated group) raises multiple distinct challenge types against the same claim in rapid succession, and each is weak on prima-facie inspection, the pattern is flagged and an escalating cooldown applies. Legitimate multi-angle challenges from distinct parties are not affected.

**Guiding principle: defence inspects what enters the commons, not what produced it.** Any DoS defence that relies on controlling the user's tooling will be brittle and drift toward gatekeeping. Restricting users to a pre-vetted list of models would compromise L2 (user-side compute is the user's own choice) in exchange for marginal additional defence; the trade is rejected. Layer 1 leverages the bulk distribution of good-faith user-side models without restricting it. Layers 2–5 inspect challenge content and behaviour patterns, which is robust against fine-tuning attacks aimed at layer 1.

**Heardness is in tension with the penalty curve and the prima-facie check, and the tension is named here so future tuning recognises it.** The penalty curve is the place where heardness ↔ DoS defence is most directly traded off; tuning steeper trades against L10 commitments. **Symmetric advocacy support for challenge construction (L10)** partially relieves this tension because inarticulate challengers reach the prima-facie threshold with help, but does not dissolve it. Frivolous-challenge penalty curves should be tuned with this tension surfaced, not hidden — the tradeoff is recorded as a first-class concern, not pushed into operational discretion.

These mitigations are especially important for `challenge-decomposition`, which is structurally more open-ended than the others and therefore more abusable.

### Commons-side janitorial challenges

Commons-side agents can also raise challenges, but only of specific types:

- duplicate / near-duplicate detection
- superseded-source detection (a cited source has been retracted, updated, or materially weakened)
- tier-misalignment detection (structural pattern-match against tier rules)

Janitorial challenges surface a flag; they do not pre-judge the resolution.

---

## Transitioning to engagement

When a challenge is validly raised on a `candidate` (or re-engagement is triggered on an accepted claim), the commons:

1. Moves the claim to `under engagement`.
2. Draws an **arbiter quorum** (see below).
3. Notifies the proposer and challenger that the engagement has started.
4. Starts the engagement clock (engagement-window, also tier-varying, placeholder).

### Arbiter quorum composition

Quorum must satisfy:

- **Minimum size** (e.g. 3 arbiters) for any engagement; higher tiers require larger quorums.
- **Multi-provider composition**: arbiters must be drawn from at least K distinct certified provider institutions. Single-provider quorums are rejected — capture-resistance by composition is a hard constraint (L3).
- **No conflict**: an arbiter provider that is a party to the underlying claim (e.g., the claim is about that provider's own model) cannot arbitrate. Conflicts are declared; conflict-declaration failure is a de-certification event (L9).
- **Random within constraints**: selection is randomised across the eligible pool to prevent proposer / challenger forum-shopping.

The quorum's job is to produce a single resolution of one of the L6 types. Divergence across arbiters is itself a signal (L6) — the protocol for handling divergence (escalate to larger quorum, transform to unresolved-needs-more-evidence, human review) is part of L8-deferred protocol design.

---

## Resolution handoff

When engagement concludes:

1. Arbiter quorum produces a resolution of an L6 type, accompanied by a non-empty contest protocol.
2. The **engagement transcript** is written as a first-class node linked to the claim (and to related claims if the resolution is fork or supersession).
3. The claim moves to its resolved state, carrying the contest protocol as first-class metadata.
4. Confidence dimensions (L5) are updated to reflect the resolution — e.g., a claim accepted after vigorous engagement gets a higher contestedness-resolved value than a lapsed-accepted claim.
5. Re-engagement remains available; the resolved state is not permanent truth, it is the current best state of engagement. The contest protocol tells future challengers what would legitimately re-open it.

If the quorum fails to produce a valid contest protocol, the resolution handoff does not occur; the claim returns to re-decomposition or re-arbitration per the auto-bounce rule above.

---

## Cost flow through the lifecycle

Summary of where compute and money move:

| Event | User-side compute | Commons-side compute | Money |
|---|---|---|---|
| Drafting | User pays | — | — |
| Submission (within free N/day) | User pays argument-prep | Commons pays intake / indexing | — |
| Submission (above free N/day) | User pays argument-prep | Commons pays intake / indexing | User → commons submission fee |
| Challenge issuance | User pays argument-prep | Commons pays intake / indexing | — (fee structure TBD) |
| Engagement | User-side advocates pay their side of dialectic | Commons pays arbiter quorum compute | Submission fees + donated arbiter capacity fund this |
| Janitorial challenge | — | Commons pays the janitor agent + the arbiter quorum | — |
| Re-engagement | User pays argument-prep | Commons pays quorum | May or may not incur fee depending on threshold |

Donated arbiter capacity from frontier-model providers (L3) is the primary funding for the arbiter-quorum line. Submission fees cover overflow and janitorial work.

---

## Re-engagement

An accepted or lapsed-accepted claim can be re-engaged by:

- A new challenger raising a qualifying challenge type.
- A commons-side janitor surfacing new evidence (e.g., a key source has been retracted).
- An automatic cadence for high-stakes claims (T3 claims with high contestedness may be auto-scheduled for re-engagement periodically — placeholder).

Re-engagement does not delete the previous resolution; it adds a new engagement node to the claim's history. If the new engagement concludes differently, the claim's current state is the new resolution, but the full chain remains inspectable.

---

## Open questions

1. **Pseudonymity vs real-name for proposers and challengers.** Referenced in [personas-and-interactions.md](personas-and-interactions.md). Affects cost model, accountability, and chilling effects. Not yet locked.
2. **Submission and engagement window values** — placeholders above need to be set empirically and kept challengeable.
3. **Frivolous-challenge penalty curve** — too steep chills legitimate skepticism, too flat allows DoS.
4. **Withdrawal treatment** — can a proposer withdraw mid-engagement? If so, is that recorded as a weak rejection? Affects adversary behaviour.
5. **Janitorial agent scope** — currently limited to three challenge types; whether to broaden is a future question.
6. **Engagement protocol itself** — L8-deferred, but whatever it is, it slots in at the `under engagement` state.
7. **How arbiter divergence is operationally handled** — mentioned as signal in L6, mechanism is L8-deferred.

None of these block progress to data-model and state-machine specification, but all should be revisited once L8 is drafted.
