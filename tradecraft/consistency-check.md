# Consistency Check: Tradecraft

**Date:** 2026-05-22
**Scope:** tradecraft domain (4 lenses)
**Documents reviewed:** 4
**Issues found:** 5
**Critical issues:** 0

## Summary

The tradecraft corpus is, on the whole, internally consistent. The four documents share a non-trivial set of high-leverage sources (FM 2-22.3, SCIP Code of Ethics, Catlin et al. 2024, Lau 2022, Méndez Principles, Cialdini), and where the same fact appears in more than one document, the values and framings agree. Cross-references between the documents are deliberate and visible — the HUMINT and SAT papers explicitly point readers back to the elicitation document for sources both share, rather than restating effect sizes independently, which is the right architectural choice and reduces propagation risk. The most concerning patterns are (a) heavy source concentration on a small number of paywalled-but-flagged primary sources accessed via secondary mirrors, and (b) a single subtle quote-boundary inconsistency in how the Lau 2022 manipulation taxonomy is rendered between the elicitation and HUMINT documents. The flagged "known tensions" from the Phase 1 retrospective check out clean: Nunan 2022 figures are stated only in HUMINT (no cross-doc variance), DCID 2/12 is correctly dated to 1 March 1994, and ACH is treated as contested only in the SAT document with no contradictory framing elsewhere.

## Statistic Conflicts

No direct conflicts identified. Where the same statistic appears in multiple documents, the values agree.

### Nunan et al. 2022 rapport-yield correlations (flagged in Phase 1 retrospective for cross-doc check)

- **Source:** `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` lines 50-53 (Findings §2) and line 181 (Implications §6)
- **Numbers stated:** Overall rapport r = .69, p < .001; Attention sub-component r = .83, p < .001, 69% of variance; Positivity r = .19, p = .051, 4% of variance; Coordination r = .21, p = .028, 5% of variance.
- **Other-document mention:** `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` does NOT restate the 2022 numbers. The elicitation doc cites only the **Nunan et al. 2020** qualitative study at PMC7901683 (line 106), with the 71% / 17-of-24 trainability finding. This is the same finding the HUMINT doc states at line 46.
- **Assessment:** The two Nunan papers are kept properly separate. The 69% / 4% variance figures appear only in the HUMINT doc, where the quantitative 2022 paper is appropriately the load-bearing source. No propagation, no variance.
- **Note:** The 71% trainability figure (Nunan 2020) is stated identically in both the elicitation doc and the HUMINT doc — 17 of 24 handlers, 71% — and the citation (PMC7901683) is the same.

### Catlin et al. 2024 odds ratios

- **Source:** `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` lines 56-58 lists three ORs (2.43, 3.03, 4.41) with CIs.
- **Other-document mention:** The HUMINT doc references Catlin et al. 2024 at line 59 (sample-size framing: "29 studies with 81 effect sizes") and line 100, but does not restate the ORs. Sample-size description matches the elicitation doc line 54. The SAT doc references Catlin only as a cross-reference in the sources section.
- **Assessment:** Consistent. The elicitation doc owns the ORs; downstream documents cross-reference rather than re-quote, which is the architecture the methodology rewards.

## Duplicated Quotes

### "To accurately disclose all relevant information, including one's identity and organisation, prior to all interviews" (SCIP Code of Ethics)

- **Appears in:**
  - `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` line 74
  - `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` line 141
  - `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md` line 88
- **Attribution consistent:** Yes — all three cite the Octopus Intelligence reproduction of the SCIP code at `https://www.octopusintelligence.com/scip-competitive-intelligence-code-of-ethics/`.
- **Verification status:** All three documents flag that the primary SCIP page (`scip.org/page/Ethical-Intelligence`) returned HTTP 403 to automated fetch; the elicitation doc notes the seven-clause structure was cross-confirmed against the IT Law Wiki summary. None of the documents has independently verified the quote against a primary SCIP source.
- **Risk level:** Low. The quote is short, normative, and cross-confirmed via two independent secondary mirrors (Octopus Intelligence + IT Law Wiki). The flagging of the access limitation is appropriate in all three documents.

### "Elicitation is the gaining of information through direct interaction with a human source where the source is not aware of the specific purpose for the conversation" (FM 2-22.3 ¶9-20)

- **Appears in:**
  - `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` line 16 (full quote)
  - `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` line 116 (re-quote in Counter-Evidence section, abbreviated)
  - Referenced indirectly in `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` line 25 (cross-references the elicitation doc's verification, does not re-quote)
- **Attribution consistent:** Yes — both elicitation-doc mentions cite the bits.de mirror PDF at `https://www.bits.de/NRANEU/others/amd-us-archive/fm2-22.3F(06).pdf` and are tagged [verified].
- **Risk level:** Low. The quote is verified within the elicitation document and properly cross-referenced (not re-extracted) by the HUMINT document.

### Lau 2022: "inherent but not inherently unethical"

- **Appears in:**
  - `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` line 72: `arguing that manipulation in HUMINT is "inherent but not inherently unethical"` — quote boundary starts at "inherent"
  - `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` line 116: `Lau's 2022 framing — that some manipulation is "inherent but not inherently unethical"` — same quote boundary
  - `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` line 139: `frames the line as "manipulation is inherent but not inherently unethical"` — quote boundary starts at "manipulation"
- **Attribution consistent:** Both documents cite the IntelNews summary at `intelnews.org/2022/11/07/01-3231/` and flag the primary Taylor & Francis article as paywalled.
- **Verification status:** Both flag [reported] because the primary article is paywalled. Neither document has verified the quote against the primary source.
- **Risk level:** Low-medium. This is a subtle quote-boundary inconsistency: the HUMINT doc includes "manipulation is" inside the quotation marks; the elicitation doc places "manipulation" outside the quotation marks. The substantive content is identical, but a reader doing a string match across the corpus would notice the quoted text differs by two words. Because both documents flag [reported] and rely on a secondary source (IntelNews) rather than the paywalled primary, neither rendering can be claimed as verified verbatim. **Recommended resolution:** Standardise the quote boundary across both documents at Phase 4 review, or replace the direct quote with paraphrase tagged `[paraphrased — original not accessible]` per the project's quote-verification standard (CLAUDE.md §3.4).

## Contradictions

No direct contradictions identified. The Phase 1 retrospective specifically flagged the following potential cross-doc tensions; each was checked and is clean:

### ACH as established-and-effective vs. ACH as failing to improve accuracy (flagged in Phase 1 retrospective)

- **SAT doc says:** ACH "has little to no overall benefit on judgment quality, and may even harm it" — citing Wilcox & Mandel 2024 ([SAT doc lines 67-68, 124]). Mandel, Karvetski & Dhami 2018 found ACH-trained analysts slightly *less* accurate than untrained controls. Karvetski & Mandel 2020 found ACH participants *less* reliable across isomorphic cases. The SAT doc treats ACH as a technique whose institutional adoption has outrun its empirical support.
- **Other documents say:** Nothing. ACH ("Analysis of Competing Hypotheses") is not discussed, cited, or implicitly endorsed in the elicitation, HUMINT, or OSINT documents. A `grep -nE "\bACH\b|[Cc]ompeting [Hh]ypothes"` across the three non-SAT documents returns no matches.
- **Same lens / cross-lens / cross-domain:** N/A (ACH is single-document).
- **Assessment:** No contradiction. The flagged risk that another document would treat ACH as established/effective does not materialise. The SAT doc's skeptical framing stands alone and unchallenged.

### DCID 2/12 dating (flagged in Phase 1 retrospective)

- **OSINT doc says:** "Director of Central Intelligence Directive 2/12, 'Community Open Source Program,' effective **1 March 1994**" (line 16, [verified] against FAS reproduction). The OSINT doc explicitly corrects the brief's earlier mis-framing: "The brief instructing this research asserted that DCID 2/12 was Reagan-era; that is incorrect. The directive's effective date is 1 March 1994, during the Clinton administration" (line 18).
- **Other documents say:** Nothing. DCID 2/12 is not referenced in the elicitation, HUMINT, or SAT documents.
- **Assessment:** Clean. The correction is documented in the OSINT doc and not contradicted elsewhere.

### Nunan 2022 attentiveness-vs-warmth implication (flagged in Phase 1 retrospective for the 69% / 4% figures)

- **HUMINT doc says:** Attention explains 69% of intelligence-yield variance; positivity/warmth explains 4% (lines 50-52, 181).
- **Other documents say:** The elicitation doc cites Nunan et al. 2020 (the qualitative study) but does not cite Nunan et al. 2022 (the quantitative study) or restate the 69%/4% figures.
- **Assessment:** No conflict. The 2020 and 2022 studies are kept distinct in both documents; the variance figures are owned by the HUMINT doc and not propagated.

## Source Concentration

The four-document corpus shares a small set of heavily-cited primary sources. None reach a level of single-point-of-failure concentration, but the pattern is worth flagging for the synthesis phase.

| Source | Documents Citing It | Concern Level |
|--------|--------------------|--------------|
| FM 2-22.3 (US Army HUMINT doctrine, 2006) | 3 (elicitation, HUMINT, SAT) | Low. The elicitation doc is the verification-bearing document via the bits.de mirror; HUMINT and SAT cross-reference rather than re-extract. The primary URL is consistently flagged as 403-blocked, and Internet Archive is offered as the verifiable fallback. The architecture is sound. |
| SCIP Code of Ethics | 3 (elicitation, HUMINT, OSINT) | Low-medium. All three cite the Octopus Intelligence reproduction. The primary SCIP page returns HTTP 403 in all three documents. The IT Law Wiki cross-confirmation is only present in the elicitation doc. **For Phase 4 fact-check, prioritise an authoritative re-fetch of the SCIP code from an institutional connection that can clear the 403.** |
| Catlin et al. 2024 (Campbell Systematic Review) | 3 (elicitation, HUMINT, SAT cross-ref) | Low. Verifiable at PMC11465838 (PubMed Central open access). Ownership of the ORs is concentrated in the elicitation doc; HUMINT and SAT cross-reference rather than restate. |
| Lau 2022 ("HUMINT and the ethics of psychological manipulation") | 3 (elicitation, HUMINT, OSINT via cross-ref) | Medium. The primary article is paywalled at Taylor & Francis (`tandfonline.com/doi/abs/10.1080/02684527.2022.2129159`), and both substantive citations rely on the same secondary source (IntelNews). See "Duplicated Quotes" section above re: the quote-boundary inconsistency. |
| Méndez Principles (interviewingprinciples.com) | 2 (elicitation, HUMINT) | Low. Open-access primary at `interviewingprinciples.com`. Wikipedia used as cross-confirmation. |
| Cialdini 1984/2007 (*Influence*) | 2 (HUMINT, via cross-references) | Low. Both citations route via two third-party summary pages (Reputation X, PeopleShift) rather than the primary text. **For Phase 4, an actual primary reading of Cialdini would strengthen the RASCLS material in the HUMINT doc.** |
| Burkett 2013 (CIA *Studies in Intelligence*) | 1 (HUMINT only) | Not a concentration issue, but flagged: the CIA-hosted primary URL is 403-blocked, and the substantive reconstruction relies on The Duke Report Substack summary and the Internet Archive "Mice, Rascals & the Cambridge Five" edition. This single-document reliance on secondary sources for an article published by the CIA itself is a moderate fact-check risk. The HUMINT doc explicitly flags every Burkett quotation as [reported]. |

**Lens-internal source concentration.** No lens directory is over-reliant on a single source: each of the four lenses pulls from a methodologically diverse mix (peer-reviewed empirical studies, institutional doctrine, professional codes, secondary reproductions). The elicitation document, in particular, balances four independent literatures (FBI/NCSC defensive material, HIG experimental work, Méndez/SCIP normative codes, Reid/PEACE policing literature).

## Propagated Error Candidates

No claims appear in multiple documents with surprising specificity that would suggest cross-document propagation rather than independent verification. The cross-document architecture is explicit: where a fact is owned by one document, downstream documents cross-reference rather than re-extract, which is the project's stated discipline (CLAUDE.md "Error propagation" failure mode).

The closest thing to a propagation risk is the Lau 2022 manipulation quote (see "Duplicated Quotes" above), where both substantive citations route through the same secondary source (IntelNews) and render the quote with slightly different boundaries. This is not a propagated *error* (both renderings convey the same substantive meaning), but it is a propagated *uncertainty*: neither rendering has been verified against the paywalled primary, and the inconsistency between the two renderings cannot be resolved without primary access.

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|--------------------|--------|
| 1 | Lau 2022 quote-boundary inconsistency ("manipulation is inherent..." vs. "inherent..."). Both [reported], primary paywalled. | elicitation/2026-05-22-discipline-of-elicitation.md (lines 72, 116); humint-source-handling/2026-05-22-source-handling-lifecycle.md (line 139) | At Phase 4 fact-check: either obtain primary-source access to Lau 2022 and standardise the quote against the primary text, or downgrade both to paraphrase with `[paraphrased — original not accessible]` per CLAUDE.md §3.4. |
| 2 | SCIP Code of Ethics quoted in 3 documents, all via the same secondary mirror (Octopus Intelligence), all flagging the primary as 403-blocked. | elicitation, HUMINT, OSINT | Phase 4 fact-check: obtain authoritative SCIP code primary access (institutional login, PDF archive, Wayback Machine cached version of `scip.org/page/Ethical-Intelligence`) and verify the seven-clause structure and the identity-disclosure clause text. |
| 3 | Burkett 2013 *Studies in Intelligence* article substantively reconstructed via Substack mirror; primary CIA PDF 403-blocked. All quoted language flagged [reported]. | humint-source-handling/2026-05-22-source-handling-lifecycle.md | Phase 4 fact-check: pull primary via Internet Archive (`archive.org/details/mice_rascls_cambridgefive`) or institutional access to CIA CSI; verify the "complex mixtures of competing loyalties" phrase and the six-phase Agent Recruitment Cycle articulation against the primary text. |
| 4 | Cialdini's *Influence* cited only via third-party summaries; the RASCLS framework's empirical grounding rests on the cited summaries rather than the primary. | humint-source-handling/2026-05-22-source-handling-lifecycle.md | Phase 4: refresh the Cialdini citations against the primary text (1984 first edition or 2007/2021 revised edition). The current secondary sources (Reputation X, PeopleShift) are commercial-blog reproductions of moderate quality. |
| 5 | FBI estimates "trade-secret theft costs US companies between $225 billion and $600 billion annually" tagged [reported — single source]; primary FBI URL not retrieved. | elicitation/2026-05-22-discipline-of-elicitation.md (line 88) | Phase 4: verify the $225B–$600B figure against the FBI's actual Strategic Partnership Program documentation, or remove the statistic if the primary cannot be located. The wide range itself (a near-3x spread) suggests the figure may be a composite from multiple FBI statements over different years. |
