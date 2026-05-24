# The Recorder's Posture: The Two-Phase Bridge: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed (Phase 3.5 corrections applied to research document before synthesis)

---

## Key Findings

### 1. What does the PARSE research actually demonstrate about reason-freely-then-structure?

PARSE (Shrimal, Jain, Chowdhury, Yenigalla — arXiv:2510.08623, EMNLP 2025 Industry Track) demonstrates that separating *schema design* from *reasoning-during-extraction* produces large accuracy gains on web-extraction benchmarks — but its mechanism is more precisely described as schema optimization plus reflection-based validation than as a clean "reason freely, then structure" two-phase split.

The headline numbers span a wide range: on SWDE (structured web data), where a constrained-decoding baseline collapses to ~25%, PARSE's SCOPE component recovers nearly the full performance budget — gains of +66 to +69 percentage points across three Claude models. On SGD (schema-grounded dialogue), where the baseline is already 90%+, PARSE adds only 2–3 percentage points. The paper's own headline ("up to 64.7% improvement," "10% average improvement") and PROGRAM.md's restatement ("outperforms direct structured output by 10–15%") are both faithful to the abstract but compress a distribution that ranges from +2.5 pp to +68.6 pp depending on dataset and model.

The more direct evidence for the "reason freely first" claim comes from a companion paper: Tam et al., "Let Me Speak Freely?" (arXiv:2408.02442, EMNLP 2024 Industry Track), which independently demonstrates that JSON-mode constraints imposed *during* reasoning degrade performance by 25–63 percentage points on reasoning tasks (GSM8K math, Last Letter Concatenation), with near-zero degradation on classification tasks. Secondary practitioner write-ups that summarize the Tam et al. finding as "10–15% degradation" substantially understate the worst-case figures.

**Critical qualification for use:** PARSE's authors are all Amazon researchers (RBS Tech Sciences, Amazon), publishing on an architecture Amazon deploys in its own production systems. This is vendor-affiliated industry-track research, not foundational ML research. The results are real, but the audience should recognize the institutional context.

**What the paper does not say:** PARSE never describes its mechanism as "reason freely, then structure." The framing is a faithful interpretation of *why* constrained decoding collapses on SWDE — it forces schema-conforming JSON output simultaneously with extraction reasoning — but the paper's own framing is *schema design as an LLM-runtime variable* and *post-generation validation via reflection*. These are related but distinct from a temporal two-phase separation.

*Source: `2026-05-22-two-phase-extraction-and-intake.md`, Finding 1; fact-review confirms all numeric claims; source-review confirmed vendor-affiliation flag required.*

---

### 2. How does MetaGPT's typed-artifact handoff research apply to human-to-funnel intake?

MetaGPT (Hong et al. — arXiv:2308.00352, ICLR 2024 oral) demonstrates that replacing dialogue-based coordination between LLM agents with typed-document handoffs raises executability scores on a collaborative software-engineering benchmark from 2.25 (ChatDev, dialogue-based) to 3.75 (MetaGPT, document-mediated), on a 1–4 scale. Running time drops (762s → 541s) and human revision cost drops (2.5 → 0.83).

The architectural commitment: agents in MetaGPT communicate through typed documents (PRDs, system design specs, task lists, code, test suites), not through chat logs. Each role consumes a typed artifact from the prior role rather than a transcript of what was said. This is structurally identical to a CI pipeline where each stage has an explicit typed input and output contract.

**Where MetaGPT is distinct from "reason freely, then structure":** MetaGPT's typed-artifact handoff is *not* itself an instance of reason-freely-then-structure within a single agent. Each agent still reasons internally before emitting its typed artifact. The architectural commitment is at the *boundary between agents*, not within any individual agent's reasoning process. PROGRAM.md's "Converged Research Finding #9" captures this precisely: "Typed artifacts at handoff boundaries are load-bearing." These are two related but distinct principles that Sextant's Discovery pipeline uses at different scales.

**Application to consulting intake:** The MetaGPT finding translates directly to the human-to-agent handoff in consulting work. The question is not whether to use a structured artifact at the handoff boundary — the evidence strongly favors doing so — but what the artifact looks like and who produces it. Sextant's `TaskEnvelope` v0.5.0 with `schema_version` and `rationale` fields is MetaGPT's architectural commitment implemented in production.

*Source: `2026-05-22-two-phase-extraction-and-intake.md`, Finding 2; fact-review confirmed all numeric claims from MetaGPT verified.*

---

### 3. What does Sextant's two-phase extraction architecture actually do?

Sextant's Discovery pipeline implements the two-phase principle at multiple scales, documented in `/home/ubuntu/sextant/docs/superpowers/PROGRAM.md`.

The pipeline has six stages. Stages 1–4 are structured human-facilitated sessions: domain loading, JTBD-framed stakeholder alignment, story-mapping exploration, and Example Mapping per story. Stage 5 is the post-session processing boundary — the two-phase extraction step. Stage 6 is plan formation.

Stage 5 decomposes into six sub-nodes that form an explicit two-phase structure:

- **Phase A (free reasoning):** `corpus_assembler` gathers the raw session transcript; `extraction_structure` performs initial extraction without schema-during-reasoning constraint; `extraction_consolidation` consolidates extracted pieces.
- **Phase B (structuring + validation):** `nfr_specialist` makes a separate LLM pass for non-functional requirements (catching the ~1/3 of NFRs missed in live sessions and the 11.3% misclassification rate); `ambiguity_scan` detects unresolved questions in a three-state model (resolved / deferred-blocked / assumption-record); `human_review_gate` is a mandatory HITL `interrupt()` — execution pauses for human signoff before Stage 6 runs.

**The HITL gate as the load-bearing step:** The structuring step in Sextant is not LLM-only. The `human_review_gate` interrupt is required before the artifact earns its `live_plus_review` provenance and is fit to feed downstream agents. This is where the "reason freely first" principle and the "typed artifacts at handoff boundaries" principle join: the typed artifact (`ClientEngagementResult`) is only produced after human validation.

**The typed-artifact mechanism between roles:** Across the full pipeline, Pydantic models in `agents/src/sextant_agents/artifacts/` are the source of truth; Rust serde mirrors live in `crates/sextant-execution/src/models/`; cross-language JSON fixtures enforce the contract via round-trip tests. Every cross-role artifact carries `schema_version`, `rationale`, `ambiguity_records`, and `nfr_status`. This is MetaGPT's typed-handoff commitment implemented at the inter-process boundary between the Python agents service, the Rust execution crate, and the web UI.

**The scale-invariance claim:** PROGRAM.md states the two-phase principle is "scale-invariant: applies within sessions, within LLM calls, and across the pipeline." This is Sextant's architectural commitment, and it is internally consistent. But it is a design claim, not a single experimental finding — the evidence base for the claim exists at multiple scales (Tam et al. / PARSE for within-LLM-call; MetaGPT for between-agent handoff; human craft literature for within-practitioner) but no single paper demonstrates generality across all scales simultaneously.

*Source: `2026-05-22-two-phase-extraction-and-intake.md`, Finding 3; all PROGRAM.md quotes verified directly.*

---

### 4. How do human practitioners implicitly use the two-phase principle?

The principle is older than the LLM literature by decades and shows up under different names in every domain where complex information must be converted from a live encounter into a typed artifact that others commit to:

**Writing craft** — The most explicitly theorized instantiation. Anne Lamott's "down draft / up draft / dental draft" sequence in *Bird by Bird* (1994) names the principle: generation first, structure and polish after. William Zinsser's separation of drafting from rewriting in *On Writing Well* makes the same architectural move — first drafts are for finding thoughts, subsequent drafts are for making those thoughts land. Forcing quality during generation degrades the generation. This is structurally identical to the Tam et al. finding: constraining output format during reasoning degrades reasoning.

**Journalism** — Roy Peter Clark's Poynter protocol is explicit: "as soon as you can after the interview, look at your notes. Fill them out from memory. Type them out." The in-the-moment scribble is the free-reasoning phase; the immediate typed-up notes are the structuring phase. The gap between the two is temporal and deliberate.

**Medicine** — Post-visit SOAP charting. Doctors do not type SOAP notes during patient encounters for the same reason PARSE does not constrain JSON during reasoning: format imposes cognitive cost that degrades the primary task. CMS documentation regime accepts post-visit charting; the SOAP note is the structuring phase.

**Psychotherapy** — APA Record Keeping Guidelines require documentation "as soon as is practicable after a service is rendered." Practitioner guidance specifies 24–48 hours as the target window (Behave Health 2026; Quenza). Memory decay is rapid; the structuring step must happen soon, but it happens *after* the conversation, not during it.

**Software engineering** — Design docs, RFCs, Architecture Decision Records, and Discovery/spec workflows are all typed-handoff traditions. The brainstorm / whiteboard / Slack discussion is the free-reasoning phase; the document that other people commit code against is the structuring phase. MetaGPT formalizes what software engineering has practiced for decades.

**Where the principle is *most clearly named*:** Writing instruction. Lamott and Zinsser name it and teach it as craft. Medicine and law have the discipline but discuss it as documentation regime, not generative craft principle. Software engineering has it as cultural norm but rarely teaches it as a separate skill.

*Source: `2026-05-22-two-phase-extraction-and-intake.md`, Finding 4; all human-craft citations verified or tagged with appropriate confidence levels.*

---

### 5. What does a deliberate two-phase intake protocol look like for human consulting work?

The research document's protocol synthesizes across all five bodies of literature into a five-step sequence. This synthesis carries it forward with the revisions the review process requires and the tensions the reviews surfaced.

**Step 1 — Semi-structured elicitation (Phase A).** The conversation runs as elicitation governed by Sawatsky open-neutral-lean question discipline, BA contextual inquiry, and motivational-interviewing reflective listening — but *not* as a blank free conversation. The gap review's most consequential finding is that the original protocol specifying "unstructured elicitation" in Phase A conflicts with the document's own Counter-Evidence #1 (Schmidt-Hunter / Sackett on structured-interview validity) and with the requirements-elicitation literature showing that semi-structured sessions identify more functional requirements than unstructured ones. The correct specification is: *prepared topic areas, JTBD-anchored inquiry, Sawatsky discipline within that structure* — not an open conversation. No structured artifact is produced during the conversation; the working-memory budget goes entirely to the conversation, not to formatting.

**Step 2 — Capture.** Light contemporaneous notebook scribbles (per the Notebook Tradition document), optional recording where lawful and consented under the Recording Law document's all-party-consent map, and transcription where supported. Capture is raw material, not the artifact. Note: by 2026, AI meeting copilots (Otter.ai, Fireflies, Jamie) offer real-time structured extraction — action items, structured summaries, speaker-attributed notes — during or immediately after the session. This creates a third architectural option the protocol should acknowledge: a hybrid where AI handles structured extraction in real time while the human conducts semi-structured conversation, collapsing Steps 2 and 3 into AI-mediated distillation. Cross-reference: Knowledge Front / Conversation Surface lens.

**Step 3 — Distillation (Phase B, part 1).** Immediately after the session — within the journalist's "type them out" window, the doctor's same-day SOAP window, or the therapist's 24–48-hour window — a distillation pass. The deliverable is a typed extraction of: stakeholders, jobs-to-be-done, story-shaped requirements, NFRs, and explicit `ambiguity_records` with three-state classification (resolved with rationale / deferred-blocked awaiting a named human decision / assumption-record). This is the equivalent of Sextant's Stage 5 `corpus_assembler` + `extraction_structure` + `extraction_consolidation` sequence. The generation effect (Slamecka & Graf 1978) compounds here: recalling and re-encoding the session strengthens retention and surfaces gaps that were invisible in the moment.

**Step 4 — Structuring (Phase B, part 2).** The distilled artifact is converted into the formal contract that downstream work executes against: the proposal, the engagement scope of work, or — for agent-augmented work — a `ClientEngagementSpec` with typed `SpecArtifact` and `TaskEnvelope`-per-task.

**Step 5 — Validation (the human-in-the-loop step).** The structured artifact is validated by at least one of: (a) the client themselves in a follow-up review that surfaces what the first session missed, (b) a peer review, or (c) a structural-validator gate in the agent-augmented case. The client-side review is the load-bearing one. The Ferrari et al. 2018 REFSQ paper — cited in PROGRAM.md as establishing that "only 32% of detectable ambiguities surface during live sessions" — is the empirical anchor for mandatory post-session review. However: the primary paper was not directly accessed in this research, and an independent description of the same study reports 26%, not 32%. The figure is tagged `[unverified]` until primary-source access resolves the discrepancy. The directional claim — that a substantial fraction of detectable ambiguities do not surface during live sessions — is consistent with the RE literature's general findings on elicitation, even if the precise percentage is unresolved.

**HITL gate reliability caveat:** The validation step is not automatically effective. The gap review correctly notes that the HITL gate is presented as unambiguously positive without discussion of reviewer reliability. Human-LLM inter-rater agreement in expert domains runs 60–70%; an uncalibrated human reviewer does not automatically improve on LLM-structured output. The value of the HITL step depends on reviewer preparation, familiarity with the domain, and calibration to the artifact format — not on the mere presence of a human in the loop.

*Source: `2026-05-22-two-phase-extraction-and-intake.md`, Finding 5; gap review identified Step 1 specification as most consequential logical gap.*

---

## Cross-Cutting Patterns

### Pattern 1: The Principle Appears at Three Independent Scales With Three Different Mechanisms

The "reason freely, then structure" principle recurs across:
- Within-LLM-call: PARSE / Tam et al. — mechanism is attention and decoding constraint on reasoning capacity
- Between-agent-handoff: MetaGPT — mechanism is coordination cost of dialogue vs. typed contract
- Within-practitioner-across-time: Lamott, Zinsser, Clark, SOAP, therapy notes — mechanism is cognitive load and working-memory capacity during an encounter

Each scale has independent empirical support. The mechanisms are related (all involve some version of "separating generation from formatting reduces total cost") but are not identical. The scale-invariance claim in PROGRAM.md's Converged Research Finding #7 is a useful design heuristic, but it is a synthesis claim that rests on three different bodies of evidence with three different mechanisms — not a single experimental demonstration of generality.

- **Evidence:** Research document Finding 1 (PARSE/Tam), Finding 2 (MetaGPT), Finding 4 (human craft), Finding 3 (Sextant)
- **Confidence:** High that the principle operates at each scale; Medium that it is scale-invariant in the strong sense PROGRAM.md implies
- **Counter-evidence:** Cognitive-load theory suggests capacity, not ordering, is the binding variable; if capacity is unbounded (larger context windows, better schema optimization via ARCHITECT), the two-phase split may not be needed

### Pattern 2: Sextant's Stages 1–4 Are Structured, Not Free

A pattern that the reviews made visible: PROGRAM.md's "two-phase architecture" and the "reason freely first" framing can suggest that Phase A (the conversation) should be open and unstructured. But Sextant's own architecture contradicts this for the human-facilitated stages. Stages 2–4 are *structured human-facilitated* sessions — JTBD framing, story mapping, Example Mapping. The "reason freely" step is Stage 5's *post-session LLM processing*, not the human conversation. The IO-psychology counter-evidence (Schmidt-Hunter / Sackett) is therefore not a refutation of Sextant's architecture — it is a sharpening of where the two-phase principle applies. The two-phase split is at the conversation/extraction boundary, not at the question/answer boundary within the conversation.

- **Evidence:** Research document Finding 3 (Sextant Stage 5 as the "free" phase, Stages 2–4 as structured); Counter-Evidence #1 (Schmidt-Hunter on structured-interview validity)
- **Confidence:** High — this pattern is directly visible in the PROGRAM.md architecture
- **Counter-evidence:** None; this is a clarification of scope, not a contested finding

### Pattern 3: Typed-Artifact Handoffs Are Load-Bearing at Every Scale They Have Been Tested

Wherever the research found a direct comparison between dialogue/transcript handoffs and typed-document handoffs, the typed-document handoff outperformed: MetaGPT 3.75 vs. ChatDev 2.25; Sextant's `TaskEnvelope` with cross-language round-trip validation vs. LLM-to-LLM raw transcript; consulting proposals and SOWs vs. verbal scope agreements. The pattern holds across artificial benchmarks (SoftwareDev), production systems (Sextant Discovery), and decades of professional-services practice (audit working papers, legal case chronologies, medical records, requirements documents).

- **Evidence:** Research document Finding 2 (MetaGPT), Finding 3 (Sextant typed artifacts), Finding 4 (professional-services traditions)
- **Confidence:** High — consistent across multiple domains and mechanisms
- **Counter-evidence:** End-to-end models that produce structured output without a two-phase split may be catching up; the pipeline-brittleness literature documents compounding errors across stages as the cost of the typed-handoff approach

---

## Contested Findings

### Finding: The "32% of Ambiguities Surface During Live Sessions" Claim

- **The evidence says:** PROGRAM.md cites Ferrari et al. 2018 (REFSQ, Springer doi:10.1007/978-3-319-77243-1_7) as the source of the "only 32% of detectable ambiguities surface during live sessions" statistic, which is the load-bearing empirical anchor for mandatory post-session review (PROGRAM.md Discovery Locked Decision; research document Finding 3 and Finding 5 Step 5).
- **The counter-evidence says:** The primary paper was not directly accessed in this research. An independent description of the same Ferrari et al. 2018 REFSQ study reports "only in 26% of cases were ambiguities explicitly revealed by the analyst" — a figure of 26%, not 32%. The discrepancy may reflect different constructs measured in the paper (e.g., different ambiguity types, different measurement points), but cannot be resolved without the primary.
- **Review findings:** All three reviews (fact, source, gap) independently flagged this as a major issue. The fact review required retagging from `[verified — PROGRAM.md text]` to `[unverified]`. The gap review identified it as Critical priority #1. The source review identified it as the most significant citation-chain concern in the document.
- **Assessment:** The directional claim — that a substantial fraction of detectable ambiguities do not surface during live sessions — is directionally supported by the requirements-elicitation literature and by the clinical and journalistic documentation disciplines. The specific figure (32% or 26%) is unresolved at the primary-source level. Post-session review is warranted regardless; the figure's exact value does not alter the protocol's design. But the figure should not be used as a precision empirical anchor until the primary paper is accessed and the figure confirmed.

### Finding: The Scale-Invariance of the Two-Phase Principle

- **The evidence says:** PROGRAM.md Converged Research Finding #7 states the principle is "scale-invariant: applies within sessions, within LLM calls, and across the pipeline." The research document synthesizes evidence at three scales. Counter-Evidence #5 in the research document correctly identifies this as a synthesis claim without single-paper support.
- **The counter-evidence says:** The evidence at each scale has a different mechanism (attention/decoding constraint; coordination cost; cognitive load). A claim that these constitute a single scale-invariant principle is a design heuristic — one that may be useful and correct — but it goes beyond what any individual paper demonstrates. Cognitive-load theory specifically argues that capacity, not ordering, is the binding variable: if the formatting cost can be reduced to near-zero (via schema optimization, schema-aware decoding, or larger context windows), the two-phase split may not be needed.
- **Review findings:** Gap review Gap 2 correctly notes the scale-invariance claim lacks a falsification criterion. The document's own Counter-Evidence #5 correctly limits the claim.
- **Assessment:** The scale-invariance claim is a useful architectural commitment and a plausible synthesis of the evidence — but it should be presented as a research-design heuristic with compelling evidence at multiple scales, not as a settled experimental finding. For this project's audience, the appropriate framing is: "the principle has been independently validated at three scales; the claim that it applies at every scale simultaneously is extrapolation from those three."

### Finding: The Logical Tension Between "Free Conversation" in Phase A and Structured-Interview Validity

- **The evidence says:** The original research document's Finding 5 Step 1 specifies "free conversation" as "unstructured elicitation." The document's own Counter-Evidence #1 establishes that structured interviews substantially outperform unstructured ones for calibrated prediction (Schmidt-Hunter ρ = .51 vs. .38; Sackett 2022 ρ = .42). The gap review identifies this as a Critical logical gap.
- **The counter-evidence says:** Consulting intake is not a pure exploratory conversation — it is a hybrid where the consultant is doing calibrated assessment simultaneously with elicitation.
- **Review findings:** Gap review Critical priority #2; the Implications section of the research document attempts to resolve this by pointing to Sextant's structured Stages 2–4, but this resolution applies to the LLM pipeline, not to the Step 1 human protocol as originally described.
- **Assessment:** Resolved in this synthesis by revising Step 1 to specify "semi-structured elicitation" (prepared topic areas, JTBD-anchored inquiry) rather than "free conversation." The two-phase principle applies to the *output* formatting constraint, not to the structure of the conversation itself. The conversation benefits from structure; the post-conversation extraction benefits from freedom from schema constraints during the reasoning step.

---

## Actionable Takeaways

These are addressed to the senior software engineer transitioning toward agent-managed consulting work.

**1. "Reason freely, then structure" is a precise claim, not a slogan.**
The principle applies where the evidence supports it: inside LLM extraction calls, the gain from separating reasoning from schema-constrained output formatting is large (25–63 pp on reasoning tasks per Tam et al.; 67–69 pp on SWDE per PARSE). The gain from typed-artifact handoffs at agent boundaries is documented and substantial (MetaGPT's 1.5-point executability gap). These are specific, measurable claims in specific contexts. The broader slogan — "always separate exploration from structuring" — is a useful heuristic but not a single experimental finding.

**2. Do not confuse "free conversation" with "unstructured conversation."**
The "free" in "reason freely, then structure" refers to freedom from *output-format constraints during reasoning*, not freedom from *question structure during the conversation*. The IO-psychology literature is clear: structured questioning produces better data than unstructured questioning for calibrated-prediction tasks. Consulting intake is a calibrated-prediction task (scope, fit, feasibility) as well as an elicitation task. Use Sawatsky discipline, JTBD framing, and prepared topic areas in Phase A. Reserve the freedom for Phase B's extraction step.

**3. The post-session distillation window is real and time-bounded.**
Journalism, medicine, psychotherapy, and the LLM literature all point to the same constraint: the structuring step must happen soon after the conversation, not days later. The journalist types up notes immediately after the interview. The doctor charts after the visit. The therapist completes the progress note within 24–48 hours. For consulting intake, the distillation step — the typed extraction of stakeholders, jobs-to-be-done, requirements, NFRs, and ambiguity records — should happen the same day or within 24 hours. Memory decay is the binding constraint; the generation effect is the compounding benefit.

**4. Every agent-to-agent boundary should carry a typed contract, not a chat log.**
MetaGPT demonstrates this on artificial benchmarks; Sextant's production Discovery pipeline demonstrates it in practice. For the engineer shifting from writing code to managing coding agents: every handoff in your workflow — from your notes to your distillation step, from your distillation to your scope-of-work artifact, from your scope-of-work to the agent's `TaskEnvelope` — should carry an explicit typed contract with version, rationale, and validation status. Chat logs are not handoffs; they are raw material.

**5. The human-review gate is not optional, and its quality depends on reviewer preparation.**
Sextant's `human_review_gate` interrupt is architecturally mandatory — no `ClientEngagementResult` is produced without it. For human consulting practice, the equivalent is a client-facing review meeting after the distillation step. This is where ambiguities that did not surface during the live session become visible. But the review is only as good as the reviewer's preparation: an unprepared client review meeting, or a perfunctory self-review, does not substitute for calibrated validation. Build the review into the engagement schedule, not as a courtesy but as a workflow gate.

**6. If your stack supports AI real-time capture, acknowledge the architectural change.**
By 2026, AI meeting copilots can collapse the Step 2 (capture) and Step 3 (distillation) distinction by providing structured summaries, action items, and speaker-attributed notes immediately after or during the session. If you use these tools, your protocol shifts: Step 2–3 becomes validation and correction of the AI-generated draft rather than free-form distillation from raw notes. This is a better workflow in some respects (the AI catches things you missed); it has its own failure modes (AI hallucination in structured output, missed nuance in speaker attribution). Cross-reference: Knowledge Front / Conversation Surface lens for the detailed tradeoff analysis.

---

## Evidence Quality Assessment

**Strongest evidence areas:**

- *Tam et al. (arXiv:2408.02442, EMNLP 2024)* — The most direct experimental evidence for the "reason freely first" claim. Peer-reviewed, National Taiwan University, primary paper accessed directly, numeric claims verified. The finding (25–63 pp degradation on reasoning tasks under JSON-mode constraints) is the load-bearing empirical support for the within-LLM-call level of the principle.
- *MetaGPT (arXiv:2308.00352, ICLR 2024 oral)* — Peer-reviewed, ICLR oral (top 1.2%), multi-institution. Numeric claims (3.75 vs. 2.25 executability, 541s vs. 762s, 0.83 vs. 2.5 revision cost) verified from HTML rendering. The typed-artifact-handoff finding is among the strongest in the document.
- *Schmidt & Hunter 1998 / Sackett et al. 2022* — The IO-psychology counter-evidence is the most thoroughly verified claim set in the document. Primary figures (ρ = .51 / .38; ρ = .42) confirmed from multiple independent sources. The direction of effect (structured > unstructured) is not contested.
- *Sextant PROGRAM.md* — Primary internal design document. All quotes verified directly. The architecture it describes is the applied instantiation of the research literature; cross-language round-trip tests and the `human_review_gate` HITL contract are documented implementation details.

**Weakest evidence areas:**

- *PARSE (arXiv:2510.08623)* — Results are real and substantial on SWDE, but the paper is vendor-affiliated (Amazon), industry-track (not archival research), and the domain (structured web data extraction) transfers to consulting intake only by analogy. The "reason freely" framing is an interpretation of the mechanism, not the paper's own framing.
- *Ferrari et al. 2018 "32% of ambiguities" statistic* — Not directly accessed. Figure contested (32% vs. 26%). Tagged `[unverified]`. The load-bearing empirical anchor for mandatory post-session review is unresolved at the primary-source level.
- *Human-craft sources (Lamott, Zinsser, therapy-note timelines)* — Conceptually important, but the Lamott PDF is image-compressed and not machine-readable (quote confirmed from secondary sources but not from the cited PDF text); Zinsser is cited from secondary summaries only; the 24–48-hour therapy-note window comes from vendor sources (Behave Health, Quenza), not from APA's own specification.
- *Pipeline-brittleness counter-evidence* — The arXiv:2510.20345 LLM KG survey quote was not found in the HTML rendering; the Philadelphia Fed WP25-28 returns HTTP 403. The pipeline-brittleness concern is real and consistent with the broader literature, but the specific sources cited for it are of limited verifiability.

**What we don't know:**

- The precise Ferrari et al. 2018 finding on ambiguity detection rates during live sessions — the primary source must be accessed to resolve the 32% vs. 26% discrepancy.
- Whether the Wingate et al. 2025 IO-psychology update (ρ = .28–.30 for construct-specific structured-interview validity, lower than Schmidt-Hunter / Sackett) changes the counter-evidence picture in a material way.
- How AI-assisted real-time structured capture tools (meeting copilots with live extraction) change the protocol's Step 2–3 architecture — this is the most consequential open question for the protocol's near-term relevance.
- Whether PARSE's ARCHITECT-style schema optimization (schema designed for LLM runtime, not for human readers) would, at sufficient maturity, eliminate the need for a two-phase split within LLM calls — this is the constrained-decoding community's alternative claim.

---

## Sources of Uncertainty

**The Ferrari statistic is unresolved.** The "32% of detectable ambiguities surface during live sessions" claim — the primary empirical anchor for mandatory post-session review in Step 5 — is inherited from PROGRAM.md and not independently confirmed. An independent description of the same study reports 26%. Until the primary paper is accessed (Springer doi:10.1007/978-3-319-77243-1_7), this figure should be treated as `[unverified]` and the post-session review step should be justified on directional grounds from the broader RE and clinical documentation literature rather than on this specific number.

**The logical tension in Phase A is addressed but not experimentally resolved.** The revised Step 1 specifies "semi-structured elicitation" rather than "free conversation," consistent with the IO-psychology and RE literature. But the exact degree of structure in Phase A — how many prepared topic areas, how tightly the JTBD framework is applied — is a design choice that the research literature does not resolve to a single prescription. Different contexts (first client meeting vs. deep-dive scope session; transactional vs. strategic engagement) likely require different calibrations.

**The scale-invariance claim rests on a synthesis across three different mechanisms.** The convergence of Tam et al. (attention/decoding), MetaGPT (coordination cost), and human-craft literature (cognitive load) is striking and the design commitment in PROGRAM.md is well-grounded. But each scale's evidence is independent, and the claim that they constitute a single invariant principle is extrapolation. The claim would be strengthened by a controlled study that compared two-phase vs. single-phase protocols at the human-practitioner level — no such study appears in this lens's research base.

**PARSE's vendor affiliation limits its evidentiary weight.** The PARSE paper validates an architecture that Amazon deploys in its own production systems. The results are real, but an Amazon team publishing a paper that shows their own architectural approach outperforms a constrained-decoding baseline is a specific evidentiary context. Tam et al. (National Taiwan University, no apparent institutional lean) provides more independent evidence for the mechanism PARSE exploits.

**The constrained-decoding alternative has not been directly tested against the two-phase approach in the consulting-intake domain.** PARSE's ARCHITECT (which optimizes schemas for LLM runtime) is itself a form of making structure cheaper during generation — which, per the cognitive-load analysis, may reduce the need for a two-phase split. The endpoint of better schema optimization and schema-aware decoding may converge with the endpoint of two-phase extraction; the research evidence does not definitively settle which path gets there faster or more reliably.
