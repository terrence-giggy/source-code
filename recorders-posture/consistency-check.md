# Consistency Check: The Recorder's Posture (v2 — all 8 lenses)

**Date:** 2026-06-02
**Scope:** recorders-posture domain (8 lenses)
**Documents reviewed:** 8 research documents (one per lens) + 8 lens syntheses
**Issues found:** 9 (cross-document)
**Critical issues:** 1 (resolved by supersession)

> **v2 note.** This supersedes the 2026-05-22 v1 check (4 lenses: recording-law, transcription-tooling, notebook-tradition, two-phase-bridge). The four A — Capture lenses (what-is-a-recording, biometric-capture, cross-border-and-ai-act, capture-stack-2026) are now integrated. The v1 intra-domain findings (Hickman confidence-tag, Whisper-harm-rate framing, the clean two-phase cross-reference architecture) still hold and are summarized at the end; this v2 focuses on the new cross-document threads the A — Capture lenses introduced. The single material new contradiction (the Nova-3 / Artificial-Analysis DER-gap figure) is **resolved in this pass by supersession**, with a Revision Note added to the affected lens.

## Documents in scope

Original 4 (v1):
- `recording-law/2026-05-22-consent-law-and-litigation-posture.md`
- `transcription-tooling/2026-05-22-transcription-state-of-the-art.md`
- `notebook-tradition/2026-05-22-contemporaneous-notes-as-craft.md`
- `two-phase-bridge/2026-05-22-two-phase-extraction-and-intake.md`

A — Capture 4 (new):
- `what-is-a-recording/2026-05-22-interception-vs-retained-record-and-the-ephemerality-thesis.md`
- `biometric-capture/2026-05-22-bipa-voiceprints-diarization-and-the-written-release.md`
- `cross-border-and-ai-act/2026-05-22-gdpr-uk-canada-australia-and-the-eu-ai-act-worker-monitoring-milestone.md`
- `capture-stack-2026/2026-05-22-commercial-and-local-asr-diarization-vad-stack-zero-retention-two-path-selection.md`

(Lens syntheses for all eight were also read and cross-checked.)

## Summary

The eight-lens corpus is strongly internally consistent on its load-bearing threads, and the four A — Capture lenses were written to interlock with each other and with the original four (each new lens carries an explicit "Cross-lens dependencies" note naming its siblings). The four threads the orchestration flagged for scrutiny all check out: the **ephemerality thesis** ("lightens retention, never consent/acquisition") is stated identically across what-is-a-recording, biometric-capture (§ 15(a) vs § 15(b)/(c)), cross-border (GDPR Art. 4(2)), and capture-stack-2026 ("zero-retention is a retention control, not a consent control"); the **diarization-vs-identification line** is the same hinge in all three legal-plus-tooling lenses that touch it; the **In re Otter.AI docket (No. 5:25-cv-06911)** is attributed identically wherever it appears, with biometric-capture designated the holder of the verified entry; and the **US/non-US consent posture** is complementary rather than contradictory between recording-law and cross-border. **The one genuine cross-document contradiction is a numeric one and it is the True-North error-propagation pattern caught and corrected by the newer lens**: the original transcription-tooling synthesis carries "Deepgram Nova-3 ~5.26% vendor vs. ~18.3% third-party Artificial Analysis, a 3.5× gap" as a live fact; capture-stack-2026 establishes that the ~18.3% figure was Artificial Analysis **AA-WER v1** and that the current **AA-WER v2 reports Nova-3 at 5.2%**, refusing to propagate the stale number. This is resolved here by supersession (the newer figure wins; the structural point survives; a Revision Note is added to the superseded lens).

## Statistic Conflicts

### Deepgram Nova-3 third-party WER — ~18.3% (v1) vs. 5.2% (v2) [CRITICAL — resolved by supersession]

- **Document A (older):** `transcription-tooling/synthesis.md` (lines 27, 100, 181) and `transcription-tooling/2026-05-22-transcription-state-of-the-art.md` — "Deepgram Nova-3 is the clearest documented case: 5.26% vendor-published batch WER vs. approximately 18.3% on third-party Artificial Analysis measurement — a 3.5× multiplier." Tagged `[reported]`, sourced to a secondary practitioner blog citing Artificial Analysis (the primary AA dashboard was not directly verified in that pass — see that lens's own Sources note, line 199).
- **Document B (newer):** `capture-stack-2026/synthesis.md` (GQ1, line 19) — "The lens corrected a propagating error from the prior Transcription & Tooling synthesis: the '~18.3% Nova-3 on Artificial Analysis vs. 5.26% vendor, a 3.5× gap' claim was **AA-WER v1**; the current **AA-WER v2 reports Nova-3 at 5.2%**." Verified directly against the Artificial Analysis harness (AA-WER v2, confirmed independent, run 4×/day), cross-confirmed against the /batch view; the missing v1→v2 changelog is flagged `[data not found]`.
- **Stronger source:** capture-stack-2026 (direct verification of the live independent harness; the older lens's figure was an unverified secondary citation that the older lens itself flagged as un-verified-against-primary).
- **Same lens / cross-lens:** Cross-lens within recorders-posture.
- **Assessment:** Genuine numeric contradiction, but a **legitimate evolution, not a fabrication** — Artificial Analysis re-versioned its harness (v1 → v2) between the two research passes and moved the Nova-3 number. The capture-stack lens already caught this and explicitly refused to carry the stale figure forward (the fact review of that lens commended this as preventing the error-propagation failure mode). **The structural claim survives both figures** (independent harnesses report higher WER than vendor LibriSpeech-clean numbers, and benchmark ≠ field). Only the specific 18.3% number and the "3.5× gap" gloss are superseded.
- **Resolution applied (this pass):** Resolved by supersession in favor of the v2 figure (Nova-3 = 5.2% on AA-WER v2). A **Revision Note added to `transcription-tooling/synthesis.md`** flagging that the ~18.3% / 3.5× figure was AA-WER v1 and is superseded by capture-stack-2026's verified AA-WER v2 value, with the structural lab-to-field point preserved. The domain synthesis v2 carries the corrected figure and notes the supersession rather than presenting both numbers contradictorily. The Deepgram **5.26% vendor-published** figure is unchanged (it is a vendor claim in both lenses and is consistent).

### pyannote 3.1 DER on AMI — 18.8% [CONSISTENT across all lenses that cite it]

- **transcription-tooling/synthesis.md** (lines 58, 169, 100): "pyannote 3.1 ... published DER on AMI ... is 18.8% ... AVA-AVD-style crosstalk pushes DER to 50%."
- **capture-stack-2026/synthesis.md** (GQ5, lines 49, 52): "pyannote 3.1 = **18.8% DER on AMI** (headset, no collar, overlap included) [verified from model card]; AVA-AVD crosstalk = 50.0%." Adds the 2026 development: NVIDIA Streaming Sortformer 6.57% on 2-spk CALLHOME / 4.88% CH109 but 18.91% on DIHARD-III full; independent arXiv:2509.26177 shows pyannote 3.1 at 17.1% with a 0.25 s collar vs. newer entrants at 10–13%.
- **Assessment:** No conflict — identical baseline (18.8% AMI, no collar; 50.0% crosstalk), both verified against the pyannote model card. capture-stack-2026 **extends** the figure forward (does the field close the gap? partially) rather than contradicting it. The 17.1%-with-collar figure in capture-stack is explicitly a different evaluation protocol (0.25 s collar) and is flagged as only loosely comparable to the 18.8% no-collar figure — this is a protocol nuance the capture-stack lens surfaces itself, not an inconsistency. **This is the diarization figure the orchestration flagged: the domain synthesis v2 carries the 18.8% AMI baseline and the capture-stack "narrows-but-does-not-eliminate" update together, with the Sortformer 2–4-speaker improvement noted.**

### BIPA statutory damages — $1,000 / $5,000 per violation [CONSISTENT]

- **recording-law/synthesis.md** (line 64): "BIPA penalties run up to $5,000 per reckless violation per person."
- **biometric-capture/synthesis.md** (GQ1, line 19; Takeaway 1): "$1,000/$5,000 liquidated damages (740 ILCS 14/20)" — the $1,000 negligent / $5,000 intentional-or-reckless split, verbatim from § 20.
- **Assessment:** No conflict. recording-law cites the ceiling ($5,000 reckless); biometric-capture supplies the full two-tier figure ($1,000 negligent / $5,000 reckless). Consistent; biometric-capture owns the precise statutory citation.

### Whisper large-v3 lab-to-meeting WER — 2.01% / 15.95% [CONSISTENT]

- **transcription-tooling/synthesis.md** (line 27): "Whisper large-v3's published WER spans from 2.01% (LibriSpeech clean) to 15.95% (AMI meeting audio) on the same model."
- **capture-stack-2026/synthesis.md** (Pattern 1, line 65): references "the prior lens's documented lab-to-meeting gap (Whisper LibriSpeech-clean 2.01% vs. AMI 15.95%)" — cross-reference, identical figures.
- **Assessment:** No conflict; capture-stack cross-references rather than re-deriving. Consistent.

### Open ASR Leaderboard WER (Parakeet 6.05%, Whisper large-v3 7.44%, Canary-Qwen 5.63%) [CONSISTENT]

- **transcription-tooling/synthesis.md** (line 13): Parakeet TDT-0.6B-v2 ~6.05%; Whisper large-v3 7.44%; Canary-Qwen-2.5B 5.63%.
- **capture-stack-2026/synthesis.md** (GQ2, line 25): Parakeet TDT 0.6B v2 = 6.05% (RTFx 3390); Canary-Qwen-2.5B = 5.63% (RTFx 418); Whisper large-v3 = 7.44%, turbo 7.83%, distil 7.21% [verified from Table 3, arXiv:2510.06961v4].
- **Assessment:** No conflict — identical figures; capture-stack adds RTFx and the verified table reference. The commercial-comparison set differs (transcription-tooling cites Cohere Labs Transcribe 5.42% / IBM Granite-Speech-4.0 5.52% as the top commercial entrants on the *open* leaderboard; capture-stack cites the *Artificial Analysis* commercial harness — ElevenLabs Scribe v2 2.2%, AssemblyAI Universal 3.8%, Gladia 4.1%, Nova-3 5.2%). These are two different harnesses measuring two different things (open-leaderboard self-reported entries vs. AA independent commercial-API harness) and are not in conflict; the domain synthesis should keep them distinguished.

## Duplicated Quotes

No verbatim quote is propagated across documents in a corroboration-risk way. Specifically checked across the four new lenses:

- The ICO transient-processing quote ("it is still processing if you only briefly create, collect or store information (sometimes known as transient processing)") appears in **what-is-a-recording** (GQ3) and **cross-border-and-ai-act** (GQ1). Both attribute it to the ICO; cross-border is the lens that owns the GDPR primary and what-is-a-recording uses it as the definitional hinge. **Attribution consistent; low risk** — it is a published regulator statement, used once as definitional anchor and once as the GDPR limit-case anchor, not laundered as independent corroboration.
- The EDPB Virtual Voice Assistants "uniquely identifying" gloss appears only in **cross-border-and-ai-act** (GQ1); **biometric-capture** states the parallel BIPA "used to identify" line independently from the BIPA statute, not from the EDPB. No propagation.
- The NYC Bar 2025-6 "predicate voice recording" / "merely wishing to obtain an accurate record" quotes appear only in **what-is-a-recording**.
- The Bloomberg/Womble "in-transit kind of interception" quote appears only in **what-is-a-recording**.
- BIPA, GDPR, Criminal Code s. 184, IPA s. 3, EU AI Act Art. 5(1)(f) statutory excerpts each appear only in the lens that owns the relevant primary. No cross-document statutory-text propagation.

The corpus is clean on this dimension.

## Contradictions

### Ephemerality thesis — CONSISTENT across all four A — Capture lenses [flagged thread #1: confirmed]

- **what-is-a-recording** (GQ3, Pattern 2): "Ephemerality is a retention strategy, not a consent strategy." Two-bucket architecture: acquisition/consent survives, retention falls.
- **biometric-capture** (GQ5, line 39): "Ephemerality is a retention strategy. It is neither a consent strategy (§ 15(b)) nor a use strategy (§ 15(c))." Refines the seam into a three-way split (§ 15(a) shrinks; § 15(b) inert; § 15(c) only partly protective).
- **cross-border-and-ai-act** (Key Findings, Pattern 1): "the two-bucket seam the US lenses found holds at every border, and GDPR is its limit case" — Art. 4(2) processing is operation-keyed, so lawful-basis/Art. 9 survive transient processing; only Art. 5(1)(e) storage-limitation contracts.
- **capture-stack-2026** (GQ3, Pattern 2, Takeaway 6): "Zero-retention is necessary, not sufficient ... a zero-retention mode is a *retention*-layer control — it shrinks BIPA § 15(a), GDPR Art. 5(1)(e) ... but the consent/lawful-basis duty (GDPR Art. 6, BIPA § 15(b)) fires on acquisition regardless."
- **Same lens / cross-lens:** Cross-lens, all four A — Capture lenses.
- **Assessment:** **No contradiction — this is strong, deliberate cross-lens corroboration.** The thesis is stated in the same shape everywhere, and each lens marks the precise refinement it contributes (biometric adds the § 15(c) third bucket; cross-border identifies GDPR as the limit case where ephemerality buys least; capture-stack confirms it from the tooling side). The two original-four lenses do not contradict it either (recording-law's consent posture and notebook-tradition's GDPR caveat are consistent with "consent survives"). The domain synthesis v2 elevates this to the spine.

### Diarization vs. identification line — CONSISTENT [flagged thread #2: confirmed]

- **biometric-capture** (GQ2): BIPA "voiceprint" identifier; the Illinois split on whether the identifier prong carries a "must identify" requirement (*Martell* / *Daichendt* "capacity to identify" vs. *Colombo* / *Gunderson*). Pure within-meeting clustering that is never matched to identity is the strongest candidate to fall outside BIPA; speaker *recognition* that persists/identity-binds is inside on any reading.
- **cross-border-and-ai-act** (GQ1): GDPR Art. 9 special-category status triggers only when biometric data is processed "for the purpose of uniquely identifying a natural person" (EDPB VVA Guidelines 02/2021), so plain transcription is ordinary Art. 6 while speaker *identification* needs Art. 9(2)(a) — "Art. 9 mirrors the BIPA diarization line exactly."
- **capture-stack-2026** (GQ5, GQ3): describes what diarization technically does — clustering "Speaker 1 / Speaker 2," not identity-matching; the legal cross-reference notes ZDR shrinks § 15(a) but consent fires regardless, and explicitly does *not* re-derive the law.
- **Same lens / cross-lens:** Cross-lens.
- **Assessment:** **No contradiction — consistent and mutually reinforcing.** The technical description (capture-stack: clustering ≠ identity match) is exactly the factual predicate the two legal lenses hang the identification line on. cross-border itself states the BIPA/GDPR parallel ("mirrors ... exactly"). The line is: *diarization-as-clustering is the favorable-but-untested case; speaker-recognition/identity-binding is inside the biometric regime on any reading.* Stated consistently in all three.

### In re Otter.AI docket No. 5:25-cv-06911 — CONSISTENT attribution [flagged thread #3: confirmed]

- **biometric-capture** holds the verified entry (Sources of Uncertainty, line 107): "the Otter motion-to-dismiss hearing (May 20, 2026, N.D. Cal., Judge Eumi K. Lee) ... no found ruling as of June 2026 ... Tagged `[contested / live docket]`."
- **what-is-a-recording** (GQ4, line 27): "*In re Otter.ai Privacy Litigation*, No. 5:25-cv-06911" — same docket number, cited for the non-consenting-third-party theory.
- **capture-stack-2026** (GQ3, line 37): "Otter is the subject of *In re Otter.AI Privacy Litigation*, No. 5:25-cv-06911 (cross-referenced from the Biometric Capture lens, which holds the verified docket)." Explicit holder attribution.
- **transcription-tooling** (line 41): "In re Otter.AI Privacy Litigation, 5:25-cv-06911, filed August 2025" — same docket number.
- **recording-law** (line 64): references "putative class actions ... against Otter.ai, Fireflies.ai, and Microsoft Teams ... in Illinois federal court" without the docket number.
- **Same lens / cross-lens:** Cross-lens.
- **Assessment:** **No contradiction.** The docket number 5:25-cv-06911 is identical in all four lenses that cite it, and capture-stack correctly names biometric-capture as the holder of the verified entry. **One nuance worth a synthesis note (not a contradiction):** recording-law's prose describes the BIPA class actions as filed "in Illinois federal court," while biometric-capture and what-is-a-recording locate the consolidated *In re Otter.AI* matter in **N.D. Cal.** (Judge Eumi K. Lee). These are reconcilable — the original BIPA-theory suits were filed in Illinois (recording-law's framing, and the underlying complaints), and the consolidated privacy MDL/class proceeding sits in N.D. Cal. The biometric-capture lens, which holds the verified docket, is the authority; the domain synthesis v2 should use N.D. Cal. / Judge Lee for the consolidated docket and reserve "Illinois federal court" for the BIPA-statute exposure framing generally. **Recommendation: low-priority prose-precision note only; biometric-capture's verified entry governs.**

### US vs. non-US consent posture — COMPLEMENTARY, not contradictory [flagged thread #5: confirmed]

- **recording-law** (US): federal one-party floor (§ 2511(2)(d)); ten all-party states with material internal differences; disclosed all-party consent as the lowest-common-denominator posture; explicitly flags non-GDPR international regimes (UK/Canada/Australia) as a Critical *gap* it cannot fill.
- **cross-border-and-ai-act** (non-US): fills exactly that gap — UK is one-party-with-disclosure (IPA 2016 s. 3, correcting the stale RIPA s. 1 framing); Canada federally one-party (CC s. 184(2)(a)) with PIPEDA + Quebec Law 25 as the sharp edge; Australia jurisdictionally split (Victoria party-may-record, NSW/WA effectively all-party); GDPR Art. 4(11) clear-affirmative-action. Concludes all-party disclosed consent is "the lowest common denominator across every regime here" — the same conclusion recording-law reached for the US.
- **Same lens / cross-lens:** Cross-lens.
- **Assessment:** **No contradiction — designed handoff.** cross-border explicitly answers the gap recording-law flagged, and both land on disclosed all-party consent as the universal posture. The one prose nuance: recording-law speculated that "all-party-disclosed-consent would handle UK and Canada practically — both are one-party-consent jurisdictions"; cross-border confirms this and adds the Australian all-party states (NSW/WA) and Quebec's pre-deployment CAI filing as the items the universal script does *not* fully resolve (those are architectural/filing duties, not consent duties). Consistent; cross-border is the authority on the non-US specifics.

### "Solved-enough" transcription scope — CONSISTENT across the two tooling lenses

- **transcription-tooling** (Implications): open-weights "solved-enough" for standard American/British English; explicitly *not* for materially non-English or heavily accented counterparties (Koenecke 2020 ~1.84× AAVE; Zheng 2025).
- **capture-stack-2026** (Pattern 1, Counter-evidence): "Parity is proven on the benchmark, not in the field — for either path," and the local-vs-best-commercial English gap is now under ~2–4 WER points, but leaderboard WER "does not predict real noisy-client-meeting WER."
- **Assessment:** No conflict. capture-stack tightens the claim (parity is now under ~2–4 WER points on the leaderboard; routing should be by confidentiality not accuracy) but preserves the same scope qualifier (benchmark ≠ field; accent gap persists). Consistent evolution.

## Source Concentration

Sources cited in 3+ documents in this domain:

| Source | Documents Citing It | Concern Level |
|--------|-------------------|---------------|
| GDPR primary text (gdpr-info.eu / EUR-Lex Arts. 4/5/6/9/28) | cross-border (heavy), what-is-a-recording (Art. 4(2)), recording-law (Art. 6/7/4(11)), notebook-tradition (Art. 6 caveat) | Low — authoritative primary mirror; each lens cites the article its own analysis turns on; cross-border owns the full treatment |
| BIPA 740 ILCS 14 (§ 10/15/20) | biometric-capture (heavy), recording-law (the gap flag), what-is-a-recording (§ 15(b) hinge), capture-stack (cross-ref only) | Low — biometric-capture owns the verbatim primary; the others cite it as the cross-lens dependency they explicitly defer to |
| In re Otter.AI docket (5:25-cv-06911) | biometric-capture (verified holder), what-is-a-recording, capture-stack, transcription-tooling | Low — single consistent docket number; holder explicitly designated (biometric-capture); not a single-point-of-failure for any conclusion |
| pyannote 3.1 model card (AMI DER) | transcription-tooling, capture-stack-2026 | Low — both verified against the model card; capture-stack extends with Sortformer + arXiv:2509.26177 |
| Artificial Analysis speech-to-text harness | transcription-tooling (v1, secondary), capture-stack-2026 (v2, verified) | **Medium** — single independent commercial harness; capture-stack discloses this as a Source of Uncertainty (one harness, ~8h audio, v1→v2 re-versioning). The domain synthesis should treat the AA *ordering* as indicative, not definitive, and not lean further on it |
| EU AI Act primary (Arts. 5/6/26/50 + Annex III + Commission timeline) | cross-border (heavy), transcription-tooling (the Aug-2026 gap flag), recording-law (gap flag) | Low — cross-border owns the verbatim text and the date analysis; the two originals only flagged the gap that cross-border later filled |

**The pattern.** Source concentration is appropriate and well-managed. The A — Capture lenses repeatedly cite each other's owned primaries by explicit cross-reference (e.g., capture-stack defers BIPA to biometric-capture; what-is-a-recording defers the international layer to cross-border) rather than re-deriving — the same clean cross-referencing architecture v1 praised, now extended to eight lenses. The one Medium item is the **single independent commercial harness (Artificial Analysis)**: it is the only independent source for the commercial WER ordering, it re-versioned between passes (the source of the one contradiction above), and the domain synthesis should carry it as indicative only.

## Propagated Error Candidates

### The Nova-3 ~18.3% / "3.5× gap" figure — the one real propagation, caught before it spread

- **Appeared in:** `transcription-tooling/synthesis.md` and its research doc (the figure existed in the v1 corpus and fed the v1 domain synthesis, which presented "~18.3% on third-party Artificial Analysis ... cleanest documented case of the 3–4× multiplier" as live fact).
- **Why it was suspicious:** It was a `[reported]` figure from a secondary practitioner blog citing Artificial Analysis, never verified against the AA primary (the transcription-tooling lens disclosed this itself at its Sources note, line 199).
- **Verification done:** capture-stack-2026 fetched the AA harness directly, found it had re-versioned (v1 → v2) and now reports Nova-3 at 5.2%, and **refused to propagate the stale figure** — explicitly naming it as a corrected propagating error. This is the textbook good outcome: the newer lens caught the older lens's unverified secondary figure before it calcified.
- **Resolution:** Resolved by supersession (see Statistic Conflicts). Revision Note added to transcription-tooling/synthesis.md; domain synthesis v2 carries 5.2% and notes the supersession.

No other propagated-error candidates in the A — Capture set. The ephemerality thesis, the diarization line, and the Otter docket all recur across lenses, but each recurrence is independent corroboration with the owning lens explicitly designated and cross-referenced — the opposite of the propagation pattern.

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|-------------------|--------|
| 1 (Critical — RESOLVED) | Nova-3 ~18.3% (AA-WER v1) superseded by 5.2% (AA-WER v2) | transcription-tooling (synthesis + research doc), v1 domain synthesis | **Done this pass:** Revision Note added to transcription-tooling/synthesis.md; domain synthesis v2 carries the corrected 5.2% figure, notes the supersession, preserves the structural lab-to-field point. Resolved by supersession. |
| 2 (Low — prose precision) | "Illinois federal court" (recording-law) vs. "N.D. Cal., Judge Lee" (biometric-capture) for the consolidated In re Otter.AI docket | recording-law, biometric-capture | No doc edit required. Domain synthesis v2 uses N.D. Cal. / Judge Lee for the consolidated docket (biometric-capture is the verified holder) and reserves "Illinois federal court" for the general BIPA-statute exposure framing. |
| 3 (Low — synthesis awareness) | Two distinct ASR harnesses (Open ASR Leaderboard commercial entries vs. Artificial Analysis commercial-API harness) report different commercial leaders | transcription-tooling, capture-stack-2026 | Keep the two harnesses distinguished in synthesis; do not blend their commercial rankings. Treat AA ordering as indicative (single harness, re-versioned). |
| 4 (Low — synthesis awareness) | DER protocol difference (18.8% AMI no-collar vs. 17.1% AMI 0.25 s-collar for pyannote) | capture-stack-2026 (self-flagged) | Carry the 18.8% no-collar baseline as the headline figure; note the collar-protocol nuance and the Sortformer 2–4-speaker improvement; do not present collared and uncollared numbers as a contradiction. |

---

## v1 intra-domain findings — carried forward (still hold)

The 2026-05-22 v1 check (4 lenses) found 11 issues, 2 critical. Their disposition is unchanged and they remain the responsibility of the original four lenses:

1. **Hickman v. Taylor confidence-tag conflict** (recording-law `[reported — Justia 403]` vs. notebook-tradition `[verified]` on the same URL) — a Phase-3 fact-review item for the original four; not re-opened by the A — Capture pass. The substantive claim (consultant notes enjoy no work-product protection absent counsel direction) is consistent and correct in both.
2. **Whisper "1% hallucination" framing** — notebook-tradition Overview drops the "~38% harmful" qualifier that transcription-tooling treats as load-bearing (note: transcription-tooling's Phase-3.5 correction moved this from "~40%" to "~38%"; the domain synthesis v2 uses ~38%). Rhetorical-accuracy item; numbers agree.
3. **PARSE +2.5 to +68.6 pp distribution vs. the "10–15%" gloss** — resolved within two-phase-bridge; no propagation.
4. **Project Veritas URL typo** (`/posts/` should be `/opinions/`) — intra-document hygiene in recording-law.
5. **Clean cross-referencing architecture** (recording-law → transcription-tooling → notebook-tradition → two-phase-bridge) — a strength, now extended to the four A — Capture lenses.

None of the v1 findings contradicts anything in the A — Capture lenses.

---

*End of consistency check v2. The eight-lens recorders-posture corpus is internally consistent on its load-bearing threads (the ephemerality two-bucket thesis, the diarization-vs-identification line, the disclosed-all-party-consent posture, the provenance-pointer/HITL defense). The single genuine cross-document contradiction — the Nova-3 / Artificial-Analysis DER-gap figure — is resolved by supersession in favor of the newer verified figure, with a Revision Note added to the superseded lens. Domain may proceed to synthesis v2.*
