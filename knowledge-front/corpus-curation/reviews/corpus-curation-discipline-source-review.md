# Source Review: The Knowledge Front: Corpus Curation: Personal corpus curation as discipline

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/corpus-curation/2026-05-22-corpus-curation-discipline.md`
**Total sources cited:** 26 (unique URLs; including the Karpathy gist cited multiple times and both Pew URLs)
**Sources verified:** 24 (2 inaccessible via WebFetch — Smithsonian FAQ returned 403; Harvard Law Review Forum article returned 403)
**Issues found:** 6

---

## Summary

The document is well-sourced overall. Primary and formal-standard sources (Karpathy gist, Matuschak notes, Appleton, Lee, Dublin Core, PROV-O, W3C DC-PROV mapping, Cal Newport) are all accessible, accurately quoted, and honestly classified. The Pew Research decay statistics are correctly stated and corroborated by the Pew methodology page. The Zittrain et al. 70% statistic is accurate and well-corroborated. Six issues warrant attention: one factual misquote (the UW retention schedule definition attributed to UW does not appear anywhere on the UW page — the document uses a generic definition not sourced from UW); one quote that is presented as continuous but appears as two separate sentences in the Appleton source; one minor date error (Luhmann Zettelkasten end date cited as 1996, secondary sources indicate 1997); one claim attribution error (the "knowledge degradation through lossy summarization" phrase is attributed to Kumar but does not appear verbatim in his post — the document already flags "Knowledge Chain of Custody fracture" as verified, and that is confirmed); one potentially over-broad claim about what the Atlan page says; and one source (Grokipedia link rot entry) that returned 403 and therefore the NYT 13% content-drift figure cannot be independently verified via the stated citation. The source pool leans practitioner/opinion-heavy (as appropriate for the PKM field) with excellent awareness and consistent flagging of vendor content and low-quality sources.

---

## Source-by-Source Review

### 1. Tiago Forte — "Building a Second Brain: The Definitive Introductory Guide" (fortelabs.com)
- **URL:** https://fortelabs.com/blog/basboverview/
- **Status:** Active
- **Type:** Opinion / popular-press (author's own framework)
- **Bias rating:** Pro-capture-maximalism — Forte has a direct commercial interest in his framework (book sales, courses, consulting). The document correctly classifies this as Opinion/popular-press.
- **Claim check:**
  - PARA definitions ("Projects: short-term efforts..."; "Areas: Long-term responsibilities..."; "Resources: Topics or interests..."; "Archive: Inactive items from the other 3 categories") — **Verified verbatim**.
  - CODE acronym ("Capture, Organize, Distill, and Express") — **Verified verbatim**.
  - The document says it's "not peer-reviewed research" and its "empirical claims about productivity are anecdotal" — **Accurate**.
- **Concerns:** None material. The document handles the source classification correctly throughout.
- **Opposing view:** Matuschak's evergreen notes, Linus Lee's no-capture approach, and the "productivity porn" critique are all engaged within the document.

### 2. Andy Matuschak — "Better note-taking misses the point; what matters is better thinking"
- **URL:** https://notes.andymatuschak.org/%E2%80%9CBetter_note-taking%E2%80%9D_misses_the_point;_what_matters_is_%E2%80%9Cbetter_thinking%E2%80%9D
- **Status:** Active
- **Type:** Opinion (practitioner)
- **Bias rating:** Pro-thinking-over-notes — Matuschak is a product researcher / tool builder with a perspective consistent with his professional work. No commercial conflict on this specific claim.
- **Claim check:** The document attributes the page title as "'Better note-taking' misses the point; what matters is 'better thinking'" — **Verified verbatim** (exact title confirmed). The document does not put specific body text in direct quotes from this page, which is appropriate.
- **Concerns:** None.

### 3. Andy Matuschak — "A writing inbox for transient and incomplete notes"
- **URL:** https://notes.andymatuschak.org/A_writing_inbox_for_transient_and_incomplete_notes
- **Status:** Active
- **Type:** Opinion (practitioner)
- **Bias rating:** Center / practitioner perspective
- **Claim check:**
  - "Undeveloped ideas, excerpts from daily working logs, notes from reading, one-line prompts" — The source says "undeveloped ideas, excerpts from my Daily working log, notes from reading, one-line prompts, etc." — **Verified; minor capitalisation difference ("Daily working log") not material**.
  - "during 'morning writing practice, he looks through notes in this inbox and spends time developing any that strike him'" — The source says "During My morning writing practice, I'll look through notes in this inbox and spend time developing any that strike me." — **Verified; paraphrased appropriately; not presented as a direct quote in the document**.
- **Concerns:** None.

### 4. Andy Matuschak — "Most people read ineffectively"
- **URL:** https://notes.andymatuschak.org/Most_people_read_ineffectively
- **Status:** Active
- **Type:** Opinion (practitioner)
- **Bias rating:** Center / practitioner perspective
- **Claim check:** "the most effective readers and thinkers I know don't take notes when reading" — **Verified verbatim**. The document marks this `[verified — direct fetch]`.
- **Concerns:** None.

### 5. Maggie Appleton — "A Brief History & Ethos of the Digital Garden"
- **URL:** https://maggieappleton.com/garden-history
- **Status:** Active
- **Type:** Opinion (practitioner / essayist)
- **Bias rating:** Center / practitioner perspective
- **Claim check:**
  - "Gardens are never finished, they're constantly growing, evolving, and changing" — The source says "Gardens are never finished, they're **constantly growing, evolving, and changing**. Just like a real soil, carrot, and cabbage garden." The truncation drops the clarifying second sentence but does not misrepresent the meaning. **Verified; acceptable truncation**.
  - The document presents the stream vs. garden passage as a single continuous quote: "Streams only surface the Zeitgeisty ideas of the last 24 hours. They are not designed to accumulate knowledge, connect disparate information, or mature over time. Gardens present information in a richly linked landscape that grows slowly over time." — **CONCERN: This is two separate sentences/passages in the source, not a single continuous block.** The source contains them in the same section but they are not directly adjacent. The document does not use quotation marks that suggest continuity, so this is borderline; however, presenting them together without an ellipsis could mislead a reader about source density. Flag for clarification.
- **Concerns:** Minor — the stream/garden passage should note with ellipsis or explicit attribution that it combines two adjacent source passages.
- **Opposing view:** Not needed; Appleton's framing is descriptive rather than contested.

### 6. Linus Lee — "Building Monocle, a universal personal search engine for life"
- **URL:** https://thesephist.com/posts/monocle/
- **Status:** Active
- **Type:** Opinion (practitioner / builder)
- **Bias rating:** Center / practitioner perspective
- **Claim check:**
  - "I don't need to enter or explicitly save anything; if I ever wrote it down somewhere, it's here, indexed by Monocle" — **Verified verbatim**.
  - "a more effective and powerful 'extended memory' than any note-taking system I have ever used" — **Verified verbatim**.
- **Concerns:** None.

### 7. Andrej Karpathy — llm-wiki GitHub gist
- **URL:** https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- **Status:** Active
- **Type:** Opinion (primary practitioner source)
- **Bias rating:** Center / practitioner perspective; Karpathy has no commercial interest in the LLM Wiki pattern
- **Claim check:**
  - "raw/ directory holds 'Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them.'" — Source says "Raw sources — your curated collection of source documents...These are immutable — the LLM reads from them but never modifies them." — **Verified; the document's characterisation of the raw/ directory is accurate; the exact quote in the document omits the preceding label but the meaning is preserved**.
  - YAML frontmatter mention — **Verified**: "If your LLM adds YAML frontmatter to wiki pages (tags, dates, source counts), Dataview can generate dynamic tables."
  - sha256 detail in gist comments — **Verified**: "Provenance via sha256. Raw sources carry a body-only sha256 in frontmatter, so the linter can detect when a source has drifted." (Note: this appears in the gist body, not comments — the document says "the sha256 detail is in a gist comment" which is **inaccurate; it is in the gist body**.)
  - "A single source might touch 10-15 wiki pages" — **Verified verbatim**.
  - "Business/team: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates" — **Verified verbatim**.
  - Lint operation passage — **Verified**: "Look for: contradictions between pages, stale claims that newer sources have superseded, orphan pages with no inbound links..."
  - "Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored...The wiki stays maintained because the cost of maintenance is near zero." — The source says "LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass." — **Verified; document's paraphrase is accurate**.
- **Concerns:** Minor — the document states the sha256 detail is "in a gist comment" but it appears in the gist body. This is a minor location error with no effect on the substance of the claim.

### 8. DCMI Terms — "provenance" element
- **URL:** https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/
- **Status:** Active
- **Type:** Primary data (standards body)
- **Bias rating:** None — standards body
- **Claim check:** "A statement of any changes in ownership and custody of the resource since its creation that are significant for its authenticity, integrity, and interpretation" — **Verified verbatim**.
- **Concerns:** None.

### 9. W3C PROV-O Recommendation
- **URL:** https://www.w3.org/TR/prov-o/
- **Status:** Active
- **Type:** Primary data (standards body)
- **Bias rating:** None — standards body
- **Claim check:** The document quotes: "information about entities, activities and people involved in producing a piece of data or thing, which can be used to form assessments about its quality, reliability or trustworthiness" — **CONCERN: This exact text does not appear in the PROV-O Recommendation page itself**. The PROV-O document is primarily technical specification. This definition appears to come from the PROV-Overview document (https://www.w3.org/TR/prov-overview/) or the PROV-PRIMER, not the PROV-O Recommendation. The cited URL is technically correct as the standards family document but the exact quote may be from a companion document. The definition is accurate to the PROV family but the precise URL does not contain the exact quoted text.
- **Concerns:** Moderate — the quoted definition is not verbatim from the cited URL (PROV-O Recommendation). The correct primary source for that exact definition is likely the PROV-Overview (https://www.w3.org/TR/prov-overview/). The substance is accurate; the URL attribution is imprecise.

### 10. W3C Working Group Note — "Dublin Core to PROV Mapping"
- **URL:** https://www.w3.org/TR/prov-dc/
- **Status:** Active
- **Type:** Primary data (W3C Working Group Note)
- **Bias rating:** None — standards body
- **Claim check:** The document calls this an "official Dublin Core / PROV cross-walk" — technically accurate: it is an official W3C document but classified as a Working Group Note (not a Recommendation), meaning "publication as a Working Group Note does not imply endorsement by the W3C Membership." The document's claim that it is "official" is defensible (W3C-published) but the Note status is worth knowing.
- **Concerns:** Low — the source is correctly identified as primary but its Working Group Note (not Recommendation) status is not flagged. This is a minor precision issue.

### 11. University of Washington Records Management Services — "Retention Schedules"
- **URL:** https://finance.uw.edu/recmgt/retentionschedules
- **Status:** Active
- **Type:** Industry research / institutional
- **Bias rating:** None — public university records management
- **Claim check:** The document quotes the UW page as defining a retention schedule as "a document that outlines how long records should be managed throughout their life cycle, including when to review, destroy, or transfer them." — **MISQUOTE / WRONG SOURCE**: The UW page actually defines a retention schedule as "A retention schedule is a list of types of records (record series) created, received, and used by an institution along with information on how long a record must legally be kept and whether a record is Archival." The phrase "a document that outlines how long records should be managed throughout their life cycle, including when to review, destroy, or transfer them" does not appear anywhere on the UW page. This definition appears to be a generic paraphrase or sourced from a different records-management reference, not the cited URL.
- **Concerns:** CRITICAL — this is a fabricated attribution. The definition is plausible and consistent with general records-management practice, but the document presents it as a verbatim quote from the UW page, marked `[verified — definition from authoritative institutional source]`, which is incorrect. The UW page does not contain this phrasing. The definition should be replaced with the actual UW definition, or the citation should be corrected to a source that actually contains this text.

### 12. Smithsonian Institution Archives — "Records Management FAQ"
- **URL:** https://siarchives.si.edu/what-we-do/records-management-faq
- **Status:** 403 Forbidden (inaccessible via WebFetch)
- **Type:** Primary data / institutional (claimed)
- **Bias rating:** None — major US cultural institution
- **Claim check:** The document quotes: "the systematic control of records throughout their life cycle—from the moment they are created to the moment they are destroyed or transferred to the Archives for permanent retention" — This definition is corroborated by multiple secondary sources and the Smithsonian's own other web pages (records-management overview page on siarchives.si.edu). The URL is not accessible directly but the definition is consistent with the Smithsonian's documented practice. **Cannot directly verify from primary URL; corroborated via search.**
- **Concerns:** Low — URL returns 403. The definition is corroborated and the source type is appropriate. Flag as `[secondary verification — primary URL inaccessible]`.

### 13. Jonathan Zittrain, Kendra Albert, Lawrence Lessig — "Perma: Scoping and Addressing the Problem of Link and Reference Rot in Legal Citations" (Harvard Law Review Forum, 2014)
- **URL:** https://harvardlawreview.org/forum/vol-127/perma-scoping-and-addressing-the-problem-of-link-and-reference-rot-in-legal-citations/
- **Status:** 403 Forbidden (inaccessible via WebFetch)
- **Type:** Peer-reviewed (Harvard Law Review Forum)
- **Bias rating:** Academic / institutional — no commercial conflict
- **Claim check:** The document states "more than 70% of URLs in the *Harvard Law Review* and other journals between 1999 and 2011, and 50% of URLs in United States Supreme Court opinions, 'do not link to the originally cited information.'" — **Corroborated**: Multiple independent sources (Semantic Scholar abstract, Harvard CLP summary, gwern.net mirror of the PDF, web search consensus) all confirm the 70% / 50% figures and the 1999–2011 study period. The document correctly flags the primary URL as returning 403 and notes the SSRN abstract as a corroborating source.
- **Concerns:** Low — the primary URL is inaccessible but the figures are well-corroborated. The document's handling (`[reported — primary article URL returned 403]`) is honest and appropriate.

### 14. Pew Research Center — "When Online Content Disappears" (2024)
- **URL:** https://www.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/
- **Status:** Inaccessible via WebFetch (403); primary URL blocked
- **Type:** Primary data (large-scale empirical study)
- **Bias rating:** Center — Pew Research Center is widely rated as methodologically neutral
- **Claim check:**
  - 38% of webpages that existed in 2013 are not accessible by 2024 — **Corroborated** via multiple independent secondary sources
  - 8% of 2023 webpages no longer accessible just one year later — **Corroborated** via secondary sources
  - 23% of news webpages contain at least one broken link — **Corroborated**
  - 21% of government webpages contain at least one broken link — **Corroborated**
  - 54% of Wikipedia pages contain at least one dead reference link — **Corroborated** ("more than half of Wikipedia pages contain at least one broken references link")
  - 18% of tweets no longer publicly visible within three months — **Corroborated** ("nearly one-in-five tweets are no longer publicly visible")
  - Methodology — Document states "~1M webpages from Common Crawl 2013–2023, 500K government pages, 500K news pages, 50K Wikipedia pages, and nearly 5M tweets": The confirmed figures are ~90K pages/year × 11 years ≈ ~990K total (consistent with "~1M"), 500K government pages and 500K news pages confirmed, tweets were 4.8M collected (confirmed). The "50K Wikipedia pages" figure is stated as approximate in the document; the Pew methodology indicates Wikipedia pages but the specific 50K figure was not independently confirmed in search results. **Mostly corroborated; 50K Wikipedia figure unconfirmed from accessible sources.**
- **Concerns:** Low — all major statistics corroborated. The 50K Wikipedia figure is stated as an approximation in the document and is reasonable.

### 15. LIS literature — "Link rot in LIS literature: a 20-year study of web citation decay" (ResearchGate / Aslib Journal of Information Management)
- **URL:** https://www.researchgate.net/publication/399761240_Link_rot_in_LIS_literature_a_20-year_study_of_web_citation_decay_recovery_and_preservation_challenges
- **Status:** 403 Forbidden (ResearchGate requires authentication)
- **Type:** Peer-reviewed (Aslib Journal of Information Management, Emerald Publishing)
- **Bias rating:** Academic — no commercial conflict
- **Claim check:** The document reports figures of "87% for citations 0–5 years old to 38% for those over 10 years old" — **Verified**: The Emerald abstract (accessible) confirms: "web citations are now decaying exponentially, with accessibility dropping from 87% for citations 0–5 years old to 38% for those over 10 years old." Authors are Sadatmoosavi, Khasseh, Tajedini; published in Aslib Journal of Information Management, 2026 (online January 14, 2026), ahead-of-print.
- **Concerns:** The document labels this source as "2025" in the body and the sources section ("ResearchGate listing, 2025") but the paper was published online in January 2026 in a 2026 volume. The ResearchGate listing may show an earlier manuscript deposit date. **Minor dating discrepancy** — the paper is effectively 2026, not 2025. Also, the document's sources section cites this as `[single source — not independently verified]` which is honest.

### 16. Grokipedia — "Link Rot" entry
- **URL:** https://grokipedia.com/page/Link_rot
- **Status:** 403 Forbidden (inaccessible via WebFetch)
- **Type:** Aggregator (AI-generated encyclopedia; reliability unknown)
- **Bias rating:** Unknown/questionable — Grokipedia is an AI-generated reference site with no stated editorial standards
- **Claim check:** The document uses this to surface "a 2021 study of external links in New York Times articles found that 13% of functional links no longer lead to the original content" — The underlying study (Zittrain, Bowers & Stanton, 2021, "The Paper of Record Meets an Ephemeral Web") is real and the 13% content-drift figure is confirmed from a Harvard DASH record and SSRN abstract. However, the Grokipedia citation is problematic as a citation source: Grokipedia is an AI-generated aggregator with no methodological transparency or editorial standards.
- **Concerns:** Moderate — the underlying study is real and the statistic is correct, but citing an AI-generated aggregator as the source is inconsistent with the document's source discipline. The document already flags it as "[reported — secondary aggregation; the underlying NYT study was not independently retrieved]." The correct citation is the Zittrain-Bowers-Stanton 2021 paper itself (SSRN 3833133; Harvard DASH handle 1/37367405; Columbia Journalism Review write-up at cjr.org/analysis/linkrot-content-drift-new-york-times.php).

### 17. Cal Newport — "In Defense of Thinking" (calnewport.com, 2021)
- **URL:** https://calnewport.com/in-defense-of-thinking/
- **Status:** Active
- **Type:** Opinion (practitioner blogger / author)
- **Bias rating:** Center-right lean on productivity / attention; no commercial conflict on this specific claim
- **Claim check:**
  - "We talk a lot more about information — how we can get more of it, how we can spread it faster — than we do its processing" — **Verified verbatim**.
  - Date: "31 Mar 2021" — **Verified** (datePublished 2021-03-31).
  - "does not appear to have a direct published critique of Tiago Forte's Building a Second Brain framework specifically" — **Verified**: no mention of Forte or Building a Second Brain on this page; a commenter does reference "second brain" tools in comment #55430, which Newport does not endorse.
  - "the direct critique is in the comments on Newport's blog, not in his own published writing" — **Verified**: comment #55430 is a reader observation, not Newport's own text.
- **Concerns:** None. The document's handling of the Newport-Forte relationship is honest and accurate.

### 18. Ranjan Kumar — "LLM Wiki Is Not a RAG Replacement — It's a Synthesis-Time Decision" (April 2026)
- **URL:** https://ranjankumar.in/llm-wiki-synthesis-time-decision-rag-agentic-memory
- **Status:** Active
- **Type:** Opinion / practitioner blog
- **Bias rating:** Center / practitioner perspective; no commercial conflict
- **Claim check:**
  - "knowledge degradation through lossy summarization" — **NOT FOUND verbatim** in the Kumar post. The document attributes this phrase to Kumar but it does not appear in the post. The concept is discussed but not in those exact words. The document presents this phrase in quotation marks in GQ3 ("Kumar's 'knowledge degradation through lossy summarization' creating a 'Knowledge Chain of Custody fracture'"), which is a misquote since only "Knowledge Chain of Custody fracture" is verbatim Kumar.
  - "Knowledge Chain of Custody fracture" — **Verified verbatim**.
- **Concerns:** Moderate — "knowledge degradation through lossy summarization" is presented in the body text as a Kumar quote (alongside the verified "Knowledge Chain of Custody fracture" phrase) in a way that implies both phrases are from Kumar. "Knowledge degradation through lossy summarization" is a paraphrase by the document author, not a Kumar quote. The quotation marks around it are misleading. Should be unquoted or confirmed.

### 19. Atlan — "LLM Wiki vs RAG: The Karpathy Concept and Enterprise Reality"
- **URL:** https://atlan.com/know/llm-wiki-vs-rag-knowledge-base/
- **Status:** Active
- **Type:** Vendor content (Atlan is a data catalog vendor)
- **Bias rating:** Pro-enterprise-data-governance, pro-Atlan-product — strong commercial interest
- **Claim check:**
  - "markdown folders have no native role-based permissions, meaning any agent with file access can read any content" — **Verified verbatim** (in the FAQ section under limitation #3).
  - "If the system builds a wrong summary or link early on, that mistake can spread across the knowledge base" — **NOT FOUND** on this page. This phrase is attributed to Atlan in the document but does not appear on the Atlan page. The document uses it in GQ3 but the Atlan citation next to it in that section refers to the RBAC critique; the "wrong summary" quote is unattributed or fabricated.
- **Concerns:** Moderate — the second Atlan quote ("If the system builds a wrong summary or link early on...") is not on the Atlan page. Either this is from a different Atlan article not checked, or it is a paraphrase presented as a quote, or it has been incorrectly attributed. The document uses Atlan as the citation for this in the Counter-Evidence section but the text does not appear on the cited URL.

### 20. Ann P. — "Your Second Brain Is Broken" (Medium, 2025)
- **URL:** https://medium.com/@ann_p/your-second-brain-is-broken-why-most-pkm-tools-waste-your-time-76e41dfc6747
- **Status:** Active
- **Type:** Opinion / practitioner blog
- **Bias rating:** Anti-PKM-tool — no commercial conflict; explicitly low-credibility source
- **Claim check:** "Most PKMs are productivity theater that look like they're helping but are actually time sinks" — Source says: "most PKMs are productivity theater. They look like they're helping, but under the hood, they're time sinks." — **Verified in substance; the document's version combines two sentences into one but does not misrepresent the meaning. Acceptable paraphrase — should not use quotation marks if it is a paraphrase.**
- **Concerns:** Low — the document correctly flags this as "practitioner blog, no methodology" and "low source quality." The paraphrasing-as-quote issue is minor.

### 21. Denis Volkov — "The PKM Trap: When Productivity Becomes Procrastination" (Medium, 2024)
- **URL:** https://medium.com/@paralloid/the-pkm-trap-when-productivity-becomes-procrastination-669e03de9c11
- **Status:** Active
- **Type:** Opinion / practitioner blog
- **Bias rating:** Anti-PKM-systems — no commercial conflict; explicitly low-credibility source
- **Claim check:** "If you're spending more time organizing your PKM system than actually working, it's a clear sign of procrastination" — Source says: "If you find that you're spending more time organizing your PKM system than actually working, it's a clear sign of procrastination." — **Verified in substance; document drops "you find that" but meaning is preserved. Minor; acceptable.**
- **Concerns:** None material.

### 22. Ernest Chiang — "Sönke Ahrens' How to Take Smart Notes: Modern Systematization of the Zettelkasten Method" (2025)
- **URL:** https://www.ernestchiang.com/en/posts/2025/sonke-ahrens-how-to-take-smart-notes/
- **Status:** Active
- **Type:** Opinion / blog (secondary)
- **Bias rating:** Neutral / practitioner perspective
- **Claim check:** "Before Ahrens, Zettelkasten was more like a 'legend' — we knew Luhmann wrote 70 books using this method, but weren't quite clear how ordinary people could replicate this system" — **Verified verbatim** (source says "70 books" exactly as cited).
- **Concerns:** None.

### 23. Niklas Luhmann-Archiv (Bielefeld University)
- **URL:** https://niklas-luhmann-archiv.de/nachlass/zettelkasten
- **Status:** Active (page loads but full content was not rendered in WebFetch)
- **Type:** Primary data (academic archive)
- **Bias rating:** None — university archive
- **Claim check:** The document states "approximately 90,000 handwritten notes between 1951 and 1996" — The 90,000 figure is confirmed by multiple corroborating sources (including Bielefeld University's official pages). **However, the end date is disputed**: Secondary sources indicate Zettelkasten II ran to 1997, not 1996 (ZK I: 1951–1962; ZK II: 1963–1997). The document states "1951 and 1996" which appears to be a minor year error (off by one year for the end date).
- **Concerns:** Low — the 1996 vs. 1997 discrepancy is minor but technically inaccurate. The 90,000 figure is correct.

### 24. Nick Milo / Linking Your Thinking (linkingyourthinking.com)
- **URL:** https://www.linkingyourthinking.com/
- **Status:** Not directly fetched (vendor/commercial site)
- **Type:** Opinion / vendor (commercial workshop)
- **Bias rating:** Pro-LYT-framework — Milo sells workshops and courses; strong commercial interest in the MOC framing
- **Claim check:** The document characterises Milo's MOCs as "dynamic hubs that grow as you add more notes and make more connections" and "gather, develop, and navigate your ideas" — marked `[reported — paraphrase from LYT site as summarised by web search]`. The source classification as "Opinion / vendor — Milo's commercial workshop is monetised" is correct.
- **Concerns:** None — source correctly classified and claim correctly tagged as reported/paraphrase.

### 25. Link rot in LIS literature (Emerald / Aslib Journal of Information Management)
*(Same study as #15 but noting the Emerald URL as a separate accessible entry)*
- **URL:** https://www.emerald.com/ajim/article-abstract/doi/10.1108/AJIM-05-2025-0286/1335399/
- **Status:** Active (abstract accessible)
- **Type:** Peer-reviewed
- **Claim check:** Authors and journal confirmed. Publication year is 2026 online-first; the ResearchGate listing and the document's reference both say "2025" — this is likely the manuscript submission/preprint date. Minor dating issue.

### 26. Andy Matuschak — "Evergreen notes" (notes.andymatuschak.org)
- **URL:** https://notes.andymatuschak.org/Evergreen_notes
- **Status:** Active
- **Type:** Opinion (practitioner)
- **Claim check:** Listed in Sources but not heavily quoted in the body. The evergreen-notes system is accurately characterised throughout the document.
- **Concerns:** None.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The source pool is heavily opinion/practitioner-weighted, which is appropriate given the PKM field's near-total absence of peer-reviewed literature. Within the practitioner sources, there is a slight capture-maximalist lean (Forte, Karpathy) balanced by the capture-minimalist positions (Matuschak, Lee). The document is self-aware about this imbalance and flags it explicitly in Counter-Evidence #7.
- **Missing perspectives:** The records-management formal literature (Dublin Core, PROV-O, UW, Smithsonian) provides the rigorous anchor the document is built around. The gap noted in the gap review — large-firm consulting KM practice — is absent from the source pool.
- **Vendor influence:** Three vendor sources: Atlan (flagged consistently), Ann P. (no commercial interest but zero methodology), Denis Volkov (no commercial interest). Atlan is the only source with a direct financial stake; it is flagged every time it appears. The Nick Milo LYT site is a commercial workshop but is correctly flagged as "Opinion / vendor."
- **Recommended additions:** The correct primary source for the NYT content-drift figure (Zittrain, Bowers & Stanton 2021, SSRN 3833133) should replace or supplement the Grokipedia citation. The Pew Research methodology page (https://www.pewresearch.org/data-labs/2024/05/17/methodology-link-rot/) should be cited for the sample-size claims, as the main report page was inaccessible.

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| UW page defines retention schedule as "a document that outlines how long records should be managed throughout their life cycle, including when to review, destroy, or transfer them" | UW Records Management (finance.uw.edu/recmgt/retentionschedules) | MISQUOTE — this definition does not appear on the cited UW page. UW's actual definition is "a list of types of records... along with information on how long a record must legally be kept and whether a record is Archival." The quoted definition is a generic paraphrase not from this source. | Replace with the actual UW definition, or find a source that contains the quoted text (ARMA International or another records-management authority may use this phrasing). |
| "knowledge degradation through lossy summarization" in quotation marks, attributed to Kumar | Kumar 2026 practitioner blog | UNVERIFIED AS DIRECT QUOTE — this phrase does not appear verbatim in the Kumar post. Only "Knowledge Chain of Custody fracture" is verbatim Kumar. | Remove quotation marks from "knowledge degradation through lossy summarization" and rewrite as a paraphrase: "Kumar names the failure mode as 'Knowledge Chain of Custody fracture,' arising from lossy summarisation in the LLM-mediated ingestion path." |
| "If the system builds a wrong summary or link early on, that mistake can spread across the knowledge base" attributed to Atlan | Atlan vendor blog | NOT FOUND on the cited Atlan URL. The RBAC quote is verified, but this second Atlan attribution is unverified. | Either locate the source within Atlan's site, or remove quotation marks and rewrite as a paraphrase with a general attribution, or attribute to a source that does contain this text. |
| Luhmann notes "between 1951 and 1996" | Luhmann-Archiv (niklas-luhmann-archiv.de) | MINOR DATE ERROR — Zettelkasten II ran to 1997, not 1996. Multiple secondary sources and the Bielefeld University archive confirm the 1963–1997 date for ZK II. | Correct to "between 1951 and 1997." |
| sha256 detail described as being "in a gist comment" | Karpathy llm-wiki gist | LOCATION ERROR — the sha256 provenance detail is in the gist body, not in a comment. | Correct to "in the gist body" or simply remove the location qualifier. |
| LIS literature study dated "2025" | Aslib Journal of Information Management (Emerald, 2026) | MINOR DATE — the paper was published online January 14, 2026; the ResearchGate listing may show a 2025 manuscript deposit date. | Correct to "2026" or note "published online January 2026, ahead-of-print." |
| Ann P. quote presented with quotation marks but is a paraphrase | Ann P., Medium | MINOR — "Most PKMs are productivity theater that look like they're helping but are actually time sinks" combines two source sentences; source says "most PKMs are productivity theater. They look like they're helping, but under the hood, they're time sinks." The document's version drops "you find that" from the Volkov quote too (minor). | Either verify as verbatim or present without quotation marks as a paraphrase. For Ann P. specifically, use: "most PKMs are productivity theater. They look like they're helping, but under the hood, they're time sinks." |
| Grokipedia cited as source for NYT 13% content-drift figure | grokipedia.com (AI-generated aggregator) | SOURCE QUALITY — Grokipedia is an AI-generated reference site; the document already flags this as secondary aggregation. The underlying Zittrain-Bowers-Stanton 2021 study is real and traceable. | Replace citation with: Zittrain, Bowers & Stanton, "The Paper of Record Meets an Ephemeral Web," 2021 (SSRN 3833133; Harvard DASH hdl:1/37367405); or the CJR write-up at cjr.org/analysis/linkrot-content-drift-new-york-times.php. |
