# Lens: Transcription & Tooling

**Domain:** The Recorder's Posture
**Focus:** The current state of the art in live and post-hoc transcription in 2026. Latency, accuracy, and security trade-offs across cloud and local pipelines, and what a practitioner can actually rely on.

---

## Guiding Questions

1. **What is the current state-of-the-art for live transcription in 2026?** — Survey the major tools: Otter, Fireflies, Granola, Whisper-based local pipelines (whisper.cpp, whisperX), Apple Intelligence transcription, Google Recorder, Microsoft Copilot for meetings. What does each actually do, where documented?

2. **What are the latency, accuracy, and security trade-offs between cloud and local transcription?** — Where measured benchmarks exist (WER on standardized datasets), what do they show? Where they don't, what do practitioners report?

3. **What data-handling postures do major vendors disclose?** — Read the actual data-handling docs (not the marketing). What gets stored, where, for how long, and on what terms? How does this interact with client confidentiality?

4. **How well does current transcription tooling handle multi-speaker, technical-vocabulary, accented speech?** — The hard cases. What's the documented evidence on each, and what's the practitioner experience?

5. **What does a clean transcription-to-structured-artifact pipeline look like in practice?** — From raw audio to a typed artifact that can feed Sextant's Discovery funnel. What are the actual production patterns, and what fails in real engagements?
