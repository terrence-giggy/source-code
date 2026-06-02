# A — Capture Research Run-Sheet

Overnight batch for the four A — Capture lenses appended to The Recorder's Posture.
Brief: `sextant/docs/superpowers/specs/2026-06-01-a-capture-research-brief-design.md`.
Run from this `source-code` project. Standards: cite-at-creation, primary sources, confidence
tags, counter-evidence, vendor-content flags (load-bearing for the commercial tooling claims).

## Phase 1 — Research (4 lenses)

```
/research recorders-posture what-is-a-recording      "interception vs retained record; AI ephemeral notes as recording vs note-taking; ABA 512 / NYC Bar 2025-6 disclosure framing"
/research recorders-posture biometric-capture        "BIPA 15(a) vs 15(b) on transient voiceprints; compliant written-release; Otter (5:25-cv-06911)/Fireflies/Teams; TX CUBI, WA HB 1493"
/research recorders-posture cross-border-and-ai-act  "GDPR processing-vs-retention + Art 9; UK RIPA/ICO; Canada CC 184(2)/PIPEDA/Quebec Law 25; Australia SDAs; EU AI Act Annex III worker-monitoring (Aug 2 2026)"
/research recorders-posture capture-stack-2026       "commercial (ElevenLabs Scribe v2, Gladia Solaria-1, Deepgram, AssemblyAI) + local (Whisper, Parakeet, pyannote 3.1, WhisperX, VAD); zero-retention modes; two-path selection; independent DER"
```

## Phase 2 — Consistency

```
/consistency-check recorders-posture
```

## Phase 3 — Three-layer review (per document; roll corrections in)

```
/review-gaps    <doc>
/review-sources <doc>
/review-facts   <doc>
```

## Phase 4 — Synthesis

```
/synthesize lens recorders-posture what-is-a-recording
/synthesize lens recorders-posture biometric-capture
/synthesize lens recorders-posture cross-border-and-ai-act
/synthesize lens recorders-posture capture-stack-2026
/synthesize domain recorders-posture     # re-roll → synthesis v2
# /synthesize cross-domain  — DEFERRED (re-roll only if conclusions move)
```

## After the research completes

Hand back to Sextant for the corpus delta-ingest (see the brief's "Corpus ingestion plan"
and the plan's Task 9): add the new lens syntheses + domain-synthesis-v2 to the round-2
research manifest, `sextant corpus ingest-files <manifest>`, nightly 02:00 lint auto-promotes.
