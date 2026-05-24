# Consistency Check: The Knowledge Front

**Date:** 2026-05-22
**Scope:** knowledge-front (5 lenses)
**Documents reviewed:** 5
**Issues found:** 11
**Critical issues:** 0

## Summary

The Knowledge Front domain corpus is internally consistent at the *factual* level — no statistic conflicts across documents, no propagated wrong numbers, and direct Karpathy quotes are reproduced verbatim wherever they recur. Cross-document references to figures (Karpathy's 100 articles / 400K words, Stivers' 208 ms, Anthropic's 35%/49%/67%, Liu et al.'s ~20-point U-shape, Schlund & Zitek's 30% vs 7%) all agree. The most concerning patterns are not contradictions but high source concentration: the Karpathy gist is cited in 4 of 5 documents, the Atlan vendor critique in 3, Kumar's "Knowledge Chain of Custody" critique in 3, the Anthropic Contextual Retrieval blog in 2, and Cohen-Wang + Liu et al. each in 2. The "LLM Wiki" naming disambiguation is correctly carried by llm-wiki-thesis but is *not* propagated to the four other documents, which continue to call the pattern "LLM Wiki" without flagging that the originating tweet is titled "LLM Knowledge Bases." This is the single most actionable correction for synthesis. Vendor-content flagging is consistent across documents that touch vendor claims. The affordance-vs-ethics tension between conversation-surface and look-up-stigma is a legitimate cross-lens tension (each lens explicitly notes the other), correctly framed as synthesis material rather than contradiction.

## Statistic Conflicts

No outright statistic conflicts found across the five documents. Below are statistics that recur in more than one document, with their cross-document agreement noted.

### Karpathy's wiki size — "~100 articles and ~400K words"
- **llm-wiki-thesis** (Q4): "mine on some recent research is ~100 articles and ~400K words" — verbatim Karpathy quote [verified]
- **real-time-retrieval** (Counter-Evidence #3): "Karpathy's own wiki (~400K words ≈ ~500K-550K tokens) almost fits" — token estimate is explicitly labelled as a calculation, not a Karpathy claim
- **Agreement:** Both documents handle the figure consistently and llm-wiki-thesis is correctly cited as the primary anchor.

### Stivers et al. 2009 — "208 ms cross-language mean response gap"
- **real-time-retrieval** (Q1): "cross-language mean response gap of 208 ms between speakers" — directly retrieved from PMC, verified
- **conversation-surface** (Q5): "Stivers et al.'s ~208 ms cross-language mean conversational gap" — cross-reference to real-time-retrieval
- **Agreement:** Identical figure, identical attribution.

### Anthropic Contextual Retrieval — "35% / 49% / 67% failure-rate reductions"
- **real-time-retrieval** (Q2 and Q3): cites all three figures verbatim from Anthropic vendor blog
- **conversation-surface** does not repeat the Anthropic Contextual Retrieval percentages; instead cross-references the real-time-retrieval document
- **Agreement:** No conflict; single primary citation point.

### Liu et al. "Lost in the Middle" — "~20-percentage-point U-shape"
- **real-time-retrieval** (Q4): "position 1 accuracy ~75%, position 10 ~55%, position 20 ~72% — a '20+ percentage-point drop'"
- **conversation-surface** (Q5): "Lost-in-the-Middle position bias … bites differently on the two surfaces" — cites Liu et al. without repeating the percentages
- **Agreement:** No conflict; consistent attribution to Liu et al. 2024.

### Schlund & Zitek 2024 — "30% AI vs. 7% human complaints; ~1,200 participants"
- **conversation-surface** (Q5 and Counter-Evidence #4): "more than 30% of those monitored by AI voiced complaints, compared to approximately 7% of those monitored by humans"; "four experiments spanned approximately 1,200 total participants"
- **look-up-stigma** (Counter-Evidence #1): cross-references the Schlund & Zitek 2024 finding without repeating the specific percentages
- **Agreement:** Both documents are consistent; conversation-surface owns the quantitative detail.

### "Fellow.ai 84% modify behavior" figure
- **conversation-surface** (Q5 and Counter-Evidence #4): "84% of respondents said they modify what they say when an AI note-taker is present"
- **look-up-stigma** does not cite this figure; uses Slingshot 2025 (n=500) instead
- **Agreement:** No overlap, no conflict.

### Slingshot 2025 — "48% Gen Z conceal AI use; 47% fear of judgment; 44% fear of cutting corners"
- **look-up-stigma** (Overview, Q5, Counter-Evidence #4, Implications #4): the figure appears multiple times within the same document, consistently attributed
- Not cited in any other knowledge-front document
- **Agreement:** Internally consistent within look-up-stigma; no cross-doc conflict possible.

### Vaccaro et al. 2024 — "106 studies, 370 effect sizes"
- **conversation-surface** (Q3 and Counter-Evidence #1): "106 experimental studies reporting 370 effect sizes"
- Not cited in any other knowledge-front document
- **Agreement:** No cross-doc conflict possible.

## Duplicated Quotes

The Karpathy gist is the single largest source of duplicated direct quotes across the domain. The duplications are *intentional* (the documents are deliberately built around primary-source Karpathy text), and the attribution is consistent across documents.

### "Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass."
- **Appears in:** llm-wiki-thesis (Q2 and Q5), corpus-curation (Counter-Evidence #2)
- **Attribution consistent:** Yes — both attribute to the Karpathy `llm-wiki` gist, 4 Apr 2026
- **Verification status:** Verified in llm-wiki-thesis via direct gist retrieval; corpus-curation cross-references with same gist URL
- **Risk level:** Low — both documents handle the quote as a primary-source attribution, no transformation

### "A single source might touch 10-15 wiki pages."
- **Appears in:** llm-wiki-thesis (Q2 and Counter-Evidence #3), corpus-curation (Q4)
- **Attribution consistent:** Yes — both attribute to the Karpathy gist
- **Verification status:** Verified via gist
- **Risk level:** Low — used to make consistent operational points in both documents

### "Business/team: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates."
- **Appears in:** llm-wiki-thesis (Q5), corpus-curation (Q4)
- **Attribution consistent:** Yes — both attribute to Karpathy gist
- **Verification status:** Verified
- **Risk level:** Low

### Atlan: "markdown folders have no native role-based permissions, meaning any agent with file access can read any content"
- **Appears in:** llm-wiki-thesis (Q5), corpus-curation (Q2 and Q5)
- **Attribution consistent:** Yes — both cite Atlan, "LLM Wiki vs RAG"; both flag as Vendor content
- **Verification status:** Reported (secondary, vendor-flagged)
- **Risk level:** Low — vendor flagging is consistent

### Kumar: "knowledge degradation through lossy summarization" / "Knowledge Chain of Custody fracture"
- **Appears in:** llm-wiki-thesis (Counter-Evidence #1), corpus-curation (Q3, exclusion criteria #2), real-time-retrieval (not cited explicitly)
- **Attribution consistent:** Yes — Ranjan Kumar practitioner blog, April 2026
- **Verification status:** Reported (secondary practitioner)
- **Risk level:** Low — both documents treat this as practitioner critique, not as evidence

### Karpathy gist on lint operation: "contradictions between pages, stale claims that newer sources have superseded, orphan pages with no inbound links…"
- **Appears in:** llm-wiki-thesis (Q5 and Counter-Evidence #3), corpus-curation (Q3)
- **Attribution consistent:** Yes
- **Risk level:** Low

### Nielsen on Miller's HCI thresholds (1 s / 10 s)
- **Appears in:** real-time-retrieval (Q1), conversation-surface (Q5)
- **Attribution consistent:** Yes — Nielsen Norman Group, attributing to Miller 1968
- **Risk level:** Low

## Contradictions

No outright contradictions found. Below are *cross-lens tensions* that are explicitly acknowledged within the documents and are properly synthesis material, not errors.

### Affordance pulls toward invisibility (conversation-surface) vs. ethics/disclosure pulls toward visibility (look-up-stigma)
- **conversation-surface says** (Q3, Counter-Evidence #1-2, Implications #4): "the affordance shifts attention away from their own internal retrieval toward the AI's externally-surfaced answer"; live AI surfaces structurally pull toward invisibility-of-effort (the user reads on the fly, the counterparty does not see the lookup)
- **look-up-stigma says** (Q2-Q3, Implications #2): NYC Bar 2025-6 and California AB 3030 are making *invisible* AI use a professional-ethics violation; the credibility-protective move is to *keep AI visible and disclosed*
- **Same lens / cross-lens / cross-domain:** Cross-lens within knowledge-front
- **Assessment:** Legitimate tension, NOT a contradiction. The two lenses are looking at different forces (affordance design pressure vs. professional-ethics regulatory pressure) acting on the same surface. Look-up-stigma explicitly cross-references this tension (Counter-Evidence #1 engages the "all professional preparation is invisible" counterargument and locates the ethics line at "pre-engagement preparation vs. real-time conversational AI in the room with the client"). Conversation-surface explicitly cross-references the look-up-stigma lens (Q1 on Cluely, Implications #5-6).
- **Recommended resolution:** Flag for domain synthesis as a productive tension. Both lenses are correct; the synthesis is that the *market design pressure* and the *professional-ethics regulatory pressure* are pulling in opposite directions, and the senior engineer's posture must resolve both.

### "Real-time" definition: latency target vs. anticipatory pre-fetch
- **real-time-retrieval says** (Q5, Counter-Evidence #1): the right architecture is *anticipatory* — Qiu et al.'s VoiceAgentRAG "Slow Thinker" pre-fetches, with 75% cache hits; "real-time" should mean "sub-50-ms cache reads on 70%+ of queries"
- **conversation-surface says** (Q1, Q5): characterises Cluely's "300 ms response time" claim and Outreach Kaia's live battlecards as the *advertised* real-time category; treats "real-time" as the live-call response window bounded by Stivers/Nielsen
- **Same lens / cross-lens / cross-domain:** Cross-lens
- **Assessment:** Not a contradiction — the two documents are using "real-time" for different architectural concepts. Real-time-retrieval is making an architectural critique (the latency budget should be met by anticipation, not live retrieval); conversation-surface is describing the existing vendor product category. Both are explicit about which sense they use.
- **Recommended resolution:** Note for synthesis. The architectural critique from real-time-retrieval and the product-category description from conversation-surface are complementary.

### Whether the LLM Wiki is "RAG with extra steps" or genuinely distinct
- **llm-wiki-thesis says** (Counter-Evidence #1-2): the synthesis-time distinction is contested; the pattern "regresses to RAG at scale" past ~100K tokens; Karpathy himself recommends `qmd` (a retrieval tool) once the wiki grows
- **real-time-retrieval says** (Q2): treats the Karpathy-recommended `qmd` as a hybrid-retrieval implementation, citing its BM25 + vector + LLM rerank architecture
- **Same lens / cross-lens / cross-domain:** Cross-lens
- **Assessment:** Not a contradiction. Llm-wiki-thesis flags the "regression to RAG at scale" as Counter-Evidence; real-time-retrieval then takes the retrieval-architecture lens as a given and builds on it. The two documents are consistent.

## Source Concentration

The most heavily concentrated source in the domain is the Karpathy `llm-wiki` gist, which is cited in 4 of 5 documents — appropriate given the domain's framing, but it is structurally a single point of failure for Karpathy claims.

| Source | Documents Citing It | Concern Level |
|--------|-------------------|---------------|
| Karpathy `llm-wiki` gist (4 Apr 2026) | llm-wiki-thesis, corpus-curation, real-time-retrieval (Counter-Evidence #3), conversation-surface (cross-reference) | Medium — this is the canonical primary source and the citations are all to specific verifiable passages, but any error in the gist content propagates. Mitigation: llm-wiki-thesis verified the gist content via raw URL retrieval; subsequent documents cross-reference llm-wiki-thesis rather than re-extracting. |
| Karpathy 2 Apr 2026 X post ("LLM Knowledge Bases") | llm-wiki-thesis (primary), corpus-curation (cross-reference), real-time-retrieval (cross-reference) | Low — the post text was retrieved via web.archive.org, and the subsequent documents do not extract new claims from it; they cite llm-wiki-thesis's extraction |
| Atlan "LLM Wiki vs RAG" vendor blog | llm-wiki-thesis, corpus-curation (twice), [implicit in conversation-surface vendor-content discussion] | Medium — single vendor source used for the same enterprise-architecture critique in three places; flagged consistently as vendor content with commercial interest in the framing; the underlying observation (folder-based wikis lack RBAC) is independently verifiable, so the over-citation is a stylistic concern, not an evidence-quality one |
| Ranjan Kumar practitioner blog | llm-wiki-thesis, corpus-curation | Medium — single practitioner blog used for the "Knowledge Chain of Custody fracture" critique; both citing documents flag it as Opinion / practitioner blog; the critique survives independently of the source |
| Anthropic Contextual Retrieval blog | real-time-retrieval (multiple sections), conversation-surface (cross-reference) | Medium — single vendor source for the 35%/49%/67% figures; vendor content is consistently flagged; the architecture-shape claim is corroborated by BEIR and independent practitioner sources, but the specific percentages are vendor-self-reported |
| Stivers et al. 2009 PNAS | real-time-retrieval, conversation-surface | Low — peer-reviewed primary source with directly-retrieved figures; cross-citation is appropriate |
| Liu et al. "Lost in the Middle" TACL 2024 | real-time-retrieval, conversation-surface | Low — peer-reviewed; specific percentages owned by real-time-retrieval, conversation-surface refers to the finding without re-extracting numbers |
| Cohen-Wang et al. "Distracting Effect" 2025 | real-time-retrieval, conversation-surface | Low — peer-reviewed; conversation-surface cross-references rather than re-extracts |
| Bhise et al. 2018 | look-up-stigma (multiple sections) | Low — within-document use only |
| NYC Bar Formal Opinion 2025-6 | look-up-stigma (multiple sections) | Low — within-document; primary institutional source with verbatim quotes verified |

## Propagated Error Candidates

No clear propagated errors detected. Below are claims that recur across documents but appear independently corroborated rather than propagated.

### Karpathy ~100 articles / ~400K words
- **Appears in:** llm-wiki-thesis (primary attribution), real-time-retrieval (token-count derivation explicitly flagged as calculation)
- **Why it's not a propagation risk:** The figure is verbatim from Karpathy; real-time-retrieval treats it transparently as a derivation, not as an independent corroboration

### Wiki regression to RAG at ~50-100K tokens / ~100-200 pages
- **Appears in:** llm-wiki-thesis (Counter-Evidence #2, citing both Atlan and Kumar); corpus-curation does not repeat the specific threshold but engages the broader scale-failure point
- **Why it's not a propagation risk:** Two independent secondary sources (Atlan and Kumar) converge on the same threshold range; llm-wiki-thesis notes that Karpathy himself recommends `qmd` at scale (i.e. the primary source implicitly concedes the threshold)
- **Verification needed:** None — the claim is appropriately hedged in the document where it appears

### "300 ms" as conversational/voice-AI response target
- **Appears in:** real-time-retrieval (Q1, vendor-flagged via AssemblyAI; also Stivers' 239 ms English-specific finding); conversation-surface (Q1 via Cluely's marketing; Q5 via Outreach Kaia category-norm reference)
- **Why it's not a propagation risk:** Both documents distinguish the *empirical* Stivers figure (208 ms cross-language mean) from the *vendor* "300 ms rule" framing, and flag the vendor source

## Domain-Specific Notes (Per Retrospective Watch List)

### "LLM Wiki" naming disambiguation — NOT propagated to non-thesis documents
- **llm-wiki-thesis** establishes that the originating 2 Apr 2026 X post is titled **"LLM Knowledge Bases"**, NOT "LLM Wiki" (which entered as the gist label on 4 Apr 2026)
- **corpus-curation** consistently uses "LLM Wiki" as the pattern name without flagging the disambiguation; one early mention refers to "Karpathy's LLM Wiki" as if it were the canonical originating term
- **real-time-retrieval** consistently uses "LLM Wiki" without flagging the disambiguation
- **conversation-surface** uses "LLM Wiki" and "Karpathy's LLM Wiki" in cross-references without flagging
- **look-up-stigma** uses "LLM Wiki" in cross-references without flagging
- **Assessment:** This is the single most actionable finding for the domain. The disambiguation is real and correctly carried in the primary document, but four other documents propagate the colloquial "LLM Wiki" label without noting that it is the gist title, not the originating-post title. For Phase 4 synthesis, the convention should be standardised — either (a) all documents use "LLM Wiki" as shorthand and link to the thesis's disambiguation paragraph, or (b) all documents adopt the more accurate "LLM Knowledge Base / LLM Wiki" pairing on first reference. Recommended: option (a), with a one-line footnote pointing to the thesis disambiguation, because the colloquial label has now entered the broader discourse and changing usage mid-corpus would create reader friction.
- **Risk level:** Low (terminological, not factual) but worth fixing in Phase 4

### Originating-post date — consistently propagated
- All five documents that reference the originating post agree on the 2 April 2026 date and the 4 April 2026 follow-up gist date. No date drift.

### Karpathy direct quotes — verified verbatim across all citing documents
- The "100 articles / 400K words" figure, the "Humans abandon wikis" passage, the "10-15 wiki pages" claim, and the "Business/team" passage all reproduce identically across llm-wiki-thesis and corpus-curation. No quote drift.

### Vendor-content flagging for meeting-copilot vendors — consistent
- **conversation-surface** flags Granola, Otter, Fireflies, Read.ai, Microsoft, Cluely, Outreach Kaia, Clari, Gong, Chorus all as Vendor content
- **look-up-stigma** flags Cluely and the sales-engineering tools consistently as vendor content where they appear (e.g. in the technical-interview discussion); the look-up-stigma references to vendor tools rely on conversation-surface's documentation rather than re-extracting vendor claims
- **Assessment:** Vendor flagging is consistent across documents. The "vendor content in Domain 4" project constraint is being honored.

### Cluely-specific cross-document handling — consistent
- **conversation-surface** (Q1, Counter-Evidence #3): Cluely's marketing claims, the 83K-user breach via tldv, the contradiction between "undetectable" marketing and the privacy policy requiring participant disclosure
- **look-up-stigma** (Q2, Q3, Counter-Evidence #3): Roy Lee's expulsion timeline, $5.3M / $15M funding, $7M-vs-$5.2M revenue admission, the launch video, the November 2025 pivot to conventional meeting assistant
- **Agreement:** The two documents own different angles of the Cluely case (conversation-surface owns the product-architecture angle; look-up-stigma owns the founder/ethics/cultural-trajectory angle) and do not conflict on any factual point. The 83K-user breach claim in conversation-surface is single-source-secondary via tldv; look-up-stigma does not repeat it, which is the correct conservative handling.

### "Real-time" / latency tension — handled correctly
- **real-time-retrieval** argues that "real-time RAG is the wrong frame" and that the right architecture is anticipatory pre-fetch
- **conversation-surface** treats the live-call latency envelope as the binding constraint for the spoken surface
- These are not in conflict; they are addressing different sub-problems (architecture critique vs. product-category description) and cross-reference each other appropriately.

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|-------------------|--------|
| 1 | "LLM Wiki" naming disambiguation not propagated to 4 of 5 documents | corpus-curation, real-time-retrieval, conversation-surface, look-up-stigma | At Phase 4 synthesis: standardise on "LLM Wiki" shorthand with a single-line disambiguating footnote pointing to llm-wiki-thesis's Q1 (the originating post is titled "LLM Knowledge Bases"; "LLM Wiki" is the 4-Apr gist title). Do not rewrite each document individually. |
| 2 | High source concentration on Karpathy gist (4/5 docs) | all | Acceptable given the domain framing; flag for domain-synthesis writer that the gist is the load-bearing primary source and any error in the gist content propagates. Mitigation already in place: llm-wiki-thesis owns the gist verification; downstream docs cross-reference rather than re-extract. |
| 3 | Atlan vendor blog cited in 3 places for the same RBAC-folders critique | llm-wiki-thesis, corpus-curation (×2) | At synthesis, consolidate the Atlan citation to one anchor in the corpus-curation Q5 exclusion-criteria discussion; the llm-wiki-thesis citation can cross-reference rather than re-extract. The underlying observation is independently verifiable, so the over-citation is stylistic. |
| 4 | Affordance-vs-ethics tension between conversation-surface and look-up-stigma | conversation-surface, look-up-stigma | Confirmed as a *productive* cross-lens tension, not a contradiction. Mark explicitly for domain synthesis as a load-bearing tension to be resolved at the synthesis level. Both lenses already cross-reference the other. |
| 5 | "Real-time" definitional drift between real-time-retrieval (anticipatory) and conversation-surface (live-window) | real-time-retrieval, conversation-surface | Not a contradiction; both documents are explicit about which sense they use. At synthesis, the domain summary should note that "real-time" denotes two distinct architectural targets in this domain. |
| 6 | 83K-user Cluely breach figure is single-source-secondary (tldv) | conversation-surface | Acceptable given the project's flag-don't-fix posture; the figure is already explicitly flagged. If the synthesis chooses to elevate the claim, the primary breach disclosure should be sought; if not, the current handling is correct. |
| 7 | Slingshot 2025 n=500 industry survey is the load-bearing source for the "48% Gen Z hide AI use" claim | look-up-stigma | Already flagged inside the document (Counter-Evidence #4). For synthesis, note that the directional finding is corroborated by Hennighausen and Bao 2025 (peer-reviewed) on disclosure penalty, but the *generational* and *magnitude* claims rest on a single industry survey of n=500. |
| 8 | Vendor latency claims (Pinecone, Vespa, Anthropic, Cluely, Outreach Kaia 36%) are vendor-self-reported throughout | real-time-retrieval, conversation-surface | Already flagged consistently. No action needed — the documents handle this with discipline. |
| 9 | Karpathy's `qmd` recommendation cited as architectural endorsement, but qmd README content not independently verified | llm-wiki-thesis (Q4), real-time-retrieval (Q2) | Already flagged in llm-wiki-thesis. Real-time-retrieval treats the qmd README content as a direct retrieval, which is appropriate. No action needed. |
| 10 | "300 ms rule" voice-AI figure has no academic citation | real-time-retrieval (Q1) | Already flagged as vendor (AssemblyAI). The Stivers 208 ms / Skantze 239 ms / 519 ms-SD empirical figures provide the proper anchor. No action needed. |
| 11 | Cross-references to the Sextant Discovery process are consistent and appropriate | all five documents | All five documents close with a "mapping to Discovery" implications subsection that consistently positions Discovery as the asynchronous destination of the inbound flow; the Knowledge Front lenses position themselves as the outbound retrieval/communication side. No conflict. |

## Notes for Phase 4 Synthesis

- The domain's primary-source discipline is strong. Karpathy's words are reproduced accurately wherever they recur, the Anthropic / Pinecone / Vespa vendor figures are flagged consistently, and the peer-reviewed primary sources (Stivers, Liu, Cohen-Wang, Bhise, Buçinca, Vaccaro, Schlund-Zitek, Hennighausen, Bao) carry the load-bearing claims.
- The single most actionable correction for synthesis is the "LLM Wiki" naming disambiguation — currently a one-document fix that should be reflected as a one-line domain-wide convention.
- The legitimate cross-lens tensions (affordance-vs-ethics, anticipatory-vs-live "real-time", LLM-Wiki-vs-RAG synthesis-time) are all flagged inside the documents and should structure the domain synthesis.
- No critical issues. The corpus is ready to advance to Phase 3 (per-document gap/source/fact review).
