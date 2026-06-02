# Domain: The Recorder's Posture

Converting fluid live conversation into typed artifacts that can feed a planning funnel — legally, ethically, and cleanly. This is the bridge domain: it sits between the inbound elicitation craft (Tradecraft, Practitioner's Craft) and the systematic Discovery process Sextant has already implemented.

The capture problem is older than software. Journalists, lawyers, doctors, and auditors have practiced contemporaneous note-taking as a discipline for centuries. The legal landscape on recording conversations is jurisdictional and consequential. The transcription tooling in 2026 is good but not transparent in its trade-offs. And the principle that you should reason freely before structuring — which Sextant's research validated at the LLM-extraction layer — has deep roots in human practice that are worth tracing.

---

## Lenses

| # | Lens | Description |
|---|------|-------------|
| 1 | [Recording Law](recording-law/README.md) | Consent jurisdictions, GDPR, professional fiduciary obligations |
| 2 | [Transcription & Tooling](transcription-tooling/README.md) | State of the art in 2026; latency / accuracy / security trade-offs |
| 3 | [The Notebook Tradition](notebook-tradition/README.md) | Contemporaneous notes as professional craft |
| 4 | [The Two-Phase Bridge](two-phase-bridge/README.md) | Reason-freely-then-structure; the source literature behind Sextant's extraction step |
| 5 | [What Is a Recording](what-is-a-recording/README.md) | The definitional boundary; the ephemerality thesis (transient audio + persisted notes = recording or note-taking?) |
| 6 | [Biometric Capture](biometric-capture/README.md) | BIPA voiceprints, the written-release mechanism, the Otter/Fireflies/Teams litigation |
| 7 | [Cross-Border & the AI Act](cross-border-and-ai-act/README.md) | GDPR, UK/Canada/Australia regimes, EU AI Act worker-monitoring (Aug 2026) |
| 8 | [The Capture Stack (2026)](capture-stack-2026/README.md) | Commercial + local ASR/diarization/VAD selection; ephemeral/zero-retention capability |

---

## Source Types

- US state law (statutes and case law on conversation recording, one-party vs. two-party consent)
- GDPR primary text and EDPB guidance
- Professional ethics codes (state bar associations, AICPA, medical professional bodies)
- Vendor documentation and security disclosures for transcription tools (with vendor-content flags)
- Journalism, law, medicine, and audit professional-practice literature on contemporaneous note-taking
- Sextant's research on two-phase extraction and the PARSE / MetaGPT source literature
- US biometric-privacy statutes and litigation (BIPA 740 ILCS 14, Texas CUBI, Washington HB 1493; the Otter/Fireflies/Microsoft Teams complaints and dockets)
- Non-US recording / surveillance / data-protection law (UK RIPA + UK GDPR + ICO guidance; Canada Criminal Code + PIPEDA + Quebec Law 25; Australia state Surveillance Devices Acts)
- EU AI Act primary text and Commission/EDPB guidance on high-risk and prohibited AI classifications
- Independent ASR/diarization benchmarks (model cards, Artificial Analysis, Open ASR Leaderboard) and vendor DPAs / security disclosures (with vendor-content flags)

**Excluded as evidence:** Vendor marketing about "GDPR compliance" without primary-source verification; general "best practices" articles on note-taking without institutional grounding.
