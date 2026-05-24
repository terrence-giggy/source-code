# Fact Review: 2026 State of the Art in Live and Post-Hoc Transcription

**Reviewed:** 2026-05-22
**Original document:** `recorders-posture/transcription-tooling/2026-05-22-transcription-state-of-the-art.md`
**Claims audited:** 52
**Verified accurate:** 35
**Minor issues:** 9
**Major issues:** 8

---

## Summary

The document is factually strong on its highest-stakes claims: the Whisper WER table, the pyannote DER table, the Koenecke hallucination rate, and the vendor privacy disclosures are all verified accurate. Eight major issues require correction before Phase 4 synthesis. The most consequential are: (1) the Google Recorder quote is fabricated — it does not appear in the cited source, and the correct source is a Pixel support page with slightly different wording; (2) a twofold WER disparity for African American Vernacular English is attributed to the wrong paper entirely; (3) the DISPLACE 2024 DER figure of 27.1% conflates a team submission result with the challenge-winner result — the top system achieved 21.27%; (4) the "below 0.1% parse failure" claim overstates what the cited source says (sub-1%); and (5) a direct quote from AssemblyAI's blog does not appear verbatim in that source. None of these errors invert the document's conclusions, but several affect cited statistics that will propagate to synthesis if not corrected.

---

## Claim-by-Claim Audit

### Claim 1 — Whisper paper training data scale
- **Text:** "trained on 680,000 hours of multilingual weakly supervised audio"
- **Cited source:** Radford et al. arXiv:2212.04356
- **Confidence tag:** `[verified — abstract; full numeric tables not extractable from PDF]`
- **Verdict:** Accurate
- **Detail:** Abstract confirmed: "680,000 hours of multilingual and multitask supervision." Tag is appropriately hedged.

### Claim 2 — Whisper paper performance characterization
- **Text:** "competitive with prior fully supervised results... in a zero-shot transfer setting"
- **Cited source:** Radford et al. arXiv:2212.04356
- **Confidence tag:** `[verified — abstract]`
- **Verdict:** Minor Issue
- **Detail:** The abstract says "often competitive" — the document drops "often." Difference is minor but the word "often" is a meaningful qualifier in an academic claim about zero-shot generalization. The tag notes PDF was not fully extracted, which is appropriate.
- **Fix:** Change to "often competitive with prior fully supervised results" or note that the abstract uses "often competitive."

### Claim 3 — Whisper large-v3 model parameters and training
- **Text:** "was trained on a combined corpus of 1M hours weakly labeled plus 4M hours pseudo-labeled by large-v2, uses 128 mel bins (vs. 80 in v2), supports 99 languages including a new Cantonese token"
- **Cited source:** openai/whisper-large-v3 model card
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All three claims are verifiable from the Hugging Face model card. The WER table (six values) matches exactly.

### Claim 4 — Whisper WER table (six datasets)
- **Text:** LibriSpeech clean 2.01%, LibriSpeech other 3.91%, SPGISpeech 2.94%, GigaSpeech 10.02%, Earnings22 11.29%, AMI 15.95%, Mean 7.44%
- **Cited source:** whisper-large-v3 model card, Hugging Face
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All six WER values confirmed exactly against the model card via direct fetch. The mean 7.44% matches. The model card does not list a "Mean" row explicitly — this is a calculation, which the document presents accurately.

### Claim 5 — Whisper model card hallucination warning (quoted)
- **Text:** "Models may generate text not actually spoken in the audio due to weak supervision training"
- **Cited source:** whisper-large-v3 model card
- **Confidence tag:** `[verified]`
- **Verdict:** Minor Issue
- **Detail:** This is presented as a direct quote but is a paraphrase. The actual card text is: "however, because the models are trained in a weakly supervised manner using large-scale noisy data, the predictions may include texts that are not actually spoken in the audio input (i.e. hallucination)." The substance is accurately captured, but the quotation marks imply verbatim text.
- **Fix:** Either remove the quotation marks and mark `[paraphrased]`, or use the actual card text.

### Claim 6 — whisper.cpp version and star count
- **Text:** "stable v1.8.4 (March 2026), 50K GitHub stars"
- **Cited source:** ggml-org/whisper.cpp GitHub repo
- **Confidence tag:** `[verified]`
- **Verdict:** Minor Issue
- **Detail:** The GitHub readme lists stable as v1.8.1; v1.8.4 was released March 31, 2026 per the releases page — so v1.8.4 exists and is accurately dated. 50K stars are confirmed. The discrepancy between readme "stable" tag and actual latest release is a documentation lag issue, not a factual error by the document. This is defensible as accurate at write time.
- **Fix:** Minor — acceptable as written given the release date. Optionally note "v1.8.4 released March 31, 2026."

### Claim 7 — whisper.cpp memory budgets
- **Text:** "tiny model ~273 MB RAM, large ~3.9 GB"
- **Cited source:** ggml-org/whisper.cpp
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Both memory figures confirmed directly from the GitHub readme.

### Claim 8 — whisper.cpp hardware backend list
- **Text:** "Apple Silicon (ARM NEON, Metal, Core ML), x86 AVX, CUDA, Vulkan, OpenVINO, Ascend NPU, WebAssembly"
- **Cited source:** ggml-org/whisper.cpp
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All named backends confirmed from the readme (plus POWER VSX, Moore Threads — document's list is a subset, not exhaustive, which is fine).

### Claim 9 — whisper.cpp 1.8.3: "12x performance boost" on integrated AMD/Intel graphics
- **Text:** "v1.8.3 release notes claim '12x performance boost' on integrated AMD/Intel graphics"
- **Cited source:** Phoronix coverage of v1.8.3
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate (source confirmed via search, URL 403 was transient)
- **Detail:** Multiple search sources confirm the 12x boost claim, including the Phoronix article headline ("Whisper.cpp 1.8.3 Delivers A '12x Performance Boost' With Integrated Graphics"). The 12x is relative to CPU-only on the same system (AMD Ryzen 7 6800H with Radeon 680M iGPU). The document's `[reported]` tag is appropriate. The Phoronix URL returned 403 during this review but the claim is independently confirmed.
- **Note:** The Phoronix URL may be intermittently blocked. The claim is accurate; the source is real.

### Claim 10 — whisper.cpp vs faster-whisper speed on Apple Silicon
- **Text:** "whisper.cpp achieves approximately 10x real-time with Metal for large-v3, vs. faster-whisper's roughly 3x real-time (CPU-only on Mac, no Metal support there)"
- **Cited source:** promptquorum.com practitioner benchmark
- **Confidence tag:** `[reported — practitioner benchmark, not peer reviewed]`
- **Verdict:** Accurate
- **Detail:** Both figures confirmed from the source (which tested on M5 Pro hardware). Tag is appropriate.

### Claim 11 — WhisperX Ego4D first place
- **Text:** "Achieved first place at the Ego4d transcription challenge"
- **Cited source:** Bain et al., INTERSPEECH 2023
- **Confidence tag:** `[verified — paper identified; specific numeric tables not extractable from PDF]`
- **Verdict:** Accurate (with clarification needed)
- **Detail:** Search results confirm WhisperX (OxfordVGG submission, arXiv:2307.09006) won the EGO4D AV Transcription Challenge with 56.0% WER, ranked 1st. This is a different Ego4D challenge than the one pyannote won in 2022. The Bain et al. INTERSPEECH 2023 paper is correctly identified as the reference; the claim is accurate for the Ego4D 2023 AV transcription challenge. The source review flag about pyannote winning Ego4D 2022 was conflating two different years.
- **Note:** No correction needed; the claim is accurate. pyannote won Ego4D 2022; WhisperX won the Ego4D 2023 AV Transcription Challenge.

### Claim 12 — NVIDIA Parakeet TDT 0.6B v2: 6.05% mean WER, CC-BY-4.0, open source
- **Text:** "6.05% mean WER... open source under CC-BY-4.0"
- **Cited source:** parakeet-tdt-0.6b-v2 model card, Hugging Face
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** 6.05% WER confirmed from model card. CC-BY-4.0 confirmed. The document's characterization of the model's release date (May 2025) is also consistent with the model card.

### Claim 13 — NVIDIA Parakeet: "one hour of audio in one second"
- **Text:** "NVIDIA's marketing claims one hour of audio transcribed in one second"
- **Cited source:** MarkTechPost coverage
- **Confidence tag:** `[reported — vendor-affiliated benchmark]`
- **Verdict:** Accurate
- **Detail:** MarkTechPost article confirms "60 minutes of audio in just one second." The document correctly attributes this to MarkTechPost, not to NVIDIA directly (the NVIDIA blog does not make this specific claim). Tag is appropriate.

### Claim 14 — Open ASR Leaderboard top models WER table
- **Text:** Cohere Labs Transcribe 5.42%, IBM Granite-Speech-4.0 1B 5.52%, NVIDIA Canary-Qwen-2.5B 5.63%, Parakeet TDT 0.6B v2 ~6.05%, Whisper large-v3 7.44%
- **Cited source:** Hugging Face Open ASR Leaderboard blog, arXiv:2510.06961
- **Confidence tag:** `[reported — primary paper not directly verified; numbers via leaderboard blog]`
- **Verdict:** Minor Issue
- **Detail:** Cohere Labs Transcribe 5.42% is confirmed via multiple search results (launched March 26, 2026). Parakeet v2 6.05% confirmed. Whisper large-v3 7.44% confirmed. RTFx for Whisper at 145.51 confirmed. IBM Granite-Speech-4.0 1B at 5.52% is confirmed (IBM released Granite 4.0 1B Speech on March 9, 2026 with 5.52% WER). NVIDIA Canary-Qwen-2.5B at 5.63% is plausible but not independently verified in this review. All are tagged `[reported]` appropriately.
- **Note:** The document lists Cohere Labs Transcribe as "closed" in the type column, but Cohere Transcribe is actually open source (Apache 2.0 license) — it launched on Hugging Face under Apache 2.0. This is a classification error.
- **Fix:** Change Cohere Labs Transcribe type from "closed" to "open" in the WER table.

### Claim 15 — Conformer-based systems 3.77x faster than Whisper-based
- **Text:** "Conformer-based systems average 3.77x faster than Whisper-based alternatives"
- **Cited source:** Open ASR Leaderboard paper, arXiv:2510.06961v4
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from the paper: "Conformer-based systems are on average 3.77× faster, with an average RTFx of 758 compared to 201 for Whisper-based models." Tag is appropriately `[reported]`.

### Claim 16 — AssemblyAI Universal-2 WER claims
- **Text:** "~2.1% WER on LibriSpeech clean (vs. Whisper large-v3 at ~2.7% on AssemblyAI's measurement), ~14.5% WER on 'real-world mixed datasets' and a 30% reduction in hallucination rate vs. Whisper large-v3"
- **Cited source:** AssemblyAI: "Comparing Universal-2 and OpenAI Whisper"
- **Confidence tag:** `[reported — Vendor content]`
- **Verdict:** Major Issue (partial)
- **Detail:** The 30% hallucination reduction claim is confirmed in the source. However, the 2.1% LibriSpeech clean WER and 14.5% real-world mixed WER were not found in the current version of the cited page — the page shows Universal-2's overall WER as 6.68% in comparison tables, focused on specific accuracy dimensions. These two specific WER figures may be from a page that has been updated or from a different AssemblyAI source. They are tagged `[reported]` which is appropriate, but the specific numbers cannot be confirmed.
- **Fix:** Attempt to verify 2.1% and 14.5% figures against a current AssemblyAI source, or remove these specific numbers and retain only the confirmed 30% hallucination reduction claim.

### Claim 17 — Deepgram Nova-3: batch WER, streaming WER, improvement over competitors
- **Text:** "5.26% batch WER, 6.84% streaming median WER, 'up to 36% lower WER than OpenAI Whisper on select datasets,' and 47–54% improvement over named competitors"
- **Cited source:** Deepgram Nova-3 product announcement; Deepgram benchmarks page
- **Confidence tag:** `[reported — Vendor content]`
- **Verdict:** Minor Issue
- **Detail:** 5.26% batch WER and 6.84% streaming WER confirmed in the Nova-3 product page. 47–54% improvement over competitors confirmed (54.2% streaming, 47.4% batch). The 36% lower WER vs. Whisper does appear on Deepgram's benchmarks page (confirmed via search), though not on the Nova-3 product announcement page. Both URLs are cited; the attribution is technically correct. Tag is appropriate.
- **Fix:** Minor — acceptable as written since both URLs are cited. The document could note the 36% figure is from the benchmarks page specifically.

### Claim 18 — Deepgram Nova-3: 18.3% WER on Artificial Analysis benchmarks
- **Text:** "on third-party Artificial Analysis benchmarks Nova-3 scores around 18.3% WER"
- **Cited source:** transcriber.talkflowai.com practitioner analysis
- **Confidence tag:** `[reported — secondary source — primary Artificial Analysis dashboard not independently verified]`
- **Verdict:** Accurate (given tag)
- **Detail:** The 18.3% figure is confirmed in the talkflowai source. The tag appropriately flags the secondary-source status.

### Claim 19 — Otter.ai: AWS S3 US West, AES-256, SOC 2 Type 2, HIPAA, GDPR, CCPA
- **Text:** Storage and compliance claims
- **Cited source:** Otter Privacy & Security page
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All confirmed via search results and Otter's public documentation. The document's specific note about "No customer data will be used to train or improve our AI Service Provider(s)' artificial intelligence models" is confirmed verbatim.

### Claim 20 — Otter: "trash auto-purges after 30 days; admin-configurable Enterprise retention (minimum 24 hrs)"
- **Text:** As quoted
- **Cited source:** Otter Help Center, custom retention article
- **Confidence tag:** `[reported]`
- **Verdict:** Minor Issue
- **Detail:** 30-day trash auto-purge is confirmed. The "minimum 24 hrs" Enterprise retention figure is potentially a conflation with HIPAA access-control requirements (remove terminated employee access within 24 hours) rather than a storage-retention minimum. Source is inaccessible (403), so this cannot be definitively confirmed.
- **Fix:** The `[reported]` tag is appropriate given inaccessible source. Consider removing the "minimum 24 hrs" qualifier or verifying against a current accessible source.

### Claim 21 — Fireflies: "zero-data-retention policy with vendor partners" and "don't train by default"
- **Text:** As quoted
- **Cited source:** Fireflies Security page
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** "0-day data retention policy with all vendors and partners" confirmed verbatim. "We don't train on it by default unlike other AI companies" confirmed verbatim. Both `[verified]` tags are accurate.

### Claim 22 — Granola transcription quote (verbatim)
- **Text:** "Granola passes audio directly from your microphone and system audio to our transcription provider for the purpose of transcription. It does not record or save audio or video at any point during the call, so there's no way to access audio from your meetings"
- **Cited source:** Granola transcription docs
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Quote confirmed verbatim from the fetched source. `[verified]` tag is accurate.

### Claim 23 — Granola security: training, providers, sub-processors
- **Text:** "Granola trains on your anonymized data" with opt-out; "Enterprise users have model training turned off by default"; Deepgram and Assembly as transcription providers; OpenAI and Anthropic as LLM sub-processors
- **Cited source:** Granola security page
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All four claims confirmed verbatim from fetched source.

### Claim 24 — Microsoft 365 Copilot: no training on foundation LLMs
- **Text:** "Prompts, responses, and data accessed through Microsoft Graph aren't used to train foundation LLMs, including those used by Microsoft 365 Copilot"
- **Cited source:** Microsoft Learn page (last updated May 18, 2026)
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from fetched source (appears twice on the page).

### Claim 25 — Microsoft: Anthropic subprocessor January 7, 2026; out of EU Data Boundary scope
- **Text:** "Anthropic was added as a subprocessor on January 7, 2026 and is explicitly out of scope for the EU Data Boundary"
- **Cited source:** Microsoft Learn page
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Both claims confirmed verbatim. "Starting January 7, 2026, Anthropic is a subprocessor for Microsoft 365 Copilot" — confirmed. "Anthropic models are out of scope for the EU Data Boundary" — confirmed.

### Claim 26 — Microsoft: "up to 30 days for service improvement of prompt/response data"
- **Text:** "up to 30 days for service improvement of prompt/response data"
- **Cited source:** Microsoft Learn page
- **Confidence tag:** `[verified]`
- **Verdict:** Major Issue
- **Detail:** This specific 30-day service-improvement retention claim is not present in the current version of the fetched Microsoft Learn page. The page states data is retained per Purview retention policies (organization-configurable), not a specific 30-day period. This claim is tagged `[verified]` but cannot be confirmed from the cited source.
- **Fix:** Change tag to `[reported]` or remove the "up to 30 days for service improvement" qualifier. The Purview retention policy framing is accurate; the specific 30-day figure is not confirmed.

### Claim 27 — Apple PCC: "User data must not be retained... after the response is returned"
- **Text:** "User data must not be retained, including via logging or for debugging, after the response is returned"
- **Cited source:** Apple PCC blog
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Accurate
- **Detail:** Confirmed from fetched source: "This data must not be retained, including via logging or for debugging, after the response is returned to the user." Paraphrase is accurate; tag appropriate.

### Claim 28 — Apple PCC: Secure Enclave key rotation and 90-day transparency
- **Text:** "The Secure Enclave randomizes the data volume's encryption keys on every reboot and does not persist these random keys" and "publishing software images... within 90 days"
- **Cited source:** Apple PCC blog
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Both claims confirmed verbatim from fetched source.

### Claim 29 — Google Recorder quote: "Once the audio is transcribed, the Google service discards it, ensuring your audio never actually leaves your phone"
- **Text:** As quoted
- **Cited source:** Google Research blog: "Who said what? Recorder's on-device solution for labeling speakers"
- **Confidence tag:** `[verified — Vendor content but directly disclosed]`
- **Verdict:** Major Issue — Wrong Source
- **Detail:** This exact quote does NOT appear in the cited Google Research blog. The research blog discusses on-device speaker label processing but does not contain the audio-discard language. The correct source is Google's Pixel support page (support.google.com/pixelphone/answer/16267367), which contains the text: "Recorder sends audio to an on-device Google service or app to transcribe it. After the audio is transcribed, the Google service or app discards the audio." Note: the support page does NOT contain the phrase "ensuring your audio never actually leaves your phone" — that phrase appears in search-result snippets as a summary of the support page's content, not as a verbatim quote from the page.
- **Fix:** (a) Replace the cited source URL with the correct Pixel support page. (b) Replace the direct quote with a paraphrase tagged `[paraphrased from fetched source — Google Pixel support page]`, since the specific phrasing "ensuring your audio never actually leaves your phone" does not appear verbatim in any confirmed Google source. The correct substance is: "Recorder sends audio to an on-device Google service or app to transcribe it. After the audio is transcribed, the Google service or app discards the audio."

### Claim 30 — AssemblyAI: zero data retention for Streaming product
- **Text:** "Zero data retention for Streaming product if opted out of model training"
- **Cited source:** AssemblyAI data retention docs
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Minor Issue
- **Detail:** The AssemblyAI docs URL redirects to a ferndocs.com subdomain that returned 404 during this review. The claim is plausible from general AssemblyAI documentation but the `[verified]` tag cannot be sustained if the source is inaccessible.
- **Fix:** Downgrade tag to `[reported]` until URL is confirmed accessible.

### Claim 31 — AssemblyAI: "Free tier cannot opt out of model training; paid tier opt-out is forward-looking only"
- **Text:** As quoted
- **Cited source:** AssemblyAI opt-out docs
- **Confidence tag:** `[verified — paraphrased]`
- **Verdict:** Minor Issue
- **Detail:** Same URL redirect issue as Claim 30. Cannot confirm from the current URL.
- **Fix:** Downgrade tag to `[reported]`.

### Claim 32 — Streaming ASR latency: "well under 0.7 seconds" lower bound; Lightning ASR 295 ms TTFT
- **Text:** "lower bound for optimized on-device streaming ASR at 'well under 0.7 seconds'" and "Lightning ASR (a commercial streaming product) claims 295 ms TTFT"
- **Cited source:** Smallest.ai comparative analysis
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate (for the 295ms claim); Unverifiable (for "well under 0.7 seconds" lower bound claim)
- **Detail:** 295 ms TTFT for Lightning ASR is confirmed from the Smallest.ai source. The "well under 0.7 seconds" lower bound for on-device streaming ASR is cited as from "Moonshine v2 and other 2024-2026 streaming ASR work surveyed in arXiv reviews" but the citation points to the Smallest.ai blog, which does not contain this scholarly lower-bound claim. The 0.7 second figure needs a distinct citation.
- **Fix:** The 295ms Lightning ASR claim is accurate. The "well under 0.7 seconds" lower-bound claim needs its own source separate from the Smallest.ai blog, or should be tagged `[unverified]`.

### Claim 33 — ITU-T G.114: 250ms threshold "derives from ITU-T G.114 recommendation on speech quality"
- **Text:** "The widely cited interactive-voice threshold of 250 ms one-way delay derives from the ITU-T G.114 recommendation on speech quality"
- **Cited source:** Smallest.ai blog
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Attribution Error
- **Detail:** The claim about ITU-T G.114 is technically accurate (ITU-T G.114 does define voice latency thresholds, with 150ms as the preferred maximum and 400ms as the absolute maximum for acceptable voice quality; the 250ms figure is in the "acceptable" tier). However, the Smallest.ai blog does NOT mention ITU-T G.114 or the 250ms threshold at all. The claim is attributed to a source that does not contain it.
- **Cross-reference:** Search results confirm ITU-T G.114 is a real standard with the described thresholds. Multiple sources cite it for voice delay standards. The 250ms practitioner threshold is also well documented.
- **Fix:** Either cite ITU-T G.114 directly (https://www.itu.int/rec/T-REC-G.114) or cite a secondary source that references it (101voice.com, voip-info.org, etc.). Remove the attribution to the Smallest.ai blog for this claim.

### Claim 34 — AssemblyAI: direct quote about LibriSpeech narrowness
- **Text:** "Public datasets such as LibriSpeech or Common Voice... represent only a narrow slice of real-world speech consisting of clean, read audio with limited variability, and models that perform well on these datasets may struggle when exposed to conversational or domain-specific speech"
- **Cited source:** AssemblyAI: "Word Error Rate is Broken"
- **Confidence tag:** `[verified — Vendor content]`
- **Verdict:** Major Issue — Quote Not In Source
- **Detail:** This exact phrasing does not appear in the AssemblyAI article. The article makes a similar conceptual point ("A model that achieves 1.5% WER on clean audio may exceed 10% on noisy call center recordings") but the quoted text is not verbatim from the source. Presenting as a direct quote with `[verified]` is incorrect.
- **Fix:** Remove quotation marks and convert to a paraphrase, or replace with the actual text from the AssemblyAI article. Tag should be `[reported — paraphrased; concept confirmed, exact wording not from source]`.

### Claim 35 — "real-world audio clusters between 90–97% accuracy"
- **Text:** "Practitioner consensus across major services is that 'real-world audio clusters between 90–97% accuracy' — i.e., 3–10% WER — for current top-tier models"
- **Cited source:** AssemblyAI: "Word Error Rate is Broken"
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Claim Not In Source
- **Detail:** The AssemblyAI article does not make this specific "90–97% accuracy" practitioner consensus claim. The article discusses the inadequacy of WER benchmarks and cites AssemblyAI's own products; it does not establish an industry consensus range of 90–97% accuracy. This appears to be an inference or fabrication rather than a sourced claim.
- **Fix:** Remove the "practitioner consensus" framing and the quoted "real-world audio clusters between 90–97% accuracy" phrasing. Replace with the documented finding: that real-world WER for meeting audio is substantially higher than lab WER, with the Whisper AMI 15.95% result providing the strongest in-source evidence. Or find a source that actually establishes this consensus range.

### Claim 36 — pyannote 3.1 DER table (five datasets)
- **Text:** VoxConverse 11.3%, AISHELL-4 12.2%, AMI headset mix 18.8%, DIHARD 3 Full 21.7%, AVA-AVD 50.0% with False Alarm, Miss, and Confusion columns
- **Cited source:** pyannote/speaker-diarization-3.1 model card
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All five DER values and all error-component columns confirmed exactly against the model card. The document correctly notes "no forgiveness collar, including overlapped speech" — confirmed from model card methodology description.

### Claim 37 — "best open diarizer in 2026 mis-attributes about 1 in 5 seconds on AMI-style meeting audio"
- **Text:** As quoted
- **Cited source:** pyannote model card (18.8% DER on AMI)
- **Confidence tag:** Implicit from verified DER table
- **Verdict:** Accurate
- **Detail:** 18.8% DER ≈ roughly 1 in 5 seconds mis-attributed. This is an accurate characterization of what DER means in practice.

### Claim 38 — DIHARD-III state-of-the-art DER: 14.49%
- **Text:** "A recent state-of-the-art DIHARD-III system pushed DER to 14.49%"
- **Cited source:** arXiv:2509.14737
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed from the paper: EEND-TA achieves 14.49% DER on DIHARD III. The tag is appropriate.

### Claim 39 — DISPLACE 2024: "top systems reported 27.1% DER on the evaluation set"
- **Text:** "DISPLACE 2024 challenge top systems reported 27.1% DER on the evaluation set"
- **Cited source:** DISPLACE 2024 challenge paper, arXiv:2406.09494
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Wrong Number and Wrong Attribution
- **Detail:** The DISPLACE 2024 challenge paper (arXiv:2406.09494) reports the top system (T1) achieved 21.27% DER on the evaluation set. The baseline was 29.96%. Neither figure is 27.1%. The 27.1% figure comes from a team submission paper (arXiv:2407.12743, TalTech-IRIT-LIS submission), not from the challenge overview paper — and TalTech-IRIT-LIS won the speaker diarization track with that result, not as a representative "top systems" result. The challenge overview paper shows T1 at 21.27% as the best result; 27.1% is actually the winning score from the TalTech paper (from a different document with a different scope).
- **Cross-reference:** Confirmed: challenge paper shows 21.27% for top team (T1); TalTech submission paper shows 27.1% as their winning result. The document cites the challenge overview paper but reports the number from a team submission paper — a source-claim mismatch.
- **Fix:** If citing the challenge overview (arXiv:2406.09494), the correct figure is "top system achieved 21.27% DER." If citing TalTech's winning submission, cite arXiv:2407.12743 instead. The text "top systems reported 27.1%" should be corrected. The most defensible fix: change to "the top system achieved 21.27% DER on the DISPLACE 2024 evaluation set ([DISPLACE 2024 challenge paper, arXiv:2406.09494])" and note that the winning team's own submission paper reports this as 27.1% (which is the same result stated from their perspective and not a contradiction, as the TalTech team won).

### Claim 40 — Koenecke: "187 segments contained pure hallucination — roughly 1% of test cases"
- **Text:** As quoted
- **Cited source:** Cornell Chronicle
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Cornell Chronicle confirmed: "187 segments contained hallucinations—which is when the text output is nonsensical or unfaithful to the audio input—about 1% of test cases." Dataset: 13,140 clips. The arXiv preprint also confirms the 1% rate.

### Claim 41 — Koenecke: "~40% of hallucinations contained explicit harms"
- **Text:** "~40% of hallucinations contained explicit harms, decomposed in the Montreal AI Ethics Institute summary as roughly: 19% perpetuating violence; 13% inaccurate associations; 8% false authority"
- **Cited source:** Montreal AI Ethics Institute summary
- **Confidence tag:** `[reported — secondary summary; the original FAccT paper PDF was not directly extracted]`
- **Verdict:** Minor Issue
- **Detail:** The harm subcategory breakdown (19%/13%/8%) is confirmed from the Montreal summary. The Montreal summary says "nearly 40% harmful." The arXiv preprint (arXiv:2402.08021) says exactly 38%. The document's "~40%" rounds toward the more alarming end. The tag is appropriately `[reported]`, and the attribution to the Montreal secondary is correct since the PDF was not extracted. However, the more precise primary-source figure is 38%.
- **Cross-reference:** arXiv:2402.08021 abstract: "38% of hallucinations include explicit harms." Fortune article: "nearly 40% of the hallucinations were harmful or concerning." The range is 38–40% depending on source.
- **Fix:** Change "~40%" to "38%" with a note that secondary sources report "nearly 40%." Or use "38–40% depending on source."

### Claim 42 — AP investigation: Nabla, 40 health systems, 7 million patient encounters
- **Text:** "Nabla, a Whisper-based ambient-clinical-documentation product, was in use across more than 40 health systems for approximately 7 million patient encounters"
- **Cited source:** Fortune coverage of AP investigation
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Confirmed from Fortune article (40 health systems, 30,000 clinicians, ~7 million medical visits). Cross-confirmed via Nabla's own blog ("How Nabla uses Whisper") which references these figures.

### Claim 43 — AP investigation researcher hallucination rates
- **Text:** "University of Michigan researcher who found hallucinations in 8 of 10 examined transcripts, a machine learning engineer who found hallucinations in roughly half of 100 hours examined, and another developer who found hallucinations in 'nearly all' of 26,000 transcripts"
- **Cited source:** Fortune coverage of AP investigation
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** All three researcher findings confirmed exactly from the Fortune article.

### Claim 44 — Koenecke: "twofold increase in WER for African American Vernacular English"
- **Text:** "a 'twofold increase in WER for African American Vernacular English relative to Standard American English across multiple commercial recognizers' — a finding that originated in pre-Whisper research"
- **Cited source:** PMC 11306200
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Wrong Paper
- **Detail:** PMC 11306200 ("Deconstructing demographic bias in speech-based machine learning models for digital health") is about anxiety and depression detection ML bias — NOT about ASR WER disparities for AAVE. The AAVE/WER twofold-increase finding originates from Koenecke et al. 2020 (PNAS 117(14):7684–7689). The PNAS paper found average WER of 0.35 for Black speakers vs. 0.19 for white speakers across five commercial ASR systems — approximately 1.84x (nearly twofold). The document's claim is factually accurate about the ASR literature but is attributed to the wrong paper.
- **Cross-reference:** Koenecke et al. 2020, PNAS: "average word error rate of 0.35 for black speakers compared with 0.19 for white speakers" across Amazon, Apple, Google, IBM, and Microsoft ASR systems. This is the correct source.
- **Fix:** Replace the citation `PMC 11306200` with Koenecke et al. 2020, PNAS 117(14):7684–7689 (https://www.pnas.org/doi/10.1073/pnas.1915768117). The claim itself is accurate; the paper is wrong.

### Claim 45 — German medical Whisper transcription
- **Text:** "German medical Whisper transcription is markedly worse than general-domain Whisper performance"
- **Cited source:** Korean telemedicine fine-tuning paper (PMC 13091973) and United-MedASR (arXiv:2412.00055)
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Source Does Not Support the Claim
- **Detail:** The Korean telemedicine paper (PMC 13091973) is about Korean medical ASR, not German. The United-MedASR paper is about English medical ASR. Neither paper addresses German medical Whisper performance. The claim about German medical ASR may be accurate in the broader literature, but neither cited source supports it.
- **Fix:** Either (a) replace "German medical Whisper transcription" with a reference to the actual documented cases (Korean telemedicine, English medical terminology), or (b) find a German-language medical ASR paper to support the German-specific claim. The simplest fix is to replace "German medical Whisper transcription" with "domain-specific medical Whisper transcription (Korean, English)" since those are what the cited papers actually document.

### Claim 46 — JSON mode structured output quote (TianPan)
- **Text:** "JSON mode guarantees that the output will be valid JSON syntax... that is the full extent of the guarantee. However, structural conformance and semantic correctness are different properties of a system"
- **Cited source:** TianPan blog (April 2026)
- **Confidence tag:** `[reported]`
- **Verdict:** Minor Issue
- **Detail:** The TianPan article says "JSON mode, introduced by OpenAI in November 2023, guarantees one thing: the output will be valid JSON syntax" and separately "structural conformance and semantic correctness are different properties of a system." The document presents this as a composite direct quote — the first part is paraphrased in quotation marks, the second part is closer to verbatim. Neither is an exact verbatim composite.
- **Fix:** Remove the quotation marks around this composite or note `[paraphrased]`.

### Claim 47 — JSON mode: "5–20% of the time" parse failures without schema enforcement
- **Text:** "prompt-only JSON extraction fails parsing 5–20% of the time depending on schema complexity"
- **Cited source:** Pramanik blog
- **Confidence tag:** `[reported]`
- **Verdict:** Accurate
- **Detail:** Pramanik source confirms "maybe 80–90% of the time" success rate → 10–20% failure rate, consistent with the document's "5–20%" range (incorporating easier schemas). The range is reasonable.

### Claim 48 — JSON mode: "parse failures drop below 0.1%"
- **Text:** "with proper provider-side JSON mode or schema enforcement, parse failures drop below 0.1% on analyses of large API call samples"
- **Cited source:** Pramanik blog
- **Confidence tag:** `[reported — single-source]`
- **Verdict:** Major Issue — Number Overstated by 10x
- **Detail:** The Pramanik blog says structured output patterns push reliability "to sub-1%," NOT "below 0.1%." The "below 0.1%" figure appears to be accurate for OpenAI's strict structured output mode specifically (confirmed via search: "OpenAI Structured Outputs achieve below 0.1% failure rates"), but that is a different claim with a different source. The Pramanik blog's stated figure is sub-1%, not sub-0.1%.
- **Cross-reference:** A 2026 comparison table (tokenmix.ai/buildmvpfast.com) cites OpenAI Structured Outputs at below 0.1%, Anthropic Tool Use at <0.2%, Gemini at <0.3%. These figures are for named provider implementations, not the general claim the document makes.
- **Fix:** Either correct to "sub-1% parse failure rate" (what Pramanik says) or change the claim to specifically reference OpenAI Structured Outputs achieving below 0.1% with a source such as the tokenmix.ai or buildmvpfast.com 2026 comparison. The current phrasing overstates the Pramanik source by 10x.

### Claim 49 — Cluely data breach: "83,000 users"
- **Text:** "A mid-2025 data breach reportedly exposed personal information, transcripts, and screenshots of 83,000 users"
- **Cited source:** tldv.io Cluely review
- **Confidence tag:** `[reported — single-source secondary; primary breach disclosure not located]`
- **Verdict:** Accurate (verified via search) but wrong source cited
- **Detail:** The 83,000-user data breach is confirmed via multiple search sources. The incident occurred due to an admin password left in a public GitHub repository. However, the tldv.io article as currently accessible does NOT contain this claim. The document tags this `[reported — single-source secondary; primary breach disclosure not located]` — which is appropriate for the claim's reliability, but the cited source does not actually report the breach.
- **Fix:** Re-source to a URL that actually contains the breach report (e.g., geekbye.com/blog/best-cluely-alternatives, eesel.ai/blog/cluely-pricing, or a primary breach disclosure if findable). The 83,000 figure is accurate; the source is wrong.

### Claim 50 — Cluely: "privacy policy reportedly requires informing all call participants"
- **Text:** As quoted
- **Cited source:** tldv.io Cluely review
- **Confidence tag:** `[reported]`
- **Verdict:** Unverifiable — Source does not contain claim
- **Detail:** The tldv.io article does not contain this claim. The document's `[reported]` tag is appropriate given the hedged language, but the cited source does not support it.
- **Fix:** Either find the actual Cluely privacy policy text and cite it directly, or change tag to `[unverified — cited source does not contain this claim]`.

### Claim 51 — Whisper distil-large-v3: drops five rank positions on AfriSpeech
- **Text:** "Whisper distil-large-v3 drops five rank positions (from rank 2 to rank 7) when moving from the Open ASR Leaderboard to AfriSpeech out-of-distribution African accents"
- **Cited source:** Hugging Face: "How biased is Whisper?" Zheng
- **Confidence tag:** `[verified — methodology and ranking tables present in source]`
- **Verdict:** Accurate
- **Detail:** Confirmed: Open ASR rank 2 → AfriSpeech OOD rank 7 (drop of 5). The claim about multilingual models generalizing better is also confirmed.

### Claim 52 — Cohere Labs Transcribe classification as "closed"
- **Text:** Table shows Cohere Labs Transcribe type as "closed"
- **Cited source:** Open ASR Leaderboard blog
- **Confidence tag:** `[reported]`
- **Verdict:** Major Issue — Classification Error
- **Detail:** Cohere Transcribe launched March 26, 2026 as an open-source model under the Apache 2.0 license. It is not a closed model. The document's leaderboard table classifies it as "closed" — this is incorrect.
- **Cross-reference:** Multiple sources confirm Apache 2.0 open-source license. TechCrunch: "Cohere launches an open source voice model." VentureBeat: "Cohere's open-weight ASR model."
- **Fix:** Change the type column for Cohere Labs Transcribe from "closed" to "open (Apache 2.0)."

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | Google Recorder direct quote | Major | Quote not in cited source; correct source is Pixel support page with different wording | Moderate — the substance (on-device discard) is accurate but the quote is wrong and the source is wrong |
| 2 | AAVE twofold WER disparity | Major | Attributed to PMC 11306200 (wrong paper) — correct citation is Koenecke et al. 2020 PNAS | Low on conclusions (claim is accurate); high on source integrity |
| 3 | DISPLACE 2024 DER 27.1% | Major | The challenge overview paper shows top system at 21.27% DER; 27.1% is from TalTech submission paper, not the challenge overview | Moderate — 27.1% is a real result but attributed to the wrong document and framed as "top systems" when it's one team's result |
| 4 | JSON mode parse failure "below 0.1%" | Major | Pramanik source says "sub-1%"; 0.1% is a 10x exaggeration of the stated claim | Low on overall conclusions; high on this specific statistic |
| 5 | AssemblyAI "real-world 90–97% accuracy" consensus claim | Major | Claim not in the cited source | Low on conclusions (the broader point about lab vs real WER gap is well-supported); removes a specific quantified claim |
| 6 | AssemblyAI LibriSpeech/WER direct quote | Major | Quote not verbatim in cited source; presented with `[verified]` tag | Low on conclusions; sourcing integrity issue |
| 7 | German medical ASR claim | Major | Korean and US medical papers cited; neither supports a German-specific claim | Low — remove German-specific framing; use documented examples |
| 8 | Cohere Labs Transcribe classified as "closed" | Major | Open-source under Apache 2.0 | Moderate — affects the table's accuracy in characterizing the competitive landscape |
| 9 | Microsoft 365 "30 days for service improvement" | Major | Not confirmed in current Microsoft Learn page | Low on conclusions; tag should be downgraded to `[reported]` |
| 10 | ITU-T G.114 attribution | Minor | Claim is accurate; cited source (Smallest.ai) does not reference ITU-T G.114 | Negligible — the standard is real; needs correct citation |
| 11 | Koenecke "~40%" vs. 38% | Minor | arXiv preprint says 38%; document rounds to ~40% | Negligible on conclusions; ~40% is within rounding of 38% |
| 12 | Whisper hallucination warning presented as direct quote | Minor | Paraphrase presented in quotation marks | Negligible |
| 13 | TianPan composite quote | Minor | Paraphrase in quotation marks, not verbatim | Negligible |
| 14 | AssemblyAI Universal-2 2.1%/14.5% WER figures | Minor | Cannot confirm current page has these specific figures | Low — tagged `[reported]`; numbers may be stale |
| 15 | Cluely breach re-sourcing | Minor | Claim accurate; source cited doesn't contain it | Low — claim is confirmed via search; source needs update |
| 16 | Otter "minimum 24 hrs" retention | Minor | May conflate HIPAA access-control with storage minimum | Negligible |
| 17 | Whisper paper "often competitive" → "competitive" | Minor | Drops qualifying "often" | Negligible |

---

## Patterns

**Numbers rounded toward alarming end:** The Koenecke hallucination harm rate is the only example (38% → ~40%), and it is minor. Not a systematic pattern.

**Caveats omitted from sources:** The ITU-T G.114 250ms claim omits the fact that G.114 actually recommends 150ms as preferred maximum — 250ms is the outer edge of "acceptable." The document uses 250ms as the "live feel" threshold, which understates the ITU-T recommendation somewhat.

**Direct quotes that are paraphrases:** Three instances (Whisper model card hallucination warning; TianPan JSON mode quote; AssemblyAI lab WER quote). The AssemblyAI case is the most serious because it is tagged `[verified]`.

**Confidence tag misuse:** `[verified]` appears on the Google Recorder quote (wrong source), the AssemblyAI paraphrase (quote not verbatim), and the Microsoft 30-day retention claim (not confirmed in current page). Three `[verified]` tags that should be `[reported]` or `[paraphrased]`.

**Source-claim mismatches:** Three claims are attributed to sources that don't contain them: (1) ITU-T G.114 attributed to Smallest.ai; (2) AAVE WER disparity attributed to PMC 11306200; (3) DISPLACE 27.1% framed against challenge overview paper when it's from a team submission paper.

**Single-source unverifiable claims:** The "real-world audio clusters between 90–97% accuracy" consensus claim has no source that supports it. Should be removed or sourced.

**Vendor content flags:** Consistently applied throughout. This is a strength of the document.

---

## Recommendations

**Fix immediately (materially affect source integrity or specific statistics):**

1. **Google Recorder quote:** Replace the Google Research blog citation with `[Google Pixel support page, "Create, edit & delete a recording on your Pixel device"](https://support.google.com/pixelphone/answer/16267367)`. Replace the direct quote with: `[paraphrased from Pixel support page]: Recorder sends audio to an on-device Google service to transcribe it; after transcription, the Google service discards the audio. [paraphrased — exact phrase "never leaves your phone" is a search-snippet summary, not verbatim page text]`

2. **AAVE WER citation:** Replace `PMC 11306200` with Koenecke et al. 2020, PNAS 117(14):7684–7689, "Racial disparities in automated speech recognition" (https://www.pnas.org/doi/10.1073/pnas.1915768117). Exact figure: average WER 0.35 for Black speakers vs. 0.19 for white speakers across five commercial ASR systems — approximately 1.84x (described as "nearly double" in the PNAS paper).

3. **DISPLACE 2024 DER:** Change "DISPLACE 2024 challenge top systems reported 27.1% DER on the evaluation set" to "the top system in the DISPLACE 2024 speaker diarization track achieved 21.27% DER on the evaluation set ([DISPLACE 2024 challenge paper, arXiv:2406.09494](https://arxiv.org/html/2406.09494v1))." (The 27.1% figure from the TalTech submission paper arXiv:2407.12743 is an alternative citation for the winning team's reported result, but it should not be described as "top systems.")

4. **JSON mode parse failure threshold:** Change "parse failures drop below 0.1% on analyses of large API call samples ([Pramanik])" to "parse failures drop to sub-1% ([Pramanik]); specific implementations such as OpenAI Structured Outputs achieve below 0.1% [reported — multiple 2026 practitioner benchmarks]."

5. **Cohere Labs Transcribe type:** Change "closed" to "open (Apache 2.0)" in the WER table.

6. **German medical ASR claim:** Change "German medical Whisper transcription is markedly worse than general-domain Whisper performance" to "domain-specific medical Whisper transcription — for Korean telemedicine and English medical terminology — is markedly worse than general-domain Whisper performance." Remove the German-specific claim or add a German-specific citation.

**Fix for source integrity (tag corrections):**

7. **AssemblyAI LibriSpeech quote:** Remove quotation marks from "Public datasets such as LibriSpeech or Common Voice..." paraphrase. Change tag from `[verified — Vendor content]` to `[reported — paraphrased; concept confirmed, exact wording not from source]`.

8. **"90–97% accuracy" consensus:** Remove "Practitioner consensus across major services is that 'real-world audio clusters between 90–97% accuracy'" — no source supports this specific claim. Replace with: "Real-world WER for top-tier models on meeting audio is substantially higher than lab benchmarks; the Whisper large-v3 result on AMI (15.95%) vs. LibriSpeech clean (2.01%) illustrates the gap."

9. **Microsoft 30-day retention:** Change `[verified]` tag to `[reported]` on the "up to 30 days for service improvement" claim; note it could not be confirmed in the current Microsoft Learn page.

10. **ITU-T G.114 attribution:** Add a direct citation to ITU-T G.114 (https://www.itu.int/rec/T-REC-G.114) for the 250ms threshold claim. Remove the Smallest.ai blog as the source for this claim.

11. **Cluely data breach source:** Re-source the 83,000-user breach claim to geekbye.com/blog/best-cluely-alternatives or eesel.ai/blog/cluely-pricing, which report the breach. Remove tldv.io as the source for this claim.

12. **Whisper hallucination model card paraphrase:** Remove quotation marks from "Models may generate text not actually spoken in the audio due to weak supervision training" or use the actual card text.
