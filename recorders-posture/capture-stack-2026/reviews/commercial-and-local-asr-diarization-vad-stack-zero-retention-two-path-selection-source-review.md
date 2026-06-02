# Source Review: The Capture Stack (2026): Commercial + Local ASR / Diarization / VAD, Zero-Retention Modes, and the Two-Path Selection

**Reviewed:** 2026-06-02
**Original document:** recorders-posture/capture-stack-2026/2026-05-22-commercial-and-local-asr-diarization-vad-stack-zero-retention-two-path-selection.md
**Total sources cited:** ~38 unique URLs
**Sources verified:** key load-bearing sources fetched and confirmed (Open ASR Leaderboard arXiv, Artificial Analysis, pyannote 3.1 model card, Streaming Sortformer model card, Parakeet model card, WhisperX repo, diarization benchmarking arXiv, Deepgram/AssemblyAI data-posture docs)
**Issues found:** 2 minor (both already mitigated by inline flagging)

## Summary

This document is unusually well-sourced for a tooling lens, and — critically for this project's source constraint — it executes the vendor-vs-independent classification discipline rigorously and consistently. Every WER/DER/latency/pricing number published by the vendor whose product it describes is flagged `[vendor content]` inline AND in the Sources section; the load-bearing accuracy and DER claims rest on genuinely independent anchors (Open ASR Leaderboard, Artificial Analysis, pyannote/Sortformer model cards, arXiv:2509.26177). The only systematic "bias" in the pool is the unavoidable presence of vendor pages — and those are exactly the sources the document treats as claims-not-evidence. No laundering of vendor benchmarks as independent fact was found.

## Source-by-Source Review (load-bearing sources)

### 1. Open ASR Leaderboard (arXiv:2510.06961v4)
- **URL:** https://arxiv.org/html/2510.06961v4
- **Status:** Active
- **Type:** Peer-reviewed / primary (reproducible benchmark with published code + fixed datasets)
- **Bias rating:** Center / independent. Maintained by Hugging Face + academic collaborators; the leaderboard is reproducible and vendor-neutral.
- **Claim check:** Accurate. WER/RTFx values (Parakeet 6.05/3390, Canary-Qwen 5.63/418, Whisper-large-v3 7.44/146, etc.) and the "3.77× faster" Conformer-vs-Whisper claim were fetched verbatim from Table 3. Document correctly notes the mean is dominated by cleaner datasets (the lab-to-meeting caveat).
- **Concerns:** None.

### 2. Artificial Analysis — Speech-to-Text (AA-WER v2)
- **URL:** https://artificialanalysis.ai/speech-to-text ; /models/deepgram
- **Status:** Active
- **Type:** Industry research — **independent benchmarking platform** (not a model vendor).
- **Bias rating:** Center / independent. AA "operates independently and explicitly states that rankings are not influenced by provider compensation"; benchmarks run 4×/day ([Artificial Analysis methodology](https://artificialanalysis.ai/speech-to-text/methodology)). Funding source not publicly disclosed — a minor transparency limitation noted, but the no-compensation-from-providers stance and reproducible methodology make it the best available independent commercial-API anchor.
- **Claim check:** Accurate. The WER table and the AA-WER v2 methodology (3 datasets, ~8 h, weighted) match. The document's handling of the v1→v2 methodology change (refusing to carry the old ~18.3% Nova-3 figure forward as stable fact) is exactly right and prevents error propagation.
- **Concerns:** Single independent harness for the commercial ranking — the document already flags this in Counter-Evidence #2. Good.

### 3. pyannote/speaker-diarization-3.1 model card
- **URL:** https://huggingface.co/pyannote/speaker-diarization-3.1
- **Status:** Active
- **Type:** Primary data (model card with published DER + protocol)
- **Bias rating:** Center / primary. Open-source project; numbers are the developer's own but the evaluation protocol (no collar, overlap included) is the strict/honest one.
- **Claim check:** Accurate. Full DER table (AMI headset 18.8%, AVA-AVD 50.0%, VoxConverse 11.3%, etc.) and the FA/Miss/Conf decomposition fetched verbatim. The 18.8% baseline is confirmed.
- **Concerns:** None.

### 4. nvidia/diar_streaming_sortformer_4spk-v2 model card
- **URL:** https://huggingface.co/nvidia/diar_streaming_sortformer_4spk-v2
- **Status:** Active
- **Type:** Primary data (model card). NVIDIA is the vendor, but a model card with stated eval protocol and downloadable weights is verifiable primary evidence, not marketing — distinct from a product page.
- **Bias rating:** Vendor-authored but verifiable. CC-BY-4.0 open weights; the DER figures (CALLHOME 2-spk 6.57%, CH109 4.88%, DIHARD-III full 18.91%) include the protocol (collar, overlap) and the explicit degradation warnings (5+ speakers, non-English, out-of-domain).
- **Claim check:** Accurate, and the document is careful to report BOTH the favorable low-speaker numbers AND the unfavorable DIHARD-full 18.91% / 5–9-spk 42.56% — i.e. it does not cherry-pick the vendor's best case.
- **Concerns:** None. The document's "gap closed for small groups, open for dense audio" reading is faithful.

### 5. Benchmarking Diarization Models (arXiv:2509.26177v1)
- **URL:** https://arxiv.org/html/2509.26177v1
- **Status:** Active
- **Type:** Peer-reviewed / primary (independent third-party comparison)
- **Bias rating:** Center / independent (academic; compares open + commercial diarizers neutrally).
- **Claim check:** Accurate. AMI DER (pyannoteAI 10.1%, Sortformer-v2-streaming 13.2%, pyannote 3.1 17.1%, DiariZen 20.4%) and the 0.25 s-collar/skip_overlap=False protocol fetched verbatim. The document correctly flags the protocol difference (17.1% w/ collar vs. 18.8% no-collar) as making cross-source comparison loose.
- **Concerns:** None.

### 6. Vendor data-posture docs (Deepgram MIP, AssemblyAI ZDR, Gladia, ElevenLabs)
- **Status:** Active (all fetched)
- **Type:** Company PR / vendor docs.
- **Bias rating:** Vendor-affiliated throughout.
- **Claim check:** Accurate to what each vendor states. The document distinguishes verifiable doc statements (Deepgram's `mip_opt_out` and no-train-default; AssemblyAI's Streaming-only ZDR + async 72 h default + free-tier-can't-opt-out) — quoted from the docs — from vendor *certification/benchmark* claims, which it flags `[vendor content]`. This is the correct granularity.
- **Concerns:** Disclosed posture ≠ actual posture (the Otter litigation is the standing reminder). Document cross-references the biometric-capture lens for that, appropriately.

### 7. Northflank, Spheron, Luminix, transcriber/futureagi blogs (secondary compilations)
- **Type:** Industry research / aggregator (independent of the model vendors, but secondary).
- **Bias rating:** Mostly neutral third parties; some are infra vendors (Northflank/Spheron sell GPU hosting, not ASR models — so no stake in which model wins). Used only for VRAM estimates and co-residency mitigation, tagged `[reported]`.
- **Claim check:** Reasonable. VRAM estimates are corroborated by the model cards where overlapping.
- **Concerns:** Minor — VRAM figures are secondary estimates; the document tags them `[reported]` and the load-bearing "<8 GB large-v2" figure comes from the primary WhisperX repo.

## Bias Pattern Analysis

- **Lean of the source pool:** Technically neutral. The independent/primary anchors (Open ASR Leaderboard, Artificial Analysis, pyannote/Sortformer model cards, two arXiv papers, WhisperX/faster-whisper repos) carry all the load-bearing accuracy/DER/latency claims. Vendor pages carry only vendor claims, all flagged.
- **Missing perspectives:** No privacy-advocacy or academic critique of commercial STT data practices is cited directly — but the legal siblings (cross-referenced) supply that, so it is not a gap for this tooling lens.
- **Vendor influence:** High count of vendor sources by number, but **near-zero vendor influence on conclusions**, because the document's accuracy/DER rankings derive from independent harnesses and the vendor numbers are explicitly quarantined. This is the correct posture for this lens's source constraint.
- **Recommended additions:** None required. (Optionally, an independent streaming-TTFT benchmark would strengthen the latency section — but none exists, which the document states as a `[data not found]` gap.)

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| WhisperPipe ~89 ms median streaming latency | arXiv:2604.25611 | Single arXiv source, not independently reproduced; results may be best-case | Already tagged `[reported — single arXiv source]`. No change needed. |
| AA-WER v2 funding undisclosed | Artificial Analysis | Funding source not public — minor transparency limit on the lone independent commercial harness | Already flagged in Counter-Evidence #2 ("one harness, recently re-versioned"). No change needed. |

**Overall:** No corrections required. The source discipline is exactly what this lens's project-specific constraint demands. The two minor flags are already disclosed inline.
