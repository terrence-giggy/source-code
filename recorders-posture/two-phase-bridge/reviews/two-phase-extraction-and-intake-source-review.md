# Source Review: The Recorder's Posture: The Two-Phase Bridge: Reason Freely, Then Structure

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/two-phase-bridge/2026-05-22-two-phase-extraction-and-intake.md`
**Total sources cited:** 31 (unique URLs in Sources section + inline-only citations)
**Sources verified:** 28
**Issues found:** 9

---

## Summary

The document is well-sourced overall. All primary research papers (PARSE, MetaGPT, Tam et al., Sackett 2022) are real, correctly identified by venue, and the numerical claims extracted from them are largely accurate. The two material source issues are: (1) the document claims the "down draft / up draft / dental draft" passage appears in the University of Kentucky PDF it cites, but that PDF's text is not machine-readable — the quote is real and verifiable from other sources, but the specific cited URL cannot be confirmed as the carrier; and (2) the Zinsser quote "First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land" does not appear in the Shortform article cited. The Schmidt & Hunter 1998 source is cited via a secondary summary that returned 404 (dead link), though the claim it supports (ρ = .51 structured / .38 unstructured) is independently confirmed. A significant finding for the fact review: PARSE's author affiliations are Amazon (RBS Tech Sciences, Amazon) — the document says "The author affiliations are not stated on the arXiv abstract page" — but the Amazon Science publication page and ACL Anthology confirm all four authors are Amazon researchers. This is relevant to the vendor-content flag the project methodology requires.

---

## Source-by-Source Review

### 1. PARSE: LLM Driven Schema Optimization for Reliable Entity Extraction (arXiv:2510.08623)
- **URL:** https://arxiv.org/abs/2510.08623
- **Status:** Active
- **Type:** Peer-reviewed (EMNLP 2025 Industry Track)
- **Bias rating:** Pro-industry — Amazon-affiliated researchers (confirmed via Amazon Science publication page); EMNLP industry track is practitioner-facing, not archival research. The document itself notes the industry-track status, which is accurate.
- **Claim check:** The document's numerical claims from the abstract are accurate: "up to 64.7% improvement in extraction accuracy on SWDE," "10% average improvement across models," "92% reduction in extraction errors within first retry." The SWDE per-model gains (Claude 3.7: +68.64 pp, Claude 3.5 Sonnet V2: +67.29 pp, Claude 3.5 Haiku: +66.67 pp) are confirmed via the HTML rendering. The SGD Claude 3.7 gain of +1.9 pp is confirmed. The mechanism description — ARCHITECT (schema optimization) + SCOPE (reflection-based extraction) — is accurate. The document correctly notes the paper does not describe its mechanism as "reason freely then structure."
- **Concerns:** The document states "The author affiliations are not stated on the arXiv abstract page that was fetched." This is true of the arXiv page alone, but the Amazon Science publication page (https://www.amazon.science/publications/parse-llm-driven-schema-optimization-for-reliable-entity-extraction) and the ACL Anthology PDF confirm all four authors (Shrimal, Jain, Chowdhury, Yenigalla) are affiliated with **RBS Tech Sciences, Amazon**. The document should flag PARSE as **vendor-affiliated content** — an Amazon team publishing a paper that validates an architecture Amazon would use in its own products. This does not invalidate the results, but the project methodology requires vendor-content flags.
- **Opposing view:** The constrained-decoding / structured-output community (Outlines, XGrammar, llguidance) argues that schema-aware decoding achieves structure benefits without a two-phase split, as documented in arXiv:2501.10868 (JSONSchemaBench). The document addresses this in Counter-Evidence #3.

### 2. PARSE arXiv HTML rendering (arXiv:2510.08623v1)
- **URL:** https://arxiv.org/html/2510.08623v1
- **Status:** Active
- **Type:** Peer-reviewed (same paper, HTML rendering)
- **Bias rating:** Same as above — Amazon-affiliated
- **Claim check:** Per-dataset, per-model table values confirmed against the HTML rendering. SGD Claude 3.7 Sonnet: baseline 92.3% → SCOPE 94.8% (document says 94.2% — see Flagged Claims). SWDE, SGD, and Retail-Conv figures otherwise match the document's table.
- **Concerns:** Minor discrepancy on SGD / Claude 3.7 Sonnet SCOPE accuracy: the document's table says 94.2%; the HTML rendering accessed during this review shows 94.8%. This needs fact-review verification.

### 3. MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework (arXiv:2308.00352)
- **URL:** https://arxiv.org/abs/2308.00352
- **Status:** Active
- **Type:** Peer-reviewed (ICLR 2024 oral — confirmed via https://iclr.cc/virtual/2024/oral/19756)
- **Bias rating:** Center — academic multi-institution collaboration; no obvious institutional lean
- **Claim check:** The SoftwareDev benchmark results are confirmed: MetaGPT executability 3.75 vs. ChatDev 2.25; running time 541 s vs. 762 s; human revision cost 0.83 vs. 2.5. The executability rubric is confirmed as a 1–4 scale ("'1' is for non-functional, '2' for runnable but imperfect, '3' for nearly perfect, and '4' for flawless code"). The document's rubric description ("1 signifies complete failure, 2 denotes executable code, 3 represents largely satisfying expected workflow, and 4 indicates a perfect match with expectations") paraphrases the scale accurately.
- **Concerns:** The document notes a "3.9 figure from search results" as `[contested]` vs. the 3.75 head-to-head figure. The 3.75 figure is the correct one for the ChatDev head-to-head comparison; the 3.9 may be a different average. The document handles this correctly by flagging the discrepancy.

### 4. MetaGPT arXiv HTML v6 (arXiv:2308.00352v6)
- **URL:** https://arxiv.org/html/2308.00352v6
- **Status:** Active
- **Type:** Peer-reviewed (same paper, HTML rendering)
- **Bias rating:** Center
- **Claim check:** The "agents communicate through documents and diagrams" quote and the "shared message pool" quote are attributed to this HTML rendering and tagged `[reported — quote attributed to HTML rendering; not separately verified against PDF]`. The executability table is confirmed. The role taxonomy (Product Manager, Architect, Project Manager, Engineer, QA Engineer) is confirmed.
- **Concerns:** The two quotes from the HTML rendering tagged `[reported]` are paraphrases of the published paper's content, not verbatim quotes from accessible text. This is correctly tagged in the document.

### 5. ICLR 2024 MetaGPT oral page
- **URL:** https://iclr.cc/virtual/2024/oral/19756
- **Status:** Active
- **Type:** Conference venue confirmation
- **Bias rating:** Center — academic conference
- **Claim check:** MetaGPT confirmed as ICLR 2024 oral presentation (top 1.2% of accepted papers). Correct.
- **Concerns:** None.

### 6. Let Me Speak Freely? (Tam et al., arXiv:2408.02442)
- **URL:** https://arxiv.org/abs/2408.02442
- **Status:** Active
- **Type:** Peer-reviewed (EMNLP 2024 Industry Track — confirmed via ACL Anthology)
- **Bias rating:** Center — academic (National Taiwan University); no apparent institutional lean
- **Claim check:** The document quotes "a significant decline in LLMs reasoning abilities under format restrictions" and "stricter format constraints generally lead to greater performance degradation in reasoning tasks" — both verified directly from the fetched abstract.
- **Concerns:** None on the primary paper itself.

### 7. ACL Anthology: Tam et al. 2024
- **URL:** https://aclanthology.org/2024.emnlp-industry.91/
- **Status:** Active
- **Type:** Peer-reviewed (venue confirmation)
- **Bias rating:** Center
- **Claim check:** Confirmed: paper is at EMNLP 2024 Industry Track, title and authors match.
- **Concerns:** None.

### 8. "Beyond JSON" write-up of Tam et al. (Hannecke, Medium)
- **URL:** https://medium.com/@michael.hannecke/beyond-json-picking-the-right-format-for-llm-pipelines-b65f15f77f7d
- **Status:** Active
- **Type:** Opinion (practitioner blog, December 2025) — correctly classified in document
- **Bias rating:** Pro-market — author's own empirical comparison (TOON format vs. standard JSON) gives ~5.6 pp improvement in author's testing, though framed as supporting the Tam et al. narrative
- **Claim check:** The document cites this as the source for "10–15% performance degradation when models were locked into JSON-mode compared to free-form generation followed by structured conversion." The Medium article states this figure but presents it as a paraphrase of Tam et al., not a number from the article's own testing. The 10–15% figure is not directly from the Tam et al. paper's abstract or confirmed from the paper's tables; it is a secondary paraphrase. The document tags this `[reported — secondary; primary table not extracted in this research]`, which is the correct tag.
- **Concerns:** Low. The tag is honest. But the 10–15% figure is a secondary-source paraphrase of the primary paper's results — the primary paper's actual degradation magnitude should be checked against the paper's tables for fact review.

### 9. Lamott, *Bird by Bird*, "Shitty First Drafts" (University of Kentucky PDF)
- **URL:** https://wrd.as.uky.edu/sites/default/files/1-Shitty%20First%20Drafts.pdf
- **Status:** Active (PDF loads; content is image-compressed and not fully machine-readable)
- **Type:** Primary (book excerpt)
- **Bias rating:** Center — literary craft; no political lean
- **Claim check:** The document quotes: "A friend of hers says that the first draft is the down draft — you just get it down. The second draft is the up draft — you fix it up. You try to say what you have to say more accurately. And the third draft is the dental draft, where you check every tooth, to see if it's loose or cramped or decayed, or even, God help us, healthy." This exact passage is confirmed as a real Lamott quote via independent WebSearch (Goodreads, multiple writing blogs citing the published book). **However, the specific UKY PDF cannot be confirmed to contain this text** because the PDF is image-compressed and the WebFetch tool cannot extract readable text from it. A second PDF at EMU (emu.edu) is also unreadable via binary fetch. The quote is real and widely confirmed from the published book; the citation URL cannot be verified as containing the passage.
- **Concerns:** The document tags the quote `[verified — fetched chapter PDF; quote present]`. This `[verified]` tag overstates the actual verification status — the PDF was fetched but the text was not extractable. The quote should be tagged `[reported — quote is confirmed widely in secondary sources citing the published book; the cited PDF's text could not be extracted for verbatim verification]`. This is a minor integrity issue given the quote is authentic.

### 10. Lamott, *Bird by Bird* (UIUC mirror PDF)
- **URL:** https://publish.illinois.edu/marylucillehays/files/2014/07/Lamott_Bird-by-Bird-1.pdf
- **Status:** Active (PDF loads; same binary/image-compressed format)
- **Type:** Primary (book excerpt)
- **Bias rating:** Center
- **Claim check:** Same issue as UKY PDF — binary content, text not extractable. Functions as a backup citation for the same chapter.
- **Concerns:** Same as source 9.

### 11. Zinsser, *On Writing Well* — Archbee book review
- **URL:** https://www.archbee.com/blog/book-review-william-zinssers-on-writing-well
- **Status:** Active
- **Type:** Secondary summary — correctly classified in document
- **Bias rating:** Center — tech documentation company blog; no political lean; the company makes documentation tools which creates mild vendor alignment with "structured writing matters" narratives
- **Claim check:** The document cites this for: "Most rewriting consists of reshaping and tightening and refining the raw material you wrote on your first try." The Archbee page does not contain this quote verbatim — it summarizes Zinsser's views without direct quotation. The document correctly tags this `[reported — secondary summary; *On Writing Well* primary text not directly fetched in this research]`.
- **Concerns:** None — correctly tagged as secondary.

### 12. Zinsser, *On Writing Well* — Shortform
- **URL:** https://www.shortform.com/blog/writing-a-second-draft/
- **Status:** Active
- **Type:** Secondary summary — correctly classified in document
- **Bias rating:** Center — Shortform is a book summary service; mild vendor lean toward "reading summaries is fine"
- **Claim check:** The document cites this for the quote: "First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land." **This quote does not appear on the fetched Shortform page.** The page discusses Zinsser's views on rewriting generally but does not contain this specific formulation. The quote may be a paraphrase of Zinsser's general argument rather than a verbatim Shortform quote, or it may be from a different Shortform page. The document tags this `[reported — secondary summary]`, which is appropriate, but the specific formulation cited is not verifiable from the cited URL.
- **Concerns:** Medium — the cited URL does not contain the attributed text. This should be flagged for fact review as a potential misquote-of-a-secondary-source.

### 13. Roy Peter Clark, "12 Basics of Interviewing, Listening and Note-Taking," Poynter 2015
- **URL:** https://www.poynter.org/reporting-editing/2015/12-basics-of-interviewing-listening-and-note-taking/
- **Status:** Active
- **Type:** Journalism / industry training — correctly classified
- **Bias rating:** Center — Poynter Institute is a journalism education nonprofit; no detectable political lean
- **Claim check:** The document paraphrases: "as soon as you can after the interview, look at your notes. Fill them out from memory. Type them out." The Poynter article (tip #7) states exactly: "As soon as you can after the interview, look at your notes. Fill them out from memory. Type them out on a data sheet so you can get at them more easily." The paraphrase is accurate. Tagged `[verified — paraphrased from fetched source]`, which is correct.
- **Concerns:** None.

### 14. Schmidt & Hunter 1998 summary (First Personnel PDF)
- **URL:** https://firstpersonnel.org/wp-content/uploads/2013/10/Summary-Schmidt-Hunter-1998.pdf
- **Status:** DEAD LINK (HTTP 404)
- **Type:** Secondary summary of peer-reviewed primary
- **Bias rating:** N/A (inaccessible)
- **Claim check:** The document cites this as secondary support for ρ = .51 structured / .38 unstructured. The underlying Schmidt & Hunter 1998 *Psychological Bulletin* 124(2): 262–274 claim is independently confirmed via WebSearch and multiple academic databases — the ρ = .51 / .38 figures are real and appear in the original paper. The claim is accurate despite the dead link.
- **Concerns:** The cited URL returns 404. A working alternative: https://firstpersonnel.com.au/wp-content/uploads/2013/10/Summary-Schmidt-Hunter-1998.pdf (Australian domain version). The dead link should be updated in the document.

### 15. APR Testing Services summary, Schmidt & Hunter 1998
- **URL:** https://aprtestingservice.com/testing/testdetail.php?testname=SchmidtHunter1998
- **Status:** Active
- **Type:** Secondary — continuing education course listing
- **Bias rating:** Lean industry — commercial HR testing provider; minor institutional interest in structured testing
- **Claim check:** The page confirms Schmidt & Hunter 1998 findings. It reports "GMA plus a structured interview (mean validity .63)" as the combined validity figure, not the standalone structured-interview figure. The document correctly cites this only as a secondary source for the general claim.
- **Concerns:** Low — the page confirms the paper exists and its general claims; the standalone structured-interview validity figures (.51 / .38) are confirmed by independent search.

### 16. Sackett et al. 2022 (PubMed)
- **URL:** https://pubmed.ncbi.nlm.nih.gov/34968080/
- **Status:** Active
- **Type:** Peer-reviewed (Journal of Applied Psychology, 2022)
- **Bias rating:** Center — academic, multi-institution
- **Claim check:** Confirmed: Sackett, Zhang, Berry, Lievens; Journal of Applied Psychology; published 2022. The paper addresses "systematic overcorrection for restriction of range" in prior meta-analyses. The PubMed page abstract states "mean validity estimates reduced by .10–.20 points" and that "Structured interviews emerged as the top-ranked selection procedure." The document's specific ρ = .42 estimate for structured interviews is confirmed via master-hr.com secondary (which states "highest mean validity of .42"). The document correctly tags this `[reported]` since the primary paper itself is paywalled.
- **Concerns:** None.

### 17. Sackett et al. 2022 PDF (gwern.net mirror)
- **URL:** https://gwern.net/doc/statistics/meta-analysis/2021-sackett.pdf
- **Status:** Active (PDF downloads but is binary-encoded; text not directly extractable via WebFetch)
- **Type:** Peer-reviewed primary (mirror)
- **Bias rating:** Center — gwern.net is a personal research site with no institutional lean
- **Claim check:** PDF is present at the URL but text content could not be directly verified due to binary encoding. The ρ = .42 figure for structured interviews is confirmed via independent secondary sources.
- **Concerns:** Low — the URL is live; the underlying claim is confirmed from other sources.

### 18. SIOP article on Sackett et al. 2022
- **URL:** https://www.siop.org/tip-article/is-cognitive-ability-the-best-predictor-of-job-performance-new-research-says-its-time-to-think-again/
- **Status:** Returns HTTP 403 (Forbidden / authentication required)
- **Type:** Industry research (IO psychology society)
- **Bias rating:** Pro-industry (IO psychology field; employer-facing; no detectable partisan lean)
- **Claim check:** The document cites SIOP for the claim that structured interviews "may in fact be the strongest predictor of job performance — not cognitive ability." The SIOP article content is inaccessible directly, but this claim is confirmed via the master-hr.com secondary source and aligns with Sackett et al. 2022's conclusions as reported across multiple sources.
- **Concerns:** The URL returns 403 — it may be behind a member wall. Should be noted that this specific URL is inaccessible without SIOP membership.

### 19. Cognitive Load Theory review, *Educational Psychology Review* 2023
- **URL:** https://link.springer.com/article/10.1007/s10648-023-09817-2
- **Status:** Redirects to Springer login (paywall)
- **Type:** Peer-reviewed
- **Bias rating:** Center — academic journal
- **Claim check:** The document cites this for (a) the intrinsic/extraneous/germane load decomposition and (b) CLT replication failures, including "worked-example effects — failing direct replications." The URL redirects to a Springer paywall, so direct verification is not possible. The three-component CLT decomposition (Sweller) is established in the foundational cognitive-load literature and not contested. The replication-failure claim is plausible given the wider replication crisis but cannot be directly verified from this source.
- **Concerns:** Paywalled — cannot verify specific CLT replication claims the document attributes to this 2023 review. Should remain `[reported]`.

### 20. Cognitive Load Theory — NSW Department of Education
- **URL:** https://education.nsw.gov.au/content/dam/main-education/about-us/educational-data/cese/2017-cognitive-load-theory.pdf
- **Status:** Active (PDF loads; appears to be image/design-based PDF, text not fully extractable)
- **Type:** Government report
- **Bias rating:** Center — government education department
- **Claim check:** The document references this for the CLT framework definition. Given the PDF structure (appears design-heavy), direct text extraction was not possible. The CLT framework it would describe is standard educational psychology.
- **Concerns:** Low — the CLT definitions cited in the document are from Sweller's established framework, not controversial.

### 21. LLM-empowered knowledge graph construction survey (arXiv:2510.20345)
- **URL:** https://arxiv.org/pdf/2510.20345 (also html at https://arxiv.org/html/2510.20345v1)
- **Status:** HTML version active; PDF binary not machine-readable via WebFetch
- **Type:** Peer-reviewed (preprint)
- **Bias rating:** Center — academic
- **Claim check:** The document cites this for: "Building stable and generalizable extraction pipelines remains difficult due to prompt sensitivity, terminological and numerical inconsistency, and long-document dependencies." **The HTML version of this paper does NOT contain this exact passage.** The paper discusses brittleness of rule-based pre-LLM systems and LLM pipeline challenges but the specific quoted phrasing about "prompt sensitivity, terminological and numerical inconsistency" was not found in the fetched HTML. The quote may be from the PDF, which could not be extracted, or it may be a paraphrase presented as a quote. Tagged `[reported — secondary]` in the document, but the specific formulation needs fact-review verification.
- **Concerns:** Medium — the quoted claim cannot be verified from the accessible HTML rendering of the paper. This may be a paraphrase presented with quote marks.

### 22. Generating Structured Outputs from Language Models (arXiv:2501.10868)
- **URL:** https://arxiv.org/html/2501.10868v1
- **Status:** Active
- **Type:** Peer-reviewed (preprint — confirmed as JSONSchemaBench paper)
- **Bias rating:** Center — academic
- **Claim check:** The document cites this for "constrained decoding advocates (Outlines, jsonformer, XGrammar) argue that schema-aware decoding can achieve the structure benefit without the two-phase split." The paper (JSONSchemaBench) does evaluate constrained decoding frameworks including Outlines and XGrammar. However, the paper does not specifically argue *against* the two-phase split — it benchmarks constrained decoding frameworks. The document's characterization is a reasonable interpretation, not a direct claim from the paper.
- **Concerns:** Low — the characterization is fair, but "constrained decoding advocates argue..." is the document's inference, not a direct claim from this specific paper.

### 23. SciEx Framework paper (arXiv:2512.10004)
- **URL:** https://arxiv.org/pdf/2512.10004 (also https://arxiv.org/abs/2512.10004)
- **Status:** Active (abstract accessible)
- **Type:** Peer-reviewed (preprint)
- **Bias rating:** Center — academic
- **Claim check:** The document cites this for: "Existing LLMs exhibit performance degradation when applied to new scientific domains, highlighting the importance of domain adaptation and generalization in LLM-based scientific reasoning." The abstract of this paper (SciEx Framework for scientific information extraction) addresses practical challenges in scientific literature extraction but does **not** contain the specific claim about "performance degradation when applied to new scientific domains" as a headline finding — it frames challenges as extraction difficulties rather than domain-transfer degradation per se. This is a moderate mischaracterization.
- **Concerns:** Medium — the attributed claim ("performance degradation when applied to new scientific domains") is a reasonable summary of the paper's problem framing but is not a direct claim the paper makes in its abstract. Should be retagged as `[unverified — abstract does not explicitly make this claim; full paper text not extracted]`.

### 24. Philadelphia Fed Working Paper WP25-28
- **URL:** https://www.philadelphiafed.org/-/media/FRBP/Assets/working-papers/2025/wp25-28.pdf
- **Status:** Returns HTTP 403 (Forbidden)
- **Type:** Primary data (government research) — as classified in document
- **Bias rating:** Center — Federal Reserve Bank research
- **Claim check:** The document cites this for "reproducibility issues that compound across pipeline stages." The PDF is inaccessible (403). The claim cannot be directly verified. The document does not quote the paper; it paraphrases a general finding. The claim is plausible based on general knowledge of LLM pipeline reproducibility research.
- **Concerns:** Medium — source inaccessible; claim cannot be verified. Should remain `[reported]` with a note that the primary PDF returned 403.

### 25. APA Record Keeping Guidelines
- **URL:** https://www.apa.org/practice/guidelines/record-keeping
- **Status:** Active (APA page, last updated March 2024)
- **Type:** Industry research (professional standards) — correctly classified
- **Bias rating:** Center — professional association; no political lean
- **Claim check:** The document cites this as "the primary anchor" for the 24–48 hour progress-note window. However, the APA guidelines state "as soon as is practicable after a service is rendered" without specifying a 24–48 hour window. The 24–48 hour figure comes from the Behave Health and Quenza vendor sources, not the APA guidelines. The document inverts the sourcing relationship by calling APA "the primary anchor" when the actual 24–48 hour specification comes from vendor secondary sources.
- **Concerns:** Medium — the APA source supports the general principle of prompt documentation but does not contain the 24–48 hour specificity the document implies it anchors. The specific timing claim relies on Behave Health and Quenza vendor content, both of which are correctly flagged as vendor content.

### 26. Behave Health, Mental Health Progress Notes guide 2026
- **URL:** https://behavehealth.com/blog/mastering-mental-health-progress-notes-a-comprehensive-guide-to-best-practices-compliance-and-effective-documentation
- **Status:** Active
- **Type:** Industry / vendor content — correctly classified in document
- **Bias rating:** Vendor-affiliated — Behave Health is a behavioral health software vendor; has financial interest in clinicians using structured documentation software
- **Claim check:** The document cites this for "Progress notes should be written within 24 hours of the session, though immediately after is ideal. Best practice is to finish progress notes within 24–48 hours of each session." The fetched page states "Best practice is to finish progress notes within 24–48 hours of each session." Confirmed accurate.
- **Concerns:** Low — correctly classified as vendor content. The 24–48 hour window is also independently supported by general clinical documentation practice norms.

### 27. Quenza, "How To Write Therapy Progress Notes"
- **URL:** https://quenza.com/blog/progress-notes/
- **Status:** Active
- **Type:** Vendor content — correctly classified in document
- **Bias rating:** Vendor-affiliated — Quenza is a practice-management software vendor
- **Claim check:** The document cites Quenza for: "Memory decay is rapid, and notes written days later lose accuracy and are more likely to contain assumptions rather than observations." The fetched page contains: "Memory decay is rapid; details fade quickly, and you'll be tempted to fill gaps with assumptions. Notes written days later lack the clinical accuracy of contemporaneous documentation." The paraphrase is substantively accurate; the direct quote in the document ("Memory decay is rapid, and notes written days later lose accuracy and are more likely to contain assumptions rather than observations") is a close paraphrase, not verbatim. Tagged `[reported]`, which is appropriate.
- **Concerns:** None — correctly tagged as vendor content.

### 28. The Open Notebook
- **URL:** https://www.theopennotebook.com/
- **Status:** Active
- **Type:** Industry (science journalism resource) — correctly classified
- **Bias rating:** Center — journalism education nonprofit
- **Claim check:** Referenced as a science-writing resource. Confirmed active. No specific claim attributed to it; used as a category reference.
- **Concerns:** None.

### 29. Master HR: Insights from Sackett et al. (2022, 2023)
- **URL:** https://www.master-hr.com/insights/insights-from-sackett-et-al-2023/
- **Status:** Active
- **Type:** Industry (HR consultancy summary)
- **Bias rating:** Pro-industry — HR assessment consultancy; has institutional interest in validity of structured selection tools
- **Claim check:** Confirms Sackett et al. 2022 structured-interview validity of .42. Document does not quote directly from this source; it is background context. Correctly classified.
- **Concerns:** Low.

### 30. LetsDataScience — Structured Outputs blog
- **URL:** https://letsdatascience.com/blog/structured-outputs-making-llms-return-reliable-json
- **Status:** Active
- **Type:** Opinion (practitioner blog) — correctly classified
- **Bias rating:** Center — practitioner education; no detectable lean
- **Claim check:** Cited as background on constrained decoding. Document does not quote specific claims from it; used for context. Content confirmed as a February 2026 article on constrained decoding approaches.
- **Concerns:** None.

### 31. SEXTANT PROGRAM.md (local file)
- **URL:** file:///home/ubuntu/sextant/docs/superpowers/PROGRAM.md
- **Status:** Local file (internal project document)
- **Type:** Primary (local design document) — correctly classified
- **Bias rating:** N/A — internal document; the document itself is a source of claims to validate, not an external authority
- **Claim check:** Quotes from PROGRAM.md used in the document:
  - Converged Research Finding #7 ("Two-phase architecture…") — cited as `[verified — quoted directly from PROGRAM.md]`
  - Discovery Locked Decision ("outperforms direct structured output by 10-15%") — cited as `[verified]`
  - Stage 5 six-sub-node graph — cited as `[verified]`
  - Ferrari et al. 2018 "32%" statistic — cited via PROGRAM.md as `[verified — PROGRAM.md text]`
  - PR #64 changelog — cited as `[verified]`
- **Concerns:** The Ferrari et al. 2018 "32% of detectable ambiguities surface during live sessions" is cited via PROGRAM.md only (not from Ferrari et al. directly). The `[verified]` tag means "PROGRAM.md says this," not "Ferrari et al. 2018 says this." The fact review must attempt to locate the Ferrari et al. 2018 primary source — see Flagged Claims.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The primary research papers (PARSE, MetaGPT, Tam et al., Sackett et al.) are peer-reviewed, generally well-credentialed, and do not share a common institutional lean. The LLM papers are mildly pro-two-phase-architecture (PARSE is an Amazon product team paper that validates the approach they use). The IO psychology sources are pro-structured-interview, which is the mainstream field consensus.
- **Missing perspectives:** The constrained-decoding / end-to-end-model perspective is acknowledged (Counter-Evidence #3) but its primary sources (Outlines, XGrammar documentation) are not directly cited as sources; arXiv:2501.10868 is cited but only as a preprint.
- **Vendor influence:** Two vendor sources are correctly flagged (Behave Health, Quenza). The PARSE paper's Amazon affiliation is the most significant undisclosed vendor connection — Amazon has a commercial interest in schema-optimization infrastructure for their own agentic systems, and the paper validates precisely that approach. This should be flagged.
- **Recommended additions:** For balance on the two-phase LLM claim, a direct citation to the Outlines or XGrammar documentation (or a comparative benchmark that tests two-phase vs. constrained decoding head-to-head) would strengthen Counter-Evidence #3.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| "The author affiliations are not stated on the arXiv abstract page" | PARSE arXiv abstract | Incomplete — Amazon Science publication page and ACL Anthology confirm all four authors are affiliated with RBS Tech Sciences, Amazon | Add vendor-content flag: "All four authors are Amazon researchers (RBS Tech Sciences, Amazon), confirmed via Amazon Science publication page." Reclassify from no-flag to vendor-affiliated. |
| Quote attributed to "fetched chapter PDF; quote present" for the Lamott down-draft/up-draft/dental-draft passage | UKY PDF (wrd.as.uky.edu) | `[verified]` overstates — PDF is image-compressed; text was not machine-readable; quote is real but the specific cited PDF cannot be confirmed to contain it | Retag to `[reported — quote confirmed widely in secondary sources citing the published book; cited PDF text could not be extracted for direct verification]` |
| "First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land" (attributed to Zinsser via Shortform) | Shortform (shortform.com) | Quote not found on the cited Shortform page; appears to be a paraphrase attributed to the secondary source | Retag as `[paraphrased — Zinsser's general argument; specific formulation not confirmed in cited secondary source]` or remove the quotation marks and rephrase as a summary of Zinsser's position |
| "Building stable and generalizable extraction pipelines remains difficult due to prompt sensitivity, terminological and numerical inconsistency, and long-document dependencies" | LLM KG construction survey (arXiv:2510.20345) | HTML rendering of paper does not contain this exact passage; may be a paraphrase of the paper's discussion presented with quote formatting | Retag: remove quotation marks and convert to paraphrase; or flag as `[paraphrased — specific passage not confirmed in HTML rendering]` |
| "Existing LLMs exhibit performance degradation when applied to new scientific domains" | SciEx Framework (arXiv:2512.10004) | Abstract does not explicitly make this claim as a headline finding; the paper's focus is on extraction challenges, not domain-transfer degradation per se | Retag as `[unverified — claim inferred from paper's problem framing; not stated in abstract; full text not extracted]` |
| Ferrari et al. 2018 "only 32% of detectable ambiguities surface during live sessions" | PROGRAM.md (which cites Ferrari et al. 2018) | Cited only via PROGRAM.md; no direct access to Ferrari et al. 2018 primary source; `[verified]` means only that PROGRAM.md says this | Retag as `[unverified — cited via PROGRAM.md only; Ferrari et al. 2018 primary source not directly accessed]`; attempt to locate original paper |
| Schmidt & Hunter 1998 summary — Dead Link | firstpersonnel.org PDF | Returns HTTP 404 | Update URL to https://firstpersonnel.com.au/wp-content/uploads/2013/10/Summary-Schmidt-Hunter-1998.pdf (Australian mirror, live) |
| Philadelphia Fed WP25-28 — inaccessible | philadelphiafed.org PDF | Returns HTTP 403 | Note that primary PDF returned 403; retain as `[reported]` |
| APA Record Keeping Guidelines cited as "primary anchor" for 24–48 hour window | APA guidelines page | APA says "as soon as is practicable" — does not specify 24–48 hours; the specific window comes from Behave Health and Quenza vendor sources | Revise to clarify: "APA guidelines require prompt documentation ('as soon as is practicable'); practitioner guidance specifies 24–48 hours (Behave Health 2026; Quenza)." Do not characterize APA as the source of the specific timing figure. |
