# Gap Review: US Consent-State Map, GDPR Recording Obligations, Fiduciary Duties, and Litigation Posture for Consulting Recordings in 2026

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/recording-law/2026-05-22-consent-law-and-litigation-posture.md`
**Gaps identified:** 9
**Critical gaps:** 2

---

## Summary

The document is the most comprehensive research artifact in the corpus — it covers all five lens guiding questions at meaningful depth, cites 27 primary authorities, and is honest about its own methodological limitations. Its most significant gap is structural: the US state-by-state map and GDPR discussion are written entirely from the perspective of a consultant *doing* the recording, with no treatment of the biometric privacy layer (BIPA and its equivalents) that has become the dominant litigation vector in 2025–2026 for AI-assisted recording. The second critical gap is international scope: the document treats GDPR as the entire non-US universe, but a senior consultant operating with international clients also routinely encounters UK, Canadian, and Australian regimes whose rules differ meaningfully from GDPR. Below the critical tier, the document's choice-of-law treatment is accurate but thin given that remote-work patterns have dramatically increased the practical frequency of cross-state multi-party calls, and the Kovel doctrine section does not flag its circuit-split limitations or the "Demise of Kovel" scholarship that treats its practical reach as narrower than commonly advertised.

---

## Missing Perspectives

### 1. The recorded party's perspective — biometric data rights and BIPA exposure

- **What's missing:** The document analyzes recording consent law through the lens of the consultant who wants to record. It does not discuss what rights the *recorded party* has beyond federal Wiretap Act civil damages (§ 2520) and state criminal-law exposure. In 2025–2026, the dominant litigation vector for AI-assisted meeting recordings is not the wiretap statutes — it is the Illinois Biometric Information Privacy Act (740 ILCS 14/1 et seq.) and its analogues in Texas (CUBI, Bus. & Comm. Code § 503.001) and Washington (RCW 19.375). AI transcription tools with speaker-diarization features generate "voiceprints" — biometric identifiers — from participants without their written consent. Between August 2025 and March 2026, putative class actions were filed against Otter.ai, Fireflies.ai, and Microsoft Teams in Illinois federal court, with BIPA penalties of up to $5,000 per reckless violation per person. This layer is entirely absent from the document even though the project's core scenario — a consultant using an AI transcription tool to record a client intake call — is precisely the fact pattern driving this litigation wave.
- **Why it matters:** A consultant in Illinois (or with Illinois-resident counterparties) using Granola, Fireflies, or Otter to capture meeting transcripts may be exposed to BIPA liability even if the consent script in Finding 4 is executed perfectly. The document's Implications section recommends treating retention as a "deliberate choice" but does not flag that the AI tool itself may be collecting biometric data independently of the consultant's own retention policy.
- **Suggested sources:**
  - [Fireflies.ai BIPA class action — Workplace Privacy Report (April 2026)](https://www.workplaceprivacyreport.com/2026/04/articles/artificial-intelligence/ai-meeting-assistants-and-biometric-privacy-governance-lessons-from-the-fireflies-ai-lawsuit/)
  - [Fisher Phillips: AI Meeting Tools and BIPA Class Actions](https://www.fisherphillips.com/en/insights/insights/ai-meeting-tools-are-the-latest-target-of-illinois-bipa-class-actions)
  - [Sheppard AI Law & Policy: BIPA suit targets AI note-takers (Jan 2026)](https://www.ailawandpolicy.com/2026/01/illinois-bipa-suit-targets-ai-note%e2%80%91takers-practical-lessons-for-meeting-transcription/)
  - [SGR Law: AI Note-Takers, Biometric Privacy, and BIPA Damages](https://www.sgrlaw.com/client-alerts/ai-note-takers-biometric-privacy-and-the-battle-over-bipa-damages-what-businesses-need-to-know-now/)

### 2. Non-GDPR international regimes — UK, Canada, Australia

- **What's missing:** The document covers US state law and EU GDPR. But senior US-based consultants with international clients routinely encounter three additional regimes that operate differently from GDPR:
  - **UK:** Post-Brexit, the UK GDPR (Data Protection Act 2018 + retained EU law) applies and is substantially similar to EU GDPR, but the UK is a one-party consent jurisdiction under the Regulation of Investigatory Powers Act 2000 (RIPA) for covert recording by a participant — the UK-GDPR disclosure obligation is the operative constraint, not a Wiretap Act equivalent.
  - **Canada:** Federal recording law (Criminal Code s. 184(2)(a)) is one-party consent. PIPEDA applies for commercial recording; the Office of the Privacy Commissioner has published guidance requiring disclosure of purpose before recording. Bill C-15 (Budget 2025, tabled November 2025) adds a data-mobility framework to PIPEDA; a comprehensive PIPEDA replacement remains in progress following the death of Bill C-27 in January 2025.
  - **Australia:** Privacy Act 1988 (Cth) + state Surveillance Devices Acts apply. Victoria and NSW impose all-party consent for telephone calls; Queensland and SA are one-party.
  - The document explicitly scopes to "jurisdictions a US-based consultant is likely to operate in" (lens README), which for many readers includes UK and Canada in particular.
- **Why it matters:** A practitioner who correctly follows the US/GDPR posture the document recommends may still be non-compliant when recording a UK or Canadian counterparty. The practical posture of all-party-disclosed consent on the Washington/Oregon/GDPR model handles this — but the document does not make this explicit.
- **Suggested sources:**
  - [Canada Recording Laws — RecordingLaw.com (2026)](https://recordinglaw.com/canada-recording-laws/)
  - [Canadian Privacy Law Blog: Recording Conversations and AI (Sept 2025)](https://blog.privacylawyer.ca/2025/09/recording-conversations-using-ai.html)
  - [UK RIPA and GDPR — Legal Priority UK (overview)](https://legalpriority.co.uk/legal-advice/is-it-against-the-law-to-record-a-conversation-uk-explained/)

---

## Unaddressed Counterarguments

### 3. The "all-party disclosed consent" posture is not risk-free — it may itself trigger BIPA obligations

- **The document says:** The recommended posture — disclosed, all-party consent — "eliminates the *Kearney*-vs.-*McLellan* choice-of-law trap" and is "defensible in every US jurisdiction."
- **The counter-evidence says:** A properly disclosed recording session using an AI tool with speaker-diarization may still expose the consultant (or the meeting host) to BIPA liability because oral disclosure and verbal "yes I consent" do not constitute BIPA's *written release* requirement (740 ILCS 14/15(b)(3)). The Fireflies.ai class actions allege that neither the AI vendor's terms of service nor the meeting host's oral consent disclosure satisfies BIPA's written-release requirement for biometric-identifier collection. This is a counterargument to the document's core practical recommendation that disclosure + affirmative verbal confirmation constitutes the "lowest common denominator that works everywhere."
- **Sources:**
  - [Fisher Phillips: AI Meeting Tools and BIPA](https://www.fisherphillips.com/en/insights/insights/ai-meeting-tools-are-the-latest-target-of-illinois-bipa-class-actions)
  - [Recording Law: AI Meeting Recording Laws by State (2026)](https://www.recordinglaw.com/us-laws/ai-meeting-recording-laws/)
- **Recommendation:** Acknowledge. The document should add a note in Finding 4 (or Counter-Evidence) that disclosure-plus-verbal-affirmation may not satisfy BIPA's written-release requirement for meetings involving Illinois residents when an AI tool with speaker-recognition is used. This is not a reworking of the main posture but a jurisdictionally specific carve-out.

### 4. The Kovel doctrine is under-analyzed — its limits are narrower and more contested than presented

- **The document says:** Kovel is "the path under which a consultant retained by counsel can preserve privilege" and practitioner literature treats it as such. The document presents Kovel as a workable (if narrow) avenue.
- **The counter-evidence says:** The Marquette University Law Review published "The Demise of United States v. Kovel" arguing that courts — particularly outside the Second Circuit — have applied Kovel with increasing skepticism, often refusing to extend privilege to consultants whose work product could have been produced without attorney engagement. Kovel's practical availability varies significantly by circuit, and courts have increasingly required the consultant's work to be *solely* for the purpose of facilitating legal advice, not merely *in connection with* litigation.
- **Sources:**
  - [Marquette Law Review: "The Demise of United States v. Kovel"](https://scholarship.law.marquette.edu/cgi/viewcontent.cgi?httpsredir=1&article=1299&context=mulr)
  - [Anti-Corruption Report: Attorney-Consultant Privilege and Kovel (Part One)](https://www.anti-corruption.com/2568246/attorney-consultant-privilege-key-considerations-for-using-the-kovel-doctrine-part-one-of-two.thtml)
- **Recommendation:** Acknowledge. The document should note that Kovel protection is circuit-dependent and courts outside the Second Circuit have applied it more restrictively; citing Kovel as "the path" slightly overstates its reliability as a cross-jurisdictional strategy.

### 5. The "continued participation = implied consent" counterargument deserves more treatment

- **The document says:** Counter-Evidence point 3 notes the divide between "disclosure suffices" and "explicit verbal consent is necessary" but frames both as "camps" without clearly recommending one.
- **The counter-evidence says:** For AI meeting recordings specifically, the Faegre Drinker analysis (February 2025) argues that a *visible AI bot* appearing in a participant list is not legally sufficient consent, and no jurisdiction treats bot presence as informed agreement. This is a meaningful practical gap: if a consultant uses Granola or Otter, the disclosed presence of the bot may not satisfy Washington's recorded-announcement requirement (the announcement must *itself* be on the recording) or Oregon's "specifically informed" standard.
- **Sources:**
  - [Faegre Drinker: Permission to Record — AI Meeting Assistants (Feb 2025)](https://www.faegredrinker.com/en/insights/publications/2025/2/permission-to-record-considerations-for-ai-meeting-assistants)
  - [Reed Smith: Legality of AI-Powered Recording and Transcription](https://www.reedsmith.com/our-insights/blogs/employment-law-watch/102ls2n/the-legality-of-ai-powered-recording-and-transcription/)
- **Recommendation:** Refine. Finding 4's consent script section should add a note that a visible AI bot in a meeting is *not* sufficient disclosure; the verbal announcement must be made by the human consultant and must itself be recorded (Washington) or must specifically inform all participants that the conversation is being obtained (Oregon).

---

## Logical & Reasoning Gaps

### 6. The recommended consent script doesn't address the AI tool as a third-party recorder

- **Gap:** The consent script in Finding 4 is written as if the consultant is the recorder — "I'd like to record this conversation" — but in the project's primary scenario, the consultant deploys an AI tool (Granola, Fireflies, Otter) that independently collects, processes, and may retain the audio. Legally, these tools may be classified as "third-party interceptors" separate from the consultant, with independent obligations under state wiretap law and GDPR Article 28 (processor agreements). The script as written does not surface this distinction.
- **Location:** Finding 4 (§4), consent script paragraph.
- **Suggestion:** Add a note that where an AI tool is the recording mechanism, the disclosure should name the specific tool and its data-handling posture, and the consultant should execute a Data Processing Agreement (DPA) with the tool vendor for GDPR compliance. This aligns with what the transcription-tooling lens already covers but is not connected here.

### 7. The NLRA dimension of workplace recording is unaddressed

- **Gap:** The document treats recording-law compliance entirely as a consent-and-privilege question between the consultant and the client. It does not address the National Labor Relations Act dimension: NLRB rulings have established that blanket policies prohibiting workplace recordings can violate employees' Section 7 rights to organize and self-protect, and in June 2025 the NLRB Acting General Counsel issued guidance that secretly recording collective bargaining negotiations automatically violates the NLRA regardless of state consent law. A senior consultant who advises clients on labor matters, HR policy, or organizational design needs to know that recording *policy* itself is NLRA-regulated terrain.
- **Location:** This is a scope gap, not a flaw in what's written. It could be a brief flag in the Implications or Counter-Evidence section.
- **Suggestion:** Flag as an out-of-scope area with a pointer: "For consultants whose engagements touch HR, labor relations, or management training, the NLRB's treatment of workplace recording policies introduces an additional layer — see [NLRB guidance on Section 7 recording rights]."

---

## Temporal Gaps

### 8. Supreme Court certiorari timeline in Project Veritas v. Schmidt needs precision

- **Development:** The document states "The Supreme Court declined review in October 2025" for Project Veritas v. Schmidt. A certiorari petition (No. 24-1061) was filed on April 9, 2025. The Oregon Capital Chronicle confirmed the Supreme Court turned down the case in October 2025. The document's statement is accurate but the cert petition was still pending when the document was written (May 2026 with knowledge cutoff in August 2025 — the petition was filed April 2025, cert denial was October 2025). The document correctly states this as `[reported]` from a Barran Liebman client alert, which is appropriate.
- **Date:** October 2025 (cert denied)
- **Impact:** This is a verification note, not a factual error. The cert denial information appears to have been included in the document, and the Barran Liebman client alert correctly captures it. The document's treatment is accurate.
- **Source:** [Oregon Capital Chronicle: Supreme Court turns down Project Veritas case (Oct 2025)](https://oregoncapitalchronicle.com/2025/10/06/u-s-supreme-court-turns-down-project-veritas-case-against-oregon-secret-recording-law/)

### 9. AI-specific recording legislation is emerging rapidly at the state level

- **Development:** As of May 2026, at least 11 states have enacted or are considering legislation specifically addressing AI recording tools (distinct from existing wiretap/eavesdropping statutes), per RecordingLaw.com's 2026 AI Meeting Recording Laws guide. The document's state-by-state map is built from underlying eavesdropping statutes; it does not flag that AI-specific overlay legislation is emerging as a distinct layer.
- **Date:** Ongoing through 2025–2026
- **Impact:** Low for the document's core claims (the underlying consent rules still apply), but a senior practitioner needs to know that the eavesdropping statutes are not the entire legal picture for AI-mediated recording. BIPA (above) is the highest-impact current example, but AI-specific transparency bills are in various states of enactment.
- **Source:** [RecordingLaw.com: AI Meeting Recording Laws by State (2026)](https://www.recordinglaw.com/us-laws/ai-meeting-recording-laws/)

---

## Scope Coverage

**Lens guiding questions addressed:**

| Guiding Question | Coverage |
|---|---|
| 1. US state-by-state consent map for 2026 | Well covered — 10 all-party states individually analyzed, 5 hybrid/contested states covered, choice-of-law discussion present |
| 2. GDPR Article 6/7 requirements | Well covered — primary text quoted, EDPB guidance cited, legitimate-interest debate acknowledged |
| 3. Professional fiduciary obligations | Adequately covered — Kovel, § 7525, no-general-privilege conclusion all present; Kovel circuit-split underweighted (see Gap 4) |
| 4. Standard consent script for 2026 | Partially covered — the script elements are well-constructed but the AI-tool-as-recorder dimension is absent (Gap 6) |
| 5. Legal-hold and discovery posture | Well covered — FRCP 26/45, Hickman, § 2520, spoliation all present |

**Sub-topics within scope but not covered:**

- **Biometric privacy layer (BIPA + analogues)** — the document is authored from the consultant-recorder's perspective; the biometric-data-rights perspective of recorded parties using AI tools is absent (Gap 1, Critical)
- **Non-GDPR international jurisdictions** — UK, Canada, Australia all in scope for "US-based consultant with international clients" but not addressed (Gap 2, Critical)
- **AI-tool-as-third-party-recorder distinction** — the consent script treats the consultant as the sole recorder; the AI vendor's independent data-processing obligations are not surfaced (Gap 6)

---

## Cross-Lens and Cross-Domain Connections

- **Connection to Knowledge Front / Transcription Tooling lens:** The transcription-tooling document covers Granola, Otter, Fireflies, and Whisper-based tools including their security and vendor-content classification. The recording-law document does not cross-reference the transcription-tooling document when discussing the consent script (Finding 4) — this is the natural connection point. A reader of recording-law who uses Granola on an Illinois call needs both documents to understand their exposure.

- **Connection to Knowledge Front / Look-up Stigma lens:** The recording-law document's Implications section already draws the cross-domain connection to Karpathy's LLM-Wiki posture (paying the transparency cost up front). The look-up-stigma lens covers NYC Bar Formal Opinion 2025-6 and California AB 3030 making invisible AI use a professional-ethics violation — this reinforces the recording-law document's all-party-consent-on-disclosure posture and could be cited explicitly.

- **Connection to Tradecraft / OSINT and Elicitation lenses:** The SCIP Code of Ethics (requiring disclosure of identity and organization before all interviews) appears in three Tradecraft documents. The recording-law document's consent-script section is the natural receiving end of that SCIP posture — recorded disclosure and identity announcement are the same gesture. This cross-domain connection is undrawn.

---

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 (Critical) | Biometric privacy layer (BIPA/CUBI/WA biometric law) entirely absent — the AI-tool scenario the project targets is the primary BIPA litigation vector in 2025–2026 | Missing perspective | Add a paragraph to Finding 4 or Counter-Evidence noting that AI tools with speaker-recognition generate voiceprints subject to BIPA (Illinois) and analogues; oral disclosure + verbal consent does not satisfy BIPA's written-release requirement; consultants with Illinois counterparties should review the transcription tool's BIPA posture independently of the consent script |
| 2 (Critical) | Non-GDPR international regimes (UK, Canada) not addressed | Scope gap | Add a brief "International — outside EU" subsection to Finding 2, noting that UK (RIPA + UK GDPR), Canada (Criminal Code § 184(2)(a) + PIPEDA), and Australia (Surveillance Devices Acts) each present distinct frameworks; the all-party-disclosed-consent posture the document recommends handles all of them but the document should say so explicitly |
| 3 (Medium) | AI tool as third-party recorder not addressed in consent script | Logical gap | Revise Finding 4 consent script to distinguish between consultant-as-recorder and AI-tool-as-recorder; add note that the tool vendor's data-processing agreement and BIPA posture must be verified separately from the consent script |
| 4 (Medium) | Kovel circuit-split and "Demise of Kovel" scholarship unacknowledged | Counterargument | Add a sentence to the Kovel paragraph noting that courts outside the Second Circuit have applied Kovel more restrictively and practitioners should not assume Second Circuit doctrine applies nationally |
| 5 (Low) | NLRA workplace recording dimension unaddressed | Scope gap | Add a brief flag in Implications that for consultants advising on labor/HR matters, NLRB Section 7 recording rights introduce an additional layer not covered by the consent statutes |

---

*Sources consulted for this gap review:*
- [Oregon Capital Chronicle: Supreme Court turns down Project Veritas case](https://oregoncapitalchronicle.com/2025/10/06/u-s-supreme-court-turns-down-project-veritas-case-against-oregon-secret-recording-law/)
- [Fireflies.ai BIPA class action — Workplace Privacy Report (April 2026)](https://www.workplaceprivacyreport.com/2026/04/articles/artificial-intelligence/ai-meeting-assistants-and-biometric-privacy-governance-lessons-from-the-fireflies-ai-lawsuit/)
- [Fisher Phillips: AI Meeting Tools and BIPA Class Actions](https://www.fisherphillips.com/en/insights/insights/ai-meeting-tools-are-the-latest-target-of-illinois-bipa-class-actions)
- [Sheppard AI Law & Policy: BIPA suit targets AI note-takers (Jan 2026)](https://www.ailawandpolicy.com/2026/01/illinois-bipa-suit-targets-ai-note%e2%80%91takers-practical-lessons-for-meeting-transcription/)
- [SGR Law: AI Note-Takers, Biometric Privacy, and BIPA Damages](https://www.sgrlaw.com/client-alerts/ai-note-takers-biometric-privacy-and-the-battle-over-bipa-damages-what-businesses-need-to-know-now/)
- [RecordingLaw.com: AI Meeting Recording Laws by State (2026)](https://www.recordinglaw.com/us-laws/ai-meeting-recording-laws/)
- [Faegre Drinker: Permission to Record — AI Meeting Assistants (Feb 2025)](https://www.faegredrinker.com/en/insights/publications/2025/2/permission-to-record-considerations-for-ai-meeting-assistants)
- [Reed Smith: Legality of AI-Powered Recording and Transcription](https://www.reedsmith.com/our-insights/blogs/employment-law-watch/102ls2n/the-legality-of-ai-powered-recording-and-transcription/)
- [Marquette Law Review: "The Demise of United States v. Kovel"](https://scholarship.law.marquette.edu/cgi/viewcontent.cgi?httpsredir=1&article=1299&context=mulr)
- [Canada Recording Laws — RecordingLaw.com (2026)](https://recordinglaw.com/canada-recording-laws/)
- [Canadian Privacy Law Blog: Recording Conversations and AI (Sept 2025)](https://blog.privacylawyer.ca/2025/09/recording-conversations-using-ai.html)
- [Marquette Law Review: "The Demise of United States v. Kovel"](https://scholarship.law.marquette.edu/cgi/viewcontent.cgi?httpsredir=1&article=1299&context=mulr)
