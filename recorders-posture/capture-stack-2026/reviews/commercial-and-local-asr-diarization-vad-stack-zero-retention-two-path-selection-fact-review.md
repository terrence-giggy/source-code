# Fact Review: The Capture Stack (2026): Commercial + Local ASR / Diarization / VAD, Zero-Retention Modes, and the Two-Path Selection

**Reviewed:** 2026-06-02
**Original document:** recorders-posture/capture-stack-2026/2026-05-22-commercial-and-local-asr-diarization-vad-stack-zero-retention-two-path-selection.md
**Claims audited:** 24 numeric/dated claims
**Verified accurate:** 24
**Minor issues:** 1 (resolved — see below)
**Major issues:** 0

## Summary

The document is factually solid. Every load-bearing number — the Open ASR Leaderboard WER/RTFx table, the AA-WER v2 commercial WER ranking, the pyannote 3.1 DER table, the Streaming Sortformer DER figures, the WhisperX VRAM/speed claims, and the vendor data-posture specifics — was verified against its primary source (model card, arXiv HTML, leaderboard, or vendor doc). No statistic inversions, no fabricated figures, no misattributions. Confidence tags are present and accurate throughout, with the verified/reported/vendor-content distinction applied correctly. The one substantive accuracy concern — the prior synthesis's ~18.3% Nova-3 figure — is *handled correctly* by the document, which explicitly refuses to carry it forward and explains why.

## Claim-by-Claim Audit (consequential claims)

### Claim 1 — Open ASR Leaderboard WER/RTFx
- **Text:** Parakeet TDT 0.6B v2 6.05% / RTFx 3390; Canary-Qwen 5.63% / 418; Whisper-large-v3 7.44% / 146; turbo 7.83% / 200; distil 7.21% / 202; Granite 5.52% / 280; "Conformer-based systems on average 3.77× faster."
- **Cited source:** arXiv:2510.06961v4, Table 3
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Fetched verbatim from Table 3.

### Claim 2 — AA-WER v2 commercial ranking
- **Text:** ElevenLabs Scribe v2 2.2%, MAI-Transcribe-1 2.6%, Gemini 3 Pro 2.7%, AssemblyAI 3.8%, GPT-4o Transcribe 4.0%, Gladia 4.1%, Canary-Qwen 4.3%, Deepgram Nova-3 5.2%, Parakeet 6.4%.
- **Cited source:** Artificial Analysis Speech-to-Text leaderboard
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Cross-confirmed against both the main leaderboard and the /batch leaderboard view (ElevenLabs 2.2%, AssemblyAI 3.8%, Gladia 4.1%, Deepgram 5.2%, Parakeet 6.4%, Canary-Qwen 4.3% — all match).

### Claim 3 — Nova-3 AA v1→v2 methodology change
- **Text:** "the prior synthesis recorded Deepgram Nova-3 at ~18.3% (AA-WER v1)... AA-WER v2 reports 5.2%... the 3.5× gap claim was methodology-specific and should not be carried forward."
- **Cited source:** AA Deepgram model page
- **Confidence tag:** [verified] for the 5.2%; `[data not found]` for the v1-vs-v2 changelog.
- **Verdict:** Accurate and methodologically careful. The 5.2% is verified; the document correctly does not assert the *reason* for the change (which AA does not publish) and explicitly flags it `[data not found]`. This prevents propagating the earlier (now stale) figure as fact — a model handling of a potential error-propagation trap.

### Claim 4 — pyannote 3.1 DER table
- **Text:** AMI headset 18.8% (FA 3.6 / Miss 9.5 / Conf 5.7); AVA-AVD 50.0%; VoxConverse 11.3%; DIHARD-3 21.7%; etc.; no collar, overlap included.
- **Cited source:** pyannote/speaker-diarization-3.1 model card
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Full table + protocol fetched verbatim.

### Claim 5 — Streaming Sortformer DER
- **Text:** CALLHOME 2-spk 6.57%, 3-spk 10.05%, 4-spk 12.44%; CH109 2-spk 4.88%; DIHARD-III full 18.91%, 5–9-spk 42.56%; 0.32 s ultra-low latency; ≤4 speakers; CC-BY-4.0; 117M params.
- **Cited source:** nvidia/diar_streaming_sortformer_4spk-v2 model card
- **Confidence tag:** [verified]
- **Verdict:** Accurate. All DER figures, the collar conventions (0s DIHARD / 0.25s CALLHOME-CH109), latency table, and speaker ceiling fetched verbatim.

### Claim 6 — diarization benchmarking paper
- **Text:** AMI: pyannoteAI 10.1%, Sortformer-v2-streaming 13.2%, pyannote 3.1 17.1%, DiariZen 20.4%; 0.25 s collar, skip_overlap=False; pyannoteAI ~11.2% overall.
- **Cited source:** arXiv:2509.26177v1
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Fetched verbatim, including the protocol note that explains the 17.1% (collar) vs. 18.8% (no-collar) difference.

### Claim 7 — WhisperX specs
- **Text:** "<8 GB GPU memory for large-v2 with beam_size=5"; ~70× real-time batched; pyannote + Silero VAD; BSD-2-Clause; JSON word-level + speaker output.
- **Cited source:** m-bain/whisperX GitHub
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Fetched from the repo README.

### Claim 8 — Parakeet v2 specs
- **Text:** 600M params, FastConformer-TDT, CC-BY-4.0 (commercial OK), English-only v2, word/segment/char timestamps, 24 min/pass, fully offline via NeMo, ~2 GB RAM min.
- **Cited source:** nvidia/parakeet-tdt-0.6b-v2 model card
- **Confidence tag:** [verified]
- **Verdict:** Accurate. Fetched verbatim.

### Claim 9 — Deepgram data posture
- **Text:** No-train by default; only MIP-program data used for training; `mip_opt_out=true` per-request; self-hosted/on-prem available (enterprise); SOC-2/HIPAA/TLS 1.3/AES-256.
- **Cited source:** Deepgram MIP docs + self-hosted docs + security docs
- **Confidence tag:** [verified] for no-train + mip_opt_out (from doc); [reported] for self-hosting; `[vendor content]` for certifications.
- **Verdict:** Accurate, with correctly differentiated tags.

### Claim 10 — AssemblyAI ZDR
- **Text:** ZDR for Streaming only, conditional on training opt-out; async default deletion at 72h (configurable to 1h), audio deleted 24–48h; free tier can't opt out; EU residency AWS eu-west-1.
- **Cited source:** AssemblyAI ZDR support article + data-retention docs + EU FAQ
- **Confidence tag:** [verified] / [reported]
- **Verdict:** Accurate. Fetched from the ZDR support article verbatim.

### Claim 11 — Vendor latency/benchmark claims
- **Text:** ElevenLabs "under 150 ms"; Gladia ~103 ms partial / ~698 ms final (and its competitor table); AssemblyAI 6.3% WER; Gladia "29% lower WER / 3× lower DER"; Gladia 100 languages; Whisper-Zero "99% hallucination reduction."
- **Cited source:** respective vendor pages
- **Confidence tag:** `[vendor content]` on every one.
- **Verdict:** Accurate as *representations of vendor claims*. Each is flagged `[vendor content]` and never asserted as independent fact. Correct.

### Claim 12 — Pricing
- **Text:** Deepgram ~$0.0077/min ≈ $0.46/hr streaming; AssemblyAI ~$0.15/hr streaming; ElevenLabs ~$0.22–0.28/hr; Gladia $0.75/hr real-time self-serve ($0.55 Scaling).
- **Cited source:** vendor pricing pages
- **Confidence tag:** `[vendor content — pricing pages, point-in-time]`
- **Verdict:** Accurate to the pricing pages; correctly flagged as approximate and point-in-time.

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | "In re Otter.AI Privacy Litigation, No. 5:25-cv-06911" | Minor | The docket is cross-referenced from the biometric-capture lens (which holds the verified DocketBird entry) rather than independently re-verified here | None — correctly attributed to the sibling lens as the holder of the verified docket; the document does not re-derive it. No change needed. |

## Patterns

- **Rounding:** Consistent and faithful (e.g., Parakeet "6.05%" not rounded to 6%; AA values to one decimal as published).
- **Caveats:** Source caveats are *preserved*, not stripped — the document keeps the no-collar/overlap protocol on every DER number and the lab-vs-meeting gap on every WER number.
- **Narrative bias:** None detected. The document reports unfavorable numbers (Sortformer DIHARD-full 18.91%, 5–9-spk 42.56%; AVA-AVD 50%) as prominently as favorable ones.
- **Confidence tags:** Used correctly and granularly — including the rare-but-correct move of tagging a vendor model card's verifiable figures [verified] (weights + protocol downloadable) while tagging vendor *product pages* `[vendor content]`.
- **Single-source claims:** WhisperPipe (~89 ms) is single-source and tagged as such; no other consequential claim rests on a lone unverifiable source.

## Recommendations

No factual corrections required. The document meets the project's no-invented-statistics and confidence-tagging standards, and — critically for this lens — its handling of the stale ~18.3% Nova-3 figure actively prevents the error-propagation failure mode the methodology warns about. The single minor flag (Otter docket cross-reference) is correctly attributed and needs no change.
