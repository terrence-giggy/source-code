# Tradecraft: OSINT & Pre-Engagement Dossier: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed. 15 corrections applied in Phase 3.5. Significant unaddressed gaps documented.

---

## Key Findings

### 1. What is the OSINT discipline — its sources, methods, and tradecraft?

OSINT has a documented US government lineage running from the Foreign Broadcast Monitoring Service (1941) through DCID 2/12 (1 March 1994) — the first formal community-wide OSINT policy — to the DNI Open Source Center (8 November 2005), the Open Source Enterprise (1 October 2015), and the IC OSINT Strategy 2024–2026, which newly designates the D/CIA as OSINT Functional Manager for the Intelligence Community. This lineage is primary-source verified.

Two peer-reviewed pieces — Miller (2018) and Hatfield (2023), both in *International Journal of Intelligence and CounterIntelligence* — directly contest whether "open source intelligence" is a coherent concept at all, arguing that the category conflates collection (information that happens to be public) with discipline (the tradecraft of processing it). The 2024–2026 IC OSINT Strategy's CSIS reception — framed as "an essential, basic step" for institutional recognition — implicitly concedes the critique: the IC has not treated OSINT as a first-class discipline for most of its history.

The modern civilian institution is Bellingcat (founded July 2014). Its published five-element verification framework (Originality, Who, Where, When, Why) from the *Beginner's Guide to Social Media Verification* (1 November 2021) constitutes the de facto open methodology for non-IC practitioners. Bellingcat's editorial standards are unusually explicit: anonymous-source content functions only as an intelligence lead, must be validated by independently reproducible methods, and corrections are handled at the bottom of corrected articles. The three-phase framing (identify, verify, amplify) is attributed to Higgins in interviews and organisational materials, not to the *Beginner's Guide* itself.

**Confidence:** High on institutional lineage (DCID 2/12 primary-verified, OSC/OSE dates confirmed, IC OSINT Strategy verified via ODNI press release and CSIS). High on Bellingcat framework (verified at source). The Miller/Hatfield conceptual-discipline critique is reported, not verified — both pieces are paywalled.

**Source document:** `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md`, §1.

---

### 2. What does professional pre-meeting research look like?

No single "pre-engagement dossier" template exists equivalent to IC product formats. The research document identifies four distinguishable forms in published practice:

- **Form A — IC analyst dossier:** Assumes resourcing the consultant does not have. Not a viable template.
- **Form B — Investigative-journalism / Bellingcat-style investigation:** The most fully replicable published OSINT artifacts. Evidence-traced, source-cited, arguing specific claims. The closest shape to what a consultant produces.
- **Form C — Corporate enhanced due diligence:** Kroll-style "Enhanced Public Record Review" plus "Reputational Review." Anchored by FATF Recommendation 10 (Customer Due Diligence / EDD), which requires identification and verification of the customer and beneficial owner, understanding of business purpose, and ongoing monitoring.
- **Form D — Executive-protection threat assessment:** Structurally distinct from the consultant's dossier; useful as a reference frame but not a template.

The practitioner's minimum-viable artifact — drawn from Forms B and C — contains: (i) corporate-record identification of the legal entity, beneficial ownership, and key officers; (ii) verified public statements and named-individual track record (per Bellingcat Source/Originality elements); (iii) a documented evidence trail with citations (per Bellingcat's independent-replicability standard); and (iv) explicit acknowledgement of unverified or contested claims (per Bellingcat's confidence framework).

**Gap acknowledged in review:** The gap review (Priority 3) correctly identifies that the document lists components without synthesising them into a concrete step-by-step practitioner protocol. The synthesis phase is the appropriate place to close this; the minimum-viable artifact list above is the closest approximation the underlying research supports, but it is not yet a workflow.

**Confidence:** Moderate. The four-form typology is the document's own synthesis, not a finding drawn from a single source. The FATF Rec. 10 framing for Form C is primary-verified at the abstract level (PDF was 403-gated; substance confirmed via FinancialCrime.lu regulatory commentary). Kroll's methodology is vendor content.

**Source document:** `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md`, §2.

---

### 3. Which OSINT tools and workflows are accessible to non-IC practitioners in 2026?

The toolchain has a sharply defined cost step:

**Free tier:** OSINT Framework (22-category web directory), Bellingcat Online Investigation Toolkit (GitBook, 12+ categories, staff-verified), Have I Been Pwned (breach lookup), SpiderFoot (Python OSINT framework), Maltego Community Edition (€0/year, 200 monthly credits).

**Paid professional tier (2026 US pricing):**
- Maltego Entry: €3,000/year, 10,000 monthly credits, includes Hunchly
- Maltego Professional: €7,500/year (EU) / $6,600 (USD webshop) — discrepancy flagged as [contested] between vendor pricing pages
- Hunchly standalone: $169/year (post-Maltego-acquisition pricing, May 2026)
- LinkedIn Sales Navigator Core: $1,079.88/year (annual billing)
- LinkedIn Sales Navigator Advanced: $1,799.88/year
- Crunchbase Pro: $588/year

A sustained professional workflow (Maltego Professional + LinkedIn Sales Navigator Core + Crunchbase Pro) totals approximately $8,270/year at 2026 US pricing. The free/community tier covers the substantial majority of qualifying-call diligence [unverified — author estimate]. The paid tier buys time savings, evidence capture, audit trails, and licensed premium data — the difference between an artisan and an institutional workflow, not between an amateur and a professional.

**Verified gap in toolchain coverage:** The document and reviews both identify corporate-filings databases (SEC EDGAR, Companies House, Dun & Bradstreet) as absent from the §3 toolchain section, despite being the authoritative primary layer for beneficial ownership, key-officer identity, and corporate structure. These are free public resources and arguably more important than Crunchbase Pro for the consultant's pre-engagement work. This is an unresolved gap that the synthesis flags as requiring completion before this lens's toolchain picture is accurate.

**Confidence:** High on specific pricing figures (vendor-primary verified for Maltego, LinkedIn Sales Navigator). Moderate on tool descriptions (some rely on third-party summaries). Low on the free-tier coverage claim (explicitly unverified author estimate).

**Source document:** `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md`, §3.

---

### 4. What's the legal and ethical line around researching a client before walking in?

The research document identifies three boundary mechanisms. The gap review correctly identifies this as an incomplete framing — at minimum four to five layers apply to any consultant with international scope.

**The three documented mechanisms:**

1. **GLBA Subtitle B pretexting prohibition (federal criminal law, US):** Obtaining a financial-institution customer's non-public personal information via false statements or fraudulent identity assumption is a federal felony — up to five years' imprisonment (ten years aggravated) and fines under 18 U.S.C. § 3571. A separate $10,000-per-violation civil penalty applies to officers and directors of financial institutions under 15 U.S.C. § 6822 — this is a civil institutional penalty, not a criminal fine per individual violation (a correction applied in Phase 3.5 after the fact review identified the conflation). The FTC has used the provision in four enforcement actions since April 2024. Any pre-engagement contact with a target's financial institution under false identity is not "aggressive research" — it is criminalised conduct.

2. **SCIP code of ethics (professional ethics, corporate competitive-intelligence domain):** Requires identity and organisation disclosure prior to all interviews. The identity-disclosure clause effectively prohibits posing as a recruiter, employee, or customer to elicit information, even where those practices do not rise to GLBA-level pretexting. The SCIP primary URL returns 403; the substance is confirmed via the Octopus Intelligence reproduction cross-referenced against the elicitation document.

3. **FATF Recommendation 10 EDD regime (international regulatory, AML/finance-adjacent):** Where the engagement touches regulated activities, FATF Rec. 10 mandates EDD for higher-risk relationships — documented, audited, retrievable process. This defines the institutional ceiling for diligence quality, not the floor.

**The critical unresolved gap — GDPR/CCPA:**

The gap review (Priority 1, Critical) identifies the absence of data privacy law as a material deficiency in the document's legal framing. Under GDPR, assembling a detailed personal dossier on an individual constitutes "processing" of personal data and requires a documented "legitimate interest" justification — binding on any consultant handling data about EU citizens regardless of the consultant's location. Under CCPA, similar constraints apply to California residents. The document's framing that "the discipline is open-source by definition" is legally incomplete for any non-US engagement. This gap was acknowledged in Phase 3.5 Revision Notes but not corrected. The synthesis cannot resolve it without additional research; it is flagged here as a known hole in the legal picture.

**The ethics of acknowledged asymmetry:**

The document's central ethics argument is well-constructed: a competent two-hour OSINT pass gives the consultant material information advantage over the counterparty, who has almost no comparable preparation. The disciplined response is to acknowledge what was learned in advance at the opening of the meeting and invite correction — making the asymmetry a calibration mechanism rather than a quiet advantage. This maps onto the SCIP identity-disclosure clause: the consultant who has done homework but pretends not to have done it is producing exactly the cover-identity asymmetry the ethics code exists to prevent.

**The aggregation problem — unaddressed:**

The gap review (Priority 2, Critical) identifies another material omission: the document's "open-source = defensible" framing does not engage the aggregation critique, which is the most sophisticated counterargument in the current OSINT-ethics literature. Even when each data point is individually public, combining them creates a comprehensive profile that may violate GDPR rights, trigger CCPA access and erasure rights, and in some jurisdictions constitute a form of surveillance. The New America OPIF (Open Source Privacy Impact Framework) names aggregation as a distinct risk category. This too is a known unresolved gap.

**Confidence:** High on GLBA criminal/civil penalty distinction (primary statute confirmed via LII Cornell; FDIC institutional guidance cross-confirmed). High on SCIP clause (secondary source, but consistent across cross-referenced documents). Moderate on FATF EDD (PDF 403-gated; substance confirmed via regulatory commentary). Low on the legal picture overall for non-US engagements — GDPR/CCPA absence is a real hole.

**Source document:** `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md`, §4; Revision Notes corrections 4, 8.

---

### 5. How do you assess the reliability and recency of open-source information?

**Triangulation:** Bellingcat's editorial standards make triangulation operational — anonymous-source content must be validated by independently reproducible methods. The five-element verification framework (Originality, Who, Where, When, Why) is operational triangulation: each element is independently checkable, and a claim stands only when multiple elements corroborate. Toler's video-verification work adds that "creativity still more powerful than algorithms" — the human capacity to reason about plausibility under multiple constraints remains the binding step. This framework transposes from photo/video verification to corporate-bio verification with minimal modification.

**Recency weighting:** Public-facing corporate bios trail reality by months [unverified — author estimate; no primary source found for a specific lag duration]. LinkedIn is the consultant's natural first surface and is a self-curated source by design.

**The LinkedIn-fiction problem (load-bearing 2026 concern):**

LinkedIn's own 2024–2025 transparency data establishes the scale: 80.6 million fake accounts removed at registration in H2 2024 (up from 70.1M in prior six months); 97.1% of fake accounts blocked through automated defences in H1 2025. The academic detection literature is the more disquieting anchor:

- Ayoobi, Shahriar & Mukherjee (2023, 34th ACM Conference on Hypertext and Social Media, arXiv 2307.11864) tested word-embedding methods on 3,600 profiles (1,800 legitimate, 600 fake, 1,200 GPT-generated), achieving ~95% accuracy.
- Gulati, Kumar, Agarwal & Sharma (2025, Springer / arXiv 2507.16860) — authorship corrected in Phase 3.5 from the original document's "Ayoobi et al., 2024" attribution — report that legacy detectors achieving 6–7% False Accept Rate on manually-created fake profiles fail at 42–52% FAR on GPT-generated profiles. GPT-assisted adversarial training restores FAR to 1–7%.

The practical inference: any single-source check on a LinkedIn profile has a non-trivial false-accept rate against AI-generated impostors. The consultant's verification must triangulate against independent corroboration — corporate filings, employer-confirmed bios, verified speaking engagements, peer-reviewed publications, podcast audio.

**Confidence:** High on LinkedIn's own reported figures (Community Report, verified; CNBC cross-confirmed). High on Ayoobi et al. (verified at arXiv abstract). High on FAR figures from Gulati et al. (arXiv preprint open, Springer paywalled). The recency-lag specific estimate remains unverified.

**Source document:** `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md`, §5.

---

## Cross-Cutting Patterns

### Pattern 1: Triangulation is the universal answer

Every major reliability problem in this lens — whether source authentication, LinkedIn fake profiles, or corporate-bio currency — resolves to the same answer: triangulate across independent sources, tag confidence explicitly, and do not trust a single-surface check. This is not a generic recommendation; it is the documented operational standard of the one civilian institution (Bellingcat) whose open-source methodology has been independently confirmed at scale (MH17, Skripal, Navalny). The Bellingcat triangulation principle applies equally to the institutional-lineage question (DCID 2/12 verified at FAS; OSC date confirmed via multiple secondaries) and to the LinkedIn-profile question.

- **Evidence:** §1 (Bellingcat editorial standards), §5 (five-element framework, Toler's video-verification work, LinkedIn-fiction problem)
- **Confidence:** High — multiple independent sources from different research domains converge on the same principle
- **Counter-evidence:** Toler himself notes "there is no silver bullet to verify every video" — triangulation reduces error rate, it does not eliminate it

### Pattern 2: The "open-source" label does more ideological work than it earns

Both the peer-reviewed conceptual critique (Miller, Hatfield) and the aggregation problem in the ethics literature point to the same structural issue: calling something "open source" does not determine its legal permissibility, its epistemic reliability, or its ethical defensibility. OSINT is not a discipline by virtue of its source type — it is a discipline when it applies systematic, documented, reproducible methodology to publicly available information. The consultant who assembles a dossier of individually-public data points has not thereby produced defensible research; they have produced aggregated profiling that may trigger GDPR, CCPA, and proportionality obligations they have not thought about.

- **Evidence:** Miller (2018) and Hatfield (2023) conceptual critique (§1 Counter-Evidence); aggregation problem (gap review, Priority 2); GDPR/CCPA absence (gap review, Priority 1)
- **Confidence:** Moderate — the Miller/Hatfield pieces are paywalled and their arguments are reported, not verified. The aggregation critique is well-established in the gap review's cited sources (New America OPIF) but not in the research document itself.
- **Counter-evidence:** Van Puyvelde & Tabárez Rienzi (2025, Cambridge Core, verified) treats OSINT as a coherent evolution of traditional intelligence practice, not a conceptual confusion. The IC OSINT Strategy 2024–2026 operates as if the category is coherent.

### Pattern 3: The cost step is real but not the capability step

The toolchain analysis reveals a consistent pattern: the free tier (OSINT Framework, Bellingcat Toolkit, Maltego Basic, HIBP, SpiderFoot, public filings) covers the substantial majority of qualifying-call diligence work; the paid tier (~$8,270/year) buys time efficiency, evidence capture, audit trails, and licensed premium data. The gap is not capability (the free tools can reach the same information) but process quality (the paid tier supports institutional-grade audit trails and litigation-defensible evidence capture via Hunchly). A solo consultant taking 4–8 engagements a year is probably paying for workflow, not access.

- **Evidence:** §3 toolchain breakdown; Counter-Evidence §4 (free-tier ceiling); Implication #3
- **Confidence:** Low on the specific coverage claim (unverified author estimate, tagged appropriately). High on the general pattern (consistent with the toolchain pricing and the Hunchly/Maltego acquisition rationale).
- **Counter-evidence:** Corporate-filings databases (SEC EDGAR, Companies House) — free and primary-authoritative — are absent from the §3 toolchain entirely, which means the free-tier description is itself incomplete.

---

## Contested Findings

### Finding 1: "The discipline is open-source by definition; the moment it crosses into elicitation under false pretences it stops being OSINT and becomes a regulated activity"

- **The evidence says:** GLBA § 6823 criminalises pretexting in the financial domain with custodial penalties. SCIP ethics code requires identity disclosure prior to all interviews. The OSINT-discipline boundary is defined by collection method (open, public, no false identity) not by the subject matter.
- **The counter-evidence says:** GDPR and CCPA impose obligations on the processing of personal data regardless of how that data was collected. The aggregation problem means that assembling individually-public data into a comprehensive personal profile may constitute a rights-relevant act even with no pretexting. The legal/ethical boundary is not simply "open source = permissible."
- **Review findings:** Gap review (Priority 1, Critical): GDPR/CCPA absent from §4, creating a false sense of closure for international engagements. Gap review (Priority 2, Critical): aggregation problem not engaged in Counter-Evidence. Both were flagged but not corrected in Phase 3.5.
- **Assessment:** The document's central ethics argument — OSINT is defensible because it is open and public; pretexting is not OSINT and is criminalised — is accurate for the US domestic context and within the scope of the three documented boundary mechanisms. It is materially incomplete for any engagement touching EU citizens (GDPR) or California residents (CCPA), and it does not engage the aggregation critique at all. The synthesis cannot resolve these gaps without additional research; the finding should carry a significant caveat for international engagements.

### Finding 2: Bellingcat as the open methodology for non-IC practitioners

- **The evidence says:** Bellingcat's five-element framework is open, documented, replicable, and has been independently confirmed (MH17/JIT). Its editorial standards are unusually explicit. It is the most rigorous published civilian OSINT methodology available without institutional credentials.
- **The counter-evidence says:** Bellingcat's funding (National Endowment for Democracy plus European NGOs and lotteries) creates an institutional incentive structure that makes its agenda-setting non-neutral. The document flags this; the gap review (Priority level: moderate) notes that the current treatment is "somewhat soft" and does not engage non-Russian critics (The Komisar Scoop, 2025) or resolve the question of whether NED funding continued after Grozev's 2022 denial. Jens Kriese's image-forensics criticism of the MH17 methodology has not been broadly sustained by independent peer reviewers, but it has also not been definitively answered in the sources available.
- **Review findings:** Gap review notes that characterising methodological criticism as only "Russian and pro-Assad sources" is inaccurate — 2025 criticism from The Komisar Scoop and MR Online represents a distinct line of critique. Fact review confirms the JIT confirmation of Bellingcat's MH17 conclusions.
- **Assessment:** Bellingcat's methodology is the best available open civilian OSINT framework, and its MH17 confirmation is genuine. Its institutional non-neutrality is real and should be disclosed to the Legacy Code audience without minimising. The synthesis adopts the research document's framing — the methodology is replicable and the agenda-setting is non-neutral — and adds that the non-Russian criticism is broader than the document acknowledged.

---

## Actionable Takeaways

These are interpretations drawn from the synthesis, addressed to the project's audience: senior developers transitioning into agent-managed consulting work.

1. **Pre-engagement OSINT is a professional baseline, not a competitive edge.** The CSIS framing of the 2024–2026 IC OSINT Strategy as "an essential, basic step" describes the consultant's position exactly: doing this research is necessary and embarrassing to omit; doing it well is the floor, not the ceiling. A senior engineer entering a first consulting meeting without a 2-hour research pass is not being humble — they are being unprepared.

2. **Use the Bellingcat five-element framework as the structure of the pre-engagement dossier.** Originality, Who, Where, When, Why transposes from photo/video verification to corporate-bio verification with minimal modification: Has this claim appeared verbatim before? Who first put it in the public record? Where (jurisdiction, regulatory context)? When (and what has changed)? Why was it put in the public record? This gives the dossier a systematic structure the consultant can defend if asked.

3. **Start with corporate filings, not LinkedIn.** The research document's toolchain section omits SEC EDGAR, Companies House, and equivalent filings databases — a gap flagged in both gap and source reviews. Corporate filings are free, authoritative, and primary for beneficial ownership, corporate structure, and key-officer identity. They are also the layer least likely to be faked. LinkedIn is the easiest pre-engagement surface and the most unreliable; filings are harder to find and more trustworthy. Research the entity before the people.

4. **Acknowledge the research at the opening of the meeting.** The document's ethics argument is correct and underused: the consultant who has done two hours of OSINT and doesn't mention it is producing exactly the cover-identity information asymmetry the SCIP code exists to prevent. "Before we start, I did some reading on [company] and I want to confirm what's current — can I share what I found and invite correction?" is not a liability; it is the disciplined professional move. It also turns the pre-engagement dossier into a calibration mechanism, which is its most valuable use.

5. **The free tier is sufficient for most qualifying calls; the paid tier is for regulated work.** Maltego Professional + LinkedIn Sales Navigator + Crunchbase Pro runs approximately $8,270/year. For a solo consultant on 4–8 engagements a year, this is defensible if one of those engagements is AML-adjacent, M&A-adjacent, or potentially in litigation discovery. For typical software-engineering consulting discovery calls, the free tier (OSINT Framework, Bellingcat Toolkit, Maltego Basic, HIBP, SpiderFoot, SEC EDGAR/Companies House, LinkedIn standard free tier) is sufficient. The key purchase decision is Hunchly-grade evidence capture — now included in Maltego Entry at €3,000/year — which matters only when the dossier might end up in a dispute.

6. **Any engagement touching EU citizens or California residents requires additional legal homework this lens has not done.** The GDPR/CCPA gap identified in the gap review is real. Before assembling a detailed personal profile on an individual counterparty in an EU or California context, the consultant should understand what "legitimate interest" processing requires under GDPR and what notice and consent obligations exist. This synthesis cannot provide that; the research was not done.

---

## Evidence Quality Assessment

**Strongest evidence areas:**
- DCID 2/12 institutional lineage (primary source verified at FAS)
- Bellingcat verification framework (verified at source, case studies independently confirmed by JIT)
- GLBA § 6823 criminal/civil penalty structure (primary statute verified via LII Cornell; civil/criminal distinction confirmed by FDIC FIL-39-2001)
- LinkedIn fake-account scale (Community Report primary, CNBC cross-confirmed)
- Gulati et al. FAR figures on GPT-generated LinkedIn profiles (arXiv open preprint)
- Maltego and LinkedIn Sales Navigator pricing (vendor-primary verified)

**Weakest evidence areas:**
- GDPR/CCPA as boundary mechanisms — not in the research document at all
- Aggregation problem — not engaged in the research document
- Corporate-filings databases (SEC EDGAR, Companies House) — absent from toolchain
- "Free tier covers the substantial majority of qualifying-call work" — author estimate, explicitly unverified
- Recency lag on corporate bios — no primary source found; claim reduced to "months" and tagged [unverified]
- Miller (2018) and Hatfield (2023) conceptual critique — paywalled; reported but not verified
- IC OSINT Strategy 2024–2026 primary PDF — 403-gated; substance reconstructed from press release and CSIS analysis

**What we don't know:**
- What GDPR/CCPA requires of a consultant assembling a personal dossier on an EU or California counterparty
- Whether the aggregation of individually-public data points creates rights-relevant obligations under current privacy law
- The actual recency lag on LinkedIn profiles and corporate bios (no primary study found)
- Whether Bellingcat's NED funding continued post-Grozev's 2022 denial (NED granted-awards search was not retrieved)
- What a minimum-viable practitioner workflow looks like as a step-by-step protocol (the research described components; the synthesis has attempted to partially fill this but the full protocol remains undone)

---

## Sources of Uncertainty

**Structural uncertainty — the GDPR/CCPA gap:** The document's legal framing is US-domestic. Any conclusion about "what's permissible" in pre-engagement research should be treated as incomplete for international engagements until GDPR/CCPA is researched. This is not a minor edge case — any Legacy Code reader with European clients is operating in GDPR territory.

**Methodological uncertainty — aggregation:** The research document's implicit assumption that "individually-public data points = defensible research" has not been tested against the aggregation critique. The assumption may hold; it may not. The literature cited in the gap review (New America OPIF) suggests it does not hold cleanly. Until that research is done, the ethics framing in this lens is optimistic.

**Source-access uncertainty:** Three primary sources were 403-gated — the IC OSINT Strategy PDF, the SCIP code primary URL, and the FATF Recommendations PDF. All three were reconstructed from authoritative secondaries (FAS, Octopus Intelligence, FinancialCrime.lu) and the reconstructions cross-check internally, but direct primary verification was not possible.

**Vendor-content uncertainty:** Significant portions of the toolchain section (§3) rest on vendor-published pricing pages. These are the most authoritative source for pricing but carry vendor interest in presenting capability attractively. The Maltego EUR vs USD pricing discrepancy ($6,600 vs €7,500, approximately $8,100 at current rates) remains contested; the synthesis uses the USD webshop figure for a US audience but the discrepancy is unresolved.

**Single-document uncertainty:** This lens contains one research document. The synthesis is therefore limited to synthesising the findings, corrections, and gaps of that document — there is no cross-document triangulation within the lens. Every conclusion here rests on a single research pass, even though that pass was extensively reviewed and corrected. The domain synthesis phase, which pulls across all four tradecraft lenses, is the earliest point at which this lens's conclusions can be triangulated against independent research.

---

## Connections to Other Lenses and Domains (for Cross-Domain Synthesis)

- **Tradecraft / Elicitation:** The pre-engagement dossier feeds directly into the elicitation workflow. The OSINT document's Implication #6 — acknowledge what you learned in advance and invite correction — is a specific elicitation technique (confirmation/correction as an opening move). The SCIP identity-disclosure clause appears in both documents consistently.
- **Tradecraft / HUMINT & Source Handling:** The ethics of cover-identity research appears in both lenses. The OSINT document's hard line — pretexting is criminalised, identity disclosure is mandatory — is consistent with the HUMINT document's cover-identity analysis. A shared "ethics junction" note belongs in the domain synthesis.
- **Domain 4 / The Knowledge Front:** A pre-engagement dossier is a knowledge-loading operation. The Knowledge Front domain (Karpathy's LLM Wiki; real-time knowledge corpus) addresses the systems for storing, surfacing, and using that knowledge during the conversation. The OSINT document builds the input; Domain 4 addresses the pipeline for making that input available in real time. This is a natural cross-domain seam.
- **Domain 3 / The Recorder's Posture:** The pre-engagement dossier has a lifecycle: created before the meeting, annotated during it, updated or archived after. The Recorder's Posture domain (contemporaneous notes, two-phase extraction) covers the during- and post-meeting phases. The OSINT document closes the pre-meeting phase without passing the baton; the cross-domain synthesis should draw the handoff explicitly.
