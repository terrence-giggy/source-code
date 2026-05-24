# Fact Review: Contemporaneous Notes as Professional Craft

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/notebook-tradition/2026-05-22-contemporaneous-notes-as-craft.md`
**Claims audited:** 41
**Verified accurate:** 32
**Minor issues:** 5
**Major issues:** 4

---

## Summary

The document is factually solid on its legal-doctrine and educational-psychology core. Federal evidence rules are quoted verbatim-accurately. The Mueller & Oppenheimer and Morehead/Urry replication characterizations are accurate. Four major issues require correction before synthesis: (1) the Weed 1968 NEJM paper's citation count ("over 2,000") is unsupported — citation databases show ~1,020–1,044; (2) the note-bloat article is attributed to "Foltz et al., 2024" but the actual authors are Genes, Sills, Heaton, Shy, and Scofi (2025, *JACEP Open*); (3) the *Hickman v. Taylor* confidence tag `[verified]` on the Justia URL is wrong — the URL returns HTTP 403 and must be downgraded to `[reported]`; and (4) the steno-notebook / Jones Beach claim is correctly factual but misattributed — the Reardon book review does not contain it; the correct source is a Smithsonian Magazine article on Caro's research methods. None of these errors affect the document's primary conclusions about contemporaneous note-taking practice. The Hickman substantive claim (work-product doctrine protects attorney notes) is accurate; only the confidence tag and citation handling are wrong. The Phase 2 flag on the Whisper 1% / "~40% harmful" framing is a framing drop in the Implications, not a factual error in the statement itself.

---

## Claim-by-Claim Audit

### Claim 1 — Weed 1968 NEJM: date, volume, issue, pages
- **Text:** "Lawrence Weed's 1968 paper 'Medical Records that Guide and Teach' appeared in the *New England Journal of Medicine* on March 14, 1968, vol. 278, no. 11, pp. 593–600"
- **Cited source:** Weed 1968 NEJM (https://www.nejm.org/doi/full/10.1056/NEJM196803142781105); Lawrence Weed Wikipedia
- **Confidence tag:** `[reported — abstract verified against NEJM/PubMed; full text behind paywall]`
- **Verdict:** Accurate
- **Detail:** The DOI encodes the date as 19680314 (March 14), volume 278, issue 11. Wikipedia confirms: "1968-03-14," vol. 278(11):593–600. The search result finding "March 21" refers to Part 2 of a two-part article (vol. 278, no. 12, pp. 652–657). The document cites Part 1 correctly.
- **Cross-reference:** Ovid abstract confirms DOI `10.1056/NEJM196803142781105`; SCIRP reference confirms "278, 593-600" ✓

### Claim 2 — Weed 1968 NEJM: citation count "over 2,000"
- **Text:** "*Medical Records that Guide and Teach* is described in informatics scholarship as one of the most-cited papers in the field, referenced in over 2,000 academic articles ([Buchanan J., *Applied Clinical Informatics*])"
- **Cited source:** Buchanan J., PMC5373762
- **Confidence tag:** `[reported]`
- **Verdict:** **MAJOR ISSUE**
- **Detail:** The Buchanan article (fetched and verified) does **not** contain the "over 2,000 academic articles" claim. It calls Weed's 1968 work "the seminal article on the Problem Oriented Medical Record (POMR)" — nothing about citation count. Current citation databases report approximately 1,020–1,044 citations (Semantic Scholar: 1,019; SciSpace: 1,044) — approximately half the stated figure. This is a fabricated statistic attributed to a source that does not support it.
- **Cross-reference:** [Semantic Scholar](https://www.semanticscholar.org/paper/Medical-records-that-guide-and-teach.-Weed/bb256c78e4e8b331f3568787c0b52f1747c7c80a) shows ~1,019 citations; [SciSpace](https://scispace.com/papers/medical-records-that-guide-and-teach-3ydf5h438b) shows 1,044.
- **Fix:** Remove the citation-count claim or replace with "approximately 1,000 citations (Semantic Scholar, May 2026)" and remove Buchanan as the cited source for this specific claim.

### Claim 3 — SOAP note introduced in 1968 NEJM paper
- **Text:** "Weed introduced two artifacts that became universal: the *Problem List*… and the *SOAP note* (Subjective, Objective, Assessment, Plan) as the daily progress structure"
- **Cited source:** Weed 1968 NEJM; Lawrence Weed Wikipedia
- **Confidence tag:** `[reported]`
- **Verdict:** Minor Issue
- **Detail:** The Weed 1968 NEJM paper used progress note labeling that preceded the formalized "SOAP" acronym — some scholarship notes the standardized SOAP acronym was first formally described in Weed's 1969 book on the POMR, not the 1968 NEJM paper itself (which used "Sx; Obj; Rx; Plans" or similar variants). Wikipedia's SOAP note article attributes SOAP to Weed's work "in the 1960s" and generally to 1968. Most medical literature credits the 1968 paper as the canonical source. The document's attribution to 1968 is the consensus position and is tagged `[reported]` — the minor imprecision is defensible at the `[reported]` confidence level.
- **Cross-reference:** Search results from NCBI, Pabau, and the SHM blog all attribute SOAP to Weed 1968; one source notes the acronym was formalized in the 1969 book. The document's framing is within the mainstream characterization.

### Claim 4 — Weed: "referred in over 2,000 academic articles" — note-bloat article authorship
- **Text:** "A 2025 review in the *Journal of Medical Informatics* tradition catalogues 'note bloat' — the indiscriminate use of copy-paste, templated text, and completion-for-billing — as actively degrading the readability and clinical usefulness of progress notes ([Foltz et al., 'Addressing Note Bloat: Solutions for Effective Clinical Documentation,' 2024])"
- **Cited source:** PMC11852943 (https://pmc.ncbi.nlm.nih.gov/articles/PMC11852943/)
- **Confidence tag:** `[reported]`
- **Verdict:** **MAJOR ISSUE**
- **Detail:** The document's characterization of note-bloat content is accurate (the PMC article confirms copy-paste, templated text, EHR degradation). But the authorship, year, and journal description are all wrong:
  - **Actual authors:** Genes N, Sills J, Heaton HA, Shy BD, Scofi J
  - **Actual year:** 2025
  - **Actual journal:** *JACEP Open* (Journal of the American College of Emergency Physicians Open), vol. 6(1):100031
  - **Document states:** "Foltz et al., 2024" and "Journal of Medical Informatics tradition"
- **Cross-reference:** PubMed entry (PMID 40012671) confirms authors, year, journal. Search result confirmed Genes et al. as first author.
- **Fix:** Correct all references to "Foltz et al., 2024" to "Genes et al. (2025), *JACEP Open* 6(1):100031" in both the inline citation and the Sources block.

### Claim 5 — *Hickman v. Taylor* confidence tag
- **Text:** "([*Hickman v. Taylor*, 329 U.S. 495 (1947), Justia](https://supreme.justia.com/cases/federal/us/329/495/)) **[verified]**"
- **Cited source:** Justia URL (line 30); repeated in Sources block (line 181) as "primary case law"
- **Confidence tag:** `[verified]`
- **Verdict:** **MAJOR ISSUE** — confidence tag is wrong
- **Detail:** The Justia URL returns HTTP 403 Forbidden (confirmed by WebFetch and Phase 2 consistency check). This URL cannot be accessed; the `[verified]` tag implies the primary was directly accessed and confirmed, which is false. The same URL is tagged `[reported — Justia 403]` in recording-law.md. The substantive claims about *Hickman* are accurate (confirmed via Florida Bar Journal and legal scholarship), but the confidence tag must match the actual access status.
- **Cross-reference:** Cornell LII carries the full *Hickman* opinion at https://www.law.cornell.edu/supremecourt/text/329/495 (fetched and confirmed accessible). The document could switch to the Cornell LII URL and re-verify.
- **Fix:** Either (a) replace the Justia URL with the Cornell LII URL (https://www.law.cornell.edu/supremecourt/text/329/495) and tag `[verified]` once confirmed against that accessible source; or (b) retain Justia URL and downgrade to `[reported — Justia 403; substantive claim verified via Florida Bar secondary and Cornell LII]` to match recording-law.md. Option (a) is cleaner.

### Claim 6 — *Hickman*: "handwritten notes… are generally protected from discovery, because forcing their production would force the lawyer's mental impressions onto the opposing party"
- **Text:** "The Court held that statements of witnesses obtained by an attorney before trial — including handwritten notes of those interviews — are generally protected from discovery, because forcing their production would force the lawyer's mental impressions onto the opposing party"
- **Cited source:** *Hickman v. Taylor* (Justia); Florida Bar work-product nutshell
- **Confidence tag:** `[verified]`
- **Verdict:** Minor Issue
- **Detail:** The characterization is a reasonable summary of *Hickman*'s holding but conflates two distinct elements: (a) the Court protected *factual* work product (witness statements and memoranda) from discovery absent a showing of necessity, and (b) the "mental impressions" rationale was specifically about *opinion* work product. The document's phrase "forcing their production would force the lawyer's mental impressions onto the opposing party" applies specifically to opinion work product, not to all witness statements. The Hickman Court did not categorically block discovery of factual witness statements — it held they could not be obtained "without necessity or justification." The document does immediately note that the protection "is *qualified*" under FRCP 26(b)(3), which partially corrects the conflation. The overall framing is within the standard secondary-source characterization of *Hickman*.
- **Cross-reference:** Cornell LII opinion (accessible) confirms the holding is about requiring a showing of necessity; the Court did not use "mental impressions" to protect all witness statements categorically.
- **Impact on conclusions:** Low — the document correctly identifies the qualified nature of the protection in the immediately following sentence; the summary sentence is slightly imprecise but not reversed.

### Claim 7 — *Hickman*: "substantial need" and "undue hardship" — attributed correctly to FRCP 26(b)(3)
- **Text:** "The doctrine was later codified in Federal Rule of Civil Procedure 26(b)(3); it is *qualified*, meaning the opposing party can obtain factual work product by showing 'substantial need' and undue hardship"
- **Cited source:** Florida Bar, "The Work-Product Privilege in a Nutshell"
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** The "substantial need" and "undue hardship" language comes from FRCP 26(b)(3) (effective 1970), not from the 1947 Hickman opinion itself (which used "necessity"). The document correctly attributes this language to the FRCP codification, not to the Hickman court. This is a common point of confusion that the document navigates correctly. Confirmed via multiple legal sources.

### Claim 8 — FRE 803(5) elements (A), (B), (C) — exact quotation
- **Text:** "(A) is on a matter the witness once knew about but now cannot recall well enough to testify fully and accurately; (B) was made or adopted by the witness when the matter was fresh in the witness's memory; and (C) accurately reflects the witness's knowledge"
- **Cited source:** Cornell LII FRE 803
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed against Cornell LII fetch

### Claim 9 — FRE 803(6) elements (A) through (E) — exact quotation
- **Text:** "(A) the record was made at or near the time by — or from information transmitted by — someone with knowledge; (B) the record was kept in the course of a regularly conducted activity of a business, organization, occupation, or calling, whether or not for profit; (C) making the record was a regular practice of that activity; (D) all these conditions are shown by the testimony of the custodian or another qualified witness, or by a certification that complies with Rule 902(11) or (12) or with a statute permitting certification; and (E) the opponent does not show that the source of information or the method or circumstances of preparation indicate a lack of trustworthiness"
- **Cited source:** Cornell LII FRE 803
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed against Cornell LII fetch

### Claim 10 — FRE 612(b) — exact quotation
- **Text:** "an adverse party may 'have the writing produced at the hearing, to inspect it, to cross-examine the witness about it, and to introduce in evidence any portion that relates to the witness's testimony'"
- **Cited source:** Cornell LII FRE 612
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed against Cornell LII fetch

### Claim 11 — FRE 901(a) — exact quotation
- **Text:** "'To satisfy the requirement of authenticating or identifying an item of evidence, the proponent must produce evidence sufficient to support a finding that the item is what the proponent claims it is'"
- **Cited source:** Cornell LII FRE 901
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed

### Claim 12 — FRE 901(b)(4) — distinctive characteristics
- **Text:** "'The appearance, contents, substance, internal patterns, or other distinctive characteristics of the item, taken together with all the circumstances'"
- **Cited source:** Cornell LII FRE 901
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed

### Claim 13 — FRE 901(b)(9) — process/system evidence
- **Text:** "'evidence describing a process or system and showing that it produces an accurate result'"
- **Cited source:** Cornell LII FRE 901
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — verbatim match confirmed

### Claim 14 — PCAOB AS 1215: 14-day documentation completion date
- **Text:** "The documentation completion date — a hard archival lock — within 14 days of the report release date"
- **Cited source:** PCAOB AS 1215
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Para. .15 of AS 1215 confirms "not more than 14 days after the report release date." The figure is correct. The document also says the 14-day rule represents a "shortened from the prior 45 days" — confirmed: PCAOB Release 2024-004 (May 2024) amended from 45 to 14 days with tiered effective dates (large firms: FY beginning Dec 15, 2024; smaller firms: Dec 15, 2025). The document does not name the 2024 amendment but the description is factually accurate for the current standard.
- **Note:** This is not a factual error, but the absence of the amendment's adoption date and tiered context is a material gap flagged in the gap review.

### Claim 15 — PCAOB AS 1215: seven-year retention
- **Text:** "Retention is *seven* years (versus AU-C 230's five), measured from the report release date"
- **Cited source:** PCAOB AS 1215
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — para. .14 confirms seven years from report release date ✓

### Claim 16 — PCAOB AS 1215: post-completion additions require date/name/reason
- **Text:** "audit documentation must not be deleted or discarded"; "any addition requires a contemporaneous record of the date, the name of the person making the addition, and the reason for the change"
- **Cited source:** PCAOB AS 1215
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Accurate — para. .16 confirmed: "the date the information was added, the name of the person who prepared the additional documentation, and the reason for adding it" ✓

### Claim 17 — AU-C 230: 60-day completion and five-year retention for nonissuers
- **Text:** "Documentation assembly must be completed within 60 days of the report release date for nonissuers; minimum retention is five years"
- **Cited source:** AICPA AU-C 230 (primary URL now redirected)
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Multiple secondary sources confirm: 60-day completion (AU-C 230 § .16), five-year retention (§ .17). Sawyer Assurance and SuperfastCPA both explicitly confirm both figures. The primary PDF URL redirects; the tag `[reported]` is the correct confidence level under these circumstances.

### Claim 18 — Roy Peter Clark: "Even if you have a chance to record an interview, back it up with notes in your notebook"
- **Text:** Paraphrased as "Even if you have a chance to record an interview, back it up with notes in your notebook — recording is failure-prone, and notebook entries are the redundant capture layer"
- **Cited source:** Poynter 2015
- **Confidence tag:** `[verified — paraphrased from fetched source]`
- **Verdict:** Accurate — the Poynter article contains the verbatim text "Even if you have a chance to record an interview, back it up with notes in your notebook" ✓

### Claim 19 — Roy Peter Clark: "as soon as you can after the interview, look at your notes. Fill them out from memory. Type them out"
- **Text:** Direct quote
- **Cited source:** Poynter 2015
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Accurate — verbatim match confirmed from Poynter fetch ✓

### Claim 20 — John Sawatsky "served as ESPN's full-time interview coach for eight years"
- **Text:** "John Sawatsky, the Canadian investigative journalist who served as ESPN's full-time interview coach for eight years"
- **Cited source:** Bleacher Report blog (dead URL); Poynter Eddy 2008 in Sources
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate on the substance; minor issue on the citation
- **Detail:** ESPN Front Row article (https://www.espnfrontrow.com/2016/09/interview-coach-john-sawatsky-teaches-espns-top-talent/) confirms "for eight years" ✓. However, the primary inline citation (Bleacher Report blog) returns HTTP 500. The content is accurate but the dead URL needs to be replaced with a working one.
- **Fix:** Replace the Bleacher Report URL with the ESPN Front Row article or the Poynter Eddy 2008 article already listed in the Sources block.

### Claim 21 — Sawatsky framework: "open, neutral, and lean"
- **Text:** "Open: what / how / why rather than yes/no. Neutral: free of loaded words or implied judgments. Lean: brief in length and conceptually simple"
- **Cited source:** Bleacher Report blog (dead)
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** The ESPN and Poynter sources confirm "open, neutral, lean" with identical definitions ✓. The citation URL is dead but the content is correct.

### Claim 22 — Caro's SU ("Shut Up") annotation
- **Text:** "The central technique is the marginal 'SU' — *Shut Up* — written when an interview is going well, to remind himself to let silence work"
- **Cited source:** NPR 2019; Reardon book review
- **Confidence tag:** `[reported — Caro's *Working* not directly accessed; the SU technique is widely reported in book reviews and interviews]`
- **Verdict:** Accurate
- **Detail:** The Reardon book review (fetched) quotes Caro directly: "When I'm waiting for the person I'm interviewing to break a silence by giving me a piece of information I want, I write 'SU' (for Shut UP!) in my notebook." ✓ Confidence tag `[reported]` is appropriate.

### Claim 23 — Caro and wife "used steno notebooks to track demographic data at Jones Beach"
- **Text:** "he and his wife Ina Caro used steno notebooks to track demographic data at Jones Beach as physical artifacts of the investigation"
- **Cited source:** Patrick T. Reardon book review (https://patricktreardon.com/book-review-working-researching-interviewing-writing-by-robert-a-caro/)
- **Confidence tag:** `[reported]`
- **Verdict:** **MAJOR ISSUE — misattribution**
- **Detail:** The Jones Beach / steno notebook claim is **factually correct** (confirmed via NPR/Smithsonian Magazine: "Robert Caro and his wife Ina used a steno notebook to track the racial demographics of Jones Beach-goers" — noting three columns for white, Black, and Hispanic beachgoers to document Robert Moses's discriminatory bridge height policy). However, this claim **does not appear in the Reardon book review** (confirmed via WebFetch). The Reardon review discusses Caro's legal-pad writing practice, not steno notebooks or Jones Beach. The citation is misattributed.
- **Cross-reference:** Smithsonian Magazine (https://www.smithsonianmag.com/history/rifling-through-archives-legendary-historian-robert-caro-180985956/) and NPR contain the Jones Beach / steno notebook claim.
- **Fix:** Replace the Reardon citation for this specific claim with the Smithsonian Magazine or NPR source that actually contains it. Retain `[reported]` tag since the primary (*Working*) has not been directly accessed.

### Claim 24 — Caro: "While I am aware that there is no Truth, there are Facts, objective facts. Discernible and verifiable"
- **Text:** Attribution to NPR 2019; tagged `[paraphrased — exact quote attributed to Caro's *Working* but not verified against primary text]`
- **Cited source:** NPR 2019
- **Confidence tag:** `[paraphrased — not verified against primary text]`
- **Verdict:** Accurate handling — appropriately flagged as paraphrase. The NPR URL timed out during fetch but this is handled correctly in the document.

### Claim 25 — Mueller & Oppenheimer 2014: "samples ranging from 67 to 151"
- **Text:** "three studies (samples ranging from 67 to 151)"
- **Cited source:** Mueller & Oppenheimer 2014
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** This figure (67–151 across the three studies) is confirmed via multiple secondary sources including journalistic coverage from The Journalist's Resource and secondary academic literature. ✓

### Claim 26 — Mueller & Oppenheimer: laptop note-takers "performed worse on conceptual questions" and "tended to transcribe verbatim"
- **Text:** "laptop note-takers performed worse on conceptual questions and tended to transcribe verbatim; the interpretation was that longhand forces *deeper encoding* via paraphrase"
- **Cited source:** Mueller & Oppenheimer 2014
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Accurate
- **Detail:** All secondary sources confirm these as the study's findings and the authors' interpretation ✓

### Claim 27 — Morehead, Dunlosky & Rawson 2019: four conditions tested, no consistent performance difference
- **Text:** "Across two experiments — and a meta-analysis of direct replications — performance did not consistently differ between longhand, laptop, eWriter, or even *no-notes* groups; small non-significant trends favored longhand"
- **Cited source:** Morehead, Dunlosky & Rawson 2019 via ERIC abstract
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** ERIC abstract confirms: "performance did not consistently differ between any groups (experiments 1 and 2), including a group who did not take notes (experiment 2)"; "A meta-analysis (combining direct replications) of test performance revealed small (nonsignificant) effects favoring longhand" ✓

### Claim 28 — Urry et al. 2021: 145 Tufts undergraduates, equivalent performance, "negligible" mini-meta-analysis
- **Text:** "The Urry team preregistered and ran a direct replication with 145 Tufts undergraduates. Laptop participants did take more verbatim notes — the note-content effect replicated — but did *not* perform worse on the quiz; performance did not differ between conditions"
- **Cited source:** Urry et al. 2021; OSU blog; Everyday Research Methods
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** OSU blog confirms: 145 Tufts undergraduates ✓; no performance difference ✓; note-content effect replicated ✓. Everyday Research Methods confirms "negligible" effect size language from the mini-meta-analysis ✓.

### Claim 29 — Slamecka & Graf 1978: "five experiments comparing memory for words generated by subjects versus the same words simply presented to be read… Generation produced superior recognition, free recall, and cued recall across all five experiments"
- **Text:** As quoted
- **Cited source:** SCIRP citation-index; Matuschak notes
- **Confidence tag:** `[reported — original PDF behind paywall; abstract and result verified against multiple secondary citations]`
- **Verdict:** Accurate
- **Detail:** The Matuschak notes (fetched) accurately describe the five experiments and confirm the generation effect held across recognition, free recall, and cued recall ✓. The SCIRP URL is a bibliography stub, not the paper itself (flagged in source review), but the claim is correct.

### Claim 30 — Walter Pauk: Cornell Notes system, "introduced in the 1950s," first edition of *How to Study in College* "1962," "11th edition"
- **Text:** "Walter Pauk, education professor at Cornell University, introduced the Cornell Notes system in the 1950s and popularized it in *How to Study in College* (Houghton Mifflin, first edition 1962, currently in its 11th edition)"
- **Cited source:** Cornell Notes Wikipedia; Cornell Alumni article
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Cornell Alumni article confirms: "1950s" ✓; first edition promoted via *How to Study in College* with the book confirmed in print through at least 11th edition ✓. Wikipedia Wikipedia confirms Pauk was "an education professor at Cornell University" ✓. First edition 1962 confirmed via Cornell Alumni article.

### Claim 31 — Cornell Notes: three regions (notes column, cue column, summary band)
- **Text:** "The page is divided into three regions: a wide right-hand 'notes' column for in-the-moment capture, a narrow left-hand 'cue' column for questions generated during review, and a bottom 'summary' band for post-session distillation"
- **Cited source:** Cornell University Learning Strategies Center
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Cornell Alumni article confirms the three-region structure: wider right column for notes, narrower left column for questions, bottom summary section ✓

### Claim 32 — *Zubulake v. UBS Warburg*: three-element spoliation test
- **Text:** "The three-element spoliation test from the *Zubulake* line: (1) the party had an obligation to preserve the evidence when destroyed, (2) the records were destroyed with a culpable state of mind, and (3) the destroyed evidence was relevant to the claim or defense"
- **Cited source:** Quimbee summary; Attested.legal
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** The three-element test is confirmed verbatim via a Casemine fetch of the full Zubulake opinion text: "(1) that the party having control over the evidence had an obligation to preserve it at the time it was destroyed; (2) that the records were destroyed with a 'culpable state of mind'; and (3) that the destroyed evidence was 'relevant' to the party's claim or defense." ✓

### Claim 33 — *Zubulake*: "duty to preserve material evidence arises not only during litigation but also extends to that period before the litigation when a party reasonably should know that the evidence may be relevant to anticipated litigation"
- **Text:** As quoted
- **Cited source:** Quimbee (paywalled); propertyinsurancecoveragelaw.com PDF (binary/unreadable); Wikipedia
- **Confidence tag:** `[reported — primary opinion text accessible via the PDF; specific quote verified against secondary summaries]`
- **Verdict:** Accurate — doctrine is correctly stated, though the primary PDF was unreadable in the source review. Wikipedia confirms: "defendant had a duty to preserve evidence since it should have known that it would be relevant for future litigation" ✓. Multiple Zubulake secondary sources confirm the pre-litigation preservation duty.

### Claim 34 — FRCP 37(e) amended in 2015 codified the ESI spoliation framework
- **Text:** "Federal Rule of Civil Procedure 37(e), amended in 2015, codified the ESI portion of this framework"
- **Cited source:** Wikipedia, Zubulake
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate — FRCP 37(e) amendment effective December 1, 2015 ✓. Multiple legal sources confirm this codified the ESI spoliation standards.

### Claim 35 — Patrick Radden Keefe: deliberately notebook-free opening with Brettler family in *London Falling*
- **Text:** "Keefe, *The New Yorker* staff writer and author of *Empire of Pain* and *Say Nothing*, describes a deliberately notebook-free opening encounter with the Brettler family for his book *London Falling*: no notebook, no recorder, entirely conversational"
- **Cited source:** Nieman Storyboard 2026
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Nieman Storyboard article (fetched) quotes Keefe directly: "Our initial conversation … I didn't even take out a notebook. I wasn't recording it. It was entirely just conversation." ✓ Book title *London Falling* ✓.

### Claim 36 — Keefe's book subjects (*Empire of Pain* and *Say Nothing*)
- **Text:** "author of *Empire of Pain* and *Say Nothing*"
- **Cited source:** Implicit — widely known
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate — Keefe is the author of both ✓

### Claim 37 — Keefe at *The New Yorker*
- **Text:** "*The New Yorker* staff writer"
- **Cited source:** Implicit
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate ✓

### Claim 38 — Phase 2 flag: Whisper hallucination "roughly 1% of the time" — missing "~40% harmful" qualifier
- **Text (Implications, line 169):** "the Transcription & Tooling document catalogued why 2026 ASR still hallucinates roughly 1% of the time"
- **Cited source:** Cross-reference to Transcription & Tooling document
- **Confidence tag:** None (it is a cross-reference to another lens document)
- **Verdict:** Minor Issue
- **Detail:** The 1% figure itself is not wrong — the Transcription & Tooling lens confirms this figure (sourced to Koenecke et al. FAccT 2024). However, the Phase 2 consistency check flagged that the transcription-tooling document treats the "~40% of hallucinations contained explicit harms" as the operationally consequential companion to the 1% rate — and this document drops that qualifier. This is a framing omission, not a factual error; the 1% number is accurate. The document should add "with approximately 40% of those hallucinations containing explicit harms" to match the transcription-tooling document's framing.
- **Impact:** Low — does not change the argument; affects rhetorical precision.

### Claim 39 — AICPA AU-C 230: "experienced auditor, having no previous connection with the audit" standard — exact language
- **Text:** "sufficient to enable an experienced auditor, having no previous connection with the audit, to understand the nature, timing, and extent of the audit procedures performed, the results of the audit procedures performed and the evidence obtained, and the conclusions reached"
- **Cited source:** AICPA AU-C 230 (primary PDF, now redirected); Deloitte DART (subscription required)
- **Confidence tag:** `[reported — paraphrased from secondary; primary PDF retrieved but not fully extractable]`
- **Verdict:** Accurate
- **Detail:** The Sawyer Assurance source confirms the "experienced auditor, having no previous connection with the audit" standard language. The exact quoted text is close to the standard's language; the Sawyer source confirms "an experienced auditor, having no previous connection with the audit, to understand." ✓

### Claim 40 — AU-C 230 and AS 1215: "conclusions reached on significant matters and the reasoned basis for those conclusions"
- **Text (§4, audit distillation section):** "AU-C 230 and AS 1215 require that working papers show 'the conclusions reached on significant matters and the reasoned basis for those conclusions'"
- **Cited source:** Sawyer Assurance summary of AU-C 230; PCAOB AS 1215
- **Confidence tag:** `[reported / verified]`
- **Verdict:** Minor Issue
- **Detail:** PCAOB AS 1215 (para. .06A) uses the phrase "conclusions reached on significant matters" but does not explicitly use "reasoned basis" — the standard says the experienced auditor must be able to "understand…the conclusions reached." The Sawyer Assurance secondary uses the phrase "significant findings or issues arising during the audit, the conclusions reached thereon, and significant professional judgments" — no "reasoned basis" language. The phrase "reasoned basis" appears to be the document author's synthesis rather than a direct quotation from either standard. The `[reported / verified]` mixed tag is imprecise for what is partly a paraphrase.
- **Fix:** Change the quotation marks to a paraphrase or locate the exact language in either standard. The claim is directionally accurate — both standards require conclusions to be documented with adequate explanation — but should not be presented as a direct quotation.

### Claim 41 — PCAOB AS 1215: "experienced auditor" definition — paragraph reference
- **Text:** The document does not cite the specific paragraph; it quotes the standard accurately ("an experienced auditor with no prior connection must be able to understand…")
- **Cited source:** PCAOB AS 1215
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate — para. .06A defines experienced auditor and the quoted standard matches ✓

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | Weed 1968 cited "over 2,000 academic articles" | **Major** | Cited source (Buchanan PMC5373762) does not contain this claim; actual citation count is ~1,020–1,044 | None — the conclusion about Weed's influence is accurate; the specific number is fabricated |
| 2 | "Foltz et al., 2024" note-bloat article | **Major** | Wrong authors (Genes et al.), wrong year (2025), wrong journal description (*JACEP Open*) | None — the note-bloat content is accurate; attribution and citation are entirely wrong |
| 3 | *Hickman v. Taylor* tagged `[verified]` | **Major** | Justia URL returns HTTP 403; `[verified]` tag is false; Cornell LII URL is accessible | None — the substantive legal claim is correct; only the confidence tag and URL are wrong |
| 4 | Caro Jones Beach steno-notebook misattribution | **Major** | Claim is factually correct but attributed to Reardon review which does not contain it | None — the detail is accurate; citation needs correction to Smithsonian/NPR source |
| 5 | Colorado Lawyer "never show" paraphrase | Minor | Article says "may make sense to avoid" — not a categorical "never"; law stated as unsettled | None — direction is correct; conditional language should be preserved |
| 6 | PCAOB 14-day rule: 2024 amendment context missing | Minor | Factually correct but omits PCAOB Release 2024-004 adoption date and tiered rollout | None — the current rule is accurately described; historical context is missing |
| 7 | Whisper 1% framing — drops "~40% harmful" qualifier | Minor | 1% figure is accurate; missing the companion harm-rate qualifier from transcription-tooling | Low — softens the rhetorical force of the transcription-risk argument |
| 8 | "Reasoned basis" quotation marks on AU-C 230/AS 1215 | Minor | Phrase not in either standard's exact text; should be paraphrase, not quoted text | None — directionally accurate; minor presentation issue |
| 9 | Bleacher Report URL (Sawatsky) — dead link | Minor | HTTP 500; cited URL is inaccessible | None — claim is accurate; needs a working replacement URL |

---

## Patterns

**Confidence-tag discipline is generally strong** — the document uses `[verified]`, `[reported]`, `[contested]`, and `[paraphrased]` consistently and appropriately throughout. The *Hickman* `[verified]` tag is the only case where a `[verified]` tag is demonstrably wrong. The document sets a high standard for tagging (e.g., the Weed NEJM paywall is handled correctly) and mostly meets it.

**Fabricated statistics appear once** — the "over 2,000 academic articles" for the Weed 1968 NEJM paper is the one instance of an unsupported specific number in the document. It appears to be AI-generated filler inserted without primary-source verification. No other statistics show this pattern.

**Legal characterizations are accurate** — the FRE quotations are verbatim-accurate. The Hickman, Zubulake, and FRCP descriptions accurately represent the doctrine. The one Hickman characterization issue (claim 6) is a summary-level imprecision, not an inversion.

**Citation-level errors cluster on secondary and literary sources** — The Foltz→Genes, Reardon→Smithsonian misattributions both involve the document's literary/clinical secondary literature, not its legal or psychology core. These are the riskier territory for AI-assisted research, consistent with the Known Failure Modes pattern in CLAUDE.md.

**No statistic inversions detected** — the Morehead, Urry, and Mueller & Oppenheimer findings are all correctly characterized. The replication failures are not over-stated; the note-content effect's persistence is acknowledged.

**No fabricated direct quotes detected** — all direct quotations checked (FRE rules, Poynter, Caro SU, PCAOB AS 1215) match their sources. The Caro "no Truth, there are Facts" quote is correctly tagged `[paraphrased]` rather than presented as verified. The Colorado Lawyer is the one instance where a paraphrase is slightly hardened ("never show" vs. "may make sense to avoid") — not fabrication, but overstatement.

---

## Recommendations

### Critical fixes (before synthesis)

1. **Weed citation count:** Remove or correct. Replace "referenced in over 2,000 academic articles ([Buchanan J., *Applied Clinical Informatics*])" with "referenced in approximately 1,000 academic articles as of 2026 ([Semantic Scholar, May 2026](https://www.semanticscholar.org/paper/Medical-records-that-guide-and-teach.-Weed/bb256c78e4e8b331f3568787c0b52f1747c7c80a))" and remove Buchanan as the citation for this claim.

2. **Foltz → Genes authorship correction:** Replace all occurrences of "Foltz et al., 'Addressing Note Bloat,' 2024" with "Genes N et al., 'Addressing Note Bloat: Solutions for Effective Clinical Documentation,' *JACEP Open* 6(1):100031, 2025." Correct the Sources block entry to: `[Genes N, Sills J, Heaton HA, Shy BD, Scofi J (2025). "Addressing Note Bloat," *JACEP Open* 6(1):100031, PMC11852943]`.

3. **Hickman confidence tag:** Replace `[verified]` on the Justia URL with either:
   - `[verified]` on the Cornell LII URL (https://www.law.cornell.edu/supremecourt/text/329/495) if the document author can confirm that URL was used for verification, OR
   - `[reported — Justia URL returns 403; substantive claim verified via Florida Bar Journal secondary and Cornell LII]` to match recording-law.md

4. **Jones Beach steno-notebook attribution:** Replace the Reardon book review citation for the Jones Beach claim with the Smithsonian Magazine source (https://www.smithsonianmag.com/history/rifling-through-archives-legendary-historian-robert-caro-180985956/) and retain `[reported]` confidence tag.

### Minor fixes (before synthesis)

5. **Colorado Lawyer paraphrase:** Soften "the practical advice is to never show a witness a document that contains opinion work product" to "the practical advice is to consider avoiding giving a witness documents containing opinion work product during preparation" — preserving the conditional language from the source.

6. **Whisper 1% framing:** In the Implications section (line 169), add "with approximately 40% of those hallucinations containing explicit harms" to align with the transcription-tooling document.

7. **AU-C 230 / AS 1215 "reasoned basis":** Remove quotation marks from "reasoned basis" or replace with the actual standard language: "conclusions reached on significant matters" (from Sawyer Assurance's summary of AU-C 230 § .08).

8. **Sawatsky / Bleacher Report dead URL:** Replace with ESPN Front Row article: https://www.espnfrontrow.com/2016/09/interview-coach-john-sawatsky-teaches-espns-top-talent/ — this is the primary ESPN institutional source that independently confirms the "eight years" figure and the "open, neutral, lean" framework.
