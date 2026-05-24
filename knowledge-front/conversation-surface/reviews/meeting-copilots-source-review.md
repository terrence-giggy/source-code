# Source Review: The Knowledge Front: The Conversation Surface: Meeting copilots, sales-engineering tooling, the affordance-shapes-use dynamic, and spoken vs. written design

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md`
**Total sources cited:** 47 (unique URLs across inline citations and the Sources section)
**Sources verified (fetch attempted):** 32
**Issues found:** 9 (1 critical, 4 significant, 4 minor)

---

## Summary

The document's source discipline is notably strong for a vendor-heavy lens: all vendor sources are consistently flagged as vendor content, peer-reviewed primaries are cited with correct bibliographic details in all but one case, and access-failures are transparently acknowledged inline. The critical issue is a **wrong author attribution**: the document cites arXiv 2505.06914 as "Cohen-Wang et al." throughout; the actual authors are Amiraz, Cuconasu, Filice, and Karnin (published at ACL 2025 as "The Distracting Effect: Understanding Irrelevant Passages in RAG"). This is a fabricated author name — a textbook instance of the AI known failure mode documented in CLAUDE.md. Additionally, the tldv.io review used as the source for the 83,000-user Cluely breach and the privacy-policy-contradiction claim contains neither item — both are sourced from a now-deleted Medium post, making the cited URL a mismatch for those two specific claims. All other peer-reviewed primaries (Vaccaro, Buçinca, CHI 2024, Stivers, Schlund & Zitek, Liu et al., Norman) are bibliographically accurate and where verifiable their findings match what the document reports.

---

## Source-by-Source Review

### 1. Granola transcription docs
- **URL:** https://docs.granola.ai/help-center/taking-notes/transcription
- **Status:** Active — content retrieved verbatim
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated — Granola has a product-design interest in characterising its no-bot architecture as a privacy feature
- **Claim check:** The document quotes: "It does not record or save audio or video at any point during the call, so there's no way to access audio from your meetings." Verified verbatim. The document also adds: "There is no meeting bot — Granola runs only on your computer." Both quotes confirmed accurate.
- **Concerns:** Minor — the document notes audio *is* passed to a transcription provider; the no-save claim applies to Granola's own servers, not to the provider's pipeline. The document's framing is accurate.
- **Opposing view:** N/A — factual product description.

### 2. Granola blog index
- **URL:** https://www.granola.ai/blog
- **Status:** Not directly fetched (document notes "specific feature posts were not directly retrievable")
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document correctly reports the Briefs / Chat / Recipes feature set as [reported — vendor content] with appropriate hedging. No verifiable problem.
- **Concerns:** None — hedged correctly as reported.

### 3. Otter AI Chat Overview
- **URL:** https://help.otter.ai/hc/en-us/articles/19682180167575-Otter-AI-Chat-Overview
- **Status:** HTTP 403 — inaccessible
- **Type:** Vendor content (expected)
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document quotes: "AI Chat is available during live meetings and after meetings end, so you can continue asking questions and generating insights at any time." The document correctly tags this [reported — vendor content] and notes that retrieval scope is not fully disclosed. The 403 means the quote cannot be verified verbatim from the primary URL.
- **Concerns:** Significant — the 403 block makes direct quote verification impossible. The document correctly notes this with [reported] tagging. The quote itself is plausible given Otter's documented feature set, but per project standards it cannot be marked [verified] without primary access.
- **Opposing view:** N/A — vendor product description.

### 4. Otter "Makes Live Transcription Easy" blog post
- **URL:** https://otter.ai/blog/live-transcribing-zoom-microsoft-teams-and-google-meet-using-otterpilot
- **Status:** Not independently fetched for this review
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** Used to support the claim that OtterPilot joins meetings as a bot. Consistent with multiple independent practitioner sources.
- **Concerns:** None material.

### 5. Fireflies features page
- **URL:** https://fireflies.ai/features
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Fireflies advertises "Talk to Fireflies" ("ask Fireflies questions and get accurate, up-to-date answers right inside your video calls") and "Live Assist." Both confirmed on the features page. The document correctly flags that the retrieval scope "is not disclosed in the public marketing material" — confirmed: the page does not specify what data is queried.
- **Concerns:** None — the document's gap flagging (retrieval scope undisclosed) is accurate.

### 6. Read.ai meetings page
- **URL:** https://www.read.ai/meetings
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Read.ai tracks "sentiment, engagement, talk time, and 'Meeting Score' in real time." Verified: sentiment, engagement, and talk time are confirmed. **"Meeting Score" was not found on the retrieved page** — the /meetings page describes three of the four metrics but the specific "Meeting Score" label was absent from the page content retrieved.
- **Concerns:** Minor — "Meeting Score" may appear on a sub-page or in-product UI not captured at this URL. The document tags this [reported — vendor content], which is the correct conservative handling. No correction needed, but note the term is unverified at this URL.

### 7. Read.ai assistant page
- **URL:** https://www.read.ai/assistant
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Read.ai markets a knowledge graph that "links meeting content to related emails, messages, and project management activities" but notes this is queried post-call. The retrieved /assistant page confirms the in-meeting features are participation metrics; it does not describe a knowledge-graph. The knowledge-graph marketing copy may appear at https://www.read.ai/ (the top-level marketing page) rather than these sub-pages.
- **Concerns:** Minor — the document attributes the knowledge-graph claim to https://www.read.ai/ (a separate URL in the source list), not to /assistant. Source attribution is correct. No factual issue.

### 8. Microsoft Learn: Manage Microsoft 365 Copilot in Teams meetings
- **URL:** https://learn.microsoft.com/en-us/microsoftteams/copilot-teams-transcription
- **Status:** Active — content retrieved and verified
- **Type:** Vendor content (Microsoft official admin documentation)
- **Bias rating:** Vendor-affiliated (Microsoft product documentation)
- **Claim check:** The document quotes two passages. (1) "Each meeting and webinar participant with a Microsoft 365 Copilot license can ask prompts that are only visible to them. Participants and organizers can learn things like who said what and where people agree or disagree. Microsoft 365 Copilot in Teams can also recommend follow-up tasks, all in real time during a meeting." — **Verified verbatim** — the page opens with this exact text. (2) The "During and after the meeting" / "Only during the meeting" two-mode framework — **Verified verbatim**. Both quotes accurate.
- **Concerns:** None.

### 9. Microsoft Support: Catch up on meetings with Microsoft 365 Copilot in Teams
- **URL:** https://support.microsoft.com/en-us/office/catch-up-on-meetings-with-microsoft-365-copilot-in-teams-0bf9dd3c-96f7-44e2-8bb8-790bedf066b1
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document states Copilot Chat is accessible "as a side panel during calls." Confirmed — the support page confirms users select Copilot from meeting controls for a private chat, operational during and after the meeting.
- **Concerns:** None.

### 10. Cluely product page
- **URL:** https://cluely.com/
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Cluely's marketing states "300ms response time," "What should I say?" suggested responses, "no bots and no extra people on the guest list," and "Invisible to screen share." All four claims verified against the live page. The document correctly tags all of these as [verified — vendor content].
- **Concerns:** The Cluely page now says "Cluely never shows up in shared screens, recordings, or external meeting tools" — slightly different phrasing from the document's "Invisible to screen share" summary, but the substance is the same.

### 11. Outreach conversation intelligence (Kaia)
- **URL:** https://www.outreach.ai/platform/conversation-intelligence
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document quotes: "Outreach Kaia™ delivers critical content to reps in real-time" and claims "36% follow-up-meeting lift." Both verified on the page. The 36% figure language on the page: "increases the probability of scheduling a follow-up meeting by up to 36%." The document correctly flags this as vendor-self-reported with unspecified methodology.
- **Concerns:** None — vendor flagging is correct.

### 12. Clari Copilot product page
- **URL:** https://www.clari.com/products/copilot/
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document quotes "Real-time transcription, instant insights, and live battlecards empower reps to respond to objections" and "doesn't wait until after the call to give you answers." Both verified verbatim on the page.
- **Concerns:** None.

### 13. Gong platform overview
- **URL:** https://www.gong.io/
- **Status:** HTTP 403 — inaccessible (document correctly notes this)
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document uses multiple corroborating sources for the Gong post-call-only characterization: the Gong coaching help page, Revenue.io alternatives post, Lindy.ai review. The characterization is independently confirmed via multiple sources.
- **Concerns:** None — the 403 is acknowledged and the claim is corroborated.

### 14. Gong: "Introduction to coaching"
- **URL:** https://help.gong.io/docs/introduction-to-coaching
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document states this page "describes scoring recorded calls, AI Call Reviewer, comments, feedback requests, sharing, all post-call" and confirms "the absence of in-call real-time coaching in Gong's documented feature set." Confirmed: all described features (AI Call Reviewer, scoring, feedback requests, sharing) operate on recorded/past calls. The page does not describe real-time in-call coaching.
- **Concerns:** None. The page does not *explicitly* say coaching is post-call-only, but all features described are post-call. The document's inference is accurate.

### 15. Chorus by ZoomInfo product page
- **URL:** https://www.chorus.ai/
- **Status:** Minimal content retrieved — the page returned only a link to ZoomInfo's Chorus product
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Chorus's "distinctive live feature is metadata enrichment: 'When a prospect joins your Zoom call, Chorus automatically pulls context information.'" The specific quote was not verifiable from the fetched page. However, ZoomInfo's own press releases (verified via WebSearch) confirm this feature: "When a prospect joins a Zoom call, Chorus automatically pulls contact and company data from ZoomInfo's database — giving reps enriched context on who they're talking to in real time." The claim is accurate but the cited URL (chorus.ai) may no longer carry this specific text.
- **Concerns:** Minor — the quote may have migrated to ZoomInfo.com sub-pages since the document was written. The substantive claim (real-time participant enrichment from the ZoomInfo database) is independently corroborated via ZoomInfo press releases. Tag the quote as [reported] rather than [verified] for this URL.

### 16. ZoomInfo Chorus product overview
- **URL:** https://www.zoominfo.com/products/chorus
- **Status:** Active — content retrieved
- **Type:** Vendor content
- **Bias rating:** Vendor-affiliated
- **Claim check:** The ZoomInfo page confirms Chorus as a "Conversation Intelligence" platform with call analysis, deal intelligence, and "Connected Intelligence" integrating contact data. Does not explicitly describe the join-call enrichment feature on this page. The feature is confirmed via ZoomInfo press releases.
- **Concerns:** None material — the real-time enrichment claim is substantiated via corroborating press-release evidence even if not present on the current product overview page.

### 17. Buçinca, Malaya & Gajos (2021) — ACM CSCW1
- **URL:** https://dl.acm.org/doi/10.1145/3449287 and https://arxiv.org/abs/2102.09692
- **Status:** arXiv abstract active — DOI page returned 403
- **Type:** Peer-reviewed (ACM PACMHCI Vol. 5, CSCW1, April 2021)
- **Bias rating:** None — peer-reviewed academic research
- **Claim check:**
  - Venue: Confirmed — "Proceedings of the ACM on Human-Computer Interaction, Vol 5, No CSCW1." ✓
  - Core claim: "People supported by AI-powered decision support tools frequently overrely on the AI: they accept an AI's suggestion even when that suggestion is wrong." Confirmed verbatim from arXiv abstract. ✓
  - User satisfaction paradox: "participants who received the most effective overreliance-reducing interventions rated them least favorably in terms of user satisfaction." Confirmed from arXiv abstract — the paper states "a trade-off: people assigned the least favorable subjective ratings to the designs that reduced the overreliance the most." The document's paraphrase is accurate. ✓
  - Adding explanations not reducing overreliance: Confirmed in abstract. ✓
- **Concerns:** None. Citation is accurate; findings are accurately reported.

### 18. Vaccaro, Almaatouq & Malone (2024) — Nature Human Behaviour
- **URL:** https://www.nature.com/articles/s41562-024-02024-1 and https://arxiv.org/abs/2405.06087
- **Status:** Nature URL paywalled (redirect to identity provider); arXiv HTML version active
- **Type:** Peer-reviewed (Nature Human Behaviour, Vol. 8, pp. 2293–2303, December 2024)
- **Bias rating:** None — peer-reviewed academic research
- **Claim check:**
  - Citation: Vol. 8(12), pp. 2293–2303 — confirmed via RepEC and Google Scholar. ✓
  - 106 studies, 370 effect sizes: **The document says "106 experimental studies." The paper says "74 [papers] met our inclusion criteria" and those 74 papers "reported the results of 106 unique experiments" and "370 unique effect sizes."** The document's claim of "106 experimental studies" is technically imprecise — it is 106 *experiments* from 74 *papers* (studies), not 106 studies. The distinction is minor but worth flagging for precision.
  - "on average, human–AI combinations performed significantly worse than the best of humans or AI alone" — verified from arXiv HTML. ✓
  - "performance losses in decision-making tasks and significantly greater gains in content creation tasks" — verified. ✓
  - "When humans outperformed AI alone, [the meta-analysis] found performance gains in the combination, but when the AI outperformed humans alone they found losses" — verified. ✓
- **Concerns:** Minor — "106 experimental studies" should read "106 experiments from 74 studies" for full precision. The figure is not wrong, but the unit is slightly imprecise. The key empirical claims are all accurately reported.

### 19. Wadinambiarachchi et al. — CHI 2024 design fixation
- **URL:** https://dl.acm.org/doi/full/10.1145/3613904.3642919
- **Status:** ACM page returns 403; arXiv preprint (2403.11164) active
- **Type:** Peer-reviewed (CHI 2024 conference proceedings)
- **Bias rating:** None — peer-reviewed academic research
- **Claim check:**
  - "support from an AI image generator during ideation leads to higher fixation on an initial example" — verified from arXiv abstract. ✓
  - "participants who used AI produced fewer ideas, with less variety and lower originality compared to a baseline" — verified verbatim from arXiv abstract. ✓
  - Full author list: Samangi Wadinambiarachchi, Ryan M. Kelly, Saumya Pareek, Qiushi Zhou, Eduardo Velloso — confirmed. The document cites only "Wadinambiarachchi et al." which is accurate for lead-author citation.
- **Concerns:** None. The document correctly notes the PDF was inaccessible and uses the ACM abstract plus search-retrieved summary. The arXiv preprint confirms the findings.

### 20. Schlund & Zitek (2024) — Communications Psychology
- **URL:** https://www.nature.com/articles/s44271-024-00102-8 (paywalled) + Cornell Chronicle summary
- **Status:** Nature URL paywalled (identity-provider redirect); Cornell Chronicle active
- **Type:** Peer-reviewed (primary); journalism/institutional (Cornell Chronicle)
- **Bias rating:** None for peer-reviewed paper; Cornell University press office (Center, institutional)
- **Claim check:**
  - "more than 30% of those monitored by AI voiced complaints, compared to approximately 7% of those monitored by humans" — verified via Cornell Chronicle direct retrieval. ✓
  - "four experiments spanned approximately 1,200 total participants" — verified via Cornell Chronicle. ✓
  - "generated fewer ideas — indicating worse performance" — verified via Cornell Chronicle. ✓
  - The document uses Cornell Chronicle as the access route and classifies it as "journalism / institutional" — correct.
- **Concerns:** None. The document's transparent handling of the paywall access route is methodologically sound.

### 21. Cornell Chronicle: "More complaints, worse performance when AI monitors work"
- **URL:** https://news.cornell.edu/stories/2024/07/more-complaints-worse-performance-when-ai-monitors-work
- **Status:** Active — content retrieved and verified
- **Type:** Journalism / institutional (Cornell University communications)
- **Bias rating:** Center — university press office; no commercial interest; accurately summarizes the peer-reviewed paper
- **Claim check:** All quantitative figures cited (30% vs 7%, ~1,200 participants, four experiments, fewer ideas, developmental framing in the fourth experiment) match what the retrieved page reports.
- **Concerns:** None.

### 22. Cohen-Wang et al., arXiv 2505.06914 — "Distracting Effect"
- **URL:** https://arxiv.org/abs/2505.06914
- **Status:** Active
- **Type:** Peer-reviewed (published at ACL 2025)
- **Bias rating:** None
- **Claim check:** **CRITICAL ERROR — WRONG AUTHOR ATTRIBUTION.** The document cites this paper as "Cohen-Wang et al." throughout (Q5 and Sources section). The actual authors are **Chen Amiraz, Florin Cuconasu, Simone Filice, and Zohar Karnin** (Technology Innovation Institute and Sapienza University of Rome). There is no "Cohen-Wang" author on this paper. The paper is correctly identified by title ("The Distracting Effect: Understanding Irrelevant Passages in RAG") and arXiv ID (2505.06914), but the author name is fabricated — a textbook instance of the AI hallucination failure mode.
  - The paper's actual finding (irrelevant retrieved passages distract LLMs and degrade accuracy) is cited correctly in substance.
- **Concerns:** CRITICAL — "Cohen-Wang et al." is a fabricated author attribution. Every instance of this citation in the document must be corrected to "Amiraz et al., 2025" or the full author list. The ACL 2025 citation is: Amiraz, Cuconasu, Filice, and Karnin. "The Distracting Effect: Understanding Irrelevant Passages in RAG." ACL 2025 (arXiv 2505.06914).
- **Opposing view:** N/A — the factual issue is the author name, not the findings.

### 23. Liu et al. "Lost in the Middle" — TACL 2024
- **URL:** https://aclanthology.org/2024.tacl-1.9/
- **Status:** Active
- **Type:** Peer-reviewed (TACL Vol. 12, pp. 157–173, 2024)
- **Bias rating:** None
- **Claim check:**
  - Authors: Nelson F. Liu et al. — confirmed ✓
  - Venue: TACL 2024 — confirmed ✓
  - The document cites this in Q5 and cross-references it to the Real-Time Retrieval lens where specific figures (position 1 ~75%, position 10 ~55%, position 20 ~72%) appear. The document does not repeat the specific percentages in this document; it only says "Lost-in-the-Middle position bias … bites differently on the two surfaces." The ~20-point U-shape figures are in the Real-Time Retrieval document and are consistent with third-party summaries.
- **Concerns:** None.

### 24. Stivers et al. (2009) — PNAS
- **URL:** https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608/
- **Status:** Active — content retrieved
- **Type:** Peer-reviewed (PNAS, Vol. 106, No. 26, pp. 10587–10592, 2009)
- **Bias rating:** None
- **Claim check:** "cross-language mean response gap of 208 ms" — confirmed. Authors include Tanya Stivers with NJ Enfield, Penelope Brown, Stephen Levinson, and others. The document's cross-reference to the Real-Time Retrieval lens for the primary figure is appropriate.
- **Concerns:** None.

### 25. Nielsen, "Response Times: The 3 Important Limits"
- **URL:** https://www.nngroup.com/articles/response-times-3-important-limits/
- **Status:** Active — content retrieved
- **Type:** Opinion / practitioner (Nielsen Norman Group)
- **Bias rating:** Pro-UX-industry; no commercial interest in the specific 1-second claim
- **Claim check:** The document attributes the 1-second "flow of thought" threshold to "Miller-via-Nielsen." Confirmed — Nielsen explicitly cites "Miller 1968" for the three thresholds, including the 1.0-second flow-of-thought limit. The attribution is accurate.
- **Concerns:** None.

### 26. Fellow.ai 2025 AI Notetaker Statistics survey
- **URL:** https://fellow.ai/blog/ai-notetaker-statistics/
- **Status:** Active — content retrieved
- **Type:** Vendor content / industry survey
- **Bias rating:** Vendor-affiliated — Fellow.ai is an AI notetaker vendor with commercial interest in showing that AI notetakers are prevalent and accepted
- **Claim check:** "84% of respondents said they modify what they say when an AI note-taker is present" — verified on the page. ✓
- **Concerns:** Significant — the retrieved page provides **no methodology details**: no sample size, no sampling method, no demographics beyond broad job function (IT 41%, Operations 31%, business leadership). The document correctly flags this as vendor content with methodology not independently verified. However, the complete absence of methodology raises the concern higher than the document's framing suggests. A survey with no disclosed N is not comparable in evidential weight to Schlund & Zitek's 1,200-participant peer-reviewed study — even though the document presents them together as "converging evidence." The document does note the vendor-content flag and "methodology not independently verified," which is the correct handling, but the finding should not be presented as independently corroborating the Schlund & Zitek directionality in any synthesis that treats them as equivalent.

### 27. tldv, "Honest Review of Cluely AI in 2026"
- **URL:** https://tldv.io/blog/cluely-review/
- **Status:** Active — content retrieved
- **Type:** Opinion / vendor-adjacent (tldv is a competing meeting AI vendor)
- **Bias rating:** Vendor-affiliated (competitor to Cluely)
- **Claim check:** The document attributes two specific claims to this source: (a) "83,000-user data breach reportedly exposed personal information, transcripts, and screenshots" and (b) the contradiction between Cluely's privacy policy requiring participant disclosure and the "undetectable" marketing. **Both claims are ABSENT from the tldv.io review page.** The tldv review focuses on ethical and legal risks generally (GDPR compliance gaps, "silent operation raises red flags") but does not mention the 83,000-user figure or the specific privacy-policy-vs-marketing contradiction.
  - The 83,000-user breach figure is confirmed via independent search (multiple sources cite a Medium post by @nullwalker, since deleted/gone-410). The breach itself appears real and well-documented across multiple competitor-product sites, but the tldv.io URL is not the correct source for this claim.
  - The privacy-policy-contradiction claim does not appear in the tldv.io page at all.
- **Concerns:** Significant — two specific claims are attributed to a URL that does not contain them. This is a citation-to-wrong-source error, not a fabricated fact. The 83,000-user breach is corroborated (independently confirmed via multiple sources), but the cited URL is wrong. The privacy-policy-contradiction claim needs a new source or should be downgraded to [unverified]. **Action required: find the correct primary source for both claims, or downgrade both to [unverified] and note the sourcing failure.**

### 28. Hosseinmardi et al. — PNAS 2025 (filter bubbles)
- **URL:** https://www.pnas.org/doi/10.1073/pnas.2318127122
- **Status:** HTTP 403 — inaccessible
- **Type:** Peer-reviewed (PNAS)
- **Bias rating:** None
- **Claim check:** The document states findings are "from the published abstract and corroborating reporting" — appropriate hedging. The bibliographic record (PNAS DOI) is correct and resolvable. The claim that the study found "no detectable polarising effect" in the short term across four experiments with ~9,000 users is consistent with widely-reported summaries.
- **Concerns:** Minor — direct PDF inaccessible; the document correctly flags this. No correction needed.

### 29. Lewandowsky et al. — ICS 2024 (filter bubbles, Germany/US)
- **URL:** https://www.tandfonline.com/doi/full/10.1080/1369118X.2024.2435998
- **Status:** HTTP 403 — inaccessible
- **Type:** Peer-reviewed (Information, Communication & Society 2024)
- **Bias rating:** None
- **Claim check:** The document cites this as [reported — bibliographic record; direct PDF retrieval returned HTTP 403]. The bibliographic record is plausible; the findings cited (limited polarisation effects) are consistent with the broader filter-bubble-skeptical literature. However, the lead author name "Lewandowsky" deserves a note: Stephan Lewandowsky is a prominent cognitive scientist who has published extensively on misinformation and related topics — his work is peer-reviewed and credible. No concern about the researcher; just noting for completeness.
- **Concerns:** None beyond inaccessibility already noted.

### 30. Kevin Beaumont — DoublePulsar / Microsoft Recall
- **URL:** https://doublepulsar.com/how-the-new-microsoft-recall-feature-fundamentally-undermines-windows-security-aa072829f218
- **Status:** Active via redirect chain (DoublePulsar → Medium identity redirect → back to DoublePulsar with ?gi= parameter); page accessible
- **Type:** Opinion / security research journalism (Beaumont is a published security researcher)
- **Bias rating:** Pro-security / privacy; anti-vendor; no commercial interest in Recall's success
- **Claim check:** The document states Beaumont characterised the initial Recall as "essentially an infostealer baked into Windows" (a paraphrase) and cited: unencrypted database, disappearing-message capture (Signal/WhatsApp), credit card numbers stored, infostealer-extendable risk.
  - Unencrypted database: Confirmed — Beaumont's accessible text warns the database "will not hide information such as passwords or financial account numbers."
  - Financial data: Confirmed — "if you log into online banking, your information around account numbers, balances, purchases etc will enter Recall's database."
  - Infostealer risk: Confirmed — Beaumont compares it to "a keylogger is being baked into Windows as a feature."
  - **Signal/WhatsApp disappearing messages:** The retrieved page does not explicitly mention Signal or WhatsApp disappearing messages. This specific detail is not confirmed from the Beaumont article as fetched.
- **Concerns:** Minor — the Signal/WhatsApp disappearing-message claim is not confirmed in the Beaumont text retrieved. The document presents this as paraphrased via secondary sources "all summarising Beaumont's primary analysis." The claim may be in a version of the article not fully rendered, or may originate from a different security researcher's analysis. The document correctly paraphrases rather than direct-quotes; the [reported] tag applies.

### 31. Microsoft Windows Experience Blog — Recall security update
- **URL:** https://blogs.windows.com/windowsexperience/2024/09/27/update-on-recall-security-and-privacy-architecture/
- **Status:** Active — content retrieved and verified
- **Type:** Vendor content (Microsoft official blog)
- **Bias rating:** Vendor-affiliated (Microsoft)
- **Claim check:** All three specific claims verified verbatim: "Snapshots and any associated information in the vector database are always encrypted" ✓; VBS Enclaves + TPM binding ✓; Windows Hello biometric requirements ✓; "Recall does not share snapshots or associated data with Microsoft or third parties" ✓.
- **Concerns:** None.

### 32. OpenAI Developers: Chronicle
- **URL:** https://developers.openai.com/codex/memories/chronicle
- **Status:** Active — content retrieved and verified
- **Type:** Vendor content (OpenAI official developer docs)
- **Bias rating:** Vendor-affiliated (OpenAI)
- **Claim check:** All specific claims verified:
  - "Chronicle augments Codex memories with context from your screen" ✓
  - Screen captures deleted after 6 hours ✓
  - Memories stored locally as "unencrypted Markdown files" ✓
  - "Chronicle consumes rate limits quickly and increases prompt injection vulnerability from malicious screen content" ✓
  - Screenshots processed on OpenAI's servers ✓
- **Concerns:** None. OpenAI's own documentation is unusually transparent about privacy risks here; the document's verified tag is correct.

### 33. Claude Code documentation overview
- **URL:** https://code.claude.com/docs/en/overview
- **Status:** Not fetched for this review; cited as [verified] in the document
- **Type:** Vendor content (Anthropic)
- **Bias rating:** Vendor-affiliated (Anthropic)
- **Claim check:** The specific claims (agentic search, CLAUDE.md schema layer, multi-surface continuity, 1M-token context window) are consistent with other Anthropic documentation and practitioner sources. The 1M-token context claim is specifically attributed to a separate source in the document (Anthropic news page).
- **Concerns:** None material.

### 34. Cursor docs and blog
- **URL:** https://cursor.com/docs and https://cursor.com/blog/secure-codebase-indexing
- **Status:** Secure-indexing blog active — content retrieved and verified
- **Type:** Vendor content (Cursor)
- **Bias rating:** Vendor-affiliated
- **Claim check:** The document claims Cursor uses "a Merkle tree of hashes of all valid files" for incremental sync. Confirmed verbatim from the blog: "Cursor builds its first view of a codebase using a Merkle tree." The document quotes this as [reported — vendor content], appropriate since the URL was not directly retrieved verbatim but the content matches.
- **Concerns:** None.

### 35. Norman, "Affordances and Design" and "Affordance, Conventions and Design (Part 2)"
- **URLs:** https://jnd.org/affordances-and-design/ and https://jnd.org/affordance-conventions-and-design-part-2/
- **Status:** Active — content retrieved
- **Type:** Opinion (Norman's own essays on his website)
- **Bias rating:** Author's own perspective; no commercial interest
- **Claim check:** The document attributes to Norman the distinction between "perceived affordance" and "real affordance." Confirmed — the /affordances-and-design/ page explicitly states: "In product design...there can be both real and perceived affordances, and the two need not be the same." The document correctly notes the underlying book (*DOET*) was not directly retrieved and paraphrases from Norman's own essays.
- **Concerns:** None.

### 36. Clark & Brennan (1991) — "Grounding in Communication"
- **URL:** Stanford PDF mirror + Wikipedia summary + Semantic Scholar bibliographic record
- **Status:** PDF is binary-corrupted to WebFetch (confirmed); Wikipedia page active; Semantic Scholar returned empty
- **Type:** Peer-reviewed (chapter in *Perspectives on Socially Shared Cognition*, APA, 1991)
- **Bias rating:** None — foundational academic work
- **Claim check:** The eight constraints (copresence, visibility, audibility, cotemporality, simultaneity, sequentiality, reviewability, revisability) — confirmed via Wikipedia. The document's use of these eight constraints matches the Wikipedia summary precisely. The document correctly notes the PDF retrieval failure and uses Wikipedia and Semantic Scholar as access routes.
- **Concerns:** Minor — "cotemporality" is the Wikipedia term; the document spells it "cotemporality" which is consistent. The document's description of the framework (unilateral visibility advantage degrading mutual understanding) is an interpretive application, clearly labelled as such.

### 37. Stivers et al. PMC — cross-language 208ms figure
- Already reviewed under #24. Confirmed.

### 38. Revenue.io: Best Gong alternatives
- **URL:** https://www.revenue.io/blog/best-gong-alternatives-and-competitors
- **Status:** Active — content retrieved
- **Type:** Vendor-adjacent / opinion (Revenue.io is a Gong competitor)
- **Bias rating:** Vendor-affiliated (commercial interest in positioning Gong as lacking live coaching, which Revenue.io claims to provide)
- **Claim check:** The document quotes: "Gong does not offer live coaching or real-time feedback, which are essential for high-velocity teams. Gong is great for analysis but doesn't offer in-the-moment support during live calls." Verified — the page states: "While it provides excellent post-call conversation intelligence, it does not offer live coaching or real-time feedback." The substance matches; minor paraphrase difference.
- **Concerns:** Minor — this source has commercial interest in the claim. The document uses it as one of "multiple practitioner reviews" converging on the characterization, which is the correct handling. The claim is corroborated by Gong's own coaching documentation and the Lindy.ai review.

### 39. G2: Chorus by ZoomInfo reviews
- **URL:** https://www.g2.com/products/chorus-by-zoominfo/reviews
- **Status:** Not fetched for this review
- **Type:** Aggregator (community reviews)
- **Bias rating:** Neutral aggregator — G2 has commercial interest in traffic but not in any specific product's outcome
- **Claim check:** Used for practitioner consensus on Chorus's post-call coaching characterization. The document correctly uses G2 as [reported — aggregator], not as primary evidence.
- **Concerns:** None.

### 40. Lindy.ai: Gong Review 2026
- **URL:** https://www.lindy.ai/blog/gong-review
- **Status:** Active — content retrieved
- **Type:** Vendor-adjacent / opinion (Lindy.ai is a Gong competitor)
- **Bias rating:** Vendor-affiliated (commercial interest in characterizing Gong's gaps)
- **Claim check:** The document uses this for "Gong's 2026 features" summary. Confirmed — the page describes Gong Agents, AI Summaries, Trackers, Engagement mapping, Gong Engage; confirms "there's no real-time assistant" in Gong. The document correctly flags this as [reported — vendor-adjacent/opinion].
- **Concerns:** None beyond the vendor-adjacent flag already applied.

### 41. Bailenson (2021) — Zoom fatigue
- **URL:** https://doi.org/10.1037/tmb0000030
- **Status:** Not fetched (cited in passing as background)
- **Type:** Peer-reviewed (Technology, Mind, and Behavior, 2021)
- **Bias rating:** None
- **Claim check:** Cited only as background; no specific claims attributed to it in the document. Appropriate.
- **Concerns:** None.

### 42. HCI International 2024 DAPI track
- **URL:** https://2024.hci.international/dapi
- **Status:** Not fetched
- **Type:** Conference proceedings index
- **Bias rating:** None
- **Claim check:** Cited to frame the "adaptive interfaces" design space as a 2024 HCI International topic. Used as bibliographic context, not as a primary-claim source.
- **Concerns:** None.

### 43. arXiv 2412.16837 — Adaptive UI via Reinforcement Learning
- **URL:** https://arxiv.org/pdf/2412.16837
- **Status:** Active — content retrieved (arXiv abstract)
- **Type:** Peer-reviewed (arXiv preprint, cs.HC, December 2024)
- **Bias rating:** None
- **Claim check:** The document cites this as one of two sources for "Adaptive User Interface Generation Through Reinforcement Learning." Confirmed — the paper addresses exactly this topic. Authors are Qi Sun, Yayun Xue, and Zhijun Song.
- **Concerns:** None.

### 44. Wikipedia: Grounding in communication
- Already reviewed under #36.

### 45. Semantic Scholar: Clark & Brennan bibliographic record
- **URL:** https://www.semanticscholar.org/paper/Grounding-in-communication-Clark-Brennan/5a9cac54de14e58697d0315fe3c01f3dbe69c186
- **Status:** Page returned empty content on fetch
- **Type:** Aggregator (bibliographic record)
- **Bias rating:** None
- **Claim check:** Used only to verify the bibliographic record of Clark & Brennan 1991. The framework content itself is confirmed via Wikipedia. The Semantic Scholar record could not be verified on this fetch but the bibliographic details are otherwise confirmed.
- **Concerns:** None.

### 46. Pariser, *The Filter Bubble* (2011)
- **URL:** Wikipedia article on *The Filter Bubble*
- **Status:** Not fetched
- **Type:** Popular press / book (referenced as background framing, not as evidence)
- **Bias rating:** Opinion / popular-press
- **Claim check:** Used only as background context; document does not cite Pariser as evidence for any claim. Correct handling.
- **Concerns:** None.

### 47. DataBreaches.net reproduction of Beaumont's Recall analysis
- **URL:** https://databreaches.net/2024/05/22/how-the-new-microsoft-recall-feature-fundamentally-undermines-windows-security-beaumont/
- **Status:** HTTP 403 — inaccessible
- **Type:** Journalism / aggregator (secondary reproduction)
- **Bias rating:** Privacy-advocacy lean; no commercial interest
- **Claim check:** The document uses this as a corroborating secondary source to access Beaumont's findings. The primary Beaumont URL is now accessible (via redirect chain), so this secondary source serves as backup. No specific claims beyond Beaumont's analysis are attributed to it.
- **Concerns:** None — 403 is a minor access issue; the primary is now accessible.

---

## Bias Pattern Analysis

- **Lean of the source pool:** The peer-reviewed anchor papers (Buçinca, Vaccaro, CHI 2024, Stivers, Schlund & Zitek, Liu et al.) are neutral academic research. The vendor sources are consistently flagged as vendor-affiliated. The secondary/opinion sources (Revenue.io, Lindy.ai, tldv) are flagged as vendor-adjacent. The source pool's overall lean is **appropriately anti-vendor** on the AI-overreliance question, which is consistent with the evidence — the peer-reviewed literature genuinely runs against the vendor framing.

- **Missing perspectives:** The document lacks any source representing *client* or *counterparty* perspectives on meeting AI. All sourcing is from the practitioner/user side (the consultant operating the tool) or from the research/vendor side. This is consistent with the gap review finding.

- **Vendor influence:** Approximately 22 of 47 sources are vendor content or vendor-adjacent. This is high but unavoidable for a product-category survey. The consistent vendor-content flagging throughout the document is the correct mitigation.

- **Recommended additions:**
  - For the Cluely breach claim: Replace the tldv.io attribution with the correctly-sourced Medium post (@nullwalker), acknowledging it is now-deleted/HTTP-410, or find a surviving secondary source (GeekBye, Dupple). The claim is real but the citation is to the wrong source.
  - For the Chorus join-call enrichment claim: Add a ZoomInfo press release URL as a corroborating source (confirmed real-time enrichment feature).

---

## Flagged Claims

| Claim | Source | Issue | Suggested Action |
|-------|--------|-------|-----------------|
| "Cohen-Wang et al., arXiv 2505.06914, 2025" | Q5 and Sources section | CRITICAL: Wrong author name. Authors are Amiraz, Cuconasu, Filice, Karnin. "Cohen-Wang" is a fabricated attribution. | Correct every instance to "Amiraz et al. (2025)" or the full author list. The arXiv ID and paper title are correct. |
| 83,000-user Cluely breach "via tldv" | Counter-Evidence #3 and Sources | The cited tldv.io URL does not contain this claim. Source mismatch — the claim is accurate but attributed to the wrong URL. | Replace citation with the Medium post (@nullwalker, now HTTP-410 but was the primary source) or a surviving secondary (GeekBye 2026 alternatives post). Acknowledge single-source secondary status. |
| "privacy policy was not directly retrieved" — Cluely contradiction claim | Q1 Counter-Evidence #3 | The document says the privacy-policy contradiction is from the tldv review. The tldv review does not contain this specific claim. | Either find the specific Cluely privacy policy text and verify directly, or remove the specific "privacy policy requires informing all call participants" claim and replace with the general GDPR/disclosure concern noted in the tldv review. |
| "106 experimental studies" (Vaccaro et al.) | Q3, Counter-Evidence #1 | Minor precision issue: 106 is the number of *experiments*, not *studies*. The paper reports 74 studies (papers) yielding 106 experiments and 370 effect sizes. | Change "106 experimental studies" to "106 experiments (from 74 studies)" for full precision. |
| "Meeting Score" listed as a Read.ai live feature | Q1 | The specific "Meeting Score" label was not found at the cited URL (read.ai/meetings). May appear in-product or on another sub-page. | Downgrade from implied [verified] to [reported — vendor content; specific label not found at cited URL]. |
| Chorus "When a prospect joins your Zoom call, Chorus automatically pulls context information" | Q2 | The specific quote was not found on the current chorus.ai page. The feature is confirmed via ZoomInfo press releases, but the cited URL no longer carries the text. | Add corroborating ZoomInfo press release URL; tag the specific quote as [reported — vendor content; quote not found at current URL, confirmed via ZoomInfo press releases]. |
| Fellow.ai 84% figure presented as corroborating Schlund & Zitek | Q5, Counter-Evidence #4 | No sample size or methodology disclosed — the document's framing ("The asymmetry is robust across one peer-reviewed primary study and one vendor survey") overstates the vendor survey's evidential weight. | Add explicit note that the Fellow.ai survey has no disclosed sample size or methodology, making it weaker evidence than "vendor survey" implies. Downgrade to "directional consistency" rather than "corroboration." |
| Beaumont's Recall analysis — "Signal/WhatsApp disappearing messages" | Counter-Evidence #6 | This specific detail is not confirmed in the Beaumont text retrieved. May be from a different security researcher or version of the article. | Downgrade to [unverified] for the Signal/WhatsApp disappearing-message detail specifically, or remove it from the paraphrase. The banking/financial data and infostealer claims are confirmed. |
