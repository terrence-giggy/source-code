# Fact Review: The Knowledge Front: Real-Time Retrieval: Latency budgets and 2026 hybrid-retrieval architectures for conversation-speed augmentation

**Reviewed:** 2026-05-22
**Original document:** knowledge-front/real-time-retrieval/2026-05-22-latency-and-hybrid-retrieval.md
**Claims audited:** 47
**Verified accurate:** 38
**Minor issues:** 5
**Major issues:** 4

---

## Summary

This is a technically rigorous document with an overall high fact-accuracy rate. The quantitative claims that were directly verifiable against primary sources (Stivers 208 ms, Anthropic 35%/49%/67%, Qiu et al. 75%/316×, SRE book quotes, Anthropic prompt-caching figures, Pinecone latency numbers, ColBERT FLOPs claims, Nogueira MRR figures, DPR 9–19%, BEIR abstract) all check out. The four major issues are: (1) the RAGTruth paper carries a completely fabricated author list — a textbook AI hallucination failure mode; (2) the "Distracting Effect" paper is systematically misattributed to "Cohen-Wang et al." when the correct first author is Chen Amiraz; (3) the Claude Sonnet 4.6 announcement is misdated as "13 March 2026" when the actual date is February 17, 2026; and (4) the Vespa "sub-millisecond latency" claim is tagged [verified] but was not verifiable from the cited page. None of these errors affects the document's main architectural or latency findings, but two of them (RAGTruth author list, Distracting Effect attribution) are exactly the wrong-author-attribution failure mode flagged in CLAUDE.md's Known Failure Modes section. The position-by-position "Lost in the Middle" figures (75%/55%/72%) from the secondary morphllm.com source are consistent with what can be extracted from the primary paper's text, though the exact values remain unverified from the primary PDF.

---

## Claim-by-Claim Audit

### Claim 1
- **Text:** "cross-language mean response gap of 208 ms between speakers"
- **Cited source:** Stivers et al., PNAS 2009 (PMC mirror)
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** PMC full-text confirms "The mean response offset for the full dataset is +208 ms." The tag is correct.

### Claim 2
- **Text:** "language-specific means falling 'within ≈250 ms either side of this cross-language mean'"
- **Cited source:** Stivers et al., PNAS 2009
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** PMC text confirmed verbatim: means fall "within ≈250 ms either side of this cross-language mean."

### Claim 3
- **Text:** "Median gap values range from '0 ms (English, Japanese, Tzeltal, and Yélî-Dnye) to +300 ms (Danish, ‡Ākhoe Hai‖om, Lao)'"
- **Cited source:** Stivers et al., PNAS 2009
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** PMC text confirmed: medians range from 0 ms for English/Japanese/Tzeltal/Yélî-Dnye to +300 ms for Danish/‡Ākhoe Hai‖om/Lao. Exact match.

### Claim 4
- **Text:** "350 consecutive questions across 5–17 separate interactions (101 conversations in the total dataset)"
- **Cited source:** Stivers et al., PNAS 2009
- **Confidence tag:** [verified]
- **Verdict:** Accurate with a minor precision note
- **Detail:** The PMC text states "Each contributor identified 350 consecutive questions across 5–17 separate interactions" — 350 is a per-contributor target, not an absolute dataset total. The "101 conversations" figure is confirmed from the total dataset description. The document presents this accurately.

### Claim 5
- **Text:** "on average in English there is a 239 msec delay … with one standard deviation being 519 milliseconds"
- **Cited source:** Skantze et al., arXiv 2404.16053, 2024
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** arXiv HTML version confirms the 239 ms English-specific figure and 519 ms standard deviation verbatim, citing Stivers et al. 2009.

### Claim 6
- **Text:** "practical range where responses typically fall between approximately -280 and +758 milliseconds from utterance completion"
- **Cited source:** Skantze et al., arXiv 2404.16053
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** This is a correct arithmetic derivation from 239 ms ± 519 ms (239 − 519 = −280; 239 + 519 = 758). Confirmed from the arXiv HTML.

### Claim 7
- **Text:** "0.1 second is about the limit for having the user feel that the system is reacting instantaneously … 1.0 second is about the limit for the user's flow of thought to stay uninterrupted … 10 seconds is about the limit for keeping the user's attention focused on the dialogue"
- **Cited source:** Nielsen, NN/g article (attributing to Miller 1968 and Card et al. 1991)
- **Confidence tag:** [reported — bibliographic record verified; PDF not directly retrievable]
- **Verdict:** Accurate
- **Detail:** All three threshold descriptions confirmed verbatim from NN/g. Miller 1968 original paper's existence confirmed at ACM. Nielsen explicitly attributes all three thresholds to Miller (1968) and Card et al. (1991), consistent with the document's handling.

### Claim 8
- **Text:** "voice AI should respond within roughly 300 ms to feel natural. AssemblyAI's piece states 'users expect a response within 300 milliseconds — the natural pause length in human conversation'"
- **Cited source:** AssemblyAI, "The 300ms rule"
- **Confidence tag:** [reported — vendor content; the piece cites no primary source for the 300 ms figure]
- **Verdict:** Accurate
- **Detail:** AssemblyAI article confirmed to contain that exact statement. Article confirmed to cite no primary source for the figure. Confidence tag correctly reflects this.

### Claim 9
- **Text:** "DPR's contribution was showing that a dual-encoder dense retriever could outperform BM25 by 9-19% absolute on top-20 passage retrieval accuracy for open-domain QA"
- **Cited source:** Karpukhin et al., EMNLP 2020
- **Confidence tag:** [verified — bibliographic record]
- **Verdict:** Accurate
- **Detail:** ACL Anthology confirms the abstract reads "outperforms a strong Lucene-BM25 system greatly by 9%-19% absolute in terms of top-20 passage retrieval accuracy." The document's claim matches verbatim including the "absolute" qualifier.

### Claim 10
- **Text:** "ColBERT executes 'two orders-of-magnitude faster and requires four orders-of-magnitude fewer FLOPs per query' than the BERT cross-encoder baseline"
- **Cited source:** Khattab & Zaharia, SIGIR 2020 (arXiv 2004.12832)
- **Confidence tag:** [reported — figure from the SIGIR paper abstract]
- **Verdict:** Accurate with minor framing note
- **Detail:** Abstract confirmed verbatim: "executing two orders-of-magnitude faster and requiring four orders-of-magnitude fewer FLOPs per query." However, the abstract says "compared to existing BERT-based models" (broader category), not specifically "the BERT cross-encoder baseline" as the document states. This is a slight narrowing of the comparison class, but not a material error since cross-encoders are the most common BERT-based ranking model being compared. The confidence tag [reported] is conservative given that the abstract text was directly retrievable.

### Claim 11
- **Text:** "ColBERTv2 retains this advantage while reducing the index's space footprint by '6–10×'"
- **Cited source:** Santhanam et al., NAACL 2022
- **Confidence tag:** [verified — abstract claim]
- **Verdict:** Accurate
- **Detail:** Abstract confirmed verbatim: "reducing the space footprint of late interaction models by 6–10x."

### Claim 12
- **Text:** "BM25 is a robust baseline and re-ranking and late-interaction-based models on average achieve the best zero-shot performances, however at high computational costs, while dense and sparse-retrieval models are computationally more efficient but often underperform"
- **Cited source:** Thakur et al., BEIR, NeurIPS 2021 (arXiv 2104.08663)
- **Confidence tag:** [verified — abstract text retrieved]
- **Verdict:** Accurate
- **Detail:** Abstract confirmed verbatim match. Note: the abstract says "re-ranking and late-interaction-based models on average achieve the best zero-shot performances, however, at high computational costs" (with a comma before "at") — the document omits the comma but preserves the meaning exactly.

### Claim 13
- **Text:** "Contextual Embeddings alone: top-20-chunk retrieval failure rate reduced 'by 35%' (5.7% → 3.7%)"
- **Cited source:** Anthropic, "Introducing Contextual Retrieval"
- **Confidence tag:** [verified — Anthropic vendor content]
- **Verdict:** Accurate
- **Detail:** Anthropic blog confirmed: 5.7% → 3.7% = 35% reduction. All three figures match exactly.

### Claim 14
- **Text:** "Contextual Embeddings + Contextual BM25 (hybrid): top-20 failure rate reduced 'by 49%' (5.7% → 2.9%)"
- **Cited source:** Anthropic, "Introducing Contextual Retrieval"
- **Confidence tag:** [verified — vendor content]
- **Verdict:** Accurate
- **Detail:** Confirmed from Anthropic blog verbatim.

### Claim 15
- **Text:** "Hybrid + reranking: top-20 failure rate reduced 'by 67%' (5.7% → 1.9%)"
- **Cited source:** Anthropic, "Introducing Contextual Retrieval"
- **Confidence tag:** [verified — vendor content]
- **Verdict:** Accurate
- **Detail:** Confirmed from Anthropic blog verbatim. Reranking model used was Cohere's (confirmed from blog; document notes "the comparison is vendor-to-vendor" — accurate).

### Claim 16
- **Text:** "The qmd README describes the architecture in production terms: 'QMD combines BM25 full-text search, vector semantic search, and LLM re-ranking — all running locally'"
- **Cited source:** qmd GitHub README
- **Confidence tag:** [verified — direct README retrieval]
- **Verdict:** Accurate
- **Detail:** README confirmed via gh CLI: BM25 (FTS5), vector search, LLM reranking (Qwen3-Reranker-0.6b-q8_0, ~640MB), RRF fusion, MCP server tools — all confirmed.

### Claim 17
- **Text:** "The qmd README does not publish end-to-end latency numbers — it mentions a '~1s penalty' for model reload in HTTP transport mode"
- **Cited source:** qmd GitHub README
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed from README: the ~1s penalty for HTTP transport mode is documented. No end-to-end benchmark figures published in the README.

### Claim 18
- **Text:** "Pinecone: 135M-vector index: 'sustain 600 QPS with a P50 latency of 45ms and a P99 of 96ms in production'"
- **Cited source:** Pinecone, "Dedicated Read Nodes" blog
- **Confidence tag:** [verified — direct retrieval of the Pinecone blog post]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from the Pinecone blog.

### Claim 19
- **Text:** "480M-vector index: 'P50 latency of 80ms and a P99 of 170ms at 380 QPS'"
- **Cited source:** Pinecone, "Dedicated Read Nodes" blog
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 20
- **Text:** "1.4B-vector index, filtered: '5.7k QPS at 26ms p50 and 60ms p99'"
- **Cited source:** Pinecone, "Dedicated Read Nodes" blog
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 21
- **Text:** "Pinecone docs establish a target metric of 'p90 latency < 100ms' at 10M vectors / 1024 dimensions"
- **Cited source:** Pinecone docs, "test at scale"
- **Confidence tag:** [verified — direct retrieval — vendor content]
- **Verdict:** Accurate
- **Detail:** Pinecone docs confirmed: "Query latency target: p90 latency < 100ms" at 10M vectors / 1024 dimensions.

### Claim 22
- **Text:** "Vespa's published architectural claim is 'sub-millisecond latency at any scale by running vector search, filtering, scoring, and model inference where the data lives: on content nodes'"
- **Cited source:** Vespa.ai, "Performance Benchmarks"
- **Confidence tag:** [verified — direct retrieval — vendor content; specific p50/p99 numbers are referenced as downloadable PDFs rather than inline figures, so the 'sub-millisecond' claim is reported but not independently verified for this document]
- **Verdict:** Minor Issue — confidence tag mismatch
- **Detail:** The document uses [verified — direct retrieval — vendor content] but then immediately qualifies with "reported but not independently verified." This is internally contradictory. Direct retrieval of the Vespa benchmarks page did not find the exact phrase "sub-millisecond latency at any scale" — the page makes general performance claims but specific metrics are in gated downloadable PDFs. The tag should be [reported — vendor content] throughout, not [verified — direct retrieval].

### Claim 23
- **Text:** "in a 20-document multi-document QA task, model accuracy is highest when the answer is in document 1 or document 20 and lowest when the answer is in document 10. Specific figures … position 1 accuracy ~75%, position 10 ~55%, position 20 ~72% — a '20+ percentage-point drop'"
- **Cited source:** morphllm.com secondary summary of Liu et al. TACL 2024
- **Confidence tag:** [reported — these specific position-by-position percentages are quoted from a secondary practitioner summary; the original Liu et al. PDF was binary-corrupted to WebFetch for this document]
- **Verdict:** Minor Issue — figures approximate; direction confirmed
- **Detail:** The morphllm.com source does contain these three figures (~75% / ~55% / ~72%). The Liu et al. arXiv HTML version (2307.03172v1) confirms the U-shape qualitatively — "GPT-3.5-Turbo's multi-document QA performance can drop by more than 20%—at its nadir, performance in 20- and 30-document settings is lower than performance without any input documents (i.e., closed-book performance; 56.1%)." Web search found the position-10 figure for GPT-3.5-Turbo specifically is approximately 52.9%, not 55%. The ~75% / ~72% endpoint figures are directionally consistent with the paper. The "~55%" in the document is close but may be rounded from the actual GPT-3.5-Turbo nadir of ~52.9%. The confidence tag [reported] is correct and the document is appropriately transparent about the secondary-source provenance. The "20+ percentage-point drop" framing is accurate regardless: the paper itself states a "more than 20%" drop for GPT-3.5-Turbo.
- **Cross-reference:** arXiv HTML 2307.03172v1 confirms the qualitative U-shape and "more than 20%" claim directly.

### Claim 24
- **Text:** "Models tested in the paper include GPT-3.5 Turbo, GPT-4, Claude 1.3, MPT-30B-Instruct, and LLaMA-2 variants"
- **Cited source:** Liu et al. TACL 2024 (multiple secondary sources)
- **Confidence tag:** [verified — model list confirmed across multiple secondary sources of the Liu et al. work]
- **Verdict:** Accurate
- **Detail:** The arXiv HTML version of the paper lists these models. The document lists "LongChat-13B (16K), MPT-30B-Instruct, GPT-3.5-Turbo, GPT-3.5-Turbo (16K), Claude-1.3, Claude-1.3-100k" — these are confirmed. Note: the document also says "LLaMA-2 variants" but the arXiv HTML lists LongChat-13B rather than a LLaMA-2 model explicitly. LongChat is based on LLaMA-2, so "LLaMA-2 variants" is a reasonable characterisation but slightly imprecise.

### Claim 25
- **Text:** "Cohen-Wang et al., 'The Distracting Effect: Understanding Irrelevant Passages in RAG', arXiv 2505.06914, 2025 … the paper's central finding, verbatim: 'hard distracting passages…make the accuracy drop from 6 to 11 accuracy points, depending on the LLM'"
- **Cited source:** arXiv 2505.06914 HTML version
- **Confidence tag:** [verified — direct quote retrieved]
- **Verdict:** Major Issue — wrong author name (accurate figure)
- **Detail:** The quoted finding "hard distracting passages…make the accuracy drop from 6 to 11 accuracy points, depending on the LLM" is confirmed verbatim from the paper. The 6–11 accuracy-point figure is correct. However, the paper is systematically misattributed: the document refers to it as "Cohen-Wang et al. 2025" throughout — in the Overview, Q4, Counter-Evidence, Implications, and Sources sections. The correct first author is **Chen Amiraz**; "Cohen-Wang" does not appear in the author list (Chen Amiraz, Florin Cuconasu, Simone Filice, Zohar Karnin). This is an author attribution error, not a data error.
- **Impact on conclusions:** None — the factual claim (6–11 percentage-point degradation) is correct. Only the citation is wrong.

### Claim 26
- **Text:** "Three model scales tested showed equivalent degradation: Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B all dropped 6-11 percentage points"
- **Cited source:** arXiv 2505.06914 (Amiraz et al.)
- **Confidence tag:** [verified]
- **Verdict:** Minor Issue — understates breadth
- **Detail:** The three models cited are correct. However, the paper tested seven models total: Llama-3.2-3B, Llama-3.1-8B, Llama-3.3-70B, Falcon-3-3B, Falcon-3-7B, Qwen-2.5-3B, and Qwen-2.5-7B. The document's framing implies only three were evaluated, which understates the robustness of the finding.

### Claim 27
- **Text:** "The most distracting passage type is 'modal statements' — passages that provide a wrong answer with uncertainty disclaimers ('X may have been built via…')"
- **Cited source:** arXiv 2505.06914 (Amiraz et al.)
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed from HTML version: "passages generated by G^modal appear on average the most promising to produce distracting passages." The characterisation of modal statements as having uncertainty disclaimers is accurate.

### Claim 28
- **Text:** "RAGTruth, an 18,000-example corpus of word-level hallucination annotations in RAG outputs across QA, summarisation, and data-to-text generation"
- **Cited source:** arXiv 2401.00396, attributed to "Yuanjie Lyu, Ziqi Lin, Yuyou Niu, Jian Zhao, Yipeng Zhang, Yuxin Wang, Lei Lyu, Zhiqiang Li, Jianxin Li, Wenpeng Yin, Yanlin Wang"
- **Confidence tag:** [verified — bibliographic record retrieved via Semantic Scholar]
- **Verdict:** Major Issue — fabricated author list; corpus size minor inaccuracy
- **Detail:** (a) **Author list is completely wrong.** The correct authors are: Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang (8 authors, confirmed from both ACL Anthology and arXiv abstract). The 11-name list in the document does not belong to this paper. (b) The corpus is described as "18,000-example" — the abstract says "nearly 18,000," which is accurate enough. (c) The task coverage (QA, summarisation, data-to-text) is confirmed from the paper's description of "various domains and tasks within the standard RAG frameworks." The tasks cited cannot be fully verified from the abstract alone but are consistent with common RAGTruth descriptions. The confidence tag [verified] applies to the bibliographic record but the author list is fabricated, which is the exact "fabricated quotes / author lists" failure mode in CLAUDE.md.

### Claim 29
- **Text:** "75% overall cache hit rate (150/200 queries) and 79% on warm-cache turns (150/190, excluding cold starts)"
- **Cited source:** Qiu et al., VoiceAgentRAG, arXiv 2603.02206
- **Confidence tag:** [verified — direct quote retrieved]
- **Verdict:** Accurate
- **Detail:** Both figures confirmed verbatim from the arXiv HTML version. The warm-cache figure is "79% on warm turns (150/190, excluding cold starts)" — confirmed exactly.

### Claim 30
- **Text:** "316× retrieval speedup on cache-hit queries (110ms → 0.35ms)"
- **Cited source:** Qiu et al., VoiceAgentRAG, arXiv 2603.02206
- **Confidence tag:** [verified — direct quote]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from arXiv HTML: "316×retrieval speedup on cache-hit queries (110ms →0.35ms)." Note: the 110ms is Qdrant Cloud baseline; 0.35ms is FAISS in-memory cache. These are the correct comparison points.

### Claim 31
- **Text:** "Across the 150 cache hits, a total of 16.5 seconds of retrieval latency was saved"
- **Cited source:** Qiu et al., VoiceAgentRAG, arXiv 2603.02206
- **Confidence tag:** [verified — direct quote]
- **Verdict:** Accurate
- **Detail:** Confirmed from arXiv HTML: "16.5 seconds of cumulative retrieval latency across 150 cache hits." Minor wording: document says "total of 16.5 seconds of retrieval latency was saved" vs. paper says "16.5 seconds of cumulative retrieval latency" — these are equivalent characterisations.

### Claim 32 — CONTEXT NOTE
- **Text:** Qiu et al. 2026 VoiceAgentRAG evaluation context — not stated in document
- **Cited source:** Qiu et al., arXiv 2603.02206
- **Confidence tag:** N/A — context omitted from document
- **Verdict:** Missing context (not an error in what is stated, but an omission)
- **Detail:** The evaluation used 200 queries across a synthetic "NovaCRM" knowledge base of 12 documents / 76 chunks. This is a very small, scripted, single-domain corpus. The document's Counter-Evidence section acknowledges the "workload-specific" concern but does not disclose the synthetic corpus or the 12-document scale. These details would inform the reader's calibration of the 75% cache-hit figure. The gap review (separate file) already flags this as a gap; recording here for completeness.

### Claim 33
- **Text:** "Chat with a book (100K-token cached prompt): 11.5s → 2.4s (−79% latency, −90% cost)"
- **Cited source:** Anthropic, "Prompt caching with Claude"
- **Confidence tag:** [verified — vendor]
- **Verdict:** Accurate
- **Detail:** Confirmed from claude.com/blog/prompt-caching. These are "time to first token" figures, confirmed. The document does not specify TTFT explicitly in this passage but the source does.

### Claim 34
- **Text:** "Many-shot prompting (10K-token prompt): 1.6s → 1.1s (−31% latency, −86% cost)"
- **Cited source:** Anthropic, "Prompt caching with Claude"
- **Confidence tag:** [verified — vendor]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 35
- **Text:** "Multi-turn conversation (10 turns, long system prompt): ~10s → ~2.5s (−75% latency, −53% cost)"
- **Cited source:** Anthropic, "Prompt caching with Claude"
- **Confidence tag:** [verified — vendor]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 36
- **Text:** "Claude Sonnet 4.6 … offering 1M-token context windows at standard pricing as of 13 March 2026"
- **Cited source:** Anthropic, "Introducing Claude Sonnet 4.6"
- **Confidence tag:** [verified — direct retrieval of the announcement; Vendor content]
- **Verdict:** Major Issue — wrong date; beta status omitted
- **Detail:** (a) The announcement date is **February 17, 2026**, not "13 March 2026." This is a factual error of 24 days. (b) The announcement describes the 1M token context as "in beta" — "Sonnet 4.6 also features a 1M token context window in beta." The document's phrase "at standard pricing" is technically consistent (pricing is unchanged from Sonnet 4.5, $3/$15 per million tokens), but "in beta" is a material qualifier that the document omits.

### Claim 37
- **Text:** "GPT-4o and Claude-3.5-Sonnet show 'little to no performance deterioration as context length increases' up to 64K tokens, with average-across-4-datasets accuracy scores of GPT-4o: 0.467 (4K) → 0.671 (8K) → 0.721 (16K) → 0.752 (32K) → 0.759 (64K)"
- **Cited source:** Databricks, "Long Context RAG Performance of LLMs"
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** All five GPT-4o accuracy scores (0.467, 0.671, 0.721, 0.752, 0.759) confirmed from the Databricks blog appendix table. "GPT-4-turbo after 16K, Llama-3.1-405b after 32K" degradation characterisations are consistent with the data (GPT-4-turbo begins declining at 32K; Llama-3.1-405b begins declining at 64K — the document says "after 16K" and "after 32K" respectively, which are approximately accurate but slightly earlier than the actual degradation onset).
- **Cross-reference:** Confirming note: GPT-4-turbo scores from Databricks are 0.641 at 16K → 0.623 at 32K (decline begins after 16K — matches document). Llama-3.1-405b: 0.623 at 32K → 0.594 at 64K (decline begins after 32K — matches document).

### Claim 38
- **Text:** "almost all models 'fail to maintain their performance in other tasks of RULER as input length increases' beyond their training distribution"
- **Cited source:** Hsieh et al., RULER, COLM 2024 (arXiv 2404.06654)
- **Confidence tag:** [verified — bibliographic]
- **Verdict:** Accurate
- **Detail:** RULER abstract confirmed: "almost all models exhibit large performance drops as the context length increases." The document paraphrases slightly ("fail to maintain their performance") but captures the finding accurately.

### Claim 39
- **Text:** "Nogueira & Cho's BERT cross-encoder outperformed the prior MS MARCO state of the art by 27% relative on MRR@10"
- **Cited source:** Nogueira & Cho, arXiv 1901.04085
- **Confidence tag:** [reported via Semantic Scholar abstract]
- **Verdict:** Accurate (and verifiable — confidence tag is conservative)
- **Detail:** arXiv abstract confirmed verbatim: "outperforming the previous state of the art by 27% (relative) in MRR@10." The tag [reported via Semantic Scholar] is more cautious than necessary given direct arXiv abstract access.

### Claim 40
- **Text:** "RAG models produce more specific, diverse, and factual outputs than pure parametric (in-weights-only) models — not that they eliminate hallucination"
- **Cited source:** Lewis et al., NeurIPS 2020 (arXiv 2005.11401)
- **Confidence tag:** [reported]
- **Verdict:** Accurate
- **Detail:** arXiv abstract confirmed: "generate more specific, diverse and factual language than a state-of-the-art parametric-only seq2seq baseline." The characterisation that the claim is "more factual, not hallucination-eliminated" accurately represents the abstract's framing.

### Claim 41
- **Text:** "graceful degradation as 'reduc[ing] the amount of work that needs to be performed, often decreasing the quality of responses … a search application might only search a subset of data stored in an in-memory cache rather than the full on-disk database or use a less-accurate (but faster) ranking algorithm when overloaded'"
- **Cited source:** Beyer et al., Google SRE Book
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim from the SRE book chapter.

### Claim 42
- **Text:** "'the code path you never use is the code path that (often) doesn't work'"
- **Cited source:** Beyer et al., Google SRE Book
- **Confidence tag:** [verified — direct quote]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 43
- **Text:** "'Load shedding drops some proportion of load by dropping traffic as the server approaches overload conditions'"
- **Cited source:** Beyer et al., Google SRE Book
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed verbatim.

### Claim 44
- **Text:** "a 1M-token cached prompt on Claude Sonnet 4.6 at standard pricing is $3/M input × 0.1 cache-read multiplier = $0.30 per turn for the cached portion"
- **Cited source:** Anthropic Sonnet 4.6 pricing
- **Confidence tag:** [verified — pricing from the announcement; vendor]
- **Verdict:** Accurate (math correct; standard pricing confirmed)
- **Detail:** Anthropic confirms $3/$15 per million tokens for Sonnet 4.6 (input/output). Prompt caching blog confirms the cache-read multiplier is 0.1 (10% of base input). $3 × 0.1 = $0.30 per million cached tokens. For a 1M-token prompt, that's $0.30 per turn for the cached portion. The math is correct.

### Claim 45
- **Text:** "Across a 60-minute consulting call with, say, 30 retrieval-augmented turns, that is $9 of cached input cost alone, before generation tokens"
- **Cited source:** Derived calculation
- **Confidence tag:** Implicit (no tag)
- **Verdict:** Accurate (calculation correct)
- **Detail:** 30 turns × $0.30/turn = $9.00. Arithmetic confirmed. This is a hypothetical scenario clearly labeled as such ("say, 30 retrieval-augmented turns").

### Claim 46
- **Text:** "Hybrid retrieval that surfaces a 5K-token chunk costs roughly 1/200th of that" [$9]
- **Cited source:** No source cited — implicit calculation
- **Confidence tag:** None
- **Verdict:** Minor Issue — no source, calculation is plausible but unverified
- **Detail:** 5K tokens × $3/M = $0.015 per retrieval call vs. $3.00 for a full million-token context. That's 1/200th ratio: $0.015/$3.00 = 0.005 = 1/200. The math is internally consistent if comparing retrieval-augmented (5K chunk in context) vs. full-million-token-context pass. However, this comparison conflates retrieving a chunk with the cost of a full long-context turn — a full consulting turn would also include generation tokens on top of either path. The comparison is illustrative and the 1/200th ratio is directionally correct but depends on the specific pricing assumptions and turn structure. The absence of a confidence tag is the only methodological gap.

### Claim 47
- **Text:** RULER author list given as "Cheng-Ping Hsieh, Simeng Sun, Samuel Kriman, Shantanu Acharya, Dima Rekesh, Fei Jia, Boris Ginsburg"
- **Cited source:** arXiv 2404.06654
- **Confidence tag:** [verified — bibliographic]
- **Verdict:** Minor Issue — incomplete author list
- **Detail:** The arXiv abstract lists 8 authors: Cheng-Ping Hsieh, Simeng Sun, Samuel Kriman, Shantanu Acharya, Dima Rekesh, Fei Jia, **Yang Zhang**, Boris Ginsburg. The document omits Yang Zhang from the author list, which is an incomplete attribution. Not a fabrication — the listed authors are real — but Yang Zhang is missing.

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | RAGTruth attributed to "Yuanjie Lyu et al." (11-name list) | **Major** | Completely fabricated author list; correct first author is Cheng Niu; 8 total authors | None on document conclusions; citation is fundamentally wrong and must be corrected |
| 2 | "Cohen-Wang et al. 2025" for arXiv 2505.06914 | **Major** | Wrong first-author name throughout; correct first author is Chen Amiraz; "Cohen-Wang" not in author list | None on data accuracy — the 6–11 pp. figure is correct; only the citation is wrong |
| 3 | Claude Sonnet 4.6 announcement dated "13 March 2026" | **Major** | Actual date is February 17, 2026; also the 1M context window was "in beta" at launch, not confirmed GA | Minor — date error; "in beta" qualifier is materially relevant to Counter-Evidence 3's framing |
| 4 | Vespa "sub-millisecond latency" tagged [verified — direct retrieval] | **Major** | Exact phrase not found on the cited page via direct retrieval; metrics are in gated PDFs; tag should be [reported] | Minor — does not affect the document's architectural recommendations; affects confidence-tag accuracy |
| 5 | Distracting Effect: "Three model scales tested" | Minor | Seven models were tested, not three; the three cited are correct but framing implies only three | None — the finding (6–11 pp. degradation) is correctly stated; breadth of evidence is understated |
| 6 | Lost in the Middle position 10 figure: "~55%" | Minor | Primary paper text gives GPT-3.5-Turbo nadir of ~52.9%, not 55%; document correctly uses [reported] tag from secondary source | None — directional finding and "20+ pp. drop" are accurate; the specific midpoint figure is approximate |
| 7 | RULER author list missing Yang Zhang | Minor | 8 authors total; document lists 7, omitting Yang Zhang | None on conclusions |
| 8 | ColBERT comparison "than the BERT cross-encoder baseline" | Minor | Abstract says "compared to existing BERT-based models" (broader); cross-encoder is a subset of that | None — directional claim about speed is correct |

---

## Patterns

- **Author attribution errors are the dominant failure mode.** Two of the four major issues are wrong-author-name problems: RAGTruth (fabricated 11-name list for an 8-author paper) and the Distracting Effect (non-existent "Cohen-Wang" as first author). These are exactly the "fabricated quotes / wrong author/year/venue triples" failure mode that CLAUDE.md flags as Known Failure Mode #1. Both papers' URLs and quantitative findings are correct; only the author names are wrong.
- **Confidence tags are generally used correctly and conservatively.** The one exception is the Vespa claim, which is over-tagged as [verified — direct retrieval] when the specific phrase could not be confirmed via direct retrieval.
- **No statistic inversions.** Every quantitative figure that was verifiable against a primary source matched: 208 ms, 35%/49%/67%, 75%/79%/316×/16.5s, 9–19%, 27%, 6–10×, 2× and 4× orders of magnitude. This is the most consequential category and it is clean.
- **No evidence of cherry-picking.** The document consistently hedges vendor-sourced numbers, flags secondary-source provenance, and acknowledges the Qiu et al. workload-specificity concern.
- **Errors do not favour a particular narrative.** The author-name errors are attribution mistakes, not selective misrepresentation of findings. The date error (13 March vs 17 February) and the Vespa tag issue are clerical, not directional.

---

## Recommendations

### Must fix before synthesis

**1. RAGTruth author list (every occurrence)**
Replace all instances of the 11-name author list with the correct 8 authors:
> Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang

Correct all inline citations from any variant of "Lyu et al." to **"Niu et al."** The paper title, URL, and "nearly 18,000" corpus size are correct; only the author attribution needs correction.

**Affected locations:** Q4 failure mode 4 inline citation; Counter-Evidence 2 inline citation; Sources section (the long author list under "Primary research — RAG, faithfulness, failure modes").

**2. "Cohen-Wang et al." → "Amiraz et al." (every occurrence)**
Replace "Cohen-Wang et al." with **"Amiraz et al."** throughout. The correct author list is:
> Chen Amiraz, Florin Cuconasu, Simone Filice, Zohar Karnin

The paper title, URL, and all quantitative findings are correct; only the citation name needs correction.

**Affected locations:** Overview last sentence; Q4 failure mode 2 heading and body; Counter-Evidence 2 inline citation; Implications 3 implicit reference; Sources section (update the citation line with correct author names).

**3. Claude Sonnet 4.6 announcement date**
Change "13 March 2026" to **"17 February 2026"** in all occurrences. Add a qualifier noting that the 1M context window was "in beta" at announcement:
> "Claude Sonnet 4.6 … offering 1M-token context windows (initially in beta) at standard pricing as of 17 February 2026"

**Affected locations:** Counter-Evidence 3 body text; Sources section date reference.

**4. Vespa confidence tag**
Change the Vespa claim confidence tag from [verified — direct retrieval — vendor content] to **[reported — vendor content; specific p50/p99 numbers are in downloadable PDFs not accessible via direct retrieval; the "sub-millisecond" phrase is the vendor's own framing]**.

**Affected location:** Q2 Vespa paragraph.

### Fix before publication (minor)

**5. Distracting Effect model count**
Change "Three model scales tested showed equivalent degradation: Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B" to:
> "Across seven models ranging from 3B to 70B parameters (including Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B) all dropped 6–11 percentage points"

**6. RULER author list**
Add Yang Zhang between Fei Jia and Boris Ginsburg in the Sources section author list for the RULER paper.

**7. Lost in the Middle position-10 figure**
The current [reported] tag and secondary-source footnote are appropriate. For additional accuracy, note in the text or a footnote that the GPT-3.5-Turbo nadir in the primary paper is approximately 52.9% (not 55%), and the ~55% figure is a rounded approximation from the secondary source.

**8. ColBERT comparison framing**
Change "than the BERT cross-encoder baseline" to "compared to existing BERT-based ranking models" to match the abstract's broader framing. (Very minor — does not affect conclusions.)
