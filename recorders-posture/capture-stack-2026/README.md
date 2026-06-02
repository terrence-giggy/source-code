# Lens: The Capture Stack (2026)

**Domain:** The Recorder's Posture
**Focus:** The 2026 ASR + diarization + VAD landscape — commercial *and* local/open-weights — evaluated on accuracy/latency/cost and, critically, each option's ephemeral / zero-retention capability (the bridge back to the legal track). Tees up a two-path stack selection for A — Capture: a commercial path for general material and a local-only path for client-confidential material, mirroring the Sextant corpus's confidentiality routing.

---

## Guiding Questions

1. **The commercial frontier** — ElevenLabs Scribe v2 Realtime, Gladia Solaria-1 / Whisper-Zero, Deepgram Nova-3, AssemblyAI Universal, and the meeting-copilot incumbents (Otter, Fireflies, Granola). Report *independent* WER/DER (not vendor benchmarks — flag vendor claims as vendor content), latency/TTFT, accent coverage, and pricing.

2. **The local / open-weights frontier** — Whisper large-v3 / turbo / distil, NVIDIA Parakeet TDT-0.6B-v2, NeMo Canary, pyannote 3.1 + diart (streaming), WhisperX forced alignment, and Silero / WebRTC VAD. Report accuracy/DER and real-time feasibility on a 16 GB RTX 4070 Ti Super (the practice's hardware ceiling).

3. **Per-option legal / data posture** — For each commercial option: DPA terms, named subprocessors, training-data opt-out scope, **zero-retention / ephemeral modes**, and on-device / EU-data-boundary options. For local options: what runs fully offline. This is the column that connects to the [What Is a Recording](../what-is-a-recording/README.md) and [Biometric Capture](../biometric-capture/README.md) lenses.

4. **The two-path selection** — Synthesize the best *commercial* stack (general / non-confidential) and the best *local-only* stack (client-confidential), each emitting `[start, end, speaker]` provenance tuples for the Stage-1 → Stage-2 pipeline the domain synthesis specifies. State the trade-offs; the final pick is A — Capture's design decision, not this lens's.

5. **Diarization reality check** — Report independent meeting-audio DER and crosstalk handling; determine whether the 2026 entrants close the ~18.8% pyannote-3.1-on-AMI DER gap the existing Transcription & Tooling synthesis flagged, or whether it remains the load-bearing failure mode that makes provenance pointers + HITL non-negotiable.
