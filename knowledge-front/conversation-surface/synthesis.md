# The Knowledge Front: The Conversation Surface: Synthesis

**Date:** 2026-05-23
**Documents synthesized:** 1 (2026-05-22-meeting-copilots-and-conversation-surfaces.md, Phase 3.5-corrected)
**Review status:** Gap-reviewed, source-reviewed, fact-reviewed; Phase 3.5 corrections applied; Revision Notes appended to primary document

---

## Key Findings

### GQ1 — What do 2026 meeting copilots actually do during a live call, beyond transcription?

The honest answer is narrower than the market claims. Among the general-purpose meeting copilots surveyed — Granola, Otter, Fireflies, Read.ai, Microsoft 365 Copilot, Zoom AI Companion, Google Meet Gemini — the *documented* live-call layer beyond streaming transcription consists of:

- **AI Chat against the in-progress transcript** (Otter, Microsoft 365 Copilot, Fireflies) — question-and-answer against what has been said so far in the current call, not against prior meetings or external corpora
- **Follow-up task recommendation** (Microsoft 365 Copilot for Teams) — verified verbatim from Microsoft Learn admin documentation
- **Meeting-dynamics observation** (Read.ai) — real-time sentiment, engagement, and talk-time tracking; the Read.ai layer does not retrieve from or surface into a knowledge corpus; it observes participant behavior
- **No cross-meeting retrieval** during the call — documented as a post-call feature for all general-purpose copilots surveyed

Granola represents a deliberate architectural deviation: it does not join calls as a bot at all, passing audio to a transcription provider for streaming transcription while offering no live-layer intelligence. Its AI features (Granola Chat, Briefs, Recipes) activate before or after the call. This "no bot in the room" architecture has measurable implications for participant behavior (discussed under GQ5).

The category's live-AI surface is significantly narrower than the marketing suggests. The post-call surface — summary generation, Q&A over transcripts, action-item extraction — is substantially larger and more capable than what ships live. This gap between marketed "real-time" features and operational "real-time" features is the category's most important product-truth for a practitioner.

The sales-engineering category — Outreach Kaia, Clari Copilot — does ship genuine real-time content injection: live battlecards triggered by conversation content (competitor mentioned → competitive card surfaces; pricing topic detected → pricing guidance appears). Cluely ships the most aggressive version: a real-time, on-screen overlay that generates suggested verbal responses and follow-up questions during the call, with a claimed 300ms transcription latency (vendor marketing, not independently benchmarked). Cluely is the category originator for live response suggestion as a primary feature; as of May 2026, a cohort of direct competitors — Final Round AI, Control, Dupple, and others — occupies the same market position.

**Evidence quality:** High for the general-purpose copilot characterizations (verified against vendor documentation; Microsoft 365 Copilot verbatim from Microsoft Learn). Moderate for sales-engineering specifics (vendor content, but Outreach Kaia and Clari Copilot quotes verified verbatim). Low-to-moderate for the Cluely category: 300ms claim is vendor marketing only; data breach corroborated via secondary sources (GeekBye) after the primary Medium post went HTTP-410; privacy-policy compliance posture is [unverified].

**Critical gap not addressed in the research document:** The analysis is written entirely from the *user's* perspective (the consultant operating the tool). The counterparty's experience — how the client experiences being in a bot-attended meeting, and how that experience affects the quality of information they share — is absent. The gap review identifies this as the most consequential missing perspective for the project's intake-quality thesis. Schlund and Zitek (2024) provide the empirical anchor; the intake-quality implication is not drawn in the document.

### GQ2 — What sales-engineering tooling ships for live conversation, and what is documented vs. marketed?

The sales-engineering category divides cleanly on one axis: tools that provide real-time during-call coaching versus tools that are post-call analysis platforms. The documented-vs.-marketed gap is the most important finding for a practitioner trying to select tooling.

**Real-time during-call coaching (documented):**
- Outreach Kaia: Live Cards triggered by conversation content; "increases the probability of scheduling a follow-up meeting by up to 36%" (vendor-self-reported, unspecified methodology — treat as marketing, not evidence)
- Clari Copilot: Live battlecards; "doesn't wait until after the call to give you answers" (marketing copy verified verbatim)
- Cluely: Full verbal response suggestions and follow-up question prompts

**Post-call analysis (explicitly documented as post-call):**
- Gong: Revenue intelligence, deal forecasting, post-call coaching scoring — the Gong coaching documentation describes only post-call features; Gong's own help center confirms the absence of in-call real-time coaching; multiple practitioner sources (Revenue.io, Lindy.ai) converge on the same characterization
- Chorus by ZoomInfo: Real-time metadata enrichment on call join (contact and company data from the ZoomInfo database) but post-call coaching; the "real-time" claim attaches to enrichment, not to response coaching

**The vendor-claims problem:** Outreach's 36% follow-up-meeting lift, Clari's "close stronger," and similar figures across the sales-engineering category are vendor-self-reported case-study marketing with no disclosed methodology. Where independent measurement exists — Vaccaro et al. (2024) Nature Human Behaviour meta-analysis, Buçinca et al. (2021) CSCW — the direction of effect for decision-making tasks is opposite to the vendor framing. The honest position: there is no peer-reviewed independent measurement of whether live battlecard systems improve consulting or sales outcomes. The peer-reviewed literature on adjacent tasks predicts skepticism; the vendor literature claims uplift.

### GQ3 — How does the affordance shape what knowledge gets used?

This is the lens's load-bearing question, and the literature is more developed than the vendor copy admits. The central finding: **affordance, not capability, is the operative design variable**. What the user perceives as available determines what they attend to, regardless of what the system is technically capable of retrieving.

**Norman's perceived-affordance frame** (verified from Norman's own jnd.org essays): the distinction between "real affordance" (what is mechanically possible) and "perceived affordance" (what the user perceives as an available action) is the design analysis the vendor category skips. A battlecard that appears on screen is consuming the user's attention budget whether or not the user reads it. The card's perceived affordance — "you should probably look at this now" — is the design's operative element, not the retrieval architecture underneath.

**Clark and Brennan's grounding constraints** (1991, cited via Wikipedia after the Stanford PDF was binary-corrupted to WebFetch): introducing a live AI surface into a conversation changes which grounding constraints are operative. A battlecard visible only to the consultant — not to the client — introduces an unilateral visibility advantage that breaks the symmetry of co-presence that human conversation depends on for grounding. Clark and Brennan's framework predicts, without referencing AI, that this kind of asymmetric visibility degrades mutual understanding even when no deception is intended.

**Three primary HCI papers converge on the same conclusion:**

1. **Buçinca, Malaya and Gajos (2021)** — PACMHCI Vol. 5, CSCW1 [verified]: people frequently overrely on AI suggestions, accepting them even when they are wrong; adding explanations does not reduce overreliance and may increase it; cognitive forcing functions (design patterns that require the user to engage with the AI's reasoning before accepting it) significantly reduce overreliance, but users rate the interventions that protect them *least* favorably. The market consequence: vendors optimizing for user satisfaction systematically converge on overreliance-maximizing designs.

2. **Vaccaro, Almaatouq and Malone (2024)** — Nature Human Behaviour 8, pp. 2293–2303 [verified]: across 106 experiments from 74 included studies, yielding 370 effect sizes, human-AI combinations on average performed significantly worse than the best of humans or AI alone (Hedges' g = −0.23). The domain pattern is decisive: performance losses in decision-making tasks, gains in content-creation tasks. The conditional that matters most for the senior-consultant case: when humans outperformed the AI, the combination showed gains; when the AI outperformed humans, the combination showed losses. A senior consultant on a discovery call is structurally the case where the human outperforms a generic AI on the task in question — the meta-analytic prediction is degraded decision-making performance, improved content-creation performance.

   **Critical caveat (Phase 3.5):** The Vaccaro conditional also predicts gains for the novice or less-experienced practitioner (the explicit target market of Outreach Kaia and Clari Copilot). The degradation finding is specific to the expert-outperforms-AI case the project is built around. It should not be read as a blanket claim against live AI suggestion for all practitioners; for junior reps ramping on new products or markets, the literature predicts gains, not losses.

3. **CHI 2024 design fixation** — Wadinambiarachchi et al. [reported, verified via ACM abstract and arXiv 2403.11164]: AI suggestion during ideation leads to higher fixation on an initial example; AI-assisted participants produced fewer ideas, with less variety and lower originality. Applied to a live battlecard: surfacing a specific answer anchors the user's thinking on that answer, reducing the variety of responses the user might otherwise have generated. The vendor framing is "real-time suggestions help reps respond better"; the HCI empirical pattern is "real-time suggestions narrow the response space."

The combined HCI claim: the AI surface determines what the human attends to far more than what the human could in principle have accessed. A battlecard replaces the search the user would have done in their own head. That replacement is most damaging when the user's own search would have outperformed the AI's (the senior consultant case) and least damaging when the user lacks the relevant knowledge (the ramping junior rep case). The vendor copy does not distinguish these cases. The literature does.

### GQ4 — What does text-side retrieval look like during async client communication?

The 2026 text-side toolchain has converged on agent-driven retrieval over an indexed corpus, with the human in a reviewer-approver role. This is structurally different from the live-surface pattern in ways that matter:

**Claude Code** (Anthropic): agentic search over the project corpus; CLAUDE.md / AGENTS.md as the schema layer that tells the agent how the corpus is organized; 1M-token context window; multi-surface continuity (terminal → desktop → web → mobile). The retrieval mechanism is documented as search-at-request, not precomputed-index-led. The async design pattern is explicit: Routines, parallel sessions, pipe-for-batch.

**Cursor**: precomputed vector-embedding index over the workspace (Merkle-tree-based incremental sync for server-side indexing; confirmed from Cursor's own secure-indexing blog); `.cursor/rules/` as the schema layer. Cursor 3.0 (early 2026) added Background Agents and Cloud Agents; Cursor v2.4 added subagents in parallel with separate context windows. The architecture is index-led where Claude Code is search-led.

**ChatGPT macOS app / Codex Chronicle**: Chronicle is an opt-in research preview (confirmed April 2026) that captures the screen periodically and generates memory files describing what the user has been working on; memories stored locally as unencrypted Markdown files; screen images processed on OpenAI servers and deleted after 6 hours. Chronicle explicitly warns of prompt injection vulnerability from malicious screen content. This is the text-side surface's analogue to Microsoft Recall, with documented privacy tradeoffs.

**The dominant text-side design pattern**: human-in-the-reviewer-seat, not human-in-the-respond-fast-seat. The agent retrieves, the human reviews, the human approves before commit. This pattern is, perhaps accidentally but consequentially, a cognitive-forcing design: the human must engage with what the AI proposes before it ships. This is the Buçinca et al. intervention at the workflow level — the same overreliance-reduction mechanism implemented via a review-before-commit workflow rather than via UI design.

### GQ5 — How are written and spoken surfaces different, and what does that mean for knowledge-front design?

**Temporal differences:** The spoken surface is bound by the Stivers et al. (2009) cross-language mean conversational gap of ~208ms and the Nielsen/Miller 1-second "flow of thought" HCI threshold. These constraints make live AI retrieval latency a hard engineering problem (covered in depth in the Real-Time Retrieval lens). The text-side surface has no equivalent constraint; the user is composing, not speaking, and the conversational-turn pressure is absent. Cluely's claimed 300ms transcription latency and Outreach Kaia's live-battlecard architecture operate in the spoken-surface envelope; Claude Code's agent loop operates in the text-side envelope.

**Social differences:** The spoken surface has a witness — the counterparty. Any AI layer changes how participants speak. Schlund and Zitek (2024) — four experiments, approximately 1,200 participants [verified via Cornell Chronicle]: more than 30% of AI-monitored participants voiced complaints versus approximately 7% of human-monitored participants; AI-monitored participants generated fewer ideas and demonstrated worse performance despite receiving identical feedback. The Fellow.ai (2025) vendor survey reports 84% of professionals modify what they say when an AI note-taker is present [reported — vendor content; no disclosed sample size or methodology; directionally consistent with Schlund and Zitek but cannot serve as independent corroboration]. The directionality is consistent; the peer-reviewed study is the evidentiary anchor.

The text-side surface has no witness in the same sense. Email is composed in private, reviewed by the human, sent when approved. The text-side surface preserves the option to think for an arbitrary period before producing output; the spoken surface does not. The look-up-stigma question (covered in a separate lens) is operative on the spoken surface and largely absent on the text-side.

**Cognitive differences:** The spoken surface forces simultaneous listening, planning, and speaking under time pressure. The text-side surface allows sequential reading, drafting, and revising with unbounded time. The same retrieval failure rate produces different outcomes: on the spoken surface, a confident-looking distractor (Liu et al.'s Lost-in-the-Middle position bias; Amiraz et al.'s Distracting Effect) passes without time for verification; on the text-side surface, the same distractor is visible in the editor and can be checked, edited, or discarded before the output is sent.

**Where design principles converge:** Both surfaces benefit from the same corpus discipline (provenance metadata, recency signals, confidentiality compartmentation — covered in the Corpus Curation lens), the same hybrid-retrieval architecture (BM25 + dense + rerank — covered in the Real-Time Retrieval lens), and the same schema-layer conventions (CLAUDE.md / AGENTS.md / `.cursor/rules/`). The infrastructure underneath is substantially the same.

**Where design principles diverge — the synthesis heuristic:** The spoken surface needs anticipatory retrieval, confidence-thresholding, and graceful degradation tiers (reaching the floor of "I'd want to check that against my notes before I give you a number") because the user has no time to mitigate the AI's failures in real time. The text-side surface can tolerate more aggressive retrieval because the user can verify before output. The spoken surface needs an additional layer of restraint that the text-side surface does not.

A second divergence: the spoken surface's cognitive-forcing analog exists in design (a battlecard that requires a deliberate keyboard shortcut to expand rather than surfacing automatically is a partial implementation of the Buçinca et al. intervention — and Cluely's keyboard-shortcut activation model partially implements this, though its default mode is autosuggestion). The text-side surface has cognitive forcing built in at the workflow level (review-before-commit). The spoken surface must implement cognitive forcing at the UI level because the workflow does not.

---

## Cross-Cutting Patterns

### Pattern 1: The affordance-capability gap

Across every tool surveyed, what the tool *can* retrieve is substantially larger than what the tool's affordance *presents* to the user during the call. Granola can surface briefs before a call; its in-call affordance is a blank text field. Microsoft 365 Copilot can query the in-progress transcript; its in-call affordance is a side panel the user must invoke. Cluely can suggest responses; its in-call affordance is an overlay that surfaces automatically. The affordance choice — passive, invocable, or automatic — is the load-bearing design variable, not the retrieval architecture.

- **Evidence:** All five GQ analyses; Norman's perceived-affordance frame (verified); Buçinca et al.'s cognitive-forcing work (verified)
- **Confidence:** High — consistent across HCI theory and the per-tool empirical analysis
- **Counter-evidence:** The market has converged toward automatic surfacing (Cluely's default, Outreach Kaia's trigger-based surfacing) despite the HCI evidence; the Buçinca et al. user-satisfaction paradox explains why — users prefer the design that maximizes overreliance

### Pattern 2: The post-call/live split is a product positioning choice, not a technical constraint

The transcription and retrieval architecture used by general-purpose meeting copilots (live streaming transcript, in-call Q&A, post-call AI) is substantially the same architecture used by sales-engineering tools that ship genuine real-time battlecards. The split is deliberate product positioning: Granola, Read.ai, and Gong have chosen the post-call surface not because live injection is technically impossible but because it is a different product bet.

- **Evidence:** Per-tool analysis in GQ1 and GQ2; Gong's documented post-call-only feature set (confirmed via Gong's help documentation)
- **Confidence:** High for the characterization; moderate for the "deliberate choice" interpretation (inference from the product evidence, not a stated vendor claim)
- **Counter-evidence:** None that contradicts the pattern; the technical convergence is documented

### Pattern 3: The peer-reviewed literature runs consistently against the vendor marketing on live AI in cognitive tasks

Three independent peer-reviewed primary papers — Buçinca et al. (2021), Vaccaro et al. (2024), Wadinambiarachchi et al. (2024) — converge on the same finding: live AI suggestion during cognitive tasks routinely degrades performance, particularly for practitioners who would have outperformed the AI on their own. The vendor marketing runs in the opposite direction. This is not a close call; the academic literature is consistent, multi-study, and peer-reviewed. The vendor data is case-study marketing with undisclosed methodology.

- **Evidence:** Three primary peer-reviewed papers cited above [all verified at arXiv/ACM abstract level]
- **Confidence:** High for the general finding; moderate for the transfer to the senior-consultant-in-a-discovery-call case (direct measurement on this specific use case does not exist; the transfer is plausible but is inference, not measurement)
- **Counter-evidence:** The Vaccaro et al. conditional predicts gains for practitioners who are outperformed by the AI (novice reps, ramping salespeople); the HCI evidence against live AI suggestion applies most specifically to the expert case

### Pattern 4: The privacy and surveillance critique applies asymmetrically

The text-side screen-capture surveillance critique (Microsoft Recall, OpenAI Chronicle) and the spoken-surface surveillance critique (Gong's all-calls-recorded model, Cluely's invisible overlay) are structurally different risks requiring different mitigations.

Recall and Chronicle threaten the user's own data integrity: unencrypted local storage (Chronicle), financial data capture (Recall's original design), prompt injection from malicious screen content (Chronicle, documented by OpenAI directly). Microsoft's September 2024 redesign added VBS Enclaves, TPM binding, and Windows Hello biometric authentication [verified from Microsoft's own blog]; the concern remains for deployments that predate the redesign.

Gong and Cluely threaten the counterparty's grounding and consent: the client on a Gong-recorded call does not have the same information asymmetry as the sales rep; the client in a Cluely-assisted call may not know AI is generating the rep's responses. The Schlund and Zitek finding predicts that if clients know (or suspect) AI monitoring, their behavior changes in ways adverse to the consultant's intake quality. If they do not know, the consent question has ethical and regulatory dimensions the document flags but does not resolve.

- **Evidence:** Beaumont's analysis of Recall's initial design (reported via secondary sources; direct access redirected through Medium); Microsoft's September 2024 redesign blog (verified directly); OpenAI Chronicle documentation (verified directly); Schlund and Zitek (2024) [verified via Cornell Chronicle]
- **Confidence:** High for the structural asymmetry; moderate for specific details (Signal/WhatsApp disappearing-message claim in Beaumont's Recall analysis is [unverified] per the Phase 3.5 correction)
- **Counter-evidence:** Microsoft's redesigned Recall addresses the most serious technical vulnerabilities; Chronicle stores memories locally and deletes screenshots after 6 hours

---

## Contested Findings

### Finding 1: Whether AI-mediated meeting presence improves or degrades participation quality

**The evidence says:** Schlund and Zitek (2024) — the strongest primary evidence — finds that algorithmic surveillance produces more complaints, fewer ideas, lower autonomy perception, and worse performance than equivalent human surveillance (~30% vs ~7% complaint rate; fewer ideas generated; ~1,200 participants across four experiments) [verified via Cornell Chronicle]. The Fellow.ai (2025) vendor survey reports 84% of professionals modify what they say when a note-taker is present [reported — vendor content; no disclosed methodology].

**The counter-evidence says:** Read.ai has published vendor-affiliated research (with organizational-behavior researcher Rebecca Hinds) claiming that recorded meetings increase participation balance, with women participating 9% more in recorded calls than men [reported — vendor-affiliated research; underlying methodology not directly retrieved]. The two directions are not actually contradictory: bot presence can simultaneously cause some participants to self-censor (Schlund and Zitek's measured effect) and enable other participants to speak up more (the Read.ai claim, on the most charitable reading).

**Review findings:** The gap review identified this as an empirically contested finding (Gap Review, Gap 4 via Counter-Evidence #4). The source review correctly flagged the Fellow.ai survey as vendor content with no disclosed sample size.

**Assessment:** The peer-reviewed literature is directionally consistent and more credibly evidenced: AI monitoring measurably changes participant behavior, and the measured direction is adverse (fewer ideas, self-censorship, worse performance). The Read.ai claim is vendor-affiliated and the methodology is not publicly available. The net effect on discovery-call intake quality — the question the project is built around — is not directly measured in any study reviewed; the inference is plausible but is not a direct measurement.

### Finding 2: The "two product categories" characterization of the market

**The evidence says:** The research document's central framing — "the 2026 meeting-copilot market is two product categories sharing a name" — organizes the GQ1 and GQ2 analysis around a clean binary: general-purpose (post-call intelligence) versus sales-engineering (real-time injection). This binary is analytically useful and captures the poles.

**The counter-evidence says:** Several tools occupy the middle of the spectrum: Microsoft 365 Copilot has features in both categories; Otter's AI Chat operates "during and after"; Fireflies' Live Assist is documented but with ambiguous retrieval scope; the Cluely-clone category has proliferated into career tools (interview coaching, live meeting assistance) that are neither general-purpose meeting assistants nor enterprise sales-engineering tools.

**Review findings:** The gap review identifies this as a reasoning gap (Gap 8): the binary is a heuristic, not a taxonomy, and the document's per-tool analysis provides evidence against its own framing. The document's Revision Notes flag this gap but defer its resolution to synthesis.

**Assessment:** The binary framing is the document's most useful analytical contribution to the practitioner audience — it immediately corrects the "AI meeting copilot" marketing umbrella. But it overstates the empirical clarity of the distinction. The more accurate framing: a spectrum with two poles. General-purpose tools cluster at the post-call pole; Outreach Kaia and Clari Copilot cluster at the real-time-injection pole; Microsoft 365 Copilot, Otter, and Fireflies occupy the middle. Cluely and its clones introduce a third vector — career-tool use cases not covered by either enterprise pole.

### Finding 3: Effectiveness of cognitive-forcing design on the spoken surface

**The evidence says:** Buçinca et al. (2021) demonstrate that cognitive forcing functions — UI designs that require the user to engage with the AI's reasoning before accepting it — significantly reduce overreliance. Applied to the spoken surface: a battlecard design that requires a deliberate keyboard shortcut to expand (rather than surfacing automatically) is a partial implementation of this pattern. Cluely's keyboard-shortcut activation for some features partially implements this.

**The counter-evidence says:** Buçinca et al. also demonstrate that the interventions that reduce overreliance are rated least favorably by users. Market pressure systematically selects against cognitive-forcing designs in favor of automatic-surfacing designs. The practical implication: cognitive forcing on the spoken surface is theoretically sound and practically rare, because the market incentive runs in the opposite direction.

**Review findings:** The gap review identifies this tension as understated in the research document's Implications (Gap 7). The Phase 3.5 correction does not address this gap.

**Assessment:** The design principle is well-supported by primary peer-reviewed evidence. The market reality — that vendors optimize for user satisfaction, which systematically selects against overreliance-reducing designs — is a critical limitation on the principle's practical applicability. The design-as-principle is high-confidence; its market adoption is likely low.

---

## Actionable Takeaways

For the project's audience — senior software engineers transitioning into agent-managed consulting work:

**1. Distinguish the two market poles before selecting tooling.** "AI meeting copilot" is a marketing umbrella over at least two product categories. General-purpose tools (Granola, Otter, Fireflies, Read.ai, Microsoft 365 Copilot) deliver transcription plus post-call AI; their "live" features are limited to in-call Q&A against the current transcript and meeting-dynamics metrics. Sales-engineering tools (Outreach Kaia, Clari Copilot) deliver genuine real-time battlecard injection. A practitioner who buys a general-purpose tool expecting real-time in-call knowledge retrieval will be disappointed. A practitioner who buys a sales-engineering tool for a consulting practice is buying a tool designed for a different user profile (ramping junior reps) and betting against the peer-reviewed literature on their own expert performance.

**2. The HCI evidence on live AI suggestion is not on the senior consultant's side.** The Vaccaro et al. (2024) meta-analysis, the Buçinca et al. (2021) cognitive-forcing work, and the CHI 2024 design-fixation literature all predict that live AI suggestion degrades performance on decision-making tasks for practitioners who would have outperformed the AI on their own. A senior consultant on a discovery call is structurally that case. The peer-reviewed evidence against live AI suggestion in this use case is consistent, multi-study, and stronger than any vendor-published counter-evidence. Adoption should be approach with this in mind.

**3. The text-side surface is the better-evidenced design for knowledge delivery.** The async / written / agent-driven retrieval pattern that Claude Code, Cursor, and ChatGPT Codex have converged on puts the human in the reviewer-approver seat. This is the Buçinca et al. cognitive-forcing intervention implemented at the workflow level. The same knowledge corpus that could theoretically power live battlecards serves the practitioner better when accessed through a review-before-commit workflow. Build the asynchronous infrastructure rigorously; approach the live-surface affordance with skepticism.

**4. Design the spoken-surface affordance for restraint, not suggestion.** If the practitioner deploys any live-surface tool, the affordance choice matters more than the retrieval capability. An invocable-on-demand tool (keyboard shortcut to surface a card, deliberate invocation of Q&A) applies less cognitive forcing than an automatic-surfacing tool, but it is better than the fully-automatic pattern. The "what should I say?" suggestion mode — Cluely's primary differentiator — is the highest-risk affordance for a senior consultant: it is the design most likely to produce the overreliance outcome the Buçinca et al. paper identifies as harmful.

**5. Account for the counterparty's experience.** The practitioner literature focuses on the tool-user's experience. The intake-quality question turns on the client's experience: a client who knows (or senses) an AI is attending the meeting modifies their behavior in measurable ways — fewer disclosures, hedged answers, self-censorship (Schlund and Zitek, 2024). Granola's no-bot architecture and on-device transcription tools mitigate this effect; bot-joining tools with visible transcription do not. The architecture choice is not only a privacy decision; it is an intake-quality decision.

**6. Take the privacy asymmetry seriously and specifically.** The text-side screen-capture systems (Recall, Chronicle) and the spoken-surface all-recordings systems (Gong) pose different risks. For Recall/Chronicle: the risk is the practitioner's own data integrity and prompt injection vulnerability. For Gong/Cluely: the risk is the counterparty's grounding and consent. These are not interchangeable and require different mitigations. Chronicle's local-only memory storage and 6-hour screenshot deletion mitigate the first category; those protections do nothing for the second.

**7. Beware the vendor-claims problem specifically in this domain.** The meeting-copilot and sales-engineering category is the most vendor-marketing-saturated domain in this project. The 36% follow-up-meeting lift (Outreach Kaia), the "improve win rates" / "close stronger" claims (Clari), and every similar vendor-published outcome figure are case-study marketing with no peer-reviewed methodology. Where independent measurement exists, the direction is the opposite. Treat all vendor outcome claims in this domain as marketing until proven otherwise.

---

## Evidence Quality Assessment

**Strongest evidence areas:**

- **HCI overreliance and AI suggestion effects** — Three peer-reviewed primary papers (Buçinca 2021 CSCW, Vaccaro 2024 Nature Human Behaviour, Wadinambiarachchi 2024 CHI); all bibliographically verified; key quantitative findings confirmed from arXiv abstracts and published ACM abstracts. This is the best-evidenced finding in the lens.
- **Algorithmic surveillance effects on participant behavior** — Schlund and Zitek (2024), four experiments, ~1,200 participants, peer-reviewed in *Communications Psychology*; quantitative findings confirmed via the Cornell Chronicle institutional summary.
- **Vendor product characterizations for Microsoft 365 Copilot** — Verbatim quotes verified directly from Microsoft Learn admin documentation; the highest-confidence vendor-content verification in the document.
- **Norman's perceived-affordance framework** — Verified directly from Norman's jnd.org essays; the foundational design concept is not contested.
- **Text-side toolchain architecture** — Claude Code and Cursor architectures are consistently described across vendor documentation and multiple corroborating practitioner sources.

**Weakest evidence areas:**

- **Counterparty experience of AI-mediated meetings** — Not researched; identified as a critical gap by the gap review; Schlund and Zitek is the empirical anchor but the intake-quality implication for discovery calls is inference, not measurement.
- **Cluely category** — The 300ms performance claim is vendor marketing; the 83K data breach is corroborated only by secondary sources after the primary went HTTP-410; the privacy-policy compliance posture is [unverified].
- **Sales-engineering vendor outcome claims** — Entirely vendor-self-reported, no peer-reviewed corroboration; the documents flag all of these correctly as vendor content, but they are a major portion of the GQ2 evidentiary base.
- **Cross-meeting retrieval capabilities** — Most vendors do not disclose the retrieval scope of their live AI features (current meeting only? full account history? external knowledge?). The gap is acknowledged inline but it is a real limitation on the product-survey findings.
- **The "novice vs. expert" asymmetry** — The Phase 3.5 correction adds a qualifying sentence to Counter-Evidence #1, but the gap review identified the full treatment of this asymmetry as deferred. The synthesis carries the caveat forward: the HCI degradation findings apply most specifically to the expert-outperforms-AI case; for novice practitioners the literature predicts gains.

**What we don't know:**

- Whether live AI suggestion on discovery calls specifically degrades or improves outcomes (no primary study on this use case exists; all three primary HCI papers are on adjacent tasks with plausible but not measured transfer)
- How clients experience bot-attended consulting discovery calls and how that experience affects intake quality (critical gap; not researched)
- Whether the Cluely-category real-time suggestion tools produce net positive outcomes for any practitioner category at any experience level (vendor claims only; no independent measurement)
- Whether enterprise policy constraints (IT governance, client contract terms, attorney-client privilege concerns) make the tool-selection question moot for a substantial fraction of the practitioner audience (flagged by the gap review as an enterprise-policy gap)

---

## Sources of Uncertainty

**1. Direct-measurement gap on the target use case.** The project's core question is about the senior software consultant on a discovery call. None of the three primary HCI papers is a study of this use case. Vaccaro et al. is a meta-analysis of human-AI combinations across many task domains; Buçinca et al. studies decision-support AI in structured decision contexts; CHI 2024 studies AI-assisted design ideation. All three findings transfer plausibly to a discovery call — which involves decision-making under social pressure with time constraints — but plausible transfer is not the same as measured transfer. The synthesis carries the inference explicitly rather than presenting it as measured fact.

**2. The fabricated-author-attribution incident.** The Phase 3.5 corrections eliminate the "Cohen-Wang et al." fabricated author attribution (corrected to Amiraz et al., ACL 2025). The source review identifies this as a cross-document propagation issue: the Real-Time Retrieval lens document carried the same fabricated attribution. The underlying paper (arXiv 2505.06914, "The Distracting Effect: Understanding Irrelevant Passages in RAG") and its findings are correctly cited; only the author name was fabricated. This is a textbook instance of the Known Failure Mode documented in CLAUDE.md. The incident is noted in this synthesis because it illustrates the quality of AI-assisted research and because any downstream synthesis document that cites the Amiraz et al. paper should use the corrected author attribution.

**3. Vendor-source saturation in the product-survey sections.** Approximately 22 of 47 sources in the primary document are vendor content or vendor-adjacent. This is unavoidable for a product-category survey, but the evidentiary weight of GQ1 and GQ2 rests heavily on vendor self-description. The consistent vendor-content flagging in the document is the correct mitigation; this synthesis carries the limitation forward explicitly.

**4. The counterparty-experience gap and the intake-quality implication.** The gap review identifies the absence of counterparty-side research as the most consequential missing perspective for the project's mission. The synthesis engages the intake-quality implication (drawing from Schlund and Zitek) but does not have primary research on the client's experience of being in a bot-attended consulting discovery call. This is a real limitation on the actionable-takeaway confidence.

**5. Recency and product evolution.** The 2026 meeting-copilot market is moving at roughly a quarterly cadence. The product characterizations in this lens are bounded to published state as of May 2026 and should be read as a category survey, not as a current-state product survey. Vendor docs lag product behavior; practitioner reviews lag vendor docs.

---

## Cross-Lens Connections

**Bridge to The Look-Up Stigma lens (Knowledge Front Domain, Lens 5):**

The conversation-surface analysis and the look-up-stigma analysis meet at a productive tension. This lens's central finding — that affordance shapes use, that the live-surface affordance is contested by the HCI literature, and that the text-side affordance is the better-evidenced design — is an engineering argument. The look-up-stigma lens's finding — that visible retrieval mid-conversation carries professional-ethics and regulatory pressure (NYC Bar 2025-6, California AB 3030) that makes *invisible* AI use a potential violation — is an ethical argument. These two arguments do not resolve each other; they are genuinely in tension. The conversation-surface finding says: "be skeptical of live AI suggestion because it degrades your performance." The look-up-stigma finding says: "invisible live AI use is ethically and legally contested." A practitioner who acts on this synthesis must navigate both simultaneously: the HCI argument pushes toward less live AI; the ethics argument pushes against covert live AI; the intersection is a professional commitment to *disclosed, deliberate, cognitively-forced* use of the spoken-surface affordance where use is justified.

**Bridge to Real-Time Retrieval lens (Knowledge Front Domain, Lens 3):**

The conversation surface is where retrieval becomes useful. The Real-Time Retrieval lens covers the latency-and-architecture side — Stivers et al.'s 208ms conversational gap, the HCI 1-second threshold, anticipatory retrieval via VoiceAgentRAG, hybrid BM25/dense/rerank architecture — that this lens presupposes. The finding that carries forward: the spoken-surface latency budget is not a solvable retrieval problem, it is an architectural constraint that shapes which affordances are viable. The text-side surface is not bound by this constraint. The Real-Time Retrieval lens's finding that graceful degradation tiers (preloaded → cached → live-retrieval → admit-uncertainty) are the correct architecture for the spoken surface is consistent with this lens's finding that restraint and confidence-thresholding are the correct affordance choices.

**Connection to Domain 5 (The Apprenticeship):**

The conversation-surface finding carries a specific implication for Domain 5's thesis about interpersonal craft as a learned skill. If live AI suggestion degrades the senior consultant's performance on discovery calls precisely where the consultant's expertise is most valuable, then the correct response to the intake-quality challenge is not more AI tooling on the live surface — it is better interpersonal craft at the human layer. The engineer who develops the skills Domain 5 investigates (learned extraversion, energy management, elicitation technique) and who deploys a well-curated text-side corpus (Corpus Curation, Real-Time Retrieval) is better-positioned than the engineer who deploys live battlecards and hopes the AI's suggestion quality compensates for their interpersonal skill deficit. This connection is the project's cross-domain synthesis in miniature: the outbound-flow knowledge infrastructure and the inbound-flow interpersonal skill agenda are complements, not substitutes, and the affordance evidence specifically says the knowledge infrastructure should stay off the live surface.

**Connection to Domain 3 (The Recorder's Posture):**

The Recorder's Posture recording-law lens covers the consent and litigation-posture side of meeting recording, including two-party consent requirements and discoverability. The conversation-surface lens defers the regulatory and legal analysis there. The connection to bring forward for domain-level synthesis: the conversation-surface's privacy critique (Gong all-calls-recorded model, Cluely invisible overlay) has legal dimensions the Recorder's Posture lens is better positioned to quantify. The practitioner who wants to use any spoken-surface AI tool needs both analyses: the HCI analysis from this lens (does it help or degrade performance?) and the legal analysis from the Recorder's Posture lens (is it permissible in this jurisdiction with this client?).
