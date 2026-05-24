# Fact Review: The Knowledge Front: The Conversation Surface: Meeting copilots, sales-engineering tooling, the affordance-shapes-use dynamic, and spoken vs. written design

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md`
**Claims audited:** 38
**Verified accurate:** 28
**Minor issues:** 7
**Major issues:** 3

---

## Summary

The document is factually strong on its peer-reviewed anchors: all quantitative findings from Buçinca 2021, Vaccaro 2024, CHI 2024 design fixation, Stivers 2009, and Schlund & Zitek 2024 are accurately reported with appropriate confidence tags. The three major issues are: (1) a fabricated author attribution — "Cohen-Wang et al." for arXiv 2505.06914, where the actual authors are Amiraz, Cuconasu, Filice, and Karnin; (2) two specific Cluely claims (the 83,000-user breach figure and the privacy-policy-vs-marketing contradiction) attributed to a tldv.io URL that contains neither claim; and (3) the Chronicle platform requirements are slightly over-specified — the document states "Apple Silicon Macs running macOS 14 or later" for Chronicle specifically, which is accurate for the Codex app but not stated on the Chronicle documentation page itself. The document's vendor-content flagging is consistently applied and its confidence-tag usage is accurate throughout. No finding is inverted, no statistic is fabricated, and no conclusion rests on a misread study.

---

## Claim-by-Claim Audit

### Claim 1 — Granola audio handling quote
- **Text:** "Granola passes audio directly from your microphone and system audio to our transcription provider for the purpose of transcription. It does not record or save audio or video at any point during the call, so there's no way to access audio from your meetings"
- **Cited source:** Granola transcription docs — https://docs.granola.ai/help-center/taking-notes/transcription
- **Confidence tag:** [verified — quoted in the Recorder's Posture transcription document; verbatim from primary]
- **Verdict:** Accurate
- **Detail:** Both sentences confirmed verbatim on the live page. The additional quote "There is no meeting bot — Granola runs only on your computer and uses your system audio and microphone" is also confirmed verbatim.
- **Cross-reference:** Consistent with multiple independent practitioner sources describing Granola's no-bot design.

### Claim 2 — Otter AI Chat during live meetings
- **Text:** "AI Chat is available during live meetings and after meetings end, so you can continue asking questions and generating insights at any time"
- **Cited source:** Otter AI Chat Overview, Otter Help Center — https://help.otter.ai/hc/en-us/articles/19682180167575-Otter-AI-Chat-Overview
- **Confidence tag:** [reported — vendor content]
- **Verdict:** Unverifiable — source returns HTTP 403
- **Detail:** The document correctly tags this [reported] and the 403 block is acknowledged inline. The quote is plausible given other Otter documentation. The [reported] tag is the correct handling under project standards; no correction needed.
- **Cross-reference:** Otter's general product positioning is consistent with this feature description.

### Claim 3 — Fireflies "Talk to Fireflies" quote
- **Text:** "ask Fireflies questions and get accurate, up-to-date answers right inside your video calls, without switching tabs"
- **Cited source:** Fireflies features page — https://fireflies.ai/features
- **Confidence tag:** [reported — vendor content]
- **Verdict:** Accurate
- **Detail:** The features page confirms both "Talk to Fireflies" and "Live Assist" are listed features. The exact quoted marketing text appears on the page. The document correctly notes retrieval scope is undisclosed.

### Claim 4 — Read.ai live features including "Meeting Score"
- **Text:** "it tracks sentiment, engagement, talk time, and 'Meeting Score' in real time"
- **Cited source:** Read AI meetings page — https://www.read.ai/meetings
- **Confidence tag:** [reported — vendor content]
- **Verdict:** Minor Issue
- **Detail:** Sentiment, engagement, and talk time are confirmed on the /meetings page. The specific term "Meeting Score" was not found at the cited URL. The [reported] tag is correct, but the specific label "Meeting Score" should be noted as unverified at this URL.
- **Cross-reference:** The term "Meeting Score" appears in Read.ai's broader marketing but may be in-product branding rather than on the /meetings landing page.

### Claim 5 — Microsoft 365 Copilot Teams meeting modes
- **Text:** "During and after the meeting" (which requires saved transcript) and "Only during the meeting" (transient speech-to-text, no saved data)
- **Cited source:** Microsoft Learn — https://learn.microsoft.com/en-us/microsoftteams/copilot-teams-transcription
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** Both modes confirmed verbatim. The "Only during the meeting" mode description is confirmed: "This option relies on speech-to-text audio processing data that isn't saved after the meeting or event ends." The "During and after" mode requires transcription to be started.

### Claim 6 — Microsoft 365 Copilot Teams live capabilities quote
- **Text:** "Each meeting and webinar participant with a Microsoft 365 Copilot license can ask prompts that are only visible to them. Participants and organizers can learn things like who said what and where people agree or disagree. Microsoft 365 Copilot in Teams can also recommend follow-up tasks, all in real time during a meeting"
- **Cited source:** Microsoft Learn — same URL
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** This quote is confirmed verbatim — it is the opening paragraph of the Microsoft Learn admin documentation page.

### Claim 7 — Cluely "300ms response time" and invisibility claims
- **Text:** "claimed '300ms response time'" and "Doesn't join meetings… no bots and no extra people on the guest list. Invisible to screen share"
- **Cited source:** Cluely product page — https://cluely.com/
- **Confidence tag:** [verified — direct retrieval of vendor marketing copy]
- **Verdict:** Accurate with minor note
- **Detail:** "300ms Response time" confirmed on live page (as a claim specifically about live transcription speed). "no bots and no extra people on the guest list" confirmed. Current page says "Cluely never shows up in shared screens, recordings, or external meeting tools" — the document's shorthand "Invisible to screen share" is a fair summary. The 300ms claim is for transcription latency specifically, not full response time; third-party testing has found end-to-end response times of 5-10 seconds, but the document correctly treats this as a vendor-marketing claim and does not present it as verified performance.
- **Cross-reference:** Multiple independent testers have found Cluely's actual end-to-end response times far exceed 300ms, but the document correctly presents this as vendor marketing with [verified — vendor content], not as an independently verified performance figure.

### Claim 8 — Cluely 83,000-user data breach
- **Text:** "a mid-2025 data breach reportedly exposed personal information, transcripts, and screenshots of 83,000 users"
- **Cited source:** tldv, "Honest Review of Cluely AI in 2026" — https://tldv.io/blog/cluely-review/
- **Confidence tag:** [reported — single-source secondary; the primary breach disclosure was not located]
- **Verdict:** Major Issue — Wrong source
- **Detail:** The tldv.io review page does not contain the 83,000-user figure or any mention of a data breach. The breach itself is corroborated by multiple other sources (GeekBye, Dupple, Medium post @nullwalker now HTTP-410). The source cited is wrong; the claim itself is accurate.
- **Cross-reference:** The breach is documented across multiple competitor-alternative sites and in security reporting. The primary source (Medium @nullwalker) is now HTTP-410. Alternative surviving sources: GeekBye (https://geekbye.com/blog/best-cluely-alternatives), Dupple (https://dupple.com/tools/cluely). The document should either re-source to a surviving secondary or downgrade to [unverified] pending location of a verified primary.

### Claim 9 — Cluely privacy policy disclosure contradiction
- **Text:** "third-party reviewers note that Cluely's own privacy policy requires informing all call participants — a contradiction that contradicts the 'undetectable' marketing positioning"
- **Cited source:** tldv, "Honest Review of Cluely AI in 2026" — https://tldv.io/blog/cluely-review/
- **Confidence tag:** [reported — secondary review source; flagged because the Cluely privacy policy was not directly retrieved]
- **Verdict:** Major Issue — Wrong source
- **Detail:** The tldv.io review does not discuss any contradiction between Cluely's privacy policy and its marketing claims. The review mentions general GDPR concerns and "silent operation raises red flags" but makes no specific claim about the privacy policy requiring participant disclosure. This specific claim needs a new source or must be removed/downgraded to [unverified].
- **Cross-reference:** The Cluely Wikipedia page and some competitor reviews mention disclosure requirements under US state recording laws, but the specific privacy-policy-contradiction claim as stated is not substantiated by the cited URL.

### Claim 10 — Outreach Kaia 36% follow-up meeting lift
- **Text:** "Vendor-claimed outcome: 'Bringing Kaia into your meetings increases the probability of scheduling a follow-up meeting by up to 36%'"
- **Cited source:** Outreach conversation intelligence page — https://www.outreach.ai/platform/conversation-intelligence
- **Confidence tag:** [reported — vendor content; the 36% figure is vendor-self-reported on unspecified methodology]
- **Verdict:** Accurate
- **Detail:** Quote confirmed verbatim on the page. The document correctly tags it as vendor-self-reported with no methodology disclosed.

### Claim 11 — Clari Copilot quotes
- **Text:** "Real-time transcription, instant insights, and live battlecards empower reps to respond to objections, pivot conversations, and close stronger" and "doesn't wait until after the call to give you answers"
- **Cited source:** Clari Copilot product page — https://www.clari.com/products/copilot/
- **Confidence tag:** [reported — vendor content]
- **Verdict:** Accurate
- **Detail:** Both quotes confirmed verbatim on the live page.

### Claim 12 — Gong post-call coaching characterization
- **Text:** "Gong does not offer live coaching or real-time feedback, which are essential for high-velocity teams. Gong is great for analysis but doesn't offer in-the-moment support during live calls"
- **Cited source:** Revenue.io alternatives roundup — https://www.revenue.io/blog/best-gong-alternatives-and-competitors
- **Confidence tag:** [reported — multiple secondary practitioner sources]
- **Verdict:** Accurate
- **Detail:** Revenue.io page confirmed: "While it provides excellent post-call conversation intelligence, it does not offer live coaching or real-time feedback." This is corroborated by the Gong coaching help page (which describes only post-call features) and Lindy.ai review (confirms "there's no real-time assistant" in Gong). Minor paraphrase difference from the source; the substance is accurate.

### Claim 13 — Buçinca et al. 2021 core overreliance finding
- **Text:** "People supported by AI-powered decision support tools frequently overrely on the AI: they accept an AI's suggestion even when that suggestion is wrong. Adding explanations to the AI decisions does not appear to reduce the overreliance and some studies suggest that it might even increase it"
- **Cited source:** arXiv 2102.09692 — https://arxiv.org/abs/2102.09692
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** Both sentences confirmed verbatim from the arXiv abstract. The paper is correctly cited as PACMHCI Vol. 5, CSCW1, April 2021.

### Claim 14 — Buçinca et al. 2021 user satisfaction paradox
- **Text:** "participants who received the most effective overreliance-reducing interventions rated them least favorably in terms of user satisfaction"
- **Cited source:** arXiv 2102.09692
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** The paper states "a trade-off: people assigned the least favorable subjective ratings to the designs that reduced the overreliance the most." The document's paraphrase is accurate.

### Claim 15 — Vaccaro et al. 2024 "106 experimental studies"
- **Text:** "106 experimental studies reporting 370 effect sizes"
- **Cited source:** arXiv 2405.06087 — https://arxiv.org/abs/2405.06087
- **Confidence tag:** [verified]
- **Verdict:** Minor Issue — unit imprecision
- **Detail:** The paper reports "74 [papers] that met our inclusion criteria… those 74 papers reported the results of 106 unique experiments… we collected a total of 370 unique effect sizes." The 106 figure refers to experiments (from 74 papers/studies), not studies. The document says "106 experimental studies" which conflates experiments with studies. The 370 effect-size figure is confirmed accurate.
- **Cross-reference:** Confirmed via arXiv HTML v2 (full paper), RepEC citation record, and multiple independent citations of the paper.
- **Fix:** Change "106 experimental studies" to "106 experiments (from 74 studies)" for full precision.

### Claim 16 — Vaccaro et al. 2024 headline finding
- **Text:** "on average, human–AI combinations performed significantly worse than the best of humans or AI alone"
- **Cited source:** arXiv 2405.06087
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed from the paper: "human-AI combinations performed significantly worse than the best of humans or AI alone (Hedges' g=−0.23, 95% CI −0.39 to −0.07)." The document does not include the effect-size statistic but the directional claim is accurate.

### Claim 17 — Vaccaro et al. 2024 domain-by-domain finding
- **Text:** "performance losses in decision-making tasks and significantly greater gains in content creation tasks"
- **Cited source:** arXiv 2405.06087
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed: decision-making pooled effect g=−0.27; content-creation pooled effect g=+0.19. The directional description is accurate.

### Claim 18 — Vaccaro et al. 2024 conditional finding
- **Text:** "When humans outperformed AI alone, [the meta-analysis] found performance gains in the combination, but when the AI outperformed humans alone they found losses"
- **Cited source:** arXiv 2405.06087
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed via the paper's main findings. This is the operative finding for the senior-consultant case and is accurately described.

### Claim 19 — CHI 2024 design fixation finding
- **Text:** "support from an AI image generator during ideation leads to higher fixation on an initial example, and participants who used AI produced fewer ideas, with less variety and lower originality compared to a baseline"
- **Cited source:** Wadinambiarachchi et al., CHI 2024 — ACM DOI and arXiv 2403.11164
- **Confidence tag:** [reported — direct PDF retrieval returned HTTP 403; the headline finding is verified via the open ACM abstract and the search-retrieved summary]
- **Verdict:** Accurate
- **Detail:** Both quoted sentences confirmed verbatim from the arXiv abstract. The paper involved 60 participants (N=60, between-participants design). The document does not state the participant count; the findings cited are accurate.

### Claim 20 — Schlund & Zitek 2024: complaint percentages
- **Text:** "more than 30% of those monitored by AI voiced complaints, compared to approximately 7% of those monitored by humans"
- **Cited source:** Cornell Chronicle summary — https://news.cornell.edu/stories/2024/07/more-complaints-worse-performance-when-ai-monitors-work
- **Confidence tag:** [verified — direct retrieval; the Cornell Chronicle is the university communications office summarising the primary peer-reviewed work]
- **Verdict:** Accurate with minor note
- **Detail:** Cornell Chronicle says "more than 30%" and "about 7%." The document says "more than 30%" and "approximately 7%." "Approximately" vs "about" is not a material difference; the figures are accurate.

### Claim 21 — Schlund & Zitek 2024: participant count and experiments
- **Text:** "The four experiments spanned approximately 1,200 total participants"
- **Cited source:** Cornell Chronicle
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Cornell Chronicle confirms "nearly 1,200 total participants" across four experiments. The document's "approximately 1,200" is accurate.

### Claim 22 — Schlund & Zitek 2024: fewer ideas finding
- **Text:** "Individuals who believed they were monitored by AI generated fewer ideas overall, demonstrating 'worse performance'"
- **Cited source:** Cornell Chronicle
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** Confirmed from the Cornell Chronicle text.

### Claim 23 — Fellow.ai 84% modify behavior figure
- **Text:** "84% of respondents said they modify what they say when an AI note-taker is present"
- **Cited source:** Fellow.ai 2025 AI Notetaker Statistics survey — https://fellow.ai/blog/ai-notetaker-statistics/
- **Confidence tag:** [reported — vendor content from Fellow.ai, an AI notetaker vendor; methodology not independently verified]
- **Verdict:** Accurate in figure, but methodology gap understated
- **Detail:** The 84% figure is confirmed on the page. However, the document presents this as corroborating Schlund & Zitek: "The asymmetry is robust across one peer-reviewed primary study and one vendor survey." The Fellow.ai survey discloses no sample size, no sampling method, and no statistical methodology. It cannot serve as independent corroboration of a peer-reviewed finding. The document's vendor-content flag is present but the framing as "robust" evidence is slightly overstated.
- **Fix:** Add a sentence noting the Fellow.ai survey has no disclosed sample size or methodology, making it directionally consistent with Schlund & Zitek but not independently corroborating.

### Claim 24 — Cohen-Wang et al. arXiv 2505.06914 author attribution
- **Text:** "the Distracting Effect documented in the Real-Time Retrieval lens ([Liu et al., TACL 2024](https://aclanthology.org/2024.tacl-1.9/); [Cohen-Wang et al., arXiv 2505.06914, 2025](https://arxiv.org/abs/2505.06914))"
- **Cited source:** arXiv 2505.06914 — https://arxiv.org/abs/2505.06914
- **Confidence tag:** [verified — cross-references]
- **Verdict:** Major Issue — Fabricated author name
- **Detail:** "Cohen-Wang et al." is a fabricated author attribution. The actual authors of arXiv 2505.06914 are **Chen Amiraz, Florin Cuconasu, Simone Filice, and Zohar Karnin** (Technology Innovation Institute and Sapienza University of Rome). The paper was published at ACL 2025 as "The Distracting Effect: Understanding Irrelevant Passages in RAG." The arXiv ID (2505.06914) and the paper title are correct; only the author name is wrong. This is a textbook AI hallucination as documented in CLAUDE.md Known Failure Mode #1 (fabricated attribution).
- **Cross-reference:** Author list confirmed via arXiv abstract, ACL Anthology listing, and multiple independent citations.
- **Fix:** Replace every instance of "Cohen-Wang et al." with "Amiraz et al." (2025). Full citation: Chen Amiraz, Florin Cuconasu, Simone Filice, and Zohar Karnin, "The Distracting Effect: Understanding Irrelevant Passages in RAG," ACL 2025, arXiv 2505.06914.

### Claim 25 — Stivers et al. 2009 cross-language 208ms mean
- **Text:** "Stivers et al.'s ~208 ms cross-language mean conversational gap"
- **Cited source:** PMC mirror — https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608/
- **Confidence tag:** [verified — referenced in the Real-Time Retrieval lens document]
- **Verdict:** Accurate
- **Detail:** Confirmed: "mean response offset for the full dataset is +208 ms" across 10 languages. Japanese fastest at +7ms, Danish slowest at +469ms. The document uses "~208 ms" with the tilde indicating approximation — appropriate.

### Claim 26 — Nielsen Miller 1-second "flow of thought" threshold
- **Text:** "the Miller-via-Nielsen 1 s 'flow of thought' HCI threshold"
- **Cited source:** Nielsen Norman Group — https://www.nngroup.com/articles/response-times-3-important-limits/
- **Confidence tag:** [verified — same cross-reference]
- **Verdict:** Accurate
- **Detail:** Nielsen confirms the 1.0-second threshold as the "user's flow of thought" limit, citing Miller 1968.

### Claim 27 — Chronicle released April 2026 for ChatGPT Pro on Apple Silicon Macs running macOS 14
- **Text:** "Chronicle, released as an opt-in research preview in April 2026 for ChatGPT Pro subscribers on Apple Silicon Macs running macOS 14 or later"
- **Cited source:** OpenAI Developers: Chronicle — https://developers.openai.com/codex/memories/chronicle
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Minor Issue — partially over-specified
- **Detail:** The Chronicle documentation page confirms: opt-in research preview status ✓; macOS only ✓; ChatGPT Pro ✓. However, the page does not specify Apple Silicon or macOS 14 requirements for Chronicle specifically. The Codex app as a whole requires Apple Silicon and macOS 14 (confirmed via 9to5Mac reporting and OpenAI system requirements), so the statement is factually accurate but the Apple Silicon/macOS 14 requirements are not stated on the Chronicle documentation page itself — they come from the Codex app requirements. The April 2026 release date is confirmed via 9to5Mac (published April 20, 2026). The [verified] tag is slightly over-claiming for the platform-specific details.
- **Fix:** Minor — the factual content is accurate; add a note that Apple Silicon/macOS 14 are requirements for the Codex app generally (not stated on the Chronicle documentation page), or cross-reference the 9to5Mac report for the Apple Silicon confirmation.

### Claim 28 — Chronicle architecture quotes
- **Text:** "Chronicle augments Codex memories with context from your screen" / "Running sandboxed background agents to generate memories from captured screen images" / "storing generated memories locally as unencrypted Markdown files on your device"
- **Cited source:** OpenAI Developers: Chronicle — https://developers.openai.com/codex/memories/chronicle
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** All three descriptions confirmed verbatim or closely paraphrased from the Chronicle documentation. The unencrypted Markdown files detail is confirmed verbatim.

### Claim 29 — Chronicle privacy limitations
- **Text:** "Chronicle 'consumes rate limits quickly and increases prompt injection vulnerability from malicious screen content'"
- **Cited source:** OpenAI Developers: Chronicle
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Both limitations confirmed on the page.

### Claim 30 — Chronicle screen capture deletion
- **Text:** "screen captures are deleted after 6 hours"
- **Cited source:** OpenAI Developers: Chronicle
- **Confidence tag:** [verified]
- **Verdict:** Accurate
- **Detail:** Confirmed: "Screen captures that are older than 6 hours will be deleted while Chronicle is running."

### Claim 31 — Microsoft Recall initial design security characterization
- **Text:** "security researcher Kevin Beaumont's analysis characterised this as 'essentially an infostealer baked into Windows'"
- **Cited source:** Beaumont, DoublePulsar, May 2024
- **Confidence tag:** [reported — Beaumont's published technical analysis; the direct DoublePulsar URL returns a Medium identity-redirect]
- **Verdict:** Accurate — paraphrase confirmed
- **Detail:** Beaumont's accessible article confirms the infostealer comparison: "a keylogger is being baked into Windows as a feature." The document presents this as a paraphrase, not a direct quote, which is correct. The DoublePulsar URL is accessible via redirect chain.
- **Note:** The document also cites "recorded disappearing-message content from Signal and WhatsApp" as part of Beaumont's findings. This specific detail was not found in the retrieved Beaumont article text. The financial/banking data detail (account numbers, balances) was confirmed. The Signal/WhatsApp disappearing-message detail should be treated as [unverified] or removed.

### Claim 32 — Microsoft Recall redesign quote
- **Text:** "Snapshots and any associated information in the vector database are always encrypted… Recall does not share snapshots or associated data with Microsoft or third parties"
- **Cited source:** Microsoft Windows Experience Blog, September 2024 — https://blogs.windows.com/windowsexperience/2024/09/27/update-on-recall-security-and-privacy-architecture/
- **Confidence tag:** [verified — direct retrieval]
- **Verdict:** Accurate
- **Detail:** Both quotes confirmed verbatim. VBS Enclaves, TPM binding, Windows Hello requirements also confirmed. Recall opt-in status confirmed ("Recall is an opt-in experience").

### Claim 33 — Clark & Brennan eight constraints
- **Text:** "Clark and Brennan identify eight constraints that mediated communication places on grounding: copresence, visibility, audibility, cotemporality, simultaneity, sequentiality, reviewability, and revisability"
- **Cited source:** Wikipedia summary of Clark & Brennan 1991; Semantic Scholar bibliographic record
- **Confidence tag:** [reported — paraphrased from secondary summaries; the exact wording in Clark & Brennan is not verbatim here]
- **Verdict:** Accurate
- **Detail:** The eight constraints confirmed via Wikipedia (note: Wikipedia spells it "Contemporality" but the document uses "cotemporality" — both are variant spellings of the same constraint in the literature; not a factual error). The document correctly tags this [reported] since it cannot access the primary text.

### Claim 34 — Norman perceived-affordance refinement
- **Text:** "Norman introduced 'affordance' into design discourse in *The Psychology of Everyday Things* (1988, retitled *The Design of Everyday Things* in 2002) and later refined the concept in 1999 to distinguish 'perceived affordance'… from 'real affordance'"
- **Cited source:** Norman, jnd.org essays
- **Confidence tag:** [reported — Norman's own essays, paraphrased from secondary summaries]
- **Verdict:** Accurate with minor note
- **Detail:** The jnd.org pages confirm the perceived/real affordance distinction. However, the 1999 essay on jnd.org was originally published in *Interactions* May 1999 — Norman uses it to discuss his planned refinement but acknowledges the full refinement appears in later work. The document's framing that Norman "refined the concept in 1999" is broadly accurate.

### Claim 35 — Hosseinmardi PNAS 2025 filter bubble study scope
- **Text:** "four experiments with just under 9,000 users"
- **Cited source:** PNAS 2025 — https://www.pnas.org/doi/10.1073/pnas.2318127122 (HTTP 403)
- **Confidence tag:** [verified — bibliographic record retrieved; direct PDF retrieval failed with HTTP 403]
- **Verdict:** Accurate
- **Detail:** PMC full-text confirms "nearly 9,000 participants" across four experiments (analytic samples of 1,650, 1,679, 2,715, and 1,032). The total of these four samples is 7,076 — the "nearly 9,000" refers to enrolled participants before attrition. The document's "just under 9,000" is consistent with "nearly 9,000" from the PMC text.

### Claim 36 — Hosseinmardi PNAS 2025 polarization finding
- **Text:** "found that presenting users with more partisan video recommendations had no detectable polarising effect on user attitudes in the short term"
- **Cited source:** PNAS 2025
- **Confidence tag:** [verified — bibliographic record retrieved]
- **Verdict:** Accurate
- **Detail:** Confirmed via PMC full text: the study found "limited effects on opinions" and the manipulation "did not produce the theorized effects on political attitudes in a substantial way." The document's characterization is accurate.

### Claim 37 — Cursor architecture claims (Merkle tree, precomputed index)
- **Text:** "Cursor 'builds an index of every file in your workspace by generating vector embeddings'" and "Cursor scans the folder opened in the editor and computes a Merkle tree of hashes"
- **Cited source:** Cursor docs and Cursor secure-indexing blog — https://cursor.com/blog/secure-codebase-indexing
- **Confidence tag:** [reported — vendor content]
- **Verdict:** Accurate
- **Detail:** The Merkle tree claim is confirmed verbatim. The vector embeddings claim is consistent with how Cursor's index is described in their documentation.

### Claim 38 — Cluely "300ms response time" as claimed for transcription specifically
- **Text:** "a claimed '300ms response time' for transcription"
- **Cited source:** Cluely product page
- **Confidence tag:** [verified — direct retrieval of vendor marketing copy]
- **Verdict:** Accurate with important context
- **Detail:** The 300ms claim is confirmed on the Cluely page as a claim about "live transcription" specifically. Third-party testing documents 5-10 second delays in real-world use. The document does not present this as independently verified performance; it correctly presents it as "claimed." The [verified — vendor content] tag is appropriate since what is verified is the marketing claim, not the performance.

---

## Issue Summary

| # | Claim | Severity | Issue | Impact on Conclusions |
|---|-------|----------|-------|-----------------------|
| 1 | "Cohen-Wang et al." for arXiv 2505.06914 | Major | Fabricated author name — actual authors are Amiraz, Cuconasu, Filice, Karnin | Does not affect the substance of the cited finding; damages document credibility significantly |
| 2 | 83,000-user Cluely breach attributed to tldv.io | Major | Wrong source — tldv.io review does not contain this claim; the breach is real but the citation is to the wrong URL | Does not affect the underlying claim (breach is corroborated elsewhere); citation needs correction |
| 3 | Cluely privacy-policy contradiction attributed to tldv.io | Major | Wrong source — tldv.io review does not contain the specific privacy-policy-vs-marketing contradiction claim | The claim itself may be accurate but is unsourced; needs either a primary source for the Cluely privacy policy or removal |
| 4 | "106 experimental studies" (Vaccaro et al.) | Minor | Imprecise unit — 106 experiments from 74 studies, not 106 studies | Does not affect the finding; precision correction needed |
| 5 | "Meeting Score" as a Read.ai live feature | Minor | Term not found at cited URL | Minor — does not affect the substantive characterization of Read.ai's feature set |
| 6 | Chronicle "Apple Silicon Macs running macOS 14" stated as per Chronicle docs | Minor | Requirements confirmed for the Codex app but not stated specifically on the Chronicle page | Does not affect any conclusion; minor over-specification |
| 7 | Fellow.ai 84% figure described as corroboration of Schlund & Zitek | Minor | Vendor survey with no disclosed N or methodology cannot independently corroborate a peer-reviewed finding | Slightly overstates robustness of the evidence; document's vendor-content flag is present but the "robust across one peer-reviewed primary study and one vendor survey" framing needs qualification |
| 8 | Signal/WhatsApp disappearing messages in Beaumont's Recall analysis | Minor | Not confirmed in the retrieved Beaumont text; may be from a different analyst | Does not affect the overarching security critique; remove or downgrade this specific detail |
| 9 | Cluely "Outreach Kaia's claimed 300 ms latency boast" attributed to Outreach | Minor | The 300ms latency claim is Cluely's marketing figure, not Outreach Kaia's. In Q5 the document says "Outreach Kaia's claimed 300 ms TTFT category-norm" — this conflates Cluely's 300ms transcription claim with Outreach Kaia. Outreach does not claim 300ms. | Minor framing error; does not affect any major conclusion |

---

## Patterns

- **Number accuracy:** The peer-reviewed quantitative figures (208ms, 30% vs 7%, 1,200 participants, 106/370, g=−0.23) are all accurately reported. No numbers are inverted, inflated, or fabricated.
- **Caveats from sources:** Consistently preserved. The document adds confidence tags and inline hedges at the level the methodology requires.
- **Direction of errors:** The two major sourcing errors (Cluely breach and privacy-policy contradiction attributed to wrong URL) do not affect the document's conclusions — they are citation errors, not factual inversions. The fabricated author attribution is the only error that damages the document's credibility independent of its conclusions.
- **Confidence tag usage:** Accurate throughout. [verified] tags are applied only where direct retrieval confirmed the claim. [reported] is used appropriately for vendor content and paywall-blocked primaries.
- **Single-source vulnerability:** The Cluely-breach claim rests on a now-deleted Medium post; this is already flagged in the document as [reported — single-source secondary]. The claim needs a surviving secondary source cited instead.
- **Vendor-claim attribution error (Claim 9 above):** In Q5, the document refers to "Outreach Kaia's claimed 300 ms TTFT category-norm" — the 300ms figure is Cluely's marketing claim (for transcription latency), not Outreach Kaia's. Outreach does not make a 300ms claim. This is a minor attribution error within the prose.

---

## Recommendations

1. **CRITICAL — Fix fabricated author attribution:** Replace all instances of "Cohen-Wang et al." with "Amiraz et al. (2025)." Full corrected citation: Chen Amiraz, Florin Cuconasu, Simone Filice, and Zohar Karnin, "The Distracting Effect: Understanding Irrelevant Passages in RAG," Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (ACL 2025), arXiv:2505.06914.

2. **MAJOR — Fix Cluely breach citation:** Replace the tldv.io attribution with a surviving secondary source. Recommended: "([GeekBye, 'Best Cluely Alternatives in 2026 (After the Data Breach)'](https://geekbye.com/blog/best-cluely-alternatives) [reported — secondary; the original Medium post by @nullwalker is HTTP-410])" or Dupple's tool review. Keep the [reported — single-source secondary] tag and note the original primary source (Medium post) is no longer available.

3. **MAJOR — Fix or remove Cluely privacy-policy contradiction claim:** Either (a) directly retrieve the current Cluely privacy policy and verify what it says about participant disclosure, or (b) remove the specific "privacy policy requires informing all call participants" sentence and replace with the general observation that tldv's review notes "Cluely provides no public evidence of GDPR compliance, and its silent operation raises red flags around lawful data processing" [reported — vendor-adjacent review source].

4. **MINOR — Correct Vaccaro unit:** Change "106 experimental studies reporting 370 effect sizes" to "106 experiments (from 74 included papers), yielding 370 effect sizes."

5. **MINOR — Correct Outreach/Cluely 300ms attribution in Q5:** The sentence "Outreach Kaia's claimed 300 ms TTFT category-norm" should read "Cluely's claimed 300 ms transcription latency (Q1) and Outreach Kaia's live-battlecard architecture." Outreach does not claim 300ms.

6. **MINOR — Qualify Fellow.ai corroboration:** Add to Counter-Evidence #4: "The Fellow.ai survey discloses no sample size, recruitment method, or confidence intervals; it is directionally consistent with Schlund & Zitek but cannot serve as independent corroboration."

7. **MINOR — Remove or downgrade Signal/WhatsApp disappearing messages detail:** Beaumont's available text confirms financial-data and infostealer risks but not the Signal/WhatsApp specific detail. Remove this from the Beaumont paraphrase or tag [unverified — not confirmed in retrieved Beaumont text].

8. **MINOR — Downgrade "Meeting Score" confidence:** Change the Read.ai "Meeting Score" claim to add "(specific label not found at cited URL; may be in-product branding)" since the /meetings page confirmed three of the four metrics but not this specific label.
