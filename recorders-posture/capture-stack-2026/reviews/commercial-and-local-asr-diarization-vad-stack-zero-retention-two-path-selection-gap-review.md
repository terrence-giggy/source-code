# Gap Review: The Capture Stack (2026): Commercial + Local ASR / Diarization / VAD, Zero-Retention Modes, and the Two-Path Selection

**Reviewed:** 2026-06-02
**Original document:** recorders-posture/capture-stack-2026/2026-05-22-commercial-and-local-asr-diarization-vad-stack-zero-retention-two-path-selection.md
**Gaps identified:** 6
**Critical gaps:** 2

## Summary

The document is comprehensive for its scope: it covers all five guiding questions with independent benchmarks foregrounded and vendor claims consistently flagged. The two most important gaps are (1) the **local streaming-latency story is under-specified** — GQ2 says local ASR "requires a streaming wrapper" but gives no latency numbers, when concrete 2026 figures exist (whisper_streaming ~500–800 ms, WhisperPipe ~89 ms median); and (2) the **Gladia Whisper-Zero / Solaria-1 hallucination-suppression claim** — which the prior Transcription & Tooling synthesis explicitly flagged as a thesis-revising claim — is not engaged here even though Gladia/Solaria is a headline option.

## Missing Perspectives

### The self-hosting practitioner / total-cost-of-ownership view
- **What's missing:** The document compares cloud per-hour pricing but never states the local path's cost (electricity + the already-owned 16 GB GPU = effectively zero marginal cost per hour). For a high-volume practice this is the strongest economic argument for Path B and it is absent from the trade-off.
- **Why it matters:** The two-path recommendation rests partly on data posture; the cost asymmetry (local marginal cost ≈ $0/hr vs. $0.46–0.75/hr cloud) reinforces Path B for confidential *and* high-volume work.
- **Suggested sources:** inferable from the GPU-ownership premise; no external source needed.

## Unaddressed Counterarguments

### Hallucination suppression may be a "better model," partially defeating the "defense is audit discipline" thesis
- **The document says:** Diarization quality is the load-bearing failure mode; provenance pointers + HITL defend against transcription/diarization error. It does not mention ASR hallucination suppression at all.
- **The counter-evidence says:** Gladia markets Whisper-Zero (the engine commercialized as Solaria-1) as reducing hallucinations "by up to 99%" via a "validation ensemble at each processing step" ([Gladia, "Introducing Whisper-Zero"](https://www.gladia.io/blog/introducing-whisper-zero); [Gladia/Scaleway press PDF](https://www-uploads.scaleway.com/ai_PUSLSE_PR_Whisper_Zero_37113bf7b2.pdf)). The prior synthesis (Pattern 3) explicitly flagged this as a claim that, *if independently validated*, would require revising the "audit discipline beats better model" thesis.
- **Sources:** Gladia vendor pages (above) — still `[vendor content]`, no independent benchmark located.
- **Recommendation:** Acknowledge. Add a short note in GQ1 or Counter-Evidence engaging the Whisper-Zero/Solaria hallucination claim, flagging it `[vendor content]` and noting it remains unvalidated independently — closing the loop the prior synthesis left open rather than silently dropping it.

## Logical & Reasoning Gaps

- **Gap:** GQ2 asserts local ASR "is not the bottleneck" and "requires a streaming wrapper (chunked inference)" but gives no streaming-latency evidence, leaving the real-time-feasibility claim partly unsupported for the *streaming* (not batch) case.
- **Location:** GQ2, "Real-time feasibility" paragraph.
- **Suggestion:** Add concrete local-streaming latency figures: whisper_streaming polls faster-whisper on a sliding VAD-aware window at ~500–800 ms latency ([ufal/whisper_streaming](https://github.com/ufal/whisper_streaming)); WhisperPipe reports ~89 ms median / 142 ms p90 end-to-end with 48% less peak GPU memory ([WhisperPipe, arXiv:2604.25611](https://arxiv.org/pdf/2604.25611)); faster-whisper bundles Silero VAD natively ([SYSTRAN/faster-whisper](https://github.com/SYSTRAN/faster-whisper)). This substantiates the "compute is not the bottleneck" claim for streaming, not just batch.

## Temporal Gaps

- **Development:** No material temporal gap — the document already covers the January 2026 ElevenLabs launch, 2026 AssemblyAI Universal-3 Pro, and the 2026 Streaming Sortformer. WhisperPipe (arXiv:2604.25611, an April 2026 paper) is the only notable recent local-streaming result not cited; minor.
- **Impact:** Low; addressed by the streaming-latency correction above.

## Scope Coverage

**Lens guiding questions addressed:**
- GQ1 commercial frontier (independent WER/DER, latency, accent, pricing) — Well covered
- GQ2 local/open-weights frontier on 16 GB VRAM — Well covered (streaming-latency detail to add)
- GQ3 per-option legal/data posture, zero-retention — Well covered (cross-references siblings correctly)
- GQ4 two-path selection with trade-offs — Well covered (TCO angle could strengthen)
- GQ5 diarization reality check vs. 18.8% gap — Well covered (the strongest section)

**Sub-topics within scope but not covered:**
- ASR hallucination suppression (Whisper-Zero/Solaria) — relevant because it is one of the four named commercial options and the prior synthesis flagged it.
- Local-path marginal cost — relevant to the two-path trade-off.

## Cross-Lens and Cross-Domain Connections

- **Connection to Transcription & Tooling synthesis:** The document correctly updates the 18.8% DER flag and the AA-WER methodology issue. It should also close the prior synthesis's *Pattern 3* open loop on Whisper-Zero/Solaria hallucination suppression (currently dropped).
- **Connection to Two-Phase Bridge lens:** Implicit — the `[start, end, speaker]` tuple → Stage-2 extraction handoff is the same two-phase principle. Adequately gestured at via "Stage-1 → Stage-2"; no action required.

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Local streaming-latency numbers absent | Logical gap | Add whisper_streaming (~500–800 ms), WhisperPipe (~89 ms), faster-whisper+Silero to GQ2 |
| 2 | Whisper-Zero/Solaria hallucination claim not engaged | Counterargument | Add a flagged `[vendor content]` note closing the prior synthesis's Pattern 3 loop |
| 3 | Local-path marginal cost absent from trade-off | Missing perspective | One sentence on ~$0/hr local marginal cost in GQ4 |
