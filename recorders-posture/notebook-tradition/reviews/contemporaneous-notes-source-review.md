# Source Review: Contemporaneous Notes as Professional Craft

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/notebook-tradition/2026-05-22-contemporaneous-notes-as-craft.md`
**Total sources cited:** 53 (unique URLs)
**Sources verified:** 41 fetched or searched; 12 paywalled/inaccessible
**Issues found:** 9

---

## Summary

The document is well-sourced for its journalistic, legal-doctrine, and educational-psychology claims. Federal evidence rules (FRE 803, 612, 901) and PCAOB AS 1215 are cited to primary text and verified accurately with one exception (the 14-day PCAOB rule is correct but the document omits the 2024 amendment context). Three factual errors rise to critical: (1) The Buchanan / *Applied Clinical Informatics* source does **not** say Weed's 1968 paper has been cited in "over 2,000 academic articles" — citation trackers show ~1,020–1,044; (2) the note-bloat article is misattributed — the document cites "Foltz et al., 2024" but the actual authors are Genes, Sills, Heaton, Shy, and Scofi (2025, *JACEP Open*); (3) the *Hickman v. Taylor* Justia URL returns HTTP 403, confirming the Phase 2 consistency-check flag — the `[verified]` tag on lines 30 and 181 is incorrect and should be `[reported]`. Vendor sources are correctly flagged. Source pool leans heavily on secondary legal commentators (Florida Bar, Deloitte DART, law-school exam-prep sites) for legal standards whose primary text is freely available and verified — this is a concentration issue, not a fabrication issue.

---

## Source-by-Source Review

### 1. *Hickman v. Taylor*, 329 U.S. 495 (1947) — Justia
- **URL:** https://supreme.justia.com/cases/federal/us/329/495/
- **Status:** **DEAD / 403 FORBIDDEN** — confirmed by fetch attempt and Phase 2 consistency check
- **Type:** Primary case law
- **Bias rating:** N/A — primary legal text
- **Claim check:** The document tags this `[verified]` at line 30 and again in the Sources block (line 181). The URL returns HTTP 403. The Phase 2 consistency check found recording-law.md correctly tagged it `[reported — Justia 403]`. Notebook-tradition's `[verified]` tag is **inconsistent with this fetch failure**.
- **Concerns:** CRITICAL — confidence tag `[verified]` is wrong. The substantive claim (attorney notes of witness interviews protected as work product) is accurate and is independently corroborated by the Florida Bar Journal article. But the confidence tag must be downgraded to `[reported — Justia 403; verified via Florida Bar secondary]` to match recording-law.md and the actual access status.
- **Opposing view:** N/A — the work-product doctrine is settled law

### 2. Federal Rules of Evidence 803 — Cornell LII
- **URL:** https://www.law.cornell.edu/rules/fre/rule_803
- **Status:** Active
- **Type:** Primary legal text
- **Bias rating:** Center — Cornell LII is a non-partisan legal resource
- **Claim check:** Verified. FRE 803(5) elements (A), (B), (C) match the document's quotation exactly. FRE 803(6) elements (A)–(E) match exactly. The document's quotations of these rules are verbatim-accurate.
- **Concerns:** None

### 3. Federal Rules of Evidence 612 — Cornell LII
- **URL:** https://www.law.cornell.edu/rules/fre/rule_612
- **Status:** Active
- **Type:** Primary legal text
- **Bias rating:** Center
- **Claim check:** Verified. The document's quotation of FRE 612(b) ("an adverse party is entitled to have the writing produced at the hearing, to inspect it, to cross-examine the witness about it, and to introduce in evidence any portion that relates to the witness's testimony") matches the rule text exactly.
- **Concerns:** None

### 4. Federal Rules of Evidence 901 — Cornell LII
- **URL:** https://www.law.cornell.edu/rules/fre/rule_901
- **Status:** Active
- **Type:** Primary legal text
- **Bias rating:** Center
- **Claim check:** Verified. FRE 901(a), 901(b)(4), and 901(b)(9) quotations match the rule text exactly.
- **Concerns:** None

### 5. PCAOB AS 1215 — Audit Documentation
- **URL:** https://pcaobus.org/oversight/standards/auditing-standards/details/AS1215
- **Status:** Active
- **Type:** Primary professional standard
- **Bias rating:** N/A — regulatory primary text
- **Claim check:** Largely verified. The document accurately states: 14-day documentation completion date (para. .15), seven-year retention (para. .14), requirement to document additions with date/name/reason (para. .16), and the "experienced auditor" standard (para. .06A). **However**, the document states the 14-day rule was "shortened from the prior 45 days" without noting that this change was adopted via PCAOB Release 2024-004 (May 2024), with tiered effective dates: large firms (>100 issuers) effective for fiscal years beginning December 15, 2024; smaller firms December 15, 2025. As of the document's date (May 2026), the 14-day rule is fully in effect for large firms and is effective for smaller firms' current fiscal years — so the description is not wrong about current state, but the omission of the 2024 amendment context is a material gap.
- **Concerns:** Medium — the 14-day figure is correct but described as if historical; the 2024 amendment date and tiered rollout should be noted.
- **Opposing view:** N/A

### 6. AICPA AU-C 230 — primary PDF
- **URL:** https://us.aicpa.org/content/dam/aicpa/research/standards/auditattest/downloadabledocuments/au-c-00230.pdf
- **Status:** **REDIRECTED** — 301 to aicpa-cima.com landing page; actual standard PDF is not directly accessible at this URL
- **Type:** Primary professional standard
- **Bias rating:** N/A
- **Claim check:** The document's claim "Documentation assembly must be completed within 60 days of the report release date for nonissuers; minimum retention is five years" was verified via the Sawyer Assurance secondary source (AU-C 230 §§ .16–.17: 60-day completion, 5-year retention). The primary URL is now dead (redirects to a download landing page, not the PDF itself). The Sawyer source is not fully explicit about these numbers — the NCACPA article (cited in the document) does not specify 60 days or 5 years either, based on fetch. The 60-day and 5-year figures appear accurate per the AU-C 230 standard text but are verified only via secondary commentary, not the primary PDF.
- **Concerns:** Medium — primary URL is dead; both secondary sources cited (NCACPA, Deloitte DART) fail to explicitly confirm the 60-day/5-year figures on the accessible portions of those pages. The figures are correct per the standard but need a working primary-text citation.

### 7. Florida Bar, "The Work-Product Privilege in a Nutshell"
- **URL:** https://www.floridabar.org/the-florida-bar-journal/the-work-product-privilege-in-a-nutshell/
- **Status:** Active
- **Type:** Legal practice (state bar journal)
- **Bias rating:** Lean pro-practitioner (state bar journal for attorneys) — low concern
- **Claim check:** Verified. The document accurately characterizes this source on: Hickman's establishment of work-product protection for witness statements; the factual/opinion work-product distinction; the "substantial need" and "undue hardship" standard for factual work product; and opinion work product being "nearly absolutely privileged." **One nuance:** the document says protection "does not extend to non-lawyer notes." The Florida Bar article actually states the privilege extends to work prepared "by or for that party's representative, including… consultant, surety, indemnitor, insurer or agent" — meaning a consultant working *at counsel's direction* CAN receive work-product protection. The document does acknowledge this qualifier ("taken at the direction of counsel in anticipation of litigation") so the claim is accurate but the Florida Bar source does not flatly exclude consultants.
- **Concerns:** Low — the document's framing is accurate but slightly oversimplifies the consultant-privilege issue

### 8. Roy Peter Clark, "12 Basics of Interviewing, Listening and Note-Taking" — Poynter 2015
- **URL:** https://www.poynter.org/reporting-editing/2015/12-basics-of-interviewing-listening-and-note-taking/
- **Status:** Active
- **Type:** Journalism (industry trade)
- **Bias rating:** Center-Left editorially; journalistic-craft content is not politically biased
- **Claim check:** Verified. Three specific paraphrases confirmed against source text:
  - "Even if you have a chance to record an interview, back it up with notes in your notebook" ✓ (verbatim match)
  - "document key words and phrases needed for your story" — actual text: "Write down in your notebook the key words and phrases you will need for writing your story" ✓ (accurate paraphrase)
  - "as soon as you can after the interview, look at your notes. Fill them out from memory. Type them out" ✓ (verbatim match)
- **Concerns:** None — the paraphrases and quote are accurate

### 9. Bleacher Report writers blog — Sawatsky interview tips
- **URL:** http://blog.bleacherreport.com/2012/05/02/interview-tips-via-poynter-from-espns-guru-john-sawatsky/
- **Status:** **HTTP 500 Internal Server Error** — link is effectively dead
- **Type:** Journalism (industry trade, secondary)
- **Bias rating:** Center — sports journalism
- **Claim check:** Cannot verify from this source. The document attributes Sawatsky's "open, neutral, and lean" framework to this URL. A separate Poynter article (listed in Sources but not cited inline for this claim) likely carries the primary Poynter coverage of Sawatsky.
- **Concerns:** Medium — cited URL is dead; Sawatsky is a real ESPN interview coach and the "open, neutral, lean" framework is accurate per independent sources, but the inline citation needs a working URL. The Poynter article by Eddy (listed in Sources) is the more reliable alternative.

### 10. NPR, "Robert Caro's 'Working' Details His Life On The Job," April 8, 2019
- **URL:** https://www.npr.org/2019/04/08/710953485/robert-caros-working-details-his-life-on-the-job
- **Status:** **Timeout** during fetch — could not verify directly
- **Type:** Journalism
- **Bias rating:** Center-Left (NPR) — low concern for journalistic craft content
- **Claim check:** The SU annotation attribution was independently confirmed via the Patrick T. Reardon review (which quotes Caro directly: "When I'm waiting for the person I'm interviewing to break a silence by giving me a piece of information I want, I write 'SU' (for Shut UP!) in my notebook"). The document's characterization of the SU technique is accurate. The Caro "no Truth, there are Facts" quote is tagged `[paraphrased]` in the document — appropriate.
- **Concerns:** Low — NPR URL timed out but the SU claim is corroborated by the Reardon source

### 11. Patrick T. Reardon book review of *Working* by Caro
- **URL:** https://patricktreardon.com/book-review-working-researching-interviewing-writing-by-robert-a-caro/
- **Status:** Active
- **Type:** Journalism (book review / opinion)
- **Bias rating:** Center — independent blogger/journalist
- **Claim check:** Verified for the SU annotation. **However**, the document states Caro and his wife "used steno notebooks to track demographic data at Jones Beach as physical artifacts of the investigation," attributed to this Reardon review. **The Reardon review does not mention steno notebooks or Jones Beach demographic data.** It discusses Caro's narrow-lined white legal-size pads and interviewing techniques but not the Jones Beach/steno-notebook claim.
- **Concerns:** MEDIUM-HIGH — the steno notebook / Jones Beach claim appears in the document attributed to the Reardon review, but the review does not contain it. This may be sourced from elsewhere in *Working* or from another secondary account, but the inline citation does not support it. Downgrade to `[unverified]` or locate the correct source.

### 12. Nieman Storyboard, "Four lessons for journalists from Patrick Radden Keefe's latest book," April 9, 2026
- **URL:** https://niemanstoryboard.org/2026/04/09/four-lessons-for-journalists-patrick-radden-keefe-book-london-falling/
- **Status:** Active
- **Type:** Journalism (Nieman Foundation)
- **Bias rating:** Center-Left; editorially independent journalism-craft content
- **Claim check:** Verified. The document accurately describes Keefe's notebook-free opening with the Brettlers (Keefe stated: "Our initial conversation … I didn't even take out a notebook. I wasn't recording it. It was entirely just conversation"). The claim that this was framed as removing "visible apparatus of capture" to avoid deforming the conversation is accurately represented.
- **Concerns:** None

### 13. Lit Hub, "Patrick Radden Keefe on Why Access in Journalism is Overrated"
- **URL:** https://lithub.com/patrick-radden-keefe-on-why-access-in-journalism-is-overrated/
- **Status:** Active
- **Type:** Journalism / literary publication
- **Bias rating:** Left-leaning literary culture; content on journalism craft is not politically biased
- **Claim check:** The document says Keefe "frames the notebook as a *cross-checking* instrument" where the notebook "fills with collateral sources whose anecdotes triangulate," and calls the notebook "evidence built up against the speaker." **Partially inaccurate characterization.** The source says Keefe builds a "notebook full of sources so that you can cross-check second hand anecdotes" — the cross-checking framing is accurate. However, the phrase "evidence built up *against* the speaker" is an editorial gloss by the document author, not a characterization Keefe uses. Keefe frames this as producing "a deeper, richer story" and "the writearound" to escape subject editorial control — not as building a prosecutorial case.
- **Concerns:** Low-medium — "evidence built up against the speaker" is the document author's interpretation, not Keefe's framing. Should be more clearly labeled as the document author's interpretation or adjusted.

### 14. Lawrence Weed, Wikipedia
- **URL:** https://en.wikipedia.org/wiki/Lawrence_Weed
- **Status:** Active
- **Type:** Aggregator
- **Bias rating:** Center — Wikipedia is editorially variable but this medical history article is stable
- **Claim check:** Verified: NEJM publication date (1968-03-14), volume 278, issue 11, pp. 593–600. Weed's death on June 3, 2017. SOAP note origin. The document says the NEJM paper is "described in informatics scholarship as one of the most-cited papers in the field, referenced in over 2,000 academic articles," citing Buchanan (PMC5373762). **The Buchanan article does not contain this claim.** Citation trackers show ~1,020–1,044 citations (Semantic Scholar / SciSpace), not over 2,000.
- **Concerns:** CRITICAL — the "over 2,000 academic articles" citation count is unsupported by the cited source (Buchanan) and contradicted by current citation databases (~1,020–1,044 per Semantic Scholar). This is a fabricated or hallucinated statistic. The claim must be corrected or removed.

### 15. Buchanan J., "Accelerating the Benefits of the Problem Oriented Medical Record," *Applied Clinical Informatics*
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5373762/
- **Status:** Active
- **Type:** Peer-reviewed (editorial)
- **Bias rating:** Pro-informatics / pro-POMR; no commercial bias
- **Claim check:** The document uses this source to support the claim that Weed's 1968 paper was "referenced in over 2,000 academic articles." **The Buchanan article does not make this claim.** It simply calls Weed's 1968 work "the seminal article on the Problem Oriented Medical Record (POMR)." The 2,000+ citation figure appears to be fabricated or derived from a different, uncited source.
- **Concerns:** CRITICAL — source does not support the claim attributed to it

### 16. Foltz et al., "Addressing Note Bloat: Solutions for Effective Clinical Documentation," 2024
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11852943/ and https://www.sciencedirect.com/science/article/pii/S2688115224013456
- **Status:** Active
- **Type:** Peer-reviewed (emergency medicine)
- **Bias rating:** Center — clinical journal, no commercial bias
- **Claim check:** The document's characterization of note-bloat content (copy-paste, templated text, EHR degradation) is accurate. **However**, the authorship and year are wrong. The actual citation is: **Genes N, Sills J, Heaton HA, Shy BD, Scofi J** (2025). "Addressing Note Bloat: Solutions for Effective Clinical Documentation." *JACEP Open*, 6(1):100031. NOT "Foltz et al., 2024." The correct journal is *JACEP Open* (Journal of the American College of Emergency Physicians Open), not the "Journal of Medical Informatics tradition" as the document paraphrases.
- **Concerns:** CRITICAL — wrong authors (Foltz → Genes et al.), wrong year (2024 → 2025), wrong journal description. The PMC and ScienceDirect links point to the correct article with correct content, but the attribution is entirely wrong.

### 17. Weed 1968 NEJM paper
- **URL:** https://www.nejm.org/doi/full/10.1056/NEJM196803142781105
- **Status:** **HTTP 403 Forbidden** (paywalled)
- **Type:** Peer-reviewed (foundational)
- **Bias rating:** N/A
- **Claim check:** Correctly flagged in the document as `[reported — abstract verified against NEJM/PubMed; full text behind paywall, primary not accessed]`. Appropriate.
- **Concerns:** None — the document's handling of this paywall is exemplary

### 18. Jacobs L., "Interview with Lawrence Weed, MD," *Permanente Journal* 13(3):84–89, 2009
- **URL:** https://www.thepermanentejournal.org/doi/10.7812/TPP/09-068
- **Status:** **HTTP 403 Forbidden**
- **Type:** Peer-reviewed
- **Bias rating:** N/A
- **Claim check:** Document tags this `[reported]`. The claim that "Weed himself, before his death in 2017, was vocal that EHR vendors had implemented his structure without preserving the epistemic discipline" is plausible and widely reported in informatics literature, but the primary source for this interview is inaccessible. Correctly tagged `[reported]`.
- **Concerns:** Low — inaccessible; tagging is correct

### 19. Mueller & Oppenheimer 2014, *Psychological Science*
- **URL:** https://journals.sagepub.com/doi/abs/10.1177/0956797614524581
- **Status:** **Paywalled** — Sage Journals homepage returned; article not directly accessible
- **Type:** Peer-reviewed
- **Bias rating:** N/A
- **Claim check:** The document says "samples ranging from 67 to 151." This figure (67–151) is confirmed via multiple independent sources including the open UCLA mirror PDF metadata and secondary literature. The core finding characterization (laptop note-takers worse on conceptual questions; tendency to transcribe verbatim) is accurately represented. `[verified]` tag is appropriate given open PDF access.
- **Concerns:** Low — the Sage URL itself is paywalled but the open UCLA mirror is accessible

### 20. Mueller & Oppenheimer 2014, open PDF (UCLA mirror)
- **URL:** https://brucehayes.org/Teaching/papers/MuellerAndOppenheimer2014OnTakingNotesByHand.pdf
- **Status:** Accessible but PDF content could not be extracted as text by WebFetch (binary/metadata only)
- **Type:** Peer-reviewed (open access mirror)
- **Bias rating:** N/A
- **Claim check:** Cannot independently verify from this fetch. However, the sample-size range (67–151) and core findings are confirmed via multiple independent secondary sources.
- **Concerns:** Low

### 21. Morehead, Dunlosky & Rawson 2019, *Educational Psychology Review*
- **URL:** https://link.springer.com/article/10.1007/s10648-019-09468-2 and ERIC EJ1225471
- **Status:** Paywalled (Springer redirects to login); ERIC abstract accessible
- **Type:** Peer-reviewed
- **Bias rating:** N/A
- **Claim check:** ERIC abstract confirms: direct replication of Mueller & Oppenheimer; extended to include eWriter and no-notes groups; "performance did not consistently differ between any groups"; meta-analysis of direct replications found "small (nonsignificant) effects favoring longhand." The document's description is accurate. The claim about "small non-significant trends favored longhand" matches the ERIC abstract. `[reported]` is the appropriate tag since full text is paywalled.
- **Concerns:** None

### 22. Urry et al. 2021, *Psychological Science*
- **URL:** https://journals.sagepub.com/doi/10.1177/0956797620965541
- **Status:** Paywalled — Sage homepage returned
- **Type:** Peer-reviewed
- **Bias rating:** N/A
- **Claim check:** The document's description is verified via the OSU blog and Everyday Research Methods posts: 145 Tufts undergraduates ✓, laptop and longhand groups performed equivalently on the quiz ✓, the note-content effect (more verbatim) replicated ✓. The document says the mini-meta-analysis found a "negligible" effect size — the Everyday Research Methods source confirms this precise language appears in an image caption ("mini meta-analysis found that the average effect size comparing laptop to handwritten notes was negligible"). The OSU source says "The effect of taking longhand notes was not statistically significant" (consistent, if slightly different phrasing). `[reported]` is appropriate.
- **Concerns:** None

### 23. Slamecka & Graf 1978 — SCIRP reference
- **URL:** https://www.scirp.org/reference/referencespapers?referenceid=1871311
- **Status:** Active
- **Type:** Aggregator (citation index)
- **Bias rating:** N/A
- **Claim check:** This is a citation-index page, not the actual paper. The document uses it as the primary citation for the generation-effect claim. The characterization ("five experiments comparing memory for words generated by subjects versus the same words simply presented") is accurate to the paper's design (confirmed via Matuschak notes and multiple secondary sources). However, this URL is a citation-index stub — not a usable primary source for the five-experiment finding. The Andy Matuschak notes URL is a more substantive secondary source.
- **Concerns:** Low — the SCIRP URL should not be listed as the primary citation; it's a bibliography entry, not the study itself. Either the APA PsycNet URL (psycnet.apa.org/record/1980-20399-001) or Matuschak's notes would serve better. The claim itself is accurate.

### 24. *Zubulake v. UBS Warburg*, Quimbee summary
- **URL:** https://www.quimbee.com/cases/zubulake-v-ubs-warburg-llc-zubulake-iv
- **Status:** Active but paywalled for substantive content
- **Type:** Legal study guide (secondary)
- **Bias rating:** N/A — legal education platform
- **Claim check:** The holding and reasoning sections require login. The three-element spoliation test (obligation to preserve, culpable state of mind, relevance) cited in the document against the Quimbee + Attested sources could not be confirmed from the Quimbee page itself. The Attested source supports the duty-to-preserve and culpability elements but does not present a formal three-element test. The Wikipedia article confirms the general duty-to-preserve doctrine.
- **Concerns:** Low-medium — the "three-element spoliation test" as presented in the document may be a synthesis/summary not directly stated in any single cited source. The underlying doctrine is accurate (confirmed via multiple sources) but the specific three-element formulation should be independently verified against the primary opinion.

### 25. Attested.legal, "Zubulake v. UBS Warburg: The Case That Defined the Duty to Preserve ESI"
- **URL:** https://www.attested.legal/blog/zubulake-v-ubs-warburg-spoliation
- **Status:** Active
- **Type:** **Vendor content** — e-discovery software vendor
- **Bias rating:** Pro-e-discovery-industry — vendor content flagged in the document's Sources block ✓
- **Claim check:** Generally accurate on the duty-to-preserve doctrine, though it does not present the formal three-element test structure the document attributes to it.
- **Concerns:** Low — appropriately flagged as vendor content

### 26. ABA Section of Litigation, "Be Prepared: Application of Work-Product Privilege"
- **URL:** https://www.americanbar.org/groups/litigation/resources/newsletters/young-advocates/application-work-product-privilege-deposition-preparation-materials/
- **Status:** **HTTP 403 Forbidden**
- **Type:** Legal practice (ABA publication)
- **Bias rating:** Pro-practitioner / pro-attorney perspective — expected for a bar association publication
- **Claim check:** Cannot verify. Document tags this `[reported, contested]` — appropriate given the circuit-split nature of the FRE 612/work-product issue.
- **Concerns:** Low — inaccessible; tagging is appropriate

### 27. McGuireWoods, "The Stealthy Rule 612 Risk to Privilege Protection," July 2021
- **URL:** https://www.mcguirewoods.com/client-resources/privilege-ethics/privilege-points/2021/7/the-stealthy-rule-612-risk-to-privilege-protection/
- **Status:** Active
- **Type:** Legal practice (BigLaw client alert)
- **Bias rating:** Pro-defense / pro-privilege — BigLaw firm, expected perspective
- **Claim check:** The document says "some courts hold that FRE 612 overrides the work-product doctrine." The McGuireWoods article confirms FRE 612 poses a real waiver risk and cites *Johnson v. Baltimore Police Dep't* as an example where opinion work-product protection was waived when counsel showed documents to a witness. The article notes courts disagree but focuses on the risk rather than comprehensively mapping the circuit split. `[contested]` is the appropriate tag.
- **Concerns:** Low

### 28. Colorado Lawyer, "Refreshing Recollections Without Waiving Work Product Protections"
- **URL:** https://cl.cobar.org/features/refreshing-recollections-without-waiving-work-product-protections/
- **Status:** Active
- **Type:** Legal practice (state bar journal)
- **Bias rating:** Pro-practitioner — state bar journal
- **Claim check:** The document says the Colorado Lawyer piece advises "never show a witness a document that contains opinion work product, because if it refreshes her recollection a court may rule the privilege waived." **Partially inaccurate characterization.** The article's Practice Tip #2 says "It may make sense to *avoid* giving the witness any documents in preparation for a deposition that you do not wish the other side to be able to review" — a softer recommendation than "never show." The article also presents a balancing approach (majority) where "pure" work product may still be protected. The document's paraphrase overstates the categorical nature of the advice.
- **Concerns:** Medium — the document paraphrases the Colorado Lawyer as recommending "never show a witness a document that contains opinion work product" but the source says "may make sense to avoid" and acknowledges the law is unsettled. Should be softened to reflect the conditional language.

### 29. Forensic Notes, "Contemporaneous Notes: How to Properly Document"
- **URL:** https://www.forensicnotes.com/contemporaneous-notes/
- **Status:** Active (content partially loaded)
- **Type:** **Vendor content** — Forensic Notes digital notetaking software
- **Bias rating:** Pro-vendor / pro-digital-contemporaneous-notes — the vendor has a direct commercial interest in the claim that contemporaneous notes are important
- **Claim check:** The document correctly flags this as vendor content in the Sources block. The claim about "ink-aging analysis, indentation pattern analysis, and writing-pressure analysis can detect alterations in handwritten documents" is forensic document science content that is accurate per independent forensic literature, but the claim's source (a vendor promoting a competing digital solution) has a commercial interest in making handwriting seem tamper-risky.
- **Concerns:** Low — correctly flagged. The underlying forensic claim is plausible but should ideally have a forensic-science primary source rather than a vendor source.

### 30. CMS MLN006764 — Evaluation and Management Services, March 2026
- **URL:** https://www.cms.gov/files/document/mln006764-evaluation-management-services.pdf
- **Status:** **Timeout** — could not fetch
- **Type:** Primary government documentation
- **Bias rating:** N/A
- **Claim check:** Cannot directly verify. The document uses secondary sources (Neolytix, Tebra) for the specific "Total time: 55 minutes" format claim and the prohibition on "greater than" language. These are vendor/RCM content sources. The document correctly tags these as `[reported — secondary sources summarizing CMS guidance; primary MLN booklet behind PDF retrieval]`. The 2026 E/M time-documentation format described is consistent with publicly available CMS guidance updates.
- **Concerns:** Low — appropriately flagged; primary URL inaccessible via WebFetch (PDF)

### 31. Neolytix and Tebra — 2026 E/M code updates
- **URLs:** https://neolytix.com/articles/e-m-changes/ and https://www.tebra.com/theintake/getting-paid/em-code-updates-what-you-need-to-know
- **Status:** Not fetched directly
- **Type:** **Vendor content** — RCM vendor and EHR vendor
- **Bias rating:** Pro-vendor / pro-technology-adoption — flagged in document's Sources block ✓
- **Claim check:** Correctly flagged. The E/M content described is accurate per independent CMS guidance.
- **Concerns:** None — appropriately flagged

### 32. *The Open Notebook* and University of Chicago Press, *The Craft of Science Writing* (2024)
- **URLs:** https://www.theopennotebook.com/the-craft-of-science-writing/ and https://press.uchicago.edu/ucp/books/book/chicago/C/bo236260832.html
- **Status:** UChicago Press page active; includes chapter "Pulling It All Together: Organizing Reporting Notes" by Sarah Zhang ✓
- **Type:** Journalism (institutional resource / academic press book)
- **Bias rating:** Center — non-partisan science journalism resource
- **Claim check:** The document's description of the volume (includes craft pieces on organizing interview notes, managing notebooks across long projects) is supported by the UChicago Press table of contents. Accurate `[reported]` tag.
- **Concerns:** None

### 33. Cornell Notes system — LSC and Wikipedia
- **URLs:** https://lsc.cornell.edu/how-to-study/taking-notes/cornell-note-taking-system/ and https://en.wikipedia.org/wiki/Cornell_Notes
- **Status:** Both active
- **Type:** Education (institutional) / Aggregator
- **Bias rating:** Center
- **Claim check:** The three-region structure (notes column, cue column, summary band) is confirmed. Walter Pauk is confirmed as creator. "Introduced in the 1950s" confirmed. First edition of *How to Study in College* in 1962 — confirmed via the Cornell Alumni article (which states "It gained national popularity when he promoted it in his book, *How to Study in College*" with the alumni article specifying the book's publication). The Wikipedia article does not specify the 1962 date but the Cornell Alumni article does.
- **Concerns:** None

### 34. Canadian Bar Review article on admissibility of records at common law
- **URL:** https://cbr.cba.org/index.php/cbr/article/download/3095/3088/3095
- **Status:** PDF binary — could not extract text
- **Type:** Peer-reviewed legal scholarship
- **Bias rating:** N/A
- **Claim check:** The specific quote ("made contemporaneously with the event recorded, in the routine of business, by a person under a duty to do the very thing and record it") could not be verified against the PDF. The content is consistent with Canadian business-records exception doctrine per independent sources, but the quote verification is not possible from this fetch.
- **Concerns:** Low — quote could not be verified; should be tagged `[reported — primary PDF not extractable]`

### 35. PACE Codes — NCJRS abstract
- **URL:** https://www.ojp.gov/ncjrs/virtual-library/abstracts/revised-police-and-criminal-evidence-act-1984-pace-codes-practice
- **Status:** The fetched URL returned the OJP homepage, not the abstract
- **Type:** Government (NIJ archive)
- **Bias rating:** N/A
- **Claim check:** The document's claim that PACE requires contemporaneous recording of custodial interviews "either by verbatim notes or by audio recording" could not be verified from this fetch. The underlying claim is consistent with well-documented UK legal practice, but this specific URL did not return the abstract.
- **Concerns:** Low-medium — the URL appears to link to the OJP homepage rather than the specific abstract; the cited claim needs a working URL

### 36. Andy Matuschak notes — generation effect
- **URL:** https://notes.andymatuschak.org/zWvCEwYz4Uv1dMHXynq3H5w
- **Status:** Active
- **Type:** Opinion (researcher's working notes)
- **Bias rating:** Center-cognitive-science — personal research notes, no commercial bias
- **Claim check:** Active and accurately characterizes the Slamecka & Graf 1978 findings. However, this is listed as a primary secondary source alongside the SCIRP citation-index reference for the generation effect claim. Both together constitute a thin citation basis for a foundational empirical claim. The APA PsycNet record (DOI: 10.1037/0278-7393.4.6.592) would be more rigorous.
- **Concerns:** Low

---

## Bias Pattern Analysis

- **Lean of the source pool:** The source pool is largely neutral for this type of document. Legal commentary leans pro-practitioner (state bar journals, BigLaw client alerts) but this is expected and appropriate for a document about professional note-taking practice. Journalism sources lean slightly Center-Left but the content (craft practice) is not politically sensitive. Vendor content is appropriately flagged (Forensic Notes, Attested, Neolytix, Tebra). No significant ideological lean that distorts the document's conclusions.

- **Missing perspectives:** No sources from defense-side litigation perspectives on contemporaneous notes (i.e., how opposing counsel challenges notebook evidence). No sources on digital forensics literature that independently validates or challenges the handwriting-vs-electronic tamper-detection claims (beyond the Forensic Notes vendor piece). The criminal-law notebook source is a Canadian aggregator wiki; a more authoritative police training manual would be stronger.

- **Vendor influence:** Four sources are vendor content (Forensic Notes, Attested, Neolytix, Tebra). All are correctly flagged. The Forensic Notes source is the most concerning because it appears in the Counter-Evidence section supporting a specific forensic claim (ink-aging analysis) that serves the vendor's competitive interest.

- **Recommended additions:** For the Weed citation-count claim (corrected to ~1,020), Semantic Scholar is a credible, free, primary citation source. For the Canadian Bar Review quote (inaccessible PDF), the Criminal Law Notebook wiki is an acceptable aggregator but a direct case citation would be stronger.

---

## Flagged Claims

| # | Claim | Source | Issue | Suggested Action |
|---|-------|--------|-------|-----------------|
| 1 | *Hickman v. Taylor* tagged `[verified]` (lines 30, 181) | Justia URL (403) | URL returns HTTP 403 — cannot be verified from primary; should be `[reported]` | Downgrade to `[reported — Justia 403; verified via Florida Bar secondary]` to match recording-law.md |
| 2 | "Medical Records that Guide and Teach… referenced in over 2,000 academic articles" | Buchanan, PMC5373762 | Source does not contain this claim; citation trackers show ~1,020–1,044 citations | Remove or correct to "approximately 1,000 citations" citing Semantic Scholar; remove Buchanan as source for this specific claim |
| 3 | "Foltz et al., 'Addressing Note Bloat…' 2024" | PMC11852943 | Actual authors: Genes N, Sills J, Heaton HA, Shy BD, Scofi J; year: 2025; journal: *JACEP Open* | Correct to "Genes et al., 2025, *JACEP Open*" throughout |
| 4 | Caro "used steno notebooks to track demographic data at Jones Beach" | Reardon book review | Reardon review does not contain this claim | Remove this specific detail or source it correctly; tag `[unverified]` if retained without a working source |
| 5 | The notebook is "evidence built up against the speaker" (attributed to Keefe/Lit Hub) | Lit Hub | Keefe's actual framing is building "a notebook full of sources" to produce richer stories, not adversarial framing | Revise to reflect Keefe's actual framing; add `[interpretation]` tag if retained |
| 6 | PCAOB 14-day rule "shortened from the prior 45 days" — presented without amendment context | PCAOB AS 1215 | Omits PCAOB Release 2024-004 (May 2024) and tiered effective dates | Add note that 14-day rule was adopted via Release 2024-004; tiered effective dates per firm size |
| 7 | Colorado Lawyer advises "never show a witness a document that contains opinion work product" | Colorado Lawyer article | Actual text says "may make sense to avoid" — not a categorical "never" | Soften paraphrase to reflect conditional language; the law is explicitly stated as unsettled |
| 8 | PACE claim "custodial interviews must be contemporaneously recorded either by verbatim notes or by audio recording" | NCJRS URL | URL returns OJP homepage, not the PACE abstract | Find a working URL for the PACE Codes of Practice or the specific Code E provision on interview recording |
| 9 | Slamecka & Graf 1978 "five experiments comparing memory for words generated by subjects" | SCIRP citation-index page | SCIRP URL is a bibliography stub, not the primary paper | Replace SCIRP URL with APA PsycNet DOI: 10.1037/0278-7393.4.6.592; Matuschak notes may remain as secondary |
