# The Recorder's Posture: Transcription & Tooling: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed; 16 corrections applied in Phase 3.5

---

## Key Findings

### 1. What is the current state-of-the-art for live transcription in 2026?

The open-source frontier has effectively caught commercial cloud on accuracy. NVIDIA Parakeet TDT-0.6B-v2 leads the open leaderboard at ~6.05% mean WER; the top commercial entrants (Cohere Labs Transcribe at 5.42%, IBM Granite-Speech-4.0 at 5.52%, NVIDIA Canary-Qwen-2.5B at 5.63%) cluster within one WER point of it. Whisper large-v3 (7.44% mean WER, 1.55B parameters) remains the multilingual default and the engine behind most practitioner local stacks (whisper.cpp, faster-whisper, WhisperX). Conformer-encoder + TDT-decoder architectures average 3.77× faster than Whisper-based alternatives on equivalent hardware — a meaningful shift in the build-vs-buy calculus that was not true eighteen months ago.

The meeting-copilot product tier (Otter, Fireflies, Granola, Read.ai, Microsoft 365 Copilot) sits above the raw ASR layer and offers diarization, summarization, and structured notes as the bundled product. Granola's architecture (local audio capture + Deepgram/Assembly as transcription sub-processors + local desktop app) is the most privacy-conservative cloud-assisted product documented. Microsoft 365 Copilot is the only product in this tier with formal EU Data Boundary commitments, though the January 2026 addition of Anthropic as a subprocessor explicitly falls outside that boundary.

One entrant that the research document entirely missed: ElevenLabs Scribe v2 Realtime (January 2026, 150 ms claimed TTFT, 57-language diarization, EU zero-retention mode). Its absence is flagged by the gap review as a critical omission in the streaming-latency tier. The synthesis carries that flag forward: the streaming-ASR competitive landscape as of May 2026 includes Scribe v2 as a top-cited practitioner option, and any tooling-selection decision should evaluate it alongside Deepgram Nova-3 and AssemblyAI Universal-2 before committing to a stack.

*Primary document: `2026-05-22-transcription-state-of-the-art.md`, Sections 1 and 2.*

---

### 2. What are the latency, accuracy, and security trade-offs between cloud and local transcription?

**Latency.** The operative practitioner metric is time-to-first-token (TTFT) — the delay from a spoken word to a transcribed token appearing. The documented lower bound for optimized on-device streaming ASR is "well under 0.7 seconds" with audio accumulation dominating inference compute. Lightning ASR claims 295 ms TTFT. ElevenLabs Scribe v2 claims 150 ms (not covered in the research document; flagged as gap). The ITU-T G.114 interactive-voice threshold of 250 ms one-way is the practitioner reference point — at or below that threshold, transcription feels live. Local whisper.cpp with Metal achieves approximately 10× real-time on Apple Silicon large-v3 (post-hoc, not streaming); batch is faster but not the relevant mode for live intake.

**The lab-to-meeting accuracy gap is the single most operationally important finding in this lens.** Whisper large-v3's published WER spans from 2.01% (LibriSpeech clean) to 15.95% (AMI meeting audio) on the same model. That nearly eight-fold gap between curated read-speech and conversational meeting audio is the honest baseline for a consulting practitioner. Vendor benchmark claims consistently reflect the LibriSpeech-clean end of that range. Deepgram Nova-3 is the clearest documented case: 5.26% vendor-published batch WER vs. approximately 18.3% on third-party Artificial Analysis measurement — a 3.5× multiplier between vendor-controlled and independent evaluation.

**Cloud vs. local accuracy.** The gap has compressed to under 1 WER point between the best open model (Parakeet, ~6.05%) and the best commercial API (Cohere Labs Transcribe, 5.42%). The historical argument that "cloud is significantly more accurate" is no longer well-supported on English meeting audio benchmarks. The remaining cloud advantage is in multilingual tracks and long-form audio; the remaining local advantage is in data-handling posture.

**Cloud vs. local security.** These are audit stories, not accuracy differences. Local: "the audio never left our infrastructure." Cloud: "the audio went to provider X, SOC 2 Type 2, DPA Y, region Z, retention period W." Both are defensible; they answer different questions in different forums. The choice is which audit story fits the engagement's confidentiality exposure.

*Primary document: `2026-05-22-transcription-state-of-the-art.md`, Section 2.*

---

### 3. What data-handling postures do major vendors disclose?

The research document produced the most actionable practitioner artifact in this domain: a vendor-by-vendor table of actual disclosed postures (not marketing), covering storage location, default retention, model-training scope, and compliance certifications. Key findings from that table:

- **Otter.ai** stores in AWS S3 US West, auto-purges trash after 30 days, and trains on de-identified data. The careful language — "no customer data used to train our AI Service Provider(s)' models" — leaves Otter's own training scope quietly unaddressed. A consolidated federal class action (In re Otter.AI Privacy Litigation, 5:25-cv-06911, filed August 2025) is the live enforcement consequence of exactly that disclosed scope. The research document does not mention this litigation; it is flagged as a critical gap.
- **Fireflies.ai** claims zero-data-retention with all vendors and partners (contractual prohibition on post-processing retention) and does not train on customer data by default. Cloud provider and region are not publicly disclosed — an opaque point that the document correctly surfaces.
- **Granola** is the most transparent about its actual posture: trains on anonymized data with opt-out, enterprise off by default, uses Deepgram and Assembly as named transcription sub-processors. The iOS app uses temporarily cached audio (vs. no audio storage at all on macOS/Windows) — a material distinction between platforms not obvious from the marketing.
- **AssemblyAI** free tier cannot opt out of model training; paid tier opt-out is forward-looking only (not retroactive). The data-retention documentation URLs were returning 404 as of review date — a source-quality flag that limits confidence in the current posture.
- **Microsoft 365 Copilot** is the only product with formal EU Data Boundary commitments for EU customers. The Anthropic subprocessor addition (January 7, 2026) is explicitly out-of-scope for that boundary — the kind of footnote-grade disclosure that matters in enterprise contract negotiations.
- **Apple Intelligence / PCC** offers the strongest architectural commitment: stateless computation enforced by Secure Enclave key rotation, with published software images available for independent security research within 90 days. Routing of specific transcription features between on-device and PCC tiers is not fully documented.

The pattern the document identifies holds: "zero data retention" claims almost always have a footnote (streaming-only, or vendors-only, or contingent on opt-out), and "we don't train on customer data" claims almost always have a careful scope boundary between own models and provider models, or between default and enterprise tiers. Reading the DPA and subprocessor list, not the marketing, is the operative discipline.

**Critical gap not in the research document:** The EU AI Act Articles 9–17 and 26 enforcement date is August 2, 2026. Meeting-transcription tools used in employment contexts may be classified as high-risk "worker monitoring" AI under that framework, requiring notification, documented human oversight mechanisms, and Fundamental Rights Impact Assessments. Enterprise deployers in EU member states have a live deadline six months from the document date. Neither the research document nor the sister Recording Law lens addresses this. The synthesis carries it forward as an unresolved gap that affects the document's Implications section for enterprise clients.

*Primary document: `2026-05-22-transcription-state-of-the-art.md`, Section 3; gap review.*

---

### 4. How well does current transcription tooling handle multi-speaker, technical vocabulary, and accented speech?

**Multi-speaker diarization.** pyannote 3.1 is the open-source reference. Its published DER on AMI meeting audio (headset mix, no forgiveness collar, including overlapped speech) is 18.8% — roughly one in five seconds of meeting audio is attributed to the wrong speaker. AVA-AVD-style crosstalk pushes DER to 50%. A recent DIHARD-III system pushed DER to 14.49% at state-of-the-art. The DISPLACE 2024 challenge top system achieved 21.27% DER. These numbers use strict evaluation conventions; historical vendor-published diarization claims use softer conventions and are not directly comparable.

The practical takeaway the document names explicitly: assume the diarized transcript misattributes approximately one in four to five seconds in non-trivial meeting audio, and have a posture about that. Commercial diarizers (Otter, Fireflies, AssemblyAI) do not publish DER numbers at pyannote model card rigor and cannot be compared directly.

**Technical vocabulary.** Whisper out-of-the-box degrades substantially on domain-specific terminology. A Korean telemedicine fine-tuning study found significant WER reduction from fine-tuning for both doctors and patients; an English medical ASR study documented consistent failures on complex medical terminology. The vendor response — keyterm prompting in Deepgram Nova-3, custom vocabularies in AssemblyAI Universal-2 — is the current practitioner path. Any specialty-domain transcription should be treated as requiring a custom vocabulary or fine-tune step before relying on the output for structured extraction.

**Accented speech.** Two well-supported findings from distinct literature streams:

1. Koenecke et al. 2020 (PNAS) found an average WER of 0.35 for Black speakers versus 0.19 for white speakers across five commercial ASR systems (Amazon, Apple, Google, IBM, Microsoft) — approximately 1.84× higher. [reported — primary PNAS; full text not directly extracted]
2. Zheng 2025 (Hugging Face community evaluation) found that Whisper distil-large-v3 drops five rank positions on AfriSpeech out-of-distribution African accents relative to its Open ASR Leaderboard ranking — distillation magnifies the underrepresented-accent gap. [verified — methodology and ranking tables confirmed in source]

These findings bracket the scope of the document's "solved-enough problem" claim in Implications. Multilingual full-size Whisper variants generalize better to underrepresented accents than English-only distilled variants; the "solved-enough" threshold applies to standard American and British English and should not be extended to practitioners with a materially non-English or heavily accented counterparty base.

*Primary document: `2026-05-22-transcription-state-of-the-art.md`, Section 4.*

---

### 5. What does a clean transcription-to-structured-artifact pipeline look like in practice?

The cleanest 2026 pattern is two-stage, and the document's framing of this is the lens's load-bearing architectural recommendation:

**Stage 1: Audio → time-aligned transcript with speaker labels.**
Streaming or batch ASR → VAD chunking (Silero VAD or whisper.cpp built-in) to bound segment length and suppress silence-induced hallucination → word-level forced alignment (wav2vec2 in the WhisperX recipe) → pyannote 3.1 diarization or vendor equivalent.
Output: a JSON/JSONL artifact with `[start, end, speaker, text]` tuples.

**Stage 2: Structured transcript → typed artifact.**
LLM extraction over the transcript under schema-constrained decoding (JSON Schema, Pydantic, or provider-side structured output mode). For a Sextant Discovery funnel: actor, role, problem statement, constraint, success criterion — produced under a published schema.

**Reliability story for Stage 2, after Phase 3.5 correction.** JSON mode guarantees syntactic validity, not semantic correctness. Prompt-only JSON extraction fails parsing 5–20% of the time depending on schema complexity. With proper provider-side JSON mode or schema enforcement, parse failures drop to sub-1% (not "below 0.1%" — that was the pre-correction figure; the Pramanik source says sub-1%, with specific implementations like OpenAI Structured Outputs claiming below 0.1% as a tighter but implementation-specific claim). The remaining failure modes are semantic: well-typed output that is wrong about the content. Recovery patterns include schema chunking, self-correction loops, and validator-driven retry.

**The provenance pointer is the load-bearing recommendation.** Every Stage 2 extracted fact must carry a pointer to the `[start, end, speaker]` tuple in Stage 1. This is what makes the pipeline auditable: a human reviewer can verify "did this person actually say that?" without re-listening to the entire meeting. The hallucination literature — specifically Koenecke et al. FAccT 2024 — documents exactly the failure mode this defends against: a 1% hallucination rate on an hour-long meeting produces roughly six lines of fabricated transcript on average, and a downstream LLM extractor cannot distinguish fabricated from real.

*Primary document: `2026-05-22-transcription-state-of-the-art.md`, Section 5.*

---

## Cross-Cutting Patterns

### Pattern 1: The Lab-to-Production Gap Is Structural, Not Incidental

Every accuracy claim in this lens exhibits the same structure: a number achieved under controlled conditions (LibriSpeech clean, read speech, native accent, low-noise) and a number achieved under meeting conditions (AMI, conversational, overlapped, accented, technical vocabulary). The gap is not vendor failure or benchmark gaming — it reflects the fundamental difference between the training-data distribution and the deployment distribution.

- **Evidence:** Whisper large-v3 LibriSpeech clean (2.01%) vs. AMI (15.95%) [verified against model card]; Deepgram Nova-3 vendor-published (5.26%) vs. third-party Artificial Analysis (~18.3%) [reported]; pyannote 3.1 VoxConverse (11.3% DER) vs. AVA-AVD (50.0% DER) [verified against model card]; Whisper distil-large-v3 drops five rank positions on AfriSpeech vs. Open ASR Leaderboard [verified — Zheng 2025].
- **Confidence:** High — the pattern is consistent across ASR and diarization, across open and commercial models, and is documented by both the primary research literature and vendor engineering blogs. The AssemblyAI "WER is Broken" piece [reported — vendor content] confirms the same mechanism from the vendor's own analysis.
- **Counter-evidence:** The gap may narrow as training data becomes more representative (Parakeet's training data includes more diverse speech than early Whisper corpora). The direction of travel is toward smaller gaps; the current gap is the documented 2026 reality, not a permanent ceiling.

---

### Pattern 2: Disclosure Culture Varies Materially Across Vendors

The vendor privacy table in Section 3 of the research document reveals that the gap between vendors is not primarily in accuracy or latency — it is in the specificity and honesty of their data-handling disclosures. Granola's "we train on anonymized data with opt-out; enterprise is off by default" is a clear, testable claim with a named mechanism. Otter's "no customer data used to train our AI Service Provider(s)' models" leaves Otter's own training scope unaddressed with careful language. Microsoft's formal EU Data Boundary commitments with a named subprocessor carve-out (Anthropic, January 2026) represent a different kind of disclosure: contractually enforceable, footnote-level, consequential in enterprise negotiations.

- **Evidence:** Vendor table [Section 3, verified for Granola, Microsoft, Fireflies; reported with noted limitations for Otter, Read.ai, AssemblyAI].
- **Confidence:** Medium — the pattern is documented in what vendors chose to disclose publicly; what they actually do with data under their DPAs may differ from what is publicly stated.
- **Counter-evidence:** Disclosed posture is not necessarily actual posture. The In re Otter.AI Privacy Litigation (August 2025) is a direct challenge to the gap between Otter's disclosed posture and its alleged actual practice. Treating a vendor's published privacy page as a reliable guide to actual data handling requires trusting that the legal exposure of inaccurate disclosure is sufficient deterrent — a judgment that enterprise clients should make with a DPA review, not a marketing page review.

---

### Pattern 3: The "Defense Is Audit Discipline, Not a Better Model" Thesis — With a Qualification

The document's counter-evidence section concludes: "the defense is not a better model, it's a discipline of audit." This thesis — that provenance pointers and human review are the reliable defense against hallucination, while model improvements are unreliable — is well-supported by the Koenecke FAccT 2024 literature and the AP investigation into Nabla's deployment across 40 health systems.

The qualification that the gap review surfaced and the synthesis carries forward: Gladia's Whisper-Zero (commercially rebranded as Solaria-1) claims 99% hallucination reduction through a "validation ensemble at each processing step." This is a vendor claim without independent benchmark validation as of the research window. If it is independently validated, the thesis requires revision: the defense might be *both* a better model *and* audit discipline, at which point the audit burden decreases. If it is not validated, the thesis stands.

- **Evidence for thesis:** Koenecke et al. FAccT 2024 [reported — abstract verified]; AP investigation via Fortune (October 2024) [reported — journalism]; Calm-Whisper and Listen-Like-a-Teacher mitigation research confirms the failure mode while showing partial reduction, not elimination [reported].
- **Evidence against thesis:** Gladia Whisper-Zero/Solaria-1 99% reduction claim [absent from research document — vendor content, unverified by independent benchmark].
- **Confidence:** Medium — the thesis is well-supported against the documented 2024–2025 literature. Its status against the 2026 commercial mitigation landscape is uncertain because that landscape was not researched.

---

### Pattern 4: The Two-Stage Architecture Recurs Across the Domain

The two-stage transcription pipeline (audio → time-aligned transcript with diarization; transcript → structured artifact) is the same principle the Two-Phase Bridge lens explores at the LLM-extraction layer (reason freely first, then structure). The connection is noted in the gap review and explicit in the research document's Implications. At the tooling layer, the principle maps onto: Stage 1 is the raw-capture phase (don't structure too early — keep timing, speaker, and word-level alignment intact); Stage 2 is the structured-extraction phase (impose schema, enforce types, validate output).

The PARSE literature (arXiv:2510.08623) that the Two-Phase Bridge lens covers uses a schema-reflection-based validation mechanism that is architecturally analogous to the validator-driven retry pattern in Stage 2 of this pipeline. The connection is implicit but not surfaced in either document — it is flagged here as a cross-lens pattern worth making explicit in domain synthesis.

- **Evidence:** Section 5 of research document [verified — architectural description with specific tool recommendations]; gap review cross-lens connection note.
- **Confidence:** High as a structural observation; medium as to whether the connection to PARSE is analytically load-bearing.

---

## Contested Findings

### The "Solved-Enough Problem" Claim

**The evidence says:** Open-weights Whisper, Parakeet, and pyannote in 2026 achieve the 6–8% mean WER / 11–22% DER range. A competent senior engineer can stand up a local audio-to-transcript pipeline in an afternoon. The bottleneck is no longer accuracy in lab conditions — it is posture toward failure modes.

**The counter-evidence says:** "Solved-enough" depends on who your counterparty is. Whisper distil-large-v3 drops five rank positions on AfriSpeech. AAVE WER is approximately 1.84× higher than standard American English across commercial recognizers (Koenecke 2020). The document's own Section 4 evidence constrains the scope of its Implications claim.

**Review findings:** The gap review identified this as a logical gap and recommended a one-sentence qualifier in the Implications section: the "solved-enough" assessment holds for standard American and British English; it does not hold for practitioners with a materially non-English or heavily accented counterparty base. The correction was noted but not applied to the research document in Phase 3.5 (deferred to synthesis).

**Assessment:** The thesis stands with explicit scope: "solved-enough for standard American and British English, for a practitioner whose counterparties are predominantly in that accent range." The synthesis carries the qualifier explicitly. For international consulting practices or practices serving linguistically diverse clients, the open-weights tooling is not yet at the "solved-enough" threshold without additional fine-tuning or accent-aware model selection.

---

### The Provenance-Pointer Architecture — Necessary Condition or Sufficient Condition?

**The evidence says:** Every Stage 2 extracted fact carrying a `[start, end, speaker]` pointer to Stage 1 is what defends against the "the model invented this" objection. The document presents this as the principal defense.

**The counter-evidence says:** The gap review raises the automation-bias objection: the behavioral economics literature documents persistent audit-bypass even when provenance links exist — reviewers accept AI output at face value. Provenance pointers are a necessary condition for auditability; the discipline of following them is an unstated dependency that must be proceduralized, not assumed.

**Review findings:** Gap review explicitly flags this as an unaddressed counterargument. No specific source located for the behavioral claim in the research pass; EU AI Act Article 26 human-oversight obligations are cited as a regulatory analog.

**Assessment:** The provenance-pointer architecture is the correct engineering recommendation. The synthesis adds the behavioral qualification: the architecture is a necessary condition for auditability in principle; it is not sufficient unless the review discipline is explicitly built into the engagement workflow. For a practitioner using this pipeline in a consulting intake context, "keep the pointers" is the engineering step; "review the pointers on high-stakes extracted claims" is the process step. Both are required.

---

## Actionable Takeaways

These are addressed to the project's audience: senior developers moving into consulting and agent-management roles who handle live client intake.

**1. Commit to a stack; know its failure modes by number.** The transcription layer is ready to commit to in 2026 for standard English. Pick one: whisper.cpp + pyannote locally, or a cloud provider (Deepgram Nova-3, AssemblyAI Universal-2, ElevenLabs Scribe v2) with a clear data-handling posture matched to your engagement. The failure modes are not hypothetical — they are quantified: ~1% hallucination rate, ~18.8% DER on AMI audio, 5–20% unguided JSON extraction failure. Know the numbers before the client asks.

**2. Pin the model version.** Log the model version alongside every transcript. This is the engineering analog of a journalist's contemporaneous-notes posture: the transcript is a citable artifact. If a fact from a meeting is disputed six months later, "Whisper large-v3, May 2026, local inference via whisper.cpp v1.8.4" is a defensible chain of custody. "Our AI transcription tool" is not.

**3. Emit `[start, end, speaker]` tuples as your Stage 1 output and preserve them through Stage 2.** Every structured fact extracted in Stage 2 must carry a pointer back to its Stage 1 source tuple. This is the technical mechanism that makes the pipeline auditable. Schema-constrained decoding reduces syntactic parse failures to sub-1%; it does not address semantic correctness. The human review step that follows must use those pointers — build the review step into the workflow, not as an optional audit but as the closing gate before any extracted fact enters a downstream planning system.

**4. Read the DPA, not the marketing page.** The vendor table in this lens is a starting point. Before committing to any cloud transcription product for a client engagement, read the actual data processing agreement and subprocessor list. Key questions: Is audio retained? For how long? Who are the transcription sub-processors? Does the free tier train on your data? What is the opt-out mechanism and is it retroactive? Otter, Fireflies, Granola, and AssemblyAI all have material differences in these answers that the marketing pages do not surface.

**5. Treat non-standard-English counterparties as a different tooling problem.** For clients with AAVE speakers, non-native English speakers, or non-English primary counterparties: the open-weights leaderboard numbers do not apply to your use case. Expect measurably higher WER and plan for it: vocabulary prompting, fine-tuning, or a multilingual model variant selected specifically for your counterparty's accent profile.

**6. For enterprise EU clients, flag the August 2026 EU AI Act deadline.** The research document does not cover this and the gap is material. Meeting-transcription tools deployed in employment contexts may be classified as high-risk "worker monitoring" AI under Articles 9–17 and 26, requiring notification, documented human oversight, and Fundamental Rights Impact Assessments. Enterprise clients need this on their compliance timeline, not as a surprise in Q3 2026.

**7. Do not trust the benchmark.** When a vendor publishes a WER claim, assume it was measured under conditions closer to LibriSpeech clean than to your actual client meetings. The Deepgram Nova-3 case (5.26% vendor vs. ~18.3% third-party) is the clearest documented example of the 3–4× multiplier between vendor-controlled and independent measurement. Treat vendor WER figures as upper bounds; plan for AMI-range performance in the field.

---

## Evidence Quality Assessment

**Strongest evidence areas:**

- **Whisper WER table** — Six WER values verified exactly against the openai/whisper-large-v3 model card. The AMI (15.95%) vs. LibriSpeech clean (2.01%) gap is the most operationally important number in the document and is verified primary data.
- **pyannote 3.1 DER table** — Five-dataset DER values verified exactly against the pyannote/speaker-diarization-3.1 model card, including False Alarm and Confusion decomposition. Evaluation protocol (no forgiveness collar, overlapped speech included) is confirmed.
- **Koenecke et al. 2020 PNAS — AAVE WER disparity** — Peer-reviewed primary source (PNAS); canonical finding in the field; corrected in Phase 3.5 from a wrong citation (a PMC anxiety-paper) to the correct PNAS paper.
- **Koenecke et al. FAccT 2024 — hallucination rates** — Peer-reviewed (FAccT conference); 1% hallucination rate and 38% harm rate confirmed via arXiv preprint; secondary journalism coverage (Cornell Chronicle, Fortune) independently confirms the headline figures. The 38% figure was corrected in Phase 3.5 from "~40%."
- **Vendor disclosure table** — Sourced from actual vendor privacy and security pages (not marketing). Granola, Microsoft, and Fireflies entries are verified against fetched HTML; Otter is verified; AssemblyAI entries are tagged [reported] due to 404 URLs.

**Weakest evidence areas:**

- **Streaming-latency figures** — 295 ms (Lightning ASR) and the ElevenLabs Scribe v2 150 ms claim (absent from document) are vendor-published or vendor-adjacent; no independent benchmark for streaming TTFT under standardized conditions.
- **JSON extraction failure rates** — The 5–20% unguided failure rate and the sub-1% JSON-mode figure are from practitioner engineering blogs, not peer-reviewed research. The sub-1% figure was corrected in Phase 3.5 from a harder "below 0.1%" claim.
- **Deepgram Nova-3 third-party WER (~18.3%)** — Sourced from a secondary practitioner blog citing Artificial Analysis; the primary Artificial Analysis dashboard was not directly verified.
- **Gladia Whisper-Zero/Solaria-1 99% hallucination reduction** — Entirely absent from the research document; the claim appears in vendor content only; no independent benchmark verification located.
- **Cluely breach (83,000 users)** — Reported via two secondary sources (geekbye.com, eesel.ai); primary breach disclosure not located.

**What we don't know:**

- The actual hallucination rate for any specific meeting-copilot product on meeting-style audio (no vendor has published this with Koenecke-study rigor).
- Whether Gladia Whisper-Zero/Solaria-1's 99% hallucination reduction claim holds under independent evaluation.
- ElevenLabs Scribe v2's actual streaming latency under non-ideal conditions and its data-handling posture in detail.
- Pricing for any vendor at a resolution useful for build-vs-buy decisions (the research document explicitly omitted this).
- On-premise deployment options (Speechmatics on-prem, self-hosted Deepgram) for GDPR-strict enterprise clients.
- The practical behavioral rate at which practitioners actually follow provenance pointers at review time (the automation-bias gap).

---

## Sources of Uncertainty

**1. The research window moved.** The research document was written in May 2026 and already had a gap: ElevenLabs Scribe v2 launched in January 2026 and Gladia Solaria-1 was commercially deployed before the document was finalized. The streaming-ASR competitive landscape and the hallucination-mitigation landscape both moved during the research window. Any tooling recommendation from this lens should be verified against current offerings before acting.

**2. Several primary PDFs were not directly extractable.** The Whisper arXiv paper, the Koenecke FAccT paper, the Open ASR Leaderboard arXiv paper, the WhisperX INTERSPEECH paper, and the Bredin pyannote paper were cited from model cards, journalism, and leaderboard blog posts rather than extracted directly from peer-reviewed PDFs. The statistics from these sources are well-supported by the secondary chain; the full nuance of the primary papers' qualification language is not available to this synthesis.

**3. Vendor privacy disclosures are point-in-time.** Several vendor URLs returned 403 or 404 as of review date (AssemblyAI data retention docs, Read.ai security page). Vendor privacy postures change, sometimes significantly, with product launches and litigation. The In re Otter.AI class action is an active proceeding that may resolve or materially alter Otter's disclosed practices before any reader acts on this synthesis.

**4. The EU AI Act analysis is entirely absent from the research document.** The synthesis carries the gap forward explicitly: the August 2, 2026 enforcement date for high-risk AI system obligations under Articles 9–17 and 26 is a live regulatory instrument that may directly affect how enterprise clients can deploy the tooling this lens covers. No analysis of that framework was conducted in this research pass. The synthesis flags it; it cannot resolve it.

**5. The hallucination-mitigation landscape may have materially changed.** CrisperWhisper, Calm-Whisper, and Listen-Like-a-Teacher are documented in the research. Gladia Solaria-1 is not. The "defense is audit discipline, not a better model" thesis is calibrated to the documented literature; it may require revision as commercial hallucination-suppression products mature and receive independent evaluation.

---

## Revision Notes

**2026-06-02 — Domain consistency check v2 (recorders-posture, 8 lenses): Deepgram Nova-3 third-party WER figure superseded.**

This synthesis reports "Deepgram Nova-3 ... 5.26% vendor-published batch WER vs. approximately 18.3% on third-party Artificial Analysis measurement — a 3.5× multiplier" (Key Findings / Convergence / Actionable Takeaway #7). That ~18.3% figure was sourced `[reported]` from a secondary practitioner blog citing **Artificial Analysis AA-WER v1** and was never verified against the AA primary (see Sources of Uncertainty above). The later **capture-stack-2026** lens fetched the Artificial Analysis harness directly and found it had re-versioned: **AA-WER v2 reports Deepgram Nova-3 at 5.2%**, not ~18.3%. The ~18.3% / "3.5× gap" figure is therefore **superseded by supersession** (legitimate harness re-versioning, not a fabrication) — see `recorders-posture/consistency-check.md` (v2) and `recorders-posture/capture-stack-2026/synthesis.md` GQ1.

**What survives:** the *structural* claim is unchanged and is the point this lens was making — independent harnesses report materially higher WER than vendor LibriSpeech-clean numbers, and benchmark performance does not predict field (AMI-range) performance. The Deepgram **5.26% vendor-published** figure is unchanged (a vendor claim, consistent across both lenses). Only the specific 18.3% third-party number and the "3.5× multiplier" gloss are retired. Readers should treat the Artificial Analysis ordering as *indicative* (single independent harness, ~8h audio, demonstrated v1→v2 instability) and validate any tooling pick on the practice's own representative audio. The current verified commercial-API WER ordering lives in capture-stack-2026 (AA-WER v2).
