# Consistency Check: The Practitioner's Craft

**Date:** 2026-05-22
**Scope:** practitioners-craft (4 documents across 4 lenses)
**Documents reviewed:** 4
**Issues found:** 7
**Critical issues:** 0

## Summary

The four documents in The Practitioner's Craft domain are internally consistent on the load-bearing shared claims: Polanyi's "we can know more than we can tell" is cited with the same wording, year, and page across both documents that use it; the BABOK §10.31 observation limitation about knowledge-based activities is quoted identically; the "Seven Sins of Questioning" misattribution flagged in Phase 1 retrospective is *not* repeated in this corpus (the journalist document explicitly corrects it). The cross-document quote duplications are limited and traceable. The principal exposure points are (a) a minor Polanyi-edition citation ambiguity between the BA doc (1966 Doubleday) and the ethnographer doc's reliance on infed.org (1967 Anchor Books) — both editions exist and the page-4 claim is consistent across them, but a future synthesis pass should land on one canonical citation; (b) high concentration of secondary sources for primary works that are paywalled (Polanyi, BABOK, Reynolds & Gutman 1988, the Miller & Rollnick monographs); and (c) the Klement / Christensen / Ulwick provenance dispute is correctly framed in the ethnographer document as contested rather than smoothed away. No critical contradictions, no fabricated statistics, no propagated wrong numbers detected.

## Statistic Conflicts

No statistic conflicts detected across documents.

The four documents have remarkably little numerical overlap because each lens draws on its own evidence base:

- The BA document cites Davis et al. 2006 (no numbers) and Pacheco et al. 2018 (no numbers — only the maturity criterion of "at least a decade").
- The journalist document cites Loftus & Palmer 1974 speed numbers (40.8 / 39.3 / 38.1 / 34.0 / 31.8 mph) — these numbers appear in only this document.
- The ethnographer document cites the Ulwick opportunity formula *Importance + (Importance − Satisfaction) = Opportunity* and JTBD interview windows (≤ 6 months easy, ≥ 18 months degraded) — both appear only here.
- The clinician document carries the meta-analytic effect sizes (alliance *r* ≈ .278 across 295 studies / 30,000+ patients; empathy *r* ≈ .28–.31; positive regard *g* ≈ .28–.36; Hettema et al. 2005 effect size 0.77 short-term / 0.30 at one year; Magill et al. 2018 technical-path *r* = .55, change/sustain balance *r* = −.16, empathy → outcome *r* = −.04, MI Spirit → outcome *r* = −.04; Project MATCH 76.4% abstinent days for high-anger MET group). None of these reappear in the other three documents.

Because the numerical evidence bases are non-overlapping, there is no opportunity for numeric propagation error inside this domain. The risk surface for numeric propagation lies cross-domain (the clinician document already cross-references the tradecraft document's Nunan et al. 2022 *r* = .69 finding) and should be re-checked during the project-wide consistency pass.

## Duplicated Quotes

### "we can know more than we can tell" (Polanyi, *The Tacit Dimension*, 1966)

- **Appears in:** `business-analyst/2026-05-22-babok-and-requirements-engineering.md` (the BA doc opens its Polanyi engagement with the verbatim quote, with "italics in original" noted); `ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md` (cited verbatim in Overview and again in Guiding Question 5)
- **Attribution consistent:** Yes — both cite Polanyi, *The Tacit Dimension*, 1966, p. 4
- **Verification status:** Both documents verify the quote via the University of Chicago Press product page (publisher reissue); the BA doc additionally cross-references Wikipedia "Polanyi's paradox" for year/quote corroboration; the ethnographer doc additionally cross-references infed.org's Polanyi entry
- **Risk level:** Low — the quote is a public-domain academic citation, both documents transparently flag that the primary 1966 text was not directly accessed, and the verification chain through the University of Chicago Press product page is the same in both docs

### "Not suitable for evaluating knowledge-based activities since these are not directly observable" (BABOK v3, p. 308, §10.31 Observation Limitations)

- **Appears in:** `business-analyst/2026-05-22-babok-and-requirements-engineering.md` (Guiding Question 2 and Guiding Question 4 — both verbatim); `ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md` (Counter-Evidence & Limitations section, attributed back to the BA document with full citation chain)
- **Attribution consistent:** Yes — both attribute to BABOK v3 §10.31 / p. 308
- **Verification status:** The BA doc verifies directly from the BABOK Guide v3 PDF (Ukrainian university repository copy); the ethnographer doc cites by cross-reference to the BA doc rather than independently verifying
- **Risk level:** Low — this is the canonical BABOK self-limitation quote and the citation chain is intact

### "The goal of a conversation is to exchange information; the goal of an interview is to receive information" (Sawatsky, in Paterno, *AJR*, 2000, p. 7)

- **Appears in:** Only `investigative-journalist/2026-05-22-the-interview-as-profession.md` (no duplication)
- **Note:** Listed here for completeness as one of the Phase 1 retrospective's "verify Sawatsky verbatim citations" items. Verbatim extraction matches the Paterno PDF; no propagation risk

### "we can know more than we can tell" inside Polanyi-paragraph in Implications

- **Appears in:** Same as primary entry above — counted once

## Contradictions

### Polanyi edition citation

- **Document A says:** BA doc: "page 4 of the original 1966 Doubleday edition" with "italics in original"
- **Document B says:** Ethnographer doc cites infed.org which the doc transcribes as "p. 4 of the 1967 Anchor Books edition based on the 1962 Terry Lectures at Yale"
- **Same lens / cross-lens / cross-domain:** Cross-lens (within domain)
- **Assessment:** Not a true contradiction. Polanyi's *The Tacit Dimension* was first published by Doubleday in 1966 from his 1962 Terry Lectures at Yale, and Anchor Books (a Doubleday paperback imprint) issued it in 1967. The page-4 claim is consistent across both editions. The BA doc names the hardback first edition; the ethnographer doc inherits from infed.org's reference to the 1967 paperback reissue. Both documents flag that the primary text was not directly accessed. The University of Chicago Press 2009 reissue, cited as the publisher product page in both documents, descends from the 1966 original.
- **Recommended resolution:** During synthesis, standardize the citation to "Polanyi, *The Tacit Dimension*, Doubleday, 1966, p. 4 (reissued Anchor Books 1967; University of Chicago Press 2009)" so the secondary-edition history is visible without contradicting the primary date

### JTBD provenance: Christensen vs. Ulwick on what a "job" is

- **Document A says:** Strategyn (Ulwick's firm) argues Christensen conflates *context* with *job* — the milkshake job is "get breakfast on the go," not "ease a boring commute" (cited in ethnographer doc, Guiding Question 3)
- **Document B says:** The HBR / Christensen reading documented in the same ethnographer document treats the boring-commute interpretation as the job
- **Same lens / cross-lens / cross-domain:** Within the same document, presented explicitly as contested
- **Assessment:** This is documented internal tension in the JTBD literature, surfaced and labeled in the ethnographer document rather than smoothed away. Not a consistency-check issue. Flagged here so the domain synthesis carries forward the contested-provenance framing rather than treating JTBD as a unified methodology
- **Recommended resolution:** No action — the ethnographer document already handles this correctly; the domain synthesis should preserve the disagreement rather than resolve it

### MI relational mechanism vs. general-psychotherapy relational findings

- **Document A says:** Clinician doc Guiding Question 3 and Counter-Evidence: Elliott et al. 2011/2018 empathy → outcome *r* ≈ .28–.31; Farber et al. 2018 positive regard → outcome *g* ≈ .28–.36; Flückiger et al. 2018 alliance → outcome *r* ≈ .278
- **Document B says:** Same document, Guiding Question 1 and 3: Magill et al. 2018 found empathy → outcome *r* = −.04 (n.s.) and MI Spirit → outcome *r* = −.04 (n.s.) when modelled alongside technical paths
- **Same lens / cross-lens / cross-domain:** Within the same document (the clinician doc)
- **Assessment:** Acknowledged tension, treated explicitly by the document. Not a contradiction in the consistency-check sense — the document presents both findings, names the tension as "real internal tension in the clinical-interview tradition," and offers the conservative interpretation that "the therapeutic stance is a robust, modest contributor to outcome in general psychotherapy ... but that within the specific intervention of MI, the technical work (selectively reinforcing change talk) does most of the proximate causal work"
- **Recommended resolution:** No action — the document handles this responsibly; the domain synthesis should carry the tension forward rather than resolve it

## Source Concentration

Sources cited in 2+ documents within The Practitioner's Craft domain:

| Source | Documents Citing It | Concern Level |
|--------|-------------------|---------------|
| Polanyi, *The Tacit Dimension*, 1966 | BA doc, Ethnographer doc | Low — the citation is acknowledged as secondary in both (University of Chicago Press product page), the page citation is consistent, and the document framing treats the primary as a philosophical anchor rather than as load-bearing data |
| BABOK Guide v3 (IIBA, 2015) | BA doc (primary source, every chapter referenced), Ethnographer doc (cross-references BA doc for §10.31) | Low — the BA doc carries the verification load directly from the PDF; the ethnographer doc only cites BABOK §10.31 through the BA doc and does not introduce independent BABOK claims |
| Volere / Robertson "requirements trawling" + "apprenticing" | BA doc, Ethnographer doc (cross-references BA doc) | Low — the BA doc cites Volere primary site for the trawling/apprenticing material; the ethnographer doc references it back without independent reuse |
| NN/G publications (Nielsen Norman Group articles by Flaherty 2020, Azarova 2023, Loranger 2023) | Ethnographer doc (Flaherty 2020, Azarova 2023), Journalist doc (Loranger 2023 for funnel technique) | Low — each citation supports a different methodology claim (contextual inquiry / Hawthorne effect / funnel technique). NN/G is industry-research content, not vendor-conflicted; the documents flag it consistently as "industry research" |
| Wikipedia (various entries) | All four documents use Wikipedia as aggregator | Low — every Wikipedia citation in this corpus is flagged as "aggregator" and used only for bibliographic anchor or year/title corroboration, never as primary evidence for a substantive claim. The Phase 1 standard is being followed |
| Semantic Scholar / ResearchGate / academia.edu mirrors | BA doc (Davis et al. 2006, Pacheco et al. 2018, Curtis-Krasner-Iscoe 1988), Ethnographer doc (Reynolds & Gutman 1988, Veludo de Oliveira et al. 2006), Clinician doc (Rogers 1957, Horvath & Symonds 1991, Farber et al. 2018) | Medium — these aggregators are used as the verification path of last resort when primary URLs returned HTTP 418 / 403 / paywall. The pattern is defensible (a paper exists, the citation matches multiple authoritative aggregators) but a future-state correction pass should attempt direct primary-text verification where feasible |

No source meets the "cited in 3+ documents" threshold from the consistency-check template inside this domain. Polanyi is the closest at 2 documents, and the cross-domain pattern (Polanyi being central to multiple lenses) is expected — it is the philosophical anchor of the project's tacit-knowledge thread.

## Propagated Error Candidates

No propagated errors detected across the four documents.

Specific checks performed against the Phase 1 retrospective flags:

### "Seven Sins of Questioning" misattribution to Sawatsky (Phase 1 flag)

- **Phase 1 finding:** The agilecambridge.net handout titled "Seven Sins of Questioning" is from L. David Marquet's *Leadership Is Language* (2020), not from John Sawatsky
- **Check across this domain:** Only the journalist document discusses the "Seven Sins" framing
- **Result:** The journalist document explicitly handles this correctly. From Guiding Question 3: *"a separately distributed handout titled 'Seven Sins of Questioning' widely available online (e.g. agilecambridge.net) is from L. David Marquet's *Leadership Is Language* (2020), not from Sawatsky — the title overlap is coincidence, and the content is different"*
- **Status:** No misattribution; the document actively flags the disambiguation. The Phase 1 retrospective correction is honored

### Caro "silence is the weapon" quote (Phase 1 verified)

- **Check across this domain:** Quote appears only in the journalist document
- **Result:** Cited verbatim from *Working* (2019, p. 137) via the QualPage review with page citation; corroborated against the NYPL Library Talks transcript (Episode 266, 2019) for the same operational claim in Caro's own words
- **Status:** Single-document citation, multiple corroboration sources, no propagation risk

### Malcolm "Every journalist who is not too stupid..." opening (Phase 1 verified)

- **Check across this domain:** Quote appears only in the journalist document
- **Result:** Cited verbatim against the Wikipedia primary-text reproduction with "confirmed across multiple authoritative secondary sources" flag; also embedded inside the Paterno *AJR* profile's discussion of Sawatsky's response to Malcolm
- **Status:** Single-document citation, robust cross-verification, no propagation risk

### Sawatsky "playback" technique (Phase 1 verified)

- **Check across this domain:** Technique appears only in the journalist document
- **Result:** Cited from the Paterno *AJR* profile with verbatim example ("'We've had difficult times,' respond: 'What do you mean by difficult times?'"); the Sawatsky doctrine is supported by additional Paterno quotes on the same page
- **Status:** Single-document citation, primary source verified, no propagation risk

### Davis et al. 2006 "structured beats unstructured" finding (Phase 1 flag)

- **Check across this domain:** Davis et al. 2006 appears only in the BA document
- **Result:** Finding correctly stated as *"interviews — preferentially structured — appear to be one of the most effective elicitation techniques, while techniques often cited in the literature such as card sorting, ranking, and thinking aloud tend to be less effective"*. Bibliographic record verified via Semantic Scholar (primary IEEE URL returned HTTP 418). Authors' own provisional language *"the studies from which these results were aggregated have not been replicated, and therefore the above claims cannot be said to be absolutely certain"* is also quoted, which is the responsible treatment
- **Status:** Single-document citation, finding correctly stated, no propagation risk

### Magill et al. 2018 "structured beats unstructured" finding (Phase 1 flag)

- **Check across this domain:** Magill et al. 2018 appears only in the clinician document
- **Result:** Cited correctly with effect sizes extracted directly from the open-access PMC full text. Technical hypothesis support (*r* = .55 MI-consistent skills → change talk; *r* = −.16 change/sustain balance → outcome) and relational hypothesis non-support (*r* = −.04 empathy → outcome, *p* = .198; *r* = −.04 MI Spirit → outcome, *p* = .184) are reported with their *p*-values
- **Status:** Single-document citation, primary source directly accessed, no propagation risk

### General check: claims that appear surprising and could be propagated

- **No surprising claim appears in 2+ documents with weak sourcing.** The two cross-document quote duplications (Polanyi "know more than we can tell" and BABOK §10.31 "not suitable for evaluating knowledge-based activities") are each well-attested, with the same verification path in both documents

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|-------------------|--------|
| 1 | Polanyi edition-citation: BA doc says "1966 Doubleday"; ethnographer doc inherits "1967 Anchor Books" via infed.org. Both editions are real and the page-4 claim is consistent across them. | `business-analyst/...babok-and-requirements-engineering.md`, `ethnographer-user-researcher/...tacit-knowledge-elicitation.md` | Domain synthesis (Phase 4) should standardize on "Polanyi, *The Tacit Dimension*, Doubleday, 1966, p. 4 (Anchor Books reissue 1967; University of Chicago Press 2009)" so the citation reads consistently across both documents without contradicting either |
| 2 | Davis et al. 2006 and Magill et al. 2018 are both Phase-1-flagged "structured approach beats unstructured" findings but live in separate documents. The risk surface for "either gets restated wrong somewhere" is now confined to a single document each — verified correctly stated. Confirm during Phase 3 fact-review that these findings are not mis-stated in the eventual synthesis | `business-analyst/...babok-and-requirements-engineering.md` (Davis); `clinicians-interview/...therapeutic-stance-and-motivational-interviewing.md` (Magill) | Carry both findings into the domain synthesis with their authors' own qualifying language attached — Davis et al.'s "not been replicated" caveat and Magill et al.'s "more must be happening in the MI therapy room than has been specified" caveat. The honest reading is that both are best-aggregated-evidence estimates, not settled findings |
| 3 | The Klement / Christensen / Ulwick provenance dispute is correctly framed as contested by the ethnographer document, but the synthesis layer of this domain is at risk of smoothing it away. The dispute is substantive — Ulwick and Christensen disagree about whether the "job" is context-bound or context-stripped — and the domain synthesis should preserve the disagreement | `ethnographer-user-researcher/...tacit-knowledge-elicitation.md` | Domain synthesis must explicitly note that "doing JTBD" is under-specified and that practitioners adopting the framework inherit the dispute |
| 4 | Three secondary-aggregator citation chains (Semantic Scholar, ResearchGate, academia.edu) carry verification weight for several papers (Davis et al. 2006, Pacheco et al. 2018, Reynolds & Gutman 1988, Veludo de Oliveira et al. 2006). This is defensible — the primaries are paywalled or returned HTTP errors — but every claim cited only through an aggregator should be flagged with `[reported]` rather than `[verified]` if not already | BA doc, Ethnographer doc | A Phase 3 source-review pass should audit aggregator-only citations against the cite-at-creation confidence-tag rules in CLAUDE.md, and downgrade tags where appropriate |
| 5 | Internal tension in the clinician document between general-psychotherapy relational findings (empathy *r* ≈ .28–.31; positive regard *g* ≈ .28–.36; alliance *r* ≈ .278) and MI-specific relational findings (Magill et al. 2018 empathy → outcome *r* = −.04 n.s.) is correctly surfaced and not smoothed. Carry forward into synthesis as a real tension, not a contradiction | `clinicians-interview/...therapeutic-stance-and-motivational-interviewing.md` | No correction needed; this is a documented field-internal disagreement and the document handles it responsibly |
| 6 | The clinician document cross-references the Tradecraft / HUMINT source-handling document for the Nunan et al. 2022 *r* = .69 rapport-yield finding. This is a cross-domain link, not internal to practitioners-craft. Re-verify during the project-wide consistency-check pass | `clinicians-interview/...therapeutic-stance-and-motivational-interviewing.md`; `tradecraft/humint-source-handling/...source-handling-lifecycle.md` | Out of scope for this per-domain consistency check; defer to the project-wide pass |
| 7 | The verbatim BABOK §10.31 limitation quote ("Not suitable for evaluating knowledge-based activities since these are not directly observable") is the single quote most likely to propagate during synthesis — it is genuinely the most important BABOK self-limitation for this project's thesis. Both documents already cite it; ensure synthesis cites it once with a clean attribution chain | BA doc, Ethnographer doc | Domain synthesis should attribute the quote to BABOK v3 §10.31 / p. 308 directly, not through a cross-reference chain |

---

## Note on Scope

This is a per-domain consistency check covering only the four documents inside `practitioners-craft/`. The cross-domain Polanyi propagation surface (Polanyi may also appear in tradecraft or knowledge-front documents) and the cross-domain HUMINT rapport-yield link (the clinician document explicitly cross-references the tradecraft / humint-source-handling document) are flagged for the project-wide consistency-check pass.
