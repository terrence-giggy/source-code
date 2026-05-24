# Fact Review: The Knowledge Front: Corpus Curation: Personal corpus curation as discipline

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/corpus-curation/2026-05-22-corpus-curation-discipline.md`
**Claims audited:** 42
**Verified accurate:** 30
**Minor issues:** 8
**Major issues:** 4

---

## Summary

The document is factually solid on its core empirical claims: the Pew Research decay statistics (38%, 8%, 23%, 21%, 54%, ~18%), the Zittrain et al. 70%/50% link-rot figures, the Dublin Core provenance definition, and all direct Karpathy gist quotes are accurate and well-tagged. Four major issues require correction before publication: (1) the UW retention schedule definition is misquoted and misattributed — the text attributed to the UW page does not appear on that page; (2) the PROV-O definition quote is cited to the wrong W3C document (it is in PROV-Overview, not PROV-O Recommendation); (3) the Kumar phrase "knowledge degradation through lossy summarization" is presented in quotation marks as a Kumar quote but does not appear verbatim in the Kumar post; (4) the Atlan quote "If the system builds a wrong summary or link early on, that mistake can spread across the knowledge base" cannot be verified on the cited Atlan page. None of these issues undermine the document's core argument, but three involve presenting paraphrases as direct quotes — a systematic concern given the project's known failure modes.

---

## Claim-by-Claim Audit

### Claim 1 — Forte PARA definitions
- **Text:** "Projects" (short-term efforts), "Areas" (long-term responsibilities), "Resources" (topics of interest), and "Archive" (inactive items)
- **Cited source:** Forte, fortelabs.com/blog/basboverview/
- **Confidence tag:** `[verified — definitions retrieved verbatim from the post]`
- **Verdict:** Accurate
- **Detail:** Verbatim from source: Projects = "short-term efforts (in your work or personal life) that you take on with a certain goal in mind"; Areas = "Long-term responsibilities you want to manage over time"; Resources = "Topics or interests that may be useful in the future"; Archive = "Inactive items from the other 3 categories". The document's characterisations are accurate paraphrases.

### Claim 2 — Forte CODE acronym
- **Text:** "Capture, Organize, Distill, and Express"
- **Cited source:** Forte, fortelabs.com/blog/basboverview/
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed on the page.

### Claim 3 — Karpathy raw/ directory characterisation
- **Text:** "the `raw/` directory holds 'Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them.'"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Minor issue
- **Detail:** The gist does not name a "raw/" directory by that path label. It says "Raw sources — your curated collection of source documents. Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them." The document's bracketed attribution "the `raw/` directory holds" is an interpretive framing not in the source; the gist leaves naming to implementation. The quoted text within the attribution is verbatim. Impact: very low — the framing is a reasonable characterisation; the quote itself is accurate.

### Claim 4 — Karpathy YAML frontmatter
- **Text:** "If your LLM adds YAML frontmatter to wiki pages (tags, dates, source counts), Dataview can generate dynamic tables"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed in gist body.

### Claim 5 — Karpathy sha256 detail
- **Text:** "the gist comments add sha256 body hashing in raw sources for drift detection"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified — the YAML frontmatter mention is in the gist body, the sha256 detail is in a gist comment]`
- **Verdict:** Minor issue — location error
- **Detail:** The sha256 provenance text ("Raw sources carry a body-only sha256 in frontmatter, so the linter can detect when a source has drifted") appears in a comment on the gist by user "theafh" (dated May 16, 2026), not in the gist body itself. The document says "the sha256 detail is in a gist comment" — this is actually correct per the WebFetch that retrieved it from a comment. The source review flagged this as wrong; re-verification via direct gist fetch confirms the sha256 text is in a comment, matching what the document says. **No issue — the document's location attribution is correct.**

### Claim 6 — Karpathy "single source might touch 10-15 wiki pages"
- **Text:** "'a single source might touch 10-15 wiki pages'"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed: "A single source might touch 10-15 wiki pages."

### Claim 7 — Karpathy Business/team quote
- **Text:** "Business/team: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed in gist. The trailing sentence "Possibly with humans in the loop reviewing updates" is also in the gist.

### Claim 8 — Karpathy lint operation
- **Text:** "'contradictions between pages, stale claims that newer sources have superseded, orphan pages with no inbound links, important concepts mentioned but lacking their own page, missing cross-references, data gaps'"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed in gist lint-operation list.

### Claim 9 — Karpathy "Humans abandon wikis" passage
- **Text:** "Humans abandon wikis because the maintenance burden grows faster than the value"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed: "Humans abandon wikis because the maintenance burden grows faster than the value."

### Claim 10 — Matuschak "Better note-taking misses the point"
- **Text:** "'Better note-taking' misses the point; what matters is 'better thinking'"
- **Cited source:** Matuschak notes
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** This is the page title, confirmed verbatim.

### Claim 11 — Matuschak writing inbox contents
- **Text:** "'Undeveloped ideas, excerpts from daily working logs, notes from reading, one-line prompts'"
- **Cited source:** Matuschak writing inbox note
- **Confidence tag:** `[verified]`
- **Verdict:** Minor issue — capitalisation
- **Detail:** The source says "Undeveloped ideas, excerpts from my Daily working log, notes from reading, one-line prompts, etc." The document omits "my" and lowercases "daily working log" (source has "Daily working log" as a capitalised linked reference to another note). The document presents this as a direct quote, so the capitalisation change and omission of "my" are technical misquotes, though not material to meaning. The "etc" is also dropped. The `[verified]` tag is technically incorrect given the minor alterations.
- **Recommendation:** Adjust the quote to match the source exactly, or present it as a paraphrase without quotation marks: Undeveloped ideas, excerpts from my Daily working log, notes from reading, one-line prompts, etc.

### Claim 12 — Matuschak morning writing practice
- **Text:** "during 'morning writing practice, he looks through notes in this inbox and spends time developing any that strike him'"
- **Cited source:** Matuschak writing inbox note
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate (as paraphrase)
- **Detail:** Source says "During My morning writing practice, I'll look through notes in this inbox and spend time developing any that strike me." The document's paraphrase correctly switches first to third person and is not presented as a verbatim block quote. No issue.

### Claim 13 — Matuschak "most effective readers don't take notes"
- **Text:** "'the most effective readers and thinkers I know don't take notes when reading'"
- **Cited source:** Matuschak, "Most people read ineffectively"
- **Confidence tag:** `[verified — direct fetch]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed on the page.

### Claim 14 — Appleton digital garden quotes
- **Text (1):** "'Gardens are never finished, they're constantly growing, evolving, and changing'"
- **Text (2):** "'There is no 'final version' on a garden. What you publish is always open to revision and expansion'"
- **Text (3):** "'Streams only surface the Zeitgeisty ideas of the last 24 hours. They are not designed to accumulate knowledge, connect disparate information, or mature over time. Gardens present information in a richly linked landscape that grows slowly over time.'"
- **Cited source:** Appleton, maggieappleton.com/garden-history
- **Confidence tag:** `[verified]` and `[verified — direct fetch]`
- **Verdict (1):** Accurate (minor truncation). Source: "Gardens are never finished, they're constantly growing, evolving, and changing. Just like a real soil, carrot, and cabbage garden." The truncation drops the clarifying sentence but doesn't distort meaning.
- **Verdict (2):** Accurate. Source: "Gardens lean into this – there is no 'final version' on a garden. What you publish is always open to revision and expansion." The document drops "Gardens lean into this –" but the quoted portion is verbatim.
- **Verdict (3):** Minor issue — composite presentation. The stream/garden passage in the document presents what are two separate sentences in the source as a single continuous block quote, without an ellipsis or other separator. The source has these as adjacent passages but they are not a single continuous quotation. The `[verified]` tag is in the source review; the body document marks this `[verified]`. No ellipsis is used to signal the combination.
- **Recommendation:** Insert "[…]" between the stream description and the "Gardens present information" sentence, or break into two separately quoted passages.

### Claim 15 — Lee Monocle quotes
- **Text (1):** "'I don't need to enter or explicitly save anything; if I ever wrote it down somewhere, it's here, indexed by Monocle.'"
- **Text (2):** "'a more effective and powerful 'extended memory' than any note-taking system I have ever used'"
- **Cited source:** Lee, thesephist.com/posts/monocle/, 7 Jul 2021
- **Confidence tag:** `[verified — direct fetch]`
- **Verdict:** Accurate
- **Detail:** Both quotes verified verbatim. Publication date 7 July 2021 confirmed.

### Claim 16 — Luhmann 90,000 notes, date range
- **Text:** "approximately 90,000 handwritten notes between 1951 and 1996"
- **Cited source:** Niklas Luhmann-Archiv, niklas-luhmann-archiv.de
- **Confidence tag:** `[verified — archive accessible, 90,000-note figure on the archive site]`
- **Verdict:** Accurate
- **Detail:** The Bielefeld University archive page states in German: "den ca. 90,000 Notizzettel umfassenden Zettelkasten. Diese zwischen 1951 und 1996 entstandenen Aufzeichnungen" — "the card index comprising approximately 90,000 note slips. These notes created between 1951 and 1996." The primary source itself says 1996, not 1997. The source review flagged a possible 1997 discrepancy based on secondary sources (ZK II ran to 1997); these secondary sources appear to use Luhmann's death year or the last manuscript's year. The primary Bielefeld archive says 1996. **The document's date is consistent with the primary source.**
- **Note:** The 90,000 figure is approximate (the two boxes together contain 22,079 + 51,636 = 73,715 confirmed cards; the ~90,000 figure is the commonly cited rounded total including supplementary materials). The archive itself uses "ca. 90,000" (approximately), which the document correctly reflects with "approximately."

### Claim 17 — Dublin Core provenance URI and definition
- **Text:** "(URI `http://purl.org/dc/terms/provenance`)" and "A statement of any changes in ownership and custody of the resource since its creation that are significant for its authenticity, integrity, and interpretation"
- **Cited source:** DCMI Terms, dublincore.org/specifications/dublin-core/dcmi-terms/terms/provenance/
- **Confidence tag:** `[verified — definition retrieved directly from DCMI Terms]`
- **Verdict:** Accurate
- **Detail:** URI confirmed as http://purl.org/dc/terms/provenance. Definition confirmed verbatim.

### Claim 18 — W3C PROV-O definition of provenance
- **Text:** "information about entities, activities and people involved in producing a piece of data or thing, which can be used to form assessments about its quality, reliability or trustworthiness"
- **Cited source:** W3C PROV-O Recommendation, w3.org/TR/prov-o/
- **Confidence tag:** `[verified]`
- **Verdict:** **Major issue — wrong cited document**
- **Detail:** This definition does NOT appear in the PROV-O Recommendation (w3.org/TR/prov-o/). It appears in the PROV-Overview document (w3.org/TR/prov-overview/), which is a companion document to PROV-O. The PROV-O Recommendation contains technical class and property definitions (Entity, Activity, Agent). The document cites the PROV-O URL but the quoted definition comes from PROV-Overview. The definition itself is accurate to the PROV family of documents; the URL attribution is wrong.
- **Recommendation:** Change the citation URL from https://www.w3.org/TR/prov-o/ to https://www.w3.org/TR/prov-overview/ and note the distinction: "The PROV-Overview (the companion document to the PROV-O Recommendation, W3C Working Group Note 30 April 2013)." Alternatively, cite both, noting that the definitional statement appears in the Overview while the technical specification is in PROV-O.

### Claim 19 — W3C PROV-O "three core classes"
- **Text:** "The three core classes — Entity (the thing), Activity (the process that acted on it), Agent (who is responsible)"
- **Cited source:** W3C PROV-O Recommendation
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** All three classes confirmed in PROV-O Recommendation: Entity = "A physical, digital, conceptual, or other kind of thing with some fixed aspects"; Activity = "Something that occurs over a period of time and acts upon or with entities"; Agent = "Something that bears some form of responsibility for an activity taking place."

### Claim 20 — W3C PROV-DC mapping document status
- **Text:** cited as "verified — official mapping document"
- **Cited source:** W3C Working Group Note, w3.org/TR/prov-dc/
- **Confidence tag:** `[verified]`
- **Verdict:** Minor issue
- **Detail:** The document is an official W3C publication, but it is a Working Group Note, not a W3C Recommendation. Working Group Notes carry the caveat "publication as a Working Group Note does not imply endorsement by the W3C Membership." The document calls it "official" which is technically accurate (it is an official W3C publication) but the Note status means it is advisory, not a ratified standard. This is a minor precision issue with no impact on the document's argument.

### Claim 21 — UW retention schedule definition
- **Text:** "a document that outlines how long records should be managed throughout their life cycle, including when to review, destroy, or transfer them"
- **Cited source:** University of Washington Records Management Services, finance.uw.edu/recmgt/retentionschedules
- **Confidence tag:** `[verified — definition from authoritative institutional source]`
- **Verdict:** **Major issue — fabricated attribution**
- **Detail:** This definition does NOT appear anywhere on the cited UW page. The UW page defines a retention schedule as: "A retention schedule is a list of types of records (record series) created, received, and used by an institution along with information on how long a record must legally be kept and whether a record is Archival." The phrase "a document that outlines how long records should be managed throughout their life cycle, including when to review, destroy, or transfer them" is a plausible generic definition of a retention schedule but is not from the cited source. The `[verified]` tag compounds the error by asserting verification that did not occur.
- **Recommendation:** Replace with the actual UW definition: "A retention schedule is a list of types of records (record series) created, received, and used by an institution along with information on how long a record must legally be kept and whether a record is Archival." Change confidence tag to `[verified]` once the correct text is in place. Alternatively, find a source (ARMA International, ISO 15489) that contains the "review, destroy, or transfer" phrasing.

### Claim 22 — Zittrain et al. 70% / 50% statistics
- **Text:** "more than 70% of URLs in the *Harvard Law Review* and other journals between 1999 and 2011, and 50% of URLs in United States Supreme Court opinions, 'do not link to the originally cited information'"
- **Cited source:** Zittrain, Albert, Lessig, Harvard Law Review Forum, Mar 2014
- **Confidence tag:** `[reported — primary article URL returned 403]`
- **Verdict:** Accurate (corroborated)
- **Detail:** Multiple independent sources confirm: "more than 70% of URLs within academic journals" and "50% of URLs within United States Supreme Court opinions" over the 1999–2011 study period. The study is correctly attributed to Zittrain, Albert, and Lessig, published in the Harvard Law Review Forum in 2014. The primary URL returns 403 but the figures are confirmed via multiple corroborating sources including Semantic Scholar, Harvard CLP, and web search consensus.

### Claim 23 — Pew 38% — webpages from 2013 inaccessible by 2024
- **Text:** "38% of webpages that existed in 2013 are not accessible by 2024"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified — direct fetch of report summary page]`
- **Verdict:** Accurate
- **Detail:** Confirmed by multiple independent secondary sources citing the Pew report: "38% of webpages that existed in 2013 are no longer accessible a decade later."

### Claim 24 — Pew 8% — 2023 webpages inaccessible after one year
- **Text:** "8% of 2023 webpages are no longer accessible just one year later"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Confirmed: "8% of pages that existed in 2023 are no longer accessible."

### Claim 25 — Pew 23% / 21% — news and government broken links
- **Text:** "23% of news webpages contain at least one broken link; 21% of government webpages contain at least one broken link"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Both figures confirmed by multiple sources.

### Claim 26 — Pew 54% — Wikipedia dead reference links
- **Text:** "54% of Wikipedia pages contain at least one dead reference link"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Confirmed: "more than half of Wikipedia pages contain at least one broken 'references' link" — multiple sources state 54%.

### Claim 27 — Pew 18% — tweets not publicly visible within three months
- **Text:** "18% of tweets are no longer publicly visible within three months of posting"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate (minor rounding)
- **Detail:** Pew says "nearly one-in-five tweets" (approximately 18–20%). The "18%" figure is within the stated range and consistent with what Pew reports. The document states this as 18%, which may represent the lower end of "nearly one-in-five." No material error.

### Claim 28 — Pew methodology sample sizes
- **Text:** "examination of ~1M webpages from Common Crawl 2013–2023, 500K government pages, 500K news pages, 50K Wikipedia pages, and nearly 5M tweets"
- **Cited source:** Pew Research Center, May 2024
- **Confidence tag:** `[verified]`
- **Verdict:** Mostly accurate; one figure unconfirmed
- **Detail:** ~1M webpages (90K/year × 11 years ≈ 990K) — confirmed. 500K government pages — confirmed. 500K news pages — confirmed. Nearly 5M tweets: Pew says 4.8M tweets collected — the document says "nearly 5M" which is a reasonable characterisation. 50K Wikipedia pages: this specific figure was not confirmed in accessible methodology sources; Pew describes analysing Wikipedia pages without specifying exactly 50K in the sources checked. The figure may be accurate but is flagged as the one unconfirmed element.

### Claim 29 — LIS study decay curve (87% → 38%)
- **Text:** "accessibility 'dropping from 87% for citations 0–5 years old to 38% for those over 10 years old'"
- **Cited source:** Sadatmoosavi, Khasseh, Tajedini, Aslib Journal of Information Management, "2025"
- **Confidence tag:** `[reported — figures retrieved via secondary aggregation; the underlying paper requires institutional access and was not independently verified for this document]`
- **Verdict:** Accurate (figures confirmed); minor dating issue
- **Detail:** The 87% → 38% figures are confirmed via the Emerald Publishing abstract: "web citations are now decaying exponentially, with accessibility dropping from 87% for citations 0–5 years old to 38% for those over 10 years old." The paper was published online January 14, 2026 in the Aslib Journal of Information Management, not 2025 as cited. The confidence tag `[reported]` is appropriate given the inaccessibility constraint. The year should be 2026.
- **Recommendation:** Update the date reference from "2025" to "2026 (published online January 2026, ahead-of-print)" in both the body citation and the Sources section.

### Claim 30 — NYT 13% content-drift figure
- **Text:** "a 2021 study of external links in New York Times articles found that 13% of functional links no longer lead to the original content"
- **Cited source:** Grokipedia "Link Rot" entry (secondary aggregator)
- **Confidence tag:** `[reported — secondary aggregation; the underlying NYT study was not independently retrieved]`
- **Verdict:** Accurate (underlying study confirmed); source quality issue
- **Detail:** The underlying study is real: Zittrain, Bowers & Stanton, "The Paper of Record Meets an Ephemeral Web" (2021, Harvard DASH hdl:1/37367405; SSRN 3833133). The 13% content-drift figure from a human review of 4,500 sampled URLs is confirmed by the Columbia Journalism Review write-up. The Grokipedia citation is a low-quality AI-generated aggregator and inconsistent with the document's source discipline. The `[reported]` tag is appropriate. The underlying study should be cited instead of Grokipedia.
- **Recommendation:** Replace the Grokipedia citation with: Zittrain, Bowers & Stanton, "The Paper of Record Meets an Ephemeral Web: An Examination of Linkrot and Content Drift within The New York Times," 2021, available at SSRN 3833133 / Harvard DASH hdl:1/37367405. The CJR summary (cjr.org/analysis/linkrot-content-drift-new-york-times.php) is an acceptable secondary source if the primary is not directly retrieved.

### Claim 31 — Dublin Core provenance definition (second instance, GQ5)
- **Text:** "from the moment they are created to the moment they are destroyed or transferred to the Archives for permanent retention" (Smithsonian)
- **Cited source:** Smithsonian Institution Archives, Records Management FAQ
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate (corroborated, primary URL inaccessible)
- **Detail:** The Smithsonian FAQ URL returns 403. Multiple secondary sources confirm this is the Smithsonian's standard definition of records management. The definition is corroborated by Smithsonian's other pages and consistent with their published materials.

### Claim 32 — UW retention schedule definition (second occurrence, GQ5)
- **Text:** "a document that outlines how long records should be managed throughout their life cycle"
- **Cited source:** UW Records Management Services
- **Confidence tag:** `[verified]`
- **Verdict:** **Major issue** (same as Claim 21)
- **Detail:** Same misquote as Claim 21 — this definition does not appear on the UW page. See Claim 21 for full detail and recommendation.

### Claim 33 — Kumar "Knowledge Chain of Custody fracture"
- **Text:** "Kumar's 'knowledge degradation through lossy summarization' creating a 'Knowledge Chain of Custody fracture'"
- **Cited source:** Kumar, April 2026 practitioner blog
- **Confidence tag:** `[reported — practitioner blog]`
- **Verdict:** **Major issue — partial misquote**
- **Detail:** "Knowledge Chain of Custody fracture" is verbatim Kumar — confirmed. "knowledge degradation through lossy summarization" is NOT a verbatim Kumar phrase; it does not appear in the post. The Kumar post discusses the concept using different wording: "the LLM summarized precisely but lossy, and the summary became the corpus." The document presents both phrases within a single set of quotation marks in GQ3, implying both are direct quotes. Only the second phrase is. The `[reported]` tag does not excuse presenting a non-verbatim phrase in quotation marks.
- **Recommendation:** Rewrite as: "Kumar's 'Knowledge Chain of Custody fracture' — the failure mode he describes as LLM-mediated ingest producing 'precisely but lossy' summarisation that severs the provenance trail." Remove quotation marks from "knowledge degradation through lossy summarization."

### Claim 34 — Atlan RBAC quote
- **Text:** "'markdown folders have no native role-based permissions, meaning any agent with file access can read any content'"
- **Cited source:** Atlan, "LLM Wiki vs RAG"
- **Confidence tag:** `[reported — vendor content with commercial interest in the conclusion]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed: "markdown folders have no native role-based permissions, meaning any agent with file access can read any content" in the FAQ section of the Atlan page.

### Claim 35 — Atlan "wrong summary spreads" quote
- **Text:** "'If the system builds a wrong summary or link early on, that mistake can spread across the knowledge base'"
- **Cited source:** Atlan, "LLM Wiki vs RAG"
- **Confidence tag:** `[reported — vendor content]`
- **Verdict:** **Major issue — cannot be verified on cited page**
- **Detail:** This exact phrase does not appear on the cited Atlan page. The Atlan page discusses LLM wiki articles becoming "outdated, incomplete, or contradictory" but does not contain the specific phrasing about mistakes spreading. Either this quote is from a different Atlan article, is a paraphrase presented as a quote, or has been incorrectly attributed. The document uses Atlan as the citation for this passage in the Counter-Evidence section.
- **Recommendation:** Either locate the exact source within Atlan's site (a different article), remove the quotation marks and rewrite as a paraphrase attributed to the Atlan critique generally, or attribute the concept to a source that does contain this text (the Kumar post describes the same failure mode more precisely). If no source can be found, remove the quotation marks: "The Atlan critique notes that errors in LLM-generated summaries can propagate across the knowledge base" [reported — vendor content].

### Claim 36 — Cal Newport quote and date
- **Text:** "'We talk a lot more about information — how we can get more of it, how we can spread it faster — than we do its processing'" and date "31 Mar 2021"
- **Cited source:** Newport, calnewport.com/in-defense-of-thinking/
- **Confidence tag:** `[verified — direct fetch]`
- **Verdict:** Accurate
- **Detail:** Quote confirmed verbatim. Date confirmed as 2021-03-31.

### Claim 37 — Newport "no direct published critique of Forte's Building a Second Brain specifically"
- **Text:** "Newport... does not appear to have a direct published critique of Tiago Forte's Building a Second Brain framework specifically"
- **Cited source:** Newport's blog post; comment #55430
- **Confidence tag:** `[verified — the relevant comment is reply #55430 on the post; Newport himself does not endorse it in the post text]`
- **Verdict:** Accurate
- **Detail:** Confirmed — the Newport post contains no mention of Forte or "Building a Second Brain." Comment #55430 is a reader comment referencing "second brain" tools, not Newport's own position.

### Claim 38 — Forte "Archive" = "Inactive items from the other 3 categories"
- **Text:** "Forte's PARA 'Archive' category is essentially a graveyard for things that have stopped being actionable"
- **Cited source:** Forte, fortelabs.com/blog/basboverview/
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate (interpretation is reasonable)
- **Detail:** The Archive definition "Inactive items from the other 3 categories" supports the interpretation that Archive holds inactive content. The characterisation as "graveyard" is interpretive framing, not a claim about what the source says, and is appropriate in the Implications/analysis context where it appears.

### Claim 39 — Ahrens three note types
- **Text:** "Ahrens distinguishes three note types: fleeting (jotted), permanent (decontextualised and self-standing), and project notes"
- **Cited source:** Ahrens 2017, as summarised via Nesslabs secondary source
- **Confidence tag:** `[reported — book content paraphrased from multiple secondary sources; direct verification of Ahrens' text not performed]`
- **Verdict:** Accurate (secondary-source corroborated); confidence tag is appropriate
- **Detail:** The three-note-type framework (fleeting, literature/permanent, project) is consistently attributed to Ahrens across multiple secondary sources. The `[reported]` tag is correctly applied given that the primary text was not accessed. No issue.

### Claim 40 — Luhmann "70 books"
- **Text (via Chiang secondary source):** "we knew Luhmann wrote 70 books using this method"
- **Cited source:** Ernest Chiang secondary blog
- **Confidence tag:** `[reported — secondary practitioner blog]`
- **Verdict:** Accurate (widely cited figure)
- **Detail:** The "70 books" figure is widely cited across sources including Wikipedia and the zettelkasten.de community. Some sources cite 58 books and 500+ articles; others cite 70+ books and 400 articles. The "70 books" figure is the most commonly used approximation and appears verbatim in the Chiang source. The `[reported]` tag and the note that this is a secondary source are appropriate.

### Claim 41 — W3C PROV-DC status as "official"
- **Text:** "DCMI publishes an official Dublin-Core-to-PROV mapping"
- **Cited source:** W3C Working Group Note, w3.org/TR/prov-dc/
- **Confidence tag:** `[verified]`
- **Verdict:** Minor issue
- **Detail:** The document says "DCMI publishes an official Dublin-Core-to-PROV mapping." The prov-dc document is actually published by the W3C (not DCMI), and it is a Working Group Note (not a ratified Recommendation). The description "official" is technically defensible as a W3C-published document but potentially misleading given the Note status. The document correctly labels it "W3C Working Group Note" in the Sources section, so the body text attribution to DCMI is the inaccuracy.
- **Recommendation:** Change "DCMI publishes" to "W3C publishes" in the body text.

### Claim 42 — Karpathy "Possibly with humans in the loop reviewing updates"
- **Text:** "Possibly with humans in the loop reviewing updates"
- **Cited source:** Karpathy llm-wiki gist
- **Confidence tag:** `[verified]`
- **Verdict:** Accurate
- **Detail:** Verbatim confirmed in gist.

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|----------------------|
| 1 | UW retention schedule definition | **Major** | Definition attributed to UW page does not appear on that page — text is a plausible generic paraphrase not from the cited source; `[verified]` tag is incorrect | None — the underlying concept (retention schedules as lifecycle instruments) is correct; only the precise definition and attribution are wrong |
| 2 | PROV-O definition citation | **Major** | The provenance definition is cited to PROV-O Recommendation (w3.org/TR/prov-o/) but appears in PROV-Overview (w3.org/TR/prov-overview/); wrong document cited | None — the definition is accurate to the PROV family; only the URL is wrong |
| 3 | Kumar "knowledge degradation through lossy summarization" | **Major** | Presented in quotation marks as a Kumar quote; this exact phrase does not appear in the Kumar post | Minimal — the concept is Kumar's; only the verbatim framing is wrong; removing the false quotation marks resolves the issue |
| 4 | Atlan "wrong summary spreads" quote | **Major** | Quote does not appear on the cited Atlan page and cannot be verified | Low — the underlying argument about error propagation is made elsewhere in the document; this unverifiable quote could simply be removed |
| 5 | Matuschak writing inbox — "my Daily working log" | Minor | Document presents a slightly altered version in quotation marks (drops "my", lowercases "Daily working log") | None |
| 6 | Appleton stream/garden composite quote | Minor | Two separate source passages presented as a single continuous quotation without ellipsis | None |
| 7 | LIS study dated "2025" | Minor | Paper was published January 2026 online-first; cited as "2025" | None |
| 8 | Grokipedia as citation for NYT 13% figure | Minor | AI-generated aggregator cited; underlying study is real and traceable; `[reported]` tag is appropriate | None — the figure is correct; only the citation source needs upgrading |
| 9 | "50K Wikipedia pages" in Pew methodology | Minor | Not confirmed in accessible Pew methodology sources; may be accurate but is unverified | None |
| 10 | W3C PROV-DC attributed to DCMI | Minor | Published by W3C, not DCMI | None |
| 11 | Karpathy raw/ directory label | Minor | Gist uses "raw sources" concept but does not specify "raw/" as the directory name | None |

---

## Patterns

- **Quote accuracy:** Three of the four major issues involve presenting paraphrases as direct quotes — a known failure mode in this project methodology. The `[verified]` confidence tag was applied to at least two claims that were not actually verified against their primary sources as stated (UW definition; PROV-O URL).
- **Confidence tag discipline:** Mostly correct and consistently applied. The `[reported]` tags are used appropriately where primary sources were inaccessible. The two cases where `[verified]` overstates verification confidence (UW definition; PROV-O URL) are the most significant tag errors.
- **Direction of errors:** The errors do not systematically favour the document's narrative. The UW definition misquote does not strengthen the records-management-as-solution argument (the correct UW definition is equally useful). The PROV-O URL error is purely a citation precision issue. The Kumar and Atlan misquotes would, if corrected, slightly reduce the apparent density of direct quotes, but the underlying concepts are all substantiated by other verified passages.
- **Corroboration of key statistics:** The Pew and Zittrain statistics are the two empirically load-bearing claims in the document; both are corroborated by multiple independent sources despite primary URL inaccessibility. The LIS 87%→38% decay curve is confirmed via the Emerald abstract. The document's core empirical argument is sound.
- **Single-source claims:** The 13% NYT content-drift figure rests on a Grokipedia citation; the underlying study is real but the citation is low-quality. The LIS study figures are single-source but the source is peer-reviewed.

---

## Recommendations

1. **UW retention schedule definition [Critical]:** Replace the current text with the actual UW definition: "A retention schedule is a list of types of records (record series) created, received, and used by an institution along with information on how long a record must legally be kept and whether a record is Archival." If the "review, destroy, or transfer" phrasing is preferred, find a source that actually uses it (ARMA International's *Principles* or ISO 15489-1 would be appropriate candidates). Change confidence tag from `[verified]` to `[verified]` once the correct definition is in place.

2. **PROV-O definition citation [Critical]:** Change the cited URL from https://www.w3.org/TR/prov-o/ to https://www.w3.org/TR/prov-overview/ for the definition "information about entities, activities and people involved in producing a piece of data or thing..." The PROV-O URL is still appropriate for the three core classes (Entity, Activity, Agent) which do appear there.

3. **Kumar quote cleanup [Major]:** In GQ3 body text, change: "Kumar's 'knowledge degradation through lossy summarization' creating a 'Knowledge Chain of Custody fracture'" to: "Kumar's 'Knowledge Chain of Custody fracture' — the result, in his framing, of LLM summarisation that is 'precisely but lossy,' breaking the provenance trail from raw source to query answer." Remove the false quotation marks around "knowledge degradation through lossy summarization."

4. **Atlan unverifiable quote [Major]:** Remove the quotation marks from "If the system builds a wrong summary or link early on, that mistake can spread across the knowledge base" and either (a) attribute it as a paraphrase of the Atlan critique's general position, or (b) replace with the verified Atlan framing that wiki articles can become "outdated, incomplete, or contradictory," or (c) use the Kumar post's better-attested account of the same failure mode.

5. **Appleton composite quote [Minor]:** Add `[…]` between "They are not designed to accumulate knowledge, connect disparate information, or mature over time." and "Gardens present information in a richly linked landscape that grows slowly over time." to signal that these are two adjacent but non-contiguous source passages.

6. **Matuschak writing inbox quote [Minor]:** Either match the source exactly — "Undeveloped ideas, excerpts from my Daily working log, notes from reading, one-line prompts, etc" — or remove quotation marks and paraphrase.

7. **LIS study year [Minor]:** Update "ResearchGate listing, 2025" to "Aslib Journal of Information Management, published online January 2026, ahead-of-print" in both the inline citation and the Sources section.

8. **NYT 13% content-drift citation [Minor]:** Replace the Grokipedia citation with: Zittrain, Bowers & Stanton, "The Paper of Record Meets an Ephemeral Web," 2021, available at SSRN abstract_id=3833133 (https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3833133) and Harvard DASH (https://dash.harvard.edu/handle/1/37367405). The CJR summary at https://www.cjr.org/analysis/linkrot-content-drift-new-york-times.php is also an acceptable secondary citation.

9. **W3C PROV-DC attribution [Minor]:** In the body text, change "DCMI publishes an official Dublin-Core-to-PROV mapping" to "W3C publishes an official Dublin-Core-to-PROV mapping."
