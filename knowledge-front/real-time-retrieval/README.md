# Lens: Real-Time Retrieval

**Domain:** The Knowledge Front
**Focus:** The latency-vs-relevance problem under conversation-speed constraints. What works in <2s during a live exchange. Hybrid retrieval, embedding choices, re-ranking, and the cost of being confidently wrong fast.

---

## Guiding Questions

1. **What latency budgets are operative during live conversation?** — Trace the HCI research on response-time thresholds (Nielsen's 100ms / 1s / 10s, the sub-2s conversation threshold). What does the empirical evidence say about acceptable latency in real-time augmentation?

2. **What hybrid retrieval architectures achieve those budgets in 2026?** — BM25 + embeddings + reranking, the current production patterns. Survey the peer-reviewed literature and the practitioner write-ups.

3. **What does the evidence say about retrieval relevance under conversation-speed pressure?** — Where speed is bought at the cost of relevance, and where the trade-off is real vs. artifact of bad architecture.

4. **How is "the cost of being confidently wrong fast" handled in current real-time retrieval systems?** — The failure mode where the system returns a confident but incorrect answer in time for the user to act on it. What mitigations are documented?

5. **What does graceful degradation look like?** — When retrieval can't keep up, what's the right fallback? Survey the production patterns and identify the principles.
