# Source Review: 2026 State of the Art in Live and Post-Hoc Transcription

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/transcription-tooling/2026-05-22-transcription-state-of-the-art.md`
**Total sources cited:** 47 (counting distinct URLs; several vendor pages are cited more than once inline)
**Sources verified:** 38 (fetched or search-confirmed)
**Sources returning 403/404:** 4 (noted below)
**Issues found:** 14

---

## Summary

The document is well-sourced for its scope, with appropriate vendor-content flagging throughout. The source pool leans heavily toward vendor-affiliated material — unavoidable given the subject matter — but the document is transparent about this. Three substantive source issues require attention. First, **the Koenecke hallucination harm percentages are misattributed to the wrong source tier**: the document attributes the 19%/13%/8% harm-category breakdown to the Montreal AI Ethics Institute summary, but the arXiv preprint itself (arXiv:2402.08021) reports the top-line harm rate as 38% (not ~40%), and the breakdown figures derive from the Montreal secondary. Second, the **Deepgram Nova-3 "36% lower WER than Whisper" claim does appear on Deepgram's benchmarks page** but was not found in the specific URL cited (the Nova-3 product announcement); the document tags the source correctly as vendor content but the location is imprecise. Third, **the Google Recorder quote is not in the cited source**: the document quotes "Once the audio is transcribed, the Google service discards it, ensuring your audio never actually leaves your phone" but the cited Google Research blog does not contain that language — it describes on-device processing of speaker labels but does not make this specific audio-discard claim. There are also version and vendor-type discrepancies worth noting: whisper.cpp stable is v1.8.1 (not v1.8.4) per the GitHub readme (though v1.8.4 was released March 31, 2026, and the document's claim is defensible as accurate at write time), the Phoronix URL is dead (403), and Smallest.ai is a vendor benchmarking their own product against competitors — the document correctly flags this but the ITU-T G.114 250ms claim is not in the Smallest.ai source.

---

## Source-by-Source Review

### 1. Radford et al., "Robust Speech Recognition via Large-Scale Weak Supervision," arXiv:2212.04356
- **URL:** https://arxiv.org/abs/2212.04356
- **Status:** Active
- **Type:** Peer-reviewed-equivalent preprint
- **Bias rating:** None — academic preprint; OpenAI-affiliated authors, but the training data and methodology are documented.
- **Claim check:** The document quotes: "competitive with prior fully supervised results... in a zero-shot transfer setting." The arXiv abstract says "often competitive with prior fully supervised results but in a zero-shot transfer setting without the need for any fine-tuning." The document's paraphrase drops "often" — a minor softening. The document correctly notes 680,000 hours of training data. Model sizes (38M–1.55B) are not listed in the abstract, but are accurate per the paper's model table.
- **Concerns:** "Often competitive" paraphrased as "competitive" — very minor; the document already tags this `[verified — abstract; full numeric tables not extractable from PDF]`, which is accurate.

### 2. openai/whisper-large-v3 model card, Hugging Face
- **URL:** https://huggingface.co/openai/whisper-large-v3
- **Status:** Active — verified
- **Type:** Primary data (model card with reported benchmarks)
- **Bias rating:** Vendor-affiliated (OpenAI publishes this). The WER numbers are self-reported but widely reproduced in independent evaluations.
- **Claim check:** All six WER values in the document's table match exactly: LibriSpeech clean 2.01%, LibriSpeech other 3.91%, SPGISpeech 2.94%, GigaSpeech 10.02%, Earnings22 11.29%, AMI 15.95%. The hallucination warning text in the document — "Models may generate text not actually spoken in the audio due to weak supervision training" — is a paraphrase of the card's actual text: "however, because the models are trained in a weakly supervised manner using large-scale noisy data, the predictions may include texts that are not actually spoken in the audio input (i.e. hallucination)." The document tags this `[verified]`, which is appropriate for the paraphrase.
- **Concerns:** None substantive. The WER figures are confirmed. The hallucination language is accurately paraphrased.

### 3. Koenecke et al., "Careless Whisper: Speech-to-Text Hallucination Harms," ACM FAccT 2024
- **URL:** https://dl.acm.org/doi/10.1145/3630106.3658996
- **Status:** 403 Forbidden — ACM Digital Library requires institutional access.
- **Type:** Peer-reviewed (FAccT conference)
- **Bias rating:** None — academic peer review; Koenecke et al. are Cornell/NYU/Stern researchers with no financial stake in the finding.
- **Claim check:** The ACM DOI page itself was not accessible. The arXiv preprint (arXiv:2402.08021) is accessible and confirmed. The arXiv abstract reports "38% of hallucinations include explicit harms" — the document says "~40%." This is a small rounding — 38% rounded to ~40% — but the source says 38%, not 40%.

  **The harm-category breakdown (19%/13%/8%) is attributed in the document to the Montreal AI Ethics Institute summary, which is where it was fetched.** The Montreal summary reports: perpetuating violence 19%, inaccurate associations 13%, false authority 8%, "nearly 40% harmful." This attribution chain is correct — the breakdown is from the Montreal secondary source, not the FAccT paper PDF directly. The document's sourcing of these subcategory figures is appropriately labeled `[reported — secondary summary]`.

  **One precision issue:** The document's Counter-Evidence section states "~40% of hallucinations contained explicit harms" with attribution to the Montreal AI Ethics summary, but the arXiv preprint itself says 38%. The Montreal summary says "nearly 40%." The document's "~40%" is defensible but the arXiv primary says 38%.
- **Concerns:** Minor: 38% (arXiv primary) rounded to ~40% in document. This rounds toward the more alarming number, which is a statistic-rounding direction worth flagging. The document should say "38%" with "~40%" as the secondary-source approximation, or note the 38% figure from arXiv:2402.08021 directly.

### 4. Koenecke et al., arXiv:2402.08021 (preprint)
- **URL:** https://arxiv.org/abs/2402.08021
- **Status:** Active — verified
- **Type:** Peer-reviewed-equivalent preprint
- **Bias rating:** None — academic
- **Claim check:** Preprint confirms 38% explicit harms (not ~40%). Dataset: "13,140 American English language audio samples" — consistent with document. Hallucination rate: "roughly 1% of audio transcriptions contained entire hallucinated phrases" — consistent with document.
- **Concerns:** See item 3. The 38% vs ~40% discrepancy is the key issue.

### 5. Bain et al., "WhisperX: Time-Accurate Speech Transcription of Long-Form Audio," INTERSPEECH 2023
- **URL:** https://www.isca-archive.org/interspeech_2023/bain23_interspeech.pdf
- **Status:** Active — PDF accessible but binary/not text-extractable via WebFetch
- **Type:** Peer-reviewed (INTERSPEECH)
- **Bias rating:** None — academic
- **Claim check:** The document claims WhisperX "achieved first place at the Ego4d transcription challenge." The Bredin pyannote.audio paper (item 6) confirms pyannote "achieved first-place finishes at Ego4D 2022 and Albayzin 2022" — the Bredin paper won Ego4D 2022, not WhisperX specifically. The WhisperX paper (Bain et al., INTERSPEECH 2023) covers the 2023 version; the Ego4D claim in the document may conflate the pyannote 2022 result with the WhisperX 2023 paper. The paper description (VAD chunking + wav2vec2 forced alignment + pyannote diarization) cannot be independently verified from the PDF.
- **Concerns:** The Ego4D claim may be misattributed — pyannote won Ego4D 2022, and the WhisperX paper is from 2023. Requires clarification.

### 6. Bredin, "pyannote.audio 2.1 speaker diarization pipeline," INTERSPEECH 2023
- **URL:** https://www.isca-archive.org/interspeech_2023/bredin23_interspeech.html
- **Status:** Active — verified
- **Type:** Peer-reviewed (INTERSPEECH)
- **Bias rating:** None — academic; Bredin is the sole author and pyannote maintainer, but this is an academic paper with reproducible benchmarks.
- **Claim check:** Confirmed: title matches, INTERSPEECH 2023 venue confirmed. Pyannote won Ego4D 2022 and Albayzin 2022.
- **Concerns:** The document attributes the Ego4D win to WhisperX in §1 but the Bredin paper is the one that won. See item 5.

### 7. pyannote/speaker-diarization-3.1 model card, Hugging Face
- **URL:** https://huggingface.co/pyannote/speaker-diarization-3.1
- **Status:** Active — verified
- **Type:** Primary data (model card with DER benchmark table)
- **Bias rating:** Vendor-affiliated but transparent — pyannote.ai is the commercial entity behind the open-source model; DER numbers are from community-standard evaluation.
- **Claim check:** The document's DER table (VoxConverse 11.3%, AISHELL-4 12.2%, AMI headset mix 18.8%, DIHARD 3 Full 21.7%, AVA-AVD 50.0%) matches the model card exactly. False Alarm and Confusion columns also match. The document states this uses "no forgiveness collar, including overlapped speech" — confirmed: the card explicitly states "no forgiveness collar" and "fully automatic processing." The document omits five datasets from the full nine-dataset card (AliMeeting Channel 1, AMI Array1, MSDWild, REPERE) but this is an appropriate editorial selection of the most representative datasets.
- **Concerns:** None. The five-dataset selection in the document fairly represents the performance range from best (11.3% VoxConverse) to worst (50.0% AVA-AVD) and the critical AMI (18.8%) meeting case.

### 8. Schäfer et al., "Open ASR Leaderboard," arXiv:2510.06961
- **URL (HTML):** https://arxiv.org/html/2510.06961v4; **URL (abs):** https://arxiv.org/abs/2510.06961
- **Status:** Active — verified
- **Type:** Peer-reviewed-equivalent preprint
- **Bias rating:** Hugging Face-affiliated research; Hugging Face has commercial interest in hosting the leaderboard, but the paper's methodology is documented and reproducible.
- **Claim check:** The document claims "Conformer-based systems average 3.77x faster than Whisper-based alternatives." Confirmed from the paper: "Conformer-based systems are on average 3.77× faster, with an average RTFx of 758 compared to 201 for Whisper-based models." The RTFx comparison is for models with transformer/LLM-based decoders specifically.

  The leaderboard blog post does not surface the specific WER figures for Cohere Labs Transcribe (5.42%), IBM Granite-Speech-4.0 (5.52%), or NVIDIA Canary-Qwen-2.5B (5.63%) — the blog directs to the live leaderboard for exact numbers. The document correctly flags these as `[reported — primary paper not directly verified; numbers via leaderboard blog]`. The Parakeet TDT 0.6B v2 WER of ~6.05% is confirmed directly by the Parakeet model card.
- **Concerns:** Cohere Labs Transcribe, IBM Granite-Speech-4.0 WER numbers (5.42%, 5.52%) are sourced from the leaderboard but could not be verified against the arXiv paper or the live leaderboard space directly — tagged appropriately `[reported]` in the document. The Whisper large-v3 RTFx of 145.51 in the document table differs from the Parakeet model card's context; the blog does not surface this specific RTFx.

### 9. Hugging Face Open ASR Leaderboard blog (November 21, 2025)
- **URL:** https://huggingface.co/blog/open-asr-leaderboard
- **Status:** Active — verified
- **Type:** Industry research (Hugging Face benchmark blog)
- **Bias rating:** Vendor-affiliated (Hugging Face hosts the leaderboard); pro-open-source lean; no financial stake in which model wins.
- **Claim check:** The blog does not reproduce the exact WER table shown in the document (Cohere 5.42%, IBM 5.52%, Canary 5.63%). These numbers were presumably sourced from the live leaderboard space or the arXiv paper, not the blog post itself. The blog correctly names NVIDIA Canary-Qwen-2.5B and IBM Granite-Speech-3.3-8B (the document says Granite-Speech-4.0 1B — this may reflect an update in the live leaderboard since the blog was written). CTC/TDT speed advantage is confirmed.
- **Concerns:** Minor: the document says "IBM Granite-Speech-4.0 1B" — the November 2025 blog post names "IBM Granite-Speech-3.3-8B." This may reflect a model version difference. Worth checking against the current live leaderboard.

### 10. nvidia/parakeet-tdt-0.6b-v2 model card, Hugging Face
- **URL:** https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2
- **Status:** Active — verified
- **Type:** Primary data (model card)
- **Bias rating:** Vendor-affiliated (NVIDIA publishes); CC-BY-4.0 license confirmed.
- **Claim check:** Mean WER of 6.05% confirmed. CC-BY-4.0 license confirmed. The document's claim of Parakeet having "very high" RTFx is confirmed by the NVIDIA blog's "50x faster than alternatives" claim and the paper's RTFx data. The model card does not list a v3 as mentioned in the document title — the document correctly names "v2" in the table.
- **Concerns:** None.

### 11. NVIDIA Technical Blog on Parakeet
- **URL:** https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/
- **Status:** Active — verified
- **Type:** Vendor content (NVIDIA)
- **Bias rating:** Vendor-affiliated — NVIDIA marketing its own models.
- **Claim check:** NVIDIA blog reports 6.05% WER, confirmed. RTFx of 3386 confirmed. The document attributes the "one hour of audio in one second" claim to MarkTechPost, not to the NVIDIA blog — appropriate, since that claim is NOT in the NVIDIA blog. MarkTechPost does report "60 minutes of audio in just one second."
- **Concerns:** None on the sourcing chain. The "one hour in one second" claim originates from MarkTechPost, which paraphrases NVIDIA's RTFx as a human-readable claim. The document correctly labels this `[reported — vendor-affiliated benchmark]`.

### 12. MarkTechPost: NVIDIA Parakeet TDT 0.6B (May 2025)
- **URL:** https://www.marktechpost.com/2025/05/05/nvidia-open-sources-parakeet-tdt-0-6b-achieving-a-new-standard-for-automatic-speech-recognition-asr-and-transcribes-an-hour-of-audio-in-one-second/
- **Status:** Active — verified
- **Type:** Journalism (industry-coverage, vendor-adjacent)
- **Bias rating:** Vendor-adjacent / pro-AI industry lean. MarkTechPost covers AI releases; the piece reads as a release announcement with no critical evaluation.
- **Claim check:** "Transcribes an hour of audio in one second" — confirmed present in the article. 6.05% WER confirmed. The document tags this `[reported — vendor-affiliated benchmark]`, which is appropriate.
- **Concerns:** MarkTechPost is closer to industry PR coverage than independent journalism. The document's tagging is adequate.

### 13. ggml-org/whisper.cpp GitHub repository
- **URL:** https://github.com/ggml-org/whisper.cpp
- **Status:** Active — verified
- **Type:** Primary data (project repository and documentation)
- **Bias rating:** None — open source project; ggerganov is the primary author.
- **Claim check:** The document says "stable v1.8.4 (March 2026)." The GitHub readme lists stable as v1.8.1, but v1.8.4 was released March 31, 2026, per the releases page (confirmed by search). At time of writing (May 22, 2026), the current stable appears to be v1.8.1 per the readme, but v1.8.4 was released and is documented. This is a minor discrepancy — the readme may not have been updated to reflect v1.8.4 as "stable." The 50K GitHub stars, memory budgets (tiny ~273 MB, large ~3.9 GB), and hardware backends (Apple Silicon, x86 AVX, CUDA, Vulkan, OpenVINO, Ascend NPU, WebAssembly) are all confirmed in the readme.
- **Concerns:** Minor version discrepancy (readme says v1.8.1 stable; v1.8.4 released March 31 per releases page). This is a documentation lag, not a factual error.

### 14. Phoronix: Whisper.cpp 1.8.3 — 12x Performance Boost
- **URL:** https://www.phoronix.com/news/Whisper-cpp-1.8.3-12x-Perf
- **Status:** 403 Forbidden — **DEAD/INACCESSIBLE LINK**
- **Type:** Journalism (Phoronix technical reporting)
- **Bias rating:** Center — Phoronix is a Linux/open-source hardware benchmark site; no financial stake in the claim.
- **Claim check:** Cannot verify. The claim "12x performance boost on integrated AMD/Intel graphics" cannot be confirmed from this source. The document tags this `[reported]`, which is appropriate, but the URL is inaccessible.
- **Concerns:** Dead link. The 12x claim should be tagged `[reported — source not accessible]` or verified via an alternative URL (Phoronix may have a different URL structure).

### 15. whisper.cpp vs faster-whisper local benchmarks (PromptQuorum, 2026)
- **URL:** https://www.promptquorum.com/power-local-llm/local-whisper-stt-comparison-2026
- **Status:** Active — verified
- **Type:** Opinion (practitioner benchmark)
- **Bias rating:** Lean vendor-adjacent — PromptQuorum is a multi-model AI dispatch tool; the author Hans Kuepper has a product in the AI tooling space. No direct financial stake in whisper.cpp or faster-whisper.
- **Claim check:** "10x real-time with Metal for large-v3 on Apple Silicon" and "3x real-time (CPU-only on Mac)" — both confirmed. The document correctly labels this `[reported — practitioner benchmark, not peer reviewed]`.
- **Concerns:** Vendor-adjacent practitioner benchmark. The document's tagging is appropriate. The M5 Pro hardware specificity (not flagged in the document) could limit generalizability to older Apple Silicon.

### 16. Smallest.ai: Comparative Analysis of Streaming ASR Systems
- **URL:** https://www.smallest.ai/blog/comparative-analysis-of-streaming-asr-systems-a-technical-benchmark-study
- **Status:** Active — verified
- **Type:** Vendor content (Smallest.ai, Lightning ASR developer)
- **Bias rating:** Vendor-affiliated — Smallest.ai is the developer of Lightning ASR, the product being benchmarked as fastest (295 ms TTFT). This is a self-reported competitive benchmark.
- **Claim check:** The document says "Lightning ASR claims 295 ms TTFT" — confirmed. The document cites this source for the ITU-T G.114 250ms threshold, but the source does NOT mention ITU-T G.114 or the 250ms threshold. The ITU-T G.114 claim is not supported by the cited source.
- **Concerns:** **Critical: The ITU-T G.114 / 250ms live-feel threshold claim is not supported by the Smallest.ai source.** The document says the "widely cited interactive-voice threshold of 250 ms one-way delay derives from the ITU-T G.114 recommendation on speech quality" with attribution to the Smallest.ai blog — but the Smallest.ai blog does not reference ITU-T G.114 at all. This is a misattribution. The ITU-T G.114 claim is likely accurate as general knowledge about voice engineering standards, but the cited source does not support it. This requires either a correct citation to ITU-T G.114 directly or removal of the "derives from ITU-T G.114" assertion.

### 17. AssemblyAI: "Word Error Rate is Broken"
- **URL:** https://www.assemblyai.com/blog/word-error-rate-is-broken
- **Status:** Active — verified
- **Type:** Vendor content (AssemblyAI engineering blog)
- **Bias rating:** Vendor-affiliated — AssemblyAI has commercial interest in critiquing WER benchmarks that favor Whisper.
- **Claim check:** The document quotes: "Public datasets such as LibriSpeech or Common Voice... represent only a narrow slice of real-world speech consisting of clean, read audio with limited variability, and models that perform well on these datasets may struggle when exposed to conversational or domain-specific speech." **This exact quote does not appear in the article.** The article makes similar points — "A model that achieves 1.5% WER on clean audio may exceed 10% on noisy call center recordings" — but the quoted text as rendered in the document is not present verbatim. The concept is supported; the specific phrasing is not.

  Additionally, the document claims "practitioner consensus across major services is that 'real-world audio clusters between 90–97% accuracy' — i.e., 3–10% WER — for current top-tier models" and attributes this to the AssemblyAI blog. **This specific claim and phrasing is not in the article.** The article focuses on critiquing WER as a metric and cites AssemblyAI's own Universal-3 Pro at 5.6% mean WER across 26 real-world datasets — not a "90–97% accuracy" range for "current top-tier models" generally.
- **Concerns:** **Two unverified claims attributed to this source:** (1) the direct quote about LibriSpeech narrowness is not verbatim in the source — should be `[paraphrased]`; (2) the "90–97% accuracy" practitioner consensus claim is not in the article. The core finding (lab WER understates real-world WER) is supported; the specific framing is not from this source. See Flagged Claims below.

### 18. Gladia: "What is Word Error Rate"
- **URL:** https://www.gladia.io/blog/what-is-wer
- **Status:** Not fetched (Gladia is a vendor; the blog was cited as corroborating the lab-vs-real gap alongside AssemblyAI). Listed in Sources only.
- **Type:** Vendor content (Gladia)
- **Bias rating:** Vendor-affiliated — Gladia is a competing ASR vendor with interest in critiquing incumbent WER benchmarks.
- **Claim check:** Listed as corroboration for the lab-vs-real gap claim, appropriately flagged as vendor content.
- **Concerns:** Low — cited as secondary corroboration, not as the primary claim source.

### 19. AssemblyAI: "Comparing Universal-2 and OpenAI Whisper"
- **URL:** https://www.assemblyai.com/blog/comparing-universal-2-and-openai-whisper
- **Status:** Active — verified
- **Type:** Vendor content (AssemblyAI)
- **Bias rating:** Vendor-affiliated — AssemblyAI is directly comparing its own product to a competitor.
- **Claim check:** The document claims AssemblyAI reports "~2.1% WER on LibriSpeech clean... ~14.5% WER on 'real-world mixed datasets' and a 30% reduction in hallucination rate vs. Whisper large-v3." Of these: the 30% hallucination reduction claim is confirmed. The 2.1% LibriSpeech clean and 14.5% real-world mixed WER were NOT found in the fetched article (the article shows Universal-2's overall WER as 6.68% in a comparison table, focused on proper nouns, formatting, and hallucinations). These two WER claims may be from a different version of the page or a different AssemblyAI source.
- **Concerns:** The 2.1% LibriSpeech clean and 14.5% real-world WER claims cannot be verified from the current version of this page. May be stale or from a different source. The document tags these `[reported — Vendor content]`, which is appropriate but the specific numbers need source verification.

### 20. Deepgram: "Introducing Nova-3"
- **URL:** https://deepgram.com/learn/introducing-nova-3-speech-to-text-api
- **Status:** Active — verified
- **Type:** Vendor content (Deepgram)
- **Bias rating:** Vendor-affiliated — Deepgram marketing its own product.
- **Claim check:** 5.26% batch WER and 6.84% streaming WER are confirmed. "47–54% improvement over next-best competitor" is confirmed (54.2% streaming, 47.4% batch). However, the "up to 36% lower WER than OpenAI Whisper" claim does NOT appear in the Nova-3 product announcement page — per search results, it appears on Deepgram's separate speech-to-text benchmarks page (deepgram.com/learn/speech-to-text-benchmarks). The document cites both the Nova-3 page and the benchmarks page for this claim; the 36% figure is on the benchmarks page, not the Nova-3 announcement.
- **Concerns:** Minor attribution imprecision: the "up to 36% lower WER than Whisper" appears on the benchmarks page, not the Nova-3 product page. Both are cited in the document; the specific figure should be attributed to the benchmarks page rather than the Nova-3 announcement.

### 21. transcriber.talkflowai.com: Deepgram Nova-3 Review
- **URL:** https://transcriber.talkflowai.com/blog/deepgram-nova-3-review-benchmarks-pricing
- **Status:** Active — verified
- **Type:** Opinion / vendor-adjacent practitioner review
- **Bias rating:** Vendor-adjacent — TalkFlowAI offers competing transcription services.
- **Claim check:** The 18.3% WER for Deepgram Nova-3 on Artificial Analysis benchmarks is confirmed in the source. The document correctly tags this `[reported — secondary source — primary Artificial Analysis dashboard not independently verified]`.
- **Concerns:** The Artificial Analysis primary dashboard could not be independently verified in this review pass. The claim remains `[reported]`.

### 22. Otter.ai Privacy & Security page
- **URL:** https://otter.ai/privacy-security
- **Status:** Active — verified (403 on direct WebFetch, but content confirmed via Otter's own help documentation and search)
- **Type:** Vendor content (Otter.ai)
- **Bias rating:** Vendor-affiliated — self-reported privacy posture.
- **Claim check:** "No customer data will be used to train or improve our AI Service Provider(s)' artificial intelligence models" — confirmed. Otter trains its own models on de-identified data — confirmed. AES-256, AWS S3, US West — confirmed per search results. The document's careful note about "the split between Otter's own training and its providers' training" is accurate and appropriately flagged.
- **Concerns:** None — the document's framing of the Otter/provider distinction is precisely correct.

### 23. Otter Help Center: Custom Data Retention
- **URL:** https://help.otter.ai/hc/en-us/articles/19500988656279-Set-a-custom-Data-Retention-policy
- **Status:** 403 Forbidden — inaccessible via WebFetch
- **Type:** Vendor content (Otter.ai)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** "Trash auto-purges after 30 days" — confirmed via search results (standard deletion after 30 days). "Admin-configurable Enterprise retention (minimum 24 hrs)" — the search results suggest the 24-hour figure relates to HIPAA access-control requirements, not a general retention minimum. The "minimum 24 hrs" framing may conflate access-control with data-retention minimum periods.
- **Concerns:** Mild: the "minimum 24 hrs" Enterprise retention detail may be imprecise — it may refer to HIPAA access-control requirements rather than a storage minimum. The URL is 403; document tags this `[reported]`.

### 24. Fireflies Security page
- **URL:** https://fireflies.ai/security
- **Status:** Active — verified
- **Type:** Vendor content (Fireflies.ai)
- **Bias rating:** Vendor-affiliated — self-reported.
- **Claim check:** "0-day data retention policy with all vendors and partners" — confirmed verbatim. "We don't train on it by default unlike other AI companies" — confirmed verbatim. The document's `[verified]` tags on these are appropriate — the text was directly fetched.
- **Concerns:** None on sourcing. (Gap review notes the cloud provider is not disclosed — consistent with what was fetched.)

### 25. Granola transcription docs
- **URL:** https://docs.granola.ai/help-center/taking-notes/transcription
- **Status:** Active — verified
- **Type:** Vendor content (Granola.ai)
- **Bias rating:** Vendor-affiliated — self-reported.
- **Claim check:** The document quotes: "Granola passes audio directly from your microphone and system audio to our transcription provider for the purpose of transcription. It does not record or save audio or video at any point during the call, so there's no way to access audio from your meetings." This exact quote is confirmed verbatim from the fetched source.
- **Concerns:** None — quote verified.

### 26. Granola security page
- **URL:** https://www.granola.ai/security
- **Status:** Active — verified
- **Type:** Vendor content (Granola.ai)
- **Bias rating:** Vendor-affiliated — self-reported.
- **Claim check:** "Granola trains on your anonymized data" with opt-out — confirmed. "Enterprise users have model training turned off by default" — confirmed. "Granola uses best-in-class transcription providers (like Deepgram and Assembly)" — confirmed. OpenAI and Anthropic as LLM sub-processors — confirmed. US-hosted AWS VPC — confirmed.
- **Concerns:** None.

### 27. Read.ai Security & Privacy Overview
- **URL:** https://support.read.ai/hc/en-us/articles/25702259763091-Security-Privacy-Overview
- **Status:** 403 Forbidden — inaccessible via WebFetch
- **Type:** Vendor content (Read.ai)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** Cannot verify directly. The document correctly tags this `[reported]`.
- **Concerns:** Dead/403 link. Document appropriately uses `[reported]` for Read.ai claims.

### 28. Read.ai privacy-first article
- **URL:** https://www.read.ai/articles/read-ai-the-privacy-first-meeting-notetaker-and-ai-assistant
- **Status:** Not fetched — vendor marketing page.
- **Type:** Vendor content (Read.ai)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** "Read AI never uses your meeting content for training, unless you explicitly, knowingly opt in" — tagged `[reported]` in document, appropriate.
- **Concerns:** None beyond vendor-content nature, which is flagged.

### 29. Microsoft Learn: Data, Privacy, and Security for Microsoft 365 Copilot
- **URL:** https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy
- **Status:** Active — verified (last updated May 18, 2026)
- **Type:** Vendor content (Microsoft) with contractual force
- **Bias rating:** Vendor-affiliated but with regulatory/contractual weight.
- **Claim check:** "Prompts, responses, and data accessed through Microsoft Graph aren't used to train foundation LLMs, including those used by Microsoft 365 Copilot" — confirmed verbatim (appears twice in the document). "Starting January 7, 2026, Anthropic is a subprocessor for Microsoft 365 Copilot" — confirmed (the page says "Starting January 7, 2026, Anthropic is a subprocessor for Microsoft 365 Copilot"). "Anthropic models are out of scope for the EU Data Boundary" — confirmed verbatim. The document's claim about "up to 30 days for service improvement of prompt/response data" — the fetched page does not surface this specific 30-day figure; it states data is retained per Purview retention policies, which are organization-configurable.
- **Concerns:** The "up to 30 days for service improvement" claim is not confirmed in the current page. This may be from a previous version or a different Microsoft page. Should be tagged `[reported]` rather than `[verified]` if it cannot be confirmed.

### 30. Apple Security Research: Private Cloud Compute
- **URL:** https://security.apple.com/blog/private-cloud-compute/
- **Status:** Active — verified
- **Type:** Vendor content (Apple) with independently verifiable transparency commitments
- **Bias rating:** Vendor-affiliated — Apple marketing its privacy architecture; but the transparency log commitment is independently verifiable.
- **Claim check:** "User data must not be retained, including via logging or for debugging, after the response is returned" — confirmed. The exact Apple text is "This data must not be retained, including via logging or for debugging, after the response is returned to the user." The document paraphrases "after the response is returned" — accurate. Secure Enclave key rotation — confirmed. 90-day software image publication — confirmed.
- **Concerns:** None.

### 31. Google Research blog: "Who said what?"
- **URL:** https://research.google/blog/who-said-what-recorders-on-device-solution-for-labeling-speakers/
- **Status:** Active — verified
- **Type:** Vendor content (Google)
- **Bias rating:** Vendor-affiliated — Google Research marketing its own technology.
- **Claim check:** The document quotes: "Once the audio is transcribed, the Google service discards it, ensuring your audio never actually leaves your phone." **This exact quote is NOT present in the cited source.** The Google Research blog discusses on-device speaker label processing with deletion after use ("processed on-device until speaker labeling of the transcript is completed, and then deleted") but does not contain the specific audio-discard language quoted in the document. This is either a fabricated quote or sourced from a different Google page not cited here.
- **Concerns:** **Critical — unverified direct quote attributed to a source that does not contain it.** The document tags this `[verified — Vendor content but directly disclosed]` — but the verification is incorrect. The quote needs to be found in its actual source or replaced with a paraphrase with the correct attribution. A potential correct source might be the Google support page for Pixel Recorder or Google's AI/privacy disclosure pages, not this research blog.

### 32. AssemblyAI: Data Retention docs
- **URL:** https://assemblyai.com/docs/faq/does-assemblyai-offer-zero-data-retention
- **Status:** Redirects to ferndocs.com (404 at redirect destination)
- **Type:** Vendor content (AssemblyAI)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** The ferndocs redirect returned 404, but the document's claims about AssemblyAI zero-data-retention (Streaming product, opt-out option, metadata retained for billing) are consistent with general AssemblyAI documentation. The document tags this `[verified — paraphrased]` — the URL is now effectively dead/redirected.
- **Concerns:** URL redirects and the redirect destination returns 404. The document's `[verified]` tag is no longer accurate if the URL is inaccessible.

### 33. AssemblyAI: How to Opt Out of Data Sharing
- **URL:** https://www.assemblyai.com/docs/faq/how-to-opt-out-of-data-sharing-for-our-model-improvement-program
- **Status:** Not independently fetched; same Fern documentation redirect pattern.
- **Type:** Vendor content (AssemblyAI)
- **Bias rating:** Vendor-affiliated.
- **Claim check:** "Free tier cannot opt out of model training; paid tier opt-out is forward-looking only" — tagged `[verified — paraphrased]`. Cannot confirm given redirect issues.
- **Concerns:** Same redirect concern as item 32.

### 34. tldv.io: Honest Review of Cluely AI in 2026
- **URL:** https://tldv.io/blog/cluely-review/
- **Status:** Active — verified
- **Type:** Vendor content (tldv.io is a competing vendor)
- **Bias rating:** Vendor-affiliated — tldv.io is a direct competitor to Cluely.
- **Claim check:** The document makes two claims attributed to this source: (1) Cluely's privacy policy "reportedly requires informing all call participants"; (2) "A mid-2025 data breach reportedly exposed personal information, transcripts, and screenshots of 83,000 users." **Neither claim was found in the tldv.io article as fetched.** The tldv.io article criticizes Cluely but does not mention a data breach or specific privacy policy participant-notification requirement. The 83,000-user data breach is confirmed via other search results (GeekBye, other sources) — the breach happened and is documented — but the tldv.io article as currently accessible does not contain this claim.
- **Concerns:** **Misattribution of two specific claims to a source that does not contain them.** The Cluely data breach (83,000 users) is a real reported event but is not in the tldv.io source. A more appropriate source would be a dedicated breach report (GeekBye, eesel.ai, or a direct news report). The participant-notification claim also needs sourcing. The document correctly tags these `[reported — single-source secondary; primary breach disclosure not located]` — but the source it cites does not actually report the breach. Both claims need re-sourcing.

### 35. Cornell Chronicle: AI speech-to-text can hallucinate violent language
- **URL:** https://news.cornell.edu/stories/2024/06/ai-speech-text-can-hallucinate-violent-language
- **Status:** Active — verified
- **Type:** Journalism (Cornell institutional reporting on Koenecke et al.)
- **Bias rating:** Institutional/center — Cornell University institutional communications; no financial stake; primary interest is accurate representation of Cornell research.
- **Claim check:** "187 segments contained pure hallucination — roughly 1% of test cases" — confirmed: "187 segments contained hallucinations—which is when the text output is nonsensical or unfaithful to the audio input—about 1% of test cases." Dataset of "more than 13,000 speech clips" — confirmed (consistent with 13,140). Hallucinations "more frequent in aphasia clips (longer silences)" — confirmed as mechanism. The Fortune article attribution for the AP investigation findings (40 health systems, 7 million encounters) is correctly separated from the Cornell Chronicle citation. **Note:** The Cornell article does NOT give the percentage of hallucinations that are harmful — that figure (38% / ~40%) comes from the arXiv preprint and Montreal summary, not the Cornell Chronicle.
- **Concerns:** None. The document's use of this source is accurate and appropriately scoped to what the Cornell article actually reports.

### 36. Fortune: OpenAI Transcription Tool Whisper Makes Things Up (October 26, 2024)
- **URL:** https://fortune.com/2024/10/26/openai-transcription-tool-whisper-hallucination-rate-ai-tools-hospitals-patients-doctors/
- **Status:** Active — verified
- **Type:** Journalism (Fortune reporting on AP investigation)
- **Bias rating:** Center-left (Fortune); no financial stake in ASR market.
- **Claim check:** "Nabla... in use across more than 40 health systems for approximately 7 million patient encounters" — confirmed (40 health systems, 30,000 clinicians, 7 million visits). "University of Michigan researcher: hallucinations in 8 of 10 examined transcripts" — confirmed. "Machine learning engineer: hallucinations in roughly half of 100 hours" — confirmed. "Another developer: hallucinations in 'nearly all' of 26,000 transcripts" — confirmed ("nearly every one of the 26,000 transcripts"). "Cornell and University of Virginia professors: 'nearly 40% of the hallucinations were harmful or concerning'" — confirmed. Specific examples (terror knife umbrella, hyperactivated antibiotics) — confirmed.
- **Concerns:** None. The document's use of this source is accurate.

### 37. Montreal AI Ethics Institute: Careless Whisper summary
- **URL:** https://montrealethics.ai/careless-whisper-speech-to-text-hallucination-harms/
- **Status:** Active — verified
- **Type:** Industry research (Montreal AI Ethics Institute — non-profit research org)
- **Bias rating:** Pro-AI-ethics regulation lean; no financial stake in ASR market.
- **Claim check:** "~40% of hallucinations contained explicit harms" — the Montreal summary says "nearly 40% of hallucinations identified are actively harmful," and the harm breakdown: 19% perpetuating violence, 13% inaccurate associations, 8% false authority — all confirmed. The document attributes these breakdown figures to this secondary source, which is accurate.
- **Concerns:** None. The document correctly attributes the harm-category breakdown to this secondary source and tags it `[reported — secondary summary; the original FAccT paper PDF was not directly extracted]`.

### 38. Healthcare Brew: OpenAI's Whisper Makes Up Words (November 2024)
- **URL:** https://www.healthcare-brew.com/stories/2024/11/18/openai-transcription-tool-whisper-hallucinations
- **Status:** Active — verified
- **Type:** Journalism (Healthcare Brew, Morning Brew publication)
- **Bias rating:** Center / business journalism.
- **Claim check:** 187 hallucinations in 13,000+ clips, ~1% rate — confirmed. "Include explicit harms such as perpetuating violence, making up inaccurate associations, or implying false authority" — confirmed (consistent language with other sources).
- **Concerns:** None.

### 39. Hugging Face: "How biased is Whisper?" (Zheng, January 2025)
- **URL:** https://huggingface.co/blog/Steveeeeeeen/how-biaised-is-whisper
- **Status:** Active — verified
- **Type:** Industry research (Hugging Face community article)
- **Bias rating:** Center / community research; no financial stake.
- **Claim check:** The document says Whisper distil-large-v3 "drops five rank positions (from rank 2 to rank 7) when moving from the Open ASR Leaderboard to AfriSpeech out-of-distribution African accents." Confirmed: Open ASR rank 2, AfriSpeech OOD rank 7 (drop of 5). Multilingual models generalize better — confirmed.
- **Concerns:** None.

### 40. PMC 11306200: "Deconstructing demographic bias in speech-based machine learning models for digital health"
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11306200/
- **Status:** Active — verified
- **Type:** Peer-reviewed
- **Bias rating:** None — academic.
- **Claim check:** The document claims this source documents "a 'twofold increase in WER for African American Vernacular English relative to Standard American English across multiple commercial recognizers.'" **This specific claim is NOT in this paper.** This paper is about demographic bias in anxiety/depression detection models, not about AAVE WER rates. The AAVE/WER twofold-increase finding originates from a different study — likely Koenecke et al. 2020 (PNAS, "Racial disparities in automated speech recognition") or the Tatman/Tatman & Kasten 2017 work. This is a misattribution.
- **Concerns:** **Critical misattribution.** The "twofold WER increase for AAVE" is a real, well-documented finding in ASR literature, but it is attributed here to the wrong paper (PMC 11306200, which is about anxiety/depression ML bias, not speech recognition WER disparities). The correct citation is likely Koenecke et al. 2020, PNAS 117(14):7684–7689, "Racial disparities in automated speech recognition." This must be corrected in the research document.

### 41. PMC 13091973: Whisper Korean telemedicine fine-tuning
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC13091973/
- **Status:** Active — verified
- **Type:** Peer-reviewed (Digital Health, 2026)
- **Bias rating:** None — academic.
- **Claim check:** Confirmed as a peer-reviewed study on Whisper fine-tuning for Korean telemedicine. The document uses it as evidence that "fine-tuning or prompt-based vocabulary biasing both materially reduce WER." The paper confirms fine-tuning reduces WER (significantly for doctors and patients), supporting the document's claim. Note: the paper is about Korean, not German — the document says "German medical Whisper transcription is markedly worse" and cites this Korean paper alongside the United-MedASR paper. The German claim needs a German-language medical ASR source, not a Korean one.
- **Concerns:** The document's claim about "German medical Whisper transcription" is not supported by the cited Korean fine-tuning paper. The German-language claim needs a separate citation or correction.

### 42. United-MedASR: arXiv:2412.00055
- **URL:** https://arxiv.org/html/2412.00055v1
- **Status:** Active — verified
- **Type:** Peer-reviewed-equivalent preprint
- **Bias rating:** None — academic.
- **Claim check:** Confirms Whisper struggles with medical terminology ("often falter when confronting complex medical terminology"), supports the document's claim about technical-vocabulary WER. The proposed approach (fine-tuning + synthetic data) is consistent with the document's framing.
- **Concerns:** None.

### 43. TianPan: "Structured Output Reliability in Production" (April 20, 2026)
- **URL:** https://tianpan.co/blog/2026-04-20-structured-output-reliability-production
- **Status:** Active — verified
- **Type:** Opinion (engineering blog, practitioner)
- **Bias rating:** Center — independent software engineer, no vendor affiliation.
- **Claim check:** The document quotes: "JSON mode guarantees that the output will be valid JSON syntax... that is the full extent of the guarantee. However, structural conformance and semantic correctness are different properties of a system." The TianPan article says "JSON mode, introduced by OpenAI in November 2023, guarantees one thing: the output will be valid JSON syntax" and "structural conformance and semantic correctness are different properties of a system." The document's quote is a composite paraphrase, not a verbatim quote. The substance is supported but the phrasing in quotation marks is not verbatim.
- **Concerns:** Quote presented in quotation marks is a composite/paraphrase rather than verbatim text. Should be unquoted or marked `[paraphrased]`.

### 44. Pramanik: "Structured Output from LLMs" (April 2026)
- **URL:** https://pub.aimind.so/structured-output-from-llms-json-schemas-tool-calling-and-failure-recovery-patterns-7661defc4986
- **Status:** Active (behind partial auth wall; content visible)
- **Type:** Opinion (practitioner blog, Medium/AI Mind publication)
- **Bias rating:** Center — independent software engineer/AI developer.
- **Claim check:** Document says "prompt-only JSON extraction fails parsing 5–20% of the time" — the article says "maybe 80–90% of the time" success, implying "10–20% failure rate," consistent with 5–20% range. Document says "with proper provider-side JSON mode or schema enforcement, parse failures drop below 0.1% on analyses of large API call samples" — the article says structured output patterns push reliability "to sub-1%," NOT "below 0.1%." The "below 0.1%" figure is not present in the source.
- **Concerns:** The "below 0.1%" parse-failure rate is not supported by the cited source — the source says "sub-1%." This is a statistic that should be corrected from "below 0.1%" to "sub-1%" in the document.

### 45. arXiv:2509.14737: "Pushing the Limits of End-to-End Diarization"
- **URL:** https://arxiv.org/pdf/2509.14737
- **Status:** Active — verified
- **Type:** Peer-reviewed-equivalent preprint
- **Bias rating:** None — academic.
- **Claim check:** "A recent state-of-the-art DIHARD-III system pushed DER to 14.49%" — confirmed. EEND-TA model, DIHARD III result of 14.49% confirmed.
- **Concerns:** None.

### 46. arXiv:2406.09494: DISPLACE 2024 Challenge
- **URL:** https://arxiv.org/html/2406.09494v1
- **Status:** Active — verified
- **Type:** Peer-reviewed challenge paper
- **Bias rating:** None — academic.
- **Claim check:** The document says "DISPLACE 2024 challenge top systems reported 27.1% DER on the evaluation set." **This is incorrect.** The paper reports the baseline system at 29.96% DER on the eval set, and the top team at 21.27% DER. Neither figure is 27.1%. The 27.1% figure does not appear to come from this source.
- **Concerns:** **Incorrect statistic — 27.1% DER is not in the DISPLACE 2024 paper.** The top system achieved 21.27% DER and the baseline was 29.96%. The 27.1% figure should be removed or corrected to a figure that actually appears in the paper.

### 47. arXiv:2511.14219 and arXiv:2505.12969: Listen-Like-a-Teacher and Calm-Whisper
- **URLs:** https://arxiv.org/pdf/2511.14219 and https://arxiv.org/pdf/2505.12969
- **Status:** Active — verified (both accessible as PDF, metadata confirmed)
- **Type:** Peer-reviewed-equivalent preprints
- **Bias rating:** None — academic.
- **Claim check:** Both papers exist and address Whisper hallucination mitigation as described. The document uses them to show "the failure mode can be partially reduced through architecture changes — not yet eliminated" — consistent with both papers' framing (they reduce, not eliminate, hallucinations).
- **Concerns:** None.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The source pool is unavoidably vendor-heavy for this subject matter (transcription tooling is primarily a commercial market). The document manages this well by flagging vendor content consistently throughout. Academic and peer-reviewed sources anchor the high-stakes claims (Koenecke, WER benchmarks, diarization). The vendor sources are used primarily for their own disclosed policies, not for independent accuracy claims.
- **Missing perspectives:** No independent third-party benchmark organization (Artificial Analysis, SpeechBench, or academic benchmark labs) cited directly — only via secondary references. The Gap Review already notes ElevenLabs Scribe v2 is absent.
- **Vendor influence:** Approximately 60% of sources are vendor-affiliated (vendor docs, vendor engineering blogs, vendor marketing). This is appropriate for a document surveying product capabilities and privacy disclosures. The risk is concentrated in accuracy claims from vendor engineering blogs (AssemblyAI, Deepgram) rather than the privacy-disclosure sections where vendor self-reports are the only available primary source.
- **Competing-vendor sources:** tldv.io (Cluely review), Deepgram (ElevenLabs comparison), Gladia (Whisper WER critique), BrassTranscripts (diarization comparison) — all are cited from positions with financial interest in the narrative. The document flags Cluely and BrassTranscripts; tldv.io's competing-vendor status is noted in the Sources block.
- **Recommended additions:** Koenecke et al. 2020 (PNAS, AAVE WER disparities) to replace/supplement the misattributed PMC 11306200 citation; a German-language medical ASR source to support the German WER claim; Artificial Analysis STT benchmarks directly for the Nova-3 18.3% figure.

---

## Flagged Claims

| Claim | Source Cited | Issue | Suggested Action |
|-------|-------------|-------|-----------------|
| "~40% of hallucinations contained explicit harms" | Koenecke et al. / Montreal AI Ethics | arXiv preprint says 38%, not 40%; document rounds toward more alarming number | Change to 38% (arXiv primary) with note that secondary sources round to "nearly 40%" |
| "Once the audio is transcribed, the Google service discards it, ensuring your audio never actually leaves your phone" | Google Research blog | **Quote not found in cited source** — the research blog discusses on-device speaker label processing, not this audio-discard claim | Find correct source (likely Google Pixel Recorder support page or Google AI/privacy page); remove or re-source this quote |
| "Conformer-based systems average 3.77x faster than Whisper-based alternatives" | Smallest.ai blog via Open ASR paper | The 3.77x figure is confirmed in arXiv:2510.06961v4; the Smallest.ai blog is not the correct primary for this claim (it's from the arXiv paper) | This is cited correctly against the arXiv paper; no issue |
| "The widely cited interactive-voice threshold of 250 ms one-way delay derives from the ITU-T G.114 recommendation on speech quality" | Smallest.ai blog | **The Smallest.ai blog does not mention ITU-T G.114** — this technical standard attribution is not supported by the cited source | Find a direct citation to ITU-T G.114 or remove the "derives from ITU-T G.114" attribution; the 250ms threshold is real but needs proper sourcing |
| "Public datasets such as LibriSpeech or Common Voice... represent only a narrow slice of real-world speech..." [direct quote] | AssemblyAI: "Word Error Rate is Broken" | **Exact quote not found in the source** — article makes a similar point but not with this phrasing | Mark as `[paraphrased]` or replace with the actual source text |
| "real-world audio clusters between 90–97% accuracy... for current top-tier models" | AssemblyAI: "Word Error Rate is Broken" | **Claim not in the source** — article does not make this specific consensus claim | Remove the "practitioner consensus" framing or find a source that actually makes this claim |
| "Twofold increase in WER for African American Vernacular English relative to Standard American English" | PMC 11306200 | **Wrong paper** — PMC 11306200 is about anxiety/depression detection, not ASR WER disparities | Replace citation with Koenecke et al. 2020, PNAS 117(14):7684–7689 ("Racial disparities in automated speech recognition") |
| "DISPLACE 2024 challenge top systems reported 27.1% DER on the evaluation set" | arXiv:2406.09494 | **Number not in the paper** — paper reports baseline 29.96% DER, top system 21.27% DER | Correct to either 21.27% (top system) or 29.96% (baseline), or remove this data point |
| "with proper provider-side JSON mode or schema enforcement, parse failures drop below 0.1%" | Pramanik blog | **Source says "sub-1%", not "below 0.1%"** — a 10x error in the stated threshold | Correct to "sub-1%" parse failure rate |
| "A mid-2025 data breach reportedly exposed personal information, transcripts, and screenshots of 83,000 users" | tldv.io Cluely review | **Claim not found in the cited source** — tldv.io article does not mention a breach; breach is documented elsewhere (GeekBye, multiple 2025 sources) | Re-source to GeekBye.com/blog/best-cluely-alternatives or another source that actually reports the breach |
| Cluely "privacy policy reportedly requires informing all call participants" | tldv.io Cluely review | **Claim not found in the cited source** | Re-source or mark `[unverified — source does not contain this claim]` |
| WhisperX "achieved first place at the Ego4d transcription challenge" | Bain et al. INTERSPEECH 2023 | Ego4D 2022 was won by pyannote (Bredin 2023), not WhisperX; claim may conflate the two | Verify against the WhisperX paper's actual challenge results; clarify which year/challenge |
| "German medical Whisper transcription is markedly worse than general-domain" | Korean telemedicine paper (PMC 13091973) | **Korean paper does not support the German claim** | Find a German-language medical ASR source or revise to refer to Korean telemedicine as the documented example |
| AssemblyAI Universal-2: "~2.1% WER on LibriSpeech clean" and "~14.5% WER on real-world mixed datasets" | AssemblyAI comparison blog | **These specific figures not found in current version of the cited page** | Verify against current AssemblyAI documentation; the page may have been updated |
