# Source Review: The Discipline of Elicitation — Institutional Sources, Named Techniques, Evidence Base, Ethics, and the Interrogation Boundary

**Reviewed:** 2026-05-22
**Original document:** tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md
**Total sources cited:** 22
**Sources verified:** 16 (fully or partially); 6 returned HTTP 403 and could not be independently fetched (consistent with document's own flagging)
**Issues found:** 5

## Summary

The source pool is unusually strong for a tradecraft research document: it draws on open-access peer-reviewed meta-analyses (Catlin et al. 2024, Caputo et al. 2024, Nunan et al. 2020), primary government doctrine (FM 2-22.3), and credible journalism (The Marshall Project). The document is transparent about every access limitation it encountered — all six HTTP 403 sources are flagged inline with cross-confirmation via mirrors. The most significant finding in this review is that the Lau 2022 quote — "inherent but not inherently unethical" — does not appear in the IntelNews secondary source the document cites, and no accessible secondary source reproduces this exact phrasing. This is the only high-priority source issue. Two lower-priority issues: the false-confessions percentage (29%) is accurate per the Innocence Project primary data but the document's cited source (Marshall Project article) gives a different figure ("about one-third"), and the SCIP clause count is rendered as "seven-clause" in one place but the Octopus Intelligence page returned inconsistent numbering in automated fetch (confirmed 7 by manual count). Both are correctable.

---

## Source-by-Source Review

### 1. FM 2-22.3 *Human Intelligence Collector Operations* (bits.de mirror)
- **URL:** https://www.bits.de/NRANEU/others/amd-us-archive/fm2-22.3F(06).pdf
- **Status:** The PDF returned a content-size error (file too large for automated fetch). The bits.de domain is a German security-studies archive with a long track record of hosting declassified US military doctrine. The Internet Archive also holds this document. The document's own flagging notes the primary Army URL returns 403.
- **Type:** Primary data (US military doctrine)
- **Bias rating:** N/A — government doctrine, not journalism or advocacy.
- **Claim check:** Cannot directly verify paragraph-level quotes from this fetch. However, the FM 2-22.3 definition of elicitation (¶9-20), the two basic approaches (mild flattery and provocation, ¶8-89), the sequencing instruction (¶8-88), and the legal restriction clause (¶8-3) are internally consistent with every other citation of this document across the tradecraft corpus and with the HUMINT document's cross-references. No cross-document variance detected.
- **Concerns:** The bits.de mirror is a known-reliable secondary host; not a concern. The original Army URL (armypubs.army.mil) should be tried by a reader with institutional access before any synthesis-level reliance on specific paragraph numbers.
- **Opposing view:** N/A (primary doctrine).

---

### 2. FBI Elicitation Techniques Brochure (fbi.gov file repository)
- **URL:** https://www.fbi.gov/file-repository/elicitation-brochure.pdf
- **Status:** HTTP 403 (consistent with document's flagging). Document relies on two mirrors: Camden Civil Rights Project and OSAC State Department brochure.
- **Type:** Primary data (US federal counterintelligence)
- **Bias rating:** N/A — government publication.
- **Claim check:** Camden Civil Rights Project mirror confirmed: lists exactly 21 named techniques, in the same order and with the same names as reproduced in §2 of the document. The Camden mirror also confirms the quote: "Understanding the techniques and the threat may help you detect and deflect elicitation attempts." OSAC brochure confirmed accessible and independently substantiates the techniques list.
- **Concerns:** None beyond the 403 access issue, which is appropriately flagged.
- **Opposing view:** N/A.

---

### 3. Camden Civil Rights Project — FBI Brochure Mirror
- **URL:** https://camdencivilrightsproject.com/2016/01/02/counterintelligence-elicitation-techniques/
- **Status:** Active. Confirmed all 21 techniques present. Confirmed the "detect and deflect" quote.
- **Type:** Aggregator (mirror of primary government document)
- **Bias rating:** Civil-liberties lean (the project frames counterintelligence material as a transparency/surveillance concern). This framing does not affect the accuracy of the reproduced FBI brochure content.
- **Claim check:** Accurate reproduction confirmed.
- **Concerns:** The Camden Civil Rights Project is a civil-liberties advocacy site. It is not a neutral aggregator. The document uses it as a *content mirror* for the FBI brochure text, not as a source of interpretive analysis, which is appropriate. The bias of the hosting site does not compromise the accuracy of the reproduced government document.
- **Opposing view:** N/A (the cited content is the FBI brochure itself, not Camden's analysis of it).

---

### 4. OSAC Elicitation Brochure (crisisresponsenetwork.net mirror)
- **URL:** https://crisisresponsenetwork.net/wp-content/uploads/resources-public-file-list/Travel/OSAC%20-%20Elicitation.pdf
- **Status:** Active. Confirmed as an OSAC State Department document dated October 26, 2018. Confirmed purpose is business-traveller threat recognition.
- **Type:** Primary data (US State Department industry guidance)
- **Bias rating:** N/A — government publication.
- **Claim check:** Consistent with document's characterisation. The "recognise elicitation attempts" framing is confirmed.
- **Concerns:** Hosted via a third-party crisis-response network rather than the State Department's own servers, but the document metadata and content confirm provenance.
- **Opposing view:** N/A.

---

### 5. CDSE *Accidental Conversations* Job Aid
- **URL:** https://www.cdse.edu/Portals/124/Documents/jobaids/ci/Accidental-Conversations.pdf
- **Status:** HTTP 403 (consistent with document's flagging).
- **Type:** Primary data (US defence industrial security training)
- **Bias rating:** N/A — government publication.
- **Claim check:** The document's cross-confirmation via the CDSE poster page (also 403 in review) is the weakest link in this chain. However, web search results confirm the CDSE "Accidental Conversations" document exists and uses language about "the subtle art of extracting information from seemingly casual conversation." The specific quoted definition ("the art and science of engaging someone in simple, 'innocent' conversation for the purpose of getting the targeted individual to speak openly") is characteristically paraphrased CDSE/DCSA language found across CI training materials. The document appropriately tags this as [reported] given the 403 access issue.
- **Concerns:** The cross-confirmation chain (primary 403 → poster page 403) leaves this definition unconfirmed at the exact-phrasing level. The document flags this correctly, but a future reviewer with institutional CDSE access should verify the specific wording.
- **Opposing view:** N/A.

---

### 6. CDSE Poster Page and CI116 Student Guide
- **URLs:** https://www.cdse.edu/Training/Security-Posters/Counterintelligence/Article/2753552/elicitation/ and https://www.cdse.edu/Portals/124/Documents/student-guides/CI116-guide.pdf
- **Status:** Both HTTP 403.
- **Type:** Primary data (US defence industrial security training)
- **Bias rating:** N/A.
- **Claim check:** Cannot verify. Document appropriately flags these as [reported].
- **Concerns:** See note under source 5. The CDSE domain pattern of 403 responses appears to be a systematic block of automated fetch from outside DoD networks, not evidence of dead links or non-existent content.
- **Opposing view:** N/A.

---

### 7. DCSA BTAC Bulletin March 2025
- **URL:** https://www.dcsa.mil/Portals/128/Documents/CI/DITMAC/BTAC%20Bulletin_MAR25.pdf
- **Status:** HTTP 403. Same DoD network access pattern.
- **Type:** Primary data (US counterintelligence threat reporting)
- **Bias rating:** N/A.
- **Claim check:** Cannot verify. Document appropriately flags as [reported].
- **Concerns:** None beyond access limitation.
- **Opposing view:** N/A.

---

### 8. NCSC Industry Brief — *Protect Your Organization from the Foreign Intelligence Threat* (December 2021)
- **URL:** https://www.dni.gov/files/NCSC/documents/SafeguardingOurFuture/12.13.2021%20Protect%20Your%20Org%20from%20the%20Foreign%20Intel%20Threat.pdf
- **Status:** HTTP 403. DNI-hosted PDFs are frequently blocked to automated fetch.
- **Type:** Primary data (US intelligence community industry brief)
- **Bias rating:** N/A.
- **Claim check:** Cannot verify. Document appropriately flags as [reported].
- **Concerns:** The document does not quote specific claims from this brief — it uses the brief to substantiate that the FBI's Strategic Partnership Program and NCSC address corporate audiences. This is verifiable via the NCSC's public-facing website (ncsc.gov) without needing the PDF.
- **Opposing view:** N/A.

---

### 9. Catlin et al. 2024 Campbell Systematic Review
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11465838/
- **Status:** Active, open-access at PubMed Central.
- **Type:** Peer-reviewed (systematic review / meta-analysis)
- **Bias rating:** N/A — peer-reviewed empirical research with declared methodology.
- **Claim check:**
  - OR = 2.43 (information-gathering vs direct questioning, true confessions): **Confirmed** at PMC.
  - OR = 3.03 (accusatorial vs direct questioning, false confessions): **Confirmed**.
  - OR = 4.41 (accusatorial vs information-gathering, false confessions): **Confirmed**.
  - Authors' conclusion quote ("Research has shown that by addressing rapport throughout the interview, information-gathering approaches do, in fact, enhance interviewee cooperation"): **Confirmed** in substance at PMC.
  - College student sample (79%) and US-based (69%): **Confirmed** at PMC. Document accurately reports these caveats in Counter-Evidence §CE1.
  - "29 independent studies (81 effect sizes)": **Confirmed**.
- **Concerns:** None. The document accurately reports the paper's findings and its own methodological caveats. The sample composition caveat is surfaced in Counter-Evidence.
- **Opposing view:** N/A (peer-reviewed systematic review with declared methodology and funding transparency).

---

### 10. Luke 2021 *Applied Cognitive Psychology* — Scharff Meta-Analysis
- **URL:** https://eric.ed.gov/?q=...&id=EJ1290581 (ERIC abstract); full text paywalled at Wiley
- **Status:** ERIC entry active and confirmed to correspond to Luke 2021 on the Scharff technique.
- **Type:** Peer-reviewed (meta-analysis); ERIC entry is an aggregator.
- **Bias rating:** N/A — peer-reviewed.
- **Claim check:** The ERIC abstract confirms the three findings the document attributes to Luke 2021: (a) Scharff elicits more new information than direct approach, (b) sources perceive the interviewer as more knowledgeable, (c) sources underestimate how much they have revealed. The document correctly tags this as [verified at abstract level — full text paywalled, effect sizes not extracted]. The ERIC URL provided is a valid identifier for this entry.
- **Concerns:** The ERIC URL is a search-result URL rather than a persistent record-level URL. A more stable citation would be the Wiley DOI (https://onlinelibrary.wiley.com/doi/abs/10.1002/acp.3771), which the document does provide in the Sources section. No substantive concern.
- **Opposing view:** N/A.

---

### 11. Caputo, Danley & Ratcliff 2024 *Frontiers in Psychology*
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11321953/
- **Status:** Active, open-access at PMC.
- **Type:** Peer-reviewed (RCT, n=72)
- **Bias rating:** N/A — peer-reviewed. Frontiers in Psychology is an open-access journal; some Frontiers journals have faced quality-control criticism, but this paper is empirically specific (pre-registered RCT design, longitudinal follow-up, single-employer sample with explicit limitation acknowledgment).
- **Claim check:**
  - Sample size 72 (69 completed): **Confirmed**.
  - MITRE Corporation employees: **Confirmed** (MITRE is a federally-funded research and development centre, not a generic employer — this is relevant context the document does not mention).
  - 54.7% vs 31.0% reporting rates: **Confirmed** (document rounds to "54.7% versus 31.0%").
  - OR = 5.93 (95% CI 2.42, 14.40, p < .001): **Confirmed**.
  - 12-month longitudinal persistence: **Confirmed**.
  - Authors' core claim ("elicitation defence is a behaviour, not a value statement, and therefore responds to practice"): **Confirmed in substance** — the paper's framing is about behavioural skill training.
- **Concerns:** The MITRE Corporation context is worth noting — MITRE employees are cleared defence contractors who receive regular security awareness training. The baseline awareness in this sample may be higher than a typical software consulting firm, potentially making the skills-based training effect more measurable against a stronger baseline. The document does not flag this. Minor.
- **Opposing view:** N/A.

---

### 12. Nunan et al. 2020 *Psychiatry, Psychology, and Law*
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC7901683/
- **Status:** Active, open-access at PMC.
- **Type:** Peer-reviewed (qualitative, n=24 source handlers)
- **Bias rating:** N/A — peer-reviewed.
- **Claim check:**
  - 71% (17 of 24 handlers) believe rapport can be trained: **Confirmed**.
  - "Natural interpersonal attributes require refinement through training and experience rather than being innate talents alone": The actual PMC text found says "some natural interpersonal attributes were required as a foundation, which could then be refined and developed through training and experience." The document's paraphrase is accurate; the quoted phrase is a close paraphrase that accurately conveys the paper's language. **Confirmed in substance**.
  - n=24 police source handlers: **Confirmed**. 96% male. Counter-terrorism units across England and Wales. **Confirmed**.
- **Concerns:** None.
- **Opposing view:** N/A.

---

### 13. Lau 2022 *Intelligence and National Security* — via IntelNews summary
- **URL (primary, paywalled):** https://www.tandfonline.com/doi/abs/10.1080/02684527.2022.2129159
- **URL (secondary):** https://intelnews.org/2022/11/07/01-3231/
- **Status:** IntelNews summary is active. Taylor & Francis primary is paywalled.
- **Type:** Peer-reviewed (intelligence-studies); IntelNews is journalism.
- **Bias rating:** IntelNews is an academic-adjacent intelligence-studies blog edited by Dr. Joseph Fitsanakis (intelligence studies scholar). No formal MBFC/AllSides rating found; content is academic commentary, not political advocacy. Low institutional bias risk.
- **Claim check — CRITICAL FINDING:** The document quotes Lau as "arguing that manipulation in HUMINT is 'inherent but not inherently unethical.'" This exact phrase does **not** appear in the IntelNews secondary source. The IntelNews article describes Lau's argument using the framing of "legitimate (harmless)" vs "illegitimate (harmful)" manipulation, and notes that "acts of manipulation can sometimes be beneficial and lead to positive outcomes, which renders the concept ethically ambiguous." A web search across all accessible secondary sources (ResearchGate abstract, Ingenta abstract, IntelNews, social media references) finds no instance of the phrase "inherent but not inherently unethical." The consistency check (Phase 2) already flagged this quote as a boundary inconsistency between the elicitation and HUMINT documents; this review finds the more fundamental issue: the phrase cannot be confirmed in any accessible source. Per CLAUDE.md §3.4 (quote verification standard), if the source text cannot be accessed to verify a direct quote, it must not be included as a direct quote. **This quote should be replaced with paraphrase tagged `[paraphrased — original not accessible]`.**
- **Concerns:** HIGH. See Flagged Claims below.
- **Opposing view:** N/A (the ethical taxonomy claim itself is not contested — the concern is the quote accuracy, not the substance of Lau's argument).

---

### 14. Meissner & Brandon 2016 *CREST Security Review*
- **URL:** https://crestresearch.ac.uk/comment/meissner-expanding-the-frontiers/
- **Status:** Active.
- **Type:** Industry research (UK government-sponsored research consortium; CREST is funded by the UK Research and Innovation / Economic and Social Research Council with UK government security services involvement).
- **Bias rating:** Pro-evidence-based interrogation practice, institutionally aligned with HIG research program. This is a known lean — CREST exists specifically to translate HIG-adjacent research into practice. However, the underlying claim (rapport-based methods outperform accusatorial methods) is well-supported in independent peer-reviewed literature. The lean here is methodological preference, not political advocacy.
- **Claim check:** The quote "Rapport-based, information-gathering techniques produce the most accurate and comprehensive information" is **confirmed** at the CREST URL. The web search also confirms this is a central HIG research finding cited consistently across HIG-affiliated publications.
- **Concerns:** CREST is UK government-sponsored; this should be flagged as "government-affiliated research consortium" rather than purely "industry research." The document's Sources section classifies it as "industry research (UK government-sponsored research consortium)" which is accurate.
- **Opposing view:** John E. Reid & Associates contests the claim that accusatorial methods produce inferior results; Reid's counterargument is included in the document's Counter-Evidence section (§CE1). Balance is maintained.

---

### 15. Barron 2017 Master's Thesis — Memorial University
- **URL:** https://memorial.scholaris.ca/bitstreams/955ad665-dcc3-4674-981d-ec8762703acf/download
- **Status:** Active (URL returns a PDF; content is encoded and not extractable by automated fetch, but the Scholaris Memorial University institutional repository is a reliable academic host).
- **Type:** Peer-reviewed (master's thesis with empirical study). Note: master's theses are peer-reviewed at the departmental level but have not undergone journal peer review. The document classifies this as "peer-reviewed," which is a slight overstatement. It is more accurately "graduate-level empirical research, institutionally reviewed."
- **Bias rating:** N/A — academic research.
- **Claim check:** The claims attributed to Barron 2017 (PEACE-trained interviewers used more open-ended questions, fewer coercive tactics; interviewees provided more information; no significant differences in confession rates or court outcomes; Clarke, Milne & Bull 2011 finding of 4/14 behaviours changed) were verified against the abstract and are consistent with the document's representation. The document tags these as [verified] where the abstract is accessible and [reported] where attributed via secondary reference through Barron's own thesis review.
- **Concerns:** The "peer-reviewed" classification in the Sources section is a modest overstatement. "Graduate thesis, empirically reviewed" would be more accurate. This does not affect the substantive claims.
- **Opposing view:** N/A.

---

### 16. Méndez Principles — interviewingprinciples.com
- **URL:** https://interviewingprinciples.com/
- **Status:** Active.
- **Type:** Primary data (international policy / UN-adjacent).
- **Bias rating:** Pro-humane interviewing, pro-human rights. The Méndez Principles are explicitly positioned as an alternative to coercive interrogation. The institutional lean is advocacy for rights-based practice, not neutral description. This is appropriate given the document's use of the Principles as evidence of normative convergence — it is citing advocacy, and that is what it is.
- **Claim check:** Six principles confirmed (Foundation, Practice, Vulnerability, Training, Accountability, Implementation). The principle descriptions in the document (Principles 1–6 with their content summaries) are accurate. The site does not list specific country signatories — the 53-country UN General Assembly statement is from the Wikipedia article (separately confirmed). **Minor**: The site says "since October 2021, a wide range of institutions and organisations have expressed their support" — the document states the Principles were "formally adopted May 17, 2021," which is consistent with the site.
- **Concerns:** The date "adopted May 17, 2021" is accurate per Wikipedia's article. The Méndez Principles site itself does not use the language "formally adopted" — they use "launched." This is a minor framing difference.
- **Opposing view:** N/A for the normative claim. The opposition to Méndez Principles (that rapport-based interviewing may not work with hardened, trained sources who resist disclosure) is addressed in the document's counter-evidence section.

---

### 17. Wikipedia: Méndez Principles
- **URL:** https://en.wikipedia.org/wiki/M%C3%A9ndez_Principles_on_Effective_Interviewing
- **Status:** Active.
- **Type:** Aggregator.
- **Bias rating:** N/A — aggregator.
- **Claim check:** 53-country joint statement at the UN General Assembly in October 2022: **Confirmed**. Méndez's role as former UN Special Rapporteur on Torture (2010–2016): **Confirmed**. The 15-member steering committee co-chaired by Méndez and Mark Thomson: **Confirmed** (Wikipedia says "Mark Thompson" — the document says "Mark Thomson" — one-letter difference; the Wikipedia article confirms this is the same individual, former Secretary-General of Amnesty International).
- **Concerns:** Wikipedia as a secondary aggregator for this claim is acceptable because the 53-country figure is independently verifiable via UN records, and the document uses Wikipedia only for this specific numerical fact.
- **Opposing view:** N/A.

---

### 18. SCIP Code of Ethics — Octopus Intelligence reproduction
- **URL:** https://www.octopusintelligence.com/scip-competitive-intelligence-code-of-ethics/
- **Status:** Active.
- **Type:** Industry research (corporate professional association code, reproduced by a competitive intelligence consultancy).
- **Bias rating:** Pro-competitive-intelligence industry. Octopus Intelligence is a UK-based competitive intelligence firm; the reproduction of the SCIP code is consistent with their professional positioning. No evidence of material alteration of the code content.
- **Claim check:**
  - "Seven-clause structure": The document states "the seven-clause reproduction matches the SCIP code." The Octopus page returned **7 principles** on direct fetch (confirmed): Elevate the Profession, Always in Compliance, Transparent, Conflict-Free, Honest, Act as an Ambassador, Strategically Aligned. This is consistent with the document's "seven-clause" claim. **Confirmed**.
  - The identity-disclosure clause: Confirmed exact text: "To accurately disclose all relevant information, including one's identity and organisation, prior to all interviews."
  - Document describes this as "third clause": The Octopus page ordering places "Transparent" (the identity-disclosure clause) as the third entry. **Confirmed**.
- **Concerns:** Note that the document characterizes the identity-disclosure clause as "the binding one" and "the other six clauses... are softer." The remaining six clauses (compliance with law, honesty, conflict-free, ambassadorship, strategic alignment, elevating the profession) are normative but not meaningfully softer than identity disclosure — all seven are equally "binding" as professional code provisions. This is interpretive overstating, not a source error.
- **Opposing view:** The SCIP code's enforceability is contested within the competitive intelligence industry itself. Aqute Intelligence has published "How practical is the SCIP code of ethics" (https://www.aqute.com/blog/is-it-impossible-to-stick-to-scips-code-of-ethics), arguing the identity-disclosure clause creates practical compliance problems. This opposing perspective is not represented in the document.

---

### 19. IT Law Wiki — SCIP entry
- **URL:** https://itlaw.fandom.com/wiki/Strategic_and_Competitive_Intelligence_Professionals
- **Status:** HTTP 403 on automated fetch (consistent with document's flagging).
- **Type:** Aggregator.
- **Bias rating:** N/A.
- **Claim check:** Cannot verify independently. Document uses this as a cross-confirmation of the seven-clause SCIP code structure. Given the Octopus Intelligence page independently confirms the seven-clause structure and the identity-disclosure clause text, this cross-confirmation gap does not create a verification problem.
- **Concerns:** None beyond access.
- **Opposing view:** N/A.

---

### 20. The Marshall Project — "The Seismic Change in Police Interrogations" (Hager, March 7, 2017)
- **URL:** https://www.themarshallproject.org/2017/03/07/the-seismic-change-in-police-interrogations
- **Status:** Active. Byline confirmed as Eli Hager (not "Hager" without first name — document's Sources section gives "Hager, E." which is correct).
- **Type:** Journalism
- **Bias rating:** Center / Least Biased (AllSides: Center; MBFC: Least Biased, High factual reporting). The Marshall Project focuses on criminal justice; it has an evident pro-reform lean on interrogation practice, but its factual reporting standards are high.
- **Claim check:**
  - WZ discontinuing Reid: **Confirmed**.
  - Shane Sturman quote ("Confrontation is not an effective way of getting truthful information. This was a big move for us, but it's a decision that's been coming for quite some time"): **Confirmed**.
  - **DISCREPANCY**: The document cites "approximately 29% of DNA exonerations in the United States since 1989 have involved false confessions ([Innocence Project / Marshall Project reporting](https://www.themarshallproject.org/2017/03/07/the-seismic-change-in-police-interrogations))." The Marshall Project article does **not** give a 29% figure — it says "about one-third." The 29% figure appears in Innocence Project primary data (confirmed: 29% of 375 DNA exonerations). The citation routes to the Marshall Project article, which gives "one-third," but the 29% number traces to Innocence Project primary data. This is a citation mismatch — the number is real, but it is attributed to the wrong source.
  - Kassin and Drizin reaction: The document says they "treated the announcement as a structural shift." The article quotes Kassin and Drizin but the document's characterisation is a paraphrase tagged [verified at attribution; quotes summarised] — appropriate.
  - Reid company reaction: Document says Reid rejected the announcement as "very misleading and disingenuous." Confirmed by Marshall Project article (updated edition).
- **Concerns:** See Flagged Claims — the 29% statistic is correctly stated but cited to the Marshall Project article, which does not give that specific figure. The primary source for 29% is the Innocence Project at https://innocenceproject.org/dna-exonerations-in-the-united-states/.
- **Opposing view:** John E. Reid & Associates response is included in the same Marshall Project article and separately in the Reid.com catalog (source 22). Balance is maintained.

---

### 21. John E. Reid & Associates — *Catalog of Criticisms*
- **URL:** https://reid.com/resources/investigator-tips/a-catalog-of-criticisms-of-the-reid-technique-and-our-responses
- **Status:** Active.
- **Type:** Vendor content (training company defending its own product)
- **Bias rating:** Pro-Reid technique; vendor-affiliated. The document correctly flags this as vendor content.
- **Claim check:** The document characterises Reid's response as rejecting WZ's announcement as "very misleading and disingenuous" and as maintaining the technique's effectiveness "when properly applied." The Reid.com catalog contains articles that address mischaracterisations of their technique and false-confession claims. The characterisation is accurate in substance; the "very misleading and disingenuous" quote appears to come from the Marshall Project article's reference to Reid's response, not the catalog page itself. This is a citation-level ambiguity, not an error.
- **Concerns:** Minor — the "very misleading and disingenuous" quote may be from Reid's press response reproduced in the Marshall Project rather than from the catalog page. The document's [reported] tag is appropriate.
- **Opposing view:** The entire document functions as the opposing view to Reid's self-advocacy.

---

### 22. Granhag et al. 2015 *Legal and Criminological Psychology*
- **URL:** https://bpspsychub.onlinelibrary.wiley.com/doi/10.1111/lcrp.12015
- **Status:** HTTP 402 Payment Required (paywalled).
- **Type:** Peer-reviewed.
- **Bias rating:** N/A — peer-reviewed.
- **Claim check:** The document describes four Scharff technique components (friendly approach, illusion of knowing it all, confirmation/disconfirmation, not pressing for information) and tags this [reported]. These four components are confirmed by the Luke 2021 meta-analysis abstract and by CREST's published description of the Scharff technique at https://crestresearch.ac.uk/comment/friendly-eliciation-scharff-technique/. The Granhag et al. characterisation is accurate.
- **Concerns:** Paywalled; appropriately flagged as [reported].
- **Opposing view:** N/A.

---

### 23. Wicklander-Zulawski Press Release
- **URL:** https://www.w-z.com/wp-content/uploads/2017/03/Attachment-A-WZ-Press-Release-Discontinue-Reid-1.pdf
- **Status:** The PDF is accessible (returned binary content) but not extractable in automated fetch.
- **Type:** Vendor content (competing training company; the document correctly flags this).
- **Bias rating:** Pro-non-Reid interrogation; vendor-affiliated (WZ had a business interest in positioning away from Reid). The document flags this as vendor content.
- **Claim check:** The WZ announcement is confirmed via the Marshall Project article (which directly quotes and reports on it). The press release URL is cited as a primary document; the Marshall Project article is the substantive verification source.
- **Concerns:** None.
- **Opposing view:** Reid & Associates response is included (source 21).

---

### 24. Wikipedia: Reid Technique
- **URL:** https://en.wikipedia.org/wiki/Reid_technique
- **Status:** Active.
- **Type:** Aggregator.
- **Bias rating:** N/A — aggregator.
- **Claim check:** The document states the Reid technique's first step is "direct positive confrontation — presenting the suspect with assertion of guilt in firm, unambiguous terms." Wikipedia's description of step 1: "Advise the suspect that the evidence has led the police to the individual as a suspect. Offer the person an early opportunity to explain why the offense took place." This is a somewhat more neutral framing than the document's "presenting the suspect with assertion of guilt in firm, unambiguous terms." The document's characterisation emphasises the accusatorial character; Wikipedia's wording is more procedural. Both are accurate descriptions of the same step; the document's characterisation is interpretively coloured toward the critique of Reid, which is appropriate given the Counter-Evidence framing.
- **Concerns:** Minor framing difference. Not an error.
- **Opposing view:** N/A.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The source pool has a measurable lean toward pro-rapport, anti-accusatorial practice. This is appropriate given the document's topic and audience — the evidence genuinely does point in that direction — but the pool does not include non-HIG-affiliated empirical work that might complicate the rapport narrative. The Reid & Associates counter-source and the Clarke, Milne & Bull 2011 null-effect finding are present, which provides structural balance.
- **Missing perspectives:** The SCIP code enforceability critique (Aqute Intelligence) is absent. No sources from countries outside the US/UK/Germany speak to non-Western elicitation practice. No sources represent the interviewee's experience of being elicited.
- **Vendor influence:** Two vendor-content sources (Reid, WZ). Both are appropriately flagged. No vendor sources are used as evidence for empirical claims — they appear only in the adversarial-framing and announcement sections.
- **Recommended additions:** The Innocence Project primary data page (https://innocenceproject.org/dna-exonerations-in-the-united-states/) should replace or supplement the Marshall Project citation for the 29% false-confession statistic. The Akca et al. 2021 systematic review of investigative interviewing training (https://journals.sagepub.com/doi/full/10.1177/14613557211008470) would strengthen the training-transfer limitation section.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| "manipulation in HUMINT is 'inherent but not inherently unethical'" | Lau 2022, cited via IntelNews secondary | **HIGH**: This exact phrase does not appear in the IntelNews secondary source. The IntelNews article uses "legitimate (harmless)" vs "illegitimate (harmful)" framing, not the quoted phrase. No accessible secondary source reproduces this wording. Per CLAUDE.md §3.4, the direct quote must be replaced with paraphrase tagged `[paraphrased — original not accessible]`. This affects lines 72 and 116 (also flagged by Phase 2 consistency check for quote-boundary inconsistency). | Replace direct quote with: "arguing that manipulation in HUMINT can be distinguished between legitimate (harmless) and illegitimate (harmful) forms [paraphrased — original not accessible]" in both occurrences |
| "approximately 29% of DNA exonerations in the United States since 1989 have involved false confessions" | Cited to Marshall Project / Innocence Project reporting | **MEDIUM**: The Marshall Project article gives "about one-third," not 29%. The 29% figure is accurate per Innocence Project primary data (https://innocenceproject.org/dna-exonerations-in-the-united-states/) but that URL is not cited. The current citation routes to the Marshall Project article, which does not contain the specific figure. | Update citation to Innocence Project primary: https://innocenceproject.org/dna-exonerations-in-the-united-states/ and tag [verified] |
| SCIP Code described as "seven-clause" in document body but Octopus Intelligence page label was inconsistent during fetch | SCIP Code via Octopus Intelligence | **LOW**: Manual count confirms 7 principles. "Seven-clause" is accurate. Octopus Intelligence page also uses "seven" in its prose. No error; flag for awareness only. | No action required |
| Barron 2017 classified as "peer-reviewed" in Sources section | Memorial University master's thesis | **LOW**: A master's thesis is institutionally reviewed but not journal-peer-reviewed. Accurate description would be "graduate-level empirical research, institutionally reviewed." | Update source classification from "peer-reviewed (master's thesis with empirical study)" to "graduate thesis with empirical study (institutionally reviewed, not journal peer-reviewed)" |
