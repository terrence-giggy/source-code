# Gap Review: BIPA § 15(a) vs. § 15(b) on Transient Voiceprints, the Compliant Written Release, the Diarization-vs-Identification Line, and the Multi-State Private-Right-of-Action Map

**Reviewed:** 2026-05-22
**Original document:** recorders-posture/biometric-capture/2026-05-22-bipa-voiceprints-diarization-and-the-written-release.md
**Gaps identified:** 8
**Critical gaps:** 2

## Summary

The document is comprehensive for its five guiding questions and unusually well-anchored in verbatim statutory text (BIPA § 10/§ 15, Tex. § 503.001, RCW 19.375) with an honest, two-directional treatment of the contested GQ2 diarization question. The most consequential omission is **extraterritoriality / choice of law** — the document tells the consultant that an Illinois participant creates $1k/$5k exposure but never addresses the threshold doctrine that determines *whether BIPA even reaches the conduct* when the vendor, the consultant, and the cloud are all out of state. A secondary critical gap: BIPA **§ 15(c)** (no-profit / sell-or-trade), which is precisely the hook for the "voiceprints used to train the model" allegation the document quotes from the Otter complaint but never maps to a subsection.

## Missing Perspectives

### The vendor / defense-engineering perspective (how a tool is *built* to stay out of BIPA)
- **What's missing:** The document describes the litigation-favorable configuration ("identity-blind, non-persistent") abstractly but does not surface how vendors actually engineer around BIPA — e.g., Microsoft geofencing Intelliframe out of Illinois (mentioned) but no general treatment of region-gating, on-device processing, or contractual flow-down to the meeting host as the consenting party.
- **Why it matters:** The project's audience is engineers who may *configure or select* these tools, not just consent to them. The defensive-architecture view is directly actionable.
- **Suggested sources:** [Basil AI, "Your Voice Is Being Harvested" (May 2026)](https://basilai.app/articles/2026-05-02-ai-meeting-bots-voiceprint-harvesting-bipa-lawsuits-biometric-privacy.html); the *Basich v. Microsoft* Intelliframe geofencing facts already cited.

## Unaddressed Counterarguments

### Extraterritoriality: BIPA may not reach out-of-state conduct at all (CRITICAL)
- **The document says:** "if a participant is in Illinois, that is a $1,000–$5,000-per-person exposure" — treating Illinois residency/presence as the trigger.
- **The counter-evidence says:** BIPA contains no clear statement of extraterritorial intent and is limited to conduct occurring "primarily and substantially in Illinois"; courts have dismissed BIPA claims where plaintiffs could not show the relevant conduct occurred there, and the analysis turns on *where the collection happened*, not merely on the plaintiff's residence. This is a genuine, frequently-successful defense and a threshold question the document skips.
- **Sources:** [WilmerHale, "Year in Review: 2024 BIPA Litigation Takeaways"](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law/20250219-year-in-review-2024-bipa-litigation-takeaways); [Consumer Financial Services Law Monitor, "Washington Court Finds Illinois' BIPA Does Not Apply Outside the State"](https://www.consumerfinancialserviceslawmonitor.com/2022/10/washington-court-finds-illinois-bipa-does-not-apply-outside-the-state/).
- **Recommendation:** Add. This is the doctrine that decides whether the whole analysis is *live* for a given call. For a cloud meeting where participants dial in from multiple states and the processing happens on out-of-state servers, "primarily and substantially in Illinois" is a real and unsettled fight — and it cuts in the consultant's favor often enough to matter.

### § 15(c) and the AI-training theory (CRITICAL)
- **The document says:** Quotes the Otter complaint's allegation that voiceprints "were later used to train the company's machine-learning models," and maps the claims to § 15(a)/(b)/(d) — but never to § 15(c).
- **The counter-evidence says:** The "used to train the model" allegation is the classic **§ 15(c)** "sell, lease, trade, or otherwise profit" theory; § 15(c) is a distinct subsection with its own (unsettled) "what counts as profiting" caselaw, and the training-on-user-data risk is exactly what § 15(c) litigation targets.
- **Sources:** [Blank Rome, "BIPA Section 15(c) Claims: What Does It Mean to Profit from Biometric Data?"](https://www.blankrome.com/publications/bipa-section-15c-claims-what-does-it-mean-profit-biometric-data).
- **Recommendation:** Add a short § 15(c) note. It completes the subsection map (the doc covers (a),(b),(d) but the training allegation it quotes belongs to (c)) and sharpens the ephemerality analysis: § 15(c) is neither pure retention nor pure collection — it is a *use/transfer* duty that a no-retention design does **not** clearly neutralize if the print is monetized in transit.

## Logical & Reasoning Gaps

- **Gap:** The document asserts § 15(a)'s "possession" predicate shrinks under ephemerality but concedes "an entity that transiently possesses data is arguably still momentarily 'in possession.'" It then lands on "the prudent reading is to publish a policy regardless" without resolving whether the *destruction-schedule* duty has any content when possession is sub-second.
- **Location:** GQ5, § 15(a) bullet.
- **Suggestion:** Tighten: the public-written-policy duty (§ 15(a) first sentence) plausibly survives any momentary possession, while the destruction-*schedule/guidelines* duty (§ 15(a) second sentence) is what genuinely lacks an object under no-retention. Splitting the two halves of § 15(a) would make the "uneven" claim more precise.

- **Gap:** The compliant-mechanism synthesis in GQ3 is presented as the safe path, but does not flag that obtaining per-person written releases *mid-meeting from non-account-holders* is often operationally impossible (the person is already on the call before the tool initializes), which is exactly why the litigation exists. The document gestures at this but doesn't state the practical impossibility plainly.
- **Location:** GQ3 bottom line.
- **Suggestion:** State directly that the only reliable way to satisfy pre-collection written release for surprise participants is to **not collect** (disable speaker-recognition / use identity-blind mode) until releases are in hand — linking back to the GQ2 design choice.

## Temporal Gaps

- **Development:** The Otter motion-to-dismiss hearing (May 20, 2026) has passed with **no ruling found** as of review date.
- **Date:** Hearing 2026-05-20; review 2026-05-22 (and re-confirmed against June 2026 searches).
- **Impact:** The document already flags this correctly as a live/provisional fact. No correction needed — but the reviewer confirms a fresh search still surfaces no ruling, so the `[contested / live docket]` tag is accurate and should remain. A re-check is warranted before publication.
- **Source:** [DocketBird MTD entry](https://www.docketbird.com/court-documents/In-re-Otter-AI-Privacy-Litigation/MOTION-to-Dismiss-and-Memorandum-in-Support-of-filed-by-Otter-ai-Inc-Motion-to-Dismiss-Hearing-set-for-5-20-2026-10-00-AM-in-San-Jose-Courtroom-7-4th-Floor-Responses-due-by-3-6-2026-Replies-due-by-4-3-2026/cand-5:2025-cv-06911-00042).

## Scope Coverage

**Lens guiding questions addressed:**
- GQ1 (§ 15(b) reaches transient voiceprints) — Well covered.
- GQ2 (does diarization create an identifier) — Well covered; the contested split is handled honestly in both directions.
- GQ3 (compliant written release) — Well covered; electronic-signature resolution is a strong find.
- GQ4 (multi-state exposure / PRA map) — Well covered; the table is clear. Minor: extraterritoriality belongs here too.
- GQ5 (§ 15(a) vs § 15(b) ephemerality split) — Well covered; could be sharpened per the logical-gap note.

**Sub-topics within scope but not covered:**
- **Extraterritoriality / "primarily and substantially in Illinois"** — threshold to GQ4, currently absent.
- **§ 15(c) no-profit / AI-training** — completes the subsection map for GQ1/GQ5.
- **Insurance / indemnity** (CGL coverage exclusions for BIPA) — likely out of scope for this lens; do not add.

## Cross-Lens and Cross-Domain Connections

- **Connection to `what-is-a-recording`:** Well drawn already; the document correctly positions § 15(b) as the sharpest instance of that lens's acquisition-survives/retention-falls thesis.
- **Connection to `cross-border-and-ai-act`:** Under-drawn. GDPR treats voiceprints as **special-category biometric data** (Art. 9) requiring explicit consent, and the EU AI Act touches emotion-recognition/biometric categorization — the international mirror of the BIPA written-release question. The document should add a one-line cross-reference deferring this to that lens (it currently does not mention it).
- **Connection to `recording-law`:** The document correctly picks up the layer that lens explicitly deferred. Good. A one-line back-reference confirming "this resolves the BIPA gap flagged at recording-law Finding 4 / Counter-Evidence" would close the loop.

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Extraterritoriality / "primarily and substantially in Illinois" | Counterargument / scope | Add to GQ4 + Counter-Evidence; it is the threshold that decides whether BIPA reaches a multi-state cloud call, and it often favors the defense |
| 2 | § 15(c) no-profit / AI-training theory | Counterargument / scope | Add a short note mapping the "trains its models" allegation to § 15(c); note it is a use/transfer duty not cleanly cured by no-retention |
| 3 | § 15(a) two-halves precision | Logical | Split the public-policy duty from the destruction-schedule duty in GQ5 to make the "uneven" claim exact |
| 4 | Operational impossibility of mid-call written release | Logical | State plainly in GQ3 that surprise-participant pre-collection release is usually impossible, forcing the identity-blind/disable choice |
| 5 | Cross-border one-liner | Cross-lens | Add deferral to `cross-border-and-ai-act` (GDPR Art. 9 / EU AI Act) and a back-reference to `recording-law` |
