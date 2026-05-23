---
date: 2026-05-22
topic: phase-1-research-complete
branch: main
---

# Handoff Log — Phase 1 Research Complete

## Goal

Run Phase 1 research for all 21 lenses across the 5 Source Code domains using two background research agents at a time for context isolation. Each agent invoked the project's `/research` skill on one (domain, lens, topic) and produced a single comprehensive research document covering the lens's guiding questions, with cite-at-creation, confidence tagging, primary-source preference, quote verification, and a counter-evidence section.

## Files touched

- `tradecraft/elicitation/2026-05-22-discipline-of-elicitation.md` — survey of the elicitation discipline, named techniques, ethics, interrogation boundary. Catlin et al. 2024 systematic review as primary anchor (info-gathering 2.43× more true confessions than direct questioning).
- `tradecraft/humint-source-handling/2026-05-22-source-handling-lifecycle.md` — recruitment lifecycle (FM 2-22.3), MICE → RASCLS, asset/handler ↔ consultant/client mapping. Nunan et al. 2022: attention explains 69% of HUMINT yield variance, warmth 4%.
- `tradecraft/osint-pre-engagement/2026-05-22-osint-and-pre-engagement-dossier.md` — IC OSINT lineage, Bellingcat methodology, 2026 toolchain, GLBA/SCIP/FATF boundary mechanisms. Ayoobi et al. 2024: GPT LinkedIn profiles defeat legacy detectors at 42-52% FAR. Corrected lens README claim that DCID 2/12 is Reagan-era (it's 1994 / Clinton).
- `tradecraft/structured-analytic-techniques/2026-05-22-heuer-ach-and-the-sat-family.md` — Heuer 1999, ACH, SAT family, mapping to Sextant's three-state ambiguity model. Wilcox & Mandel 2024 systematic review: ACH has little/no benefit, may harm judgment. Sextant `assumption_record` ↔ Key Assumptions Check; ACH machinery does not transfer.
- `practitioners-craft/business-analyst/2026-05-22-babok-and-requirements-engineering.md` — BABOK v3 taxonomy verified end-to-end against primary PDF. Davis et al. 2006 systematic review as empirical anchor; structured interviews most effective; intermediate representations lack significant positive effect.
- `practitioners-craft/investigative-journalist/2026-05-22-the-interview-as-profession.md` — Caro's silence (verified to *Working* p. 137), Malcolm's opening (verified verbatim), Sawatsky's playback technique (verified via Paterno AJR profile), Loftus & Palmer 1974 leading-question speeds. Caught misattribution: agilecambridge "Seven Sins" handout is Marquet's *Leadership Is Language*, NOT Sawatsky.
- `practitioners-craft/ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md` — Contextual inquiry, laddering, JTBD provenance dispute (Ulwick vs. Christensen explicit and unresolved), Klement/Moesta behavioural reconstruction as the operational core.
- `practitioners-craft/clinicians-interview/2026-05-22-therapeutic-stance-and-motivational-interviewing.md` — Miller & Rollnick, Rogers core conditions, Hettema/Lundahl meta-analyses. Magill et al. 2018: MI's technical hypothesis supported, relational hypothesis non-significant. Convergence with Nunan: attention > warmth as load-bearing.
- `recorders-posture/recording-law/2026-05-22-consent-law-and-litigation-posture.md` — US state-by-state consent map (2026), GDPR Art. 6/7, Kovel/Hickman, *Project Veritas v. Schmidt* (9th Cir. en banc 2025), 27 distinct primary authorities. Defensible posture: disclosed all-party on-recording consent.
- `recorders-posture/transcription-tooling/2026-05-22-transcription-state-of-the-art.md` — Whisper-v3 SOTA, Koenecke et al. 2024 hallucination findings (~1% rate, ~40% with explicit harms), AP healthcare-deployment investigation. Architectural recommendation: `[start, end, speaker]` provenance pointers from extracted facts back to transcript spans.
- `recorders-posture/notebook-tradition/2026-05-22-contemporaneous-notes-as-craft.md` — Caro/Sawatsky, FRE 803(5)/612/803(6), SOAP/Weed 1968, AICPA AU-C 230, PCAOB AS 1215. Mueller & Oppenheimer 2014 has now failed two preregistered replications (Morehead 2019, Urry 2021); the notebook case rests on contemporaneity + chain of custody, not depth-of-encoding.
- `recorders-posture/two-phase-bridge/2026-05-22-two-phase-extraction-and-intake.md` — PARSE (arXiv:2510.08623) — biggest SWDE gain ~67pp; mechanism is schema optimization + reflection validation, not literally "reason freely then structure." Sextant PROGRAM.md Stage 5 six-sub-node graph. Counter-evidence: Schmidt-Hunter 1998 + Sackett 2022 structured-interview validity is sharp pushback.
- `knowledge-front/llm-wiki-thesis/2026-05-22-karpathy-llm-wiki-thesis.md` — Karpathy primary X posts + gist verified verbatim via web.archive.org. The originating 2026-04-02 X post is titled **"LLM Knowledge Bases"**, NOT "LLM Wiki"; "LLM Wiki" entered the discourse two days later as the gist label. ~100 articles / ~400K words / Obsidian + agent setup.
- `knowledge-front/corpus-curation/2026-05-22-corpus-curation-discipline.md` — Forte/Matuschak/Milo/Appleton primary, plus formal records-management (Dublin Core, PROV-O, link-rot literature). The PKM literature does NOT supply the operational discipline a consulting corpus needs; formal records-management does. Zittrain ~70% link rot, Pew 38% page loss by 2024.
- `knowledge-front/real-time-retrieval/2026-05-22-latency-and-hybrid-retrieval.md` — Miller 1968 thresholds, BM25/dense/rerank/ColBERT lineage, Lost-in-the-Middle 2024, Distracting Effect 2025, RULER 2024, Qiu et al. 2026 VoiceAgentRAG (75% cache hit, 316× speedup on hits). Latency is no longer the binding constraint — the bottleneck has moved upstream into the LLM consumer. Anticipatory pre-fetch is the right architecture.
- `knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md` — Meeting copilots split into two product categories sharing the name: general-purpose ship "live AI" that's operationally post-meeting; sales-engineering tools (Kaia/Clari/Cluely) ship real-time injection. Vaccaro 2024 *Nature Human Behaviour* meta-analysis (106 studies) + Buçinca 2021 + CHI 2024 design-fixation: live suggestion degrades expert performance. "Affordance, not capability, is the load-bearing design variable."
- `knowledge-front/look-up-stigma/2026-05-22-the-look-up-stigma.md` — ABA Op. 512 (July 2024), NYC Bar Op. 2025-6 (Dec 2025), California AB 3030 (Jan 2025), Sharp/Sutter ambient-scribe class actions. Stigma is MIGRATING, not vanishing: visible disclosed retrieval normalizing; invisible AI use explicitly proscribed. Slingshot 2025: 48% of Gen Z workers conceal AI use (higher than older cohorts), contradicting the popular "normalising → stigma decreasing" narrative.
- `apprenticeship/learned-extraversion/2026-05-22-trainable-interpersonal-skill.md` — Fleeson 2001 density-distributions, Hülsheger & Schewe 2011 surface-acting ρ=.39-.48, Lei et al. 2025: self-monitoring → leadership effectiveness is non-significant when subordinates rate (ρ=.034) but ρ=.223 when self-rated. High self-monitors believe they're effective; ratees don't agree.
- `apprenticeship/energy-management/2026-05-22-scheduling-recovery-and-presence.md` — Sonnentag recovery paradox + Albulescu 2022 microbreak (≤10 min doesn't recover high-cognitive-demand work). Ego-depletion replication crisis (Hagger 2016 multilab, Carter 2015 bias-corrected meta) weakens "energy as resource" metaphor. Bloom *Nature* 2024 hybrid-work RCT.
- `apprenticeship/performance-ethics/2026-05-22-manufactured-warmth-and-performance-ethics.md` — Stanislavski/Strasberg/Meisner/Goffman/Hochschild/Sartre/Williams + Bellaby just-intelligence framework. Üngüren 2025 N=1,252: surface acting → burnout β=0.592, deep acting → burnout β=−0.087 (opposite direction). The strongest integrity case comes from inside Hochschild's own framing, not against it.
- `apprenticeship/sales-training-traditions/2026-05-22-sales-methodologies-and-the-senior-practitioner.md` — Verbeke et al. 2011 meta-analysis: adaptive selling β=.27, selling-related knowledge β=.28 — methodology brand does NOT appear as a top-tier predictor. Rapp et al. 2014 peer-reviewed critique of Challenger ("almost unattainable level of domain expertise"). Survivors: MEDDIC qualification checklist, Sandler up-front contract, SPIN Implication/Need-Payoff.
- `research-progress.md` — updated incrementally by each agent. All 21 rows ✅ Phase 1; all 5 domain rows ✅ Phase 1 complete.

## Decisions made

- **Two background agents at a time**: user-specified cadence to isolate context. As one agent completed, I dispatched the next, picking different domains/lenses to avoid file collisions on the shared `research-progress.md`. Held this discipline for all 21 dispatches.
- **One comprehensive document per lens for Phase 1**: each lens has 5 guiding questions; rather than fragmenting into multiple docs, each agent produced a single document covering all five. Drill-down can happen in a later pass.
- **Topic strings shaped to each lens README's guiding-question scope**: not generic "research X," but specific framings that signal what the lens is actually after (e.g., "the discipline of elicitation: institutional sources, named techniques, evidence base, ethics, and the interrogation boundary").
- **Cross-document referencing**: each agent prompt directed the agent to skim already-written documents in its domain to avoid duplicating ground (esp. Polanyi in BA → Ethnographer; legal framework in Recording Law → Notebook; Karpathy in LLM Wiki → Corpus Curation).
- **Explicit "do not git commit" in every agent prompt**: kept human review in the loop. No commits made by agents; working tree is clean per progress-file updates but no commits authored.
- **Concurrent-write warnings** added to the final two parallel prompts (Sales Training + Look-Up Stigma; Conversation Surface earlier paired) to handle simultaneous edits to `research-progress.md`. Both pairs merged without conflict.
- **Retry on socket failure**: Notebook Tradition agent died after 71 tool calls with `socket connection was closed unexpectedly` before saving its document. Redispatched with an explicit hint to save incrementally. Retry completed successfully; original work was lost but the retry produced a strong document.

## Tried and abandoned

- **Initial Tradecraft / OSINT prompt asserted DCID 2/12 was Reagan-era**: agent correctly pushed back — DCID 2/12's effective date is 1 March 1994 (Clinton administration). Flagged in document.
- **Initial Corpus Curation prompt hinted at a Cal Newport critique of Forte specifically**: agent correctly noted no such direct critique exists; closest Newport articulation cited honestly as adjacent. Don't propagate this misattribution.
- **Implicit assumption that "LLM Wiki" was Karpathy's coined phrase for the originating tweet**: agent showed the originating 2 April 2026 X post is titled "LLM Knowledge Bases"; "LLM Wiki" entered as the gist label two days later. Lens README treats them as equivalent — correction surfaced in document but not yet propagated back to the lens README.
- **Implicit assumption that PARSE is literally a "reason freely then structure" paper**: agent showed PARSE's mechanism is schema optimization + reflection validation; the "reason freely first" framing is a faithful interpretation but not what the paper says it does. Sextant PROGRAM.md's gloss compresses a wide distribution (SWDE +68.6pp vs SGD +1.9pp).

## Verification status

- ✅ All 21 research documents present at expected paths (verified via `find . -name "2026-05-22-*.md"`).
- ✅ `research-progress.md` updated by each agent; all five domain rows show ✅ Phase 1 complete.
- ⚠️ No git commit has been made for the 21 documents + progress file. Working tree is dirty; review-then-commit is the next session's call.
- ⚠️ No consistency check has been run (Phase 2). Several cross-document tensions are known to exist and should be surfaced systematically.
- ⚠️ No three-layer review (Phase 3) — gap analysis, source review, fact verification — has been run on any document.
- ⚠️ No synthesis has been produced (Phase 4).
- ⚠️ A handful of primary sources were paywalled / 403 / binary-blocked and cited via secondary verification (flagged inline in each document). The most consequential gaps: full text of Heuer 1999 Ch. 8 (CIA PDF 403), Cain *Quiet* primary text, Sandler/Rackham/Dixon-Adamson primary books, Hochschild *Managed Heart* full text, Stanislavski full text, FM 2-22.3 PDF.

## Open tasks (TaskList snapshot)

_(All 21 research tasks completed; TaskList is empty.)_

## Open questions / blockers

- **Phase 2 cadence**: per CLAUDE.md the next phase is per-domain `/consistency-check {domain}` followed by `/consistency-check all`. User has not yet decided whether to fire those next or pause for review. I offered to dispatch consistency checks; user chose to hand off to a fresh session instead.
- **Commit posture**: 21 new files + modified `research-progress.md` are uncommitted. Whether to commit per-domain or as one batch is a user call.
- **Cross-document tensions to surface in Phase 2**:
  1. Attention-vs-warmth thesis — Nunan (HUMINT) + Magill (MI) converge. Reinforced in elicitation, ethnographer, clinician, learned-extraversion, energy-management. Strong cross-domain claim.
  2. "Widespread adoption, weak controlled evidence" pattern — Wilcox & Mandel on ACH + Verbeke et al. on sales methodology brands + Mueller-Oppenheimer replication failure + ego-depletion replication failure. Multiple practitioner-discourse pillars are weaker than the discourse.
  3. Affordance pulls toward invisibility (Conversation Surface) but ethics pulls toward visibility (Look-Up Stigma). Honest synthesis: disclosed visible retrieval is the only stable equilibrium.
  4. Karpathy "LLM Wiki" naming correction needs to propagate to the lens README and possibly the parent project README.
  5. PARSE mechanism — Sextant PROGRAM.md's "reason freely first" gloss is faithful interpretation but not literally what the paper does. The Two-Phase Bridge document treats this honestly; downstream synthesis should not over-claim.
