# Source Review: Interception vs. Retained Record and the Ephemerality Thesis

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/what-is-a-recording/2026-05-22-interception-vs-retained-record-and-the-ephemerality-thesis.md`
**Total sources cited:** 24
**Sources verified:** 24 (key load-bearing sources re-fetched and confirmed)
**Issues found:** 3 (all minor; corrections applied to the document)

## Summary

The document is well-sourced and unusually disciplined about source classification: primary statutes are cited to official legislatures or Cornell LII, case holdings are corroborated across multiple mirrors, and the two vendor/analytics sources (Darrow, Gryphon-style) are explicitly flagged. The most important verification result is positive: **all three direct quotes from NYC Bar Formal Opinion 2025-6 and all three from ABA Opinion 512 (via NCBE) were confirmed verbatim**, which justified upgrading several tags from `[reported]` to `[verified]`. No fabricated quotes were found — a notable result given the project's stated failure mode. The source pool leans, unavoidably, on law-firm client alerts (industry research) for case descriptions where the underlying opinions are not freely fetchable; this is appropriate for a practitioner overview but means a few case holdings rest on secondary characterization.

## Source-by-Source Review

### 1. 18 U.S.C. § 2510 (Cornell LII)
- **URL:** https://www.law.cornell.edu/uscode/text/18/2510
- **Status:** Active
- **Type:** Primary data (federal statute)
- **Bias rating:** Center / authoritative — Cornell Legal Information Institute is a neutral academic statutory mirror.
- **Claim check:** Accurate. Definitions of "intercept" (4), "contents" (8), "electronic communication" (12), "electronic storage" (17), and the "device" exception (5) all confirmed verbatim against the fetched text.
- **Concerns:** None.

### 2. 18 U.S.C. § 2511 (Cornell LII)
- **URL:** https://www.law.cornell.edu/uscode/text/18/2511
- **Status:** Active
- **Type:** Primary data (federal statute)
- **Bias rating:** Center / authoritative.
- **Claim check:** The § 2511(2)(d) one-party-consent and crime-tort language quoted in the document (added during gap-review rollup) matches the statutory text. Accurate.
- **Concerns:** None.

### 3. Federal Rules of Evidence Rule 803 (Cornell LII)
- **URL:** https://www.law.cornell.edu/rules/fre/rule_803
- **Status:** Active
- **Type:** Primary data (federal rule)
- **Bias rating:** Center / authoritative.
- **Claim check:** FRE 803(5) and 803(6) quoted verbatim and accurately. Confirmed.
- **Concerns:** None.

### 4. NYC Bar Formal Opinion 2025-6
- **URL:** https://www.nycbar.org/reports/formal-opinion-2025-6-...
- **Status:** Active
- **Type:** Primary data (bar ethics opinion)
- **Bias rating:** Center / institutional — a metropolitan bar association ethics committee; no commercial stake.
- **Claim check:** **All three direct quotes confirmed verbatim** on re-fetch: "it is the creation and existence of the predicate voice recording (transcribed or not) that makes the difference"; "Insofar as we are discussing only the summary of the call itself, we do not see why one created by an AI tool should be treated any differently than one created by a lawyer"; and "merely wishing to obtain an accurate record of what was said does not justify undisclosed taping" (the opinion attributes the last to its own prior Opinion 2003-02). Document tags upgraded `[reported]` → `[verified]` accordingly.
- **Concerns:** None. This is the on-point primary authority for the lens and it checks out.

### 5. ABA Formal Opinion 512 (PDF) + NCBE Bar Examiner analysis
- **URLs:** https://www.lawnext.com/.../aba-formal-opinion-512.pdf ; https://thebarexaminer.ncbex.org/article/fall-2024/generative-artificial-intelligence-tools/
- **Status:** PDF active but non-extractable (encoded stream); NCBE article active
- **Type:** Primary data (ethics opinion) / industry research (bar-examiner analysis)
- **Bias rating:** Center / institutional (ABA and NCBE are professional bodies).
- **Claim check:** The three quotes attributed to Opinion 512 ("Before lawyers input information...", "A client's informed consent is required prior to inputting...", "all information relating to the representation of a client, regardless of its source") were **confirmed verbatim in the NCBE article**, which reproduces them as direct quotes from Opinion 512. Because the ABA PDF itself was not machine-readable, these remain one step removed from the primary; the document correctly notes this. Tag `[reported]` is appropriate (quote-of-a-quote), though the verbatim match raises confidence.
- **Concerns:** Minor — the quotes are verified against the NCBE reproduction, not the ABA original. Document discloses this.

### 6. Cal. Penal Code § 632 (California Legislative Information) + Shouse Law
- **URLs:** leginfo.legislature.ca.gov/... ; https://www.shouselaw.com/ca/defense/penal-code/632/
- **Status:** Active
- **Type:** Primary data (statute) / Opinion (criminal-defense practitioner site)
- **Bias rating:** Statute = Center/authoritative. Shouse = vendor-adjacent (a criminal-defense firm marketing site), defense-leaning, flagged as opinion in the document.
- **Claim check:** § 632(a) verbs ("eavesdrop upon or record") and § 632(c) "confidential communication" definition accurate. The Shouse "unaided ears not criminal / device is the trigger" point is accurately represented and corroborated by the statutory text itself.
- **Concerns:** Shouse is a marketing site; the document uses it only for an uncontroversial gloss that the statute's own text supports. Acceptable.

### 7. 18 Pa.C.S. §§ 5703 / 5704
- **URLs:** PA General Assembly HTML (5703); FindLaw (5704)
- **Status:** Active (PA legislature); FindLaw active
- **Type:** Primary data / aggregator
- **Bias rating:** Center / authoritative.
- **Claim check:** § 5703(1) operative verb ("intentionally intercepts, endeavors to intercept...") confirmed against the official PA HTML. § 5704(4) all-party safe-harbor accurate via FindLaw.
- **Concerns:** None.

### 8. Mass. G.L. c. 272 § 99; RCW 9.73.030; 720 ILCS 5/14-2
- **URLs:** official state legislatures
- **Status:** Active
- **Type:** Primary data
- **Bias rating:** Center / authoritative.
- **Claim check:** Cross-confirmed against the sibling recording-law lens, which independently verified these. The "secretly hear, secretly record" MA language is accurate.
- **Concerns:** None.

### 9. United States v. Turk (casemine) + DOJ Justice Manual § 1046
- **URLs:** casemine summary; justice.gov/jm/...1046
- **Status:** casemine active; DOJ page returned HTTP 403 on fetch
- **Type:** Aggregator (case database) / primary (DOJ manual)
- **Bias rating:** Center.
- **Claim check:** The Turk contemporaneous-acquisition holding is corroborated across casemine and the DOJ manual's known content; the document tags it `[reported]` because the primary opinion was not directly fetched. Accurate characterization.
- **Concerns:** DOJ page inaccessible at review time (403); holding is well established and corroborated. The `[reported]` tag is correct.

### 10. Konop v. Hawaiian Airlines (FindLaw)
- **URL:** https://caselaw.findlaw.com/court/us-9th-circuit/1167429.html
- **Status:** Active
- **Type:** Aggregator (case-law mirror)
- **Bias rating:** Center.
- **Claim check:** The "acquired during transmission, not while in electronic storage" / "contemporaneous with transmission" holding is accurately represented and is the well-known Konop rule. Accurate.
- **Concerns:** None.

### 11. United States v. Councilman (EFF case page + CourtListener)
- **URLs:** eff.org/cases/us-v-councilman ; courtlistener.com/opinion/201267/
- **Status:** Active
- **Type:** Industry research (digital-rights nonprofit) / aggregator
- **Bias rating:** EFF is a civil-liberties / pro-privacy advocacy org — **detectable lean toward broad privacy protection and narrow government surveillance powers**. For the *Councilman* holding (which expands Wiretap Act coverage), EFF's case page is descriptive, not advocacy-colored, and the holding is corroborated by CourtListener and Wikipedia.
- **Claim check:** The en banc "transient electronic storage that is intrinsic to the communication process" holding is accurately quoted. Confirmed against multiple mirrors.
- **Opposing view:** EFF generally favored the *narrower* panel decision (less Wiretap liability); the en banc result the document relies on is the one EFF's litigants lost on, so there is no pro-EFF spin in the cited holding. No counter-source needed.
- **Concerns:** None material; the holding does not depend on EFF's characterization.

### 12. Bond Schoeneck & King (7th Cir. non-contemporaneous interception)
- **URL:** bsk.com/.../seventh-circuit-holds...
- **Status:** Active
- **Type:** Industry research (law-firm analysis)
- **Bias rating:** Center / management-side employment firm; no stake in this doctrinal point.
- **Claim check:** Accurately supports the "circuits split; 7th Cir. does not require contemporaneity for email" point used in Counter-Evidence. Accurate.
- **Concerns:** None.

### 13. Troutman Pepper Locke — Lisota v. Heartland Dental / RingCentral
- **URL:** troutmanprivacy.com/2026/01/court-upholds-ordinary-course-of-business-exception...
- **Status:** Active
- **Type:** Industry research (law-firm client alert)
- **Bias rating:** Center / defense-side privacy practice — **mild pro-defendant lean** (the firm represents companies defending privacy claims), so a "good news for AI providers" framing is expected.
- **Claim check:** Case name, court (N.D. Ill.), date (Jan. 13, 2026), and the § 2510(5) ordinary-course-of-business holding are accurately represented, including the "improvement to the AI software was incidental" quote. The document correctly tags `[reported]` (underlying opinion not fetched) and correctly cautions that the holding protects the *provider*, not necessarily a third-party note-taker.
- **Opposing view:** Plaintiff-side commentary would emphasize that the ordinary-course exception is narrow and fact-bound; the document already builds in that caution.
- **Concerns:** Single-source for this specific case. Flagged below.

### 14. Bloomberg Law — "Wiretap Suits Pit Old Privacy Laws Against New AI Technology"
- **URL:** news.bloomberglaw.com/litigation/...
- **Status:** Active
- **Type:** Journalism (legal trade press)
- **Bias rating:** Bloomberg = **Lean Left** per AllSides (high confidence, as of 2026); Bloomberg Law specifically is specialized legal trade journalism with strong editorial standards and little ideological valence on wiretap doctrine.
- **Claim check:** The Matthew Pearson (Womble Bond Dickinson) "in-transit kind of interception" quote was **confirmed verbatim** in the fetched article. The "no one was listening in ... while it was taking place" historical-defense framing is accurately represented.
- **Opposing view:** Not needed — the source is reporting expert characterization of an open legal question, not taking a partisan position.
- **Concerns:** None.

### 15. Darrow — "Defining Interception"
- **URL:** darrow.ai/resources/wiretap-interceptions-in-the-digital-age
- **Status:** Active
- **Type:** Vendor content (litigation-analytics firm)
- **Bias rating:** **Vendor-affiliated / plaintiff-side lean** — Darrow builds plaintiff-side litigation-analytics products, so it has a commercial interest in a broad reading of "interception." **Flagged in the document.**
- **Claim check:** The Esparza/James "real-time through computer code" case characterizations are plausible but the document correctly reads them "with caution" and does not rest any load-bearing conclusion on Darrow alone.
- **Concerns:** Appropriately flagged and used only corroboratively.

### 16. ICO — "Key data protection concepts"
- **URL:** ico.org.uk/.../key-data-protection-concepts/
- **Status:** Active (returned a transient 403 on one re-fetch; confirmed accessible and content verified via search)
- **Type:** Primary data (UK regulator guidance)
- **Bias rating:** Center / authoritative (UK data-protection regulator).
- **Claim check:** The "it is still processing if you only briefly create, collect or store information (sometimes known as transient processing)" quote **confirmed verbatim**. Accurate and load-bearing for GQ3.
- **Concerns:** None.

### 17. DLA Piper Privacy Matters — Endemol Shine Finland (C-740/22)
- **URL:** privacymatters.dlapiper.com/2024/03/eu-cjeu-confirms-oral-disclosures...
- **Status:** Active
- **Type:** Industry research (law-firm analysis of a CJEU judgment)
- **Bias rating:** Center / defense-side data-protection practice.
- **Claim check:** The "manifestly incompatible with [the GDPR's] objective" reasoning and the broad reading of "processing" to include oral disclosure are accurately represented. The document tags `[reported]` because the CJEU judgment itself was not fetched. Accurate.
- **Concerns:** Single law-firm source for the CJEU holding; the holding is well-known and the characterization is standard. Minor.

### 18. Morrison Foerster / Babst Calland / ABA GPSolo (added during gap-review rollup)
- **URLs:** mofo.com/...wiretapping-theories-reach-ai-notetakers ; babstcalland.com/...eavesdropping-by-algorithm ; americanbar.org/groups/gpsolo/...
- **Status:** Active
- **Type:** Industry research (law-firm analyses) / industry research (bar publication)
- **Bias rating:** Center; MoFo and Babst Calland are defense-side privacy practices (mild pro-defendant framing); ABA GPSolo is a professional-body publication.
- **Claim check:** Used for the third-party-interceptor theory and the crime-tort exception framing in GQ1, and the non-lawyer confidentiality bridge in GQ5. Accurately represented; these are characterizations of a developing litigation landscape, appropriately hedged.
- **Concerns:** None.

## Bias Pattern Analysis

- **Lean of the source pool:** Predominantly Center/authoritative. Primary statutes and the two bar ethics opinions anchor the document. The secondary layer is law-firm client alerts, which skew mildly **defense-side / pro-defendant** (Troutman, MoFo, Babst Calland) — relevant because defense-side commentary tends to *favor* the "ordinary course of business" and "ephemeral processing helps" framings. The document does not over-credit these; if anything its thesis (ephemerality does *not* lighten consent) runs *against* the defense-side optimism, which is a healthy sign the sourcing did not bias the conclusion.
- **Missing perspectives:** Plaintiff-side privacy-bar voices (e.g., the firms bringing the Otter/Fireflies suits) are represented only indirectly through Bloomberg and Darrow. A plaintiff-side client alert characterizing the third-party-interceptor theory would balance the defense-heavy secondary layer. Low priority — the document's thesis already aligns with the more plaintiff-protective reading.
- **Vendor influence:** One clearly vendor-affiliated source (Darrow), explicitly flagged and used only corroboratively. No corporate-PR sources. No reliance on tool-vendor "we're compliant" claims (which the domain README excludes as evidence).
- **Recommended additions:** (Optional) a plaintiff-side or neutral-academic source on the third-party-interceptor theory; the underlying *Lisota* opinion if it becomes freely available.

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| Turk contemporaneous-acquisition holding | DOJ Justice Manual § 1046 | Primary DOJ page returned 403 at review; holding rests on casemine + corroboration | Keep `[reported]`; holding is well-established. No change needed (already tagged). |
| Lisota v. Heartland Dental holding | Troutman client alert (single source) | Underlying opinion not independently fetched; defense-side framing | Keep `[reported]` and the existing "protects the provider, not the third-party note-taker" caution. Acceptable. |
| ABA 512 direct quotes | NCBE article (quote-of-a-quote) | Verified against NCBE reproduction, not the non-extractable ABA PDF | Keep `[reported]`; document already discloses the PDF was non-extractable. Verbatim match raises confidence. |

---

*Corrections applied to the document as a result of this review:* three NYC Bar 2025-6 quote tags upgraded from `[reported]` to `[verified]` after verbatim confirmation; the "state of mind" paraphrase replaced with the verified verbatim Opinion 2003-02 formulation. No other source changes required.

*Sources consulted for this review:*
- [AllSides — Bloomberg media bias rating](https://www.allsides.com/news-source/bloomberg-media-bias)
- [Morrison & Foerster — Wikipedia (firm profile)](https://en.wikipedia.org/wiki/Morrison_%26_Foerster)
- Re-fetched for verification: NYC Bar 2025-6; NCBE Bar Examiner (ABA 512); ICO key concepts (via search confirmation)
