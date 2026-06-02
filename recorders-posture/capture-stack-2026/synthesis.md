# The Recorder's Posture: The Capture Stack (2026): Synthesis

**Date:** 2026-06-02
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed; 3 gap corrections applied, 0 source corrections, 0 fact corrections.

---

## Key Findings

This lens is the only *tooling* lens among A — Capture's four (the other three are legal). It evaluates the 2026 ASR + diarization + VAD landscape — commercial and local/open-weights — on independent accuracy/latency/cost and on each option's zero-retention capability, and tees up a two-path stack selection. The single discipline that governs the whole lens: **independent benchmarks are evidence; vendor-published WER/DER/latency/pricing is a claim**, flagged `[vendor content]` and never laundered as fact. Both reviews confirmed this discipline held.

*Primary document: `2026-05-22-commercial-and-local-asr-diarization-vad-stack-zero-retention-two-path-selection.md` (all sections).*

### GQ1 — The commercial frontier: independent WER, latency, accent, pricing

On the **Artificial Analysis** independent harness (AA-WER v2; confirmed independent — no provider compensation, run 4×/day), the 2026 commercial ranking is **ElevenLabs Scribe v2 (2.2%) > AssemblyAI Universal (3.8%) ≈ Gladia Solaria-1 (4.1%) > Deepgram Nova-3 (5.2%)** ([Artificial Analysis](https://artificialanalysis.ai/speech-to-text)) [verified, cross-confirmed against the /batch view]. **ElevenLabs Scribe v2 is the most accurate commercial option on the only independent harness available** — but its *Realtime* tier ships **without diarization**, which matters for a pipeline that needs live `[start, end, speaker]` tuples.

The lens corrected a propagating error from the prior Transcription & Tooling synthesis: the "~18.3% Nova-3 on Artificial Analysis vs. 5.26% vendor, a 3.5× gap" claim was **AA-WER v1**; the current **AA-WER v2 reports Nova-3 at 5.2%**. The document refuses to carry the old figure forward and flags the missing v1→v2 changelog `[data not found]` — the fact review specifically commended this as preventing the error-propagation failure mode. **What survives is the structural point (independent harnesses report higher WER than vendor LibriSpeech-clean numbers), not the specific 18.3% figure.**

Latency claims that most differentiate the commercial options (ElevenLabs "under 150 ms"; Gladia ~103 ms partial / ~698 ms final) are **all vendor-published and independently unverified** — no independent streaming-TTFT benchmark exists `[data not found]`. Commercial diarization is **not published at model-card rigor** by any vendor, so cloud-vs-local diarization cannot be compared directly. Pricing (per hour, list/PAYG, all `[vendor content]`): Deepgram ~$0.46/hr streaming, AssemblyAI ~$0.15/hr streaming, ElevenLabs ~$0.22–0.28/hr, Gladia $0.55–0.75/hr.

### GQ2 — The local / open-weights frontier on a 16 GB RTX 4070 Ti Super

The open-weights ASR frontier has **caught commercial cloud on English accuracy**. On the reproducible **Open ASR Leaderboard** (arXiv:2510.06961v4, includes AMI), NVIDIA **Parakeet TDT 0.6B v2 = 6.05% mean WER** (RTFx 3390) and **Canary-Qwen-2.5B = 5.63%** (RTFx 418); Whisper large-v3 = 7.44%, turbo = 7.83%, distil = 7.21% [verified from Table 3]. Conformer/TDT systems are ~3.77× faster than Whisper-decoder variants.

**The entire local Stage-1 pipeline fits inside 16 GB VRAM with headroom.** Parakeet v2 (~2 GB, CC-BY, English-only, **native word/segment/char timestamps**), Whisper large-v3 (~10 GB, multilingual, MIT), WhisperX (`<8 GB for large-v2`, BSD-2, wraps faster-whisper + Silero/pyannote VAD + wav2vec2 alignment + diarization, emits JSON `[start, end, speaker, text]`). The one discipline: run diarization **sequentially** after transcription rather than co-resident at high batch size. Everything runs **fully offline, no network egress**. Local streaming latency is also solved: `whisper_streaming` ~500–800 ms, faster-whisper's bundled Silero VAD, WhisperPipe ~89 ms median [reported]. **Compute is not the bottleneck on a 16 GB card; diarization quality is.**

### GQ3 — Per-option legal / data posture and zero-retention modes

**Every major commercial vendor now offers a zero-retention / EU-residency mode** — but each with a footnote, consistent with the prior synthesis's "ZDR always has an asterisk" pattern:

- **Deepgram — strongest posture.** Default **no training** on customer data; opt-out is a per-request `mip_opt_out=true`; offers **fully self-hosted / on-prem** deployment (no audio leaves the customer's infrastructure). [verified from docs]. **This blurs the commercial/local line — self-hosted Deepgram is effectively a local deployment of a commercial model.**
- **AssemblyAI** — true ZDR for **Streaming only**, conditional on training opt-out; **async has no true ZDR** (72 h default, configurable to 1 h); **free tier cannot opt out**; EU residency in AWS eu-west-1.
- **Gladia** — tiered retention including **zero**, **EU-by-default routing** (French provider), no training on customer data — the cleanest GDPR-fit cloud option.
- **ElevenLabs** — ZDR + EU/India residency, but **Enterprise-gated**; Realtime lacks diarization.
- **Copilots (Otter/Fireflies/Granola)** are out of scope as Stage-1 engines — they bundle summarization and don't expose clean tuples. Otter is the subject of *In re Otter.AI Privacy Litigation*, No. 5:25-cv-06911 (cross-referenced from the [Biometric Capture lens](../biometric-capture/README.md), which holds the verified docket).

The per-option data-posture column connects to the legal siblings ([What Is a Recording](../what-is-a-recording/README.md), [Biometric Capture](../biometric-capture/README.md), [Cross-Border & the AI Act](../cross-border-and-ai-act/README.md)) but **does not re-derive the law**. The operative cross-reference: a zero-retention mode is a *retention*-layer control — it shrinks BIPA § 15(a), GDPR Art. 5(1)(e), and the "audio to subpoena" surface, but the consent/lawful-basis duty (GDPR Art. 6, BIPA § 15(b)) fires on acquisition regardless. **Zero-retention is necessary, not sufficient.** Local-only is the only posture that needs no DPA, subprocessor, or transfer analysis at all.

### GQ4 — The two-path selection (trade-offs; final pick is A — Capture's call)

- **Path A — Commercial (general material):** **AssemblyAI Universal** (best independent accuracy among diarizing streamers, native real-time diarization, Streaming ZDR) **or Deepgram Nova-3** (`mip_opt_out`, self-hosting escape hatch, ~$0.46/hr). ElevenLabs Scribe v2 is the accuracy-max alternative but lacks live diarization. Gladia is the EU-confidential-leaning cloud option.
- **Path B — Local-only (client-confidential):** **Parakeet TDT 0.6B v2 + Silero VAD + wav2vec2 alignment + a diarizer** (Streaming Sortformer for 2–4 speakers; pyannote 3.1 for unknown/larger counts). Whisper large-v3 substitutes for multilingual counterparties. ~$0/hr marginal cost (owned GPU). Unbeatable "audio never left our infrastructure" audit story.
- **Decisive differences are NOT raw ASR accuracy** (the local-vs-best-commercial gap is now under ~2–4 WER points on the leaderboard, which Stage-2 extraction tolerates) **but (1) data posture and (2) diarization quality on the specific meeting profile.** **Recommendation: route by confidentiality, not accuracy** — Path B for client-confidential, Path A for general — mirroring the Sextant corpus's confidentiality routing. The final pick is A — Capture's design decision.

### GQ5 — Diarization reality check: does 2026 close the ~18.8% pyannote-3.1-on-AMI DER gap?

**Confirmed baseline:** pyannote 3.1 = **18.8% DER on AMI (headset, no collar, overlap included)** [verified from model card]; AVA-AVD crosstalk = 50.0%.

**Answer: partially — for the low-speaker-count case that matters to a consulting intake, but the gap remains open for dense audio.**
- **NVIDIA Streaming Sortformer** (open, CC-BY, NeMo, runs offline on 16 GB, streaming to 0.32 s) reaches **6.57% DER on 2-speaker CALLHOME and 4.88% on CH109** [verified] — a ~4× reduction for a 2-person intake. **But:** capped at 4 speakers, and on **DIHARD-III full (1–9 spk) = 18.91%** — essentially identical to pyannote's AMI 18.8%; the 5–9-speaker bucket is 42.56%.
- Independent **arXiv:2509.26177** confirms newer entrants beat pyannote 3.1 on AMI: pyannoteAI (commercial) 10.1%, Sortformer-v2-streaming 13.2%, vs. pyannote 3.1 17.1% (0.25 s collar) — **real ~4–7 DER-point progress, but still one-in-seven-to-ten seconds misattributed on 4-speaker meeting audio.**

**Verdict: the field narrows but does not eliminate the gap.** For a small (2–4 person) intake the diarizer is probably no longer the dominant error source; for dense/crosstalk/out-of-domain audio it remains ~18–50% DER. **Therefore the prior synthesis's load-bearing recommendation stands and strengthens: provenance pointers (`[start, end, speaker]` from Stage-1 carried through Stage-2) + a human-in-the-loop gate on speaker-attributed claims are non-negotiable**, because the practitioner cannot control the audio profile and no diarizer publishes a per-meeting confidence that would let review be skipped safely.

---

## Cross-Cutting Patterns

### Pattern 1: The open-weights frontier has reached commercial parity on English accuracy — but not on noisy field audio

- **Evidence:** Parakeet 6.05% / Canary-Qwen 5.63% on Open ASR Leaderboard vs. best APIs 2.2–5.2% on AA-WER v2 — under ~2–4 WER points, with the local stack running fully offline on 16 GB.
- **Confidence:** High on the *benchmark*; the numbers are verified primary data from two independent harnesses.
- **Counter-evidence:** The leaderboards are dominated by cleaner datasets; the prior lens's documented lab-to-meeting gap (Whisper LibriSpeech-clean 2.01% vs. AMI 15.95%) means neither path's leaderboard WER predicts real noisy-client-meeting WER. Parity is proven on the benchmark, not in the field — for either path.

### Pattern 2: "Zero retention" is real in 2026 but always footnoted — and never substitutes for consent

- **Evidence:** Deepgram (default no-train + self-host), Gladia (EU-default + zero tier), AssemblyAI (Streaming-only ZDR, async excluded, free tier can't opt out), ElevenLabs (Enterprise-gated). Each is genuine; each is conditional.
- **Confidence:** High — sourced from vendor docs, with the verifiable statements separated from `[vendor content]` certification claims.
- **Counter-evidence / cross-reference:** The legal siblings establish that even perfect ZDR leaves the acquisition/consent duty fully standing (GDPR Art. 6, BIPA § 15(b)) — ZDR is a retention-layer control. Disclosed posture ≠ actual posture (the Otter litigation). Read the DPA, not the marketing.

### Pattern 3: Diarization, not ASR, is the load-bearing failure mode — and it is profile-dependent

- **Evidence:** ASR is at parity and compute is abundant; DER is 5–13% for 2–4 speakers (Sortformer) but ~19% dense / ~50% crosstalk (pyannote + Sortformer DIHARD-full alike).
- **Confidence:** High — verified across the pyannote model card, the Sortformer model card, and the independent arXiv:2509.26177 comparison.
- **Counter-evidence:** For the specific small-group consulting case, the 2026 diarizers materially close the gap — so the failure mode is *conditional*, not constant. That conditionality is itself the argument for keeping the audit discipline: you cannot assume the favorable profile.

### Pattern 4: The provenance pointer is the throughline from the prior synthesis — reinforced, not superseded

- **Evidence:** Both ASR hallucination (unverified vendor suppression claims; Whisper-Zero "99%" `[vendor content]`) and diarization misattribution (profile-dependent, non-trivial) remain real. The `[start, end, speaker]` tuple → Stage-2 with HITL is the defense.
- **Confidence:** High as the architectural recommendation; it is the same conclusion the Transcription & Tooling and Two-Phase Bridge lenses reached, now confirmed against the 2026 toolchain.

---

## Contested Findings

### Does ASR hallucination suppression defeat the "audit discipline beats a better model" thesis?

- **The evidence says:** The prior synthesis's thesis — provenance + HITL are the reliable defense, model improvements are not — was calibrated to the 2024–2025 literature.
- **The counter-evidence says:** Gladia markets Whisper-Zero/Solaria as reducing hallucinations "by up to 99%" via a validation ensemble.
- **Review findings:** The gap review flagged that this open loop from the prior synthesis (Pattern 3) had been dropped; the correction was rolled in to Counter-Evidence #5.
- **Assessment:** The claim is **`[vendor content]`, independently unverified** — no benchmark of the 99% figure was located. **The thesis therefore holds**: keep the pointers regardless. If the claim is ever independently validated, the *commercial* path's audit burden could decrease; until then it does not.

### Is the commercial accuracy ranking trustworthy when it rests on one independent harness that recently re-versioned?

- **The evidence says:** AA-WER v2 is the best available independent commercial comparison (confirmed no-provider-compensation, run 4×/day).
- **The counter-evidence says:** It is one harness, ~8 hours of audio, and the v1→v2 change moved Nova-3 from a reported ~18.3% to 5.2% with no published changelog — independent harnesses are not stable ground truth either.
- **Review findings:** Source review flagged the single-harness reliance (already disclosed in Counter-Evidence #2); fact review verified every AA value and commended the refusal to propagate the stale figure.
- **Assessment:** Treat the AA-WER v2 *ordering* as indicative, not definitive. Validate any final pick on the practice's own representative audio.

---

## Actionable Takeaways

Addressed to the project's audience — senior developers moving into agent-managed consulting intake.

1. **Route by confidentiality before the conversation, not by accuracy.** Local-only Path B for client-confidential engagements; commercial Path A for general material. The raw-accuracy gap between them is now small enough that it is not the deciding factor.
2. **The local stack is real and cheap.** Parakeet TDT 0.6B v2 + Silero VAD + wav2vec2 alignment + Streaming Sortformer (2–4 spk) or pyannote 3.1 runs fully offline on a 16 GB RTX 4070 Ti Super, emits `[start, end, speaker]` tuples natively, and costs ~$0/hr marginal. Stage diarization sequentially to stay within VRAM.
3. **If you go commercial, Deepgram has the strongest posture and AssemblyAI the best independent accuracy among diarizing streamers.** Set `mip_opt_out=true` (Deepgram) or opt out of training + use Streaming ZDR (AssemblyAI). Avoid the free tier for any client work (AssemblyAI free cannot opt out). ElevenLabs is most accurate but lacks live diarization; Gladia is the EU-default choice.
4. **Do not trust any vendor WER/DER/latency/pricing number.** Use the Open ASR Leaderboard for local models and Artificial Analysis for commercial APIs; treat everything on a vendor page as a claim. Validate the final pick on your own representative audio.
5. **Keep the provenance pointer and the HITL gate — always.** Diarization is the load-bearing failure mode and it is profile-dependent: good for 2-person calls, ~20–50% DER for dense or crosstalk-heavy audio. You cannot assume the good case. Every speaker-attributed fact reaching a downstream planning system must carry a `[start, end, speaker]` pointer a human can check.
6. **Zero-retention is a retention control, not a consent control.** It shrinks BIPA § 15(a) and GDPR storage-limitation exposure, but the consent/lawful-basis duty fires on acquisition (see the legal sibling lenses). Pair the tooling choice with the consent script those lenses prescribe.

---

## Evidence Quality Assessment

- **Strongest evidence areas:** Local ASR accuracy (Open ASR Leaderboard, verified Table 3); diarization DER (pyannote and Sortformer model cards + independent arXiv:2509.26177, all verified); VRAM/feasibility (WhisperX repo + model cards); Deepgram/AssemblyAI data-posture specifics (verified from docs). The commercial accuracy ranking (AA-WER v2) is independent and verified but rests on a single harness.
- **Weakest evidence areas:** Streaming TTFT (no independent benchmark exists; all vendor claims); commercial diarization quality (not published at model-card rigor); WhisperPipe latency (single arXiv source); ASR hallucination-suppression claims (vendor only); field WER on real adverse client audio (undocumented for every option).
- **What we don't know:** Independent streaming-latency under non-ideal conditions; whether Whisper-Zero/Solaria's 99% hallucination-reduction holds independently; real-world WER/DER on a specific practice's noisy, accented, technical-vocabulary client meetings; the exact reason for the AA-WER v1→v2 shift.

---

## Sources of Uncertainty

1. **One independent commercial harness.** The commercial WER ranking depends on Artificial Analysis alone; its v1→v2 re-versioning shows the ground is not perfectly stable. The ordering is indicative.
2. **Benchmark ≠ field.** Every WER/DER number here is a benchmark figure; the prior lens's structural lab-to-meeting gap means none predicts performance on a real client meeting. Any final pick must be validated on the practice's own audio.
3. **Diarization protocol inconsistency.** Cross-source DER numbers (18.8% no-collar vs. 17.1% with-collar for pyannote on AMI) are only loosely comparable; the precise ranking among diarizers is softer than the figures suggest.
4. **Vendor posture is point-in-time and disclosed-not-audited.** ZDR tiers, training defaults, and subprocessor lists change, and disclosed posture is not proven posture (the live Otter litigation). Re-verify against a current DPA before committing.
5. **The fast-moving frontier.** ElevenLabs Scribe v2 (Jan 2026), AssemblyAI Universal-3 Pro, and Streaming Sortformer all landed inside the research window; any recommendation should be re-checked against current offerings before A — Capture commits.
