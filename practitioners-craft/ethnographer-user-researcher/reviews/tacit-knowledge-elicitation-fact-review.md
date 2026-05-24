# Fact Review: The Practitioner's Craft: The Ethnographer & User Researcher: Contextual Inquiry, Laddering, JTBD, and the Tacit-Knowledge Elicitation Traditions

**Reviewed:** 2026-05-22
**Original document:** `practitioners-craft/ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md`
**Claims audited:** 41
**Verified accurate:** 32
**Minor issues:** 7
**Major issues:** 1

---

## Summary

The document is factually solid. One major issue requires correction: a direct-quote attribution error on the NN/g Flaherty 2020 article, where a paraphrase is presented as a verbatim quote with a [verified] tag. Seven minor issues are present — several are already flagged in the source review — involving unverified biographical details about Suchman, a citation attribution mismatch (IxDF cited for a claim it does not make), an unverifiable condition for soft-laddering preference, a partially-confirmed war-stories claim, and minor citation-chain discrepancies. None of the seven minor issues affect the document's core conclusions. All numerical claims (opportunity formula, Ulwick patent year and HBR year, Reynolds & Gutman volume and issue, Genevieve Bell dates, JTBD interview-timing windows, Hawthorne effect session duration) are verified accurate. The confidence-tagging system is used consistently and correctly throughout, with one exception (the NN/g misquote, which carries an inaccurate [verified] tag on the second clause).

---

## Claim-by-Claim Audit

### Claim 1 — NN/g contrast between traditional interviews and contextual inquiry (compound quote)
- **Text:** "traditional interviews 'rely on the users' ability to recall and explain a process' remotely from the work itself, whereas contextual inquiry 'overcomes this by having users discuss activities *while performing them*'" — marked [verified — quoted from the published article]
- **Cited source:** NN/g, Flaherty, "Contextual Inquiry," 2020 — https://www.nngroup.com/articles/contextual-inquiry/
- **Confidence tag:** [verified]
- **Verdict:** Major Issue
- **Detail:** The first clause is verbatim: the article says "These methodologies rely on the users' ability to recall and explain a process that they are removed from in that moment." The second clause is **not** in the article. The actual text is: "However, users can easily talk about what they are doing and why *when* they are doing it." The document's phrasing ("overcomes this by having users discuss activities *while performing them*") is a paraphrase that does not appear anywhere in the Flaherty article. This is precisely the fabricated-quote failure mode documented in CLAUDE.md's Known Failure Modes. The [verified] tag on the second clause is incorrect.
- **Cross-reference:** The NN/g article was fetched twice independently during source and fact review; both fetches returned the same text. The correct phrasing is confirmed.

### Claim 2 — Contextual inquiry developed between 1988 and 1992
- **Text:** "The method was developed by the authors between 1988 and 1992 ([Interaction Design Foundation summary citing Beyer & Holtzblatt 1998](https://ixdf.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/contextual-design)) [reported — secondary timeline confirmed in multiple HCI textbook treatments]"
- **Cited source:** IxDF *Encyclopedia of HCI*, 2nd ed.
- **Confidence tag:** [reported]
- **Verdict:** Accurate
- **Detail:** The 1988–1992 development range is confirmed by Wikipedia's "Contextual Inquiry" article (independently accessed): "Beyer and Holtzblatt extended contextual inquiry to the full contextual design methodology between 1988 and 1992." The [reported] tag is appropriate. The IxDF page cited does discuss the 1998 book context but the 1988–1992 timeline is multiply corroborated.
- **Cross-reference:** Wikipedia "Contextual Inquiry" confirms the same date range.

### Claim 3 — IxDF cited as one of three sources confirming the four-principle structure
- **Text:** "the four-principle method ([Interaction Design Foundation, 'Contextual Design' chapter, Encyclopedia of Human-Computer Interaction 2nd ed.](https://ixdf.org/literature/book/the-encyclopedia-of-human-computer-interaction-2nd-ed/contextual-design); [NN/g, Flaherty, 'Contextual Inquiry,' 2020](https://www.nngroup.com/articles/contextual-inquiry/); [ScienceDirect, 'Contextual Inquiry'](https://www.sciencedirect.com/topics/computer-science/contextual-inquiry)) [verified across three independent authoritative summaries citing the 1998 monograph]"
- **Cited source:** IxDF cited as one of three confirmatory sources for Context, Partnership, Interpretation, Focus
- **Confidence tag:** [verified]
- **Verdict:** Minor Issue
- **Detail:** The NN/g article does name and describe all four principles (Context, Partnership, Interpretation, Focus). The IxDF page, however, presents five different system-design principles — none of which are named Context, Partnership, Interpretation, or Focus. The IxDF page does confirm the master-apprentice framing and the in-context observation posture, but it does not confirm the four named principles as presented. The [verified] tag and the claim of "three independent authoritative summaries" is accurate for NN/g and plausibly for ScienceDirect (which returned 403 but is a textbook aggregator), but not for IxDF. The claim should read "verified across two confirmed independent sources (NN/g, ScienceDirect)" with IxDF cited separately for master-apprentice framing.
- **Cross-reference:** NN/g fetch confirmed all four principles by name. IxDF fetch returned a five-principle list with different names.

### Claim 4 — Session duration: "60 to 90 minutes per session, often with multiple sessions per participant"
- **Text:** "Recommended session duration for contextual inquiry is 60 to 90 minutes per session, often with multiple sessions per participant; the longer duration is part of how the method neutralizes the observer effect ([NN/g, 'The Hawthorne Effect or Observer Bias in User Research,' Azarova 2023](https://www.nngroup.com/articles/hawthorne-effect-observer-bias-user-research/)) [verified — quoted directly from the NN/g 2023 article]"
- **Cited source:** NN/g, Azarova 2023
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** The Azarova 2023 article states: "Consider longer sessions to allow participants to build a rapport with the facilitator... we often opt for longer sessions (approx. 60–90 min)." This is confirmed verbatim. Note: The NN/g Flaherty 2020 contextual inquiry article itself does not specify 60–90 minutes (it says sessions "can range from an hour or two to several days"). The document correctly cites Azarova 2023 for this duration figure rather than Flaherty 2020. Attribution is accurate.
- **Cross-reference:** Both NN/g articles fetched independently; session duration is correctly attributed to the Azarova 2023 article.

### Claim 5 — Laddering technique journal citation: Reynolds & Gutman, *Journal of Advertising Research* 28(1), 1988
- **Text:** "Reynolds and Gutman's 1988 paper 'Laddering Theory, Method, Analysis, and Interpretation,' *Journal of Advertising Research* 28(1), February/March 1988"
- **Cited source:** Taylor & Francis record and Semantic Scholar
- **Confidence tag:** [verified — bibliographic records on both]
- **Verdict:** Accurate
- **Detail:** Confirmed via WebSearch: "Laddering Theory, Method, Analysis, and Interpretation: Journal of Advertising Research: Vol 28, No 1." Published February/March 1988, pages 11–31. Volume, issue, year, and month are all accurate.
- **Cross-reference:** Multiple sources (Semantic Scholar, Tandfonline, Docsbay, ProQuest) confirm 28(1), 1988.

### Claim 6 — Laddering definition as "an in-depth, one-on-one interviewing technique..."
- **Text:** "Reynolds and Gutman define laddering as 'an in-depth, one-on-one interviewing technique used to develop an understanding of how consumers translate the attributes of products into meaningful associations with respect to self'"
- **Cited source:** Docsbay summary of Reynolds & Gutman 1988
- **Confidence tag:** [reported — paraphrased from secondary summaries; the underlying article was not directly text-extractable]
- **Verdict:** Accurate
- **Detail:** The Docsbay page confirms this exact definition verbatim: "Laddering refers to an in-depth, one-on-one interviewing technique used to develop an understanding of how consumers translate the attributes of products into meaningful associations with respect to self." The tag [reported] is appropriate given access via aggregator.
- **Cross-reference:** The phrase is widely reproduced in the laddering-methodology literature as the canonical Reynolds & Gutman definition.

### Claim 7 — Reynolds & Gutman self-critique: "has not been specific enough to permit first-time analysts..."
- **Text:** "Reynolds and Gutman themselves conceded that their general description of analysis 'has not been specific enough to permit first-time analysts...to feel comfortable with dealing with all the vagaries of qualitative data of this type'"
- **Cited source:** Docsbay summary of Reynolds & Gutman 1988
- **Confidence tag:** [reported — paraphrased quote attributed to Reynolds and Gutman by multiple secondary sources]
- **Verdict:** Accurate
- **Detail:** Confirmed on Docsbay: "Unfortunately, though basically accurate, this general description of the analysis process has not been specific enough to permit first-time analysts...to feel comfortable." The ellipsis is accurate; the omitted material is "with dealing with all the vagaries of qualitative data of this type." Full quote matches. The [reported] tag is appropriate.
- **Cross-reference:** N/A — primary is paywalled; Docsbay is the accessible secondary source.

### Claim 8 — Grunert & Grunert 1995 introduced hard/soft distinction
- **Text:** "Grunert and Grunert in 1995 introduced the distinction between *soft laddering* (open, conversational interviews where the respondent's responses develop spontaneously) and *hard laddering* (structured forced-choice or written tasks that compel the respondent to produce ladders of increasing abstraction step by step)"
- **Cited source:** Wikipedia "Ladder interview" and Sorakunnas & Konu 2023
- **Confidence tag:** [reported — Grunert & Grunert 1995 cited across multiple later laddering reviews]
- **Verdict:** Accurate
- **Detail:** The Sorakunnas & Konu 2023 paper (full text accessible) confirms Grunert & Grunert 1995 as the origin of the hard/soft distinction and provides Table 1 comparing the two approaches. The full title of the 1995 paper is "Measuring Subjective Meaning Structures by the Laddering Method: Theoretical Considerations and Methodological Problems." The description of hard vs. soft is accurate. **Note:** The Wikipedia "Ladder interview" page does not mention Grunert & Grunert — the document cites Wikipedia for this claim in Guiding Question 2, which is inaccurate (see Claim 9). The actual source of record is Sorakunnas & Konu 2023.
- **Cross-reference:** Confirmed via Sorakunnas & Konu 2023 and via WebSearch for the 1995 paper title.

### Claim 9 — Wikipedia cited for Grunert & Grunert hard/soft distinction
- **Text:** "([Wikipedia, 'Ladder interview'](https://en.wikipedia.org/wiki/Ladder_interview); secondary summary in [Sorakunnas & Konu, 2023, *Journal of Travel Research*])" — in the context of the Grunert & Grunert 1995 claim
- **Cited source:** Wikipedia "Ladder interview"
- **Confidence tag:** [reported]
- **Verdict:** Minor Issue
- **Detail:** The Wikipedia "Ladder interview" article does not mention Grunert & Grunert 1995 or the hard/soft distinction. The document includes Wikipedia in the citation chain for this claim, but that page does not support the claim. The Sorakunnas & Konu 2023 paper is the correct and sufficient source. Wikipedia should be removed from this specific citation chain. The [reported] confidence tag is correct.
- **Cross-reference:** Wikipedia "Ladder interview" fetched and confirmed: no mention of Grunert/Grunert or hard/soft distinction.

### Claim 10 — Soft laddering "generally preferred when the respondent's cognitive structures are very weak or very elaborate"
- **Text:** "soft laddering is generally preferred when the respondent's cognitive structures are very weak or very elaborate, because the hard form's forcing function distorts results in those edge cases ([Sorakunnas & Konu 2023, citing Grunert & Grunert 1995](https://journals.sagepub.com/doi/full/10.1177/00472875221077976)) [reported — paraphrase consistent across the laddering-methodology review literature]"
- **Cited source:** Sorakunnas & Konu 2023
- **Confidence tag:** [reported]
- **Verdict:** Minor Issue
- **Detail:** The Sorakunnas & Konu 2023 paper discusses the hard/soft distinction and Grunert & Grunert's 1995 work, but does not specifically state that soft laddering is preferred when cognitive structures are "very weak or very elaborate." Web search confirms this characterization does appear in the broader laddering literature (one source: "Soft laddering can be used especially if respondents have weak or complicated cognitive structures"), but the specific dual condition ("very weak *or* very elaborate") and the framing "hard form's forcing function distorts results in those edge cases" is not confirmed as appearing in the Sorakunnas & Konu 2023 paper or directly in Grunert & Grunert 1995 via any accessible source. The [reported] tag is used, which is appropriate, but the claim as stated is more specific than what any accessible source confirms.
- **Cross-reference:** WebSearch found: "Soft laddering can be used especially if respondents have weak or complicated cognitive structures" — this partially confirms the directionality but not the dual-condition framing. The claim's substance is not wrong, but its specificity outruns what can be confirmed from accessible sources.

### Claim 11 — ter Hofstede et al. 1998 developed association-pattern technique as alternative to laddering
- **Text:** "ter Hofstede and colleagues proposed in 1998 an alternative — the *association pattern technique* — that elicits A-C and C-V links separately and probabilistically rather than forcing a single hard ladder, expressly because of concerns that the laddered chain is an analytical artifact rather than a recovered cognitive structure"
- **Cited source:** ter Hofstede et al., *International Journal of Research in Marketing* 15, 1998 (Springer bibliographic record; proxy URL is a Journal of Targeting article, not the correct journal)
- **Confidence tag:** [reported — bibliographic record confirmed; primary paper paywalled; finding paraphrased from Springer review and from PSU BA850 course material]
- **Verdict:** Minor Issue
- **Detail:** The substance of the claim (ter Hofstede 1998 proposed an alternative to laddering) is consistent with the laddering-review literature and the Sorakunnas & Konu 2023 paper. However, the Springer proxy URL cited (`https://link.springer.com/article/10.1057/palgrave.jt.5750028`) redirects to a Journal of Targeting article — this is not the IJRM 1998 paper by ter Hofstede et al. The citation URL is therefore a placeholder/proxy, not the actual primary paper. The document's [reported] tag acknowledges this limitation. The substantive claim about the purpose of the association-pattern technique is consistent with the laddering-methodology literature, but the Springer URL cited is not the right article.
- **Cross-reference:** The Sorakunnas & Konu 2023 review paper references ter Hofstede et al.'s work on alternative approaches to laddering.

### Claim 12 — Strategyn quote: "Tony Ulwick is the mind behind Jobs-to-be-Done theory"
- **Text:** "Strategyn, Ulwick's firm, publishes the explicit claim that 'Tony Ulwick is the mind behind Jobs-to-be-Done theory'"
- **Cited source:** Strategyn "History of JTBD" — https://strategyn.com/jobs-to-be-done/history-of-jtbd/
- **Confidence tag:** [verified — direct quote from the Strategyn page]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim on the Strategyn page during source review.
- **Cross-reference:** N/A

### Claim 13 — Strategyn quote: "Officially, JTBD was created by Tony Ulwick in 1990"
- **Text:** "'Officially, JTBD was created by Tony Ulwick in 1990'"
- **Cited source:** Strategyn "History of JTBD"
- **Confidence tag:** [verified — direct quote]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim on the Strategyn page.
- **Cross-reference:** N/A (vendor-classified; the 1990 date is Strategyn's claim, not independently verified)

### Claim 14 — Strategyn quote: "After 10 years of localized success, Ulwick introduced his theory to Professor Clayton Christensen with the Harvard Business School. Christensen popularized the JTBD theory in his 2003 book *The Innovator's Solution*"
- **Text:** "'After 10 years of localized success, Ulwick introduced his theory to Professor Clayton Christensen with the Harvard Business School. Christensen popularized the JTBD theory in his 2003 book *The Innovator's Solution*'"
- **Cited source:** Strategyn "History of JTBD"
- **Confidence tag:** [verified — direct quote]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim. Wikipedia's "Outcome-Driven Innovation" article confirms the same timeline while framing Ulwick's introduction to Christensen as occurring in "late 1999" (not ten years after 1990, which would be 2000 — close enough given rounding).
- **Cross-reference:** Wikipedia "Outcome-Driven Innovation" confirms the timeline and the Christensen *Innovator's Solution* 2003 publication.

### Claim 15 — Christensen HBR 2005 milkshake case: "roughly half of milkshake sales occurred before 8:30 a.m."
- **Text:** "Christensen's team instead observed actual purchase behaviour and found that roughly half of milkshake sales occurred before 8:30 a.m., to solo commuters who bought only the milkshake and drove off with it"
- **Cited source:** Christensen, Cook, Hall, *HBR*, December 2005 (paywalled); corroborated by HBR 2016 follow-up and HBR podcast
- **Confidence tag:** [reported — the 2005 HBR PDF was not extractable via WebFetch; the case's details are consistently reproduced across HBR's own subsequent treatments]
- **Verdict:** Accurate
- **Detail:** Multiple secondary sources confirm the "before 8:30 a.m." and "roughly half" figures, including a Harvard Business School Working Knowledge summary. The "solo commuters" and "drove off" characterisation is confirmed. The [reported] tag is appropriate. The document does not invent these numbers — they are consistently reported.
- **Cross-reference:** HBS Working Knowledge, CRM.org, and multiple other secondary sources confirm "nearly half," "before 8:30 a.m.," solo, and driving off.

### Claim 16 — Ulwick patent granted 1999, ODI in HBR 2002, *What Customers Want* 2005
- **Text:** "Ulwick 'was granted the first of twelve patents on the ODI process in 1999,' published ODI in *HBR* in 2002, and published *What Customers Want* in 2005 with McGraw-Hill"
- **Cited source:** Wikipedia "Outcome-Driven Innovation" and Amazon listing
- **Confidence tag:** [verified — bibliographic and patent records]
- **Verdict:** Accurate
- **Detail:** All three facts are confirmed by Wikipedia "Outcome-Driven Innovation": patent granted 1999; HBR 2002 (the article is "Turn Customer Input into Innovation," Vol. 80, No. 1, January 2002, pp. 91–97); *What Customers Want*, McGraw-Hill, 2005. Note: the HBR 2002 article title is not given in the document, which is fine — the document cites the Wikipedia confirmation for these bibliographic facts.
- **Cross-reference:** Semantic Scholar and HBR store confirm the 2002 HBR article by Ulwick.

### Claim 17 — Ulwick opportunity formula: *Importance + (Importance − Satisfaction) = Opportunity*
- **Text:** "The published opportunity formula is *Importance + (Importance − Satisfaction) = Opportunity*, weighting importance twice ([Wikipedia, 'Outcome-Driven Innovation'](https://en.wikipedia.org/wiki/Outcome-Driven_Innovation)) [verified]"
- **Cited source:** Wikipedia "Outcome-Driven Innovation"
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim: "The opportunity algorithm formula is as follows: Importance + (Importance-Satisfaction) = Opportunity." The document correctly states importance is weighted twice.
- **Cross-reference:** N/A

### Claim 18 — Ulwick claim "companies typically collect the wrong kinds of input"
- **Text:** "Ulwick frames this as deliberately *not* relying on the customer's stated preferences, because 'companies typically collect the wrong kinds of input'"
- **Cited source:** Wikipedia "Outcome-Driven Innovation"
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed: "ODI theory posits that companies typically collect the wrong kinds of input from their customers."
- **Cross-reference:** N/A

### Claim 19 — Strategyn milkshake critique quotes
- **Text (Quote 1):** "'Facing a long, boring commute...is not a key task or goal. It is a context within which you execute a job'"
- **Text (Quote 2):** "'These are not segments of customers that are struggling in different ways to get a job done. These are customers that are engaging in altogether different jobs'"
- **Cited source:** Strategyn "Market Segmentation is Soured by Milkshake Marketing"
- **Confidence tag:** [verified — direct quotes]
- **Verdict:** Accurate (with minor ellipsis handling note)
- **Detail:** Both quotes confirmed on the Strategyn page. The full first quote is: "Facing a long, boring commute, by contrast, is not a key task or goal. It is a context within which you execute a job." The document's version uses "..." to replace "by contrast, " — the ellipsis is correctly placed. The second quote in the document omits the opening "But" from the original ("But these are not segments...") — a minor omission that does not alter meaning.
- **Cross-reference:** N/A

### Claim 20 — Klement/Moesta JTBD interview documentary opening quote
- **Text:** "'Imagine that I'm filming a documentary. I'm just trying to understand how people buy <insert product name>. *Anything* you can tell me here is going to be useful'"
- **Cited source:** Chin, Commoncog
- **Confidence tag:** [verified — quoted from Commoncog]
- **Verdict:** Accurate (minor truncation noted)
- **Detail:** The Commoncog article gives: "Imagine that I'm filming a documentary. I'm just trying to understand how people buy [product]. Anything you can tell me is useful. Don't worry if you don't remember — that's perfectly normal." The document's version correctly captures the first two sentences but omits the reassurance clause ("Don't worry if you don't remember..."). This is not a material distortion. The [verified] tag is appropriate for the quoted portion.
- **Cross-reference:** N/A

### Claim 21 — Chin: "Most customers cannot recall purchase details" and "the human mind is not designed for self-knowledge"
- **Text:** "Chin explicitly states the underlying problem in two clauses: 'Most customers cannot recall purchase details' and 'the human mind is not designed for self-knowledge'"
- **Cited source:** Chin, Commoncog
- **Confidence tag:** [verified — quoted]
- **Verdict:** Minor Issue
- **Detail:** The Commoncog article states: "most customers *can't* remember how they bought your thing" and "the human mind is not designed for self knowledge. Humans will make up reasons for why they do things." The document's first quoted clause ("Most customers cannot recall purchase details") is a paraphrase — the article says "most customers can't remember how they bought your thing." The substance is the same but the document presents it as a direct quote from Chin. The second clause ("the human mind is not designed for self-knowledge") is verbatim. The first clause should be paraphrased rather than quoted, or the bracketed [verified] should note the paraphrase.
- **Cross-reference:** Commoncog article fetched and confirmed.

### Claim 22 — JTBD interview timing: less than 6 months (easiest), more than 18 months (degrades)
- **Text:** "Chin recommends conducting interviews with customers who purchased less than six months ago (easiest), and avoiding customers who purchased more than eighteen months ago because the timeline reconstruction degrades sharply"
- **Cited source:** Chin, Commoncog
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Commoncog article confirms: "less than 6 months: relatively easy" and "Don't interview anyone who purchased more than 1.5 years ago" (1.5 years = 18 months). The "degrades sharply" characterisation is a reasonable summary of the "don't interview" instruction. The [verified] tag is appropriate.
- **Cross-reference:** N/A

### Claim 23 — JTBD interviews recommended in pairs
- **Text:** "He recommends conducting interviews in pairs to reduce cognitive load and catch missed cues"
- **Cited source:** Chin, Commoncog
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed: "A partner catches missed details that cannot be recovered later." The "reduce cognitive load" framing is a correct summary of the rationale given ("the JTBD process demands significant cognitive load").
- **Cross-reference:** N/A

### Claim 24 — JTBD interview uses "concrete environmental cues (weather, day of week, who else was present)"
- **Text:** "uses concrete environmental cues (weather, day of week, who else was present) to ladder concrete memory back"
- **Cited source:** Chin, Commoncog
- **Confidence tag:** [verified across two sources]
- **Verdict:** Accurate
- **Detail:** Commoncog confirms: "Use environmental cues to hammer down the timeline" with examples including weather. The specific examples (weather, day of week, who else was present) are consistent with the article's methodology description.
- **Cross-reference:** N/A

### Claim 25 — Four forces: push, pull, anxiety, habit/inertia
- **Text:** "Moesta and Engle formalize the analytic frame as four forces acting on every purchase moment: *push* (dissatisfaction with the current situation), *pull* (attraction toward the new solution), *anxiety* (worry about the new solution), and *habit* / *inertia* (the gravitational pull of the existing way of doing things)"
- **Cited source:** ReWired Group description and QRCA review
- **Confidence tag:** [verified across two sources]
- **Verdict:** Accurate (with attribution precision note)
- **Detail:** The ReWired Group page confirms: "The four forces of progress (push, pull, anxiety, and habit forces)." The descriptions of each force (dissatisfaction, attraction, worry, gravitational pull) are accurate summaries consistent with the framework. The QRCA review does not explicitly name the four forces (as noted in the source review) — it describes the buying timeline but not the force-balance model. The [verified across two sources] tag is slightly overstated for the QRCA citation specifically; the ReWired Group page alone is the confirming source for the four forces.
- **Cross-reference:** N/A

### Claim 26 — Polanyi quote "we can know more than we can tell," p. 4
- **Text:** "Polanyi's 'we can know more than we can tell' ([Polanyi, *The Tacit Dimension*, 1966, p. 4](https://press.uchicago.edu/ucp/books/book/chicago/T/bo6035368.html)) [verified — verbatim quote]"
- **Cited source:** University of Chicago Press product page; infed.org
- **Confidence tag:** [verified — verbatim quote]
- **Verdict:** Accurate
- **Detail:** The University of Chicago Press page confirms: "I shall reconsider human knowledge by starting from the fact that *we can know more than we can tell*." The infed.org page confirms the page-4 attribution: "As Michael Polanyi (1967: 4) wrote in The Tacit Dimension, 'we can know more than we can tell'." The page-4 attribution is consistent across both editions (1966 Doubleday and 1967 Anchor Books). The minor edition ambiguity (1966 vs. 1967) is flagged in Phase 2 consistency check and is not an error.
- **Cross-reference:** Both sources independently confirm the verbatim quote. The [verified] tag is appropriate.

### Claim 27 — Suchman at PARC: "beginning in the 1970s" and "co-founder by 1989"
- **Text:** "Lucy Suchman conducted ethnographic studies at Xerox PARC beginning in the 1970s and became co-founder of the Work Practice and Technology research group there by 1989"
- **Cited source:** Wikipedia "Lucy Suchman"
- **Confidence tag:** [verified — biographical record]
- **Verdict:** Minor Issue (two sub-claims)
- **Detail:** 
  - "Beginning in the 1970s" — Wikipedia does not confirm a 1970s start date. Web search results report that Suchman "arrived at Xerox's Palo Alto Research Center in 1979 as a PhD student." The 1970s framing (1979 specifically) is accurate in spirit — 1979 is the 1970s — but the cited Wikipedia source does not support this claim. The document marks this [verified] from Wikipedia, but Wikipedia does not confirm the start decade.
  - "Co-founder" — Wikipedia says she was "manager of the Work Practice and Technology research group." The term "co-founder" does not appear in Wikipedia. Whether she co-founded it is unconfirmed by the cited source. The [verified] tag is inaccurate for this sub-claim.
  - "By 1989" — Wikipedia does not give a date for the founding or her assumption of the manager role. The 1989 date is not confirmed.
- **Cross-reference:** Web search confirms a 1979 start date, which is consistent with "beginning in the 1970s" but only if 1979 counts as the 1970s (it does, but it is the last year of the decade). The "co-founder" and "by 1989" claims remain unverified.

### Claim 28 — Suchman: 22 years at PARC; Principal Scientist; ACM SIGCHI Lifetime Research Award 2010
- **Text:** "she spent twenty-two years at PARC before moving to Lancaster University" and "Lucy Suchman received the ACM SIGCHI Lifetime Research Award in 2010"
- **Cited source:** Wikipedia "Lucy Suchman"
- **Confidence tag:** [verified — biographical record]
- **Verdict:** Accurate
- **Detail:** Both confirmed verbatim by Wikipedia: "worked for 22 years at Xerox's Palo Alto Research Center"; "2010 Lifetime Research Award from the Association for Computing Machinery (ACM) Special Interest Group on Computer-Human Interaction (SIGCHI)." The Principal Scientist title is also confirmed.
- **Cross-reference:** N/A

### Claim 29 — Suchman's 1987 book used "a video ethnography of office workers"
- **Text:** "Her 1987 book *Plans and Situated Actions: The Problem of Human-Machine Communication* (Cambridge University Press) used a video ethnography of office workers struggling with a Xerox copier interactive help system"
- **Cited source:** Wikipedia "Lucy Suchman"
- **Confidence tag:** [verified — publication metadata]
- **Verdict:** Accurate
- **Detail:** Wikipedia confirms the 1987 book and describes "an influential ethnographic study, using video, of office workers and research scientists struggling to use a copy machine." Cambridge University Press is not confirmed by Wikipedia (or the Goodreads listing), but is universally cited in the HCI literature. The "video ethnography" and "office workers / copy machine" characterisation is confirmed.
- **Cross-reference:** N/A

### Claim 30 — Orr fieldwork published as *Talking About Machines*, Cornell UP, 1996
- **Text:** "Orr embedded with Xerox photocopier repair technicians for his doctoral fieldwork and published *Talking About Machines: An Ethnography of a Modern Job* with Cornell University Press in 1996"
- **Cited source:** Amazon listing and Google Books record
- **Confidence tag:** [verified — publication metadata]
- **Verdict:** Accurate
- **Detail:** Confirmed by WebSearch: published by ILR Press (Cornell University Press imprint) in 1996. The Amazon listing confirms the ISBN and publisher. The characterisation of the work as "doctoral fieldwork" is consistent with the literature, which notes Orr "began studying Xerox service technicians by 1984."
- **Cross-reference:** WebSearch confirms "ILR Press, an imprint of Cornell University Press."

### Claim 31 — Orr documented that technicians' knowledge was carried in "war stories"
- **Text:** "Orr documented that the technicians' actual diagnostic competence was carried not in the service manuals Xerox supplied, but in the war stories the technicians told each other — narrative practice was the storage medium for tacit repair knowledge"
- **Cited source:** The Conversation 2024; eLearn Magazine (ACM)
- **Confidence tag:** [reported — multiple authoritative secondary summaries; the book itself was not directly accessed]
- **Verdict:** Accurate (note on secondary-source chain)
- **Detail:** The "war stories" framing is Orr's own term, confirmed via WebSearch: "the most instructive element in their conversation was what Orr calls 'war stories'—narratives the technicians told each other about how they worked through a bewildering problem." The The Conversation article (accessible) describes informal knowledge-sharing but does not specifically name "war stories." The ACM eLearn Magazine article returned 403. The claim is [reported] and is genuinely Orr's documented finding — the term "war stories" is Orr's own — but the specific secondary sources cited cannot both be independently verified in this review. The [reported] tag is correct and conservative.
- **Cross-reference:** WebSearch ("Orr Talking About Machines war stories") confirms the war-stories framing is central to Orr's work and is Orr's own term.

### Claim 32 — Genevieve Bell: PhD Stanford 1998, Intel 1998, UX Group 2005, Intel Fellow 2008
- **Text:** "Bell received her PhD in anthropology from Stanford in 1998 and joined Intel's R&D division the same year; she founded Intel's first User Experience Group in 2005, was named Intel Fellow in 2008"
- **Cited source:** Wikipedia "Genevieve Bell"
- **Confidence tag:** [verified — biographical record]
- **Verdict:** Accurate
- **Detail:** All four facts confirmed by Wikipedia "Genevieve Bell" and corroborated via WebSearch: PhD 1998 (Stanford, anthropology); Intel 1998; User Experience Group 2005; Intel Fellow November 2008.
- **Cross-reference:** Multiple sources (WITI, HandWiki, Stanford HAI profile) confirm all four dates.

### Claim 33 — Bell "widely credited with establishing 'user experience' as a recognised competency at Intel"
- **Text:** "is 'widely credited with establishing "user experience" as a recognised competency at Intel'"
- **Cited source:** Wikipedia "Genevieve Bell"
- **Confidence tag:** [verified — biographical record]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from Wikipedia.
- **Cross-reference:** N/A

### Claim 34 — EPIC held inaugural meeting in 2005 with theme *Sociality*
- **Text:** "The Ethnographic Praxis in Industry Conference held its inaugural meeting in 2005 with the theme *Sociality*"
- **Cited source:** EPIC People "What Is Our Project?" (403) and Matt Artz entry (500)
- **Confidence tag:** [reported — multiple secondary summaries]
- **Verdict:** Accurate
- **Detail:** The 2005 inaugural conference and theme "Sociality" are confirmed via WebSearch: the EPIC conference website shows "EPIC2005 Redmond | Sociality" and the conference was held in Redmond in 2005. The theme is confirmed.
- **Cross-reference:** WebSearch and EPIC's own conference listing page confirm Sociality as the 2005 theme.

### Claim 35 — EPIC 2005 sponsored by Intel, Microsoft, and NAPA
- **Text:** "it was sponsored by Intel, Microsoft, and the National Association for the Practice of Anthropology"
- **Cited source:** EPIC People "What Is Our Project?" (403) and Matt Artz (500)
- **Confidence tag:** [reported]
- **Verdict:** Accurate (with NAPA precision note)
- **Detail:** Intel and Microsoft as organisers/sponsors are confirmed via WebSearch: "The first-ever Ethnographic Praxis in Industry Conference (EPIC), organized by ethnographers at Intel and Microsoft." NAPA (National Association for the Practice of Anthropology) is mentioned in connection with the proceedings (NAPA appears in search results as co-publisher of the proceedings), but its specific role as "sponsor" vs. "co-organiser" vs. "co-publisher" is not fully confirmed. The document uses [reported] which is appropriate.
- **Cross-reference:** WebSearch: "The National Association for the Practice of Anthropology (NAPA) is pleased..." appears in a document connected to EPIC proceedings. Intel and Microsoft are confirmed as organizers.

### Claim 36 — Marietta Baba keynote at EPIC 2005: "To the End of Theory-Practice 'Apartheid'"
- **Text:** "Marietta Baba's keynote at EPIC 2005, 'To the End of Theory-Practice "Apartheid"', made the case for anthropology engaging contemporary business directly"
- **Cited source:** EPIC 2005 proceedings PDF (403)
- **Confidence tag:** [verified — proceedings PDF exists on EPIC's site]
- **Verdict:** Accurate
- **Detail:** The [verified] tag is slightly overstated given the PDF returned 403 in this review. However, the Baba keynote at EPIC 2005 is widely cited in the corporate-ethnography literature. The title and speaker are confirmed via WebSearch (the EPIC 2005 proceedings PDF link appearing in search results with "Ken Anderson Tracey Lovejoy Organizers" visible confirms this is the correct proceedings). The claim is accurate; the [verified] tag should ideally be [reported] given access failure.
- **Cross-reference:** The Baba keynote is frequently cited in corporate-ethnography review literature with this title.

### Claim 37 — BABOK §10.31 quote: observation "not suitable for evaluating knowledge-based activities since these are not directly observable"
- **Text:** "observation is 'not suitable for evaluating knowledge-based activities since these are not directly observable' (Business Analyst document, citing BABOK v3 §10.31) [verified]"
- **Cited source:** Cross-referenced from BA document; BABOK v3 §10.31
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** This claim is verified in the Business Analyst document (primary verification) and confirmed in the Phase 2 consistency check. The cross-reference is appropriate. Not re-fetched in this review.
- **Cross-reference:** Consistency-check document confirms the quote is verified in both the BA doc and the ethnographer doc, with the ethnographer doc citing cross-reference.

### Claim 38 — NN/g Hawthorne effect: "all user research" suffers from observer bias
- **Text:** "acknowledges that 'all user research' suffers from observer bias to some degree and that mitigation through duration and rapport is partial rather than complete"
- **Cited source:** NN/g, Azarova 2023
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed: the NN/g Azarova 2023 article addresses observer bias across user research broadly. The characterisation of mitigation as partial rather than complete is an accurate summary of the article's nuanced treatment of the Hawthorne effect.
- **Cross-reference:** N/A

### Claim 39 — Suchman 2007 paper: reduced anthropology to "a novel form of market research"
- **Text:** "Suchman's later writing argues that this dynamic shifts anthropology from a critical discipline into a brand of market research"
- **Cited source:** Suchman "Anthropology as Brand," 2007 — Lancaster PDF
- **Confidence tag:** [reported — full-text PDF was not extractable; the abstract-level argument is consistently described in the secondary literature on corporate anthropology]
- **Verdict:** Accurate
- **Detail:** PDF exists on Lancaster's server but is FlateDecode compressed and not text-extractable. The document correctly tags this as [reported] and characterises the paper's thesis conservatively. The description of Suchman's argument is consistent with her broader published position. No discrepancy detected.
- **Cross-reference:** N/A — primary not accessible; secondary literature consistently describes this as Suchman's argument.

### Claim 40 — The document describes UXmatters: "Speaking of similar offerings in the abstract did *not* elicit sufficiently detailed responses from participants"
- **Text:** "the author also notes that 'Speaking of similar offerings in the abstract did *not* elicit sufficiently detailed responses from participants' — concrete personal experiences worked better"
- **Cited source:** Hawley, UXmatters 2009
- **Confidence tag:** [verified — quoted]
- **Verdict:** Minor Issue
- **Detail:** The UXmatters article says "asking participants to relate a personal experience in a given context helped uncover consequences and values that were difficult for them to articulate otherwise." The document's phrasing ("Speaking of similar offerings in the abstract did *not* elicit sufficiently detailed responses") is an accurate characterisation of the article's finding (concrete helped; abstract did not), but the specific quoted phrase "Speaking of similar offerings in the abstract did not elicit sufficiently detailed responses" does not appear verbatim in the article. It is a paraphrase in quotation marks. The substance is correct; the formatting as a verbatim quote is not.
- **Cross-reference:** UXmatters article fetched and confirmed.

### Claim 41 — Veludo de Oliveira et al. (2006) published in *The Qualitative Report* 11(4)
- **Text:** "Veludo de Oliveira et al. 2006 paper in *The Qualitative Report* — 'Discussing laddering application by the means-end chain theory'"
- **Cited source:** ResearchGate record (403 in this review)
- **Confidence tag:** [verified — paper exists; full PDF text not extractable]
- **Verdict:** Accurate
- **Detail:** The bibliographic record (*The Qualitative Report* 11(4), 2006) is consistently confirmed across multiple aggregators (Semantic Scholar, citation traces in Sorakunnas & Konu 2023). The [verified] tag for the bibliographic record is appropriate; the contents are [reported] as stated.
- **Cross-reference:** N/A

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | NN/g quote: "overcomes this by having users discuss activities *while performing them*" [verified] | Major | Paraphrase presented as verbatim direct quote with incorrect [verified] tag. Actual article text: "users can easily talk about what they are doing and why *when* they are doing it." | Does not change the conclusion (the meaning is equivalent), but violates the quote-verification standard and CLAUDE.md's Known Failure Modes. Requires correction. |
| 2 | IxDF cited as one of three sources confirming "four-principle structure" | Minor | IxDF page does not present the four principles (Context, Partnership, Interpretation, Focus); it presents five different system-design principles. | Does not change the conclusion — the four principles are confirmed by NN/g. The "three independent sources" claim is overstated; should be two. |
| 3 | Wikipedia cited in the Grunert & Grunert citation chain | Minor | Wikipedia "Ladder interview" does not mention Grunert & Grunert 1995 or the hard/soft distinction. Sorakunnas & Konu 2023 is the correct confirmatory source. | No impact on conclusions — the claim is correct and verified by the Sorakunnas & Konu paper. Citation chain needs cleanup. |
| 4 | Soft laddering preferred "when the respondent's cognitive structures are very weak or very elaborate" | Minor | The specific dual-condition framing ("very weak or very elaborate") is not confirmed in any fully accessible source. Broader laddering literature confirms soft laddering suits "weak or complicated" cognitive structures; the "elaborate" variant is plausible but not verified verbatim. | Minor — the general direction is correct. Slightly over-specific; [reported] tag is appropriate. |
| 5 | Suchman "beginning in the 1970s" and "co-founder by 1989" | Minor | Wikipedia does not confirm a 1970s start date (1979 is confirmed via web search; it is technically the 1970s) and does not use "co-founder" — Wikipedia says "manager." The 1989 date for the group is unconfirmed. The [verified] tag on biographical record is overstated for these sub-claims. | No impact on narrative — the Suchman section's conclusions are accurate; only the precision of biographical details is affected. |
| 6 | Chin quote: "Most customers cannot recall purchase details" as direct quote | Minor | The article says "most customers can't remember how they bought your thing" — the document's version is a paraphrase in quotation marks. | No impact on conclusions — substance is identical. Formatting issue. |
| 7 | UXmatters: "Speaking of similar offerings in the abstract did not elicit sufficiently detailed responses" as direct quote | Minor | The exact phrase does not appear in the UXmatters article; it is a paraphrase of the article's finding in quotation marks. | No impact on conclusions — substance is correct. Formatting issue. |

---

## Patterns

- **Quote handling:** The document has three paraphrase-as-quote instances (Claim 1 being the only major one, Claims 21 and 40 being minor). The pattern is paraphrasing at the sentence level and then presenting the result in quotation marks. This is the document's systematic weakness. The Known Failure Mode pattern from CLAUDE.md applies: quoted text should be verbatim or explicitly marked [paraphrased].
- **Confidence tags overall:** Well-applied throughout the document. The [reported] tag is used consistently for paywalled or aggregator-mediated content. The [verified] tag is applied conservatively to claims confirmed against accessible sources. The one misapplied [verified] tag (Claim 1) is consequential. The Marietta Baba keynote [verified] tag (Claim 36) is slightly overstated given the PDF was inaccessible, but low-severity.
- **Caveats from sources:** The document consistently preserves caveats — Reynolds & Gutman's "not been replicated" self-critique, the Veludo de Oliveira methodological critique, the Strategyn vendor classification, the Suchman inaccessibility flags. This is a strength.
- **Numerical accuracy:** All specific numbers verified (opportunity formula, patent year, HBR year, interview timing, session duration, Bell career dates). No inverted statistics, no confabulated figures.
- **Citation-chain accuracy:** Two minor citation-chain issues (IxDF for four principles; Wikipedia for Grunert/Grunert). In both cases the correct source exists in the citation chain alongside the incorrect one.

---

## Recommendations

1. **Claim 1 (Major — fix required):** Replace the second quoted clause with the article's actual language. The document should read: "traditional interviews 'rely on the users' ability to recall and explain a process' remotely from the work itself, whereas contextual inquiry overcomes this — in NN/g's formulation, 'users can easily talk about what they are doing and why *when* they are doing it'" — changing "overcomes this by having users discuss activities *while performing them*" [verified] to a correctly-attributed quote or a clearly marked paraphrase.

2. **Claim 3 (Minor — citation fix):** In Guiding Question 1, change "verified across three independent authoritative summaries" to "verified across two confirmed independent authoritative summaries (NN/g, ScienceDirect)." Retain the IxDF citation but limit it to the master-apprentice framing and in-context-observation claims, where IxDF does confirm the document's statements.

3. **Claim 9 (Minor — citation fix):** Remove Wikipedia "Ladder interview" from the citation chain for the Grunert & Grunert hard/soft distinction claim. Retain Sorakunnas & Konu 2023 as the sole citation.

4. **Claim 27 (Minor — tag correction):** Tag "beginning in the 1970s" and "co-founder by 1989" as [reported] rather than [verified]. Cite the web search finding (1979 confirmed via Women of IxD and MIT Technology Review) for the start year. Drop "co-founder" in favour of "manager" (which Wikipedia confirms) or source the co-founder claim to a verifiable secondary source.

5. **Claims 21, 40 (Minor — formatting):** Remove quotation marks from the Chin and UXmatters paraphrases, or verify the exact phrasing against the source and use verbatim text. If paraphrasing, use the [paraphrased] tag per CLAUDE.md methodology.

6. **Klement book (source review item, not a fact error):** Access the free Klement PDF from the author's site (https://www.alanklement.com) and verify or upgrade the Commoncog-mediated claims to direct Klement citations where the free PDF text supports them.
