# The Knowledge Front: Synthesis

**Date:** 2026-05-23
**Lenses synthesized:** 5 (LLM Wiki Thesis, Corpus Curation, Real-Time Retrieval, The Conversation Surface, The Look-Up Stigma)
**Total research documents:** 5 (one per lens, each Phase 3.5-corrected; all source-, fact-, and gap-reviewed)
**Naming convention:** This synthesis uses "LLM Wiki" as the popularised shorthand throughout. The originating 2 April 2026 Karpathy post is titled "LLM Knowledge Bases"; "LLM Wiki" entered as the 4 April 2026 gist label. The disambiguation is owned by `llm-wiki-thesis/synthesis.md` (Q1) and is not repeated at every reference. This is the corpus-wide standardisation recommended in the consistency check.

---

## Domain Overview

The Knowledge Front is the outbound flow at the senior engineer's point of contact: the consultant's accumulated knowledge corpus wired into the conversational framework so that relevant understanding surfaces in real time, in both written and spoken exchange. Across five lenses, the domain's research traces a deliberate pipeline — **corpus → retrieval → conversation surface** — with two constraints applied throughout: **disclosure ethics** (which surface decisions are professionally and legally permissible) and **affordance design** (which surface decisions produce the cognitive outcome the practitioner actually wants).

The headline pattern is that no single layer of this pipeline is the binding constraint anymore. Karpathy's LLM Wiki thesis ships an opinionated three-layer pattern (raw / wiki / schema) for *corpus structure*. The 2026 hybrid-retrieval stack (BM25 + dense + RRF + rerank) plus anticipatory pre-fetch makes *retrieval-stage latency* a tractable engineering problem at personal-corpus scale. What remains hard — and what the domain's most consequential evidence speaks to — is **what the LLM does with what it retrieves under conversation-speed pressure** (LLM-consumer failure modes: Lost in the Middle, the Distracting Effect, baseline RAG hallucination), and **how the human consumes the AI's output in front of a counterparty** (affordance pulls toward invisible surfacing; professional-ethics infrastructure pulls toward disclosed visible retrieval).

The domain's distinctive interpretive move is to refuse the cultural mythology in both directions. "AI in the room replaces interpersonal craft" is empirically wrong (Vaccaro et al. 2024; Buçinca et al. 2021). "Looking things up in front of a client is a credibility hit" is also empirically wrong (Pornpitakpan 2004; Bhise et al. 2018; the form, not the fact, of consultation determines the cost). The senior engineer's posture that the evidence supports is **disclosed, deliberate, cognitively-forced retrieval, weighted toward the asynchronous text surface, with the live spoken surface used sparingly and with restraint**.

---

## Lens-by-Lens Findings

### Lens 1 — The LLM Wiki Thesis

Karpathy ships a *pattern description*, not a product: a three-layer architecture (raw sources / LLM-maintained Markdown wiki / `CLAUDE.md` schema), three named operations (ingest, Q&A, lint), and two index files (`index.md`, `log.md`), with Obsidian as the human frontend and `qmd` (BM25 + vector + rerank) as the optional retrieval layer once the wiki grows. The structural model survived all three review phases intact and verbatim-verifies against the primary 4 April 2026 gist.

The thesis's load-bearing claim is **labour economics**, not retrieval architecture: "humans abandon wikis because the maintenance burden grows faster than the value; LLMs don't get bored." The categorical "LLM Wiki ≠ RAG" claim is contested at scale — Kumar's synthesis-time critique survives review, and Karpathy himself implicitly concedes by recommending `qmd` once the corpus exceeds the index-fits-in-context band (~50–100K tokens). The pattern is a synthesis-time choice that works at small scale and "quietly regresses to RAG" beyond it.

Three Karpathy-unaddressed gaps bite when the pattern is applied to consulting: (1) client confidentiality / access control (markdown folders have no native RBAC); (2) real-time latency (Karpathy's use cases are research-paced, not conversation-paced); (3) external-fidelity linting (the lint operation catches internal contradictions, not ingest-time hallucinations propagated across 10–15 cross-referenced pages).

**Carried gap:** the Mehul Gupta non-vendor critique ("organized, persistent mistakes" + the Wikipedia-format epistemic-overconfidence point) is the sharper version of what Atlan (vendor) and Kumar (practitioner) both articulate. Its absence from the research document means the error-propagation counter-evidence currently leans more heavily on vendor sourcing than the available evidence base would require. The Sequoia Ascent 2026 bearblog post ("you can outsource your thinking, but you can't outsource your understanding") is the most direct primary-source statement on the build-incentive question and is also absent from the document. Both are open Phase-1 extensions, not Phase-4 corrections.

### Lens 2 — Corpus Curation

The lens's central contribution is a categorical reframing: **the PKM literature is aspirational; the formal records-management literature is operational**. Across all five guiding questions, the PKM-practitioner canon (Forte, Matuschak, Milo, Appleton, Lee, Karpathy) describes what a corpus *can* be; the formal literature (Dublin Core, W3C PROV-O, records-management retention schedules, GDPR Article 5) specifies what a corpus *must* do to survive multi-year audit, legal challenge, and confidentiality compartmentation. The PKM authors are all Opinion sources; the formal standards are W3C / DCMI specifications with enforcement context.

A defensible operational metadata set (`dc:source`, `dc:created`, `dc:modified`, `prov:wasAttributedTo`, plus a project-defined engagement-scope tag and Source Code's own `[verified]`/`[reported]`/`[contested]`/`[unverified]` confidence tags) is small and well-defined; no major PKM tool implements it natively, which means the prescription is correct but requires manual YAML frontmatter overhead.

Decay is quantifiable and worse than practitioner intuition: Pew Research 2024 (38% of 2013 webpages gone by 2024; 8% of 2023 pages gone in one year; 54% of Wikipedia pages contain at least one dead reference), Zittrain et al. 2014 (>70% link rot in *Harvard Law Review* citations 1999–2011, 50% in Supreme Court opinions), Zittrain/Bowers/Stanton 2021 (13% NYT content drift on still-resolving URLs), Sadatmoosavi et al. 2026 (87%→38% accessibility curve across a 20-year window). Karpathy's lint operation does not address external decay.

Exclusion criteria are the operationally critical case the PKM literature ignores: confidentiality (no native RBAC), fidelity-at-ingest (Kumar's "Knowledge Chain of Custody fracture"), signal-to-noise, professional liability (GDPR Article 5(1)(c) and (1)(e); FRCP Rule 26 discovery exposure), and content-the-practitioner-cannot-defend-in-client-facing-use. Lee's no-capture posture is reframed in synthesis as not only a maintenance strategy but a **litigation-posture strategy**: capture-maximalism creates legal exposure, not just noise.

**Carried gap:** large-firm consulting KM practice (McKinsey case-sanitisation, Bain end-of-engagement knowledge-broker interview, Hansen/Nohria/Tierney 1999 HBR codification-vs-personalisation) is the most directly relevant practitioner reference class for GQ1 and GQ5 and is entirely absent from the research document. A future research pass would either confirm or contradict the records-management prescription against 30 years of incentive-aligned practice.

Matuschak's epistemological objection — "better note-taking misses the point; what matters is better thinking" — sets a ceiling on the entire lens. Corpus discipline addresses the explicit, capturable subset of expertise. The tacit-knowledge critique (Nonaka, also a gap) is the strongest theoretical challenge.

### Lens 3 — Real-Time Retrieval

The lens's framing shift, corrected in Phase 3.5, is the most consequential interpretive move in the domain: **retrieval-stage latency is no longer the binding constraint at personal-corpus scale; the binding constraint has shifted upstream to LLM-consumer failure modes**. The retrieval evidence base supports this — Pinecone p50 of 45ms at 135M vectors, ColBERT-class late interaction delivering cross-encoder-quality reranking at 5–20ms, hybrid + rerank under 500ms on commodity hardware, Anthropic Contextual Retrieval's 35% / 49% / 67% top-20 retrieval-failure reductions (vendor-self-reported but corroborated by BEIR's independent quality ordering).

The new binding constraints are LLM-consumer failure modes operating through different mechanisms that compound but do not add:

- **Lost in the Middle** (Liu et al., TACL 2024): a "20+ percentage-point" U-shaped accuracy drop across positions in multi-document context.
- **The Distracting Effect** (Amiraz et al., arXiv 2505.06914 / ACL 2025): hard distractors cause 6–11 pp. accuracy degradation across 7 models from 3B to 70B; modal-statement distractors (wrong-answer-with-disclaimer) are the most harmful class.
- **Baseline RAG hallucination** (RAGTruth, Niu et al., ACL 2024): the existence of an 18,000-example word-level hallucination corpus is itself evidence that RAG hallucinates at measurable rates even when retrieval succeeds.

The conversation-speed latency budgets come from three stacked traditions: Stivers et al. PNAS 2009 (208 ms cross-language mean response gap; 0–300 ms language-specific medians), Nielsen/Miller HCI thresholds (0.1 s / 1 s / 10 s), and Skantze 2024 (239 ms English mean, 519 ms SD). The "sub-2 s conversation threshold" is a project-level practitioner extrapolation, appropriately flagged.

Architectural direction: anticipatory pre-fetch (Qiu et al. VoiceAgentRAG, 75% cache-hit rate, 316× cache-hit speedup) is the credible direction; the Salesforce figures were measured on a scripted 200-query NovaCRM corpus and the consulting workload generalisability is unconfirmed. Six-tier graceful degradation (full hybrid + rerank → hybrid → cache → BM25 → parametric → "I'd want to check that against my notes") is grounded in the Google SRE book's principle that "the code path you never use is the code path that doesn't work."

**Carried gaps:** Streaming RAG (arXiv 2510.02044, arXiv 2501.14101) — retrieval triggered in parallel with user speech — is absent from the document's degradation ladder and is the third architectural path between live post-utterance retrieval and anticipatory pre-fetch. The long-context-vs-RAG debate is more contested than Counter-Evidence 3 acknowledges (arXiv 2501.01880 and arXiv 2407.16833 find long-context outperforms RAG when resourced sufficiently); retrieval's advantage is now primarily economic ($0.0015/turn vs ~$0.30/turn for cached 1M-token prompt) and multi-needle, not universal.

### Lens 4 — The Conversation Surface

The lens's central interpretive claim is that **affordance, not capability, is the load-bearing design variable**. What the tool *can* retrieve is substantially larger than what its affordance *presents* to the user during the call. The affordance choice — passive, invocable, or automatic — determines the cognitive outcome regardless of the retrieval architecture underneath.

The 2026 meeting-copilot market is honestly characterised as a spectrum with two poles: general-purpose tools (Granola, Otter, Fireflies, Read.ai, Microsoft 365 Copilot, Zoom AI Companion, Google Meet Gemini) cluster at the **post-call intelligence** pole, with live features limited to in-call Q&A against the current transcript and meeting-dynamics observation; sales-engineering tools (Outreach Kaia, Clari Copilot) cluster at the **real-time injection** pole with live battlecard triggering; Cluely and its clone cohort (Final Round AI, Control, Dupple) introduce a third vector of career-tool use cases (interview coaching, live response suggestion). Microsoft 365 Copilot, Otter, and Fireflies occupy the middle. The "two product categories" binary is analytically useful but overstates empirical clarity.

The peer-reviewed HCI literature runs **consistently against** the vendor marketing on live AI suggestion in cognitive tasks. Three independent primary papers converge:

- **Buçinca, Malaya, Gajos (2021, PACMHCI CSCW1):** people overrely on AI suggestions even when wrong; explanations don't reduce overreliance; cognitive forcing functions do, but users rate the protective interventions least favourably. Market pressure systematically selects against overreliance-reducing designs.
- **Vaccaro, Almaatouq, Malone (2024, Nature Human Behaviour 8:2293–2303):** meta-analysis of 106 experiments / 74 studies / 370 effect sizes finds human-AI combinations perform significantly worse on average than the best of human or AI alone (Hedges' g = -0.23). The conditional that matters: when humans outperform AI, the combination shows losses; when AI outperforms humans, the combination shows gains. The senior consultant on a discovery call is structurally the case where the human outperforms a generic AI.
- **Wadinambiarachchi et al. (CHI 2024):** AI suggestion during ideation produces design fixation; AI-assisted participants generate fewer ideas with less variety and lower originality.

The text-side toolchain (Claude Code, Cursor, ChatGPT Codex Chronicle) has converged on **human-in-the-reviewer-seat** rather than human-in-the-respond-fast-seat. This pattern is, perhaps accidentally, the Buçinca et al. cognitive-forcing intervention implemented at the workflow level — review-before-commit forces the human to engage with the AI's output before it ships. The spoken-surface analog (cognitive forcing at the UI layer via deliberate keyboard-shortcut invocation) is theoretically sound and practically rare because the market incentive runs the other way.

Schlund and Zitek (2024, *Communications Psychology*, ~1,200 participants across 4 experiments): algorithmic surveillance produces ~30% complaint rate vs ~7% for equivalent human surveillance; AI-monitored participants generated fewer ideas and performed worse despite receiving identical feedback. Fellow.ai's 84% "modify what they say" figure is vendor content but directionally consistent.

**Carried gap:** the analysis is written entirely from the *user's* (consultant's) perspective. The **counterparty / client experience of being in a bot-attended meeting** — and how that experience affects intake quality — is absent. Schlund and Zitek is the empirical anchor; the intake-quality implication for discovery calls is plausible inference, not measurement.

**Cautionary corpus-quality finding:** the "Cohen-Wang" fabricated author attribution for the Distracting Effect paper was a cross-document AI-hallucination that propagated into both this lens and the Real-Time Retrieval lens before Phase 3.5 corrected both to Amiraz et al. (the underlying paper, arXiv 2505.06914, and its findings were correctly cited; only the author name was fabricated). This is a textbook instance of the Known Failure Modes documented in CLAUDE.md and is a load-bearing reason the consistency check exists.

### Lens 5 — The Look-Up Stigma

The cultural mythology — that visible mid-conversation retrieval is a credibility hit — is empirically wrong. Five decades of source-credibility research (Pornpitakpan 2004 review), Petty and Cacioppo's ELM (1986), Tormala and Petty (2004), Hyland's hedging-as-expertise findings (1996, with double-genre-crossing caveat from written biology articles to spoken consulting), and Bhise et al. 2018 (pediatric vignette, n=71) converge: **the credibility cost of visible retrieval is determined by form, not fact**. Implicit-uncertainty framings with named verification step and timeframe ("let me confirm that figure against your 10-K") read as expertise-in-action; explicit "I'm not sure" framings reduce perceived competence.

The lens's load-bearing thesis is that **stigma is migrating, not vanishing**. Three vectors:

1. **Visible AI use is normalising in the broad workforce** (Pew 2025: 21% of US workers, up from 16%; college-educated workers 20%→28%; Deloitte 2025).
2. **The professional-ethics infrastructure is moving against *invisible* retrieval, not against retrieval generally.** ABA Formal Opinion 512 (July 2024), NYC Bar Formal Opinion 2025-6 (December 2025; undisclosed AI recording = Rule 8.4(c) deceptive conduct), California AB 3030 (effective January 2025; generative AI disclaimers required in patient communications), AMA augmented-intelligence framework (mandatory transparency to patients and physicians), the Sharp HealthCare class action (November 2025, CIPA/CMIA), and *Washington et al. v. Sutter Health* (April 2026, adding Federal Wiretap Act claims) all point in the same direction. The Cluely trajectory — from "Cheat on Everything" (April 2025) to conventional meeting assistant (November 2025), accompanied by CEO revenue-overstatement admission ($7M claimed vs. ~$5.2M actual) and independent testing showing 5–90 s response delays — is the market's own resolution: invisible-by-design positioning was commercially untenable.
3. **The concealment paradox:** the workforce most associated with AI adoption (Gen Z) is also the workforce most actively concealing AI use, specifically because of fear of professional-credibility consequences (Slingshot 2025, n=500: ~48% of Gen Z conceal AI use; 47% fear of judgment, 44% fear of being seen cutting corners; 60-percentage-point employer perception gap).

The professional-ethics inversion: in 2015 the credibility risk was "looking things up in front of the client." In 2026 the compliance risk is "not disclosing that AI is in the room." The hit has migrated from visibility to invisibility.

**Carried gap:** Almog (2025, arXiv 2511.18582, n=450 field experiment on online labour market) found that visible AI reliance suppresses AI adoption because workers fear it signals lack of independent judgment — even when evaluators are explicitly pro-AI. This employer-evaluation dimension is distinct from the client-perception dimension Hennighausen and Bao studied, and it directly complicates the "visible disclosure is normalising" trajectory claim. Almog is unincorporated in the research document.

**Carried gap:** the entire ethics-codes analysis is US-only. The EU AI Act (in force August 2024; transparency obligations from August 2026) creates parallel disclosure obligations across 27 member states. The Slingshot concealment narrative rests on a single industry survey (n=500, methodology unverified, primary report not directly retrieved).

---

## Convergences Within This Domain

### Convergence 1 — Karpathy is the originating intellectual frame, but not the operational floor

- **Supported by:** all five lenses
- **Evidence strength:** High. The Karpathy `llm-wiki` gist is cited in 4 of 5 research documents, the 2 April 2026 X post is the canonical primary source, and downstream lenses (real-time-retrieval cross-references the qmd hybrid architecture; conversation-surface and look-up-stigma cross-reference the Wiki framing without re-extracting). Source concentration is acknowledged in the consistency check; mitigation is in place (llm-wiki-thesis owns gist verification, others cross-reference).
- **What this means:** the LLM Wiki / LLM Knowledge Bases thesis is the entry point and gives the domain its three-layer architectural vocabulary (raw / wiki / schema) and its three-operation lifecycle (ingest / Q&A / lint). It is not the answer to confidentiality, real-time latency, external-fidelity linting, affordance design, or professional-ethics disclosure. Those require the operational disciplines the other four lenses contribute. The domain's structure is "Karpathy provides the shape; corpus curation provides the discipline; real-time retrieval provides the engineering; conversation surface provides the human-interface design; look-up stigma provides the ethics envelope."

### Convergence 2 — The binding constraints have moved upstream and downstream of the retrieval layer

- **Supported by:** real-time-retrieval (primary), corpus-curation, conversation-surface, look-up-stigma
- **Evidence strength:** High. Retrieval-stage latency is solved at personal-corpus scale (Pinecone, ColBERT, Anthropic figures, all triangulated against BEIR). The binding constraints upstream are corpus quality (Kumar's Knowledge Chain of Custody fracture, decay rates, external defensibility, confidentiality compartmentation); downstream they are LLM-consumer failure modes (Lost in the Middle, the Distracting Effect, baseline RAG hallucination, position-bias degradation) and human-interface affordance (Buçinca, Vaccaro, Wadinambiarachchi).
- **What this means:** the senior engineer's investment leverage is not in retrieval algorithms but in (a) corpus-quality discipline at ingest and (b) affordance/disclosure design at the surface. Engineering effort spent optimising vector indices past 50ms p50 is misallocated; the same effort spent on chunk contextual augmentation (Anthropic's 35% retrieval-failure reduction before any reranking), position-aware prompt assembly (top-ranked chunks at positions 1 and 20, not the middle), and cognitive-forcing surface design has measurable correctness payoffs.

### Convergence 3 — The text-side surface is the better-evidenced design for live knowledge delivery

- **Supported by:** conversation-surface (primary), look-up-stigma, real-time-retrieval
- **Evidence strength:** Medium-high. Three peer-reviewed primary papers (Buçinca 2021, Vaccaro 2024, Wadinambiarachchi 2024) predict performance degradation from live AI suggestion in cognitive tasks for practitioners who would have outperformed the AI on their own. The text-side toolchain (Claude Code, Cursor) has converged on review-before-commit workflows that implement Buçinca's cognitive-forcing intervention at the workflow layer. The look-up-stigma evidence reinforces: the asynchronous text surface lets disclosure and verification happen without conversational-turn pressure.
- **What this means:** the default architectural prescription for a senior consultant is to invest in the asynchronous, agent-driven, reviewable text-side surface (corpus → retrieval → draft → human review → commit) and to treat the live spoken surface as an exceptional case requiring restraint, cognitive forcing at the UI level, and explicit disclosure. The Discovery architecture (Sextant's six-stage LangGraph pipeline) is already consistent with this prescription.

### Convergence 4 — Disclosure is the load-bearing professional posture

- **Supported by:** look-up-stigma (primary), conversation-surface, corpus-curation (via GDPR / legal-hold analysis)
- **Evidence strength:** High for US professional-services ethics infrastructure (NYC Bar 2025-6, ABA 512, AB 3030, AMA, two active class actions verified via secondary legal commentary). Medium for the empirical-trust dimension (Hennighausen 2025, Bao 2025 — peer-reviewed but paywalled abstracts).
- **What this means:** the professional-ethics trajectory is moving definitively against invisible retrieval and toward disclosed retrieval. Combined with the conversation-surface affordance evidence (visible retrieval read as expertise-in-action when well-formed; Fellow.ai 84% "modify what they say" finding consistent with NYC Bar's reasoning that people speak with greater care when a record is being made), the consultant's posture that survives both the HCI evidence and the professional-ethics evidence is **disclosed visible retrieval**.

### Convergence 5 — Form, not fact, determines the credibility cost of retrieval

- **Supported by:** look-up-stigma (primary), conversation-surface, real-time-retrieval (via Tier 6 "I'd want to check that against my notes")
- **Evidence strength:** Medium-high. Convergence across source-credibility (Pornpitakpan, ELM, Tormala/Petty), applied linguistics (Hyland, with genre-transfer caveat), medical-communication (Bhise; Springer 2022 systematic review; Cox et al. 2024), and the Google SRE book's degradation principles (the Tier 6 acknowledge-uncertainty output as a *legitimate* conversational move).
- **What this means:** the "let me check" move is a learnable professional-discourse pattern — implicit hedge, named verification, specific timeframe, next-step commitment — not a personality trait. This is directly relevant to the project's honesty constraint about the author's introvert starting point: the structured retrieval-pause has formulaic scaffolding that an introvert can rehearse and execute under cognitive load.

---

## Tensions Within This Domain

### Tension 1 — Affordance pulls toward invisibility; ethics and disclosure pull toward visibility

- **Conversation-surface says:** the live-AI surface affordance structurally pulls toward invisible surfacing (Cluely's auto-overlay default, Outreach Kaia's trigger-based live cards); users read on the fly, the counterparty does not see the lookup; market design pressure systematically selects against cognitive-forcing designs (Buçinca's user-satisfaction paradox).
- **Look-up-stigma says:** NYC Bar 2025-6, ABA 512, California AB 3030, AMA, and the active wiretap-statute class actions are making invisible real-time AI in client-facing professional work a deceptive-conduct, wiretap, and competence violation. The credibility-protective move is to keep AI visible and disclosed.
- **Assessment:** these are two different forces (market/UX design pressure vs. professional-ethics regulatory pressure) acting on the same surface, pulling in opposite directions. They do not contradict each other; they constitute the design space. The consistency check correctly identifies this as the domain's load-bearing productive tension. **Resolution at the synthesis level: "disclosed visible retrieval" — the senior engineer's posture is to use the spoken-surface affordance sparingly, with deliberate UI-level cognitive forcing (invocable rather than auto-surfacing), and with explicit consent and disclosure to the counterparty.** The Discovery architecture and the text-side toolchain (review-before-commit) are already designed for this resolution; the spoken-surface tooling category mostly is not.

### Tension 2 — "Real-time" denotes two different architectural targets

- **Real-time-retrieval says:** "real-time" should mean sub-50ms cache reads on 70%+ of queries via anticipatory pre-fetch (Qiu et al.'s Slow Thinker pre-fetches, 75% cache hit, 316× cache-hit speedup); the right architecture is anticipation, not live retrieval.
- **Conversation-surface says:** "real-time" denotes the live-call response window bounded by Stivers (208 ms cross-language mean), Nielsen (1 s flow threshold), and the practitioner 2-s ceiling. Cluely's claimed 300 ms transcription latency and Outreach Kaia's live battlecards are characterised as the *advertised* real-time product category.
- **Assessment:** not a contradiction; both documents are explicit about their sense. Real-time-retrieval is making an architectural critique (the latency budget should be met by anticipation); conversation-surface is describing the existing vendor product category. They are complementary: the anticipatory-pre-fetch architecture is what the live-surface product category *should* implement to meet its own latency claims honestly, and Qiu et al.'s consulting-workload generalisability gap is the obstacle to that implementation in open-ended consulting practice.

### Tension 3 — The LLM Wiki is "RAG with extra steps" vs. genuinely distinct

- **LLM-wiki-thesis says:** the synthesis-time distinction (precomputed at ingest, not at query) is real at small scale (~100 articles / ~400K words) and is the load-bearing labour-economics claim. The categorical distinctness "regresses to RAG at scale" past the index-fits-in-context threshold (~50–100K tokens / ~100–200 pages, per Atlan and Kumar converging independently). Karpathy himself recommends `qmd` (a retrieval tool) once the wiki grows.
- **Real-time-retrieval says:** treats `qmd` as a hybrid-retrieval implementation (BM25 + vector + GGUF rerank) and proceeds on that architectural premise.
- **Assessment:** not a contradiction. The synthesis-time strategy is genuinely distinct at small scale; it converges with hybrid retrieval at scale. **The synthesis carries the more durable formulation: the LLM Wiki is a *design choice about synthesis time* worth making when the corpus is small enough for the index to fit in context and query patterns are diverse enough that precomputed cross-references pay off. It is not a RAG replacement; it is a synthesis-time strategy appropriate for a specific scale range.** A multi-year consulting corpus will likely exceed that range, at which point the architecture is hybrid retrieval over a Karpathy-style raw/wiki/schema corpus, not a Wiki-only system.

### Tension 4 — Capture-maximalism vs. capture-minimal

- **Corpus-curation says:** Forte's capture-everything posture is critiqued in the PKM literature primarily as a signal-to-noise problem and is reframed in synthesis as a *legal* risk (GDPR Article 5(1)(e), FRCP Rule 26 discovery, data-breach exposure). Lee's no-capture posture is defensible as a litigation-posture strategy.
- **LLM-wiki-thesis says:** Karpathy's pattern is ingestion-maximalist on the raw tier — the wiki is fed by Slack threads, meeting transcripts, project documents, customer calls. The ingest-everything default is the pattern's design.
- **Assessment:** the tension is real but resolvable. For a research corpus (Karpathy's actual use case), ingest-maximalism is appropriate. For a consulting corpus with EU clients, regulatory-discovery exposure, or NDA-bound material, the corpus-curation prescription overrides: ingest-with-exclusion-criteria, with retention scheduling, with confidentiality compartmentation in the schema. **The synthesis prescription: the raw/wiki/schema model is sound; the ingest pipeline must include exclusion criteria from the start; the consulting overlay is non-optional, not a Karpathy-pattern extension.**

### Tension 5 — Long-context vs. retrieval as the future

- **Real-time-retrieval says (Counter-Evidence 3):** long context (Claude Sonnet 4.6 at 1M tokens, Gemini at multi-million) helps but does not replace retrieval; Databricks shows quality improves with scale but degrades on multi-needle tasks per RULER; cost economics (~$0.30/turn for cached 1M-token prompt vs ~$0.0015/turn for retrieved 5K-token chunk) favour retrieval.
- **Carried gap (gap review Priority 3):** SIGIR 2026 (arXiv 2501.01880) finds long-context "consistently outperforms RAG in almost all settings when resourced sufficiently"; ACL 2024 (arXiv 2407.16833) finds 60%+ query overlap between long-context and RAG with long-context outperforming on QA. The defence of retrieval is more contested than Counter-Evidence 3 acknowledges.
- **Assessment:** for a solo senior consultant, cost is a binding constraint. **Retrieval retains the advantage at conversation cadence on cost-per-turn economics and on multi-needle workloads.** The quality argument for retrieval is now weaker than it was twelve months earlier and should be presented as such in any narrative development of this domain. This is a "watch this space" finding, not a stable conclusion.

---

## Evidence Hierarchy

### Tier 1: Highest Confidence

- **The LLM Wiki's three-layer architecture and three operations** (raw / wiki / schema; ingest / Q&A / lint) — verbatim-verified from the Karpathy gist; cited and corroborated across 4 of 5 lenses; consistency-check confirms no quote drift across documents.
- **Karpathy's labour-economics claim** ("humans abandon wikis because the maintenance burden grows faster than the value") — verbatim-verified; the strongest non-contested claim in the entire domain.
- **Decay rates in adjacent fields** — Pew Research 2024 (38%/8% / 54% Wikipedia dead-link figures, ~1M-page empirical study, verified) and Zittrain et al. 2014 (>70% legal citation link rot, canonical study) are the most solid empirical claims in the corpus-curation lens.
- **Retrieval-stage latency is solved at personal-corpus scale** — Pinecone p50 of 45ms at 135M vectors (vendor-self-reported but published), ColBERT/ColBERTv2 component performance (peer-reviewed SIGIR 2020 / NAACL 2022), BEIR quality ordering (Thakur et al., NeurIPS 2021, independent benchmark) — all triangulate to the same conclusion.
- **Conversation-latency floor** — Stivers et al. (PNAS 2009; 208 ms cross-language mean, fully verified via PMC; cross-referenced consistently across real-time-retrieval and conversation-surface with identical figures and attribution).
- **LLM-consumer failure modes** — Lost in the Middle (Liu et al. TACL 2024; the U-shape direction and "20+ pp." magnitude robust), the Distracting Effect (Amiraz et al. arXiv 2505.06914 / ACL 2025; 6–11 pp. drop across 7 models, directly HTML-verified), RAGTruth (Niu et al. ACL 2024; 18K-example word-level hallucination corpus).
- **HCI evidence against live AI suggestion in cognitive tasks for experts** — Buçinca, Malaya, Gajos (2021 PACMHCI CSCW1), Vaccaro, Almaatouq, Malone (2024 Nature Human Behaviour, 106 experiments / 370 effect sizes, Hedges' g = -0.23), Wadinambiarachchi et al. (CHI 2024); three independent peer-reviewed primary sources converging.
- **Algorithmic surveillance changes participant behaviour** — Schlund and Zitek (2024 *Communications Psychology*, 4 experiments, ~1,200 participants; 30% vs 7% complaint rate; verified via Cornell Chronicle institutional summary).
- **Form, not fact, determines the credibility cost of visible retrieval** — Pornpitakpan 2004 (5-decade review), ELM (Petty & Cacioppo 1986), Tormala & Petty 2004, Bhise et al. 2018 (PubMed-verified pediatric vignette n=71); convergent across paradigms.
- **The US professional-ethics infrastructure is moving against invisible AI** — NYC Bar Formal Opinion 2025-6 (verified verbatim), ABA Formal Opinion 512, California AB 3030 (verified verbatim from statute), AMA augmented-intelligence framework (verified), Sharp HealthCare class action, *Washington et al. v. Sutter Health*. Multiple independent primary institutional sources moving in the same direction.

### Tier 2: Moderate Confidence

- **The LLM Wiki's categorical distinctness from RAG holds at small scale and dissolves at scale** — supported by Karpathy gist + Kumar synthesis-time critique + Atlan vendor critique + Karpathy's own `qmd` recommendation; multiple corroborating sources but the precise threshold (~50–100K tokens / ~100–200 pages) is a practitioner range, not a measured constant.
- **The PKM literature is aspirational; formal records-management is operational** — strong structural pattern across all five PKM sources (Forte, Matuschak, Milo, Appleton, Lee) and three formal-literature anchors (Dublin Core, W3C PROV-O, retention scheduling), but the prescription's implementation friction (no native PKM tool supports DC/PROV-O) is real and not resolved.
- **Anticipatory pre-fetch is the credible architectural direction for spoken-surface real-time retrieval** — Qiu et al. VoiceAgentRAG 2026 (75% cache-hit rate, 316× speedup) is directly verified, but the figures were measured on a synthetic 12-document corpus with scripted FAQ-style queries; consulting-workload generalisability is unconfirmed.
- **The text-side surface implements cognitive forcing at the workflow level** — Claude Code, Cursor, ChatGPT Codex toolchain documented across vendor + practitioner sources; the "review-before-commit pattern as Buçinca-intervention-at-workflow-layer" reading is interpretive but well-grounded.
- **Disclosed visible retrieval is the synthesis-level resolution to the affordance-ethics tension** — supported by 4 lenses (look-up-stigma + conversation-surface primary; corpus-curation and real-time-retrieval via Tier 6 graceful degradation and confidentiality compartmentation); the prescription is well-supported but no direct measurement on senior consultants on discovery calls exists.
- **Form-of-consultation patterns transfer from medicine / academic discourse to consulting** — Bhise (pediatric vignette), Hyland (written academic biology), sales-discourse patterns; convergence is strong but the discovery-call setting is not directly studied.
- **Stigma migrating, not vanishing** — supported by Pew 2025 normalisation data + NYC Bar / ABA / AMA / AB 3030 professional-ethics inversion + Slingshot 2025 concealment data + Bao 2025 disclosure-penalty conditional. The "migrating" thesis is well-supported in direction; the magnitude depends on Slingshot (single industry survey, n=500, methodology unverified).

### Tier 3: Suggestive

- **Anticipatory pre-fetch will achieve Qiu et al.'s 75% cache-hit rate in open-ended consulting conversations** — the architectural direction is well-motivated; the specific performance figure projects from a synthetic FAQ workload to unscripted consulting practice without validation. Should be presented as architectural direction, not as measured outcome.
- **Long-context replaces retrieval as a quality strategy** — arXiv 2501.01880 (SIGIR 2026) and arXiv 2407.16833 (ACL 2024) findings are real and unaddressed in the research document; the empirical balance has shifted but the cost-economics defence of retrieval remains intact for the consultant cost model.
- **The Slingshot concealment finding generalises beyond its n=500 industry survey** — the directional pattern is corroborated by Hennighausen 2025 (peer-reviewed disclosure penalty) and Almog 2025 (peer-reviewed image-concern field experiment, n=450) but the *magnitude* and *generational* claims rest on a single industry survey.
- **The Vaccaro et al. expert-vs-novice conditional applies to senior consultants on discovery calls** — Vaccaro's task-domain pattern (decision-making losses; content-creation gains) and the human-outperforms-AI conditional are well-supported in the meta-analysis; the transfer to discovery-call setting is plausible inference, not measured.
- **Read.ai's claim that recorded meetings increase participation balance (women +9%)** — vendor-affiliated research with undisclosed methodology; directionally not inconsistent with Schlund and Zitek (different participants can self-censor and speak up under the same monitoring condition); should be treated as suggestive, not load-bearing.
- **The Bao conditional binds (disclosure penalty dissolves as perceived AI capability rises)** — peer-reviewed but paywalled abstract; the Edelman 2025 data showing 49% Americans reject AI growth vs 17% embrace suggests client AI-capability perception may structurally lag, meaning the Bao conditional may be chronically unmet.

---

## Implications for the Project

For the project's audience — senior software engineers transitioning toward agent-managed consulting work — the Knowledge Front delivers six load-bearing prescriptions:

**1. Build the outbound knowledge pipeline as raw → wiki → schema, with consulting-specific extensions from day one.** Karpathy's three-layer model is the right blueprint; the consulting overlay (confidentiality compartmentation in the schema before any client material enters the raw tier; Dublin Core / PROV-O provenance metadata in YAML frontmatter; retention scheduling per content type) is non-optional. Do not retrofit access control; the markdown-folder permission model does not survive multi-client scope. Plan for ingest token cost as a real operational variable; "near-zero maintenance" refers to human labour, not API spend.

**2. Spend retrieval-engineering effort upstream and downstream of the retrieval call, not on it.** Hybrid (BM25 + dense via HNSW + RRF + cross-encoder or late-interaction rerank) is the 2026 production shape — configuration, not invention. The leverage points are (a) chunk contextual augmentation at ingest time (35% retrieval-failure reduction before any reranking, per Anthropic), (b) position-aware prompt assembly (top-ranked chunks at positions 1 and 20, not the middle, per Liu et al.), and (c) confidence-threshold filtering (a bad retrieval result is worse than no retrieval result, per the Distracting Effect). Use `qmd` for local-first deployment on client-confidential corpora; use cloud vector DBs with published latency only when client confidentiality permits.

**3. Build and exercise all six graceful-degradation tiers, especially Tier 6.** "I'd want to check that against my notes before I give you a number" is a legitimate conversational output, not a failure. The SRE-book principle ("the code path you never use is the code path that doesn't work") applies directly: the tier never exercised will fail when needed. Treat the graceful-degradation chain as a first-class operational requirement.

**4. Default to the asynchronous text-side surface; reserve the live spoken surface for exceptional use with restraint.** The peer-reviewed HCI evidence (Vaccaro 2024, Buçinca 2021, Wadinambiarachchi 2024) consistently predicts performance degradation from live AI suggestion in cognitive tasks for practitioners who would have outperformed the AI on their own. Senior consultants on discovery calls are structurally that case. The text-side toolchain (Claude Code, Cursor, ChatGPT Codex) implements Buçinca's cognitive-forcing intervention at the workflow layer (review-before-commit). The live-surface tooling category mostly does not. When live use is justified, prefer invocable-on-demand affordances (keyboard-shortcut card expansion) over automatic surfacing.

**5. Adopt disclosed visible retrieval as the professional posture.** The US professional-ethics infrastructure is moving against invisible real-time AI in client-facing work (NYC Bar 2025-6, ABA 512, AB 3030, AMA, two active wiretap class actions). The HCI evidence on cognitive overreliance argues against live AI suggestion in expert tasks. Both arguments converge on the same prescription: when live AI assistance is used, disclose it, consent it, and surface it deliberately rather than automatically. "Let me confirm that figure against your 10-K" is structurally different from invisible retrieval; the form is learnable and reduces real-time improvisation cost (relevant to the project's introvert-starting-point honesty constraint).

**6. The "let me check" move is a learnable professional-discourse pattern, not a personality trait.** Implicit hedge + named verification step + specific timeframe + next-step commitment. The pattern is documented in medicine (Bhise 2018; Springer 2022 systematic review; Cox et al. 2024), in applied linguistics (Hyland 1996, with genre caveat), and in sales discourse. The structured scaffolding is rehearsable, which is the design feature the project's audience needs.

**Cautionary corpus-quality finding for the project's own discipline:** the "Cohen-Wang" fabricated author attribution that propagated across two documents before Phase 3.5 corrected both is exactly the Known Failure Mode CLAUDE.md documents. The consistency check caught it; the correction was applied. The lesson for the project's own workflow is that cite-at-creation + cross-document consistency checking + Phase 3.5 corrections work as designed, but the failure mode is real and recurring. The Phase 4 corpus is internally consistent and primary-source-disciplined, but every downstream synthesis (cross-domain or external) should treat propagated attributions with the same scepticism this domain treated this one.

---

## Connections to Other Domains

**To Tradecraft (Domain 1):** the structured retrieval-pause is structurally related to elicitation's controlled-information-flow doctrine. The "let me check" move, well-formed, is a small-scale version of the intelligence-officer's pacing technique — buying time without surrendering the conversational floor. The Almog 2025 image-concern finding (visible AI reliance suppresses adoption because evaluators read it as judgment-competence failure) connects to the source-handling lens's posture on visible reliance on supporting infrastructure.

**To Practitioner's Craft (Domain 2):** the "what does a consultant do in real time when they recognise a retrieved answer is wrong in front of a client" question is explicitly handed off from real-time-retrieval (Q4) to this domain. The clinician's interview and investigative-journalist lenses are the destination. The Bhise 2018 finding on the form of uncertainty communication is a load-bearing input from this domain to Practitioner's Craft synthesis.

**To Recorder's Posture (Domain 3):** the legal infrastructure for disclosed-consent recording (Wiretap Act, CIPA, CMIA, two-party consent) is the same infrastructure underpinning the look-up-stigma lens's NYC Bar 2025-6 and AB 3030 analysis. The two-phase capture model (capture freely → structure later) is the structural twin of the corpus-curation ingest pipeline (raw → wiki). The anticipatory-pre-fetch architecture (Slow Thinker pre-fetches in parallel with conversation) is structurally analogous to two-phase capture; the connection is not noted in either domain's documents and is a cross-domain synthesis carry-forward. GDPR Article 5 obligations are shared territory between corpus-curation exclusion criteria and recording-law obligations.

**To The Apprenticeship (Domain 5):** the "form not fact" finding on visible retrieval directly supports Domain 5's "interpersonal craft as learned skill" thesis — the rehearsable hedge structure is the project's introvert-friendly tooling. The HCI evidence that live AI suggestion degrades senior-consultant performance reinforces Domain 5's argument that the right answer to the intake-quality problem is *better interpersonal craft at the human layer*, not more AI on the live surface. The performance-ethics lens should engage the Cluely controversy (invisible AI coaching as a performance-ethics question, not just a credibility question). The energy-management lens should engage the cognitive-load argument for structured hedge scaffolding (formulaic patterns reduce the improvisational cost that bites introverts hardest in real-time exchange).

**To Sextant's Discovery process:** all five lenses position Discovery (the six-stage LangGraph-backed pipeline at `/home/ubuntu/sextant/docs/superpowers/PROGRAM.md`) as the **asynchronous destination of the inbound flow**. The Knowledge Front investigates the **outbound flow** — what flows back into the conversation as it happens. The two flows meet at the conversation surface. The text-side / review-before-commit / disclosed-visible-retrieval prescriptions are all already consistent with Discovery's architecture; the look-up-stigma lens is a defence of that architectural choice, not a critique.

---

## What This Domain Cannot Tell You

**Empirical gaps the research could not close:**

- **Direct measurement on the target use case.** No primary study measures live AI assistance on senior-consultant discovery calls. The Vaccaro / Buçinca / Wadinambiarachchi findings transfer plausibly but the transfer is inference, not measurement. The same applies to the Bhise / Hyland / sales-discourse findings on the form of consultation: all from adjacent settings (vignettes, written academic text, email experiments, persuasion labs).
- **The counterparty / client experience of bot-attended consulting meetings.** This is the most consequential missing perspective for the project's intake-quality thesis. Schlund and Zitek provides the empirical anchor on algorithmic-vs-human surveillance broadly; the discovery-call-specific intake-quality implication is plausible inference, not measurement.
- **The large-firm consulting KM reference class** (McKinsey case-sanitisation, Bain end-of-engagement knowledge-broker, Hansen/Nohria/Tierney 1999). 30 years of incentive-aligned practice on what goes into a consulting corpus and what gets excluded; entirely absent from the corpus-curation research. Would either confirm or contradict the records-management prescription.
- **The Mehul Gupta non-vendor critique of the LLM Wiki** ("organized, persistent mistakes" + Wikipedia-format epistemic-overconfidence point). The sharper version of the Atlan and Kumar critiques; its absence means the error-propagation counter-evidence leans more heavily on vendor sourcing than necessary.
- **The Streaming RAG architectural option** (arXiv 2510.02044, arXiv 2501.14101). The third path between live post-utterance retrieval and anticipatory pre-fetch; absent from real-time-retrieval's degradation ladder.
- **The Almog 2025 employer-evaluation finding** (visible AI reliance suppresses AI adoption due to image concerns, even in pro-AI evaluator conditions). The strongest 2025 peer-reviewed evidence on the visible-retrieval-normalising question; unincorporated in the look-up-stigma research document.
- **The international professional-ethics dimension.** EU AI Act (in force August 2024; transparency obligations August 2026), SRA (UK) AI guidance, pan-national consulting-ethics frameworks; the entire ethics-codes analysis is US-only.
- **The Sequoia Ascent 2026 bearblog material** ("you can outsource your thinking, but you can't outsource your understanding"). Karpathy's most direct primary-source statement on the build-incentive change; post-dates the research document's date.
- **Whether the Slingshot Gen Z concealment finding is robust** at population scale. Single industry survey (n=500, methodology unverified). The "stigma migrating not vanishing" thesis depends substantially on this finding.
- **Whether the Bao conditional binds in practice.** The disclosure penalty diminishing as perceived AI capability rises is the trajectory claim; the Edelman 2025 data suggests perception may structurally lag, meaning the conditional may be chronically unmet.

**Methodological boundaries:**

- **Vendor sourcing dominates the production-numbers evidence.** Anthropic, Pinecone, Vespa, Outreach, Cluely, Fellow.ai, Read.ai — the most specific latency, accuracy, and behaviour-modification figures are vendor-self-reported. BEIR and peer-reviewed HCI corroborate the architectural ordering and behavioural directions but not the specific percentages. The discipline of vendor-content flagging is consistent across the corpus; the limitation on what those numbers warrant is structural.
- **The Karpathy gist is a single point of failure for Karpathy claims** (cited in 4 of 5 documents). Mitigation: llm-wiki-thesis owns the gist verification via raw-URL retrieval; downstream documents cross-reference rather than re-extract. Any error in the gist content would propagate.
- **The 2026 meeting-copilot product market is moving quarterly.** The conversation-surface product survey is bounded to published state as of May 2026 and should read as a category survey, not a current-state product survey.
- **The professional-ethics trajectory is fast-moving and preliminary.** NYC Bar 2025-6, the Sharp class action, and *Washington et al. v. Sutter Health* are all dated within the last 18 months. The litigation record will evolve.

**Where the reader should be sceptical of our conclusions:**

- Any projection from Qiu et al.'s 75% cache-hit rate to open-ended consulting conversations is unvalidated extrapolation from a scripted FAQ workload.
- Any inference from the HCI overreliance literature to the senior-consultant-on-a-discovery-call setting is plausible transfer, not measurement.
- Any operational prescription on the form of the "let me check" move is inference from adjacent professional contexts (medicine, written academic discourse, sales) to spoken consulting practice.
- Any claim about the *magnitude* of the concealment phenomenon rests primarily on a single n=500 industry survey.
- The "disclosed visible retrieval" synthesis prescription is the best resolution of the affordance-ethics tension that the evidence supports; it is not directly measured against alternative prescriptions in any study.
