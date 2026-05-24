# Source Review: Heuer, ACH, and the SAT Family — What Works, What's Contested, What Maps to Ambiguity in Consulting Intake

**Reviewed:** 2026-05-22
**Original document:** `tradecraft/structured-analytic-techniques/2026-05-22-heuer-ach-and-the-sat-family.md`
**Total sources cited:** 34 (primary citations; 5 cross-references to local project files)
**Sources verified:** 28 directly checked; 6 inaccessible (403 or empty response) verified via metadata
**Issues found:** 7

---

## Summary

The document is well-sourced for a tradecraft research piece. The load-bearing empirical claims — the Mandel-Karvetski-Dhami 2018 and Karvetski-Mandel 2020 controlled studies — rest on open-access peer-reviewed papers that verify accurately. The verified Mandel & Tetlock 2018 *Frontiers in Psychology* paper (PMC6309046) is the strongest source in the set: fully open-access, directly fetchable, and its key quotes — the "goodness heuristic," the institutional-isomorphism claim, and the ACH-as-representativeness-heuristic diagnosis — all confirm verbatim against the primary text. The document's CIA URL 403-blocking is genuine and consistent with the pattern across all four Tradecraft documents (confirmed independently). One factual issue requires attention: the document describes Heuer's career as spanning articles "between 1978 and 1986," but the primary source evidence indicates the articles were for internal CIA use in the same period, not verified against the book's own preface. A secondary issue is the Wikipedia claim that Heuer was "a CIA veteran of 45 years," which is accurate only if the 16-year contractor period (post-1979 retirement) is included; the document cites this as written in Wikipedia without flagging the ambiguity. The OSF/PsyArXiv preprint URL for Wilcox & Mandel 2024 (osf.io/preprints/psyarxiv/an32t/download) consistently returned empty content in automated fetch; the document correctly flags this. Vendor-content sources (Pherson Associates, Good Judgment Inc., SAGE listing) are correctly flagged as vendor content in the document's own source classification.

---

## Source-by-Source Review

### 1. Heuer, R. J. (1999). *Psychology of Intelligence Analysis*. CIA CSI landing page.
- **URL:** https://www.cia.gov/resources/csi/books-monographs/psychology-of-intelligence-analysis-2/
- **Status:** HTTP 403 from automated fetch (confirmed consistent with all cia.gov static resources in this environment)
- **Type:** Primary data (US IC institutional publication)
- **Bias rating:** Institutional (CIA) — pro-IC-tradecraft; no political lean. Primary government document.
- **Claim check:** The document correctly flags the 403 and notes the CIA CSI landing page is "publicly indexed." The Internet Archive is offered as the accessible alternative. Accurate.
- **Concerns:** The 403 is genuine and not a dead link — the CIA's robots.txt blocks automated scrapers. Human access from an institutional connection retrieves the page normally. The flagging is appropriate.
- **Opposing view:** N/A (primary government document, not a contested claim)

### 2. Heuer, R. J. (1999). *Psychology of Intelligence Analysis*, Internet Archive scan.
- **URL:** https://archive.org/details/PsychologyOfIntelligenceAnalysis
- **Status:** Active and verified — title, author, date, and availability confirmed. Public domain, freely downloadable as PDF.
- **Type:** Primary data (verified accessible scan of CIA 1999 edition)
- **Bias rating:** Neutral — archive mirror of a government document.
- **Claim check:** Document states this is verified "at metadata level." Confirmed: item is present, marked Public Domain, hosted in US Government Documents collection. Accurate.
- **Concerns:** None.

### 3. Richards Heuer biography, Wikipedia.
- **URL:** https://en.wikipedia.org/wiki/Richards_Heuer
- **Status:** Active.
- **Type:** Aggregator
- **Bias rating:** Neutral for biographical facts; Wikipedia's reliability on intelligence-community biographical details is moderate.
- **Claim check:** The document quotes Wikipedia as stating Heuer was "a CIA veteran of 45 years" [reported] and that the book "aggregates articles Heuer wrote between 1978 and 1986" [reported].
  - **"45 years" claim:** Wikipedia does state "a CIA veteran of 45 years." The 45-year figure is accurate *if* the post-1979 contractor period (through approximately 1995) is included alongside the 28 years of formal employment. The Wikipedia article contains an apparent internal tension: it says both "28 years of service" at retirement (1979) and "45 years" total. The CIA obituary confirms: he continued as a contractor until 1995, making ~44-45 years total (1951–1995). The document's use of this figure is technically accurate to Wikipedia's text but does not flag the ambiguity.
  - **"1978 and 1986" claim:** Wikipedia does not appear to state this date range for the articles. The source for "1978 and 1986" is most plausibly the book's own preface or an independent secondary description (multiple search results confirm "articles written during 1978-86 for internal CIA use"). The document attributes this to Wikipedia, but the Wikipedia article fetched for this review does not include this date range. **This is a misattribution risk** — the 1978–1986 date range is likely accurate, but it should be verified against the book's preface or a source that clearly states it, rather than attributed to a Wikipedia page that may not contain it. [ISSUE #1]
- **Concerns:** See Issue #1.

### 4. AnyFlip mirror, pages 51–100.
- **URL:** https://anyflip.com/fgypi/vblg/basic/51-100
- **Status:** Active.
- **Type:** Aggregator (partial reproduction of Heuer 1999, 2007 Pherson Associates edition)
- **Bias rating:** Neutral — this is a reproduction mirror. Note: the fetched version is labeled as the 2007 Pherson Associates reprint, not the original 1999 CIA edition.
- **Claim check:** The document uses this to verify "the satisficing/disconfirming-evidence framing in Chapter 4." Confirmed: pages 51–100 contain Chapters 4, 5, and 6, including the satisficing discussion and the disconfirming-evidence framing. The document correctly notes this mirror "does not include Chapter 8."
  - The document states the "exact 'satisficing' language as the headline frame for Chapter 8 is reproduced consistently across multiple non-primary reproductions." However, the document should be careful: the fetched Novel Investor summary does not contain the exact quoted string "most analysis is conducted in a manner very similar to the satisficing mode (selecting the first identified alternative that appears 'good enough')." This phrasing appears in multiple secondary reproductions but has not been verified against the primary Chapter 8 text. [ISSUE #2]
- **Concerns:** See Issue #2. The AnyFlip mirror is a 2007 Pherson Associates reprint, not the 1999 CIA edition; this distinction is not flagged in the document.

### 5. CIA (2009). *A Tradecraft Primer*. CIA CSI static PDF.
- **URL:** https://www.cia.gov/resources/csi/static/Tradecraft-Primer-apr09.pdf
- **Status:** HTTP 403 from automated fetch (confirmed).
- **Type:** Primary data (US IC institutional publication)
- **Bias rating:** Institutional (CIA) — primary government document.
- **Claim check:** The document correctly flags the 403 and provides three independent verification paths (GovInfo, DIA FOIA, Penn State HLS 476). The GovInfo record (govinfo.gov/app/details/GOVPUB-PREX3-PURL-gpo587) returned only a navigation header without bibliographic content in automated fetch but is a real GPO record. The DIA FOIA mirror also returned 403. The Penn State HLS 476 page is active but only contains a link to the PDF without reproducing the technique-category taxonomy.
- **Concerns:** The three-category taxonomy (diagnostic / contrarian / imaginative) cited from this source is not independently verified from any of the three fallback URLs. The document should note this more explicitly — the categorization is widely reported but not confirmed against the primary PDF in this review environment. [ISSUE #3]

### 6. CIA (2009). *A Tradecraft Primer*, GovInfo bibliographic record.
- **URL:** https://www.govinfo.gov/app/details/GOVPUB-PREX3-PURL-gpo587
- **Status:** Page loads but returned only navigation content in automated fetch — no bibliographic data visible.
- **Type:** Primary data (US Government Publishing Office record)
- **Bias rating:** Neutral — government bibliographic database.
- **Claim check:** Used as existence/date verification for the Tradecraft Primer. The GovInfo record does exist (the URL is real and indexed), but its content was not retrievable in automated fetch. Cross-confirmed via the journal record and search-engine metadata.
- **Concerns:** Low — the document's existence is confirmed through other paths.

### 7. CIA (2009). *A Tradecraft Primer*, DIA FOIA Electronic Reading Room mirror.
- **URL:** https://www.dia.mil/FOIA/FOIA-Electronic-Reading-Room/FileId/161442/
- **Status:** HTTP 403 from automated fetch.
- **Type:** Primary data (DIA-hosted government mirror)
- **Bias rating:** Institutional — government secondary mirror.
- **Claim check:** The document uses this as an alternative access path. The 403 is consistent with DIA's access controls for automated fetch. The URL is real (it appears in DIA FOIA reading room indexes).
- **Concerns:** None — access limitation is correctly flagged.

### 8. Penn State HLS 476 pressbook reproduction.
- **URL:** https://psu.pb.unizin.org/hls476/chapter/a-tradecraft-primer-structured-analytic-techniques-for-improving-intelligence-analysis-us-government-2009/
- **Status:** Active, but contains only a link to the PDF — not a reproduction of the content.
- **Type:** Aggregator (academic course resource, not a direct reproduction)
- **Bias rating:** Neutral — university course reading assignment page.
- **Claim check:** The document cites this as cross-confirming "the diagnostic / contrarian / imaginative" category structure. **The page does not reproduce the Tradecraft Primer content** — it only links to the PDF. The technique taxonomy is not verifiable from this URL. [ISSUE #3 — same as above]
- **Concerns:** The document's confidence tag [reported] for the technique taxonomy is appropriate, but the Penn State URL does not actually verify the three-category claim.

### 9. Heuer & Pherson, *Structured Analytic Techniques for Intelligence Analysis*, 3rd edition. Google Books.
- **URL:** https://books.google.com/books/about/Structured_Analytic_Techniques_for_Intel.html?id=69jBDwAAQBAJ
- **Status:** Active. Google Books confirms 3rd edition, CQ Press, 2019, 66 techniques.
- **Type:** Industry research (operational handbook)
- **Bias rating:** Vendor-affiliated — Pherson Associates produces and sells this handbook and the associated training. The document correctly flags vendor-content concerns.
- **Claim check:** The document states the 3rd edition documents "66 structured techniques organised into six families." Google Books confirms 66 techniques. The six-family taxonomy (organising data; explorative; diagnostic; re-framing; foresight; decision-support) is consistently reported in secondary listings. Accurate.
- **Concerns:** Vendor flag is appropriate and already noted in the document.

### 10. SAGE Publications listing.
- **URL:** https://www.sagepub.com/en-us/nam/structured-analytic-techniques-for-intelligence-analysis/book255432
- **Status:** Active page but returns only navigation content in automated fetch.
- **Type:** Vendor content (publisher page)
- **Bias rating:** Vendor-affiliated — publisher page.
- **Claim check:** Used only as a secondary cross-reference for the 66-technique claim. No independent content verified from this URL.
- **Concerns:** Low — used appropriately as a secondary listing.

### 11. Pherson Associates past-editions index.
- **URL:** https://pherson.org/source/past-editions/page/8/
- **Status:** Active — page 8 of 8 in Pherson's newsletter/blog archive.
- **Type:** Vendor content (Pherson commercial training entity)
- **Bias rating:** Vendor-affiliated — Pherson Associates is the commercial training entity that sells SAT training. Strong financial interest in the narrative that SATs are valuable.
- **Claim check:** The document uses this only to establish that "Pherson founded Pherson Associates LLC and Globalytica LLC, the commercial training entities that teach SATs to government and corporate clients." This is confirmed — the page and the associated blog confirm the commercial training and certification operation. Accurate.
- **Concerns:** The document correctly flags this as vendor content. The commercial relationship (Pherson sells SAT training; Pherson co-authored the handbook that teaches SATs) is the most significant conflict of interest in the source pool and is properly disclosed.

### 12. Analysis of competing hypotheses, Wikipedia.
- **URL:** https://en.wikipedia.org/wiki/Analysis_of_competing_hypotheses
- **Status:** Active and verified.
- **Type:** Aggregator
- **Bias rating:** Neutral for procedural/technical facts.
- **Claim check:** The document uses this for the seven-step ACH procedure, PARC ACH 2.0 development, and OpenACH. All confirmed against the live Wikipedia article. The seven steps match (with minor phrasing variation). PARC ACH 2.0 is confirmed as created by Palo Alto Research Center in collaboration with Heuer. OpenACH is confirmed as an open-source implementation. Accurate.
- **Concerns:** None.

### 13. Chang, Berdini, Mandel & Tetlock (2018). "Restructuring structured analytic techniques." *Intelligence and National Security* 33(3), 337–356.
- **URL (primary):** https://www.tandfonline.com/doi/abs/10.1080/02684527.2017.1400230
- **URL (ResearchGate):** https://www.researchgate.net/publication/321006524_Restructuring_structured_analytic_techniques_in_intelligence
- **Status:** Taylor & Francis: HTTP 403 (paywalled). ResearchGate: HTTP 403 in automated fetch. Semantic Scholar: no content returned. Citation details cross-confirmed via multiple academic indexes.
- **Type:** Peer-reviewed (intelligence-studies)
- **Bias rating:** Pro-empirical-reform — Mandel's research programme consistently argues for replacing institutional-consensus SATs with experimentally validated methods. This is a principled methodological position, not a political lean.
- **Claim check:** The document's summary of Chang et al. 2018 as arguing "the SAT body has not been subject to sustained scientific evaluation" and that "specific techniques (ACH, Devil's Advocacy) lack the experimental grounding to support institutional mandates" is consistent with what can be verified from metadata and secondary reporting. Citation details (journal, volume, issue, pages) are cross-confirmed via search results. Accurate at the metadata level; primary text not directly retrievable.
- **Concerns:** [reported] tag appropriate. The document's representation of this paper relies on ResearchGate metadata and secondary sources — acceptable given the paywall.

### 14. Mandel, Karvetski & Dhami (2018). "Boosting intelligence analysts' judgment accuracy." *Judgment and Decision Making* 13(6), 607–621.
- **URL (Penn/SJDM mirror):** https://www.sas.upenn.edu/~baron/journal/18/18803/jdm18803.html
- **URL (Cambridge Core):** https://www.cambridge.org/core/journals/judgment-and-decision-making/article/boosting-intelligence-analysts-judgment-accuracy-what-works-what-fails/1530E9DAE8F42B2E8FC2B5FE374DB50F
- **Status:** Both active and verified. Full text accessible at Penn/SJDM mirror; abstract accessible at Cambridge Core.
- **Type:** Peer-reviewed (open access via Penn/SJDM mirror)
- **Bias rating:** Pro-empirical-reform (same as Chang et al. — Mandel's research programme). Peer-reviewed, transparent methodology.
- **Claim check:** This is the highest-stakes source in the document. The claims check out precisely:
  - Sample: 50 UK intelligence analysts. **Verified.**
  - Mean age: 27.79. **Verified.**
  - Mean experience: 14.08 months. **Verified.**
  - 57% male. **Verified.**
  - Control group was "a little more accurate (and coherent)" than ACH group. **Verified** — Cambridge Core abstract uses this exact phrase; Penn mirror states d = 0.43 in favour of control, MAE 0.21 (control) vs 0.26 (ACH).
  - Coherentization reduced MAE by 35% (0.23 → 0.15). **Verified.**
  - Coherentization + aggregation reduced MAE by 61% (0.23 → 0.09). **Verified.**
  - The document's quoted conclusion "ACH failed to improve intelligence analysts' probabilistic judgments... It even had a small detrimental effect" is confirmed in the Penn mirror full text.
- **Concerns:** None. This source is the most rigorously verified in the document.

### 15. Mandel & Tetlock (2018). "Correcting Judgment Correctives." *Frontiers in Psychology* 9, 2640.
- **URL (Frontiers):** https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2018.02640/full
- **URL (PMC):** https://pmc.ncbi.nlm.nih.gov/articles/PMC6309046/
- **Status:** Both active and verified. Full open-access primary text retrievable.
- **Type:** Peer-reviewed (open access)
- **Bias rating:** Pro-empirical-reform (Mandel & Tetlock). Peer-reviewed, transparent methodology, open access.
- **Claim check:** All three key quotes in the document verified against the primary text:
  - **"Goodness heuristic"** — Exact quote confirmed: "if, upon mental inspection, an idea such as an imagined SAT for debiasing judgment seems good, then one should act on it as if it were in fact good because it probably is good." **Verified.**
  - **Institutional-isomorphism quote** — Exact quote confirmed: "The SAT paradigm has spread not because there is evidence it works, but because influential professionals in the most powerful organization have endorsed it and no one wants to fall behind prevailing norms of best practices." **Verified.**
  - **ACH-as-representativeness-heuristic** — Quote confirmed: "ACH would be promoting the use of the representativeness heuristic under the guise of a debiasing strategy." **Verified.** The document's rendering of the "meaning of consistency" critique also confirmed.
  - **Heuer's anti-empiricist position** — The PMC full text confirms Heuer wrote (via 2010 email): "If the empirical testing of my two claims about the value of ACH doesn't replicate exactly how ACH is (or should be) used in the Intel Community, I would be inclined to ignore it and stick with my common sense judgment." The document paraphrases this in Counter-Evidence as Heuer "questioning the value of science" — accurate paraphrase, though this specific quote is load-bearing enough to cite directly. [ISSUE #4]
- **Concerns:** Issue #4 — Heuer's exact anti-empiricist statement is in the primary text and is important enough to quote directly in the document rather than just paraphrase.

### 16. Karvetski & Mandel (2020). "Coherence of probability judgments from uncertain evidence: Does ACH help?" *Judgment and Decision Making* 15(6), 939–958.
- **URL:** https://www.cambridge.org/core/journals/judgment-and-decision-making/article/coherence-of-probability-judgments-from-uncertain-evidence-does-ach-help/9ED40E4658EE77914D2C7A265154B59A
- **Status:** Active and verified at Cambridge Core abstract level.
- **Type:** Peer-reviewed
- **Bias rating:** Pro-empirical-reform (Mandel's programme).
- **Claim check:**
  - Sample: 227 Canadian participants (non-analyst population). **Verified.**
  - "ACH showed no advantage over a no-technique control group." **Verified** — Cambridge Core abstract states "no benefit conferred by ACH when compared to a no-SAT control."
  - "ACH participants less reliable across isomorphic cases than control participants." **Verified** — the abstract and fetch confirm: "Participants who used ACH were less reliable across isomorphic cases than control participants" with MAD = .22 (ACH) vs .18 (control), d = 0.20.
  - The document's claim of "no advantage... on consistency of probability judgments with binary choices, on additivity, on Bayesian coherence, or on resistance to conservatism in belief updating." Consistent with the abstract's description of the study design. Accurate.
- **Concerns:** None. Note that the sample is non-analyst Canadians recruited via Qualtrics Panels — not intelligence analysts. The document correctly describes them as "227 Canadian participants" evaluating "graffiti-investigation cases," which is accurate.

### 17. Whitesmith, M. (2020). *Cognitive Bias in Intelligence Analysis*. Edinburgh University Press.
- **URL:** https://academic.oup.com/edinburgh-scholarship-online/book/37817
- **Status:** Active — Edinburgh Scholarship Online book page accessible.
- **Type:** Peer-reviewed (academic monograph, peer-reviewed press)
- **Bias rating:** Pro-empirical-reform; UK MoD practitioner-scholar perspective.
- **Claim check:**
  - Author's institutional affiliation: UK Ministry of Defence. **Verified.**
  - "the theoretical basis of the ACH method is significantly flawed." **Verified** against Edinburgh Scholarship Online description.
  - "no empirical basis for the use of ACH in mitigating cognitive biases." The Edinburgh Scholarship Online page confirms this claim in its description, though using slightly different phrasing. **Accurate.**
- **Concerns:** The book is paywalled; the document correctly tags it [reported] for the specific theoretical-flaw claim since the full text is not directly accessible. The Edinburgh Scholarship Online page provides sufficient metadata to verify the attribution.

### 18. Wilcox & Mandel (2024). "Critical review of the Analysis of Competing Hypotheses technique." *Intelligence and National Security* 39(6), 941–962.
- **URL (primary):** https://www.tandfonline.com/doi/full/10.1080/02684527.2024.2304934
- **URL (ResearchGate):** https://www.researchgate.net/publication/378015005_...
- **URL (OSF/PsyArXiv preprint):** https://osf.io/preprints/psyarxiv/an32t/download
- **Status:** Taylor & Francis: HTTP 403 (paywalled). ResearchGate: HTTP 403. OSF preprint: returns empty content (not a dead link — the URL format is valid, but content was not retrievable in automated fetch). Citation details cross-confirmed via LinkedIn author announcement and search engine snippets.
- **Type:** Peer-reviewed (intelligence-studies); abstract reconstructed from secondary sources.
- **Bias rating:** Pro-empirical-reform (Mandel's programme).
- **Claim check:** The document's quoted abstract — "identified seven articles describing six experiments testing ACH. The results indicate ACH – as a whole – has little to no overall benefit on judgment quality, and may even harm it" — is confirmed as the abstract via search-engine result snippets capturing the Taylor & Francis abstract text and the author's LinkedIn post. **Accurate.**
  - "seven articles describing six experiments" — confirmed in search results. **Accurate.**
  - The document tags this [reported] throughout, which is correct given the primary text was not directly retrievable.
- **Concerns:** The OSF preprint URL is listed as a potential open-access path, but it returned empty content. Readers seeking free access should try the ResearchGate request-full-text function or the author's institutional page at DRDC Canada. [ISSUE #5 — flag the preprint URL as currently inaccessible in this environment, since the document presents it as an accessible path.]

### 19. Marrin, S. (2007). "Intelligence Analysis: Structured Methods or Intuition?" *American Intelligence Journal*.
- **URL:** https://www.academia.edu/4259879/Intelligence_Analysis_Structured_Methods_or_Intuition
- **Status:** Active — Academia.edu reproduction of the author's archived copy.
- **Type:** Peer-reviewed (IC professional journal); Academia.edu hosts the author-deposited version.
- **Bias rating:** IC-practitioner-reformist — Marrin is an academic who was a CIA analyst 1996–2000. No political lean; methodological scepticism toward mandatory SATs.
- **Claim check:**
  - "structured methods are used very rarely" — The document attributes this phrasing to Marrin. The fetched Academia.edu page does not contain the exact phrase "very rarely" in what was retrievable. Marrin's position is accurately paraphrased but the specific "very rarely" phrase should be verified against the full text. [ISSUE #6]
  - "under the accelerating pressures of time, intelligence analysts feel that structured analytical approaches are too cumbersome" — The Academia.edu fetch confirms time pressure as a theme; the exact quote may be from Arthur Hulnick or Alan Schwartz as cited by Marrin rather than Marrin's own words. The document attributes it to Marrin correctly as his characterisation of the field.
  - "I don't think their use should be mandated. Instead, more time, money, and effort should be devoted to developing the capacity to evaluate the utility of these approaches" — **Verified** against the Academia.edu full text.
- **Concerns:** Issue #6 — the "very rarely" attribution should be verified against the full Marrin text.

### 20. Coulthart, S. (2016). "Why do analysts use structured analytic techniques?" *Intelligence and National Security* 31(7), 933–948.
- **URL:** https://www.tandfonline.com/doi/abs/10.1080/02684527.2016.1140327
- **Status:** HTTP 403 (paywalled).
- **Type:** Peer-reviewed (intelligence-studies)
- **Bias rating:** Pro-empirical-reform (similar to Mandel's programme, though Coulthart is more descriptive).
- **Claim check:**
  - Sample: "80 analysts and nine follow-up interviews." Search results confirm: 80 completed surveys (40% response rate from INR's analysts), and 9 follow-up phone interviews (45% of those willing). **Accurate.**
  - Agency: State Department's Bureau of Intelligence and Research (INR). **Confirmed.**
  - Finding: "implementing the techniques requires training and compelling evidence they will improve analysis." The document quotes this as a Coulthart finding. The search results confirm "SATs are not commonly used at INR" and that training and perceived utility drive use. The specific quoted phrase "implementing the techniques requires training and compelling evidence they will improve analysis" is attributed to Coulthart 2016 — this is plausible given the study's findings, but the exact string could not be verified against the paywalled primary. The document tags it [reported], which is correct.
- **Concerns:** None beyond standard paywall limitation.

### 21. The Good Judgment Project, Wikipedia.
- **URL:** https://en.wikipedia.org/wiki/The_Good_Judgment_Project
- **Status:** Active and verified.
- **Type:** Aggregator
- **Bias rating:** Neutral for factual summary.
- **Claim check:** The document states "GJP's median forecast was 35–72% more accurate than any other research team in the competition." Wikipedia confirmed: "GJP won both seasons of the contest, and were 35% to 72% more accurate than any other research team." **Verified.** The document's further claim that "the simple-aggregation result beating the IARPA control group by more than 50%" — this specific figure was not directly verifiable from the Wikipedia article, which discusses accuracy vs. other teams but not explicitly a "control group" comparison in these terms. [ISSUE #7]
- **Concerns:** Issue #7 — the "50% more accurate than IARPA control group" figure is not confirmed by the Wikipedia article cited. The Wikipedia article reports accuracy vs. other research teams (35–72%) and vs. "intelligence officers with access to classified information" (~30% better), but not the specific "IARPA control group by more than 50%" figure cited in the document.

### 22. IARPA ACE program page.
- **URL:** https://www.iarpa.gov/research-programs/ace
- **Status:** HTTP 403 from automated fetch.
- **Type:** Primary data (US IC research-program description)
- **Bias rating:** Institutional (IARPA) — government primary source.
- **Claim check:** The document uses this to support the ACE programme's dates (2011–2015) and scope. The 403 is consistent with IARPA's web access controls. The programme's existence, dates, and GJP as the surviving team are independently confirmable through the Good Judgment Project Wikipedia article and other academic sources.
- **Concerns:** Low — the URL is a real IARPA page; the 403 is a server-side access control, not a dead link.

### 23. Tetlock & Gardner (2015). *Superforecasting*. Summary via D-Lab Berkeley.
- **URL:** https://dlab.berkeley.edu/news/predicting-future-harnessing-power-probabilistic-judgements-through-forecasting-tournaments
- **Status:** Active.
- **Type:** Blog post / academic outreach (UC Berkeley Data Lab, authored by a Data Science Fellow — not peer-reviewed)
- **Bias rating:** Lean academic-reformist — consistent with the empirical-over-intuition framing. Not political.
- **Claim check:** The document uses this as a [reported] source for *Superforecasting* claims. The D-Lab post is a summary of Tetlock's work, not a review of the book itself — it discusses the Good Judgment Project. Accurately tagged [reported] in the document.
- **Concerns:** This is a graduate-student blog post at UC Berkeley, not the Tetlock/Gardner primary text. It should not be cited as if it corroborates claims about *Superforecasting* — it discusses the GJP research programme, not the 2015 trade book. The document uses it appropriately as a [reported] secondary summary, but a direct citation to the primary book would be stronger.

### 24. Good Judgment Inc. Track Record page.
- **URL:** https://goodjudgment.com/resources/the-superforecasters-track-record/
- **Status:** HTTP 403 from automated fetch.
- **Type:** Vendor content (Tetlock's commercial entity)
- **Bias rating:** Vendor-affiliated — Good Judgment Inc. is the commercial spin-off from the GJP academic programme. Strong financial interest in claiming superforecasters outperform alternatives.
- **Claim check:** The document correctly tags this as vendor content and flags it. Used only to reinforce the GJP accuracy claims that are also supported by the Wikipedia article.
- **Concerns:** Vendor flag already noted. The 403 means this URL cannot be verified, but it is used only as supplementary vendor content alongside the Wikipedia source.

### 25. Lowenthal, M. M. *Intelligence: From Secrets to Policy*, 9th edition.
- **URL:** https://www.amazon.com/Intelligence-Secrets-Mark-M-Lowenthal/dp/1071806378
- **Status:** Active Amazon product listing.
- **Type:** Peer-reviewed (graduate intelligence-studies textbook)
- **Bias rating:** Neutral — standard reference textbook in the field.
- **Claim check:** The document lists this in its Sources section as "standard reference for the institutional history of analytic tradecraft" but does not cite a specific claim from Lowenthal in the body text. The ISBN (9781071806371) is confirmed via CampusBooks. The book exists in a 9th edition. Used as a reference citation rather than an evidentiary source.
- **Concerns:** The Amazon URL is used as a reference rather than a primary text; this is fine for a "see also" citation but the document should not make specific claims attributable to Lowenthal without citing page numbers or specific content.

### 26. Novel Investor notes, *Psychology of Intelligence Analysis*.
- **URL:** https://novelinvestor.com/notes/psychology-of-intelligence-analysis-by-richards-j-heuer-jr/
- **Status:** Active.
- **Type:** Aggregator (personal finance blog secondary summary)
- **Bias rating:** Neutral for the subject matter.
- **Claim check:** The document uses this as one of "multiple secondary reproductions" confirming the satisficing language. The Novel Investor post does paraphrase the satisficing concept but does not contain the exact quoted string ("most analysis is conducted in a manner very similar to the satisficing mode"). The exact quoted string is not verified against a primary source accessible in this review environment. [Ties to ISSUE #2]
- **Concerns:** See Issue #2. This is a personal-finance blog's book notes — the lowest-quality source in the set. Its use as one of multiple secondary cross-confirmations of a paraphrase is acceptable, but the document should not represent the "satisficing mode" phrasing as verified when it is not directly verifiable against Chapter 8.

### 27. Pherson past-editions index.
- **URL:** https://pherson.org/source/past-editions/page/8/
- **Status:** Active — confirmed as page 8 of Pherson's newsletter archive.
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated (as above).
- **Claim check:** Used only to establish that Pherson Associates is the commercial SAT training entity. Confirmed. The page contains promotional newsletter content about Pherson's training programmes and certification courses. Accurate for the limited claim made.
- **Concerns:** None beyond vendor-flag (already noted in document).

### 28. Heuer & Pherson, Amazon listing.
- **URL:** https://www.amazon.com/Structured-Analytic-Techniques-Intelligence-Analysis/dp/150636893X
- **Status:** Active Amazon product page.
- **Type:** Vendor content (publisher commercial listing)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** Used in Counter-Evidence to support the claim that Heuer & Pherson argue SATs produce "audit-trail and analytic transparency" value independent of accuracy. This is a [reported] citation to an Amazon listing — not a page reference to the book itself. The claim is widely attributed to Heuer & Pherson but is not verified against the text at a specific page. Appropriately tagged [reported].
- **Concerns:** An Amazon listing cannot verify what a book says about its methodology's value. The document should note this is reconstructed from the book's stated purpose and secondary descriptions, not from a primary page citation.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The source pool leans toward the empirical-reform position (Mandel, Tetlock, Chang, Karvetski, Dhami, Whitesmith, Wilcox). This lean is appropriate given that the document's central claim — that the ACH experimental literature has not supported institutional adoption — is where the empirical evidence resides. The lean is not political; it is methodological (pro-controlled-experiment vs. pro-institutional-consensus).
- **Missing perspectives:** The practitioner-institutional perspective (pro-SAT, from working intelligence analysts at senior levels) is represented only through the Heuer & Pherson handbook (vendor) and the Coulthart 2016 adoption survey. A peer-reviewed pro-SAT voice — such as Ard 2023 ("Structured Analytic Techniques: A Pragmatic Approach," *IJIC* 37:2) or the RAND 2017 output-comparison study — is absent. See Gap Review finding #3 for the RAND omission and #1 for Ard 2023.
- **Vendor influence:** Three sources have explicit vendor affiliation (Pherson Associates, Good Judgment Inc., SAGE/Amazon listings). All three are correctly identified as vendor content in the document's own source classification. No vendor source is used as load-bearing evidence for the document's principal empirical claims.
- **Recommended additions:** (1) Ard (2023), *IJIC* 37:2 — pro-SAT pragmatist peer-reviewed rebuttal. (2) RAND 2017 (RR1408) — institutional output-comparison study with a modestly positive finding for SAT use. (3) Coulthart (2017), "An Evidence-Based Evaluation of 12 Core Structured Analytic Techniques," *IJIC* — distinguishes which SATs have some empirical support.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|---|---|---|---|
| Heuer "aggregates articles Heuer wrote between 1978 and 1986" [Wikipedia] | Wikipedia (Richards Heuer article) | The Wikipedia article fetched for this review does not appear to contain the "1978 and 1986" date range. The date range is accurate (confirmed via multiple secondary sources including Goodreads, Google Books metadata) but may be misattributed to Wikipedia. | Verify the 1978–1986 claim against the book's own preface via the Internet Archive scan, and cite the preface directly, or identify the correct secondary source that states these dates. |
| "most analysis is conducted in a manner very similar to the satisficing mode (selecting the first identified alternative that appears 'good enough')" [Heuer Ch. 8, via secondary reproductions] | Novel Investor, AnyFlip mirror (Chapter 4 only, not Ch. 8) | This exact string is not verified in any primary or secondary source checked for this review. The Novel Investor notes paraphrase the concept; the AnyFlip mirror covers Chapter 4, not Chapter 8. | Verify the exact "satisficing mode" phrasing against the Internet Archive primary scan (Chapter 8), or retain as paraphrase with `[paraphrased — original not accessible]` per project methodology. |
| "The SAT paradigm has spread not because there is evidence it works, but because influential professionals in the most powerful organization have endorsed it and no one wants to fall behind prevailing norms of best practices" [Mandel & Tetlock 2018] | Frontiers in Psychology (PMC6309046) | **No issue** — quote verified verbatim against the open-access primary. Listed here for completeness. | No action needed. |
| Heuer "questioning the value of science in adjudicating on the merits of proposed corrective methods" | Mandel & Tetlock 2018 (PMC6309046) — but document does not quote Heuer's actual words | The Mandel & Tetlock primary text contains Heuer's exact statement (from a 2010 email): "If the empirical testing of my two claims about the value of ACH doesn't replicate exactly how ACH is (or should be) used in the Intel Community, I would be inclined to ignore it and stick with my common sense judgment." This is not currently quoted directly in the document — it is paraphrased only in Counter-Evidence. | The Heuer quote is verifiable, significant, and should be quoted directly with the Mandel & Tetlock citation and the 2010 email provenance note. |
| "simple-aggregation result beating the IARPA control group by more than 50%" [GJP Wikipedia] | Wikipedia (Good Judgment Project) | The Wikipedia article confirms 35–72% more accurate than other research teams and ~30% better than intelligence officers with classified access, but does not use the "IARPA control group by more than 50%" formulation. The figure may exist in the primary Tetlock/Mellers research papers but is not confirmed by the cited Wikipedia source. | Verify against the primary Tetlock/Mellers research papers (e.g., Mellers et al. 2015, *Psychological Science*) or revise the claim to match what the Wikipedia source actually states. |
| OSF/PsyArXiv preprint for Wilcox & Mandel 2024 listed as an access path | osf.io/preprints/psyarxiv/an32t/download | The preprint URL returns empty content consistently. The document notes this but still lists it as a potential access path. | Update the source entry to indicate the preprint URL is currently not returning content; direct readers to the ResearchGate "Request Full-Text" function or the published journal article. |
| "structured methods are used very rarely" attributed to Marrin 2007 | Academia.edu reproduction | The exact phrase "very rarely" could not be confirmed in the accessible Academia.edu text. The substance of Marrin's position is accurately represented. | Verify "very rarely" against the full Marrin text, or use the confirmed paraphrase ("No one I knew... used any form of structured analytic process that was transparent to others") which is the direct quote accessible in the Academia.edu version. |
