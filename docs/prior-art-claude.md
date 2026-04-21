# Landscape Scan: Structured-Disagreement, Claim-Graph, and Epistemic-Infrastructure Projects

*Background-agent output (Claude, general-purpose agent with WebSearch / WebFetch). Companion to `prior-art-chatgpt.pdf` (ChatGPT Deep Research output). Both runs used the same brief; differences between them are deliberate triangulation material for the white paper.*

A disciplined post-mortem-oriented read of prior art. Citations embedded. Gaps in the record are flagged rather than smoothed over.

---

## Kialo

**What it was designed to do.** Kialo is a branching, tree-structured debate platform: a thesis at the root, each claim decomposed into "pro" and "con" child claims, users voting on the truth-value of individual claims rather than on "sides." Founded by former Palantir engineer Errikos Pitsos, launched publicly in 2017 and the Kialo Edu arm in 2019. The stated aim is "rational debate" free of rhetoric.

**Who actually used it.** Kialo-Edu reports >1M users, 400k+ discussions, 49 languages, 150 countries (self-reported, no independent audit). The general-public Kialo.com site has much thinner active usage; virtually all sustained activity has migrated to the education product, which has clear use-cases (assigning argument-mapping as coursework) and institutional buyers. Treat the "1M" figure as a registration number, not an engagement number.

**What worked that's transferable.** Structured claim decomposition does produce durable artefacts when there is a captive audience (students graded on participation). Separating the claim-node from the claim's support allows the same evidence to be reused across debates. The pro/con-as-child-of-claim pattern is cleaner than Reddit-style threading for auditing what actually has been said.

**What failed, concretely.** (a) Moderator capture. The most cited academic study, Gordon et al.'s ten-month participant observation, documents that moderators are not neutral — they take positions, gatekeep 'Writer' permissions, and conflicts between moderators drive attrition. (b) Binary trap. Users can only rate claim-veracity or push pro/con; the platform has no native way to propose conditional, scope-narrowed, or middle-ground claims. Users who hold a "yes under condition X" position are forced into a side. (c) Post-argument inertia. Long trees go dormant; the "winner" is usually whoever arrived first and structured the tree. Late arrivals fight the tree's shape, not each other's claims. (d) Consumer product died; the pivot to education is an acknowledgement that adults won't sustain this voluntarily.

**Governance & funding.** Private VC-backed (funding details thin; Crunchbase lists investors but not amounts). Curation is centralised through Kialo staff and volunteer moderators, not through a formal governance document.

**Post-mortem sources.** No formal post-mortem exists — Kialo is operationally alive. The most substantive outside read is Gordon et al. 2018 (Managing Conflict in Online Debate Communities). The Hacker News and Gregory Kohs threads contain scattered first-hand complaints.

Sources:
- https://en.wikipedia.org/wiki/Kialo
- https://www.researchgate.net/publication/328710574_Managing_Conflict_in_Online_Debate_Communities
- https://news.ycombinator.com/item?id=17486077
- https://www.linkedin.com/pulse/why-kialo-me-gregory-kohs

---

## Arbital

**What it was designed to do.** A hybrid wiki/blog/debate platform from Eliezer Yudkowsky (vision) and Alexei Andreev (engineering). The pitch evolved through three phases: (1) better-than-Wikipedia explanations with personalised learning paths built from requisites; (2) claims-based debate where argument structure is first-class; (3) "Tumblr for mathematicians" — a social network for technical blogging. Intended to solve the problem Wikipedia doesn't: authored, sequenced, probabilistic argument.

**Who actually used it.** Never more than 50–200 readers/day (most redirected from Yudkowsky's old "Intuitive Guide to Bayes"). ~12 regular writers producing "a few pages a week" at peak. MIRI staff adopted it only belatedly. The 2016 $300k pre-seed was the high-water mark of external confidence.

**What worked that's transferable.** The requisite-graph idea — that an explanation of X should route readers through the sub-claims they don't yet understand — remains intellectually powerful. The persistent interest in the Arbital content scrape after shutdown (LessWrong mirror + "Eliezer's Lost Alignment Articles") shows the content had durable value; the platform did not.

**What failed, concretely.** This is the most important post-mortem in the space because Alexei wrote it honestly.

1. **Content-acquisition two-sided-market trap.** "Everyone wanted to read intuitive math explanations, but almost nobody would actually spend the time creating them." Direct user interviews flagged this early; it was dismissed.
2. **Product/vision bottleneck.** Yudkowsky held product authority but rarely engaged with day-to-day work; the team was blocked on his input. The spec was "locked inside Eliezer's head."
3. **MVP/perfectionism deadlock.** Alexei wanted rapid user feedback; Yudkowsky insisted users couldn't give useful feedback until the product was "ready." They never got there.
4. **Atypical founder-user.** Building for Yudkowsky's workflow ("a few people in the world write at that scale and complexity") generalises badly.
5. **No reputation/incentive economy.** Unlike Wikipedia or Stack Exchange, Arbital had no karma-like recognition, no credentialing, no payment, nothing that motivates the marginal contributor.
6. **Feature bloat without validation.** Claims-voting, requisite-linking, private domains, lenses — all built, none used. Liron Shapira's independent critique nails this: "the vast majority of the effort went into building Arbital's wiki platform, not writing the content," and the best Arbital article was not significantly better than a few stitched Medium posts.
7. **Founder burnout.** Alexei could not code in 2017 despite believing in the direction — he explicitly attributes this to a latent belief that "people were not actually interested in putting serious effort in improving the state of online debate."

**Governance & funding.** $300k pre-seed from nine investors, effectively backing Yudkowsky's personal credibility; no sustainable revenue; IP transferred to MIRI.

**Post-mortem sources.** Alexei Andreev, "Arbital postmortem" (LessWrong, 2017); Shapira, "Arbital MVP Review" (Bloated MVP); "What's up with Arbital?" (LessWrong).

Sources:
- https://www.lesswrong.com/posts/kAgJJa3HLSZxsuSrf/arbital-postmortem
- https://medium.com/bloated-mvp/arbital-mvp-review-ef5be0fcfe7a
- https://www.lesswrong.com/posts/kqikgu92L7oQFNji4/what-s-up-with-arbital
- https://www.lesswrong.com/posts/mpMWWKzkzWqf57Yap/eliezer-s-lost-alignment-articles-the-arbital-sequence

---

## Pol.is / vTaiwan / g0v

**What it was designed to do.** Pol.is is a real-time consensus-finding tool: participants submit statements; others agree/disagree/pass; PCA-based clustering groups participants into opinion clusters and surfaces "bridge" statements that find unusual cross-cluster agreement. Refusal to allow reply-threads is a deliberate anti-filibuster design. vTaiwan is the Taiwanese government's 2014– deployment as a pre-legislative consultation layer; g0v is the civic-tech community that co-built it; Audrey Tang was the political sponsor in government.

**Who actually used it.** vTaiwan: ~200,000 participants over the lifetime of the platform, across ~26+ consultations. Early wins include the Uber ruling, closed-loop alcohol sales, crypto rules. Large in civic-tech mythology; small compared to Taiwan's 23M population or to Join (Taiwan's other platform, ~5M users). Pol.is itself has been used in Kentucky, Bowling Green, and a handful of other civic deployments, but there is no body of scaled non-Taiwan use.

**What worked that's transferable.** (a) The "no replies" rule really does reduce filibuster/flame behaviour. (b) Bridge-statement surfacing genuinely produces high-consensus artefacts that governments can act on; the Uber consultation produced a concrete regulatory compromise. (c) The tight civic-hacker-to-government feedback loop (g0v → Tang → Executive Yuan) is what made vTaiwan work. Most digital-deliberation projects have no such loop.

**What failed, concretely.** (a) Political fade. vTaiwan effectively stalled after 2019; the Digital Communications Act that would have given its outputs legal weight never completed. The Daily Beast described it as a "flop," which is too strong but captures the trajectory. (b) Binary clustering. Tseng's 2022 ethnography (Algorithmic empowerment) and Hsiao et al. show the 2-cluster output often obscured more nuanced positions in the comments themselves. (c) Facilitator capture. Empirical studies find facilitators had significant control over which statements surfaced and how expert sessions were scoped. (d) Digital divide. Uber-ruling taxi drivers were underrepresented — less comfortable with digital tools — and felt marginalised in a consultation that resolved against their interests. (e) Cold-start dependency on a specific political patron. When Tang left MODA and political priorities shifted, vTaiwan lost institutional attention. This is the deep structural risk for any civic-deliberation tool: it's only as durable as its patron.

**Governance & funding.** Pol.is: originally a for-profit US company, then non-profit Computational Democracy Project, funded by grants (Omidyar-adjacent, civic-tech foundations). vTaiwan: government-facilitated but run by g0v volunteers.

**Post-mortem sources.** Tseng 2022 (Algorithmic empowerment); "vTaiwan was a huge flop" (Daily Beast, 2025 retrospective — strident framing, useful primary quotes); MIT Tech Review 2018 profile (useful for the boom phase). No formal post-mortem by the operators.

Sources:
- https://compdemocracy.org/case-studies/2014-vtaiwan/
- https://www.thedailybeast.com/taiwan-tried-to-digitize-democracy-with-vtaiwan-it-was-a-huge-flop/
- https://www.technologyreview.com/2018/08/21/240284/the-simple-but-ingenious-system-taiwan-uses-to-crowdsource-its-laws/
- https://journals.sagepub.com/doi/10.1177/20539517221123505

---

## Community Notes (ex-Birdwatch)

**What it was designed to do.** Crowdsourced corrections to tweets, but with a "bridging" ranking algorithm: a note becomes publicly visible only if it's rated helpful by contributors whose past rating behaviour places them on opposite sides of a latent political/ideological factor. The bridging idea is genuinely novel — it selects for cross-partisan agreement rather than majority.

**Who actually used it.** Globally active. Orders of magnitude more real participants than any other project on this list. Wojcik et al. (Twitter's 2022 paper) reported tens of thousands of contributors early on; post-acquisition has grown, though attrition is now visible.

**What worked that's transferable.** (a) The bridging algorithm is the only mechanism here that has shown a reproducible causal effect on user behaviour. Chuai et al. (2024, Rochester / ACM CSCW) find exposure to Community Notes reduces reshares of misleading posts by roughly 62% on average. Wojcik's earlier work and a 2024 Illinois study also find positive effects. (b) Latent-space modelling of rater position (rather than self-declared partisan affiliation) lets the algorithm work without ideological labelling.

**What failed, concretely.**

1. **Speed.** Notes arrive hours-to-days after a post; misinformation spreads most in the first hour. Multiple 2024 studies (Allen et al., TechPolicy) find Community Notes does not intervene during peak viral window. Election-relevant notes: CCDH found ~74% of accurate notes dispelling US 2024 election misinformation were never shown.
2. **Coverage collapse.** Share of "helpful" notes fell from 13.1% (March 2024) to 8.2% (May 2025). Six-month author retention: 63% early-2023 → 44% late-2024. Decline under X's ownership, though direction is pre-dating it.
3. **Rater-bias vulnerability.** The most important new result: arXiv 2511.02615 (Nov 2025) shows that under baseline conditions, >40% of genuinely helpful notes stay unpublished; with rater variability, >80% suppression; 12% indiscriminate bad raters cause system collapse; 20% coordinated bad raters achieve targeted asymmetric suppression. In polarised populations, only 5% coordination is enough for severe degradation.
4. **Binary political axis.** Bridging works when the latent factor is left-right. When the real disagreement is expertise-vs-populism (e.g., vaccines), bridging can actively discount expert notes.

**Governance & funding.** Operated entirely by X (private company, single owner). Algorithm is open-sourced; training data is partially released; curation decisions and account eligibility are not transparent. This is a single point of failure: Musk can change the scoring overnight.

**Post-mortem sources.** arXiv 2510.09585 (four-year retrospective), arXiv 2511.02615 (manipulation vulnerability), CCDH 2024 election report, Chuai et al., Wojcik et al. (the Twitter paper).

Sources:
- https://arxiv.org/html/2510.09585v1
- https://arxiv.org/html/2511.02615
- https://counterhate.com/wp-content/uploads/2024/10/CCDH.CommunityNotes.FINAL-30.10.pdf
- https://pmc.ncbi.nlm.nih.gov/articles/PMC12478135/
- https://giesbusiness.illinois.edu/news/2024/11/18/study--community-notes-on-x-could-be-key-to-curbing-misinformation

---

## IBIS-based argument mapping: Compendium, Rationale, Debategraph, Argunet

**What they were designed to do.** Direct descendants of Horst Rittel's Issue-Based Information System (1970): Issues → Positions → Arguments, as a graph notation for wicked problems. Compendium (UK Open University, Conklin et al.) was the flagship research platform. Rationale (Austhink / Reasoninglab, commercial) targeted critical-thinking pedagogy. Debategraph (Baldwin/Price, 2008) was a cloud-based wiki-grammared argument map that had cameo uses by the White House, UK FCO, CNN Amanpour, the Independent. Argunet is a German academic effort.

**Who actually used them.** Rationale has a durable but narrow educational footprint (critical-thinking courses, mostly Australia). Compendium is essentially a research artefact. Debategraph had high-profile demos (climate change, policy debates) but no sustained user base; David Price's ongoing work has shifted elsewhere. None of the IBIS tools ever crossed into popular adoption.

**What worked.** As pedagogy and as a facilitation/consulting artefact in room-with-a-whiteboard settings (Conklin's "dialogue mapping" work), IBIS is well-documented as effective at disciplining face-to-face group deliberation.

**What failed, concretely.** The adoption literature is consistent and blunt. The IBIS Wikipedia article and Shum et al.'s Open University work document:

1. **Notation is intrusive.** Users won't voluntarily translate natural reasoning into Issues/Positions/Arguments. The cost of authoring exceeds the benefit of the structured artefact.
2. **No self-sustaining community.** These tools are facilitator-dependent; without a trained facilitator present, contributions degrade.
3. **Graph-as-output, not graph-as-substrate.** Maps are produced, consulted once, then abandoned. They're not living infrastructure.
4. **Competitive displacement.** Wikis and threaded forums, despite their flaws, won because the cost of contribution is near-zero.

The consensus academic verdict (from Jeff Conklin's own community): "yet another failure of exciting research ideas to overcome the harsh realities of actual day-to-day practice."

**Governance & funding.** Academic grants (Open University, Australian universities), small-business commercial (Rationale, Debategraph). None reached scale; none had controversy over curation because there wasn't enough participation for curation to matter.

**Post-mortem sources.** Conklin's "Dialog Mapping" chapter; Shum et al., "Hypermedia support for argumentation-based rationale"; "Eight to Late" blog series.

Sources:
- https://en.wikipedia.org/wiki/Issue-based_information_system
- http://www.cognexus.org/IBIS-A_Tool_for_All_Reasons.pdf
- https://oro.open.ac.uk/3032/1/HypermediaSupport.pdf
- https://eight2late.com/2009/07/08/the-what-and-whence-of-issue-based-information-systems/

---

## Wikidata

**What it was designed to do.** Wikimedia's structured-data sibling of Wikipedia, launched 2012. Items have properties with values, each statement can attach references and qualifiers. Intended both as the canonical structured source for Wikipedias and as a general public knowledge graph.

**Who actually used it.** This is the one project on the list with large, sustained, organic use. Monthly active editors (5+ edits/month) 7.8k–8.7k in the 2016–2017 reference window; has grown since. Downstream consumption is enormous — Wikipedia infoboxes, Google's Knowledge Graph has drawn on Wikidata, SPARQL endpoint is heavily queried.

**What worked that's transferable.** (a) Explicit provenance metadata. (b) The reference attachment model — every statement can have a citation — is the closest thing to the claim-plus-source primitive the field has built at scale. (c) Language-agnostic items with language-specific labels work.

**What failed, concretely.**

1. **Reference quality.** The Register (Orlowski 2015) reported half of Wikidata statements had no source at all and another 30% cited only "Wikipedia" without article version. More recent (2024) studies say 73% of statements now have *some* provenance metadata, but quality assessment is itself unsolved.
2. **Power-user concentration.** The Müller-Birn et al. study: 0.8% of members are responsible for 80% of contributions; a small group of active editors produces ~95% of manual edits. Newcomer edits are only 11% patrolled.
3. **Ontology drift and property misuse.** Inconsistent property usage, confused type rules, duplicate entities. Data-quality RFCs and a WikiProject exist specifically because this is an ongoing degradation.
4. **Vandalism slips through.** The open model means insufficient counter-vandalism capacity exists.
5. **Bot-sourced unreliability.** Much of the bulk load was done by bots scraping Wikipedia — inheriting all of Wikipedia's error modes plus translation bugs.

**Governance & funding.** Wikimedia Foundation (donations-funded). Governance via RFCs and WikiProjects. Wikimedia governance is the best-documented in this landscape and has held up; but it is *policy* governance, not *curation* governance, and curation decisions are effectively made by whoever is active.

Sources:
- https://www.wikidata.org/wiki/Wikidata:Vandalism
- https://www.theregister.com/2015/12/08/wikidata_special_report
- https://eprints.whiterose.ac.uk/140352/1/evolution-wikidata-editors.pdf
- https://meta.wikimedia.org/wiki/Research:Building_automated_vandalism_detection_tool_for_Wikidata
- https://www.sciencedirect.com/science/article/abs/pii/S1570826821000536

---

## The Underlay (MIT Knowledge Futures Group)

**What it was designed to do.** A distributed, federated graph-data substrate for public knowledge, explicitly conceived (by Danny Hillis, Travis Rich, Joel Gustafson, and collaborators) to do what Wikidata doesn't: allow multiple curators to assert claims without a central ontology, preserve provenance, and let consumers merge/filter the results client-side. The closest thing in the prior art to a federated public knowledge commons.

**Who actually used it.** Essentially no external user base. The project stayed a research prototype.

**What worked.** The conceptual work — provenance-carrying, federated, client-reconcilable graph — is the most intellectually aligned prior art to what Sean is designing. The COVID-19 schema and the underlay.mit.edu technical docs remain worth reading.

**What failed, concretely.** (a) No adoption. (b) Funding and institutional backing collapsed: as of June 2025, Knowledge Futures Group (the Underlay's parent, which also ran PubPub) announced it was pausing its hosted Platform, sunsetting PubPub Legacy by end of 2026, and cutting staff. (c) The Underlay never produced a deployment large enough to test its claims. (d) Tooling did not materialise: as a 2019 note admitted, "many conceptual problems [are] already solved and the software tools now just beginning to be built" — and they largely weren't. This is the cautionary case for "the concept is right but the organisation cannot ship."

**Governance & funding.** MIT Press + MIT Media Lab, grant-funded. When the grant engine slowed, the work stopped.

**Post-mortem sources.** The June 2025 Knowledge Futures update is the closest to a post-mortem (about KFG generally; Underlay-specific post-mortem does not exist in public). This is a gap in the record.

Sources:
- https://www.knowledgefutures.org/updates/2025-06-update/
- https://underlay.mit.edu/
- https://underlay.pubpub.org/pub/short-intro/release/5
- https://notes.knowledgefutures.org/pub/underlay-short-intro/release/1

---

## Metaculus and civic prediction markets

**What it was designed to do.** Metaculus is a forecasting aggregator: users submit probabilistic predictions on resolvable questions; aggregation weights by track record. It's not a claim-graph; it is an *epistemic output* system with calibration feedback. Polymarket, Kalshi, Manifold occupy adjacent commercial space. Tetlock-Mellers' Good Judgment Project is the academic progenitor.

**Who actually used it.** Metaculus has thousands of active forecasters; Pro Forecasters are commissioned by Open Philanthropy / Coefficient Giving and institutional clients (CDC, WHO are cited — institutional relationships but limited independent audit). Polymarket reached substantial election-cycle trade volume; Kalshi is a regulated US exchange.

**What worked that's transferable.** (a) Calibration as a first-class system property: published calibration curves showing 70% forecasts resolve 70% of the time is the empirical validation most other projects on this list lack. (b) Resolution rules as a forcing function for question-quality — only resolvable questions get asked, which disciplines the discourse.

**What failed, concretely.** (a) Question selection is the bottleneck. What gets asked is determined by what's popular or by funders; contested policy questions that can't be cleanly resolved are absent. (b) Herding (Rethink Priorities investigation finds evidence is weak, so downgrade this). (c) Funding alignment. Metaculus's operational backing is effectively from a single philanthropic ecosystem (Good Ventures → Open Phil → Coefficient Giving). This does not imply bias but is a single-funder risk. (d) The resolution requirement excludes exactly the civic-epistemic questions most contested — "does adjuvant-aluminium cause harm?" doesn't have a clean binary resolution. Prediction markets can't replace claim-graphs; they answer a disjoint question.

**Replication markets / SCORE.** DARPA's SCORE program used prediction markets to forecast replication outcomes across social-science claims. Results (Royal Society Open Science 2020; Gordon et al. PNAS 2020): humans hit ~78% accuracy on replication prediction; ML was unreliable. For civic-epistemic work, the key finding is that crowd prediction of *claim durability* works reasonably well when the claim is well-specified and resolution is clean — the same caveat.

Sources:
- https://www.metaculus.com/help/prediction-resources/
- https://www.metaculus.com/faq/
- https://forum.effectivealtruism.org/posts/xF8EWBouJRZpRgFgu/how-does-forecast-quantity-impact-forecast-quality-on-1
- https://royalsocietypublishing.org/doi/10.1098/rsos.200566
- https://pmc.ncbi.nlm.nih.gov/articles/PMC8278038/
- https://www.openphilanthropy.org/grants/metaculus-platform-development/

---

## LiquidFeedback and Liquid Democracy

**What it was designed to do.** LiquidFeedback (2009) is the reference implementation of delegative / liquid democracy: users vote directly on proposals or delegate their vote (per-topic) to trusted others, with transitive delegation. Developed by the Public Software Group for the German Pirate Party.

**Who actually used it.** The German Pirates were the largest real deployment (~10k+ registered participants at peak in 2010–2013). Adopted by Italian, Austrian, Swiss, Brazilian Pirate parties and by Friesland county (Germany) from 2012.

**What worked that's transferable.** (a) Per-topic delegation is the first genuinely novel design in voting mechanism since Arrow — and it is empirically distinct from block-representative voting. (b) The proposal-refinement phase (where competing drafts compete before voting) produced durable artefacts in some Pirate internal decisions.

**What failed, concretely.**

1. **Super-voter emergence.** Kling et al.'s arXiv 1503.07723 study of Pirates LiquidFeedback finds theoretical Shapley/Banzhaf power of top-delegates was extremely high. The authors argue super-voters behaved with restraint (mostly voting with majority) — this is the most cited "reassuring" finding, but it is also explained by the fact that delegations are cast by people who share a world-view, so alignment with majority is tautological within the cluster. Critics (including Blum in openDemocracy) read the same data as evidence of informal oligarchy.
2. **Anonymity/identity collapse.** The Pirates' insistence on anonymous participation made it effectively impossible to verify whether a vote came from an actual member. The developers left the party in 2011 over this.
3. **Low participation floor.** Only a fraction of Pirate members ever used LiquidFeedback at all; the rest either delegated and forgot or never engaged. This is the iron law of online participation (Nielsen's 90-9-1).
4. **Party collapse.** The German Pirate Party itself declined; LiquidFeedback's largest deployment vanished with it. A key warning: tools built for a specific host-organisation die when the host dies.
5. **Didn't survive hostile use.** The game-theoretic vulnerabilities (coalition delegation, vote-farming) were partly addressed in design but never stress-tested at scale.

**Governance & funding.** Public Software Group (non-profit), largely volunteer. Adoption by municipal governments (Friesland) has been slow and narrow.

Sources:
- https://en.wikipedia.org/wiki/LiquidFeedback
- https://arxiv.org/abs/1503.07723
- https://www.opendemocracy.net/en/can-europe-make-it/liquid-de/
- https://liquid-democracy-journal.org/issue/1/The_Liquid_Democracy_Journal-Issue001-02-Five_years_of_Liquid_Democracy_in_Germany.html

---

## Hypothes.is

**What it was designed to do.** W3C-standard web annotation: a universal, open annotation layer so any web page or PDF can be annotated publicly, privately, or in groups. Founded 2011 by Dan Whaley. Aspirationally a "peer review layer for the entire internet."

**Who actually used it.** Usage claims: 5M+ annotations as of March 2019, 215k registered users (self-reported). Institutional adoption in higher education is real but narrow: an analysis of 2021–2025 Canvas LMS data found Hypothesis reaches 0.3% of courses and 0.9% of users. The general-web ambition has not materialised; the actual product is a classroom-annotation tool.

**What worked that's transferable.** (a) The anchor model (text-quote, text-position, range selectors) survived and became a web standard. (b) Pedagogical deployment with captive classes produces durable annotation artefacts — same pattern as Kialo Edu.

**What failed, concretely.** (a) General-web adoption failed because publishers object and because voluntary annotation of arbitrary pages has no demand side. (b) Brigading / drive-by hostility was a recurring problem on news articles; Hypothes.is has not been hit as hard as News Genius (which had a more acute public episode after annotating a blogger in 2016), but the underlying vulnerability is the same. (c) Sustainability: the nonprofit's institutional footprint is modest; dependency on education-LMS contracts has shaped the product away from the civic-web ambition.

Sources:
- https://en.wikipedia.org/wiki/Hypothes.is
- https://www.nature.com/articles/d41586-019-01427-9
- https://oit.colorado.edu/services/consulting-professional-services/academic-technology-initiatives-team/needs-assessments/social-annotation-tools
- https://slate.com/human-interest/2016/03/news-genius-wants-to-annotate-the-entire-web-at-what-cost.html
- https://glog.glennf.com/blog/2016/3/25/citation-appropriation-and-fair-use

---

## Cyc and ConceptNet (cautionary prior art)

**What they were designed to do.** Cyc (Douglas Lenat, 1984–, Cycorp) is the canonical attempt to hand-code common-sense knowledge in formal first-order logic (CycL). ConceptNet (MIT Media Lab, Singh et al. 2002–) is a crowdsourced, natural-language-assertion graph, less formal and more statistical. Both are "prior art for structured knowledge infrastructure at scale."

**Who actually used it.** Cyc: mostly Cycorp and a narrow ring of government/defence contractors. Estimated >$120M cumulative development cost, >30 years. ConceptNet: widely embedded in NLP pipelines (used in word-embedding augmentation, commonsense benchmarks), public dataset.

**What failed, concretely.** Cyc's canonical failure modes:

1. **Brittleness.** CycL demanded logical consistency; any new fact had to be reconciled with everything else.
2. **Manual labour infinite.** As Pedro Domingos wrote (The Master Algorithm): the unending data requirement means no viable result. 30 years of knowledge engineering, no general-use deployment.
3. **Closed and not competitive with ML.** By the 2010s, statistical NLP had overtaken symbolic commonsense on virtually every benchmark Cyc targeted.

ConceptNet did better by being much looser, but "looser" also meant its claims were not composable for reasoning.

**The lesson for a claim-graph project** is specific and hard: any system that requires claims to be logically reconciled across the graph will pay exponential labour costs as it scales. Any system that doesn't will have degraded, non-composable claims. Most ambitious knowledge-representation efforts — Cyc, OpenCyc, semantic-web Linked Open Data cloud, Freebase (absorbed into Wikidata and stagnated), BabelNet — have either shrunk or been absorbed. The semantic-web agenda of the 2000s is a near-complete cautionary tale: the vision was right about the architecture, wrong about human willingness to annotate.

Sources:
- https://en.wikipedia.org/wiki/Cyc
- https://github.com/commonsense/conceptnet5/wiki/FAQ
- https://conceptnet.io/
- https://arxiv.org/pdf/2003.00719

---

## Ground News, NewsGuard, Our.News

**What they were designed to do.** Source-level credibility / bias overlays for journalism. NewsGuard (Crovitz / Brill, 2018–): green/red "nutrition labels" for news outlets, done by human analysts, monetised via browser-extension and institutional licensing (health orgs, internet brands). Ground News (Harleen Kaur, 2018–): aggregates coverage of a story across outlets and displays bias-label distribution, depending on AllSides / Ad Fontes / MBFC for labels. Our.News / Newstrition: similar "nutrition label" concept, community-plus-automated ratings.

**Who actually used it.** NewsGuard is the most commercially successful — became cash-flow positive by 2022 per CNN Business; licensed by Microsoft, BT, health agencies. Ground News is consumer-facing via app, with a paying-subscriber base of unknown size. Our.News is the smallest and least visible.

**What failed, concretely.**

1. **Political-bias counter-accusations.** NewsGuard faced congressional probe (House Oversight, 2024) and sustained conservative-media pushback. Whether the criticism is fair or not, the *pattern* is structural: any centralised credibility rater will be accused of bias by whichever tribe it downrates more.
2. **Opaque methodology.** CJR criticised Ground News's dependency on secondary labelers with paywalled factuality ratings.
3. **Asymmetric source distribution.** At least one independent analysis found Ground News tagged substantially more low-factuality sources on the right than the left, raising the "the bias rater is itself biased" concern.
4. **Conflict-of-interest risk.** NewsGuard's funders include health-industry clients with views on what counts as reliable health journalism. This is not corruption but it is a structural incentive conflict.

**The cross-cutting lesson.** Source-level credibility is the *wrong* unit: claims vary in quality within outlets. A NYT climate piece and a NYT dieting piece are not equally well-sourced. The Ground-News / NewsGuard model inherits whatever bias its rater has and can never handle the within-outlet variance, which is where much civic-epistemic disagreement lives.

Sources:
- https://en.wikipedia.org/wiki/NewsGuard
- https://en.wikipedia.org/wiki/Ground_News
- https://en.wikipedia.org/wiki/Our.News
- https://sjodle.com/posts/2024/01/ground/
- https://www.cnn.com/2022/01/16/media/newsguard-startup-profit-expands

---

## Adversarial collaboration, replication markets, metascience

**What it was designed to do.** Adversarial collaboration (Kahneman, refined by Mellers / Tetlock / Clark): two scientists with opposing hypotheses pre-register a joint experiment whose outcome will discriminate. The Adversarial Collaboration Project (Penn, Clark + Tetlock) operationalises this. Replication Markets / SCORE: crowd forecasting of replication. Various metascience orgs (Center for Open Science, Replication Markets) are adjacent.

**What worked that's transferable.** (a) Adversarial collaboration genuinely produces higher-quality debates and is the most structurally honest procedure in the landscape. Clark et al. 2024 report from 13 projects: conflicts were minor, upfront cost was high, outputs were better. (b) The design pattern — disputants pre-commit to what evidence would settle the dispute — is exactly the operational primitive a claim-graph needs.

**What failed.** It doesn't scale. It requires expert facilitators, trust, and mutual stake. It solves the small-N elite-scientific-dispute case; it does not solve civic epistemics with motivated laypeople and bad-faith actors.

Sources:
- https://web.sas.upenn.edu/adcollabproject/publications/
- https://link.springer.com/article/10.1007/s11186-025-09634-2
- https://www.edge.org/adversarial-collaboration-daniel-kahneman
- https://royalsocietypublishing.org/doi/10.1098/rsos.200566
- https://pmc.ncbi.nlm.nih.gov/articles/PMC8278038/

---

# Cross-cutting synthesis, by failure pattern

The request was for failure patterns, not project summaries, so this synthesis is organised that way. These patterns recur across projects independently enough to be treated as structural, not incidental.

## 1. The two-sided-market content-acquisition trap

This is the single most common killer. Arbital is the purest case: Yudkowsky's thesis was that good explanations exist, if only the right tool were built. The user-research evidence was unambiguous — everyone wanted to read, almost no one wanted to write — and it was ignored for two years. Kialo Edu survived only by locating its writing-side in a *captive* population (students graded on argument maps). Hypothes.is did the same. The Underlay never got past architecture because it never solved the writing side. Compendium, Rationale, Debategraph — same.

The pattern: **claim-graph production is not a natural user behaviour**. Writing a well-structured claim is harder than writing a tweet and rarely more rewarded. Any system that presumes organic supply will fail. The systems that worked — Wikipedia, Wikidata, Community Notes — worked because (a) supply is concentrated in a small power-user tier who are intrinsically motivated by a mission-identity, and (b) the system makes their labour visible and consequential at scale. *"Power-users are essential" and "power-user capture is a pathology" are the same observation seen from different angles.* Any design that fails to explicitly plan for this ends up pretending there is no concentration and being eaten by whatever concentration does emerge.

Implication for the project being designed: LLM-maintained mitigates this. If decomposition and arbitration are machine-performed, the marginal cost of a well-structured claim can drop by orders of magnitude. This is the single largest structural advantage over every prior-art project on this list. But LLMs introduce a new failure mode — closed epistemic loop — discussed below.

## 2. Power-user concentration and capture

The empirical record is brutal:
- Wikidata: 0.8% of members produce 80% of contributions; ~95% of manual edits from a small active group.
- LiquidFeedback: super-voters' theoretical Shapley-Banzhaf power was very high; Kling et al.'s "they vote with the majority so it's fine" argument is a weak defence because the cluster of delegators was pre-aligned with them.
- Kialo: moderators take positions; moderator conflict drives attrition.
- Community Notes: 5–20% coordinated bad-faith raters can suppress targeted helpful notes; in polarised populations, 5% suffices.

**No structured-knowledge system has ever avoided power-user concentration.** The design question is not whether to allow it but how to make it legible and contestable. Wikidata at least tracks edit counts openly; LiquidFeedback makes delegations visible. Kialo does not. A claim-graph project has to assume that if it succeeds, 1% of users will produce >80% of structure, and must design the arbitration layer around this — with particular attention to whether "arbiter quorum" is recruited from the same power-user pool.

## 3. Funding-source aligns with curation

This pattern is subtler than direct corruption.
- Metaculus: single-philanthropic-ecosystem backing (Good Ventures → Open Phil) shapes which questions get prioritised as "important" by the platform.
- NewsGuard: health-industry clients want reliable-health-journalism ratings; the analysts know who pays.
- vTaiwan: survived as long as Audrey Tang was in government; stalled after political priorities shifted.
- The Underlay: died when MIT Press / Media Lab grant engine slowed.
- Arbital: VCs backed Yudkowsky-the-person, not the product, so no accountability mechanism could ever kick in.

**The rule:** curation decisions drift toward whatever the funder sees. A project claiming civic-epistemic status has to have either diversified funding (hard) or explicit structural firewalls between funder and curation (harder). Wikidata's Wikimedia Foundation is the one example in the landscape where this has held up, and only because donations are broadly distributed.

## 4. Governance collapse when the political patron leaves

vTaiwan without Tang. LiquidFeedback without the Pirate Party. Debategraph without the White House cameo. The Underlay without KFG funding. None of these platforms had institutional governance robust enough to outlive their champion.

Claim-graph-as-bedrock-infrastructure must be designed to survive the loss of any single sponsor. The Wikimedia model (community-governed, donations-funded, globally distributed) is the only demonstrated exemplar and is hard to replicate — it took a specific mid-2000s moment.

## 5. Filibuster, DoS, and coordinated bad-faith attacks

Pol.is's "no replies" rule is a rare successful design response. Most other systems were not designed for adversarial use and broke under it:

- Community Notes is provably vulnerable at 5–20% coordinated bad raters (arXiv 2511.02615, Nov 2025). This is a quantitative bound.
- Wikidata's counter-vandalism project explicitly reports insufficient patroller capacity.
- Hypothes.is lacks strong public-web controls; News Genius's 2016 harassment episode is the analogous case.
- Kialo's moderator-gatekeeping is itself a DoS vector (unfriendly mods stall debates).

**Any civic-scale claim-graph must assume at least 10–20% bad-faith coordinated raters will arrive within weeks of public launch and design around it.** The LLM-arbitration design being proposed potentially helps, because the arbiter doesn't need rater consensus to reach a resolution type — but it also introduces a new attack surface: prompt-injection, adversarial decomposition, adversarial rhetoric designed to confuse the decomposer.

## 6. Engagement-metric creep / product-market-fit distortion

Kialo became Kialo Edu because the adult debate market wouldn't pay; the product shape shifted from "rational public deliberation" to "classroom argument assignment" under commercial pressure. Hypothes.is made the same pivot. Metaculus's pro-forecaster arm is commercial forecasting, which is a different product from its community one. This is the "civic infrastructure project slowly becomes a B2B education or consulting product" pattern.

The way this happens is that consumer engagement is always smaller than forecast, so revenue has to come from institutions, and institutional customers have different requirements from the original civic mission. The pressure to optimise for the paying customer — and to report their numbers — reshapes the product. *Any claim-graph project needs to decide up front whether it can survive without institutional revenue. If not, assume the institutional buyer will shape curation within five years.*

## 7. Cold-start dynamics

Pol.is works only when there are enough participants to cluster. Community Notes only shows notes with cross-partisan agreement, so the first few hundred notes languish. Metaculus questions with fewer than ~30 forecasters are noisy. IBIS argument maps are unreadable with fewer than a dozen structured contributors.

This is a general law and cannot be designed around — it can only be survived. The usual tactics: seed with an internal team's content, launch a narrow-domain version where the cold start is shorter, or piggyback on an existing captive audience. Kialo Edu is the canonical piggybacking success (schools). Wikidata was seeded by Wikipedia bot imports — this worked but also inherited all Wikipedia's errors, giving Wikidata its permanent quality-assurance problem.

## 8. The "concept right, organisation wrong" failure

The Underlay, Arbital, Debategraph, and arguably Cyc: projects whose intellectual content was seminal but whose operational teams could not ship or sustain. In all four cases there was a visionary who could not execute operationally, and no institutional structure to compensate. The Underlay's 2025 sunset is the cleanest recent example.

This matters specifically because it predicts the failure mode for a project led by a single-person visionary: the vision will be right and the delivery will be late/partial/abandoned. Arbital is the direct case to study — Alexei's post-mortem is explicit about the cost of letting product authority sit with one person who didn't engage day-to-day. Yudkowsky held the vision; Alexei held the code; no one held the user.

## 9. Knowledge-representation brittleness (the Cyc lesson)

Any system that requires new claims to be logically consistent with the existing graph pays exponential curation cost. Any system that doesn't has a fuzzy graph with degraded composability. Cyc is the 30-year monument to the first choice; Wikidata, ConceptNet, Freebase are the record of the second.

A claim-graph designed for civic infrastructure needs to face this directly: will it enforce logical consistency across claims? If yes — it will need O(n²) integration labour. If no — it can scale, but "claim X is in the graph" will not be a sufficient condition for reasoning over it. The proposed design — treating dissent, scope conditions, and resolution types as first-class — is a deliberate refusal of Cyc's trap and closer to Wikidata's approach with provenance. This is the right choice; the price is that downstream consumers cannot treat the graph as a truth-functional substrate. The refusal-to-produce-verdicts property aligns with this.

## 10. The credential-reintroduction loop

Projects designed to escape elite gatekeeping frequently reintroduce it through the back door. Kialo moderators are de facto gatekeepers. Wikidata's 0.8% power users are a de facto credentialed class. Metaculus Pro Forecasters are explicitly credentialed. Community Notes' "bridging" requires a track record before your ratings count. This is not necessarily wrong — expertise matters — but it is an honesty problem when the public framing is "democratic / crowdsourced / non-hierarchical." Any claim-graph system that aspires to public trust should state its credentialing model up front rather than let it emerge opaquely.

---

# Mechanisms that actually moved belief or produced durable artefacts

A short list, under stricter evidence standards:

1. **Community Notes' bridging algorithm** reduces re-shares by 62% in one 2024 study and shows consistent (though smaller) effects in multiple others. This is the only mechanism in the landscape with multiple independent, causally-designed studies showing behavioural change. The caveat: coverage gaps (~74% of useful notes don't ship in election contexts) and polarisation-sensitivity limit its range.

2. **Metaculus calibration** is the only mechanism with a public, auditable track record of epistemic accuracy. 70% forecasts resolve 70% of the time, at scale. Works only for cleanly resolvable questions, which excludes most civic epistemics.

3. **Pol.is bridge-statement surfacing** in vTaiwan produced concrete regulatory artefacts (Uber ruling). Works when there's a government actor committed to implementing. Narrow conditions.

4. **Wikidata's reference-per-statement model** is the largest-scale claim-plus-provenance system that works. ~73% provenance coverage with known quality issues. The closest thing to durable infrastructure.

5. **Adversarial collaboration (Clark/Tetlock)** produces higher-quality debates. Doesn't scale past elite-small-group.

Every other mechanism in the landscape either has no rigorous efficacy evidence, or has shown no effect.

---

# The critical question: has anyone built what is being proposed?

**Short answer: no. No project combines (a) structured claim-decomposition, (b) LLM-mediated arbitration, and (c) explicit refusal-to-produce-verdicts as a single system.**

Adjacent nearest-prior-art that should be flagged:

- **LLMediator (arXiv 2307.16732)** — GPT-4-assisted online dispute resolution, two-party mediation. Has (b) but not (a) or (c); operates on individual disputes not a persistent graph.
- **Karpathy LLM-wiki pattern and OmegaWiki / llm-wiki / Rowboat** — LLM-maintained personal or team wikis. Has elements of LLM-maintained structure but not structured decomposition of contested claims, no arbitration, no dissent-as-first-class.
- **The Underlay** — federated public knowledge graph with provenance. Has architecture close to (a) but no LLM layer and no arbitration machinery; effectively dormant.
- **Wikidata** — claim-plus-provenance at scale. Has (a) minus the dissent-is-first-class property; no LLM arbitration.
- **Community Notes** — arbitration via bridging algorithm. Has a form of (c) (notes are either shown or not, without a "verdict"), but its unit is the tweet-correction, not a claim-graph.

The fact that nothing combines all three is informative in two directions. First, it is probably genuinely novel. Second, the absence may be because the combination is structurally hard — specifically because (c) fights against users' desire for verdicts, which is why every system in this landscape has eventually produced something that resembles one (a helpful-note, a bridge-statement, a ranking, a credibility score). The design discipline required to hold (c) against user pressure for resolution is the hardest part and should be pressure-tested heavily before publishing.

**Specific item worth investigating before publication that the agent did not fully resolve in this scan:** the Karpathy LLM-wiki pattern has spawned multiple 2025–2026 implementations (OmegaWiki, Rowboat, tonbistudio/llm-wiki). None of these look civic-infrastructure-oriented — they're research-team or personal-knowledge tools. But the trajectory suggests someone may attempt a civic variant in the 2026–27 window. Worth monitoring.

---

# Gaps in the record to flag

1. **No formal post-mortem for Pol.is** from the operators. The Daily Beast piece is strident; Tseng's ethnography is partial. A balanced operator-authored post-mortem of vTaiwan's decline does not exist in public. Meaningful gap.
2. **Underlay-specific post-mortem doesn't exist**, only the KFG-wide June 2025 update. This is the most relevant prior-art project for this design and there is no public account of why its software tooling stalled.
3. **Debategraph's current operational status** is unclear — the site appears to still exist but there is no recent activity verifiable.
4. **Kialo's general-public usage trajectory** (vs Kialo Edu) is not reported by the company. The "1M users" figure is not disaggregated between consumer and education, which is suspicious on its own.
5. **LiquidFeedback post-Pirates** — Friesland and other municipal deployments are mentioned but not rigorously evaluated.
6. **Community Notes vulnerability (arXiv 2511.02615, Nov 2025)** is very recent; its findings have not yet been independently replicated. Treat its specific numbers (12%, 20%, 5%) as provisional.
7. **Our.News appears small and may be effectively inactive.** Current operational scale could not be verified.

These are not reasons to delay publication; they are gaps the white paper should acknowledge where it draws on these projects.

---

# Final unflattering read

The field's record is not encouraging. Of the projects surveyed, exactly three have produced durable, auditable epistemic artefacts at civic scale — Wikidata, Community Notes, and Metaculus — and each does so by sharply restricting what it claims to do. Wikidata doesn't adjudicate contested claims. Community Notes doesn't produce a knowledge graph. Metaculus only handles resolvable questions. The projects that tried to do something closer to "civic epistemic infrastructure for contested claims" — Arbital, Debategraph, the Underlay, Compendium, Kialo's adult consumer product — have uniformly failed, stalled, or pivoted to education. The dominant failure mode is not technical; it is that the supply side of well-structured contested claims does not materialise organically, and when it is forced through curation it reintroduces exactly the credentialing and capture that such systems were built to escape.

The strongest argument for the design proposed here is that LLM-maintained decomposition directly attacks the content-supply problem that has killed nearly every project here. The strongest counter-argument is that LLM-maintained anything creates a new closed-loop failure mode — errors in decomposition become sedimented as structure, and the system's own outputs train the next generation of its decomposers — that no prior art has faced at scale. The refusal-to-produce-verdicts commitment is the right discipline and will be under continuous pressure from users and funders to relax. The governance question — who controls the arbiter quorum, who funds the infrastructure, what holds (c) against institutional pressure to produce verdicts — is the question every project above failed to answer durably, and is probably harder than the technical work.
