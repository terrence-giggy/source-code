# Fact Review: The Recorder's Posture: The Two-Phase Bridge: Reason Freely, Then Structure

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/two-phase-bridge/2026-05-22-two-phase-extraction-and-intake.md`
**Claims audited:** 34
**Verified accurate:** 22
**Minor issues:** 7
**Major issues:** 5

---

## Summary

The document is factually solid on its primary research claims — the PARSE, MetaGPT, Tam et al., Sackett, and APA sourcing all check out on the load-bearing numbers. Five major issues require correction before this document advances to Phase 4 synthesis: (1) the PARSE SGD / Claude 3.7 Sonnet SCOPE accuracy figure in the document's table is 94.2%, but the paper says 94.8%; (2) the Tam et al. "10–15% degradation" figure cited via a secondary blog post substantially understates the actual degradation ranges the primary paper reports (25–63 pp on reasoning tasks); (3) the "down draft / up draft / dental draft" Lamott quote is tagged `[verified]` but the PDF's text was not machine-readable — the quote is authentic from independent sources but the tag overstates the verification; (4) a Zinsser quote is presented in quotation marks and attributed to a Shortform URL that does not contain it; and (5) the Ferrari et al. 2018 "32%" statistic is cited via PROGRAM.md only, not from the primary paper, and independent search found a conflicting "26%" figure in a description of the same study. None of these errors collapse the document's central argument, but items 2 and 5 affect the precision of claims presented as core evidence.

---

## Claim-by-Claim Audit

### Claim 1 — PARSE headline: "up to 64.7% improvement in extraction accuracy on SWDE"
- **Text:** "up to 64.7% improvement in extraction accuracy on SWDE"
- **Cited source:** PARSE arXiv HTML (https://arxiv.org/html/2510.08623v1) and abstract
- **Confidence tag:** `[verified — abstract; reported — HTML rendering for per-dataset breakdown]`
- **Verdict:** Accurate
- **Detail:** The abstract states "up to 64.7% improvement." Confirmed on both the abstract page and HTML rendering.

### Claim 2 — PARSE: "10% average improvement across models via the combined framework"
- **Text:** "10% average improvement across models via the combined framework"
- **Cited source:** PARSE arXiv abstract and HTML
- **Confidence tag:** `[verified — abstract]`
- **Verdict:** Accurate
- **Detail:** Confirmed from abstract. The document also correctly notes this is an average that "understates SWDE and overstates SGD" — this is accurate and appropriately hedged.

### Claim 3 — PARSE: "92% reduction in extraction errors within first retry"
- **Text:** "92% reduction in extraction errors within first retry"
- **Cited source:** PARSE arXiv abstract and HTML
- **Confidence tag:** `[verified — abstract]`
- **Verdict:** Accurate
- **Detail:** Confirmed from abstract.

### Claim 4 — PARSE per-dataset table: SWDE / Claude 3.7 Sonnet baseline 24.5% → SCOPE 93.14% (+68.64 pp)
- **Text:** Table row: SWDE | Claude 3.7 Sonnet | 24.5% | 93.14% | +68.64 pp
- **Cited source:** PARSE arXiv HTML rendering
- **Confidence tag:** `[reported — HTML rendering]`
- **Verdict:** Accurate
- **Detail:** Confirmed from HTML rendering: Claude 3.7 Sonnet on SWDE: baseline 24.5%, SCOPE 93.14%. Gain: 68.64 pp. ✓

### Claim 5 — PARSE per-dataset table: SWDE / Claude 3.5 Sonnet V2 baseline 25.7% → SCOPE 92.99% (+67.29 pp)
- **Text:** Table row: SWDE | Claude 3.5 Sonnet V2 | 25.7% | 92.99% | +67.29 pp
- **Cited source:** PARSE arXiv HTML rendering
- **Confidence tag:** `[reported — HTML rendering]`
- **Verdict:** Accurate
- **Detail:** Confirmed from HTML rendering. ✓

### Claim 6 — PARSE per-dataset table: SGD / Claude 3.7 Sonnet baseline 92.3% → SCOPE 94.2% (+1.9 pp)
- **Text:** Table row: SGD | Claude 3.7 Sonnet | 92.3% | 94.2% | +1.9 pp
- **Cited source:** PARSE arXiv HTML rendering (https://arxiv.org/html/2510.08623v1)
- **Confidence tag:** `[reported — HTML rendering]`
- **Verdict:** **MAJOR ISSUE — number error**
- **Detail:** The PARSE HTML rendering shows Claude 3.7 Sonnet on SGD: baseline 92.3%, SCOPE **94.8%**, not 94.2% as stated in the document's table. The gain is therefore +2.5 pp, not +1.9 pp. This was confirmed by two separate fetches of the HTML rendering. The document's table value of 94.2% is incorrect; the correct SCOPE accuracy is 94.8%.
- **Cross-reference:** The source review also flagged this discrepancy independently. The correct figure is confirmed: SGD / Claude 3.7 SCOPE = 94.8%.

### Claim 7 — PARSE mechanism: paper "does not describe its mechanism as 'reason freely then structure'"
- **Text:** "the PARSE paper itself does not — at least on the abstract page and the portions of the HTML extracted — describe its mechanism as 'reason freely first, then structure.'"
- **Cited source:** PARSE abstract and HTML
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed from both abstract and HTML fetches. The paper describes ARCHITECT (schema optimization) and SCOPE (reflection-based extraction), not the "reason freely" framing.

### Claim 8 — PARSE: "The author affiliations are not stated on the arXiv abstract page"
- **Text:** "The author affiliations are not stated on the arXiv abstract page that was fetched"
- **Cited source:** PARSE arXiv abstract
- **Confidence tag:** `[verified — abstract page directly fetched]`
- **Verdict:** **MINOR ISSUE — incomplete statement**
- **Detail:** The statement is technically accurate for the arXiv abstract page alone, but the Amazon Science publication page (https://www.amazon.science/publications/parse-llm-driven-schema-optimization-for-reliable-entity-extraction) and the ACL Anthology PDF confirm all four authors (Shrimal, Jain, Chowdhury, Yenigalla) are affiliated with **RBS Tech Sciences, Amazon**. The document should add: "All four authors are confirmed as Amazon researchers (RBS Tech Sciences, Amazon) per the Amazon Science publication page." Per the project's source constraints, vendor-affiliated research requires explicit flagging.

### Claim 9 — PARSE limitations: three stated in the paper
- **Text:** "ARCHITECT is computationally expensive for complex schemas with many attributes. ARCHITECT's optimization quality depends heavily on the availability and representativeness of seed datasets. Furthermore, our approach assumes relatively static schema structures that can be optimized offline"
- **Cited source:** PARSE HTML limitations section
- **Confidence tag:** `[reported — HTML rendering]`
- **Verdict:** Accurate
- **Detail:** Confirmed from HTML rendering fetch. The three limitations are correctly stated.

### Claim 10 — Tam et al.: "significant decline in LLMs reasoning abilities under format restrictions"
- **Text:** "the study observes 'a significant decline in LLMs reasoning abilities under format restrictions'"
- **Cited source:** Tam et al. arXiv:2408.02442 abstract
- **Confidence tag:** `[verified — quoted directly from fetched abstract]`
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from the abstract.

### Claim 11 — Tam et al.: "stricter format constraints generally lead to greater performance degradation in reasoning tasks"
- **Text:** "'stricter format constraints generally lead to greater performance degradation in reasoning tasks'"
- **Cited source:** Tam et al. arXiv:2408.02442 abstract
- **Confidence tag:** `[verified — quoted directly from fetched abstract]`
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from the abstract.

### Claim 12 — Tam et al.: "10–15% performance degradation when models were locked into JSON-mode compared to free-form generation followed by structured conversion"
- **Text:** "Practitioner write-ups summarize the magnitude as '10–15% performance degradation when models were locked into JSON-mode compared to free-form generation followed by structured conversion' on math, symbolic reasoning, and complex analysis tasks"
- **Cited source:** Hannecke Medium blog post (secondary)
- **Confidence tag:** `[reported — secondary; primary table not extracted in this research]`
- **Verdict:** **MAJOR ISSUE — the actual primary paper figures are far larger**
- **Detail:** The 10–15% figure comes from a secondary practitioner blog that paraphrases Tam et al. The actual Tam et al. paper reports specific degradation figures that are substantially larger:
  - GSM8K (math): GPT-3.5-Turbo: -27.3 pp; Claude-3-Haiku: -63.1 pp; LLaMA-3-8B: -25.8 pp
  - Last Letter Concatenation: GPT-3.5-Turbo: -31.5 pp
  - Classification tasks: minimal or no degradation; some *improvement* with JSON constraints
  The 10–15% figure dramatically understates the worst-case degradation on reasoning tasks (which reaches 63 pp for Claude-3-Haiku on GSM8K). The document correctly tags this as `[reported — secondary]` but the gap between the secondary paraphrase and the primary finding is severe enough to misrepresent the strength of the evidence. The correct characterization: "The Tam et al. paper reports degradation ranging from near-zero on classification tasks to 25–63 percentage points on reasoning tasks including math (GSM8K) and symbolic reasoning (Last Letter Concatenation), depending on model and task type."
- **Cross-reference:** Primary paper HTML (https://arxiv.org/html/2408.02442) confirms these ranges.

### Claim 13 — MetaGPT: "ICLR 2024 (oral)"
- **Text:** "MetaGPT…ICLR 2024 (oral)"
- **Cited source:** ICLR 2024 oral page (https://iclr.cc/virtual/2024/oral/19756)
- **Confidence tag:** `[verified — abstract page and venue]`
- **Verdict:** Accurate
- **Detail:** Confirmed: MetaGPT listed as ICLR 2024 oral presentation.

### Claim 14 — MetaGPT: five specialized roles (Product Manager, Architect, Project Manager, Engineer, QA Engineer)
- **Text:** "MetaGPT defines five specialized roles: Product Manager, Architect, Project Manager, Engineer, QA Engineer"
- **Cited source:** MetaGPT arXiv HTML v6
- **Confidence tag:** `[reported — HTML rendering]`
- **Verdict:** Accurate
- **Detail:** Confirmed from HTML fetch.

### Claim 15 — MetaGPT executability: 3.75 vs ChatDev 2.25 on SoftwareDev benchmark
- **Text:** "MetaGPT executability 3.75 vs. ChatDev 2.25; running time 541 s vs. 762 s; human revision cost 0.83 vs. 2.5"
- **Cited source:** MetaGPT arXiv HTML v6
- **Confidence tag:** `[reported — HTML rendering; PDF fetch failed at 10 MB limit]`
- **Verdict:** Accurate
- **Detail:** All three figures confirmed from HTML rendering: executability 3.75 / 2.25, running time 541s / 762s, human revision 0.83 / 2.5. ✓

### Claim 16 — MetaGPT executability rubric: "1 signifies complete failure, 2 denotes executable code, 3 represents largely satisfying expected workflow, and 4 indicates a perfect match with expectations"
- **Text:** Executability rubric description
- **Cited source:** MetaGPT arXiv HTML v6
- **Confidence tag:** `[reported]`
- **Verdict:** Minor issue — paraphrase is accurate but differs slightly from actual wording
- **Detail:** The actual paper wording is: "'1' is for non-functional, '2' for runnable but imperfect, '3' for nearly perfect, and '4' for flawless code." The document's paraphrase is substantively accurate. No material error; the paraphrase could be tightened to match the paper's rubric labels more closely.

### Claim 17 — MetaGPT HumanEval Pass@1 = 85.9% and MBPP Pass@1 = 87.7%
- **Text:** "MetaGPT reports HumanEval Pass@1 = 85.9% and MBPP Pass@1 = 87.7%"
- **Cited source:** MetaGPT arXiv HTML v6
- **Confidence tag:** `[reported — HTML extraction; not directly verified against the PDF tables]`
- **Verdict:** Accurate
- **Detail:** Confirmed via WebSearch: the ICLR 2024 MetaGPT paper does report HumanEval Pass@1 = 85.9% and MBPP Pass@1 = 87.7%.

### Claim 18 — MetaGPT "3.9 figure from search results" flagged as contested
- **Text:** "Search results indicate a slightly different SoftwareDev average of 3.9 for MetaGPT [contested]"
- **Cited source:** "MetaGPT search summary" (contested)
- **Confidence tag:** `[contested]`
- **Verdict:** Accurate handling
- **Detail:** The document correctly flags this discrepancy and uses `[contested]`. The 3.75 figure is the head-to-head ChatDev comparison value. The 3.9 may be a different average from the paper. The `[contested]` tag and the note that "resolving this fully requires reading the PDF table directly" is an honest handling.

### Claim 19 — Sextant PROGRAM.md quote: "Two-phase architecture (explore then formalize) at every layer — convergent across all Discovery lenses, all prompting research, and plan lifecycle design. Collapsing explore and formalize phases at any level predictably degrades output quality. Scale-invariant: applies within sessions, within LLM calls, and across the pipeline."
- **Text:** Verbatim quote attributed to PROGRAM.md Cross-Cutting Locked Decisions #7
- **Cited source:** PROGRAM.md
- **Confidence tag:** `[verified — quoted directly from PROGRAM.md]`
- **Verdict:** Accurate
- **Detail:** Confirmed against PROGRAM.md line 36. Verbatim match. ✓

### Claim 20 — Sextant PROGRAM.md quote: "Two-phase extraction: reason freely, then structure — outperforms direct structured output by 10-15% on key extraction metrics (PARSE, arXiv:2510.08623). Forcing JSON during reasoning costs measurable performance."
- **Text:** Verbatim quote from PROGRAM.md Discovery Locked Decisions
- **Cited source:** PROGRAM.md
- **Confidence tag:** `[verified — PROGRAM.md text]`
- **Verdict:** Accurate (as a quote from PROGRAM.md)
- **Detail:** Confirmed against PROGRAM.md line 92. Verbatim match. The `[verified]` tag is accurate — the document correctly says "PROGRAM.md is faithful to the abstract's headline but compresses a distribution."

### Claim 21 — Stage 5 six sub-nodes: "corpus_assembler, extraction_structure, extraction_consolidation, nfr_specialist, ambiguity_scan, human_review_gate"
- **Text:** Sub-node names for Stage 5
- **Cited source:** PROGRAM.md PR #64 changelog
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Confirmed against PROGRAM.md line 330: "six sub-nodes (`corpus_assembler`, `extraction_structure`, `extraction_consolidation`, `nfr_specialist`, `ambiguity_scan`, `human_review_gate` → `consolidation`)". ✓

### Claim 22 — "max_synthesis_retries=2"
- **Text:** "`dag_synthesizer` with Pydantic-typed retry-with-feedback, `max_synthesis_retries=2`"
- **Cited source:** PROGRAM.md
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Confirmed from PROGRAM.md audit finding #15-17 note: "reconciled retry wording to `max_synthesis_retries=2` = 3 total attempts across spec/plan/code." ✓

### Claim 23 — Ferrari et al. 2018: "only 32% of detectable ambiguities surface during live sessions"
- **Text:** "per the Ferrari et al. 2018 finding that only 32% of detectable ambiguities surface during live sessions"
- **Cited source:** PROGRAM.md (citing Ferrari et al. 2018)
- **Confidence tag:** `[verified — PROGRAM.md text]`
- **Verdict:** **MAJOR ISSUE — the primary source cannot be verified, and independent evidence suggests a different figure**
- **Detail:** This statistic is cited via PROGRAM.md only — `[verified]` means PROGRAM.md says this, not that Ferrari et al. 2018 was directly accessed. The primary source is Ferrari, Spoletini, Bano, Zowghi & Gnesi, "Interview Review: An Empirical Study on Detecting Ambiguities in Requirements Elicitation Interviews," REFSQ 2018 (Springer, doi:10.1007/978-3-319-77243-1_7). The primary paper is behind a Springer paywall and was not directly accessed. Independent web search located a description of the same Ferrari et al. study that reports: "only in 26% of cases the ambiguities explicitly revealed by the analyst" — a figure of 26%, not 32%. The document inherits this statistic from PROGRAM.md without independent verification. It is possible that 32% and 26% refer to different constructs in the paper (e.g., different types of ambiguity, different measurement points), but this cannot be confirmed without the primary paper.
- **Required action:** (a) Retag from `[verified — PROGRAM.md text]` to `[unverified — cited via PROGRAM.md only; Ferrari et al. 2018 primary not directly accessed; independent sources suggest figure may be 26% not 32%]`. (b) Attempt primary source access via Springer or library proxy. (c) If unresolvable, note the discrepancy explicitly.

### Claim 24 — "NFRs are structurally under-elicited in sessions (~1/3 missed), misclassified at extraction (11.3% mismatch)"
- **Text:** "the ~1/3 of NFRs that are missed in live sessions and the 11.3% misclassification rate at extraction"
- **Cited source:** PROGRAM.md
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate (as citation from PROGRAM.md)
- **Detail:** Confirmed from PROGRAM.md line 94: "NFRs are structurally under-elicited in sessions (~1/3 missed), misclassified at extraction (11.3% mismatch)." The document correctly derives these figures from PROGRAM.md. These should be noted as PROGRAM.md-internal figures pending verification of their own primary sources.

### Claim 25 — Lamott "down draft / up draft / dental draft" quote
- **Text:** "A friend of hers says that the first draft is the down draft — you just get it down. The second draft is the up draft — you fix it up. You try to say what you have to say more accurately. And the third draft is the dental draft, where you check every tooth, to see if it's loose or cramped or decayed, or even, God help us, healthy"
- **Cited source:** UKY PDF (https://wrd.as.uky.edu/sites/default/files/1-Shitty%20First%20Drafts.pdf)
- **Confidence tag:** `[verified — fetched chapter PDF; quote present]`
- **Verdict:** **MINOR ISSUE — confidence tag overstates verification**
- **Detail:** The UKY PDF was fetched but its text is image-compressed and not machine-readable via WebFetch. The WebFetch tool reports it could not confirm the passage is present. The quote is real and authentic — it is confirmed by independent sources including Goodreads (which shows the quote verbatim attributed to Bird by Bird), a Brevity Blog post, a Writing Magazine article, and multiple other writing instruction resources. However, the cited PDF's text was not directly extracted. The `[verified — fetched chapter PDF; quote present]` tag overstates the verification. The quote itself is not in doubt, but the tag should be: `[reported — quote confirmed widely in secondary sources citing Bird by Bird (Pantheon, 1994); the cited PDF text could not be directly extracted for verbatim verification]`.
- **Cross-reference:** Goodreads (https://www.goodreads.com/quotes/9642370) confirms the verbatim quote, attributed to Bird by Bird.

### Claim 26 — Zinsser: "Most rewriting consists of reshaping and tightening and refining the raw material you wrote on your first try"
- **Text:** "'Most rewriting consists of reshaping and tightening and refining the raw material you wrote on your first try'"
- **Cited source:** Archbee book review of *On Writing Well* (https://www.archbee.com/blog/book-review-william-zinssers-on-writing-well)
- **Confidence tag:** `[reported — secondary summary; *On Writing Well* primary text not directly fetched]`
- **Verdict:** Minor issue — quote not confirmed in secondary source, but tag is appropriate
- **Detail:** The Archbee page does not contain this exact quote; it summarizes Zinsser's views without direct quotation. The document is correctly tagged `[reported]`. The underlying claim is a reasonable characterization of Zinsser's well-known position, but as a direct quote it is unverified. Since it is `[reported]`, this does not need retagging — the tag accurately reflects the situation.

### Claim 27 — Zinsser: "First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land"
- **Text:** "'First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land'"
- **Cited source:** Shortform (https://www.shortform.com/blog/writing-a-second-draft/)
- **Confidence tag:** `[reported — secondary summary]`
- **Verdict:** **MINOR ISSUE — quote not found in cited secondary source**
- **Detail:** The fetched Shortform page does not contain this specific formulation. The page discusses Zinsser's views on rewriting but does not use this phrasing. This formulation may be a paraphrase or may come from a different source. Because it is in quotation marks in the document, it implies verbatim text from the Shortform page, which it is not. Action: remove quotation marks and rephrase as a summary of Zinsser's general argument, or locate the actual source of this formulation.

### Claim 28 — Clark / Poynter: "as soon as you can after the interview, look at your notes. Fill them out from memory. Type them out"
- **Text:** Paraphrase of Clark's advice
- **Cited source:** Poynter (https://www.poynter.org/reporting-editing/2015/12-basics-of-interviewing-listening-and-note-taking/)
- **Confidence tag:** `[verified — paraphrased from fetched source]`
- **Verdict:** Accurate
- **Detail:** The Poynter article (tip #7) states: "As soon as you can after the interview, look at your notes. Fill them out from memory. Type them out on a data sheet so you can get at them more easily." The paraphrase accurately captures this. ✓

### Claim 29 — Schmidt & Hunter 1998: "the average validity of structured interviews is .51, versus .38 for unstructured interviews"
- **Text:** "The headline finding: 'the average validity of structured interviews is .51, versus .38 for unstructured interviews'"
- **Cited source:** First Personnel PDF summary (dead link) and APR Testing Services secondary
- **Confidence tag:** `[reported — secondary summaries; the 1998 paper itself is the primary, behind APA paywall]`
- **Verdict:** Accurate
- **Detail:** The ρ = .51 / .38 figures are confirmed via independent WebSearch from multiple academic sources and the Schmidt & Hunter 1998 *Psychological Bulletin* 124(2):262-274 reference is confirmed at the correct journal, volume, and page range. The dead link for the First Personnel PDF should be updated (see source review). The figures themselves are accurate. Note: An earlier search result mentioned .34 and .36 from McDaniel et al. 1994 — this appears to be a different prior meta-analysis that Schmidt & Hunter themselves cite; the .51 / .38 figures are Schmidt & Hunter's own pooled estimates, not McDaniel et al.
- **Cross-reference:** Confirmed via WebSearch citing the original paper.

### Claim 30 — Sackett et al. 2022: "updated ρ = .42 for structured" interviews
- **Text:** "Sackett et al. 2022 updated ρ = .42 for structured"
- **Cited source:** Sackett et al. 2022, *Journal of Applied Psychology*; PubMed; gwern.net mirror; master-hr.com secondary
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed via master-hr.com secondary (which directly quotes "highest mean validity of .42" for structured interviews from Sackett et al. 2022). The PubMed abstract is consistent. ✓

### Claim 31 — SIOP quote: "may in fact be the strongest predictor of job performance — not cognitive ability"
- **Text:** "SIOP commentary describes structured interviews as 'may in fact be the strongest predictor of job performance — not cognitive ability'"
- **Cited source:** SIOP article (returns HTTP 403)
- **Confidence tag:** `[reported]`
- **Verdict:** Minor issue — source inaccessible but claim is consistent with Sackett 2022 reporting
- **Detail:** The SIOP URL returns 403. The claim is consistent with master-hr.com's summary of Sackett et al. 2022 and the general IO-psychology field position post-Sackett. The `[reported]` tag is appropriate. The inaccessible URL should be noted.

### Claim 32 — APA guidelines as "primary anchor" for 24–48 hour progress-note window
- **Text:** "practitioner guidance: 'Progress notes should be written within 24 hours of the session, though immediately after is ideal. Best practice is to finish progress notes within 24–48 hours of each session' ([Behave Health 2026]; [Quenza]) [reported — secondary practitioner guidance; APA Record Keeping Guidelines at https://www.apa.org/practice/guidelines/record-keeping are the primary anchor]"
- **Cited source:** APA guidelines as "primary anchor"; Behave Health and Quenza for specific timing
- **Confidence tag:** `[reported — secondary practitioner guidance; APA… are the primary anchor]`
- **Verdict:** **MINOR ISSUE — APA guidelines do not contain the 24–48 hour figure**
- **Detail:** The APA Record Keeping Guidelines (accessed 2024) state that records should be made "as soon as is practicable after a service is rendered" without specifying 24–48 hours. The 24–48 hour window comes from Behave Health and Quenza vendor sources. Calling APA the "primary anchor" implies APA provides the specific timing figure, which it does not. Correct framing: "APA guidelines require prompt documentation ('as soon as is practicable'); practitioner guidance specifies the 24–48 hour window (Behave Health 2026; Quenza)."

### Claim 33 — "Memory decay is rapid, and notes written days later lose accuracy and are more likely to contain assumptions rather than observations"
- **Text:** Attributed to Quenza progress-notes guide as `[reported]`
- **Cited source:** Quenza (https://quenza.com/blog/progress-notes/)
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed from the fetched Quenza page: "Memory decay is rapid; details fade quickly, and you'll be tempted to fill gaps with assumptions. Notes written days later lack the clinical accuracy of contemporaneous documentation." The paraphrase is accurate.

### Claim 34 — LLM knowledge graph construction survey: "Building stable and generalizable extraction pipelines remains difficult due to prompt sensitivity, terminological and numerical inconsistency, and long-document dependencies"
- **Text:** Quoted claim with citation to arXiv:2510.20345
- **Cited source:** LLM-empowered knowledge graph construction survey (arXiv:2510.20345)
- **Confidence tag:** `[reported — secondary]`
- **Verdict:** **MAJOR ISSUE — quoted text not found in HTML rendering of paper**
- **Detail:** The HTML rendering of arXiv:2510.20345 does not contain this exact passage. The paper discusses brittleness of pre-LLM rule-based systems and LLM pipeline challenges in general terms, but the specific formulation "prompt sensitivity, terminological and numerical inconsistency, and long-document dependencies" was not found. The passage uses quotation marks in the document, implying it is a direct quote from the source. It appears to be a paraphrase presented as a quote. Required action: remove quotation marks and convert to a clearly labeled paraphrase, or locate the exact passage in the PDF and verify.

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | SGD / Claude 3.7 SCOPE accuracy: 94.2% in doc vs. 94.8% in paper | Major | Wrong number in PARSE table | Minor — the gain column (+1.9 pp) is also wrong (should be +2.5 pp); does not change overall argument but is a factual error in a table presented as verified data |
| 2 | Tam et al. "10–15% degradation" figure from secondary source | Major | Primary paper reports 25–63 pp on reasoning tasks; 10–15% dramatically understates the actual range | Significant — the document uses this figure to ground the "Practitioner write-ups summarize" claim; the actual primary evidence is much stronger (and more selective across task types) |
| 3 | Ferrari et al. 2018 "32%" statistic cited via PROGRAM.md only; independent source suggests 26% | Major | Unverified primary; possible figure mismatch | Significant — this is the load-bearing empirical anchor for Step 5 (mandatory post-session review); if the figure is actually 26%, the document's inherited claim is wrong |
| 4 | LLM KG survey quote (arXiv:2510.20345) not found in HTML rendering | Major | Paraphrase presented with quotation marks | Minor — the point it illustrates (pipeline brittleness) is well-supported by other sources; the format error (quote marks on unverified text) is the primary concern |
| 5 | Lamott "down draft" quote tagged `[verified]`; PDF text not extractable | Minor | Confidence tag overstates verification; quote is authentic but not confirmed in cited PDF | Minimal — quote is genuinely Lamott's; tag correction needed for methodological honesty |
| 6 | Zinsser quote "First drafts are for finding your thoughts…" not on cited Shortform page | Minor | Quote in quotation marks not found in cited secondary source | Minimal — Zinsser's general argument is sound; the specific formulation's source is unconfirmed |
| 7 | PARSE author affiliations (Amazon / RBS Tech Sciences) not disclosed | Minor | Vendor-content flag missing per project methodology | Low — affects source classification, not numerical accuracy |
| 8 | APA guidelines cited as "primary anchor" for 24–48 hour window | Minor | APA does not specify the 24–48 hour figure; vendor sources do | Minimal — the 24–48 hour range is correct from Behave Health/Quenza; the anchor attribution is misleading |

---

## Patterns

- **The most critical cluster is citation-chain errors:** the Ferrari 32% claim passes through PROGRAM.md without primary-source access; the Tam et al. 10–15% passes through a secondary blog without primary-table access. Both are tagged `[reported]`, which is correct, but the gap between what the secondary source says and what the primary source actually contains is large enough to matter (26% vs. 32%; 10–15% vs. 25–63 pp).
- **Quote marks on unverified text:** The document uses quotation marks in two places where the cited text either could not be confirmed in the cited source (Zinsser/Shortform) or was not machine-readable in the cited PDF (Lamott/UKY). These are formatting / tagging errors, not fabrications — the underlying claims are real.
- **Confidence tags are used correctly overall.** The `[reported]` and `[verified]` tags are applied with care and are accurate in nearly all cases. The exceptions are the Lamott PDF (`[verified]` for unextractable text) and the Ferrari statistic (`[verified — PROGRAM.md text]` which doesn't mean the primary paper was accessed).
- **No statistic inversions detected.** The document does not reverse the direction of any finding — PARSE gains are correctly presented as improvements, Schmidt & Hunter is correctly presented as structured > unstructured, MetaGPT is correctly presented as better than ChatDev.
- **The scale-invariance claim (Finding 3 and Counter-Evidence #5) is appropriately hedged.** The document correctly identifies this as a synthesis claim without single-paper support.

---

## Recommendations

### Fix 1 — Correct the PARSE SGD / Claude 3.7 SCOPE accuracy value (MAJOR)

In the table in Finding 1, change:

| SGD | Claude 3.7 Sonnet | 92.3% | **94.2%** | **+1.9 pp** |

to:

| SGD | Claude 3.7 Sonnet | 92.3% | **94.8%** | **+2.5 pp** |

Source: PARSE arXiv HTML v1 (https://arxiv.org/html/2510.08623v1), Table 1, confirmed by two separate fetches.

### Fix 2 — Correct the Tam et al. degradation characterization (MAJOR)

Replace:

> "Practitioner write-ups summarize the magnitude as '10–15% performance degradation when models were locked into JSON-mode compared to free-form generation followed by structured conversion' on math, symbolic reasoning, and complex analysis tasks ([Beyond JSON write-up of Tam et al.](https://medium.com/...)) [reported — secondary; primary table not extracted in this research]."

With:

> "The Tam et al. primary paper reports degradation that varies substantially by task type and model: on reasoning tasks (GSM8K math, Last Letter Concatenation, Shuffled Objects), degradation from JSON-mode restriction ranges from ~25 to 63 percentage points depending on the model; on classification tasks, degradation is minimal and some tasks show slight improvement with JSON constraints ([Tam et al. 2024, arXiv:2408.02442, HTML rendering](https://arxiv.org/html/2408.02442)) [reported — HTML rendering; per-table figures extracted from HTML]. Practitioner write-ups summarize the average as '10–15% performance degradation,' which substantially understates the worst-case degradation on reasoning tasks ([Beyond JSON write-up](https://medium.com/@michael.hannecke/beyond-json-picking-the-right-format-for-llm-pipelines-b65f15f77f7d)) [reported — secondary paraphrase]."

### Fix 3 — Retag and hedge the Ferrari et al. 2018 "32%" statistic (MAJOR)

All instances of the "32%" statistic should be retagged:

Change: `[verified — PROGRAM.md text]`
To: `[unverified — cited via PROGRAM.md only; Ferrari et al. 2018 (REFSQ, Springer doi:10.1007/978-3-319-77243-1_7) not directly accessed; an independent description of the same study reports 26%, not 32%; the figure requires primary-source verification]`

The document should also add a caveat in Finding 3 or Counter-Evidence: "Note: PROGRAM.md cites this as 32%; an independent description of the Ferrari et al. 2018 REFSQ paper reports that 'only in 26% of cases were ambiguities explicitly revealed by the analyst.' The discrepancy may reflect different measurement constructs in the paper; primary source access is required to resolve it."

### Fix 4 — Remove quotation marks from the LLM KG survey paraphrase (MAJOR)

Change the LLM KG survey passage from a direct quote to a clearly labeled paraphrase, and remove quotation marks:

Change `"Building stable and generalizable extraction pipelines remains difficult due to prompt sensitivity, terminological and numerical inconsistency, and long-document dependencies"` to a paraphrase such as: "The survey discusses challenges including prompt sensitivity, terminological inconsistency, and long-document dependencies in LLM-based extraction pipelines [paraphrased — specific passage could not be confirmed in HTML rendering; full text not verified]."

Tag: `[reported — paraphrase; HTML rendering did not contain this exact passage; PDF not extractable]`

### Fix 5 — Retag the Lamott quote from `[verified]` to `[reported]` (MINOR)

The UKY PDF is image-compressed and the text was not machine-readable. Change `[verified — fetched chapter PDF; quote present]` to `[reported — quote confirmed widely in secondary sources citing Bird by Bird (Pantheon, 1994), including Goodreads, Brevity Blog, and multiple writing instruction resources; the cited PDF text could not be directly extracted for verbatim verification]`.

### Fix 6 — Remove quotation marks from the Zinsser/Shortform paraphrase (MINOR)

The text "First drafts are for finding your thoughts. Second and third drafts are for making those thoughts land" is not found on the cited Shortform page. Remove the quotation marks and rephrase as a summary of Zinsser's position: "Zinsser's argument is that first drafts are for finding your thoughts; subsequent drafts are for making those thoughts land clearly for the reader" — without quotation marks.

### Fix 7 — Add Amazon vendor-content flag to PARSE (MINOR)

In Finding 1, after "The author affiliations are not stated on the arXiv abstract page," add: "All four authors are confirmed as Amazon researchers (RBS Tech Sciences, Amazon) per the Amazon Science publication page (https://www.amazon.science/publications/parse-llm-driven-schema-optimization-for-reliable-entity-extraction) [vendor-affiliated — Amazon team validating an approach Amazon deploys in production systems]."

Update the Sources block to add `[vendor-affiliated]` next to the PARSE entries.

### Fix 8 — Correct the APA "primary anchor" framing (MINOR)

Change the APA citation context from characterizing APA as the anchor for the 24–48 hour timing to: "APA Record Keeping Guidelines require documentation 'as soon as is practicable after a service is rendered' without specifying a time window ([APA Record Keeping Guidelines](https://www.apa.org/practice/guidelines/record-keeping)) [industry research — professional standards]; practitioner guidance specifies the 24–48 hour window (Behave Health 2026; Quenza) [vendor content]."
