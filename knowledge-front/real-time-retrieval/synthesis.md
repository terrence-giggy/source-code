# The Knowledge Front: Real-Time Retrieval: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed. Phase 3.5 corrections applied to the research document (RAGTruth author list, Amiraz et al. attribution, Sonnet 4.6 date, Vespa confidence tag, model count, RULER author list, latency-binding-constraint precision, anticipatory-retrieval workload caveat).

---

## Key Findings

### Guiding Question 1 — What latency budgets are operative during live conversation?

The research identifies three distinct latency traditions that must be stacked, not chosen between. Stivers et al. (PNAS 2009, verified via PMC full-text) provides the empirical floor for spoken dialogue: a cross-language mean response gap of 208 ms, with language-specific medians ranging from 0 ms (English, Japanese) to 300 ms (Danish). The HCI tradition, running from Miller (AFIPS 1968) through Nielsen's NN/g codification, gives the 0.1 s / 1 s / 10 s threshold ladder — the 1-s threshold being the operative bound for preserving the user's "flow of thought." Skantze et al. (arXiv 2404.16053, 2024) extends the Stivers work with an English-specific mean of 239 ms and a standard deviation of 519 ms, establishing the operational band (-280 ms to +758 ms from utterance completion) within which natural responses fall.

The lens README's "sub-2-s conversation threshold" is a practitioner extrapolation — not a directly measured HCI constant — constructed from the 1-s Miller ceiling and the ~500-ms upper bound of natural conversational gaps. This is appropriately flagged in the research document as a project-level extrapolation. The practically operative framing for a senior consultant: retrieval-plus-generation must complete within 1–2 s when the conversation is fluid, and within 2–4 s when the consultant can fill the gap with conversational scaffolding. The 10-s outer boundary is where client attention disengages.

**Confidence: High** — the HCI and spoken-dialogue primary sources are well-verified. The 2-s practitioner threshold is a reasonable extrapolation but not empirically grounded as stated.

### Guiding Question 2 — What hybrid retrieval architectures achieve those budgets in 2026?

The 2026 production retrieval stack is settled. The research document characterises it as: BM25 (lexical, fast, robust on out-of-domain vocabulary) + dense embeddings via HNSW index (semantic, sensitive to distribution) + Reciprocal Rank Fusion (RRF, the canonical fusion algorithm from Cormack et al., SIGIR 2009) + cross-encoder or late-interaction reranking. The BEIR benchmark (Thakur et al., NeurIPS 2021) provides independent corroboration of the quality ordering: BM25 → hybrid → hybrid + rerank, with reranking and late-interaction achieving the best zero-shot performance at the highest compute cost.

Anthropic's "Contextual Retrieval" engineering blog (verified, vendor content) provides the most specific published numbers: hybrid + reranking reduces top-20 retrieval failure from 5.7% to 1.9% — a 67% reduction. Hybrid alone achieves 49% reduction. Contextual embeddings alone (chunk-specific context prepended before embedding) achieve 35%. The architecture is corroborated independently by the BEIR quality ordering, even though the specific percentages are Anthropic's own corpus measurements.

ColBERT (Khattab & Zaharia, SIGIR 2020) and ColBERTv2 (Santhanam et al., NAACL 2022) represent the Pareto improvement: late-interaction models are two orders of magnitude faster than BERT cross-encoders with four orders of magnitude fewer FLOPs, while remaining competitive on quality. ColBERTv2 adds 6–10x space compression. For a solo consultant building a local stack without GPU infrastructure, ColBERT-class late interaction is the architecture that makes high-quality reranking under 100 ms achievable.

The retrieval-side budget math: BM25 <10 ms, HNSW dense retrieval 10–50 ms p99 at personal-corpus scale, RRF fusion ~1 ms, cross-encoder rerank 50–200 ms, late-interaction rerank ~5–20 ms. The full hybrid + rerank pipeline fits under 500 ms on commodity hardware. Pinecone's vendor-published numbers (verified from their blog) show p50 latency of 45 ms at 135M vectors, 80 ms at 480M vectors.

Karpathy's own recommended retriever — `qmd` (GitHub: tobi/qmd, verified via direct retrieval) — implements exactly this architecture: BM25 via FTS5, vector semantic search, RRF fusion, and local GGUF reranking (Qwen3-Reranker-0.6b-q8_0, ~640MB). The `qmd` README does not publish end-to-end latency benchmarks, so a consultant adopting this tool has the architectural shape but not vendor-published performance guarantees.

**Confidence: High** — the component-level claims are well-verified against peer-reviewed primary sources and the BEIR benchmark. The Anthropic production numbers are vendor-self-reported and appropriately flagged.

### Guiding Question 3 — What does the evidence say about retrieval relevance under conversation-speed pressure?

The evidence is more nuanced than a simple speed-vs-relevance trade-off. Three findings are well-supported:

**BM25 is a hard baseline and the "dense always wins" claim is overstated out-of-domain.** The BEIR result — BM25 matches or beats single-encoder dense retrievers in zero-shot settings across 18 diverse datasets — has direct implications for a consultant whose corpus contains technical jargon, engagement-specific vocabulary, and client names that a general-purpose embedding model may handle poorly. Hybrid retrieval, where BM25 picks up exact-phrase matches that embeddings miss, is not just an optimisation; it is often essential for domain-specific corpora.

**Cross-encoder reranking is the single most reliable relevance improvement, at predictable cost.** The Anthropic 67% failure-rate reduction (vs. 49% hybrid without rerank) is consistent with BEIR's quality ordering. The cost is real — tens to a few hundred milliseconds per 150-candidate rerank pass — but the relevance gain is large enough that production systems converge on it. This is not a vendor-specific finding; BEIR and the Nogueira & Cho (arXiv 1901.04085) BERT reranking paper both support the ordering.

**Speed-relevance trade-offs in 2026 are mostly architecture failures, not fundamental limits.** The document's framing — that the relevance-vs-speed trade-off is largely an artefact of under-investment in chunking, contextual augmentation, or rerank quality — is well-supported by the BEIR benchmark ordering and the Anthropic contextual-chunk contribution (35% improvement from augmentation alone, before any reranking). A consultant who chunks naively and embeds without context is leaving substantial relevance on the table, and the speed savings from skipping rerank are not worth the precision loss.

**Confidence: High** — finding 1 and 2 are well-grounded in peer-reviewed primary sources. Finding 3 is interpretive but supported by the Anthropic and BEIR evidence.

### Guiding Question 4 — How is "the cost of being confidently wrong fast" handled?

The research document identifies four failure modes of the consuming LLM, not the retriever, as the binding constraint in 2026:

**Lost in the Middle (Liu et al., TACL 2024):** In 20-document multi-document QA, accuracy is highest at positions 1 and 20 and lowest at position 10 — a "U-shaped" pattern with a "20+ percentage-point drop" reported in the abstract (confirmed), with position-specific percentages (~75% position 1, ~55% position 10, ~72% position 20) reported via a practitioner secondary source and not independently verified from primary paper tables. The direction and magnitude of the U-shape are robustly attested.

**The Distracting Effect (Amiraz et al., arXiv 2505.06914 / ACL 2025):** Hard distracting passages (high similarity to query, wrong answer) cause a 6–11 percentage-point accuracy drop across seven models from 3B to 70B parameters. The most distracting passage type is "modal statements" — passages that provide a wrong answer with uncertainty disclaimers. This was verified directly from the HTML version. The critical implication: a false-positive retrieval result is not neutral; it is actively harmful.

**Baseline RAG hallucination (RAGTruth, Niu et al., ACL 2024):** The existence of an 18,000-annotated-example corpus of word-level hallucinations in RAG outputs — across QA, summarisation, and data-to-text — is itself evidence that RAG systems hallucinate at a measurable rate even when retrieval succeeds. The originating Lewis et al. RAG paper (NeurIPS 2020) claimed "more factual" outputs, not hallucination elimination.

**The 2–10% failure-rate framing in the research document conflates distinct failure modes**, as the gap review correctly flags. These are not additive rates: retrieval failure (wrong chunk returned, ~2–6% at Anthropic's measured architecture), position-bias degradation (~20 pp. accuracy swing for middle-of-context chunks), and distractor-induced degradation (6–11 pp. when a high-scoring irrelevant chunk is present) compound but operate through different mechanisms.

Mitigation patterns documented: position-aware prompt assembly (top-ranked chunks at start and end of context), threshold-based retrieval filtering (returning nothing rather than a low-confidence result), chunk citation in answers (enabling faithfulness checking), and reranking as the primary retrieval-side intervention.

The gap review (Priority 1) identifies a critical absence: the document addresses system-level failure modes but not the practitioner's human-facing question of what to do when the retrieved answer is wrong in front of a client. This is deliberately handed off to Domain 2 (Practitioner's Craft) and Domain 1 (Tradecraft). The synthesis carries this gap forward as an explicit cross-domain dependency.

**Confidence: High for the system-level failure modes** — the Amiraz et al. figures are directly verified; the Liu et al. U-shape is well-attested. **Low for the practitioner error-recovery question** — this research does not answer it.

### Guiding Question 5 — What does graceful degradation look like?

The research draws on the Google SRE book (Beyer et al., 2016, online edition, verified) to establish the degradation framework, then applies it to the six-tier retrieval degradation ladder:

- **Tier 1:** Full hybrid + contextual chunks + rerank. ~150–500 ms. Best relevance.
- **Tier 2:** Hybrid (BM25 + dense) without rerank. ~30–100 ms. Lower precision.
- **Tier 3:** Cache-first via pre-warmed semantic cache. ~1 ms. Coverage depends on prediction accuracy.
- **Tier 4:** BM25 only. ~10 ms. Loses semantic matching; high predictability.
- **Tier 5:** Parametric-only. No retrieval; LLM generation latency only; user signalled that corpus was not consulted.
- **Tier 6:** Acknowledge-not-found. "I'd want to check that against my notes before I give you a number" — a legitimate conversational output.

The SRE book's principle that "the code path you never use is the code path that (often) doesn't work" is directly applicable: a consultant who has only tested Tier 1 will find Tiers 2–5 inoperative when they are needed. Each degradation tier must be exercised regularly.

The gap review (Priority 4) identifies a third architectural path — **Streaming RAG** — absent from the research document. Stream RAG (arXiv 2510.02044) and StreamingRAG (arXiv 2501.14101) trigger retrieval queries in parallel with user speech, while the user is still talking, rather than after utterance completion. Stream RAG reports a 20% reduction in tool-use latency and up to 200% relative improvement in QA accuracy vs. no-tool baseline. This architectural option sits between live post-utterance retrieval (Tiers 1–4) and anticipatory pre-fetch (Qiu et al.), and is absent from the document's degradation ladder.

The gap review (Priority 2) also identifies that the **local/offline deployment path** — `qmd` on a laptop, GGUF reranker, no cloud vector DB — is not characterised as a distinct deployment tier despite being Karpathy's own recommendation and the appropriate choice for client-confidential corpora. This is a meaningful omission for the target reader.

**Confidence: High for the SRE-grounded degradation principles**. **Medium for the six-tier ladder** — the specific latency numbers in Tiers 1–4 are estimated from component budgets, not end-to-end benchmarks of the full stack.

---

## Cross-Cutting Patterns

### Pattern 1: Retrieval-stage latency is solved; LLM-consumer failure modes are the binding constraint

The research document's most important framing shift — corrected in Phase 3.5 to be "retrieval-stage latency" rather than "latency" — is that the architecture problem of getting relevant content under the 1-s flow threshold is largely solved at personal-corpus scale. The evidence supporting this: Pinecone p50 latency of 45 ms at 135M vectors, the component budget math placing hybrid + rerank under 500 ms, the ColBERT family delivering cross-encoder-quality reranking in 5–20 ms.

The binding constraint has shifted to what the LLM does with what it retrieves: position bias (Liu et al.), distractor degradation (Amiraz et al.), and baseline hallucination rates (RAGTruth). This pattern is consistent across the retrieval, failure-mode, and degradation sections.

- **Evidence:** Primary research document across Q2, Q3, Q4, Q5; Anthropic production numbers; BEIR benchmark ordering; Liu et al., Amiraz et al., Niu et al.
- **Confidence:** High — the individual claims are well-verified; the pattern emerges from their convergence.
- **Counter-evidence:** The long-context argument (Pattern 3 below) offers an alternative to retrieval entirely, which would reframe "LLM consumer failure modes" as a retrieval-specific problem rather than a universal one.

### Pattern 2: Anticipatory retrieval is the credible architectural direction — with a workload caveat

Qiu et al.'s VoiceAgentRAG (arXiv 2603.02206, Salesforce AI Research, 2026) demonstrates a "Fast Talker / Slow Thinker" architecture: a background agent predicts follow-up topics and pre-fetches into a FAISS-backed semantic cache; the foreground agent reads from the sub-millisecond cache. The published 75% cache-hit rate and 316× speedup on cache-hit queries are directly verified.

The critical workload caveat — applied in Phase 3.5 — is that these figures were measured on a scripted 200-query evaluation against a 12-document / 76-chunk NovaCRM knowledge base. The generalisability to open-ended consulting conversations, where the user's next question is less predictable than a scripted voice-agent FAQ, is untested. The gap review (Priority 2) identifies this as the paper's unexamined assumption: the cache-hit rate depends entirely on the Slow Thinker's prediction accuracy, which varies by conversation type and is not characterised for the consulting use case.

The architectural direction — pre-fetch rather than live retrieve — is compelling and well-motivated by the latency math. The specific benefit in open-ended consulting practice requires validation.

- **Evidence:** Qiu et al. 2026 (verified); gap review (Priority 2)
- **Confidence:** Medium — the mechanism is demonstrated in a controlled domain; generalisability is unconfirmed.
- **Counter-evidence:** Streaming RAG (arXiv 2510.02044) offers a third path that does not depend on prediction accuracy and is not acknowledged in the document.

### Pattern 3: Long-context is additive, not a replacement — but the evidence is more contested than the document acknowledges

The research document's Counter-Evidence 3 argues that long-context models (Claude Sonnet 4.6 at 1M tokens, Gemini at multi-million) help but do not replace retrieval, based on the Databricks benchmark (long context improves with scale but degrades on multi-needle tasks per RULER) and cost economics (~$0.30/turn for a cached 1M-token prompt vs. ~$0.0015/turn for a retrieved 5K-token chunk).

The gap review (Priority 3) identifies that this understates the long-context case. A January 2026 SIGIR paper (arXiv 2501.01880, "Long Context vs. RAG for LLMs") finds that "long-context LLMs consistently outperform RAG in almost all settings when resourced sufficiently." A 2024 ACL paper (arXiv 2407.16833) finds that long-context outperforms RAG in QA benchmarks and that predictions from long-context and RAG are identical for over 60% of queries. The document's defence of retrieval — cost economics and multi-needle RULER degradation — remains valid, but the empirical balance is closer to "long context wins on quality when cost is not the constraint" than Counter-Evidence 3 concedes.

The honest synthesis: for a solo senior consultant, cost is a constraint. Retrieval retains the advantage at conversation cadence on cost-per-turn economics. But the quality argument for retrieval is weaker than the document implies.

- **Evidence:** Research document Counter-Evidence 3 (Databricks, RULER); gap review (arXiv 2501.01880, arXiv 2407.16833)
- **Confidence:** Medium — the cost argument is solid; the quality argument is contested by more recent literature not addressed in the document.
- **Counter-evidence:** The long-context papers the gap review cites.

---

## Contested Findings

### Finding: "Retrieval-stage latency is no longer the binding constraint"

- **The evidence says:** At personal-corpus scale, hybrid retrieval + reranking fits well under 500 ms on commodity hardware, comfortably inside the 1-s HCI flow threshold. The retrieval stage is not the bottleneck.
- **The counter-evidence says:** This applies to *retrieval-stage* latency only. LLM generation latency — first-token latency plus generation time — adds a separate and often larger budget consumer. The document's own phrasing was corrected in Phase 3.5 to specify "retrieval-stage" because the original "latency is no longer the binding constraint" was overstated. A full pipeline including LLM generation can still breach the 2-s practitioner budget.
- **Review findings:** Gap review (Priority 5) and fact review (Claim 36 context) both flag the conflation; Phase 3.5 applied the precision correction.
- **Assessment:** The corrected claim — "retrieval-stage latency is no longer the binding constraint; the binding constraint has shifted to LLM generation latency and LLM failure modes" — is well-supported. The original unqualified form was an overstatement.

### Finding: Qiu et al.'s 75% cache-hit rate represents the consulting use case

- **The evidence says:** Anticipatory pre-fetch achieves 75% cache-hit rate and 316× speedup on cache-hit queries, measured on 200 evaluation queries.
- **The counter-evidence says:** The corpus was synthetic (NovaCRM, 12 documents / 76 chunks), the workload was scripted (FAQ-style voice-agent), and the Slow Thinker's prediction accuracy in open-ended consulting conversations — where the user's next question is not scripted — is untested. Salesforce AI Research has a commercial interest in voice-AI infrastructure.
- **Review findings:** Gap review (Priority 2, 4), source review (item 21), fact review (Claim 32 context). Phase 3.5 applied the workload caveat to Counter-Evidence 1 and Implications 4.
- **Assessment:** The architectural direction is well-motivated; the specific performance figure should not be projected to the consulting use case without validation. The corrected document now carries the caveat. The synthesis carries it forward as an open question.

### Finding: Long context as additive resource, not retrieval replacement

- **The evidence says (document):** Databricks benchmark shows long context helps but degrades on multi-needle tasks; cost economics ($0.30/turn vs. $0.0015/turn) favour retrieval at conversation cadence.
- **The counter-evidence says (gap review):** SIGIR 2026 (arXiv 2501.01880) finds long-context consistently outperforms RAG "in almost all settings when resourced sufficiently." ACL 2024 (arXiv 2407.16833) finds 60%+ query overlap between long-context and RAG predictions, with long-context outperforming on QA benchmarks.
- **Review findings:** Gap review (Priority 3) — not addressed in Phase 3.5 because it required new web research. Remains an unresolved gap in the document.
- **Assessment:** The cost argument for retrieval is solid and independently verifiable. The quality argument is genuinely contested by recent literature. The synthesis should present retrieval's advantage as primarily economic and multi-needle, not universal.

---

## Actionable Takeaways

For a senior engineer building an LLM Wiki for live consulting use:

1. **The hybrid retrieval stack is not optional and not complex.** BM25 + dense embeddings (HNSW) + RRF + cross-encoder or late-interaction rerank is the 2026 production shape, corroborated by BEIR, Anthropic, and Karpathy's own tool choice. The engineering is configuration, not invention. Use `qmd` for local-first deployment on client-confidential corpora; use Pinecone/Vespa/Qdrant for cloud deployment with published latency guarantees.

2. **Chunk contextual augmentation is high-leverage and often overlooked.** Prepending 50–100 tokens of chunk-specific context before embedding — not just the chunk text itself — delivers a 35% reduction in retrieval failure on Anthropic's measured corpus, before any reranking. This is the single cheapest improvement relative to its impact.

3. **Put your best-retrieved chunks at positions 1 and 20 in the assembled context, not the middle.** The "Lost in the Middle" U-shape is robust across multiple models and contexts. The architecture of prompt assembly matters as much as the architecture of retrieval.

4. **A bad retrieval result is worse than no retrieval result.** The Distracting Effect's 6–11 percentage-point degradation from a plausible-looking wrong chunk means retrieval threshold filtering — returning nothing below a confidence cutoff — is a correctness intervention, not just a latency optimisation.

5. **Build and exercise all six degradation tiers, not just Tier 1.** The SRE-book principle is directly applicable: the degradation tier you never test is the one that fails when you need it. Tier 6 — "I'd want to check that against my notes" — is a legitimate consulting output and should be built into the conversational pattern.

6. **Anticipatory pre-fetch is the right architectural ambition; the specific Qiu et al. cache-hit numbers should not be assumed for unscripted consulting conversations.** The direction (pre-warm the cache with predicted follow-ups) is well-motivated; the benefit in open-ended practice requires validation.

7. **Use prompt caching for the wiki schema.** Anthropic's verified numbers: a cached 100K-token prompt reduces TTFT from 11.5 s to 2.4 s (−79%). The second-turn latency budget becomes much more achievable when the system prompt is cached. This is operational today.

8. **Long-context models are a tool for read-once research questions, not a replacement for retrieval at conversation cadence.** The cost economics ($0.30/turn vs. $0.0015/turn) and the multi-needle RULER degradation both point at retrieval-then-context for repeated queries. But be aware that the quality case for retrieval is more contested than it was twelve months ago.

---

## Evidence Quality Assessment

**Strongest evidence areas:**
- Turn-taking latency thresholds — Stivers et al. PNAS 2009 is directly verified from PMC full-text; all quantitative figures confirmed verbatim.
- Retrieval component claims — DPR 9–19%, ColBERT 2×/4× orders of magnitude, ColBERTv2 6–10×, Nogueira 27% MRR@10, BEIR abstract — all verified against peer-reviewed primary sources.
- Anthropic Contextual Retrieval numbers (35%/49%/67%) — verified against the Anthropic blog post; vendor-self-reported but on an independently corroborated architecture.
- Qiu et al. VoiceAgentRAG figures (75%/79%/316×/16.5s) — all verified verbatim from the HTML version.
- Google SRE book graceful-degradation quotes — all verified from the free online edition.
- Anthropic prompt-caching figures — all verified verbatim.

**Weakest evidence areas:**
- Lost in the Middle position-by-position accuracy percentages (75%/55%/72%) — taken from a practitioner secondary source (morphllm.com); the "20+ percentage-point drop" characterisation is confirmed from the primary paper's text, but the specific position values are not independently verified from primary tables.
- Vespa "sub-millisecond latency at any scale" — downgraded in Phase 3.5 to [reported — vendor content]; the specific phrase was not confirmed via direct retrieval.
- Retrieval component budget estimates for personal-corpus hardware (BM25 <10 ms, rerank 50–200 ms) — [unverified] as labelled; consistent with orders of magnitude from the literature but no primary benchmark for this specific corpus size.
- Long-context counter-evidence — the SIGIR 2026 paper (arXiv 2501.01880) flagged by the gap review is not engaged in the document; the balance of the long-context evidence is understated.
- Dynamic alpha / per-query adaptive fusion — entirely absent from the document; 2026 practitioner frontier not characterised.

**What we don't know:**
- The cache-hit rate of anticipatory retrieval in open-ended consulting conversations (vs. scripted voice-agent workloads).
- What practitioner error-recovery looks like in real time when a retrieval-augmented answer is wrong in front of a client. (Explicitly handed off to Domain 2.)
- The specific latency profile of a full end-to-end pipeline (retrieval + generation) on the hardware a solo consultant actually uses.
- How corpus-security / prompt-injection risk applies to professional cloud RAG deployments of client-confidential engagement notes. (Flagged for Corpus Curation cross-reference.)
- The third architectural path — Streaming RAG — and its implications for a consultant using voice-forward workflow.

---

## Sources of Uncertainty

1. **The Qiu et al. workload-specificity problem is unresolved.** The 75% cache-hit figure is the strongest published evidence for anticipatory retrieval as an architecture, but it was measured on a synthetic 12-document corpus with scripted queries. Any synthesis that projects this to consulting use is making an unvalidated assumption.

2. **The long-context debate is live and the most recent literature was not engaged in the document.** The SIGIR 2026 / arXiv 2501.01880 finding — that long-context consistently outperforms RAG when resourced sufficiently — represents a shift in the balance of evidence that Counter-Evidence 3 does not acknowledge. The document's conclusion ("long context is additive, not a replacement") is defensible on cost grounds but not on quality grounds.

3. **The primary PDF retrieval failures create irreducible uncertainty on several key figures.** Miller 1968, Card et al. 1991, Liu et al. 2024, BEIR full nDCG@10 tables, Lewis et al. 2020, and Heldner & Edlund 2010 all returned corrupted binary content to WebFetch. The threshold values and qualitative findings are reliably reported via secondary sources and abstracts, but the position-by-position Lost in the Middle figures and BEIR nDCG table rankings have not been independently verified from primary paper tables.

4. **Vendor content dominates the production numbers.** The most specific latency and accuracy figures — Anthropic (35%/49%/67%, prompt-caching), Pinecone (p50/p99 at scale) — are self-reported by vendors on their own corpora. BEIR provides independent corroboration of the architectural ordering but not of the specific percentages.

5. **The 2-s practitioner threshold is a project extrapolation.** No HCI primary source measures this threshold for spoken consulting conversations specifically. It is a reasonable working target, but it is not a measurement.

---

## Bridges to Adjacent Lenses

**To Conversation Surface (Lens 4):** Real-time retrieval is only meaningful if it surfaces in the conversation. The Conversation Surface lens investigates the meeting-copilot and sales-engineering tooling layer — which almost certainly uses streaming retrieval (Gap 5: Stream RAG) rather than the post-utterance live retrieval the degradation ladder models. The latency and failure-mode findings here feed directly into how those surface products should be evaluated.

**To Corpus Curation (Lens 2):** Retrieval operates over a curated corpus; the quality of retrieval is bounded by the quality of what was ingested. The contextual augmentation pattern (prepending chunk-specific context before embedding) is a curation-time decision, not a retrieval-time decision. The corpus-security gap (prompt-injection / exfiltration risk) identified in the gap review is a concern that belongs in both lenses and should be cross-referenced in the Corpus Curation document's exclusion-criteria section.

**To Domain 2 (Practitioner's Craft):** The "confidently wrong fast" failure mode has a system side (covered here) and a practitioner side (not covered here). What does a consultant do in real time when they recognise a retrieved answer is wrong in front of a client? The Practitioner's Craft domain's clinician's interview and investigative-journalist lenses address real-time error acknowledgment and recovery. This is the explicit cross-domain dependency this lens generates.

**To Domain 3 (The Recorder's Posture):** The anticipatory-retrieval pattern (Slow Thinker predicting and pre-fetching in parallel with the live conversation) is structurally analogous to Domain 3 Lens 4's two-phase capture model ("capture now, structure later"). The connection is not noted in either document and should be carried into the cross-domain synthesis.
