# Consistency Check: The Recorder's Posture

**Date:** 2026-05-22
**Scope:** recorders-posture domain (4 lenses)
**Documents reviewed:** 4
**Issues found:** 11
**Critical issues:** 2

## Documents in scope

- `recorders-posture/recording-law/2026-05-22-consent-law-and-litigation-posture.md` ("recording-law")
- `recorders-posture/transcription-tooling/2026-05-22-transcription-state-of-the-art.md` ("transcription-tooling")
- `recorders-posture/notebook-tradition/2026-05-22-contemporaneous-notes-as-craft.md` ("notebook-tradition")
- `recorders-posture/two-phase-bridge/2026-05-22-two-phase-extraction-and-intake.md` ("two-phase-bridge")

## Summary

The recorders-posture corpus is largely internally consistent — there are no fabricated quotes, no numeric contradictions on the load-bearing statistics (Whisper hallucination, AMI WER, PARSE gain, MetaGPT executability), and the cross-document architecture (legal frame → tooling state → notebook tradition → two-phase synthesis) is mutually reinforcing rather than contradictory. The two material issues are (a) a *Hickman v. Taylor* primary-source tag inconsistency — notebook-tradition cites the Justia primary as `[verified]` while recording-law explicitly documents that the same Justia URL returned 403 and downgraded to `[reported]` — and (b) the notebook-tradition Overview's loose paraphrase of the Whisper hallucination claim ("transcription stack… still hallucinates roughly 1% of the time") which omits the load-bearing "~40% harmful" follow-on that transcription-tooling treats as the operationally consequential half of the finding. Lower-priority issues are concentrated in URL hygiene (one mistyped Ninth Circuit URL inside recording-law itself) and source over-concentration on a small set of secondary mirrors (Justia, Wikipedia, Cornell LII) for legal primaries that returned 403 errors.

## Statistic Conflicts

### Whisper hallucination rate — consistent on the number, inconsistent on the harm-rate framing

- **transcription-tooling:** "187 segments contained pure hallucination — roughly 1% of test cases" and "~40% of hallucinations contained explicit harms" ([Cornell Chronicle / Montreal AI Ethics Institute summary]) — paired together as the load-bearing finding.
- **notebook-tradition:** "the Transcription & Tooling document catalogued why 2026 ASR still hallucinates roughly 1% of the time" (Implications, line 169) — the 1% figure is consistent, but the 40%-harmful qualifier is dropped.
- **Stronger source:** transcription-tooling (it is the lens that owns the underlying Koenecke et al. FAccT 2024 sourcing).
- **Recommended resolution:** This is not a numerical conflict — the 1% figure agrees across documents. It is a *framing* drop in notebook-tradition that softens the consequence. Low-priority; correct in synthesis or by adding "with ~40% containing explicit harms" to the notebook-tradition reference. Flag noted; no document edits required at consistency-check phase.

### PARSE — internal nuance, not a cross-document conflict

- **two-phase-bridge:** Reports PARSE per-cell gains ranging from +1.9 pp (SGD / Claude 3.7) to +68.6 pp (SWDE / Claude 3.7), with an explicit critique that PROGRAM.md's "10–15%" gloss "is an average across all three datasets and models — it understates SWDE and overstates SGD" (line 35).
- **transcription-tooling:** References PARSE only by arXiv ID (`arXiv:2510.08623`) at line 133, deferring to two-phase-bridge for analysis. No competing numeric claim.
- **Status:** No conflict. two-phase-bridge already corrected the "reason freely then structure" gloss per the project's prior retrospective. The narrower transcription-tooling reference is appropriately bounded.

## Duplicated Quotes

None at the level of verbatim quoted text propagated across documents in a way that creates corroboration risk. Specifically checked:

- The Whisper model card warning ("Models may generate text not actually spoken in the audio…") appears only in transcription-tooling.
- The Koenecke paper's findings are quoted only in transcription-tooling.
- The PARSE abstract is quoted verbatim only in two-phase-bridge.
- The MetaGPT abstract is quoted verbatim only in two-phase-bridge.
- The PROGRAM.md Converged Research Finding #7 ("Two-phase architecture (explore then formalize) at every layer…") is quoted only in two-phase-bridge.
- Statutory excerpts (Cal. Penal Code § 632, FRE 803, FRE 612, FRE 901, ORS 165.540, GDPR Art. 6/7) appear only in the document that owns the relevant primary; no propagation across documents.

The corpus is clean on this dimension.

## Contradictions

### *Hickman v. Taylor* — confidence-tag inconsistency on the same primary URL

This is the most significant internal-domain issue. The two documents disagree on whether the *Hickman* primary opinion is accessible:

- **recording-law (line 113):** "[*Hickman v. Taylor*, Wikipedia summary]; [Florida Bar Journal: 'The Work-Product Privilege in a Nutshell']) **[reported — primary opinion at supreme.justia.com returned 403; verification through secondary sources]**." Recording-law explicitly documents that `supreme.justia.com/cases/federal/us/329/495/` returned 403 during fetch, and uses Wikipedia + Florida Bar as secondary verification.
- **notebook-tradition (line 30):** "([*Hickman v. Taylor*, 329 U.S. 495 (1947), Justia](https://supreme.justia.com/cases/federal/us/329/495/)) **[verified]**." Same URL, but tagged `[verified]`. Notebook-tradition's Sources block (line 181) likewise lists this URL as `primary case law`.
- **Same lens or cross-lens:** Cross-lens within the recorders-posture domain.
- **Assessment:** Genuine confidence-tag conflict. Either the Justia URL is accessible (notebook-tradition's claim) or it returned 403 (recording-law's claim). Both cannot be true unless the URL's availability changed between fetches. The recording-law author surfaced the failure explicitly; the notebook-tradition author likely did not retry-and-document the same failure, defaulting to `[verified]` based on link presence.
- **Recommended resolution:** Phase 3 fact review should re-fetch the URL and either (a) upgrade recording-law's note if Justia is now accessible, or (b) downgrade notebook-tradition's `[verified]` to `[reported — Justia 403, verified via Florida Bar / Wikipedia secondary]`. The substance of the *Hickman* claim is uncontested — only the confidence tag is misaligned.

### *Hickman* — substantive claim is consistent across the two documents

- **recording-law (line 113):** "ordinary engagement notes are *not* work product; only material prepared in anticipation of identifiable litigation qualifies, and even that requires the work to be at counsel's direction to maximize protection."
- **notebook-tradition (line 30):** "a consultant's handwritten notes of a client interview enjoy no Hickman protection unless taken at the direction of counsel in anticipation of litigation."
- **Assessment:** Identical legal claim, independently arrived at — this is *correct* corroboration, not a propagation risk. The two documents reinforce one another on the consultant-no-privilege conclusion.

### FRE rules — clean partition between documents

- **recording-law:** Owns FRCP 26(b)(1), 26(b)(3), 45 (civil-procedure rules, *not* evidence rules).
- **notebook-tradition:** Owns FRE 803(5), 803(6), 612, 901 (evidence rules) — the rules that govern admissibility and authentication of contemporaneous notes.
- **Status:** No conflict. The Phase 1 retrospective worry was that the two documents might cite the same FRE rules inconsistently. They do not — recording-law cites civil-procedure rules (FRCP), notebook-tradition cites evidence rules (FRE). The naming convention is consistent in each document, and the two domains do not overlap. This was a worry that turned out fine.

### Provenance-pointer architecture — complementary, not contradictory

- **transcription-tooling (line 127, 135, 168, 174):** Proposes `[start, end, speaker, text]` tuples as the standard output of Stage 1, with downstream Stage 2 extractions carrying pointers back to these spans.
- **two-phase-bridge (Findings §3, §5):** Proposes the broader two-phase extraction model (free reasoning → structured artifact + HITL validation), with reference to Sextant's typed-artifact format v0.1.0 (`schema_version`, `rationale`, `ambiguity_records`, `nfr_status`).
- **Assessment:** Complementary architectures at different scales. transcription-tooling's provenance pointer is *inside* what two-phase-bridge calls the audio-to-transcript stage; two-phase-bridge's typed `TaskEnvelope` is *outside* it. The two documents reinforce each other rather than competing. No conflict.

### Mueller & Oppenheimer 2014 — confined to notebook-tradition, no over-claiming elsewhere

- **notebook-tradition (lines 105–113, 141):** Reports the Mueller & Oppenheimer 2014 finding alongside its two failed preregistered replications (Morehead, Dunlosky & Rawson 2019; Urry et al. 2021). Honest summary: "*handwriting changes note content* (more paraphrase, fewer verbatim words) is well-replicated; *handwriting causes better conceptual learning* is contested and has failed direct preregistered replication twice."
- **Other documents:** Mueller & Oppenheimer 2014 is not cited in recording-law, transcription-tooling, or two-phase-bridge. The replication-failure framing is correctly contained to the document that owns it.
- **Status:** No conflict. The Phase 1 retrospective concern (that another document might over-claim the original Mueller & Oppenheimer finding) is unfounded — the finding is not invoked elsewhere in the domain.

### "Reason freely then structure" — PARSE framing tightened in two-phase-bridge, not over-claimed elsewhere

- **two-phase-bridge (lines 35, 39, 188, 192):** Explicitly notes the PROGRAM.md gloss "outperforms direct structured output by 10–15%" "compresses a distribution that ranges from +1.9 pp to +68.6 pp," and that PARSE itself does *not* describe its mechanism as "reason freely first, then structure" — its mechanism is schema optimization plus reflection-based validation. The document's Implications and Counter-Evidence sections explicitly warn against "treating it as a single-axis lever" and against "collapsing the human-craft and LLM-architecture claims into a single principle."
- **transcription-tooling (line 133):** References PARSE only as a forward pointer ("Source Code's separate Two-Phase Bridge lens will trace the PARSE / two-phase-extraction literature (arXiv:2510.08623) that anchors this; this lens treats it as a downstream constraint on the pipeline"). It does *not* repeat PROGRAM.md's "10–15%" gloss or independently characterize PARSE's mechanism.
- **Assessment:** The Phase 1 retrospective tension is correctly resolved. transcription-tooling defers to two-phase-bridge for PARSE analysis rather than independently glossing the paper. two-phase-bridge owns the nuance.

### Project Veritas v. Schmidt URL — typo inside recording-law (intra-document)

- **recording-law line 62:** `https://cdn.ca9.uscourts.gov/datastore/opinions/2025/01/07/22-35271.pdf` (correct path — `/opinions/`)
- **recording-law line 153:** `https://cdn.ca9.uscourts.gov/datastore/posts/2025/01/07/22-35271.pdf` (incorrect path — `/posts/` instead of `/opinions/`)
- **recording-law line 173 (Sources):** `/opinions/` again — correct.
- **Same lens / cross-lens:** Intra-document inside recording-law.
- **Assessment:** Single-character URL typo (`posts` should be `opinions`). The second URL will return 404. This is a low-severity hygiene issue within a single document, not a cross-document inconsistency — flagging here only because the consistency check encountered it while indexing the *Project Veritas* citation.
- **Recommended resolution:** Phase 3 review of recording-law should correct line 153's URL to match lines 62 and 173.

## Source Concentration

Sources cited in 3 or more documents in this domain:

| Source | Documents Citing It | Concern Level |
|--------|-------------------|---------------|
| *Hickman v. Taylor* (Justia primary URL `supreme.justia.com/cases/federal/us/329/495/`) | recording-law, notebook-tradition | Medium — same URL, conflicting confidence tags (see Contradictions section) |
| Florida Bar, "The Work-Product Privilege in a Nutshell" | recording-law, notebook-tradition | Low — load-bearing for the consultant-no-privilege claim but used in two complementary ways (recording-law: privilege gap; notebook-tradition: opinion-work-product strength) |
| Cornell LII (FRCP 26, FRE 803, FRE 612, FRE 901, Cal. Penal Code, etc.) | recording-law, notebook-tradition, two-phase-bridge (via cross-reference) | Low — Cornell LII is a respected primary-text mirror for federal rules; concentration is appropriate for a corpus heavily grounded in federal statutory text |
| Wikipedia (used as secondary for *Hickman*, *Zubulake*, *Lawrence Weed*) | recording-law, notebook-tradition | Medium — Wikipedia is appearing as the secondary-of-last-resort when Justia / paywalled primaries fail. This is appropriate per the document tagging but the project should not lean further on Wikipedia in Phase 4 synthesis |
| PROGRAM.md (`/home/ubuntu/sextant/docs/superpowers/PROGRAM.md`) | two-phase-bridge (heavy), transcription-tooling (light, via cross-references) | Low — PROGRAM.md is the named destination per CLAUDE.md's "Relationship to Sextant Discovery" framing; not an external single point of failure |
| Roy Peter Clark / Poynter (2015) | notebook-tradition, two-phase-bridge | Low — appropriately load-bearing for the journalist's two-phase / post-interview-expansion practice; two-phase-bridge correctly cross-references rather than re-investigating |
| Lawrence Weed 1968 NEJM + 2009 Permanente interview | notebook-tradition, two-phase-bridge | Low — SOAP / problem-oriented medical record; two-phase-bridge correctly cross-references |

**The pattern.** Source concentration is appropriate and well-managed. Where the same source is cited twice, it is typically once as primary subject and once as cross-reference, with the secondary citation explicitly deferring to the primary document. The one medium-severity item is the *Hickman v. Taylor* Justia URL — see Contradictions.

## Propagated Error Candidates

### None of the high-priority pattern

The True-North-style "fabricated number propagated across documents" failure mode does not appear in this corpus. Specifically checked for:

- The Whisper "1% hallucination" figure → consistent across the two documents that mention it; sourced to Koenecke et al. via Cornell Chronicle.
- The Whisper AMI WER (15.95%) → cited only in transcription-tooling; not propagated.
- The PARSE "10-15%" gloss → two-phase-bridge explicitly identifies and corrects the over-compression; transcription-tooling defers rather than independently glossing.
- The MetaGPT 3.75 vs. 2.25 executability → cited only in two-phase-bridge; the document itself flags a 3.9 figure from search results as `[contested]` and recommends PDF verification.
- The Ferrari et al. 2018 "32% of detectable ambiguities surface during live sessions" claim → cited only in two-phase-bridge (line 100, line 140) as a quote from PROGRAM.md; not propagated.

### Low-severity attribution propagation worth noting

**The "Caro SU annotation" technique.** notebook-tradition (line 24) attributes the marginal "SU" / "Shut Up" technique to Caro's *Working* (Knopf 2019), reported via NPR 2019 and a Patrick T. Reardon book review. The attribution is tagged `[reported — Caro's *Working* not directly accessed; the SU technique is widely reported in book reviews and interviews]`. This is correctly flagged within notebook-tradition; the same anecdote is then *referenced* in two-phase-bridge (line 127, lines about journalist's notebook practice) by cross-reference rather than independent claim. No propagation problem. Flag noted only for Phase 3 review — if the *Working* primary cannot be verified, the SU detail should remain tagged `[reported]` everywhere it surfaces.

**The Caro "While I am aware that there is no Truth, there are Facts…" quote.** notebook-tradition (line 24) attributes this to Caro via NPR 2019, tagged `[paraphrased — exact quote attributed to Caro's *Working* but not verified against primary text]`. Correctly tagged. Phase 3 fact review should verify against the *Working* primary if possible; if not, paraphrasing language should be retained.

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|-------------------|--------|
| 1 (Critical) | *Hickman v. Taylor* confidence-tag conflict on identical Justia URL | recording-law (line 113), notebook-tradition (line 30, line 181) | Phase 3 fact review should re-fetch the URL. If Justia is accessible, upgrade recording-law's note. If still 403, downgrade notebook-tradition's `[verified]` to `[reported]` and document the failure consistently with recording-law's note. |
| 2 (Medium) | Whisper "1% hallucination" framing in notebook-tradition Overview drops the "~40% harmful" qualifier that transcription-tooling treats as load-bearing | notebook-tradition (line 169) | Phase 3 fact review (or Phase 4 synthesis) should ensure the harmful-rate qualifier is preserved when notebook-tradition references the transcription-tooling finding. Low impact on conclusions; high impact on rhetorical accuracy. |
| 3 (Low) | URL typo on second *Project Veritas v. Schmidt* citation (`/datastore/posts/` should be `/datastore/opinions/`) — intra-document only | recording-law (line 153) | Phase 3 review should correct the URL. |
| 4 (Low — for Phase 4 awareness) | Wikipedia appearing twice as fallback-of-last-resort for *Hickman* and *Zubulake* primaries | recording-law, notebook-tradition | Phase 4 synthesis should not introduce additional Wikipedia citations for these primaries; if either becomes load-bearing in synthesis, attempt one more primary-fetch round. |
| 5 (Low — for Phase 3 fact review) | Caro *Working* (Knopf 2019) primary not accessed; the SU annotation technique and the "no Truth, there are Facts" quote are reported via secondary sources | notebook-tradition (line 24), two-phase-bridge (cross-references only) | Phase 3 fact review should attempt one primary-fetch of *Working* via library proxy or Google Books preview; if not feasible, retain the existing `[reported]` and `[paraphrased]` tags. |
| 6 (Information only — no action required) | The four documents constitute a clean cross-referencing architecture: recording-law → transcription-tooling → notebook-tradition → two-phase-bridge synthesizes | all four | This is a strength of the domain. Phase 4 domain synthesis can lean on the existing cross-reference structure. |

---

## Phase 1 retrospective worries — disposition

The Phase 1 retrospective flagged five specific tensions to investigate. Disposition per the indexing performed above:

1. **Recording-law citations propagate to notebook-tradition** — *FRE 803(5)/612/803(6)/901 vs. FRCP 26/45 partition.* Not a propagation problem. The two documents partition cleanly between evidence rules (notebook-tradition) and civil-procedure rules (recording-law). The shared citation is *Hickman v. Taylor* — see issue #1 above (confidence tag, not substance).
2. **Mueller & Oppenheimer 2014** — Confined to notebook-tradition; not over-claimed elsewhere in the domain. Both failed replications (Morehead 2019, Urry 2021) are correctly cited alongside.
3. **Whisper hallucination rate** — Consistent across documents on the 1% figure. notebook-tradition's reference drops the "~40% harmful" qualifier — see issue #2.
4. **PARSE (arXiv:2510.08623)** — two-phase-bridge corrected the framing and the transcription-tooling reference defers cleanly. No tension remains.
5. **Provenance-pointer architecture** — transcription-tooling's `[start, end, speaker]` pointer and two-phase-bridge's typed-artifact architecture are complementary at different scales of the same pipeline. No contradiction.

---

*End of consistency check. Domain may proceed to Phase 3 (per-document gap / source / fact review) for any of the four documents; the two material issues (Hickman tag, Whisper-harm-rate framing) can be folded into Phase 3 corrections via the Revision Notes mechanism.*
