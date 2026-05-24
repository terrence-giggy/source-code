# Source Review: The Practitioner's Craft: The Ethnographer & User Researcher: Contextual Inquiry, Laddering, JTBD, and the Tacit-Knowledge Elicitation Traditions

**Reviewed:** 2026-05-22
**Original document:** `practitioners-craft/ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md`
**Total sources cited:** 38
**Sources verified (URL tested):** 33
**Issues found:** 7

---

## Summary

The document is well-sourced for a research piece working heavily with paywalled and inaccessible primary texts. Source classification and vendor-content flagging are consistently applied, and the confidence tagging system (verified / reported / paraphrased) is used appropriately. Three issues require attention: (1) a direct-quote attribution error — the document attributes "discuss activities *while performing them*" to the NN/g Flaherty 2020 article as a direct quote, but the article's actual phrasing is "users can easily talk about what they are doing and why *when* they are doing it"; (2) the IxDF/interaction-design.org citation for the four-principle confirmation is inconsistent — that page does not present the four Beyer-Holtzblatt principles (Context, Partnership, Interpretation, Focus) but instead lists five different system-design principles; (3) Klement's *When Coffee and Kale Compete* is listed as "primary (not full-text accessed)" when the author's own site offers a free download, making it accessible. The Wikipedia "Ladder interview" page cited as corroboration for Grunert/Grunert and ter Hofstede does not actually mention either — both claims rely on the Sorakunnas & Konu 2023 review, which does verify them. The Polanyi edition tension (1966 Doubleday vs 1967 Anchor Books via infed.org) is a low-severity bibliographic ambiguity already flagged in Phase 2 and does not constitute an error.

---

## Source-by-Source Review

### 1. Beyer & Holtzblatt, *Contextual Design*, Morgan Kaufmann, 1998 — Elsevier listing
- **URL:** https://shop.elsevier.com/books/contextual-design/holtzblatt/978-0-08-050304-2
- **Status:** Active
- **Type:** Primary (publisher product page for the canonical methodology book)
- **Bias rating:** None — publisher listing
- **Claim check:** The document cites this as "published in 1998 by Morgan Kaufmann." The Elsevier shop page shows "1st Edition - September 1, 1997 / Published: December 8, 1997." The Google Books record shows 1998 (Morgan Kaufmann). ACM Digital Library shows 1998. Amazon shows September 15, 1997. The discrepancy is a known library-record ambiguity: the book shipped in late 1997 but carries a 1998 copyright date. The citation as "1998" is the standard academic citation year and is consistent with the ACM record and most scholarly references. **Not an error.**
- **Concerns:** Minor — the Elsevier product page itself shows a 1997 date, which is the ship date. The copyright year of 1998 is the accepted citation date. No correction needed, but the gap-review note about the missing 2017 second edition applies here: citing only the 1998 edition without noting the 2017 update is a scope gap, not a source error.
- **Opposing view:** N/A

### 2. Holtzblatt, Wendell, Wood, *Rapid Contextual Design*, Morgan Kaufmann, 2004 — Elsevier listing
- **URL:** https://shop.elsevier.com/books/rapid-contextual-design/holtzblatt/978-0-12-354051-5
- **Status:** Active
- **Type:** Primary (publisher product page)
- **Bias rating:** None
- **Claim check:** The Elsevier page confirms "Published: December 14, 2004." Document's claim of a "2004" publication is confirmed.
- **Concerns:** None
- **Opposing view:** N/A

### 3. Interaction Design Foundation (IxDF), "Contextual Design," *Encyclopedia of Human-Computer Interaction*, 2nd ed.
- **URL:** https://ixdf.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/contextual-design (redirected from interaction-design.org)
- **Status:** Active (301 redirect from interaction-design.org to ixdf.org — the document cites the ixdf.org URL inline)
- **Type:** Peer-reviewed (HCI textbook chapter)
- **Bias rating:** Center — academic/educational content
- **Claim check:** **PARTIAL ISSUE.** The document states the IxDF summary is one of three independent sources confirming the "four-principle structure" (Context, Partnership, Interpretation, Focus). However, the IxDF page does **not** describe those four principles — it presents five different system-design principles ("system design must support users' work practice," "people are experts but cannot articulate their own work practice," etc.). The four-principle structure (Context, Partnership, Interpretation, Focus) is confirmed by the NN/g article (Flaherty 2020) and the ScienceDirect topic page — the IxDF page cannot be counted as a third corroborating source for that specific claim. The IxDF page *does* confirm the master-apprentice framing ("adopts a master-apprentice relationship model, seeking to understand the user's work as an apprentice would from a master, as the work is ongoing") and "a contextual interviewer observes users as they work and inquires into the users' actions as they unfold." The document correctly marks those as paraphrases.
- **Concerns:** The document's claim that the four-principle structure is "verified across three independent authoritative summaries" is inaccurate if IxDF is counted — IxDF presents a different five-principle framing. The NN/g and ScienceDirect sources do verify the four principles. The claim should be revised to "two" or the IxDF citation should be limited to the master-apprentice and in-context-observation claims.
- **Opposing view:** N/A

### 4. Flaherty, K., "Contextual Inquiry: Inspire Design by Observing and Interviewing Users in Their Context," NN/g, 6 December 2020
- **URL:** https://www.nngroup.com/articles/contextual-inquiry/
- **Status:** Active
- **Type:** Industry research (NN/g methodology article)
- **Bias rating:** Center — NN/g is the leading independent UX research consultancy; no material financial stake in the conclusions of this article
- **Claim check:** **QUOTE ATTRIBUTION ERROR — CRITICAL.** The document states: "NN/g states the methodological gap explicitly: traditional interviews 'rely on the users' ability to recall and explain a process' remotely from the work itself, whereas contextual inquiry 'overcomes this by having users discuss activities *while performing them*'" and marks this [verified — quoted from the published article]. The first clause ("rely on the users' ability to recall and explain a process") is verbatim from the article. The second clause ("overcomes this by having users discuss activities *while performing them*") is **not** in the article. The article's actual language is: "users can easily talk about what they are doing and why *when* they are doing it." The document's version is a paraphrase dressed as a direct quote. The substance is equivalent, but the quotation marks are inaccurate. The [verified] tag is also incorrect — the second quoted phrase cannot be "verified" against the source because it is not in the source. This is the same fabricated-quote failure mode flagged in the CLAUDE.md Known Failure Modes section.
    - *Article actual text:* "These methodologies rely on the users' ability to recall and explain a process that they are removed from in that moment." / "However, users can easily talk about what they are doing and why *when* they are doing it."
    - *Document quoted text:* "rely on the users' ability to recall and explain a process" / "overcomes this by having users discuss activities *while performing them*"
- **Concerns:** This is the most significant factual finding in this review. The second half of the compound quote is not in the cited source. Correct by replacing the attributed second clause with the actual article phrasing or by paraphrasing with the [paraphrased] tag.
- **Opposing view:** N/A (the source quality is high; the issue is misquotation)

### 5. Azarova, M., "The Hawthorne Effect or Observer Bias in User Research," NN/g, 21 May 2023
- **URL:** https://www.nngroup.com/articles/hawthorne-effect-observer-bias-user-research/
- **Status:** Active
- **Type:** Industry research (NN/g methodology article)
- **Bias rating:** Center
- **Claim check:** The document cites this for the 60–90 minute session length recommendation with multiple sessions per participant. **Verified.** The article states: "Consider longer sessions to allow participants to build a rapport with the facilitator... we often opt for longer sessions (approx. 60–90 min)." The article also confirms multiple sessions and the rapport-based mechanism for mitigating the Hawthorne effect. The document attributes this duration claim to this source (not to the Flaherty 2020 article), which is correct.
- **Concerns:** None
- **Opposing view:** N/A

### 6. ScienceDirect, "Contextual Inquiry" topic overview
- **URL:** https://www.sciencedirect.com/topics/computer-science/contextual-inquiry
- **Status:** 403 Forbidden (cannot verify directly)
- **Type:** Aggregator
- **Bias rating:** None — academic publisher
- **Claim check:** Cannot fetch content. Document uses this as a third corroborating source for the four-principle structure. Given that NN/g and Google Books confirm the four principles, and the ScienceDirect topic pages are compiled from textbook content, this citation is plausible but unverifiable in this review. The document correctly uses this as corroboration, not as a primary claim source.
- **Concerns:** URL inaccessible to WebFetch (403). Low-severity — the four-principle claim is corroborated by other accessible sources.
- **Opposing view:** N/A

### 7. Reynolds, T. J., & Gutman, J., "Laddering Theory, Method, Analysis, and Interpretation," *Journal of Advertising Research* 28(1), 1988 — Taylor & Francis record
- **URL:** https://www.tandfonline.com/doi/abs/10.1080/00218499.1988.12467766
- **Status:** 403 Forbidden (paywalled)
- **Type:** Peer-reviewed (canonical laddering methodology paper)
- **Bias rating:** None — academic journal
- **Claim check:** Bibliographic record confirmed via multiple aggregators. The document correctly marks content from this paper as [reported — paraphrased from secondary summaries].
- **Concerns:** None — paywalled access is appropriately flagged.
- **Opposing view:** N/A

### 8. Docsbay transcription of Reynolds & Gutman 1988
- **URL:** https://docsbay.net/doc/482839/laddering-theory-method-analysis-and-interpretation
- **Status:** Active
- **Type:** Aggregator (third-party transcription of a paywalled academic paper)
- **Bias rating:** Unknown — this is a document-hosting site of uncertain editorial standards
- **Claim check:** The document uses this for (a) the definition of laddering as "an in-depth, one-on-one interviewing technique used to develop an understanding of how consumers translate the attributes of products into meaningful associations with respect to self" and (b) the Reynolds & Gutman self-critique that their description "has not been specific enough to permit first-time analysts...to feel comfortable with dealing with all the vagaries of qualitative data of this type." Both passages are confirmed present on the Docsbay page. The document correctly treats this as an aggregator/secondary source.
- **Concerns:** Docsbay is a document-sharing site of uncertain copyright compliance and editorial authority. Its reproduction of a 1988 paywalled paper may be unauthorised. The citation chain (primary paywalled → secondary aggregator) is defensible given the methodology's allowance for this pattern when the primary is inaccessible, and the content is corroborated by multiple other laddering sources. The document correctly tags these as [reported].
- **Opposing view:** N/A

### 9. Wikipedia, "Ladder interview"
- **URL:** https://en.wikipedia.org/wiki/Ladder_interview
- **Status:** Active
- **Type:** Aggregator
- **Bias rating:** Center
- **Claim check:** **PARTIAL ISSUE.** The document cites this page as confirming the A-C-V framework and the Grunert & Grunert hard/soft distinction. The Wikipedia page **does** confirm the A-C-V framework. However, the Wikipedia "Ladder interview" article does **not** mention Grunert and Grunert 1995 or ter Hofstede et al. 1998. Those claims rest on the Sorakunnas & Konu 2023 paper (which does confirm them) and on Veludo de Oliveira et al. 2006. The document appears to have listed Wikipedia as a confirmatory source for the Grunert/Grunert claim when it is not. The document's own [reported] tags on those claims are correct given the actual sourcing. The only concrete error is listing Wikipedia as a corroborating source for a claim Wikipedia does not make.
- **Concerns:** Minor — Wikipedia is correctly cited for A-C-V; it should not be cited for Grunert/Grunert. Remove Wikipedia from the Grunert/Grunert citation chain; the Sorakunnas & Konu 2023 paper is the correct source.
- **Opposing view:** N/A

### 10. Hawley, M., "Laddering: A Research Interview Technique for Uncovering Core Values," *UXmatters*, 23 July 2009
- **URL:** https://www.uxmatters.com/mt/archives/2009/07/laddering-a-research-interview-technique-for-uncovering-core-values.php
- **Status:** Active
- **Type:** Opinion / industry research (practitioner article)
- **Bias rating:** Center-lean practitioner — UXmatters is a UX community publication with no commercial stake in laddering
- **Claim check:** Verified. The document claims participants found the repeated "why" questioning "tedious" — the article uses "Repeatedly asking *Why is that important?* is a bit like a three year old asking *Why?*" (tedious is a paraphrase of this framing, not a direct quote — the document correctly uses quotation marks only around the specific phrases). The document also claims the author found the interview "difficult" for the researcher — confirmed: "conducting a formal laddering interview is difficult." The document cites "Speaking of similar offerings in the abstract did *not* elicit sufficiently detailed responses" — confirmed in substance: the article states "asking participants to relate a personal experience in a given context helped uncover consequences and values that were difficult for them to articulate otherwise," clearly implying abstract discussion was insufficient. The document's quotation marks are accurate for all direct extractions from this source.
- **Concerns:** None
- **Opposing view:** N/A

### 11. Veludo de Oliveira, Ikeda, & Campomar, "Discussing laddering application by the means-end chain theory," *The Qualitative Report* 11(4), 2006 — ResearchGate record
- **URL:** https://www.researchgate.net/publication/229053675_Discussing_laddering_application_by_the_means-end_chain_theory
- **Status:** 403 Forbidden (ResearchGate authentication wall)
- **Type:** Peer-reviewed (methodology critique)
- **Bias rating:** None — academic journal
- **Claim check:** Cannot verify content directly. The document correctly marks all claims drawn from this paper as [reported — full PDF text not extractable]. The bibliographic record is confirmed via Semantic Scholar and multiple citation traces. The methodological objections attributed to this paper (respondent fatigue, post-hoc rationalisation, analyst-induced framing) are consistent with what the laddering-methodology review literature universally attributes to this source.
- **Concerns:** None — the accessibility limitation is appropriately flagged.
- **Opposing view:** N/A

### 12. Sorakunnas & Konu, *Journal of Travel Research*, 2023
- **URL:** https://journals.sagepub.com/doi/full/10.1177/00472875221077976
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** None — academic journal
- **Claim check:** Verified. The page confirms the Sorakunnas & Konu 2023 paper and contains the Grunert & Grunert hard/soft laddering distinction. The document uses this as the primary source for the Grunert & Grunert 1995 distinction, which is appropriate.
- **Concerns:** None
- **Opposing view:** N/A

### 13. Christensen, Cook, & Hall, "Marketing Malpractice: The Cause and the Cure," *HBR*, December 2005
- **URL:** https://hbr.org/2005/12/marketing-malpractice-the-cause-and-the-cure
- **Status:** Active (paywalled — only article header visible)
- **Type:** Primary (peer-reviewed / journalism hybrid — HBR practitioner article)
- **Bias rating:** Center-lean business — HBR promotes mainstream business-school perspectives; no vendor conflict on this article
- **Claim check:** The document cites this as the source of the milkshake case details — "roughly half of milkshake sales occurred before 8:30 a.m., to solo commuters who bought only the milkshake and drove off with it, treating the milkshake as a one-handed, slow-to-consume breakfast that filled a boring commute." This specific detail (8:30 a.m., solo commuters) cannot be verified against the primary text because the article is paywalled and the visible portion (opening paragraph about 90% product failure rate) does not mention milkshakes. The document correctly tags these details as [reported — the 2005 HBR PDF was not extractable via WebFetch; the case's details are consistently reproduced across HBR's own subsequent treatments]. The consistent reproduction across HBR's own 2016 follow-up and podcast makes the content plausible as a [reported] claim.
- **Concerns:** The 8:30 a.m. / "roughly half" figures are specific enough that they should ideally carry a [reported] tag explicitly on those numbers, not just on the general case description. The document does apply [reported] to the entire milkshake-case paragraph, which is the correct posture.
- **Opposing view:** N/A

### 14. Strategyn, "The History of Jobs to Be Done: How Tony Ulwick Created JTBD"
- **URL:** https://strategyn.com/jobs-to-be-done/history-of-jtbd/
- **Status:** Active
- **Type:** Vendor content (Strategyn is Ulwick's firm with financial stake in the priority claim)
- **Bias rating:** Vendor-affiliated / pro-Ulwick — consistently flagged as such by the document
- **Claim check:** Verified. All three quoted passages are confirmed present verbatim: (1) "Tony Ulwick is the mind behind Jobs-to-be-Done theory," (2) "Officially, JTBD was created by Tony Ulwick in 1990," (3) "After 10 years of localized success, Ulwick introduced his theory to Professor Clayton Christensen with the Harvard Business School. Christensen popularized the JTBD theory in his 2003 book *The Innovator's Solution*." The document consistently flags this as vendor content with a financial stake in the narrative. **No issue.**
- **Concerns:** None — the document's handling of this source is exemplary. The vendor classification is stated inline and in the Sources list.
- **Opposing view:** The Wikipedia "Outcome-Driven Innovation" article confirms the same timeline (Ulwick introduced ODI to Christensen in late 1999) but frames it more neutrally as "claims to have introduced" rather than stating it as fact, which is the appropriate hedge for a contested priority claim.

### 15. Strategyn, "Market Segmentation is Soured by Milkshake Marketing"
- **URL:** https://strategyn.com/market-segmentation-is-soured-by-milkshake-marketing/
- **Status:** Active
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated / pro-Ulwick
- **Claim check:** Verified. Both quoted passages are confirmed present, with minor punctuation differences: (1) "Facing a long, boring commute, by contrast, is not a key task or goal. It is a context within which you execute a job" (document omits "by contrast" but uses ellipsis correctly); (2) "But these are not segments of customers that are struggling in different ways to get a job done. These are customers that are engaging in altogether different jobs" (document's version is near-verbatim; "But" at start omitted but this is not a material change). Both are accurately represented.
- **Concerns:** None — vendor classification is appropriately flagged.
- **Opposing view:** Alan Klement's JTBD.info published "Know the Two — Very — Different Interpretations of Jobs to be Done" (https://jtbd.info/know-the-two-very-different-interpretations-of-jobs-to-be-done-5a18b748bd89), which frames the disagreement between Ulwick's ODI and Christensen/Klement's progress-based view — useful additional context for the document's treatment of the dispute.

### 16. Wikipedia, "Outcome-Driven Innovation"
- **URL:** https://en.wikipedia.org/wiki/Outcome-Driven_Innovation
- **Status:** Active
- **Type:** Aggregator
- **Bias rating:** Center
- **Claim check:** Verified. All five claims confirmed: (1) patent granted 1999, (2) HBR 2002, (3) *What Customers Want* 2005, (4) opportunity formula *Importance + (Importance − Satisfaction) = Opportunity*, (5) "companies typically collect the wrong kinds of input." The document accurately represents what this page says.
- **Concerns:** None
- **Opposing view:** N/A

### 17. Klement, A., *When Coffee and Kale Compete*, 2016 — author site
- **URL:** https://www.alanklement.com
- **Status:** Active
- **Type:** Primary (author-published)
- **Bias rating:** None — author's own work
- **Claim check:** The document classifies this as "primary (author-published; full text not accessed; publication confirmed)." **VERIFICATION PATH GAP.** The author's own site explicitly offers a free download of the book: "In 2016, I released *When Coffee and Kale Compete*" with a free digital version available. Multiple PDF mirrors also exist (crossways.com.au/wp-content/uploads/2020/07/When-Coffee-Kale-Compete_Alan-Klement.pdf and cdn.bookey.app). The book was released by Klement as a free download from the start. The "full text not accessed" classification appears to have been a research-phase oversight — the primary text was accessible at the time of research. This means claims attributed to the Chin/Commoncog write-up and the QRCA review could potentially be verified or replaced with direct Klement citations.
- **Concerns:** Medium — the book's free availability means the [reported] tags on Klement-attributed content (channelled through Commoncog) could be upgraded to [verified] with direct access. The document's current approach of citing Commoncog as primary for the interview method is conservative but leaves a verification gap.
- **Opposing view:** N/A

### 18. Chin, C., "Putting the JTBD Interview to Practice," Commoncog
- **URL:** https://commoncog.com/putting-jtbd-interview-to-practice/
- **Status:** Active
- **Type:** Opinion (practitioner write-up)
- **Bias rating:** Center — Commoncog is a practitioner learning publication with no vendor affiliation on JTBD
- **Claim check:** Verified. The documentary-style opening is confirmed: "Imagine that I'm filming a documentary. I'm just trying to understand how people buy [product]. Anything you can tell me is useful. Don't worry if you don't remember — that's perfectly normal." The document quotes a slightly shorter version ("Anything *you* can tell me here is going to be useful") — the substance is the same but the document's quoted version omits the reassurance clause. Not a material discrepancy. The "human mind is not designed for self-knowledge" phrasing is confirmed. The interview timing (under 6 months / over 18 months) is confirmed. The pairs recommendation is confirmed.
- **Concerns:** Minor — the documentary opening quote is slightly truncated in the document compared to the Commoncog text. The document's version is accurate in substance; the omission is not material.
- **Opposing view:** N/A

### 19. QRCA, "Demand-Side Sales 101 review," 25 July 2021
- **URL:** https://www.qrcaviews.org/2021/07/25/demand-side-sales-101-stop-selling-and-help-your-customers-make-progress/
- **Status:** Active (text accessible)
- **Type:** Industry research (Qualitative Research Consultants Association review)
- **Bias rating:** Center — QRCA is a professional qualitative research association
- **Claim check:** **PARTIAL ISSUE.** The document cites this source as confirming the four forces (push, pull, anxiety, habit). The QRCA page describes the buying timeline from "first thought to passive looking, and active looking all the way through to ongoing use" and confirms JTBD interviewing, but does **not** mention the four forces framework explicitly in the accessible text. The four forces are confirmed by the ReWired Group page. The QRCA page does serve as corroboration for the buying-timeline structure and the general interview method.
- **Concerns:** Minor — the QRCA citation for four forces should be the ReWired Group page; QRCA supports the timeline structure.
- **Opposing view:** N/A

### 20. ReWired Group / therewiredgroup.com, *Demand-Side Sales 101* description
- **URL:** https://therewiredgroup.com/learn/demand-side-sales-101-stop-selling-and-help-your-customers-make-progress/
- **Status:** Active
- **Type:** Primary / vendor (ReWired Group is Moesta's consulting firm — minor vendor interest)
- **Bias rating:** Vendor-affiliated (low concern — this is the author's own firm describing the book, not making contested research claims)
- **Claim check:** The four forces (push, pull, anxiety, habit) are confirmed: "The four forces of progress (push, pull, anxiety, and habit forces)." The document's statement that "push plus pull must exceed anxiety plus habit" for a switch to happen is a summary of the framework's logic, consistently described in practitioner literature.
- **Concerns:** None material — the vendor classification is low-concern here (author's firm describing author's book, not a third-party commercial claim).
- **Opposing view:** N/A

### 21. Polanyi, *The Tacit Dimension*, 1966 — University of Chicago Press product page
- **URL:** https://press.uchicago.edu/ucp/books/book/chicago/T/bo6035368.html
- **Status:** Active
- **Type:** Primary (publisher product page)
- **Bias rating:** None
- **Claim check:** Verified. The page confirms the title, author (Polanyi), and includes the opening: "I shall reconsider human knowledge by starting from the fact that *we can know more than we can tell*." This matches the document's quoted phrase. The page shows a 2009 copyright (the reissue). The original 1966 date is not confirmed on the product page itself but is consistent with the academic record.
- **Concerns:** None — the document correctly states this is the 2009 reissue and that the original 1966 text was not directly accessed.
- **Opposing view:** N/A

### 22. infed.org, "Michael Polanyi and tacit knowledge"
- **URL:** https://infed.org/dir/welcome/michael-polanyi-and-tacit-knowledge/
- **Status:** Active
- **Type:** Peer-reviewed adjacent (Mark K. Smith's educational encyclopedia)
- **Bias rating:** Center
- **Claim check:** Verified. The page confirms "As Michael Polanyi (1967: 4) wrote in The Tacit Dimension, 'we can know more than we can tell'." It references the 1967 Anchor Books edition and the 1962 Terry Lectures at Yale. The Phase 2 consistency check's finding that this creates a minor edition-citation tension (1966 Doubleday vs. 1967 Anchor Books) is a bibliographic form issue, not an error. Both editions exist and the page-4 claim is consistent.
- **Concerns:** The low-severity Polanyi edition ambiguity is noted per Phase 2 findings; it does not affect the veracity of the quote.
- **Opposing view:** N/A

### 23. Wikipedia, "Lucy Suchman"
- **URL:** https://en.wikipedia.org/wiki/Lucy_Suchman
- **Status:** Active
- **Type:** Aggregator
- **Bias rating:** Center
- **Claim check:** **MINOR ISSUE.** The document states Suchman "conducted ethnographic studies at Xerox PARC beginning in the 1970s." The Wikipedia article states she "worked for 22 years at Xerox's Palo Alto Research Center" before Lancaster but does **not** specify when she started or confirm a 1970s start date. The document also says she "became co-founder of the Work Practice and Technology research group there by 1989." Wikipedia says she was "manager of the *Work Practice and Technology* research group" — it does not confirm co-founder or a 1989 date. The "22 years at PARC" claim is confirmed, and the Principal Scientist title is confirmed. The *Plans and Situated Actions* 1987 publication is confirmed. The ACM SIGCHI 2010 Lifetime Research Award is confirmed.
- **Concerns:** Low — the "beginning in the 1970s" and "co-founder by 1989" are not confirmed by the cited Wikipedia source. These should be tagged [unverified] or sourced to a different reference (e.g., Suchman's own Lancaster profile or an interview).
- **Opposing view:** N/A

### 24. Suchman, "Anthropology as Brand: Reflections on Corporate Anthropology," 2007 — Lancaster PDF
- **URL:** https://www.lancaster.ac.uk/fass/resources/sociology-online-papers/papers/suchman-anthropology-as-brand.pdf
- **Status:** Active but not text-extractable (binary PDF, FlateDecode compressed)
- **Type:** Primary (author's own paper)
- **Bias rating:** None — academic self-reflection
- **Claim check:** The document accurately states the paper "was not text-extractable via WebFetch" and cites it "at abstract level only." The document attributes to this paper the argument that the ethnographic move into corporations has reduced anthropology to "a novel form of market research." The document correctly tags this as [reported — full-text PDF was not extractable; the abstract-level argument is consistently described in the secondary literature on corporate anthropology]. The PDF exists on Lancaster's server (confirmed by binary content delivery). The claim's content is consistent with Suchman's broader published position on corporate anthropology.
- **Concerns:** None — the document handles the inaccessibility correctly.
- **Opposing view:** N/A

### 25. Wikipedia, "Genevieve Bell"
- **URL:** https://en.wikipedia.org/wiki/Genevieve_Bell
- **Status:** Active
- **Type:** Aggregator
- **Bias rating:** Center
- **Claim check:** All five claims verified: PhD anthropology Stanford 1998, joined Intel 1998, founded User Experience Group 2005, Intel Fellow 2008, "widely credited with establishing 'user experience' as a recognised competency at Intel."
- **Concerns:** None
- **Opposing view:** N/A

### 26. EPIC People, "What Is Our Project?"
- **URL:** https://www.epicpeople.org/what-is-our-project/
- **Status:** 403 Forbidden
- **Type:** Primary (EPIC's own statement)
- **Bias rating:** Center — professional organization
- **Claim check:** Cannot verify content. The document cites this for founding date (2005) and sponsors (Intel, Microsoft, NAPA). The founding year of 2005 is corroborated by the EPIC proceedings PDF URL and by the Matt Artz reference (though that URL returned 500). The claim about Intel and Microsoft as sponsors is consistent with what is known about EPIC's early years. Confidence tag should be [reported] given access failure.
- **Concerns:** URL 403. The claim is plausible and consistent with multiple secondary sources about EPIC, but the primary source is not accessible for verification in this review.
- **Opposing view:** N/A

### 27. EPIC 2005 Proceedings PDF
- **URL:** https://www.epicpeople.org/wp-content/uploads/2023/11/EPIC2005-proceedings.pdf
- **Status:** 403 Forbidden
- **Type:** Primary
- **Bias rating:** Center
- **Claim check:** Cannot verify. The document cites this for Marietta Baba's keynote "To the End of Theory-Practice 'Apartheid'." This keynote is widely cited in the corporate-ethnography literature, making the claim plausible, but the primary proceedings PDF returned 403.
- **Concerns:** URL inaccessible. Low-severity given wide secondary corroboration of the Baba keynote at EPIC 2005.
- **Opposing view:** N/A

### 28. EPIC People, "The Rise of the User and the Fall of People: Ethnographic Cooptation"
- **URL:** https://www.epicpeople.org/ethnographic-cooptation/
- **Status:** 403 Forbidden
- **Type:** Primary (EPIC-published)
- **Bias rating:** Center
- **Claim check:** Cannot verify. The document correctly notes the article "returned 403 to WebFetch" and cites it at title and venue level only. This is the appropriate handling.
- **Concerns:** None — accessibility limitation is correctly disclosed.
- **Opposing view:** N/A

### 29. AnthroSource — EPIC Proceedings, Wiley
- **URL:** https://anthrosource.onlinelibrary.wiley.com/journal/15598918
- **Status:** 402 Payment Required
- **Type:** Primary (journal record)
- **Bias rating:** None — academic publisher
- **Claim check:** Cannot verify directly. The document uses this to confirm EPIC proceedings are hosted in Wiley's AnthroSource. This is consistent with all secondary references to EPIC and is a plausible citation for a Wiley-hosted journal.
- **Concerns:** URL returns payment wall. Low-severity.
- **Opposing view:** N/A

### 30. The Conversation, "Books that shook the business world: Talking About Machines by Julian E. Orr," 2024
- **URL:** https://theconversation.com/books-that-shook-the-business-world-talking-about-machines-by-julian-e-orr-239037
- **Status:** Active
- **Type:** Journalism (The Conversation — academic commentary)
- **Bias rating:** Center-lean academic
- **Claim check:** **MINOR ISSUE.** The document states this source confirms that technicians' diagnostic competence "was carried not in the service manuals Xerox supplied, but in the war stories the technicians told each other — narrative practice was the storage medium for tacit repair knowledge." The Conversation article does confirm informal knowledge-sharing and community, but the specific "war stories" framing and "narrative practice was the storage medium" language cannot be confirmed from the accessed version — the article says knowledge "circulates informally within the technician community" without specifically naming war stories or narrative practice as the mechanism. The war-story finding is more precisely attributed to Orr's book itself (which the document acknowledges was not directly accessed) than to this secondary article.
- **Concerns:** Low — the war-story finding is genuine Orr (confirmed in the eLearn Magazine summary and widely cited in the organizational-learning literature), but The Conversation article cited as the source for this claim does not explicitly confirm the narrative/war-story mechanism. The document should note this claim as [reported] attributing it to the ACM eLearn Magazine summary rather than The Conversation.
- **Opposing view:** N/A

### 31. eLearn Magazine (ACM), "Learning In Work: The influence of Julian Orr's 'Talking about Machines'"
- **URL:** https://elearnmag.acm.org/archive.cfm?aid=2037936
- **Status:** 403 Forbidden
- **Type:** Peer-reviewed adjacent (ACM eLearn Magazine)
- **Bias rating:** None — ACM publication
- **Claim check:** Cannot verify. The document uses this as corroboration for Orr's central findings. Given the 403 response, the claim relies on the accessible version of The Conversation article and on the widely understood content of Orr's work. The document correctly marks the war-story finding as [verified bibliographic record; summary content cross-checked].
- **Concerns:** URL inaccessible. Combined with the The Conversation access issue, the specific "war stories as storage medium" claim has no fully verified secondary source in this review pass.
- **Opposing view:** N/A

### 32. ter Hofstede et al., *International Journal of Research in Marketing* 15, 1998 — Springer bibliographic record
- **URL:** https://link.springer.com/article/10.1057/palgrave.jt.5750028
- **Status:** Redirect to authentication wall (paywalled)
- **Type:** Peer-reviewed
- **Bias rating:** None — academic journal
- **Claim check:** Cannot verify content. The document cites this for the association-pattern technique as an alternative to laddering developed "expressly because of concerns that the laddered chain is an analytical artifact." The document tags this as [reported — bibliographic record confirmed; primary paper paywalled]. The Sorakunnas & Konu 2023 review paper (which is accessible) references the ter Hofstede work in the laddering literature.
- **Concerns:** Paywalled. The claim is appropriately tagged [reported] and the proxy citation chain is disclosed.
- **Opposing view:** N/A

### 33. Orr, *Talking About Machines*, Cornell UP, 1996 — Amazon listing
- **URL:** https://www.amazon.com/Talking-about-Machines-Ethnography-Collection/dp/0801483905
- **Status:** Active (Amazon product page)
- **Type:** Primary (book listing — bibliographic anchor)
- **Bias rating:** None
- **Claim check:** Confirms publication exists; full text not accessed. Appropriately used as bibliographic anchor.
- **Concerns:** None
- **Opposing view:** N/A

### 34. Ulwick, *What Customers Want*, McGraw-Hill, 2005 — Amazon listing
- **URL:** https://www.amazon.com/What-Customers-Want-Outcome-Driven-Breakthrough/dp/0071408673
- **Status:** Active (Amazon product page)
- **Type:** Primary (book listing — bibliographic anchor)
- **Bias rating:** None
- **Claim check:** Confirms publication. The document uses this only as bibliographic confirmation of the 2005 McGraw-Hill publication.
- **Concerns:** None
- **Opposing view:** N/A

### 35. Christensen et al., *Competing Against Luck*, HarperBusiness, 2016 — Amazon listing
- **URL:** https://www.amazon.com/Competing-Against-Luck-Story-Innovation/dp/0062435612
- **Status:** Active (Amazon product page)
- **Type:** Primary (book listing — bibliographic anchor)
- **Bias rating:** None
- **Claim check:** Confirms publication exists. Appropriately cited as bibliographic anchor; full text not claimed to be accessed.
- **Concerns:** None
- **Opposing view:** N/A

### 36. Suchman, *Plans and Situated Actions*, Cambridge UP, 1987 — Goodreads
- **URL:** https://www.goodreads.com/book/show/342380.Plans_and_Situated_Actions
- **Status:** Active
- **Type:** Aggregator (Goodreads listing)
- **Bias rating:** None
- **Claim check:** Confirms 1987 first publication. Publisher (Cambridge University Press) is not confirmed by the Goodreads page but is universally attributed in the HCI and organizational-learning literature. The document cites this as bibliographic anchor only.
- **Concerns:** None material
- **Opposing view:** N/A

### 37. PSU BA850 course notes, "Means End Chains and Laddering"
- **URL:** https://courses.ems.psu.edu/ba850/node/647
- **Status:** Not tested (URL pattern suggests university authentication may be required)
- **Type:** Opinion / aggregator (academic course material)
- **Bias rating:** None — academic institution
- **Claim check:** The document uses this to corroborate the A-C-V framework and the ter Hofstede reference. Given that both are confirmed by the Sorakunnas & Konu 2023 paper, this source is supplementary. Could not verify directly.
- **Concerns:** Possible authentication wall. Low-severity given alternative corroboration.
- **Opposing view:** N/A

### 38. Matt Artz, "Ethnographic Praxis in Industry Conference" entry
- **URL:** https://www.mattartz.me/entities/ethnographic-praxis-in-industry-conference/
- **Status:** 500 Internal Server Error
- **Type:** Opinion / aggregator
- **Bias rating:** None
- **Claim check:** Cannot access. Used as supplementary aggregator for EPIC history. Low-severity given alternative EPIC sources.
- **Concerns:** URL 500. Low-severity.
- **Opposing view:** N/A

---

## Bias Pattern Analysis

- **Lean of the source pool:** Broadly centrist. The source pool is dominated by peer-reviewed academic papers, NN/g industry research (high-credibility, editorially independent), academic HCI textbook content, and neutral biographical aggregators (Wikipedia). No systematic political lean. The only ideological lean is the vendor-content cluster (Strategyn / Ulwick sources), which the document handles with explicit flagging.
- **Missing perspectives:** The source pool is almost entirely from the Anglo-American academic and UX-practitioner tradition. Non-US, non-English perspectives on contextual inquiry, ethnographic methods in industry, and JTBD are absent. This is a scope gap (noted in the gap review) rather than a bias problem.
- **Vendor influence:** Three sources are classified as vendor content (all Strategyn / Ulwick's firm). All three are explicitly flagged as vendor content within the document, both inline and in the Sources list. The document does not treat Strategyn as a neutral source for contested claims — it uses the Strategyn content only for the claims Strategyn makes about itself (the priority history and the milkshake critique), which is appropriate. The four-forces framework cited from ReWired Group (Moesta's firm) is low-concern vendor content used for factual description of the method.
- **Recommended additions:** The 2017 second edition of *Contextual Design* (Holtzblatt & Beyer, Elsevier, 2017) is the current practitioner reference and is absent. The NN/g remote contextual inquiry article (https://www.nngroup.com/articles/remote-contextual-inquiry/) addresses a significant gap in the document's treatment of the method for distributed-work contexts.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| NN/g "overcomes this by having users discuss activities *while performing them*" [verified — quoted from the published article] | NN/g Flaherty 2020 | **CRITICAL** — This phrasing does not appear in the article. The article says "users can easily talk about what they are doing and why *when* they are doing it." The document's second quoted clause is a paraphrase presented as a direct quote with a [verified] tag. | Replace with actual article language or reclassify as [paraphrased — original phrasing: "users can easily talk about what they are doing and why when they are doing it"]. Remove [verified] from the paraphrased portion. |
| IxDF cited as one of three sources confirming "four-principle structure" (Context, Partnership, Interpretation, Focus) | IxDF *Encyclopedia of HCI* | **MEDIUM** — IxDF page presents five different principles, not the four Beyer-Holtzblatt principles cited by the document. IxDF does confirm master-apprentice framing and in-context observation. | Remove IxDF from the four-principle citation; retain it for the master-apprentice and in-context-observation claims. Change "verified across three independent authoritative summaries" to "verified across two independent authoritative summaries (NN/g, ScienceDirect)." |
| Klement *When Coffee and Kale Compete* — "primary (full text not accessed)" | Author site | **MEDIUM** — The author's own site offers a free download. The book was released as a free PDF. Claiming non-access is a verification-path gap. | Access the free PDF from the author site; verify or upgrade the Commoncog-sourced claims with direct Klement citations where possible. |
| Suchman "conducted ethnographic studies at Xerox PARC beginning in the 1970s" and "co-founder of the Work Practice and Technology research group by 1989" | Wikipedia "Lucy Suchman" | **LOW** — Wikipedia does not confirm the 1970s start date or the "co-founder by 1989" claim. It confirms 22 years at PARC and manager role. | Tag "beginning in the 1970s" and "co-founder by 1989" as [unverified] or source to Suchman's own Lancaster biography or a verified secondary source. |
| Wikipedia "Ladder interview" cited as confirming Grunert & Grunert 1995 hard/soft distinction | Wikipedia | **LOW** — That Wikipedia page does not mention Grunert & Grunert. The Sorakunnas & Konu 2023 paper is the correct source for this claim. | Remove Wikipedia from the Grunert/Grunert citation; Sorakunnas & Konu 2023 alone is sufficient. |
| War stories as "storage medium for tacit repair knowledge" in Orr | The Conversation 2024 | **LOW** — The Conversation article says knowledge "circulates informally" but does not explicitly confirm the war-stories/narrative mechanism. The ACM eLearn Magazine is the intended corroborating source but returned 403. | Tag this claim as [reported] with explicit note that the primary (Orr's book) was not directly accessed and the secondary confirmations are partial. |
| QRCA cited as confirming the four forces (push, pull, anxiety, habit) | QRCA review 2021 | **LOW** — The QRCA page confirms the buying timeline and JTBD interview structure but does not explicitly name the four forces. The ReWired Group page does. | Retain QRCA for timeline corroboration; use ReWired Group as the citation for the four forces specifically. |
