# The Recorder's Posture: Recording Law: Synthesis

**Date:** 2026-05-23
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed; Phase 3.5 corrections applied

---

## Key Findings

### Guiding Question 1: What is the current US legal landscape on conversation recording — one-party vs. all-party consent?

The federal floor is one-party consent under 18 U.S.C. § 2511(2)(d): a participant may record their own conversation. State law can only be more restrictive, never less. Ten states are conventionally listed as "all-party" (California, Florida, Illinois, Maryland, Massachusetts, Montana, Nevada, New Hampshire, Pennsylvania, Washington), but the label flattens material differences:

- **Nevada** is split by medium: all-party for telephone calls (NRS 200.620), one-party for in-person (NRS 200.650).
- **Montana** is not a strict consent regime at all — its statute prohibits hidden-device recording without knowledge, and a disclosed announcement by one party is sufficient.
- **Massachusetts** criminalizes "secret" recording; disclosed recording does not trigger the statute. The maximum penalty is 5 years in state prison (not the 2.5-year county-jail figure that commonly circulates — the research document corrected this error in Phase 3.5).
- **Washington** allows announcement to substitute for active consent, provided the announcement itself is on the recording.

Five hybrid or contested states add complexity: Connecticut splits by medium (criminal vs. civil, phone vs. in-person), Delaware has two conflicting statutes (practitioners treat it as all-party), Hawaii splits by location, Vermont has no specific recording statute, and Oregon imposes a notice-not-consent regime.

The most consequential 2025 development in this area is *Project Veritas v. Schmidt* (9th Cir. en banc, January 7, 2025), which upheld Oregon's notice-not-consent regime 10-2 on First Amendment grounds. The Supreme Court denied certiorari in October 2025 (No. 24-1061). The Oregon model — inform participants, do not need their agreement — is now constitutionally validated and represents the operational minimum that still requires active pre-recording disclosure.

The cross-state choice-of-law question remains genuinely unresolved. California's *Kearney v. Salomon Smith Barney* (2006) applies California all-party law to out-of-state callers recording California residents prospectively. Nevada's *McLellan* holds the opposite — that interception occurs where made, not where the listener sits. Practitioners caught between them have no settled doctrine; the working rule of complying with the more restrictive state is risk management, not law.

### Guiding Question 2: What does GDPR Article 6 / Article 7 require for recording in EU contexts?

Recording a voice conversation that captures identifying information is personal-data processing under GDPR; a lawful basis under Article 6(1) is required. The two most relevant bases for a consultant recording a client call are:

- **Article 6(1)(a) — consent:** Valid consent requires the Article 4(11) standard: freely given, specific, informed, and unambiguous indication signaled by a clear affirmative action. Bundled consent in non-negotiable terms of service is presumed invalid (EDPB Guidelines 05/2020). Silence or continued participation does not constitute consent. Article 7(3) requires that withdrawal be practicable at any time.

- **Article 6(1)(f) — legitimate interest:** The EDPB's three-part test (identify the interest, demonstrate necessity, confirm the interest is not overridden) applies. The Danish DPA ruled in April 2019 — not 2024, a five-year error corrected in Phase 3.5 — that a company's reliance on legitimate interest for recording customer service calls "for training purposes" was insufficient, and disclosure alone did not satisfy the lawful basis. Whether this generalizes to professional-services recordings is unsettled; the conservative reading is that Article 6(1)(a) consent is the cleaner basis.

EDPB Guidelines 1/2024 on Article 6(1)(f) provide the current three-part framework but remain in draft/consultation status as of the research date. Practitioners should confirm finalization status.

**Critical gap — non-GDPR international regimes:** The research document treats GDPR as the entire non-US universe. UK (RIPA + UK GDPR), Canada (Criminal Code § 184(2)(a) + PIPEDA), and Australia (state Surveillance Devices Acts) each present different frameworks. The gap review identified this as critical. The all-party-disclosed-consent posture the document recommends would handle UK and Canada practically — both are one-party-consent jurisdictions with data-protection disclosure obligations — but the document does not verify this or address Australian state-level all-party rules (Victoria, NSW).

### Guiding Question 3: What professional fiduciary obligations might apply to consultant-client recordings?

There is no general consultant-client evidentiary privilege under US federal law. This is the single most important legal orientation point for an independent practitioner. The research document's Phase 3.5 corrections removed two fabricated quotes that had attributed a categorical "no privilege" proposition to Arnold & Porter and the National Law Review — neither source said that. Both sources say the opposite: privilege can extend to consultants under the right conditions. The corrected framing is accurate and accurate framing matters: privilege is not categorically unavailable, but it requires specific structural conditions.

The path to privilege for a consultant is the *Kovel* doctrine (*United States v. Kovel*, 296 F.2d 918, 2d Cir. 1961): attorney-client privilege extends to non-lawyer specialists when their services are necessary to facilitate effective legal advice. The operative conditions are strict — the consultant must be retained by counsel (not directly by the client), the work must serve legal advice (not business advice), and confidentiality must be maintained throughout. The gap review identified an additional limitation the research document understated: Kovel is a Second Circuit doctrine and courts outside that circuit have applied it with increasing skepticism, sometimes requiring the consultant's work to be solely for legal purposes. The Marquette Law Review's "Demise of United States v. Kovel" scholarship documents this erosion. Citing Kovel as a reliable path to privilege overstates its cross-circuit availability.

The narrow accountant-client privilege under 26 U.S.C. § 7525 applies only to noncriminal federal tax matters and noncriminal federal tax proceedings. It does not reach state tax, criminal tax, or any non-tax federal matter. It is not a general consulting-records shield.

Fiduciary duty (loyalty, care, good faith) may survive engagement termination as to confidential information, but fiduciary duty does not create discoverability immunity. NDAs bind the consultant contractually but do not stop a subpoena.

### Guiding Question 4: What is the standard consent script for professional consulting interactions in 2026?

The literature does not converge on a single canonical script, but converges on the required elements:

1. **Verbal disclosure before recording begins** — not buried in a calendar invite. Washington requires the announcement itself to be captured on the recording. Oregon requires participants to be "specifically informed" that the conversation is being obtained.
2. **Purpose specification** — why the recording is being made (note-taking, transcript generation, internal sharing).
3. **Storage and access disclosure** — where the recording will be stored, who can access it, how long it will be retained.
4. **Withdrawal mechanism** — under GDPR Article 7(3), participants must be able to withdraw consent as easily as they gave it; a consultant who provides no mechanism for stopping or deleting the recording has an incomplete consent practice.
5. **Affirmative verbal confirmation** — GDPR Article 4(11) requires a clear affirmative action; "I noted it in the invite" does not suffice. An audible "yes, I consent" on the recording from each party meets the standard simultaneously across all-party-consent state law and GDPR.

The research document offers a template: "I'd like to record this conversation so I can produce accurate notes for the engagement. The recording will be stored on [system], accessible to [scope], and retained for [period]. You can ask me to stop at any time, and I'll delete the recording on request. Do I have your consent to record?" — followed by audible affirmation. This pattern satisfies Washington's announcement rule, Oregon's notice requirement, California's all-party standard, and GDPR Article 4(11) simultaneously.

**Critical gap — BIPA and the AI tool as independent recorder:** The consent script as written treats the consultant as the sole recorder. When an AI meeting tool (Granola, Fireflies, Otter) is the actual recording mechanism, two distinct problems arise:

First, these tools may independently constitute "third-party interceptors" under state wiretap law and GDPR Article 28, requiring a Data Processing Agreement with the vendor for GDPR compliance — a step separate from the consent script.

Second, and more urgent for US practitioners: AI tools with speaker-diarization features generate voiceprints, which are biometric identifiers under the Illinois Biometric Information Privacy Act (BIPA, 740 ILCS 14/1 et seq.) and its analogues in Texas (CUBI, Bus. & Comm. Code § 503.001) and Washington (RCW 19.375). BIPA requires a written release before collection of biometric data — oral disclosure and verbal "yes I consent" do not satisfy this requirement. Between August 2025 and March 2026, putative class actions were filed against Otter.ai, Fireflies.ai, and Microsoft Teams in Illinois federal court; the BIPA penalties run up to $5,000 per reckless violation per person. The consent script in Finding 4 of the research document explicitly does not address this layer, and the gap review flags it as the most consequential unaddressed risk for the project's core scenario (consultant using an AI transcription tool on a call with Illinois-resident counterparties).

This gap is not merely the absence of a footnote. It is structural: the document's core practical recommendation — disclosed all-party consent covers the consultant's legal exposure — is correct for wiretap law and GDPR but incorrect for BIPA. The synthesis must carry this forward clearly.

### Guiding Question 5: What is the legal-hold and discovery posture for engagement records?

The baseline rule: consulting records are discoverable. FRCP 26(b)(1) covers "any nonprivileged matter that is relevant to any party's claim or defense and proportional to the needs of the case." The ordinary work of a management consultant is nonprivileged by default.

FRCP 26(b)(3) work-product protection is available only for material "prepared in anticipation of litigation or for trial" by or for a party or its representative — including "consultant." This narrow carve-out attaches only to counsel-directed work in service of identifiable legal advice. The *Hickman v. Taylor* (1947) foundation and the codified rule require "substantial need" and "undue hardship" to overcome work-product protection; these terms are from the Rule's codification, not from Justice Murphy's original opinion (which used "essential" and "adequate reasons" — corrected in Phase 3.5).

A consultant who is not a party to litigation can still receive a subpoena under FRCP Rule 45. The 100-mile geographic limit on compliance (Rule 45(c)(1)(A)) limits inconvenience but not producibility.

The litigation-hold doctrine is the reverse of intuition: once a consultant has reason to believe their work will be relevant to a lawsuit, deletion of recordings, notes, or related materials creates spoliation exposure. The obligation is to preserve, not to purge. The practical posture the literature supports: treat every engagement record as presumptively discoverable from the moment it is created; design a retention policy accordingly; plan deliberate deletion at engagement close while the legal landscape is clear; and understand that receipt of a subpoena or notice of related litigation changes everything — deletion thereafter is spoliation.

Civil exposure for unlawful recording under 18 U.S.C. § 2520 runs to the greater of actual damages plus profits, $100 per day of violation, or $10,000, plus punitive damages and attorney's fees, with a two-year statute of limitations from discovery. State civil causes of action stack on top.

---

## Cross-Cutting Patterns

### Pattern 1: The All-Party Disclosed-Consent Posture as Optimal Lowest Common Denominator

Across every guiding question, the research points toward a single operational posture: treat every recording as if it requires all-party disclosed consent, regardless of the caller's or listener's actual jurisdiction.

- **Evidence:** The state-by-state map shows that the cost of operating under the all-party standard in a one-party state is zero — there is no legal exposure from over-consenting. The cost of operating under a one-party assumption when the counterparty is in California, Pennsylvania, or Massachusetts is potentially criminal. GDPR Article 4(11)'s "clear affirmative action" standard aligns with the all-party approach. Washington's announcement-on-the-recording rule provides a scriptable template. Oregon's *Project Veritas* decision validates notice-based disclosure as the minimum the Constitution requires.
- **Confidence:** High — this pattern holds across the federal statute, all ten all-party states, the five hybrid states, GDPR, and the *Project Veritas* holding. It is the practitioner consensus position.
- **Counter-evidence:** The pattern does not resolve the BIPA problem. Even perfect all-party-disclosed-consent compliance leaves the consultant potentially exposed to BIPA liability when using AI tools with speaker-diarization on calls with Illinois counterparties. The gap review frames this as the primary unresolved tension in the document's practical recommendations.

### Pattern 2: No Privilege — But Not No Path

The research consistently establishes that there is no general evidentiary privilege for management consultant-client communications. But the literature is equally consistent that Kovel provides a conditional path. The synthesis must hold both:

- **Evidence:** The absence of a uniform consulting-profession privilege is confirmed by the failure of US federal courts to recognize one, the narrowness of § 7525 (federal tax only), and the contrast with attorney-client and physician-patient privileges. The Kovel path is confirmed by the Second Circuit opinion and by practitioner literature consistently treating it as operative. The gap review's citation to "Demise of Kovel" scholarship establishes that the path is narrower outside the Second Circuit.
- **Confidence:** High for the no-general-privilege conclusion; Medium for the Kovel path (circuit-dependent and requiring specific structural conditions that most consulting arrangements do not satisfy).
- **Counter-evidence:** The Phase 3.5 correction of the fabricated Arnold & Porter / NLR quotes matters here: the original document implied both sources said privilege is normally unavailable. Both sources argue privilege can extend to consultants. The corrected framing — privilege is unavailable by default but conditionally available under Kovel — is both more accurate and more useful.

### Pattern 3: Discovery Exposure as the Default State

The research consistently frames consultant records as presumptively discoverable unless specific conditions are met. This is not paranoia but posture.

- **Evidence:** FRCP 26(b)(1) sweeps broadly; 26(b)(3) is a narrow exception tied to anticipated litigation. The spoliation doctrine creates affirmative retention obligations. Nonparty subpoenas under Rule 45 reach consultants regardless of party status.
- **Confidence:** High — these are primary statutory and procedural authorities, directly verified.
- **Counter-evidence:** The counterargument (that short retention windows reduce exposure) is a risk-management strategy that the research acknowledges, not a legal shield. Once litigation is reasonably anticipated, deletion creates exposure rather than reducing it.

---

## Contested Findings

### Finding 1: Whether All-Party Disclosed Consent Is Sufficient Without BIPA Written Release

**The research document says:** The disclosed all-party consent posture "eliminates the *Kearney*-vs.-*McLellan* choice-of-law trap" and is "defensible in every US jurisdiction."

**The counter-evidence says:** For AI-mediated recording involving Illinois counterparties, the BIPA written-release requirement (740 ILCS 14/15(b)(3)) is not satisfied by oral disclosure and verbal consent. The class actions against Otter.ai, Fireflies.ai, and Microsoft Teams allege that neither vendor terms of service nor meeting-host oral consent constitutes the written release BIPA requires for voiceprint collection. "Defensible in every US jurisdiction" overstates the posture's completeness for this specific, increasingly common scenario.

**Review findings:** The gap review identifies BIPA as a Critical-priority gap (Priority 1) and explicitly calls out this tension. The research document's Revision Notes (Phase 3.5) acknowledge the gap but leave it unresolved: "Not added in this pass — requires new research before any content can be written with inline citations and confidence tags."

**Assessment:** The all-party-disclosed-consent posture is correct for the wiretap and GDPR layers. It is incomplete for the biometric layer. These are separate legal frameworks; compliance with one does not confer compliance with the other. A consultant who executes the ideal consent script but uses an AI transcription tool with speaker-diarization on an Illinois-counterparty call has satisfied wiretap law and may satisfy GDPR, but remains potentially exposed to BIPA liability. This tension is the most actionable gap for the project's core audience.

### Finding 2: Where the Call Is "Deemed to Take Place"

**The research document says:** The choice-of-law question is genuinely contested; practitioners should comply with the more restrictive state as risk management.

**The counter-evidence says:** *Kearney* (California, 2006) and *McLellan* (Nevada, 2017) point in opposite directions and no federal circuit has resolved the split. A consultant in a one-party state recording a California counterparty may be subject to California law; a consultant recording a Nevada counterparty from outside Nevada may not be subject to Nevada law.

**Review findings:** The source review confirmed the McLellan and Kearney holdings accurately described. The gap review noted that remote-work patterns have dramatically increased the practical frequency of cross-state multi-party calls, increasing the relevance of this unresolved question.

**Assessment:** The practitioner's working rule ("comply with the most restrictive applicable state") remains the only defensible posture given the absence of settled doctrine. But the all-party-disclosed-consent approach makes this question practically moot: disclosed consent satisfies California, Pennsylvania, Maryland, Massachusetts, and every other all-party state regardless of where the call is "deemed to take place."

### Finding 3: Legitimate Interest vs. Consent Under GDPR

**The research document says:** The conservative reading is that Article 6(1)(a) consent is the cleaner lawful basis for a consultant recording a substantive client meeting.

**The counter-evidence says:** Some practitioner commentary supports Article 6(1)(f) legitimate interest for clearly disclosed recording practices, citing the EDPB Draft Guidelines 1/2024 framework.

**Review findings:** The source review confirmed that EDPB Guidelines 1/2024 are draft guidelines pending finalization — the document does not consistently flag this. The Danish DPA ruling used as counter-authority was corrected from April 2024 to April 2019 in Phase 3.5. The ruling's substance (rejecting legitimate interest for "training purposes" recording) is accurate.

**Assessment:** The legitimate-interest route is defensible but contested and jurisdiction-dependent within the EU. The consent route is more predictable. For a US-based consultant with occasional EU counterparties, the consent route imposes minimal additional burden and provides cleaner compliance. The draft status of EDPB Guidelines 1/2024 adds uncertainty to the legitimate-interest framework's three-part test.

---

## Actionable Takeaways

The following are directed at the project's core audience: senior software engineers transitioning into agent-managed consulting work, who are now routinely recording intake conversations to feed AI-augmented pipelines.

**1. Run the all-party disclosed-consent script on every call, recorded or not.**

The consent script is the one gesture that simultaneously satisfies the wiretap law of every US jurisdiction, GDPR Article 4(11), and *Project Veritas*'s notice minimum. The script costs 15 seconds. Omitting it in a California, Pennsylvania, or Massachusetts engagement is a criminal misdemeanor at minimum and a civil exposure under § 2520 regardless of jurisdiction. The script's elements: name the tool, state the purpose, specify retention, offer a withdrawal mechanism, get audible affirmation on the recording.

**2. Name the AI tool in the consent script.**

"I'm recording this conversation" is not sufficient when an AI tool (Granola, Fireflies, Otter) is the actual mechanism. The tool is a data processor under GDPR Article 28; a Data Processing Agreement with the vendor is required for EU counterparties. Under state wiretap law, the tool may be classified as a third-party interceptor. The consent script must name the tool and its data handling posture.

**3. For Illinois counterparties, verify the AI tool's BIPA posture before the call — not after.**

Oral consent does not satisfy BIPA's written-release requirement for voiceprints. Speaker-diarization features in AI transcription tools generate voiceprints. Verify whether the tool vendor has a BIPA-compliant written release mechanism for meeting participants, or limit use of speaker-diarization features when Illinois residents are on the call. This is a separate checklist item from the consent script — it requires action before the call, not during it. The research document explicitly does not cover this; it belongs in a follow-on research pass covering BIPA and its Texas (CUBI) and Washington (RCW 19.375) analogues.

**4. Assume every engagement record is subpoena-eligible.**

There is no general consultant-client privilege. Kovel protection requires being retained by counsel for legal purposes — a structural condition most consulting arrangements do not satisfy. The litigation-hold doctrine runs in the wrong direction from intuition: once litigation is reasonably anticipated, preservation is mandatory. Design retention windows at engagement start. Execute deliberate deletion at engagement close. Once you receive notice of related litigation, do not delete anything.

**5. The Kovel path is narrower than it looks.**

If a consultant is working under attorney engagement specifically to support legal advice, Kovel may provide privilege protection. But Kovel is a Second Circuit doctrine; courts in other circuits have applied it with increasing skepticism. Do not design an engagement structure around Kovel protection without confirming with local counsel that the circuit's standard aligns with the structure.

**6. Short retention windows are a viable risk-management posture — before litigation is anticipated.**

Treating retention as a deliberate choice (short window, explicit deletion at engagement close) reduces discovery exposure while the legal landscape is clear. This is not paranoia; it is the same logic the research document connects to Karpathy's LLM-Wiki transparency posture: pay the predictable cost of explicit policy up front to avoid the unpredictable downstream cost of litigation-hold orders.

---

## Evidence Quality Assessment

**Strongest evidence areas:**

- Federal statutes (18 U.S.C. §§ 2511, 2520; 26 U.S.C. § 7525; FRCP 26, 45) — directly verified against Cornell LII primary text; claims are accurate.
- State statutes for the ten all-party states — primary statutory text verified for California, Florida, Illinois, Montana, New Hampshire, Oregon, Washington; verified via secondary sources for Maryland, Nevada, Pennsylvania.
- GDPR primary text (Articles 6, 7) — verified against gdpr-info.eu authoritative mirror.
- *Project Veritas v. Schmidt* en banc holding — independently confirmed as to vote count (10-2), date (January 7, 2025), content-neutral holding, and cert denial (October 2025, No. 24-1061).
- *Kovel* holding — verified against law.resource.org primary text of the opinion.

**Weakest evidence areas:**

- BIPA and biometric privacy layer — not researched in the primary document; the gap review identifies sources but the synthesis cannot verify them. This is the highest-stakes gap.
- UK, Canada, Australia international regimes — entirely absent from the research document; the synthesis can note the gap but cannot fill it.
- Kovel cross-circuit analysis — the gap review cites Marquette Law Review's "Demise of Kovel" scholarship; this has not been verified in the primary research document.
- EDPB Guidelines 1/2024 — draft status; finalization unknown as of research date.
- Illinois penalty figures (1-3 years, $25,000) — accurate per independent search but sourced to an ISBA article that does not contain them; the underlying statutes (720 ILCS 5/14-2; 730 ILCS 5/5-4.5-45) would be the correct citation.

**What we don't know:**

- Whether BIPA's written-release requirement applies to AI transcription tools and what a compliant release looks like in a consulting context.
- The practical compliance posture for UK, Canadian, and Australian counterparties.
- Whether EDPB Guidelines 1/2024 have been finalized and whether they change the legitimate-interest analysis for consulting recordings.
- Whether any state has enacted AI-specific recording legislation that creates obligations separate from the underlying eavesdropping statutes (the gap review notes at least 11 states have enacted or are considering such legislation as of May 2026).

---

## Sources of Uncertainty

**Choice-of-law doctrine:** The *Kearney*-vs.-*McLellan* split is unresolved at the federal circuit level. The all-party-disclosed-consent posture neutralizes this uncertainty in practice, but the legal question remains open. A future circuit or Supreme Court ruling could shift the landscape.

**BIPA litigation trajectory:** The class actions against AI transcription tools are pending as of the research date. The outcomes of those cases will determine whether speaker-diarization voiceprints are categorically biometric identifiers under BIPA and what release mechanism is required. The synthesis cannot resolve this — it is live litigation.

**EDPB Guidelines 1/2024 finalization:** The draft guidelines' three-part legitimate-interest test has not been finalized. Finalization may alter the framework or leave it substantially unchanged; the synthesis cannot know.

**Kovel cross-circuit availability:** The research document's Kovel analysis draws from Second Circuit and practitioner sources. The "Demise of Kovel" scholarship is identified in the gap review but was not verified in the primary research. The extent of Kovel's cross-circuit erosion is uncertain.

**AI-specific recording legislation:** The gap review notes emerging state-level AI recording legislation as a distinct layer from eavesdropping statutes. The research does not cover this layer; its scope and impact on consulting practice is unknown.

---

## Research Gaps for Follow-On Work

The following gaps were identified as critical or high-priority by the three-layer review and are not resolved in the primary research document. They should be addressed before this lens's findings are relied upon for the BIPA or international scenarios:

1. **BIPA and biometric privacy layer** (Critical) — voiceprints, written-release requirement, class-action landscape against AI transcription tools, practical compliance path for Illinois/Texas/Washington counterparties.
2. **Non-GDPR international regimes** (Critical) — UK RIPA + UK GDPR, Canada Criminal Code § 184(2)(a) + PIPEDA, Australia Surveillance Devices Acts.
3. **AI tool as third-party recorder** (Medium) — GDPR Article 28 processor agreements, third-party interceptor classification under state wiretap law, specific tool-by-tool compliance posture.
4. **Kovel cross-circuit analysis** (Medium) — "Demise of Kovel" scholarship; circuit-by-circuit availability of the doctrine.
5. **AI-specific recording legislation** (Low) — state bills distinct from eavesdropping statutes targeting AI meeting tools.
