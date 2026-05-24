# Consistency Check: Full Project (All Domains)

**Date:** 2026-05-22
**Scope:** all domains (5 domains, 18 lenses, 21 research documents)
**Documents reviewed:** 21 research documents + 5 per-domain consistency-check reports + README/CLAUDE.md
**Issues found:** 12 cross-domain issues
**Critical issues:** 0

## Summary

The project corpus is, taken as a whole, internally consistent at the *factual* level. Where the same statistic appears in multiple domains, the numbers agree. Where the same quote appears in multiple documents, the wording and attribution agree (with one already-flagged exception inside Tradecraft on Lau 2022). The cross-document architecture is genuinely disciplined: documents that cross-reference another lens typically do so by pointer rather than by re-extraction, which is the propagation-control discipline CLAUDE.md prescribes. The five per-domain consistency checks have already disposed of intra-domain issues with a high degree of rigour, and most of what is left is what only becomes visible from the full-corpus vantage. The two most actionable cross-domain findings are (a) the *Nunan 2022 attention-vs-positivity finding* is the single most concentrated piece of empirical evidence in the project — cited verbatim in five documents across three domains (Tradecraft, Practitioner's Craft, Apprenticeship) — and while the numerics are consistent and the cross-references are well-attributed, the project is structurally dependent on a single English police-force study of 105 telephone calls for one of its most rhetorically load-bearing claims; and (b) the *"LLM Wiki" naming disambiguation* — already corrected in `knowledge-front/llm-wiki-thesis` to note that Karpathy's originating 2 April 2026 X post is titled "LLM Knowledge Bases" — has not propagated to the parent `README.md` (which says "personal LLM Wiki"), to four of five Knowledge Front documents, or to two cross-domain references in The Recorder's Posture domain. The other cross-domain candidates flagged in the Phase 1 retrospective brief — the "widespread adoption, weak controlled evidence" pattern (ACH, sales methodologies, Mueller-Oppenheimer, ego-depletion), the affordance-vs-ethics tension, the PARSE mechanism, and Polanyi — all check out clean at the cross-domain level, with the documents owning their domains' caveats and not over-claiming when referenced from outside. The full corpus is ready for Phase 3 (per-document gap / source / fact review); none of the findings below blocks advancement, but several should be folded into Phase 4 synthesis.

---

## Statistic Conflicts

### No cross-domain statistic conflicts detected

Each statistic that appears in more than one domain was checked and matches. The five cases worth flagging by name:

#### Nunan et al. 2022 attention-explains-69%-of-variance / positivity-explains-4%

This is the project's single most cross-cited empirical finding.

- **`tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md`** lines 50–55, 110, 173, 181 — primary attribution; all four numbers (overall r = .69, attention r = .83 / 69% of variance, positivity r = .19 / 4% of variance, coordination r = .21 / 5% of variance) reproduced consistently within the doc.
- **`practitioners-craft/clinicians-interview/2026-05-22-therapeutic-stance-and-motivational-interviewing.md`** line 125, 172, 213 — cross-cites the HUMINT doc with explicit pointer; reproduces "*r* = .69 (*p* < .001) across 105 telephone interactions, with the *attention* sub-component of rapport explaining 69% of yield variance and *positivity/warmth* explaining only 4%" — agrees verbatim.
- **`apprenticeship/learned-extraversion/2026-05-22-trainable-interpersonal-skill.md`** lines 64–66, 121, 151, 181 — cross-cites the HUMINT doc; reproduces the same four numbers with same direction. The cross-reference points to specific line numbers in the source doc.
- **`apprenticeship/energy-management/2026-05-22-scheduling-recovery-and-presence.md`** line 244 — cross-references the finding by pointer without restating numbers.
- **`apprenticeship/performance-ethics/2026-05-22-manufactured-warmth-and-performance-ethics.md`** lines 28, 154, 185 — cross-cites with the pointer; restates "the *attention* component of rapport explains 69% of intelligence yield while *positivity* explains 4%."
- **Numerical consistency:** Identical across all five citing documents.
- **Wording precision:** Per the Apprenticeship per-domain check, performance-ethics line 154 drops "of variance" from one of its restatements ("attention component of rapport explains 69% of intelligence yield"). This is technically wrong — attention explains 69% of the *variance* in yield (R² ≈ .69 from r = .83), not 69% of the yield itself. Three of four occurrences in performance-ethics are precise; one is imprecise. This is flagged in `apprenticeship/consistency-check.md` and noted again here because it is a *cross-domain* propagation surface — the same imprecision could enter the cross-domain synthesis.
- **Stronger source:** The HUMINT doc is the verification-bearing document via direct PMC fetch.
- **Recommended resolution:** At Phase 4 cross-domain synthesis, the canonical form should be "Nunan et al. 2022 found that the *attention* sub-component of rapport explained 69% of the *variance* in intelligence yield, while *positivity/warmth* explained only 4% of variance." The performance-ethics line 154 phrasing should be tightened in Phase 3 source review (already flagged intra-domain).

#### Hülsheger & Schewe 2011 — 95 studies / 494 effect sizes / ρ = .39–.48 surface acting → impaired well-being

- **`apprenticeship/learned-extraversion/2026-05-22-trainable-interpersonal-skill.md`** line 78 — primary citation; effect sizes verbatim.
- **`apprenticeship/performance-ethics/2026-05-22-manufactured-warmth-and-performance-ethics.md`** lines 10, 100 — restates "95 studies and 494 effect sizes" and the ρ = .39–.48 figure.
- **`apprenticeship/energy-management/2026-05-22-scheduling-recovery-and-presence.md`** line 82 — cross-cites with the pointer and restates the ρ = .39–.48 range; explicit cross-reference back to the learned-extraversion doc.
- **Numerical consistency:** Identical. No cross-domain propagation (all three citing docs are within the same domain).
- **No conflict.**

#### Stivers et al. 2009 — 208 ms cross-language mean turn-taking gap

- **`knowledge-front/real-time-retrieval/2026-05-22-latency-and-hybrid-retrieval.md`** Q1 — primary attribution; "cross-language mean response gap of 208 ms" extracted directly from PMC.
- **`knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md`** Q5 — cross-references real-time-retrieval; "Stivers et al.'s ~208 ms cross-language mean conversational gap."
- **Numerical consistency:** Identical figure, identical attribution.
- **No conflict.** Confined to one domain (Knowledge Front).

#### Liu et al. "Lost in the Middle" — ~20-percentage-point U-shape

- **`knowledge-front/real-time-retrieval/2026-05-22-latency-and-hybrid-retrieval.md`** Q4 — owns the specific position-accuracy numbers (75% / 55% / 72% at positions 1, 10, 20).
- **`knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md`** Q5 — references the finding without restating numbers.
- **No conflict.** Within-domain only.

#### Anthropic Contextual Retrieval — 35% / 49% / 67% failure-rate reductions

- **`knowledge-front/real-time-retrieval/...md`** Q2 and Q3 — primary; cites all three figures verbatim from Anthropic vendor blog and flags as vendor content.
- Other documents do not restate the specific percentages.
- **No conflict.** Within-domain only.

---

## Duplicated Quotes

Direct quotes appearing in more than one document, with cross-domain risk weighted by how load-bearing each quote is.

### Karpathy gist — "Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass."

- **Appears in:** `knowledge-front/llm-wiki-thesis/2026-05-22-karpathy-llm-wiki-thesis.md` (Q2 and Q5); `knowledge-front/corpus-curation/2026-05-22-corpus-curation-discipline.md` (Counter-Evidence #2).
- **Attribution consistent:** Yes — both cite the Karpathy `llm-wiki` gist, 4 Apr 2026.
- **Verification status:** Verified directly against the gist URL in the LLM Wiki Thesis doc; corpus-curation references the same gist URL.
- **Cross-domain status:** Confined to Knowledge Front domain.
- **Risk level:** Low.

### Karpathy gist — "A single source might touch 10-15 wiki pages"

- **Appears in:** `knowledge-front/llm-wiki-thesis/...md` (Q2, Counter-Evidence #3); `knowledge-front/corpus-curation/...md` (Q4).
- **Attribution consistent:** Yes — same gist.
- **Cross-domain status:** Knowledge Front only.
- **Risk level:** Low.

### Karpathy gist — "Business/team: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates."

- **Appears in:** `knowledge-front/llm-wiki-thesis/...md` (Q5); `knowledge-front/corpus-curation/...md` (Q4).
- **Cross-domain status:** Knowledge Front only.
- **Risk level:** Low.

### Polanyi 1966 — "we can know more than we can tell"

- **Appears in:**
  - `practitioners-craft/business-analyst/2026-05-22-babok-and-requirements-engineering.md` (Overview and Q4)
  - `practitioners-craft/ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md` (Overview and Q5)
  - `practitioners-craft/clinicians-interview/2026-05-22-therapeutic-stance-and-motivational-interviewing.md` line 16 — references the Polanyi engagement *by pointer* to the BA doc; does NOT re-quote Polanyi.
- **Cross-domain check:** Polanyi is not directly cited in Tradecraft, The Recorder's Posture, The Knowledge Front, or The Apprenticeship documents. He is confined to Practitioner's Craft as the Phase 1 retrospective brief flagged.
- **Attribution consistent:** Yes — both BA and ethnographer docs cite p. 4 of *The Tacit Dimension*, 1966; the practitioners-craft per-domain check has already flagged the BA-doc-says-"1966 Doubleday" / ethnographer-doc-says-"1967 Anchor Books" edition citation as a non-contradiction (both editions are real and the page-4 claim is consistent).
- **Cross-domain status:** Confined to Practitioner's Craft.
- **Risk level:** Low at the cross-domain level. The Phase 1 retrospective concern — that Polanyi might be cited from a third domain with a different page or edition — is unfounded. The intra-domain edition-citation tension is a Phase 4 standardisation item, not a cross-domain issue.

### BABOK v3 §10.31 — "Not suitable for evaluating knowledge-based activities since these are not directly observable"

- **Appears in:** `practitioners-craft/business-analyst/...md` (Q2 and Q4); `practitioners-craft/ethnographer-user-researcher/...md` (Counter-Evidence — attributed back to BA doc with full citation chain).
- **Cross-domain status:** Practitioner's Craft only.
- **Risk level:** Low.

### Nunan 2020 verbatim "without it you're banging your head against a brick wall" / "no rapport, no intelligence"

- **Appears in:** `tradecraft/humint-source-handling/...md` line 44 — primary attribution.
- **Other documents:** Quoted only once; cross-references from clinician, learned-extraversion, performance-ethics use pointer-only.
- **Risk level:** Low; not propagated.

### SCIP Code of Ethics — "To accurately disclose all relevant information, including one's identity and organisation, prior to all interviews"

- **Appears in:** elicitation (line 74); humint-source-handling (line 141); osint-pre-engagement (line 88). The Tradecraft per-domain check already flagged this as a low-medium concentration on the Octopus Intelligence mirror.
- **Cross-domain status:** Confined to Tradecraft; not cited in any other domain.
- **Cross-domain risk:** None.

### Magill et al. 2018 — "more must be happening in the MI therapy room than has been specified in the theoretical model to date"

- **Appears in:** `practitioners-craft/clinicians-interview/...md` (Q1, Counter-Evidence).
- **Cross-domain status:** Single-document direct quote. The Magill 2018 *finding* is cross-referenced in the apprenticeship/performance-ethics document at the *implication* level (technical-vs-relational) but the quote itself is not propagated.
- **Risk level:** Low.

### Lau 2022 — "manipulation is inherent but not inherently unethical"

- **Appears in:** `tradecraft/elicitation/...md` (lines 72, 116) and `tradecraft/humint-source-handling/...md` (line 139).
- **Cross-domain status:** Tradecraft only. The Tradecraft per-domain check (`tradecraft/consistency-check.md`) has already documented this as the highest-priority intra-domain quote-boundary inconsistency (the two docs render the quote with slightly different boundaries; both flag [reported] because the primary is paywalled).
- **Cross-domain risk:** None. Not cited from outside Tradecraft.

### No cross-domain direct-quote duplications detected

The project is clean on the highest-risk pattern (same verbatim quote in 2+ documents across different domains). Every cross-document direct quote is confined to one domain. The cross-domain *references* that exist (clinician → HUMINT; learned-extraversion → HUMINT; energy-management → HUMINT; performance-ethics → HUMINT; ethnographer → BA on Polanyi; clinician → BA on Polanyi; corpus-curation → llm-wiki-thesis) are all *pointer references*, not quote re-extractions, which is the propagation-control discipline the CLAUDE.md methodology explicitly requires.

---

## Contradictions

No outright cross-domain contradictions detected. The following items are legitimate cross-domain *tensions* — different lenses applying different framings to the same underlying phenomenon — and are flagged for the cross-domain synthesis to engage rather than smooth away.

### Cross-domain tension #1 — Affordance pulls toward invisibility (Knowledge Front) vs. Disclosed-recording posture (Recorder's Posture) vs. Manufactured-warmth ethics (Apprenticeship) vs. Look-up stigma migrating to invisible retrieval (Knowledge Front)

This is the load-bearing cross-domain tension the Phase 1 retrospective specifically flagged.

- **`knowledge-front/conversation-surface/...md`** Q3, Counter-Evidence #1-2, Implications #4: live AI surfaces structurally pull toward invisibility-of-effort (the user reads on the fly; the counterparty does not see the lookup); Cluely is the central exhibit; the market design pressure is toward invisibility.
- **`knowledge-front/look-up-stigma/...md`** Q2-Q3, Implications #2: NYC Bar Formal Opinion 2025-6 and California AB 3030 are making *invisible* AI use a professional-ethics violation; the credibility-protective move in 2026 is to keep AI visible and disclosed.
- **`recorders-posture/recording-law/...md`** lines 145-149: the default posture in the recording-law literature is *all-party consent on disclosure* — pay the predictable transparency cost up front to avoid the unpredictable downstream cost. (And critically, the doc explicitly draws the parallel: "This is the same logical move Karpathy's LLM-Wiki posture suggests at the knowledge layer.")
- **`apprenticeship/performance-ethics/...md`** Counter-Evidence #1 (Goffman / Schechner) and Implications #1-2: deep-acting / naturally-felt-emotion is morally tractable; surface acting is not. The *technique* that produces deep acting is "mechanically, attention-outward" — which lines up with the Nunan finding.
- **Same lens / cross-lens / cross-domain:** Cross-domain. Four documents in three different domains.
- **Assessment:** Legitimate productive tension. The four documents are looking at *four different forces* (affordance design pressure / professional-ethics regulatory pressure / recording-law disclosure posture / acting-ethics distinction) all converging on the same operational posture for the senior consultant: *disclosed, attention-driven engagement; no invisible retrieval; transparent recording; deep-acting (attention-outward) rather than surface acting*. No document contradicts another; they reinforce each other from different angles. This is the strongest cross-domain convergence in the corpus.
- **Recommended resolution:** Flag for cross-domain synthesis as the load-bearing convergence. The synthesis pattern is *disclosed-visible-retrieval*: the senior engineer pays the visible-disclosure cost across recording, AI retrieval, and emotional-labour techniques because all four literatures converge on it being the lower-cost long-run posture. No document needs correction; the synthesis writer needs to make the convergence visible.

### Cross-domain tension #2 — Attention as the load-bearing component, not warmth (Tradecraft × Practitioner's Craft × Apprenticeship)

- **Tradecraft (Nunan 2022):** Attention sub-component of rapport explains 69% of intelligence-yield variance; positivity 4%.
- **Practitioner's Craft (Magill et al. 2018):** Inside MI, the *technical* component (selectively reinforcing change talk) explains outcomes; the *relational* component (empathy, MI Spirit) does not as a direct path.
- **Practitioner's Craft (Elliott et al. 2018, Farber et al. 2018, Flückiger et al. 2018):** In *general* psychotherapy, empathy / positive regard / alliance all correlate with outcome at r ≈ .25–.32.
- **Apprenticeship (Hülsheger & Schewe 2011; Üngüren 2025):** Surface acting (visible faking) predicts burnout at ρ = .39–.48; deep acting (attention-outward) does not.
- **Assessment:** A real and productive cross-domain convergence — four different literatures arrive at the same operational claim that *attention-outward cognitive engagement* is the load-bearing mechanism, while *surface warmth* is either weak (Nunan, Magill) or actively harmful (Hülsheger, Üngüren). The clinician doc is explicit about a *tension inside the clinical literature* — the general-psychotherapy alliance/empathy meta-analyses find the relational component is robustly effective, while the Magill MI-specific meta-analysis finds it non-significant when modelled alongside the technical. This tension is correctly surfaced in the clinician doc and the practitioners-craft per-domain check; it does *not* contradict the cross-domain convergence (the cross-domain claim is about attention as a load-bearing component, and the clinician doc's "robust, modest, replicable contributor" framing is consistent with this).
- **Recommended resolution:** Cross-domain synthesis should foreground this four-literature convergence as the strongest empirical finding in the project for the introvert-investigating-the-skill framing. The tension inside the clinician doc should be carried forward as a real qualifier, not smoothed away.

### Cross-domain tension #3 — Real-time vs anticipatory retrieval (Knowledge Front internal)

Already flagged in `knowledge-front/consistency-check.md`. Within-domain only; no cross-domain expression.

### Cross-domain tension #4 — Wave 1 independence vs Sextant Discovery as named destination

Every domain's documents close with an explicit "mapping to Discovery" or "feeding the inbound flow" pointer to Sextant's PROGRAM.md. The per-domain checks all confirm these references are consistent and appropriate. Cross-domain check: no document over-claims what Discovery does, no document contradicts another about Discovery's six-stage shape, and the Recorder's Posture / Two-Phase Bridge doc owns the most careful engagement with PROGRAM.md's claims (including the correction of PROGRAM.md's "10-15%" gloss of PARSE — see Propagated Error Candidates below).

### No within-lens contradictions surface at the cross-domain level

The per-domain consistency checks have already disposed of intra-domain issues. No cross-domain pass revealed a new contradiction.

---

## Source Concentration

Sources cited in 3 or more documents project-wide. This is where the cross-domain check has the most to add.

| Source | Documents Citing It | Cross-Domain Concern Level |
|--------|---------------------|----------------------------|
| **Nunan et al. 2022** (`PMC9186345`) — "attention explains 69% of variance / positivity 4%" | 5 documents across 3 domains (tradecraft/humint-source-handling [primary]; practitioners-craft/clinicians-interview [cross-ref]; apprenticeship/learned-extraversion [cross-ref]; apprenticeship/energy-management [cross-ref by pointer]; apprenticeship/performance-ethics [cross-ref]) | **Medium-high**. The single most concentrated empirical finding in the project. The numerics are consistent and the cross-references are well-attributed, but the project rests heavily on one English police-force study of 105 telephone calls for one of its most rhetorically load-bearing claims. The HUMINT per-domain check already documented the study's limitations (one police force, not random, may not generalise to the individual level, all Anglosphere law enforcement not foreign intelligence). For cross-domain synthesis, the Nunan finding should be cited *with* its limitations restated — the convergence with Magill et al. 2018 and Hülsheger & Schewe 2011 is what makes the synthesis robust, not Nunan alone. |
| **FM 2-22.3** (US Army HUMINT doctrine, 2006) | 3 documents (tradecraft/elicitation [primary verification via bits.de mirror]; tradecraft/humint-source-handling [cross-ref]; tradecraft/structured-analytic-techniques [cross-ref]) | Low cross-domain. Confined to Tradecraft. Per-domain check has already documented the doctrine-by-cross-reference architecture. |
| **SCIP Code of Ethics** (Octopus Intelligence mirror) | 3 documents (tradecraft/elicitation; tradecraft/humint-source-handling; tradecraft/osint-pre-engagement) | Low cross-domain. Confined to Tradecraft. Per-domain check has already documented (medium intra-domain). |
| **Catlin et al. 2024** (`PMC11465838`) — Campbell systematic review on elicitation | 3 documents (tradecraft/elicitation [primary]; tradecraft/humint-source-handling [cross-ref]; tradecraft/structured-analytic-techniques [cross-ref]) | Low cross-domain. Confined to Tradecraft. |
| **Karpathy `llm-wiki` gist** (4 April 2026) | 4 documents across 1 domain (knowledge-front/llm-wiki-thesis [primary]; knowledge-front/corpus-curation; knowledge-front/real-time-retrieval; knowledge-front/conversation-surface [cross-ref via knowledge-front/look-up-stigma]) | **Medium cross-domain.** Plus the *casual cross-references* in `recorders-posture/recording-law/...md` line 149 ("Karpathy's LLM-Wiki posture") and `recorders-posture/transcription-tooling/...md` line 168 ("The Karpathy-flavored discipline this lens recommends") which propagate the *concept* without re-extracting the gist content. The casual cross-references are appropriate; the issue is the naming-disambiguation propagation failure documented under "Cross-Domain Issue #1" below. The Knowledge Front per-domain check has already flagged the within-domain source concentration; the cross-domain extension here is that the *casual references* in another domain propagate the colloquial "LLM Wiki" label too. |
| **Karpathy 2 Apr 2026 X post** ("LLM Knowledge Bases") | 3 documents in Knowledge Front | Low to medium. Confined to the lens that owns it; downstream docs cross-reference rather than re-extract. |
| **Hülsheger & Schewe 2011** (`PMC21728441`) | 3 documents in Apprenticeship (learned-extraversion [primary]; energy-management [cross-ref]; performance-ethics [cross-ref]) | Low cross-domain. Confined to Apprenticeship. Per-domain check has documented this as exemplary cross-reference discipline. |
| **Sextant PROGRAM.md** (named destination) | Cross-references in essentially every domain's closing implications | Not a concentration risk — this is the named destination per CLAUDE.md framing; cross-references are appropriate and consistent. |
| **BABOK Guide v3** (IIBA, 2015) | 2 documents in Practitioner's Craft (business-analyst [primary]; ethnographer [cross-ref]) | Low cross-domain. |
| **Polanyi, *The Tacit Dimension*, 1966** | 2 documents in Practitioner's Craft (business-analyst; ethnographer) | Low cross-domain. The Phase 1 retrospective specifically asked whether Polanyi is cited from a third domain. Answer: **no**. Polanyi is confined to Practitioner's Craft. |
| **Cialdini 1984/2007 *Influence*** | 1 document (tradecraft/humint-source-handling — RASCLS framework) | Not a concentration issue. The Apprenticeship / sales-training-traditions document does *not* invoke Cialdini directly to ground SPIN/Challenger/Sandler/MEDDIC, even though it could have — which is appropriate cross-reference discipline. |

### The structural pattern

The cross-document architecture across the whole project is unusually disciplined. Where the same source is cited across documents, downstream documents almost always *cross-reference* to the primary-citing document rather than independently re-extracting the source. This is precisely the propagation-control discipline that CLAUDE.md prescribes against the True North "error propagation" failure mode. The Apprenticeship per-domain check flagged this as "exemplary" inside its own domain; the cross-domain check confirms it across the project.

The single significant cross-domain source concentration is **Nunan 2022** — the project rests structurally on this study more than on any other single empirical anchor. The mitigation is real: every cross-reference points back to the HUMINT doc rather than re-extracting; the HUMINT doc itself is honest about the study's limitations; and the *convergence* with Magill et al. 2018 and Hülsheger & Schewe 2011 is what makes the rhetorical move (attention-not-warmth as the load-bearing component) stand up. But for cross-domain synthesis, the Nunan limitations should be carried forward, not elided.

---

## Propagated Error Candidates

### No fabricated cross-domain propagations detected

The True-North-style "fabricated number propagated across documents" failure mode does not appear. Specifically checked for, and clean:

- The Nunan 69% / 4% figures — consistent across 5 documents and 3 domains; the only variance is performance-ethics line 154's elision of "of variance" which is a *paraphrase precision* issue, not a propagation error.
- The Hülsheger & Schewe ρ = .39-.48 figures — consistent across 3 Apprenticeship documents; not propagated outside the domain.
- The Catlin et al. 2024 odds ratios — owned by tradecraft/elicitation; not over-claimed elsewhere.
- The Karpathy "100 articles / 400K words" figure — owned by llm-wiki-thesis; downstream docs handle it as Karpathy claim, not as independent corroboration.
- The Stivers 208 ms figure — owned by real-time-retrieval; conversation-surface cross-refs without re-extracting.
- The Whisper "1% hallucination" / "~40% harmful" figures — already flagged intra-domain in `recorders-posture/consistency-check.md`; not propagated outside Recorder's Posture.
- The PARSE per-cell extraction gains — already flagged intra-domain in `recorders-posture/consistency-check.md`; not propagated outside Recorder's Posture.

### Phase 1 retrospective: "widespread adoption, weak controlled evidence" pattern — disposition

The Phase 1 brief flagged that **multiple practitioner-discourse pillars are weaker than the discourse**:

- **Wilcox & Mandel 2024 on ACH** (Tradecraft): `tradecraft/structured-analytic-techniques/...md` treats ACH as a technique whose institutional adoption has outrun its empirical support. The per-domain check confirms no other Tradecraft document treats ACH as established. **Cross-domain check:** ACH is not cited in any other domain. The skeptical framing is owned by the SAT doc and not contradicted. **Clean.**
- **Verbeke et al. 2011 on sales methodologies** (Apprenticeship): `apprenticeship/sales-training-traditions/...md` correctly frames Sandler, Challenger, SPIN, MEDDIC as vendor-owned commercial systems with weak peer-reviewed validation, and treats the Verbeke et al. meta-analysis as the *strongest single piece of evidence* — finding that adaptive selling and selling-related knowledge are what predict performance, not adherence to any named methodology. **Cross-domain check:** Verbeke et al. and the four named sales methodologies are not cited in any other domain. The skeptical framing is owned by the sales-training doc and not contradicted. **Clean.**
- **Mueller & Oppenheimer 2014 replication failure** (Recorder's Posture): `recorders-posture/notebook-tradition/...md` reports the finding alongside the two failed preregistered replications (Morehead 2019, Urry 2021), with the honest summary that the *content-effect* is replicable but the *learning-effect* is contested. The recorders-posture per-domain check already confirms no other document over-claims this. **Cross-domain check:** Mueller & Oppenheimer is not cited in any other domain. **Clean.**
- **Ego-depletion replication failure** (Apprenticeship): `apprenticeship/energy-management/...md` cites the Hagger 2016 / Carter 2015 replication failures and treats the ego-depletion model as "materially weakened." The Apprenticeship per-domain check confirms no other document treats ego-depletion as established. **Cross-domain check:** Ego-depletion is not cited in any other domain. **Clean.**

The four "weak controlled evidence" pillars are each correctly hedged in the document that owns them, and none are over-claimed when referenced from outside. The Phase 1 retrospective concern is unfounded at the cross-domain level. This is a structural strength of the corpus.

### Phase 1 retrospective: "LLM Wiki" naming correction — disposition

See Cross-Domain Issue #1 below. This is the single significant cross-domain propagation finding.

### Phase 1 retrospective: PARSE / two-phase mechanism — disposition

`recorders-posture/two-phase-bridge/...md` corrected the PROGRAM.md gloss: PARSE's mechanism is schema optimization + reflection validation, not literally "reason freely then structure." The recorders-posture per-domain check already confirmed transcription-tooling defers cleanly. **Cross-domain check:** PARSE is referenced from `recorders-posture/transcription-tooling/...md` line 133 (deferring to two-phase-bridge), and is not directly referenced in any other domain. The Knowledge Front and Tradecraft domains do not invoke PARSE. **Clean cross-domain.**

### Phase 1 retrospective: Polanyi — disposition

The Phase 1 brief asked whether Polanyi is cited from a third domain with a possibly different citation form. **Cross-domain check:** Polanyi appears only in two documents within Practitioner's Craft (BA and ethnographer); not cited in Tradecraft, Recorder's Posture, Knowledge Front, or Apprenticeship. The clinician doc references the Polanyi engagement *by pointer* to the BA doc without re-quoting. **Clean cross-domain.** The intra-domain edition-citation tension (1966 Doubleday vs. 1967 Anchor Books) is documented in `practitioners-craft/consistency-check.md` and is a Phase 4 standardisation item.

---

## Cross-Domain Issues

These are the items only visible from the full-corpus vantage. Per the brief, the per-domain checks have already disposed of intra-domain issues; this section focuses on what they could not see.

### Cross-Domain Issue #1 — "LLM Wiki" vs "LLM Knowledge Bases" propagation across multiple domains

**Severity:** Low-medium (terminological, not factual; but propagated beyond what the per-domain check flagged).

**The disambiguation as established in the primary document:** `knowledge-front/llm-wiki-thesis/...md` lines 14-17 explicitly note that the originating 2 April 2026 Karpathy X post is titled **"LLM Knowledge Bases"**, while "LLM Wiki" is the 4 April 2026 gist label introduced two days later. The same pattern, two different Karpathy-coined names; the disambiguation is correctly flagged in the primary doc.

**Propagation across the corpus — the issue:**

1. **Project `README.md` line 68** says "personal LLM Wiki" without flagging the disambiguation: "The consultant's accumulated knowledge corpus wired into the conversational framework as a personal LLM Wiki — a queryable, agent-augmented memory…" and line 72 names the lens "The LLM Wiki Thesis."
2. **`CLAUDE.md`** does not mention either name directly.
3. **Knowledge Front per-domain check (`knowledge-front/consistency-check.md`)** already flagged that 4 of 5 Knowledge Front documents use "LLM Wiki" without the disambiguation: `corpus-curation`, `real-time-retrieval`, `conversation-surface`, `look-up-stigma`.
4. **`recorders-posture/recording-law/...md` line 149** propagates the colloquial name: "This is the same logical move Karpathy's LLM-Wiki posture suggests at the knowledge layer."
5. **`recorders-posture/transcription-tooling/...md` line 168** propagates the colloquial framing: "The Karpathy-flavored discipline this lens recommends…"

**Assessment:** This is the per-domain check's #1 finding for Knowledge Front *extended cross-domain*. The colloquial "LLM Wiki" label has now entered two Recorder's Posture documents as casual cross-reference, and the project's parent `README.md` uses it as the domain's framing label. Changing usage mid-corpus would create reader friction; the recommended resolution from the Knowledge Front check (standardise on "LLM Wiki" shorthand with a single disambiguating footnote pointing to the LLM Wiki Thesis Q1) holds at the project level. The disambiguation is correct in the primary document, the colloquial label has propagated as documentary shorthand, and the synthesis pass should land on a single canonical convention.

**Recommended resolution:** Phase 4 cross-domain synthesis should standardise: use "LLM Wiki" as project shorthand, footnote it once to the thesis's Q1 disambiguation. Do not rewrite each document. The `README.md` could be updated in Phase 4 to add the same one-line footnote, but this is not a Phase 3 blocker.

### Cross-Domain Issue #2 — The Nunan 2022 finding's structural dependence on a single study

**Severity:** Medium (load-bearing claim concentration; not a contradiction; not a fabrication).

**The pattern.** The Nunan et al. 2022 attention-explains-69%-of-variance / positivity-4% finding is cited in 5 documents across 3 domains and is one of the most rhetorically load-bearing claims in the corpus. It is the empirical anchor for the introvert-can-do-this-work argument in the Apprenticeship domain; the cross-tradition convergence argument in the clinician's interview; and the attention-as-mechanism argument in the cross-domain implications of HUMINT source handling.

**The empirical base.** One peer-reviewed study, one English police force, 105 telephone interactions, mean call length 7.03 minutes, coded with κ = .77. The authors explicitly acknowledge the sample is not random and that findings may not generalise to the individual level. The HUMINT document is honest about this; the cross-domain references inherit the load-bearing claim without always re-stating the limitations.

**The mitigation.** Three of the five citing documents do re-state the convergence with other literatures (Magill et al. 2018, Hülsheger & Schewe 2011, Üngüren et al. 2025) that point in the same direction. The cross-domain claim is therefore not "one study found this" but "four independent literatures converge on attention-outward as the operational mechanism." This is the right framing.

**Assessment:** This is not a propagated *error*. The numerics are correct in every document; the cross-references point to the source; the limitations are documented in the primary. The cross-domain risk is rhetorical concentration — if any reader (or any reviewer) finds an issue with Nunan 2022 specifically, the project loses a significant portion of its empirical anchor. The convergence with three other literatures provides robust mitigation.

**Recommended resolution:** Phase 4 cross-domain synthesis should explicitly frame the *convergence-of-literatures* argument as the load-bearing finding, with Nunan 2022 as one of four (alongside Magill, Hülsheger, Üngüren). The HUMINT-doc limitations of Nunan should be carried forward, not elided. No Phase 3 corrections needed.

### Cross-Domain Issue #3 — The cross-domain convergence on attention/disclosed/deep-acting is the project's strongest finding and should be foregrounded

**Severity:** Information only — recommendation for cross-domain synthesis.

The cross-domain check surfaces what individual per-domain checks could not: four independently developed literatures converge on the same operational posture for the senior consultant:

- **Tradecraft / HUMINT:** rapport (especially the attention sub-component) is the mechanism; warmth is not the mechanism; the discipline is trainable.
- **Tradecraft / Elicitation:** rapport-based information-gathering produces more accurate information than confrontation; identity-disclosed practice (SCIP) is the legitimate corporate ethical regime.
- **Practitioner's Craft / Clinician:** alliance, empathy, positive regard correlate with outcome at r ≈ .25–.32 across hundreds of studies; the *technical* component (reflection, change-talk reinforcement) does most of the proximate causal work inside MI.
- **Practitioner's Craft / Business Analyst & Ethnographer:** structured-rapport interviews outperform unstructured; tacit-knowledge surfacing requires sustained attention to the context of work, not generic warmth.
- **Knowledge Front:** disclosed retrieval beats invisible retrieval on professional-ethics grounds (NYC Bar 2025-6, California AB 3030, Bao et al. 2025 disclosure penalty conditional on perceived AI competence).
- **Recorder's Posture:** all-party-disclosed-recording is the legal-default posture; pay the transparency cost up front.
- **Apprenticeship:** deep-acting (attention-outward) is morally and empirically distinguishable from surface acting; the technique that produces deep acting is *attention to the person across the table* (Meisner, Stanislavski, Adler, the Nunan finding).

The seven literatures converge on the same posture: **disclosed, attention-outward, recorded, deep-engagement consulting practice**. This is the cross-domain synthesis the corpus is built to support, and it is empirically robust precisely because seven different evidence bases all point at it from different angles.

**Recommended resolution:** Phase 4 cross-domain synthesis should foreground this convergence as the project's principal finding, with the four Nunan-related literatures (Tradecraft / HUMINT / Practitioner-clinician / Apprenticeship-extraversion / Apprenticeship-performance-ethics) as the empirical anchor.

### Cross-Domain Issue #4 — Cross-domain references discipline is unusually strong

**Severity:** Information only — recommendation for cross-domain synthesis.

Every cross-domain reference encountered in this pass *cross-references by pointer* rather than re-extracting the source. The clinician's interview document explicitly says "see the HUMINT source-handling document at `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md`" rather than re-citing Nunan PMC. The learned-extraversion doc says "see cross-citation at `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` lines 50–55." The performance-ethics doc says "verified — cross-cited from `tradecraft/humint-source-handling/...md`." This is the propagation-control discipline that CLAUDE.md prescribes and that True North's "error propagation" failure mode warns against.

**Recommended resolution:** No action. This is a structural strength of the corpus. Cross-domain synthesis can lean on the existing cross-reference structure.

### Cross-Domain Issue #5 — Vendor-content flagging is consistent across domains that touch vendor claims

**Severity:** Information only.

- Knowledge Front flags Granola, Otter, Fireflies, Read.ai, Microsoft, Cluely, Outreach Kaia, Clari, Gong, Chorus, Anthropic, Pinecone, Vespa, AssemblyAI as Vendor content.
- Tradecraft flags Reid & Associates, Wicklander-Zulawski, Pherson Associates as Vendor content.
- Apprenticeship flags Sandler, Challenger, SPIN, MEDDIC, Huthwaite as Vendor content; flags all four sales methodologies for vendor financial interest.
- Recorder's Posture flags Granola, Otter, Fireflies, Whisper-as-marketed as Vendor content.

The vendor-content discipline is consistent across all five domains. The Knowledge Front per-domain check flagged this within-domain; the cross-domain extension is that the same discipline applies in Tradecraft, Apprenticeship, and Recorder's Posture. No vendor claim is being treated as evidence in any domain without flagging.

### Cross-Domain Issue #6 — The "introvert framing" / honesty-constraint cross-domain check

**Severity:** Low.

The CLAUDE.md honesty constraint requires the piece to "read as the work of someone investigating a skill they need." The Apprenticeship per-domain check confirmed this is preserved in 3 of 4 Apprenticeship docs and is "adequately preserved" but muted in `sales-training-traditions`. Cross-domain check:

- **Tradecraft documents** are written from a senior-engineer-investigating-the-discipline frame — appropriate for the domain, with the introvert framing not directly invoked but the conditional language consistent.
- **Practitioner's Craft documents** similarly are written from the senior-engineer-investigating frame; the introvert framing is invoked explicitly in the clinician doc's Implications.
- **Recorder's Posture documents** are technical and the introvert framing is not relevant; consistent.
- **Knowledge Front documents** vary: `llm-wiki-thesis` is written as Karpathy-thesis-investigation; `look-up-stigma` is written explicitly as ethics-investigation; the introvert framing is not directly invoked but the conditional language is consistent.
- **Apprenticeship documents** carry the introvert framing most directly — 3 of 4 explicitly.

**Assessment:** The honesty constraint is preserved across the project. The sales-training-traditions doc's muted framing is the only notable variance and is already flagged in the Apprenticeship per-domain check.

### Cross-Domain Issue #7 — The Sextant Discovery cross-references are consistent project-wide

**Severity:** Information only.

Every domain's documents close with a Discovery / PROGRAM.md cross-reference that consistently positions Sextant Discovery as the asynchronous destination of the inbound flow and Source Code as the human side of the surface. No document over-claims what Discovery does. The recorders-posture/two-phase-bridge doc owns the most careful engagement with PROGRAM.md's claims (and the most critical — it correctly identified PROGRAM.md's "10-15%" gloss of PARSE as compressing a distribution). The pattern is uniform across the project.

---

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|---------------------|--------|
| 1 (medium, Phase 4) | "LLM Wiki" vs "LLM Knowledge Bases" naming has propagated to project `README.md`, 4 of 5 Knowledge Front docs (per knowledge-front per-domain check), and 2 Recorder's Posture docs (recording-law line 149, transcription-tooling line 168) | `README.md`; `knowledge-front/corpus-curation`, `real-time-retrieval`, `conversation-surface`, `look-up-stigma`; `recorders-posture/recording-law`, `transcription-tooling` | At Phase 4 cross-domain synthesis: standardise on "LLM Wiki" project-wide shorthand with a single one-line footnote at first use in the synthesis pointing to `knowledge-front/llm-wiki-thesis/...md` Q1 for the disambiguation. Do not rewrite individual documents; the colloquial label has now entered the broader discourse and changing usage mid-corpus creates reader friction. The `README.md` could add the same footnote in Phase 4 if desired. |
| 2 (medium, Phase 4) | The Nunan 2022 finding (attention 69% / positivity 4%) is cited in 5 documents across 3 domains and is the project's most concentrated empirical anchor | All five citing docs | Cross-domain synthesis should explicitly frame the *convergence-of-four-literatures* (Nunan 2022 + Magill 2018 + Hülsheger & Schewe 2011 + Üngüren 2025) as the load-bearing claim, with Nunan as one of four rather than as the load-bearing single citation. Carry Nunan's limitations (one police force, n=105 telephone calls, not random) forward to the synthesis. |
| 3 (low, Phase 4) | Performance-ethics line 154 elides "of variance" in the Nunan paraphrase ("attention explains 69% of intelligence yield" — should be "69% of variance in intelligence yield") | `apprenticeship/performance-ethics/2026-05-22-manufactured-warmth-and-performance-ethics.md` line 154 | Already flagged in `apprenticeship/consistency-check.md`. Phase 3 source-review pass should tighten the wording to match the other four occurrences. Not a cross-domain action item; flagged here because the imprecision could propagate into the cross-domain synthesis. |
| 4 (information only) | The cross-domain convergence on disclosed-attention-deep-engagement is the project's strongest finding | All five domains | Cross-domain synthesis should foreground this as the principal finding. Seven literatures converge on the same posture. No corrections needed. |
| 5 (information only) | The cross-document reference architecture is exemplary — every cross-domain citation cross-references by pointer rather than re-extracting the source | All cross-domain references | No action. This is a structural strength. Cross-domain synthesis can lean on the existing pointer structure. |
| 6 (information only — defer to per-domain checks) | All intra-domain issues flagged in the five per-domain consistency checks remain valid; the cross-domain pass does not over-rule them | See per-domain checks | Phase 3 / Phase 4 should fold the per-domain check findings into per-document Revision Notes as normal. The cross-domain check does not displace the per-domain findings. |

---

## Phase 1 Retrospective Cross-Domain Candidates — Disposition Summary

The Phase 1 brief flagged six cross-domain candidates for investigation. Disposition:

1. **Attention-vs-warmth convergence (Nunan 2022 + Magill 2018):** Verified across Tradecraft, Practitioner's Craft (clinician), and Apprenticeship (learned-extraversion, energy-management, performance-ethics). Figures and framings agree. **Strongest cross-domain finding in the project.** See Cross-Domain Issue #3.
2. **"Widespread adoption, weak controlled evidence" pattern (ACH, sales methodologies, Mueller-Oppenheimer, ego-depletion):** Each is correctly hedged in the document that owns it and is not over-claimed when referenced from outside. **Clean cross-domain.**
3. **Affordance-vs-ethics tension (conversation-surface ↔ look-up-stigma ↔ recording-law ↔ performance-ethics):** Confirmed as productive cross-domain convergence on *disclosed-visible-retrieval* as the senior-consultant posture. See Cross-Domain Issue #3.
4. **"LLM Wiki" naming correction:** Confirmed propagated to 4 Knowledge Front docs, 2 Recorder's Posture docs, and the project README. **Single significant cross-domain finding.** See Cross-Domain Issue #1.
5. **PARSE / two-phase mechanism:** `recorders-posture/two-phase-bridge` correctly tightened the framing; no other domain over-claims PARSE. **Clean cross-domain.**
6. **Polanyi tacit knowledge:** Confined to two Practitioner's Craft docs (BA, ethnographer); not cited in any third domain. The intra-domain edition-citation tension is a Phase 4 standardisation item already flagged in `practitioners-craft/consistency-check.md`. **Clean cross-domain.**

---

## Recommendation on Phase Advancement

The corpus is ready to advance to Phase 3 (per-document gap / source / fact review). None of the cross-domain findings blocks Phase 3 advancement, and several (Cross-Domain Issues #3, #4, #5) are recommendations for Phase 4 cross-domain synthesis rather than corrections to individual documents. The two medium-priority cross-domain findings (the LLM Wiki naming propagation, the Nunan concentration) are best addressed at synthesis time rather than by document-level rewriting — changing usage mid-corpus would create reader friction without proportionate gain. The one low-priority cross-domain item (the performance-ethics line 154 paraphrase precision) can be folded into Phase 3 source review as a Revision Note.

The Phase 1 retrospective concerns are largely either disposed of cleanly or have been correctly mitigated by the existing cross-reference architecture. The cross-domain check has surfaced one significant pattern that is not a problem — the seven-literature convergence on disclosed-attention-deep-engagement — and that pattern is the project's principal finding, ready to be foregrounded in the cross-domain synthesis.

*End of project-wide consistency check. All 21 research documents may proceed to Phase 3 review.*
