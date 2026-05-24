# Gap Review: The Knowledge Front: The Conversation Surface: Meeting copilots, sales-engineering tooling, the affordance-shapes-use dynamic, and spoken vs. written design

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/conversation-surface/2026-05-22-meeting-copilots-and-conversation-surfaces.md`
**Gaps identified:** 9
**Critical gaps:** 2

---

## Summary

This is the most analytically sophisticated document in the Knowledge Front domain, and its central thesis — that affordance shapes use more than capability does, and that the HCI literature on AI overreliance runs against the vendor marketing — is well-evidenced and tightly argued. The two critical gaps are: (1) a systematic blind spot on the counterparty experience — the document is almost entirely written from the user's perspective; the client's experience of being in a bot-attended meeting is not examined despite being directly relevant to the project's intake-quality thesis; and (2) a missing treatment of the novice/expert asymmetry that cuts against the document's strong claim that live AI suggestion degrades performance, since the existing research suggests the claim applies most forcefully to experts and may be reversed for less-experienced practitioners — a distinction that matters for how the finding is read by the project's audience. Neither gap invalidates the thesis; both weaken the completeness of the Counter-Evidence section.

---

## Missing Perspectives

### Gap 1 (CRITICAL): The Counterparty's Experience

- **What's missing:** The document examines how meeting copilots affect the *user* (the senior consultant operating the tool), but gives almost no direct attention to how being in an AI-mediated meeting affects the *client* — the counterparty whose trust the consultant is trying to earn and whose truth-telling the consultant is trying to elicit. The Schlund & Zitek 2024 finding is cited, and the Fellow.ai 84%-modify-behaviour figure is cited, but both are framed as surveillance effects on the monitored party in a laboratory or organizational setting. The practitioner-specific question — how does a *client* experience a discovery call where they know (or sense) an AI bot is present, and does that experience affect the quality of information they share? — is not engaged directly.
- **Why it matters:** The project's core thesis is that the senior engineer's new bottleneck is human intake. If the meeting-bot affordance causes the *client* to share less, hedge more, or choose the socially safe answer over the accurate one, the intake-quality damage goes beyond what the consultant's overreliance does to their own thinking — it poisons the source data before it reaches the consultant at all. This is a stronger claim than the document makes, and it is better supported by the existing evidence than the document acknowledges.
- **Suggested sources:** The enterprise privacy concern literature on AI note-taker presence suggests clients do react — see [Basil AI: Enterprise Privacy Concerns](https://basilai.app/articles/2026-02-24-microsoft-copilot-meeting-recorder-enterprise-privacy-concerns.html) for a 2026 summary of enterprise pushback on Copilot as meeting recorder. The negotiation-coaching-bots literature (MIT Gradel Lab preprint, Sep 2024: [Negotiation Coaching Bots](https://gradel.mit.edu/wp-content/uploads/2025/02/Negotiation-Coaching-Bots-Preprint-Released-Sep-2024.pdf)) found asymmetric information advantages in negotiation change the interaction quality for both parties. The Schlund & Zitek finding itself is the right anchor; the document simply does not draw the intake-quality implication explicitly.

### Gap 2: The Accessibility / Accommodation Use Case

- **What's missing:** The document treats live transcription primarily as an AI-mediated surveillance and retrieval technology. It does not acknowledge that for users with hearing impairments, non-native speakers, or users with cognitive or attention differences, live transcription and AI captioning are *accommodations*, not optional tooling — and the "Granola no-bot" architecture is not available to them for equity reasons.
- **Why it matters:** The document's conclusion that the Granola no-bot architecture and on-device transcription are the interventions that mitigate surveillance effects is implicitly a recommendation available only to neurotypical, hearing-fluent participants. For a project aimed at senior software practitioners (who do work in diverse cognitive and sensory contexts), the accommodation use case is a legitimate limiting condition on the design heuristic "less AI in the room is better."
- **Suggested sources:** [Otter.ai on AI accessibility](https://otter.ai/blog/ai-for-accessibility); [U.S. Access Board preliminary findings on AI for disability community, Nov 2024](https://www.access-board.gov/news/2024/11/07/u-s-access-board-presents-preliminary-findings-on-artificial-intelligence-ai-for-disability-community-and-ai-practitioners/). This is not a primary research gap — it is a one-paragraph limitation acknowledgment that should appear in Counter-Evidence or Limitations.

### Gap 3: Non-US / Non-Anglophone Regulatory Context

- **What's missing:** The document treats the regulatory landscape for meeting recording and AI in meetings primarily through US consent law (cross-referenced to the Recorder's Posture lens) and Microsoft's US-centric enterprise documentation. European regulatory context — GDPR's restrictions on the processing of voice data in meeting recordings, and the EU AI Act's categorization of AI systems used in employment contexts — is absent. Several of the tools reviewed (Read.ai, Otter, Microsoft Copilot) ship into EU enterprise contexts where the regulatory constraints are materially different.
- **Why it matters:** The document's practitioner audience includes consultants who work with EU clients or within EU-regulated industries. The claim that "the meeting-bot affordance changes how people speak" has a GDPR dimension — it is not always legally permissible to run an AI transcription bot in a client meeting under EU law without additional consent processes. This is not just a footnote; it changes whether the tools surveyed are even deployable in a practitioner's actual client engagement.
- **Suggested sources:** General GDPR awareness of the constraint exists in the practitioner literature; a one-sentence acknowledgment with cross-reference to Recorder's Posture would close the gap without requiring new primary research.

---

## Unaddressed Counterarguments

### Gap 4 (CRITICAL): The Novice/Expert Asymmetry as a Counter to the Overreliance Claim

- **The document says:** "The Vaccaro 2024 meta-analysis specifically predicts that the AI suggestion will *degrade* the consultant's performance on the decision-making part of the call" (Q3 and Counter-Evidence #1). The document treats the senior consultant case as the canonical use case, and the HCI evidence as straightforwardly negative for that case.
- **The counter-evidence says:** A consistent finding across the AI-assistance literature is that AI copilots *benefit* novice and lower-expertise workers significantly more than senior experts — and that for expert workers, the AI suggestion may introduce overreliance, but for novice workers the AI provides a floor that improves outcomes. The GitHub Copilot research found less-experienced programmers benefit more than seniors (IBM research corroborates). Tutor Copilot (arXiv 2410.03017) found that students of lower-rated tutors improved mastery by 9 percentage points relative to the control when using AI tutoring copilot. This creates a reading problem: the document's claim that live AI suggestion degrades senior-consultant performance may be accurate, but it appears to rest on research that is domain-agnostic, and a reader who applies the same logic to junior consultants or less-experienced sales reps would draw the opposite conclusion. The document's framing does not surface this asymmetry.
- **Sources:** [Microsoft Research: Generative AI in Real-World Workplaces (2024)](https://www.microsoft.com/en-us/research/wp-content/uploads/2024/07/Generative-AI-in-Real-World-Workplaces.pdf) — finds largest impact on novice/low-skilled workers; [Tutor Copilot arXiv 2410.03017](https://arxiv.org/pdf/2410.03017); [Resumly: How AI impacts junior vs senior employees differently](https://www.resumly.ai/blog/how-ai-impacts-junior-vs-senior-employees-differently); Vaccaro et al.'s own paper notes the human-performance-vs-AI conditional (human-AI gains when humans outperform AI, losses when AI outperforms) — which is what the document cites. But the document elides the implication: Outreach Kaia is most sold to *sales development representatives* who are explicitly *less expert* than the senior consultant, not to senior consultants. For that population, the Vaccaro finding predicts gains, not losses.
- **Recommendation:** Acknowledge explicitly in Counter-Evidence #1 or #2 that the Vaccaro et al. conditional — "gains when humans outperform AI, losses when AI outperforms humans" — means the live-battlecard category's target market (junior reps and ramping salespeople) is precisely the population where the peer-reviewed literature *predicts gains*, not losses. The document's thesis is most accurate as applied to the *senior consultant* case the project is built around; it is over-applied when read as a general claim against live AI suggestion for all practitioners.

### Gap 5: Enterprise Adoption and Positive Practitioner Evidence (Vendor-Filtered)

- **The document says:** "there is no independent measurement of whether sales-engineering live-battlecard systems actually improve consulting / sales outcomes" (Counter-Evidence #5).
- **The counter-evidence says:** While the document is correct that *vendor-self-reported* outcomes (Outreach's 36%, Gong's "50% win rate improvement") are not independent evidence, the claim that *no* independent measurement exists is a strong negative claim. The Microsoft Copilot Usage Report 2025 ([Microsoft AI](https://microsoft.ai/news/its-about-time-the-copilot-usage-report-2025/)) reports enterprise productivity outcomes that, while not meeting-copilot-specific and not independently replicated, represent a larger-scale deployment study than the document acknowledges. This does not change the document's conclusion, but the "no independent measurement exists" framing is slightly over-broad.
- **Sources:** [Microsoft Copilot Adoption Statistics 2026](https://www.stackmatix.com/blog/copilot-market-adoption-trends); [Microsoft Copilot Usage Report 2025](https://microsoft.ai/news/its-about-time-the-copilot-usage-report-2025/)
- **Recommendation:** Soften the "no independent measurement" claim to "no *peer-reviewed independent* measurement of live-battlecard systems specifically." The distinction between deployment studies (large N, vendor-administered) and peer-reviewed randomized experiments (smaller N, independent) is the operative one, and the document's evidence standards already make this distinction implicit; making it explicit would be more accurate.

### Gap 6: Enterprise Organizational-Policy Response as a Third Category

- **The document says:** The market is two categories — general-purpose (post-call intelligence) and sales-engineering (real-time injection). Enterprise IT policy is treated only in the privacy/surveillance section.
- **The counter-evidence says:** A third response has emerged at scale in 2026: large enterprises are *banning* or *strictly governing* meeting copilot presence in client-facing meetings — not because of the HCI literature but because of enterprise data-security and attorney-client privilege concerns. The US House of Representatives' Copilot ban (later reversed) and the WhatsApp ban on third-party AI chatbots beginning January 2026 illustrate that *institutional actors* are developing their own product-category governance that the document does not survey. This is not an HCI argument; it is a deployment-environment argument that shapes which tools are actually available to the senior consultant.
- **Sources:** [US House reverses Copilot ban — Computerworld](https://www.computerworld.com/article/4059513/us-house-of-representatives-reverses-ai-ban-staffers-will-have-access-to-microsoft-copilot.html); [Microsoft Teams compliance change June 2026 — Neowin](https://www.neowin.net/news/microsoft-is-making-a-major-compliance-change-in-teams/)
- **Recommendation:** Add a paragraph in Q1 or Q4 noting that enterprise policy is itself a market-shaping force: some clients will prohibit AI note-takers from discovery calls, eliminating the choice of tooling for the consultant regardless of the HCI evidence. This is a practitioner-relevant constraint the document does not mention.

---

## Logical and Reasoning Gaps

### Gap 7: The Affordance Thesis is Understated in the Implications

- **Gap:** The document's central interpretive thesis — "affordance, not capability, is the load-bearing design variable" — appears clearly in Guiding Question 3 (Norman's perceived-affordance frame) and in Implication #4. However, the document does not explicitly test this thesis against the text-side surface. On the text-side surface (Claude Code, Cursor, ChatGPT Chronicle), the affordance is also *shaped by design* — the diff-and-review UI in Claude Code is itself a cognitive-forcing design, but this is presented as an accidental virtue ("perhaps accidentally, ended up with the cognitive-forcing-by-default design") rather than as a design principle that could be intentionally applied to the spoken surface. The implication that the spoken surface *could be redesigned* to have a cognitive-forcing affordance is not drawn, even though the Buçinca et al. paper's entire point is that such redesigns are possible and effective.
- **Location:** Implication #4 and Guiding Question 3.
- **Suggestion:** Add one sentence in Implications #4 noting that the text-side cognitive-forcing affordance is not accidental — it is the product of a review-before-commit workflow — and that a spoken-surface analogue (e.g., a battlecard that requires a deliberate keyboard shortcut to expand rather than surfacing automatically) is a design choice that existing tools (notably Cluely's keyboard-shortcut activation model) have partially implemented.

### Gap 8: The "Two Product Categories" Framing Overstates the Binary

- **Gap:** The document's overview and Implication #1 state that the 2026 meeting-copilot market is "two product categories sharing a name." This binary is analytically useful but the document itself provides evidence against it: Microsoft 365 Copilot has features in both categories (in-call Q&A against transcript + post-call summaries), Otter's AI Chat operates "during and after," and Fireflies' Live Assist is documented but with ambiguous retrieval scope. The binary is a heuristic, not a taxonomy, and the document's own per-tool analysis shows the real distribution is a spectrum.
- **Location:** Overview paragraph and Implication #1.
- **Suggestion:** Soften the "two product categories" claim to "a spectrum with two poles" or note explicitly in Implication #1 that several tools occupy the middle of the spectrum. The analytical value of the binary is preserved as a framing device without overstating the empirical clarity of the distinction.

---

## Temporal Gaps

### Gap 9: The Real-Time AI Copilot Category Is Moving Faster Than the Document Acknowledges

- **Development:** The Cluely-alternative category has proliferated significantly: as of May 2026, there are at least 10 direct competitors (Final Round AI, Control, Dupple, InterviewMan, GeekBye, Saner.AI, etc.) all advertising "stealth" real-time suggestion. The document treats Cluely as a singular outlier, but the market evidence suggests it is now a category, not an exception.
- **Date:** Multiple sources accessed May 2026 confirm this proliferation.
- **Impact:** The document's framing of Cluely as "the only vendor in the meeting-copilot category that advertises live response suggestion as a primary feature" (Q1) is now factually inaccurate as a description of the broader market. It was probably accurate when the category consisted only of sales-engineering tools; it is not accurate in 2026 when Cluely-clones are mainstream career tools.
- **Source:** [Dupple: 8 Best Cluely Alternatives in 2026](https://dupple.com/learn/cluely-alternatives); [GeekBye: Best Cluely Alternatives After the Data Breach](https://geekbye.com/blog/best-cluely-alternatives); [OphyAI: Best AI Interview Copilot Tools in 2026](https://ophyai.com/blog/career-advice/best-ai-interview-copilot-tools-2026). Note: these are all vendor-adjacent sources; the proliferation is a category observation, not a quality claim.
- **Recommendation:** The sentence in Q1 stating Cluely is "the only vendor" advertising live response suggestion as a primary feature should be revised to note that Cluely is the *category originator* or the *most prominent example*, and that a cohort of direct competitors (Final Round AI, Control, Dupple, and others) now occupy the same market position. The document's Counter-Evidence #3 and Limitation #9 already acknowledge the market is moving fast; the specific "only vendor" claim should be corrected inline.

---

## Scope Coverage

**Lens guiding questions addressed:**

| Guiding Question | Coverage |
|-----------------|----------|
| GQ1: What do 2026 meeting copilots do during a live call? | Well covered — per-tool analysis with vendor-content flagging |
| GQ2: What sales-engineering tooling is shipping for live conversation? | Well covered — Kaia, Clari, Gong, Chorus per-tool analysis |
| GQ3: How does affordance shape what knowledge gets used? | Well covered — Norman, Clark & Brennan, Buçinca, Vaccaro, CHI 2024 |
| GQ4: What does text-side retrieval look like during async client communication? | Well covered — Claude Code, Cursor, Chronicle, practitioner workflow |
| GQ5: How are written and spoken surfaces different? | Well covered — temporal, social, cognitive, design-convergence / design-divergence |

All five guiding questions are substantively addressed. No scope gaps relative to the lens README.

**Sub-topics within scope but not covered:**

- The counterparty's experience of being in an AI-mediated meeting (Gap 1 above) — within scope of GQ1 and directly relevant to the project's intake-quality thesis
- Enterprise policy as a deployment constraint (Gap 6 above) — within scope of GQ1 and GQ4

---

## Cross-Lens and Cross-Domain Connections

- **Connection to The Look-Up Stigma lens:** The document correctly cross-references this lens for the ethics dimension of live AI suggestion. The gap is that the stigma lens's finding about professional-ethics regulatory pressure (NYC Bar 2025-6, California AB 3030) making *invisible* AI use a violation is a significant counter-pressure on Cluely-category tools that the conversation-surface document only touches in passing (Cluely's privacy-policy contradiction). The full regulatory-ethics constraint on live AI suggestion should be understood as a complement to the HCI overreliance argument, not as a separate topic.
- **Connection to The Recorder's Posture / Recording Law lens:** The document correctly defers counterparty consent to Recorder's Posture. The gap identified here (Gap 3, GDPR context) applies in that lens too; this review flags it here so the Recorder's Posture lens review can address it.
- **Connection to Domain 2 (Practitioner's Craft):** The motivational-interviewing and therapeutic-stance literature in Practitioners' Craft explicitly addresses how the *presence of a third party* changes the interview dynamic — a finding directly applicable to the AI bot presence question. This connection is not drawn in the Conversation Surface document; it would enrich Counter-Evidence #4 (the participation question is empirically contested).
- **Connection to Domain 5 (The Apprenticeship):** The document's Implication #7 notes that "the async / text-side affordance is the better-evidenced design; the live / spoken affordance is contested." This cuts directly into Domain 5's thesis about interpersonal craft as a learned skill — if live AI suggestion degrades performance on the discovery call precisely where the senior consultant's expertise is most valuable, then the engineer's interpersonal skill-building agenda (Domain 5) is the correct response, not more AI tooling on the live surface. This connection between domains is implicit in the Implications but not drawn explicitly.

---

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Counterparty experience of AI-mediated meeting not examined | Missing perspective | Add 1-2 paragraphs in Q1 or Counter-Evidence engaging how client behaviour changes during bot-attended calls, specifically the intake-quality implication. Anchor to Schlund & Zitek, Clark & Brennan asymmetric visibility, and the practitioner-enterprise pushback literature. |
| 2 | Novice/expert asymmetry absent from overreliance counter-evidence | Unaddressed counterargument | Add explicit acknowledgment in Counter-Evidence #1 that Vaccaro et al.'s conditional predicts *gains* for the novice-rep population that is actually Outreach Kaia's target market; the degradation finding is specific to the expert-outperforms-AI case. |
| 3 | "Only vendor" claim for Cluely is now factually inaccurate | Temporal gap | Revise the Q1 Cluely paragraph to note it is the category originator, not the only vendor; cite 2-3 Cluely-clone competitors to document the category emergence. |
| 4 | Enterprise policy as deployment constraint not addressed | Scope gap | Add a paragraph in Q1 or Q4 noting that enterprise IT policy prohibiting AI note-takers in client-facing meetings is a real practitioner constraint that the HCI evidence does not address. |
| 5 | "Two product categories" binary is over-clean relative to the per-tool evidence | Reasoning gap | Soften to "spectrum with two poles" or add a sentence in Implication #1 acknowledging the tools in the middle of the spectrum. |
| 6 | Accessibility/accommodation use case absent from limitations | Missing perspective | Add one sentence in Limitations (#8 or as #11) noting that the "less AI in the room" design heuristic assumes neurotypical hearing-fluent participants; live transcription is an accommodation for others. |
| 7 | GDPR / EU regulatory context absent | Missing perspective | Add a cross-reference sentence in Q1 or Q4 noting that EU-regulated contexts impose additional consent and data-processing constraints on meeting copilot deployment. |
| 8 | Domain 5 connection not drawn explicitly | Cross-domain connection | Implication #7 is the natural place for a one-sentence connection: if live AI degrades the senior consultant's performance, Domain 5's interpersonal-craft agenda is the correct response to the gap. |
| 9 | Affordance redesign implication understated in text-side / spoken-surface comparison | Reasoning gap | Add one sentence in Implication #4 noting the review-before-commit workflow as a deliberate cognitive-forcing design, and that a spoken-surface analogue exists (keyword-shortcut-to-expand rather than auto-surface battlecards). |
