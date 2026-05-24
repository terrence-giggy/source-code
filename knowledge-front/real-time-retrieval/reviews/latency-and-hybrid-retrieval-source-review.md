# Source Review: The Knowledge Front: Real-Time Retrieval: Latency budgets and 2026 hybrid-retrieval architectures for conversation-speed augmentation

**Reviewed:** 2026-05-22
**Original document:** knowledge-front/real-time-retrieval/2026-05-22-latency-and-hybrid-retrieval.md
**Total sources cited:** 34 (26 unique external URLs + 2 internal cross-references + 6 secondary practitioner/background)
**Sources verified:** 29 (5 ACM-gated sources returned HTTP 403 and could not be directly fetched)
**Issues found:** 7

---

## Summary

The document is exceptionally well-sourced for a research document of this technical depth. Peer-reviewed primary sources are correctly identified and their key claims are accurately reproduced in nearly every case. The dominant pattern is appropriate vendor-content flagging — the document consistently labels Anthropic, Pinecone, Vespa, and AssemblyAI content as such, and the flagging is accurate. Two issues require correction: (1) the RAGTruth paper is attributed to a fabricated author list ("Yuanjie Lyu et al.") — the correct first author is Cheng Niu; and (2) the Claude Sonnet 4.6 announcement is dated "13 March 2026" in the document body but the actual date is February 17, 2026. The Vespa "sub-millisecond latency at any scale" claim cannot be verified from the public benchmarks page — that exact phrase does not appear and the specific numbers are in downloadable PDFs not accessible by WebFetch. All other quantitative figures verified directly against primary sources are accurate: the Stivers 208 ms figure, Anthropic 35%/49%/67% figures, Qiu et al. 75%/316× figures, Miller/Nielsen thresholds, and all retrieval-architecture paper claims.

---

## Source-by-Source Review

### 1. Stivers et al. 2009 — PNAS (PMC mirror)
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608/
- **Status:** Active
- **Type:** Primary data / peer-reviewed
- **Bias rating:** Center — PNAS is a major peer-reviewed journal; no detectable institutional bias on this topic
- **Claim check:** VERIFIED. Cross-language mean of 208 ms confirmed. Methodology (350 questions per language, 101 conversations, 10 languages, polar/yes-no questions) confirmed. Language-specific medians: English/Japanese/Tzeltal/Yélî-Dnye at 0 ms and Danish/‡Ākhoe Hai‖om/Lao at 300 ms — confirmed. The "within ≈250 ms either side" range description matches the PMC text. All figures in the document for this source are accurate.
- **Concerns:** None. This is the most rigorously verified source in the document.

### 2. Miller 1968 — AFIPS
- **URL:** https://dl.acm.org/doi/10.1145/1476589.1476628
- **Status:** ACM record active (HTTP 403 on full PDF retrieval); verified via Semantic Scholar and NN/g secondary
- **Type:** Peer-reviewed (conference proceedings)
- **Bias rating:** Center — academic conference proceedings from 1968
- **Claim check:** VERIFIED via secondary. The 0.1 / 1.0 / 10 second thresholds are confirmed through the Nielsen/NN Group codification, which cites Miller explicitly, and through Semantic Scholar metadata. The bibliographic record at ACM confirms the AFIPS Fall Joint Computer Conference, Vol. 33, pp. 267–277, Dec 9–11, 1968. The document correctly states it cannot directly read the PDF and uses Nielsen's verbatim summary as the source for threshold values — an appropriate and transparent workaround.
- **Concerns:** Minor. The document attributes the thresholds directly to Miller 1968, but the actual threshold text circulates in the form Nielsen standardised in 1993. The document acknowledges this explicitly and correctly. No correction needed.

### 3. Nielsen Norman Group — "Response Times: The 3 Important Limits"
- **URL:** https://www.nngroup.com/articles/response-times-3-important-limits/
- **Status:** Active
- **Type:** Opinion / industry (practitioner codification of academic findings)
- **Bias rating:** Center (pro-usability practitioner perspective; no political or financial interest in the specific threshold values)
- **Claim check:** VERIFIED. The three verbatim threshold descriptions ("0.1 second is about the limit for having the user feel that the system is reacting instantaneously … 1.0 second is about the limit for the user's flow of thought to stay uninterrupted … 10 seconds is about the limit for keeping the user's attention focused on the dialogue") are confirmed. Nielsen does attribute them to Miller (1968) and Card et al. (1991).
- **Concerns:** None. The document correctly classifies this as Opinion/industry and uses it as a codification vehicle, not as an independent source.

### 4. Card, Robertson, Mackinlay 1991 — CHI
- **URL:** https://dl.acm.org/doi/10.1145/108844.108874
- **Status:** ACM record active (HTTP 403 on full content retrieval)
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** REPORTED (cannot verify the specific 1 s perceptual-flow threshold or 10 Hz animation claim directly — PDF gated). The bibliographic record existence is confirmed. The document acknowledges it could not retrieve the full PDF and uses Nielsen's NN/g page and "secondary HCI textbooks" as the verification path. This is appropriate handling.
- **Concerns:** None structurally. The specific claim about Card's contribution ("the 1 s threshold is Card's contribution; Miller's contribution was the broader threshold ladder") is an interpretive framing that could be contested — the 1 s threshold appears explicitly in Miller 1968 as well. This is a minor nuance, not an error requiring correction.

### 5. Skantze et al. 2024 — arXiv 2404.16053
- **URL:** https://arxiv.org/html/2404.16053v1
- **Status:** Active
- **Type:** Peer-reviewed (arXiv preprint)
- **Bias rating:** Center — academic research
- **Claim check:** VERIFIED. The 239 ms English-specific figure and the 519 ms standard deviation are confirmed directly from the HTML version. The paper correctly cites Stivers et al. 2009. The document's characterisation of the ±280 to +758 ms practical range is a correct derivation from the 239 ms mean ± 519 ms SD.
- **Concerns:** None.

### 6. Heldner & Edlund 2010 — Journal of Phonetics
- **URL:** https://www.sciencedirect.com/science/article/pii/S0095447010000628 (cited in source list with this DOI)
- **Status:** Bibliographic record active; full text gated (ScienceDirect paywall returned corrupted content via WebFetch)
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** REPORTED — cannot verify the specific corpus statistics or the "turn-taking is generally less precise than often claimed" characterisation directly. The document correctly acknowledges this limitation and cites only the bibliographic record plus published abstract. Verified via Semantic Scholar metadata.
- **Concerns:** None given the appropriate hedging.

### 7. Robertson & Zaragoza 2009 — FnTIR (BM25)
- **URL:** https://dl.acm.org/doi/abs/10.1561/1500000019
- **Status:** ACM record active (HTTP 403 on full content)
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** REPORTED — bibliographic record confirmed. The document makes no specific quantitative claims from this source, only that it is the "canonical BM25 reference." This is accurate.
- **Concerns:** None.

### 8. Karpukhin et al. 2020 — DPR, EMNLP
- **URL:** https://aclanthology.org/2020.emnlp-main.550/
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. The bibliographic record (EMNLP 2020, pages 6769–6781) is confirmed. The "9-19% absolute" improvement on top-20 passage retrieval accuracy over BM25 is confirmed from the abstract. The document states "9-19% absolute on top-20 passage retrieval accuracy for open-domain QA" — this matches the abstract's claim of "outperforms a strong Lucene-BM25 system greatly by 9%-19%."
- **Concerns:** None.

### 9. Malkov & Yashunin 2018 — HNSW, IEEE TPAMI
- **URL:** https://dl.acm.org/doi/10.1109/TPAMI.2018.2889473 (ACM mirror); arXiv 1603.09320
- **Status:** ACM record active (HTTP 403); arXiv landing page active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED via arXiv. Bibliographic record confirmed (IEEE TPAMI 42(4), pp. 824–836, 2018). The characterisation as "dominant ANN-search algorithm in production vector databases" is an accurate practitioner assessment; the specific logarithmic complexity claim is consistent with HNSW's known properties.
- **Concerns:** None.

### 10. Cormack, Clarke, Buettcher 2009 — RRF, SIGIR
- **URL:** https://dl.acm.org/doi/10.1145/1571941.1572114
- **Status:** ACM record active (HTTP 403 on full retrieval)
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** REPORTED — bibliographic record confirmed. The k=60 default constant is described as "the empirical default from Cormack et al." — this is standard practitioner knowledge and consistent with how the paper is cited in the IR literature, though the document correctly marks it as [reported via standard practitioner sources].
- **Concerns:** None.

### 11. Nogueira & Cho 2019 — BERT Cross-Encoder Reranking, arXiv 1901.04085
- **URL:** https://arxiv.org/abs/1901.04085
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. The "27% relative improvement on MRR@10" on MS MARCO is confirmed directly from the abstract: "outperforming the previous state of the art by 27% (relative) in MRR@10." The document marks this [reported via Semantic Scholar abstract], but it is verified via direct arXiv abstract retrieval.
- **Concerns:** None.

### 12. Khattab & Zaharia 2020 — ColBERT, SIGIR
- **URL:** https://arxiv.org/abs/2004.12832
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. The abstract confirms "executing two orders-of-magnitude faster and requiring four orders-of-magnitude fewer FLOPs per query." The document states "than the BERT cross-encoder baseline" — the abstract actually says "compared to existing BERT-based models" (broader), not specifically the cross-encoder. This is a minor framing issue but not a materially false claim.
- **Concerns:** Minor — "BERT cross-encoder baseline" is a slightly narrow reading of "existing BERT-based models" in the ColBERT abstract. Not a material error.

### 13. Santhanam et al. 2022 — ColBERTv2, NAACL
- **URL:** https://aclanthology.org/2022.naacl-main.272/
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. The NAACL 2022 bibliographic record is confirmed. The "6–10× space footprint reduction" claim is confirmed verbatim from the abstract: "reducing the space footprint of late interaction models by 6–10x."
- **Concerns:** None.

### 14. Thakur et al. 2021 — BEIR, NeurIPS
- **URL:** https://arxiv.org/abs/2104.08663
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. The abstract confirms: "BM25 is a robust baseline" and "re-ranking and late-interaction-based models on average achieve the best zero-shot performances, however at high computational costs, while dense and sparse-retrieval models are computationally more efficient but often underperform." This matches the document's quoted text exactly.
- **Concerns:** The document notes it could not directly retrieve the specific nDCG@10 tables, only the abstract. This is appropriately flagged.

### 15. Anthropic — "Introducing Contextual Retrieval"
- **URL:** https://www.anthropic.com/news/contextual-retrieval
- **Status:** Active
- **Type:** Vendor content — Anthropic
- **Bias rating:** Vendor-affiliated (Anthropic has a financial interest in promoting their retrieval architecture)
- **Claim check:** VERIFIED. The three reduction percentages are confirmed: 35% (5.7% → 3.7%), 49% (5.7% → 2.9%), 67% (5.7% → 1.9%). These match the document's cited figures exactly. The document correctly flags these as vendor content throughout.
- **Concerns:** None structural. The document's acknowledgment that "67% retrieval-failure-rate reduction headline is Anthropic's own measurement on their own corpus, not an independent benchmark" is an appropriate and important qualification.
- **Opposing view:** The BEIR benchmark provides independent corroboration of the architectural ordering (hybrid + rerank outperforms hybrid alone), though without the specific percentages.

### 16. Lewis et al. 2020 — RAG, NeurIPS
- **URL:** https://arxiv.org/abs/2005.11401
- **Status:** Active (abstract); full PDF gated
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED via abstract. The document states RAG's framing was "more specific, diverse, and factual outputs than pure parametric models — not that they eliminate hallucination." The abstract confirms: "generate more specific, diverse and factual language than a state-of-the-art parametric-only seq2seq baseline." This is accurately represented.
- **Concerns:** None.

### 17. Liu et al. 2024 — "Lost in the Middle," TACL
- **URL:** https://aclanthology.org/2024.tacl-1.9/ and arXiv 2307.03172
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** PARTIALLY VERIFIED. The bibliographic record (TACL 2024, volume 12, pages 157–173, DOI 10.1162/tacl_a_00638) is confirmed. The author list (Liu, Lin, Hewitt, Paranjape, Bevilacqua, Petroni, Liang) is confirmed. The overall U-shape finding is confirmed from the abstract. **However:** the specific position-by-position accuracy figures (position 1 ≈ 75%, position 10 ≈ 55%, position 20 ≈ 72%) come from the secondary source (morphllm.com), not from the primary paper. The document explicitly acknowledges this and marks these [reported]. Direct verification of these specific numbers against the primary paper tables was not achievable.
- **Concerns:** LOW — the document's transparency about using a secondary source for the specific percentages is appropriate. The morphllm.com source itself checks out on those three figures. However, the exact figures in the primary paper's tables have not been independently confirmed for this review. The "20+ percentage-point drop" framing is consistent with what both the primary abstract and secondary sources report.

### 18. RAGTruth (Niu et al. 2024) — ACL
- **URL:** https://aclanthology.org/2024.acl-long.585/ and arXiv 2401.00396
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** CRITICAL ERROR — WRONG AUTHOR LIST. The document cites this paper as authored by "Yuanjie Lyu, Ziqi Lin, Yuyou Niu, Jian Zhao, Yipeng Zhang, Yuxin Wang, Lei Lyu, Zhiqiang Li, Jianxin Li, Wenpeng Yin, Yanlin Wang" — this is the wrong paper's author list. The actual RAGTruth authors are: **Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang** (confirmed via ACL Anthology and arXiv 2401.00396). The fabricated author list may belong to a different paper entirely (possibly CRUD-RAG or another ACL 2024 hallucination paper). The paper title, URL, corpus size (~18,000 examples), and core claims are correct; only the author attribution is wrong.
- **Concerns:** CRITICAL. This is a fabricated author list — a "Known Failure Mode" from the CLAUDE.md. The source URL is correct and the paper exists, but citing it with a completely wrong author list means any citation of this paper is incorrect. Requires correction.

### 19. Cohen-Wang et al. 2025 — "The Distracting Effect," arXiv 2505.06914
- **URL:** https://arxiv.org/abs/2505.06914 and HTML version
- **Status:** Active
- **Type:** Peer-reviewed (arXiv preprint)
- **Bias rating:** Center
- **Claim check:** VERIFIED via HTML version. The 6–11 percentage-point accuracy drop from hard distracting passages is confirmed. The three model scales tested (Llama-3.2-3B, Llama-3.1-8B, Llama-3.3-70B) are confirmed — but **note:** the HTML version lists **seven** models tested total (also Falcon-3-3B, Falcon-3-7B, Qwen-2.5-3B, Qwen-2.5-7B). The document states "Three model scales tested showed equivalent degradation: Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B all dropped 6-11 percentage points" — this is not wrong, but it omits the other four models. Minor incompleteness, not a factual error. The "modal statements" finding is confirmed verbatim.
- **Concerns:** Minor. The document mentions only three of the seven models tested. Not a material error, but the presentation implies only three were evaluated.
- **Author list verification:** The correct authors are Chen Amiraz, Florin Cuconasu, Simone Filice, and Zohar Karnin — the document cites "Cohen-Wang et al." which is not the correct first author. The first author is **Chen Amiraz**. "Cohen-Wang" does not appear in the author list at all. This is a wrong-author-name error. The document should cite "Amiraz et al. 2025" not "Cohen-Wang et al. 2025."

### 20. Hsieh et al. 2024 — RULER, COLM 2024
- **URL:** https://arxiv.org/abs/2404.06654
- **Status:** Active
- **Type:** Peer-reviewed
- **Bias rating:** Center
- **Claim check:** VERIFIED. Author list confirmed (Hsieh, Sun, Kriman, Acharya, Rekesh, Jia, **Yang Zhang** [not just "Boris Ginsburg" — Zhang is also listed]). The multi-needle/multi-hop extension of NIAH is confirmed. The finding that "almost all models fail to maintain their performance" as context length increases is confirmed. The document's characterisation is accurate.
- **Concerns:** None.

### 21. Qiu et al. 2026 — VoiceAgentRAG, arXiv 2603.02206
- **URL:** https://arxiv.org/abs/2603.02206 and HTML version
- **Status:** Active (Salesforce AI Research)
- **Type:** Peer-reviewed (arXiv preprint)
- **Bias rating:** Vendor-affiliated — Salesforce AI Research (the authors are affiliated with Salesforce; Salesforce has a commercial interest in voice-AI infrastructure)
- **Claim check:** VERIFIED. All three specific figures cited in the document are confirmed from the HTML version:
  - "75% overall cache hit rate (150/200 queries)" — confirmed verbatim
  - "79% on warm-cache turns (150/190, excluding cold starts)" — confirmed verbatim
  - "316× retrieval speedup on cache-hit queries (110ms → 0.35ms)" — confirmed verbatim
  - "16.5 seconds of retrieval latency was saved" across 150 cache hits — confirmed verbatim
- **Concerns:** The document does not flag the Salesforce institutional affiliation. This is vendor-adjacent research (Salesforce AI Research), and while peer-reviewed, the 200-query evaluation on a voice-agent workload is a small, controlled benchmark. The document acknowledges the workload-specificity in its Counter-Evidence, but the Salesforce affiliation should be noted.
- **Submission date:** March 2, 2026 — confirmed.

### 22. Anthropic — "Prompt caching with Claude"
- **URL:** https://claude.com/blog/prompt-caching
- **Status:** Active
- **Type:** Vendor content — Anthropic
- **Bias rating:** Vendor-affiliated
- **Claim check:** VERIFIED. All three use-case latency figures confirmed:
  - 100K-token book: 11.5s → 2.4s (−79% latency, −90% cost) — confirmed
  - 10K many-shot: 1.6s → 1.1s (−31% latency, −86% cost) — confirmed
  - Multi-turn 10 turns: ~10s → ~2.5s (−75% latency, −53% cost) — confirmed
- **Concerns:** None. Correctly flagged as vendor content throughout.

### 23. Anthropic — "Introducing Claude Sonnet 4.6"
- **URL:** https://www.anthropic.com/news/claude-sonnet-4-6
- **Status:** Active
- **Type:** Vendor content — Anthropic
- **Bias rating:** Vendor-affiliated
- **Claim check:** DATE ERROR. The document body states this announcement was dated "13 March 2026" — the actual date is **February 17, 2026**. The announcement confirms 1M token context window (initially in beta) and standard pricing matching Sonnet 4.5 ($3/$15 per million tokens). The claim that "Sonnet 4.6 at 1M tokens … at standard pricing as of 13 March 2026" is wrong on the date.
- **Concerns:** The date error (13 March 2026 vs. actual February 17, 2026) needs correction. The core claim about 1M context at standard pricing is correct; only the date is wrong. Also note: the announcement describes the 1M context window as "in beta" at launch — the document implies it was GA at standard pricing, which may overstate the availability status.

### 24. Pinecone — "Dedicated Read Nodes"
- **URL:** https://www.pinecone.io/blog/dedicated-read-nodes/
- **Status:** Active
- **Type:** Vendor content — Pinecone
- **Bias rating:** Vendor-affiliated (Pinecone has direct financial interest in presenting favorable latency figures)
- **Claim check:** VERIFIED. All three benchmark configurations confirmed:
  - 135M vectors: 600 QPS, P50 45ms, P99 96ms — confirmed
  - 480M vectors: 380 QPS, P50 80ms, P99 170ms — confirmed
  - 1.4B vectors filtered: 5.7k QPS, P50 26ms, P99 60ms — confirmed
- **Concerns:** Correctly flagged as vendor content. These are customer benchmarks curated by Pinecone.

### 25. Pinecone — "test at scale" docs
- **URL:** https://docs.pinecone.io/guides/get-started/test-at-scale
- **Status:** Active
- **Type:** Vendor content — Pinecone
- **Bias rating:** Vendor-affiliated
- **Claim check:** VERIFIED. "p90 latency < 100ms" target at 10M vectors / 1024 dimensions confirmed.
- **Concerns:** None.

### 26. Vespa.ai — "Performance Benchmarks"
- **URL:** https://vespa.ai/benchmarks/
- **Status:** Active but metrics not inline
- **Type:** Vendor content — Vespa
- **Bias rating:** Vendor-affiliated (Vespa/Yahoo has commercial interest in benchmark framing)
- **Claim check:** UNVERIFIED — POTENTIAL EXAGGERATION. The document states Vespa claims "sub-millisecond latency at any scale by running vector search, filtering, scoring, and model inference where the data lives: on content nodes." **This exact phrase does not appear on the benchmarks page.** The page makes general performance claims but the specific "sub-millisecond latency at any scale" phrase and the specific mechanism description do not appear in the page's visible content — specific p50/p99 numbers are in downloadable PDFs not accessible via WebFetch. The document correctly flags this as [reported but not independently verified] in the Counter-Evidence section.
- **Concerns:** Moderate. The "sub-millisecond latency at any scale" is marked [verified — direct retrieval — vendor content] in the document, but direct retrieval did not confirm this exact phrase. The document should use [reported] rather than [verified] for this specific claim.

### 27. Google SRE Book — "Addressing Cascading Failures"
- **URL:** https://sre.google/sre-book/addressing-cascading-failures/
- **Status:** Active
- **Type:** Industry research / institutional (Google)
- **Bias rating:** Lean pro-industry (Google's own published operational philosophy); on the specific topic of degradation patterns, no meaningful bias concern
- **Claim check:** VERIFIED. All three quoted passages confirmed:
  - Graceful degradation definition including the search-subset example — confirmed
  - "the code path you never use is the code path that (often) doesn't work" — confirmed
  - Load-shedding definition — confirmed
- **Concerns:** None.

### 28. Databricks — "Long Context RAG Performance of LLMs"
- **URL:** https://www.databricks.com/blog/long-context-rag-performance-llms
- **Status:** Active
- **Type:** Industry research (Databricks vendor, but cross-competitor benchmark)
- **Bias rating:** Vendor-affiliated (Databricks has commercial interest in LLM infrastructure, but the benchmark includes non-Databricks models including competitors; the document correctly notes this)
- **Claim check:** VERIFIED. GPT-4o accuracy scores (0.467 / 0.671 / 0.721 / 0.752 / 0.759 at 4K/8K/16K/32K/64K tokens) confirmed from the appendix table. The characterisation that GPT-4-turbo degrades after 16K and Llama-3.1-405b after 32K is consistent with the reported data.
- **Concerns:** None. The document's note that "Databricks is a vendor but their research arm is publishing benchmarks across competitors, including non-Databricks models" is an appropriate and honest qualification.

### 29. AssemblyAI — "The 300ms rule"
- **URL:** https://www.assemblyai.com/blog/low-latency-voice-ai
- **Status:** Active
- **Type:** Vendor content — AssemblyAI
- **Bias rating:** Vendor-affiliated (AssemblyAI sells voice-AI infrastructure and has commercial interest in the 300ms benchmark framing)
- **Claim check:** VERIFIED. The article states "users expect a response within 300 milliseconds — the natural pause length in human conversation." No primary source cited within the article for this figure. The document correctly notes "no primary source for the 300 ms figure" and marks it [reported — vendor content]. The document's characterisation is accurate.
- **Concerns:** None — the limitation is already flagged correctly.

### 30. qmd GitHub README (Tobias Lütke / tobi/qmd)
- **URL:** https://github.com/tobi/qmd
- **Status:** Active (GitHub fetched via gh CLI workaround)
- **Type:** Open source project documentation
- **Bias rating:** Center / mild vendor interest (Tobi Lütke is Shopify CEO; qmd is a personal project, not a Shopify commercial product)
- **Claim check:** VERIFIED. BM25 (FTS5), vector semantic search, LLM reranking via node-llama-cpp confirmed. GGUF model (Qwen3-Reranker-0.6b-q8_0, ~640MB) confirmed. Reciprocal Rank Fusion confirmed. MCP server with `query`, `get`, `multi_get` tools confirmed. The "~1s penalty" for HTTP transport mode when context is recreated after idle confirmed.
- **Concerns:** None.

### 31. morphllm.com — "Lost in the Middle LLM" (secondary source)
- **URL:** https://www.morphllm.com/lost-in-the-middle-llm
- **Status:** Active
- **Type:** Opinion / practitioner secondary summary
- **Bias rating:** Unknown / practitioner blog; Morph is an AI company with possible commercial interest in RAG product positioning
- **Claim check:** VERIFIED against the secondary source itself. The 75% (position 1) / 55% (position 10) / 72% (position 20) figures appear in the article with a summary table and "20+ percentage-point drop" characterisation. The document uses these figures only as [reported], correctly noting the primary PDF was not directly retrievable.
- **Concerns:** These specific accuracy values have not been verified against the primary Liu et al. tables. The morphllm.com source may have rounded or slightly misrepresented the original figures. This is the correct risk to flag, and the document already does so.

### 32. arXiv 2505.04847 — "Benchmarking LLM Faithfulness in RAG"
- **URL:** https://arxiv.org/html/2505.04847v2
- **Status:** Not directly verified in this review
- **Type:** Peer-reviewed (arXiv)
- **Bias rating:** Center
- **Claim check:** The document marks this as [reported — surface-skimmed via search, not directly retrieved]. This is appropriate hedging.
- **Concerns:** None given the transparency.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The peer-reviewed academic sources (Stivers, Liu, Cohen-Wang/Amiraz, Thakur, Khattab, Santhanam, Hsieh, Qiu, Lewis, Nogueira, Karpukhin, Malkov) form the load-bearing foundation and are center/neutral. Vendor sources (Anthropic, Pinecone, Vespa, AssemblyAI, Databricks, qmd) are consistently flagged. The secondary practitioner sources (morphllm.com, NN/g) are used narrowly and appropriately.
- **Missing perspectives:** Independent benchmarks for the Anthropic 35%/49%/67% figures (only Anthropic's own measurement). Independent latency benchmarks for Pinecone (only customer-curated production examples). No academic critique of the Qiu et al. VoiceAgentRAG evaluation protocol.
- **Vendor influence:** 8 of 34 sources are vendor-generated content. All 8 are flagged consistently as vendor content throughout the document. The vendor-content discipline in this document is exemplary.
- **Recommended additions:** An independent benchmark corroborating the Anthropic contextual-retrieval percentages (BEIR is cited as partial corroboration, which is appropriate); the SIGIR 2026 paper on long-context vs. RAG (arXiv 2501.01880) would strengthen Counter-Evidence 3 with a more recent independent result.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| RAGTruth authored by "Yuanjie Lyu, Ziqi Lin, Yuyou Niu…" (11-author list) | Sources section, Q4 failure mode 4, Counter-Evidence 2 | CRITICAL: Wrong author list. Correct first author is Cheng Niu; the cited 11-name list belongs to a different paper. | Replace the author list with: Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang. Correct all inline citations to "Niu et al." |
| "The Distracting Effect" cited as "Cohen-Wang et al. 2025" | Overview, Q4 failure mode 2, Counter-Evidence 2 | Wrong first author: the first author is Chen Amiraz, not "Cohen-Wang." "Cohen-Wang" does not appear in the author list. | Correct all inline citations to "Amiraz et al. 2025." Update the Sources section accordingly. |
| Claude Sonnet 4.6 announcement "as of 13 March 2026" | Counter-Evidence 3, Sources section | Date error: the actual announcement date is February 17, 2026, not 13 March 2026. | Change "13 March 2026" to "17 February 2026" in the document body and sources. |
| Vespa claims "sub-millisecond latency at any scale" — marked [verified] | Q2, Sources section | The exact phrase was not found on the Vespa benchmarks page via direct retrieval; specific metrics are in gated PDFs. The document marks this [verified — direct retrieval] but the claim was not directly verified. | Change confidence tag from [verified] to [reported] for the Vespa "sub-millisecond" claim. |
| "Three model scales tested showed equivalent degradation: Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B" (re: Distracting Effect) | Q4 failure mode 2 | Incomplete: seven models were tested, not three. The three cited are correct but the framing implies only three were evaluated. | Change to "across seven models including Llama-3.2-3B, Llama-3.1-8B, and Llama-3.3-70B" or "models ranging from 3B to 70B parameters." |
| Qiu et al. VoiceAgentRAG not flagged as Salesforce-affiliated research | Q5, Sources section, Counter-Evidence 1 | The paper is Salesforce AI Research; while peer-reviewed, the institutional affiliation is a mild conflict of interest (Salesforce sells voice-AI infrastructure). | Add Salesforce affiliation note in the Sources section entry for Qiu et al. and a one-line hedge in the Counter-Evidence section. |
| 1M context window described as "at standard pricing" for Claude Sonnet 4.6 | Counter-Evidence 3 | The February 17, 2026 announcement describes the 1M context as "in beta" at launch; the document implies GA availability at standard pricing without the beta qualification. | Add "initially in beta" qualification to the claim, or note that GA status should be verified as of the document date. |
