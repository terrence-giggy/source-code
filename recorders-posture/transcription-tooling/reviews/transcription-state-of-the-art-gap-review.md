# Gap Review: 2026 State of the Art in Live and Post-Hoc Transcription

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/transcription-tooling/2026-05-22-transcription-state-of-the-art.md`
**Gaps identified:** 9
**Critical gaps:** 3

---

## Summary

The document is among the strongest in the Recorder's Posture domain: it covers all five lens guiding questions with real specificity, flags vendor content consistently, and the hallucination counter-evidence section is genuinely rigorous. Three substantive gaps limit its value for the project's audience. First, **ElevenLabs Scribe v2 (launched January 2026) is entirely absent** — an omission that materially understates the live-streaming tier, where Scribe v2 claims 150 ms TTFT and 98% speaker-label accuracy across 57 languages, with EU zero-retention and HIPAA tiers. Second, the document **treats the EU AI Act as non-existent**, despite an August 2026 enforcement deadline for high-risk AI systems that directly affects how enterprise clients can deploy ambient transcription in employment contexts. Third, **Gladia's Whisper-Zero / Solaria-1** — a hallucination-suppressed Whisper variant claiming 99% hallucination reduction — is absent from the mitigation landscape despite being the most-cited commercial response to Koenecke-style concerns. Lower-priority gaps include missing cost/pricing context, the counterparty-consent backlash trend (documented in a December 2025 NYC Bar Opinion and a 2025 federal class action against Otter.ai), and no engagement with whether the `[start, end, speaker]` provenance pointer proposal under-claims or over-claims relative to what current vendor APIs actually emit.

---

## Missing Perspectives

### ElevenLabs Scribe v2 — Absent from the Tooling Survey (Critical)

- **What's missing:** ElevenLabs launched Scribe v2 Batch (January 9, 2026) and Scribe v2 Realtime (January 6, 2026) — a streaming ASR product with 150 ms claimed latency, 99 languages, automatic diarization with 98% claimed speaker-label accuracy, EU zero-retention mode, SOC 2 / HIPAA tiers, and pricing starting at $0.28/hr. It is a commercially significant entrant in the live-streaming tier.
- **Why it matters:** The document surveys Otter, Fireflies, Granola, Read.ai, Microsoft Copilot, AssemblyAI, Deepgram, Whisper, Parakeet, Apple Intelligence, Google Recorder, and Cluely — but omits the most prominent new entrant in the streaming-ASR market between the document's conceptual preparation and its writing date. A senior practitioner choosing a 2026 stack will encounter Scribe v2 immediately. The streaming-latency section cites only Lightning ASR's 295 ms claim as a data point; Scribe v2's 150 ms claim is the one most widely cited in practitioner contexts.
- **Suggested sources:**
  - [ElevenLabs Scribe v2 Realtime product page](https://elevenlabs.io/realtime-speech-to-text) — vendor content
  - [ElevenLabs: Introducing Scribe v2 Realtime blog](https://elevenlabs.io/blog/introducing-scribe-v2-realtime) — vendor content
  - [Artificial Analysis: ElevenLabs STT benchmarks](https://artificialanalysis.ai/speech-to-text/models/elevenlabs) — third-party benchmark

### EU AI Act August 2026 Enforcement — Absent from Data-Handling Section (Critical)

- **What's missing:** August 2, 2026 is the binding enforcement date for EU AI Act Articles 9–17 (provider requirements) and Article 26 (deployer requirements) for high-risk AI systems. AI tools used for "monitoring of workers" are classified as high-risk, requiring worker notification, documented human oversight mechanisms, and Fundamental Rights Impact Assessments. Meeting-transcription tools used in employment contexts — including ambient AI notetakers — may fall into this category. Enterprise deployers face a six-month automated-log retention obligation and must treat August 2026 as the operative deadline (a proposed extension to 2027 has not been enacted into law as of writing).
- **Why it matters:** The document's data-handling section discusses GDPR, SOC 2, and HIPAA for each vendor but makes no reference to the EU AI Act — a live regulatory instrument with an enforcement date during the document's relevance window. For the project's audience (senior engineers serving enterprise clients), this is an operational blind spot. The Recording Law lens (a sister document) covers GDPR but does not cover the EU AI Act either, making this a domain-level gap.
- **Suggested sources:**
  - [EU AI Act high-level summary — artificialintelligenceact.eu](https://artificialintelligenceact.eu/high-level-summary/)
  - [Article 26 deployer obligations — artificialintelligenceact.eu](https://artificialintelligenceact.eu/article/26/)
  - [secureprivacy.ai: EU AI Act 2026 compliance for enterprises](https://secureprivacy.ai/blog/eu-ai-act-2026-compliance)
  - [GDPR Advisor: GDPR Compliance for Voice-to-Text Services](https://www.gdpr-advisor.com/gdpr-compliance-for-voice-to-text-services-and-transcription-platforms/)

### Gladia Whisper-Zero / Solaria-1 — Absent from Hallucination Mitigation Landscape

- **What's missing:** Gladia's Whisper-Zero (rebranded as Solaria-1) is a commercially deployed, hallucination-suppressed ASR system that Gladia markets as removing 99% of Whisper hallucinations through a "validation ensemble at each processing step." It is explicitly positioned as the commercial response to the Koenecke-style hallucination literature. The document mentions CrisperWhisper and Calm-Whisper as mitigation research but omits Gladia's product, which is the most-cited commercial offering in the space.
- **Why it matters:** The counter-evidence section concludes that the hallucination defense "is not a better model, it's a discipline of audit." That conclusion may need qualification if validated commercial systems demonstrably suppress hallucination at the pipeline level. The claim stands if Gladia's 99% reduction figure is vendor-only; it requires revision if independent benchmarks validate the reduction. The document's framing of hallucination as an inescapable reality that can only be managed through provenance audits may be overstated.
- **Suggested sources:**
  - [Gladia: Introducing Whisper-Zero](https://www.gladia.io/blog/introducing-whisper-zero) — vendor content
  - [Scaleway press release on Whisper-Zero](https://www-uploads.scaleway.com/ai_PUSLSE_PR_Whisper_Zero_37113bf7b2.pdf) — secondary
  - [Best Whisper alternatives for 2026 — Gladia](https://www.gladia.io/blog/best-whisper-alternatives-2026) — vendor content (flagged)

---

## Unaddressed Counterarguments

### The Provenance-Pointer Architecture May Be Practically Unusable

- **The document says:** "every Stage 2 extracted fact carries a pointer to the `[start, end, speaker]` tuple in Stage 1, so a human reviewer can audit 'did this person actually say that?' without re-listening to the entire meeting." This is presented as the principal defense against pipeline hallucination risk.
- **The counter-evidence says:** The document does not engage with whether practitioners will actually use these pointers at review time. The broader UX/compliance literature on "human in the loop" systems documents persistent audit-bypass — reviewers accept AI output at face value even when source links exist (sometimes called "automation bias"). The provenance-pointer architecture is sound as engineering design; the behavioral assumption that reviewers will follow those pointers on high-stakes claims is an unstated dependency that the document treats as given.
- **Sources:** The EU AI Act Article 26 obligations (human oversight requirements) and the behavioral economics literature on automation bias both bear on this — no specific URL located for the behavioral point in this research pass.
- **Recommendation:** Acknowledge the assumption explicitly. The Implications section could add one sentence noting that provenance pointers are a necessary condition for auditability, not a sufficient one — the discipline of following them must be proceduralized, not assumed.

### The AI Notetaker Counterparty Backlash Trend Is Absent

- **The document says:** Meeting-copilot products are a real risk category (Cluely), and vendors differ in what they do with data. The document correctly covers the practitioner's data-posture choices.
- **The counter-evidence says:** The document does not address the documented enterprise shift away from visible-bot AI notetakers due to client refusals. By late 2025, a measurable "bot backlash" had emerged: management interviewees becoming guarded, counterparties objecting, and some enterprise policies prohibiting visible AI bots. A December 2025 New York City Bar Association Formal Opinion (2025-6) explicitly warned that AI notetakers without strict client consent risk violating confidentiality and privilege obligations. A consolidated federal class action was filed in August 2025 against Otter.ai (In re Otter.AI Privacy Litigation, Case No. 5:25-cv-06911). These are practitioner-relevant developments that alter the framing of the build-vs-buy discussion.
- **Sources:**
  - [UMEVO: The Bot Backlash — Why Clients Refuse Meetings with AI Notetaker Bots](https://www.umevo.ai/blogs/ume-all-posts/the-bot-backlash-why-clients-refuse-meetings-with-ai-notetaker-bots)
  - [reworked.co: Your AI Notetaker May Already Be Breaking the Law](https://www.reworked.co/digital-workplace/lawsuit-ai-notetaker-liability-risk-management/)
  - [2Civility: When AI Notetakers Enter Your Client Meetings — Ethical Duties for Lawyers](https://www.2civility.org/when-ai-notetakers-enter-your-client-meetings-ethical-duties-and-risks-for-lawyers/)
  - [hrexecutive.com: That AI notetaker could be your next compliance problem](https://hrexecutive.com/a-lawsuit-over-ai-notetakers-should-be-on-every-hr-leaders-radar/)
- **Recommendation:** Add a brief finding to Section 4 (Hard Cases) or Section 3 (Data-Handling) noting the bot-backlash dynamic, the NYC Bar Opinion, and the Otter class action as additional practitioner context. The Recording Law lens presumably covers the wiretap angle; this lens should cover the relationship-risk and professional-ethics angle as a practical constraint on tool choice.

---

## Logical & Reasoning Gaps

### The "Solved-Enough Problem" Framing Assumes English-First Counterparties

- **Gap:** The Implications section leads with "the transcription layer is now a solved-enough problem to commit to a stack." This claim is robustly supported for English-first, American-accent counterparties. The document itself documents in Section 4 that Whisper distil-large-v3 drops five rank positions on AfriSpeech, and notes a "twofold increase in WER for AAVE relative to Standard American English." The "solved-enough" conclusion should be explicitly scoped to the linguistic/accent profile of the practitioner's counterparty base — it is not globally true.
- **Location:** Implications, paragraph 1.
- **Suggestion:** Add a one-sentence qualifier: "This assessment holds for standard American and British English; for practitioners with a materially non-English or heavily accented counterparty base, the 'solved-enough' threshold has not been reached with current open-weights tooling."

### Pricing / Cost Is Entirely Absent

- **Gap:** The document surveys the accuracy and privacy postures of every major vendor but provides no pricing context — not even order-of-magnitude figures. For a senior practitioner making a build-vs-buy decision, cost is a real variable. The leaderboard section shows Cohere Labs Transcribe at 5.42% mean WER but provides no pricing; Deepgram Nova-3 is surveyed for accuracy and data-handling but not cost. AssemblyAI, Otter, and Fireflies pricing is similarly absent. ElevenLabs Scribe v2, had it been covered, would add the data point of $0.28/hr. The omission makes the build-vs-buy Implications section harder to act on.
- **Location:** Sections 1 and 3; Implications.
- **Suggestion:** Add a brief pricing row to the Section 3 vendor table (or a footnote), citing the vendor's publicly listed rate for the relevant tier, tagged as vendor content. Order-of-magnitude accuracy (e.g., "$0.25–$0.50/hr for streaming; free tier available but trains on your data") is sufficient for the project's purpose.

---

## Temporal Gaps

### ElevenLabs Scribe v2 Realtime — Launched January 2026, Not Covered

- **Development:** ElevenLabs launched Scribe v2 Realtime (January 6, 2026) and Scribe v2 Batch (January 9, 2026), both featuring claimed 150 ms streaming latency, 90+ language support, diarization with 98% claimed speaker-label accuracy, EU zero-retention mode, and pricing from $0.28/hr. The product is widely cited in 2026 practitioner roundups as a top-tier streaming ASR option.
- **Date:** January 2026 (within the document's nominal scope).
- **Impact:** The document's streaming-ASR latency discussion cites only "Lightning ASR" at 295 ms. Scribe v2's 150 ms claim (from ElevenLabs' own benchmarks, vendor content) is the figure most frequently cited in practitioner discussions and would either sharpen or complicate the TTFT analysis.
- **Source:** [ElevenLabs: Introducing Scribe v2 Realtime](https://elevenlabs.io/blog/introducing-scribe-v2-realtime)

### Otter.ai Federal Class Action — Filed August 2025, Not Mentioned

- **Development:** In re Otter.AI Privacy Litigation (Case No. 5:25-cv-06911) was filed in the Northern District of California in August 2025, alleging Otter violated federal wiretap law by recording non-users and using transcripts for ML training without universal consent.
- **Date:** August 2025.
- **Impact:** The document covers Otter's disclosed privacy posture but does not note the litigation, which is directly relevant to the "note the careful split between Otter's own training and its providers' training" observation in Section 3. The litigation is the substantive consequence of exactly that split.
- **Source:** [reworked.co: Your AI Notetaker May Already Be Breaking the Law](https://www.reworked.co/digital-workplace/lawsuit-ai-notetaker-liability-risk-management/)

### NYC Bar Association Opinion 2025-6 — December 2025, Not Mentioned

- **Development:** On December 22, 2025, the New York City Bar Association issued Formal Opinion 2025-6, warning lawyers that using AI notetakers without strict client consent and data safeguards risks violating Model Rules 1.6 (confidentiality) and 5.3 (supervision of non-lawyers). This is directly relevant to the Implications' "attorney-client-adjacent concerns" framing.
- **Date:** December 22, 2025.
- **Impact:** The Recording Law lens (sister document) presumably covers consent law; but the NYC Bar Opinion speaks specifically to the tooling-choice decision, not just to consent. The Implications section's "a practitioner whose clients are subject to... attorney-client-adjacent concerns" should reference this opinion.
- **Source:** [2Civility: When AI Notetakers Enter Your Client Meetings](https://www.2civility.org/when-ai-notetakers-enter-your-client-meetings-ethical-duties-and-risks-for-lawyers/)

---

## Scope Coverage

**Lens guiding questions addressed:**

1. **What is the current state-of-the-art for live transcription in 2026?** — Well covered for Whisper family, Parakeet, open leaderboard. Partially covered for commercial cloud (AssemblyAI, Deepgram present; ElevenLabs Scribe v2 absent). Meeting-copilot products covered.
2. **What are the latency, accuracy, and security trade-offs between cloud and local transcription?** — Well covered. The lab-vs-real WER gap and cloud/local audit-story contrast are among the document's strongest sections.
3. **What data-handling postures do major vendors disclose?** — Well covered. The vendor table in Section 3 is the strongest practitioner artifact in the document. EU AI Act compliance layer is absent.
4. **How well does current transcription tooling handle multi-speaker, technical-vocabulary, accented speech?** — Well covered for diarization and accented speech; technical-vocabulary section is somewhat thinner (one paragraph with two supporting papers).
5. **What does a clean transcription-to-structured-artifact pipeline look like in practice?** — Well covered. The two-stage architecture in Section 5 is specific and actionable.

**Sub-topics within scope but not covered:**

- **Pricing / cost-per-hour** — Relevant to the build-vs-buy decision; absent from the vendor survey and the Implications.
- **Integration / API ergonomics** — The document covers what tools *do* and what they disclose; it does not cover what it is like to integrate them (SDKs, language support, streaming protocol, latency in practice vs. spec). For a senior engineer making a toolchain decision, this is a meaningful gap.
- **On-premise deployment options** — The document covers local (whisper.cpp, WhisperX) and cloud; it does not cover on-premise commercial options (Speechmatics on-prem, self-hosted Deepgram, or enterprise Docker images), which are the relevant tier for GDPR-strict European enterprise clients.

---

## Cross-Lens and Cross-Domain Connections

- **Connection to Recording Law lens:** The NYC Bar Opinion 2025-6 and the Otter class action sit at the intersection of this lens (tooling choice) and the Recording Law lens (consent and litigation posture). The current document's Implications correctly points toward the Recording Law lens but does not surface the most recent legal developments that affect *how* the tooling choice maps to legal posture.
- **Connection to Two-Phase Bridge lens:** The Section 5 pipeline maps cleanly onto the Two-Phase Bridge lens architecture. The document appropriately defers PARSE analysis to the Two-Phase Bridge lens. One additional connection worth drawing: PARSE's schema-reflection-based validation mechanism is analogous to the "validator-driven retry" pattern cited in Section 5 for structured-output reliability — this connection is implicit but not surfaced.
- **Connection to Knowledge Front / Karpathy lens:** The document's Implications cite the "Karpathy-flavored discipline" of pinning model versions and treating transcripts as citable artifacts. The Knowledge Front lens (LLM Wiki thesis) is the natural home for why a pinned-version, citable-artifact discipline matters at the corpus level — cross-referencing that connection would strengthen both documents.
- **Connection to Tradecraft (elicitation) lens:** The diarization failure rate finding (1 in 5 seconds mis-attributed) is directly relevant to the elicitation lens's concern with who said what. A structured elicitation workflow that relies on "Speaker A said X" extracted from a diarized transcript inherits a ~20% speaker-attribution error rate on AMI-style audio. This connection is not drawn explicitly in either document.

---

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | ElevenLabs Scribe v2 entirely absent from tooling survey and streaming-latency analysis | Temporal / Scope | Add Scribe v2 (Batch and Realtime) to Section 1 vendor survey and update Section 2 TTFT discussion with the 150 ms vendor claim, tagged vendor content. Add to Section 3 vendor table with data-handling disclosures. |
| 2 | EU AI Act August 2026 high-risk enforcement absent from data-handling and Implications | Missing perspective | Add a paragraph to Section 3 (or a subsection after the vendor table) covering the August 2026 enforcement date, the worker-monitoring high-risk classification, and the deployer obligation to notify affected workers. Flag as potentially affecting enterprise meeting-transcription deployments. |
| 3 | Gladia Whisper-Zero / Solaria-1 absent from hallucination-mitigation landscape | Scope / Counterargument | Add Gladia's commercially deployed hallucination-suppression approach to Counter-Evidence §1, noting the 99% reduction claim, flagging it as vendor content, and noting the absence of independent benchmark verification for that claim. Revise the conclusion that "the defense is not a better model, it's a discipline of audit" to acknowledge that the claim may be qualified if commercial suppression systems are independently validated. |
| 4 | Otter.ai class action (August 2025) and NYC Bar Opinion 2025-6 (December 2025) absent | Temporal | Add to Section 3 Otter row (class action) and to Implications "attorney-client-adjacent" paragraph (NYC Bar Opinion). These are the live enforcement consequences of the data-handling gaps the document already identifies. |
| 5 | Pricing entirely absent from vendor survey and build-vs-buy Implications | Logical gap / Scope | Add an order-of-magnitude pricing column to the Section 3 vendor table, sourced from each vendor's public pricing page, tagged vendor content. |
