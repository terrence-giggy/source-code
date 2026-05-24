# Gap Review: BABOK Elicitation Taxonomy and the Requirements-Engineering Tradition

**Reviewed:** 2026-05-22
**Original document:** `practitioners-craft/business-analyst/2026-05-22-babok-and-requirements-engineering.md`
**Gaps identified:** 10
**Critical gaps:** 3

---

## Summary

The document is substantively strong for its stated scope: it maps BABOK's elicitation taxonomy accurately, engages the empirical record (Davis et al. 2006, Pacheco et al. 2018) with appropriate caveats, and surfaces the tacit-knowledge tension honestly. The three most important gaps are: (1) the document is written against BABOK v3 (2015) and does not acknowledge the 2025 IIBA Business Analysis Standard, which replaces the static-book model with a modular framework; (2) the Rueda et al. 2020 family-of-experiments study — the strongest controlled comparison of interview methods since Davis et al. — finds that paper prototyping outperforms unstructured interviews on requirement count and that JAD outperforms both on non-functional requirements, which directly complicates the document's interview-first finding; and (3) the cultural-context problem in requirements elicitation is entirely absent, despite a literature showing that BABOK's default techniques perform differently across cultural contexts — a real gap for a document aimed at senior engineers now likely working in distributed, international-stakeholder environments.

---

## Missing Perspectives

### 1. The Practitioner Who Rejects BABOK Entirely (Agile / Product Management Counter-tradition)

- **What's missing:** The document acknowledges agile in passing (User Stories as 10.48, the Agile Extension) but does not represent the substantive position — widely held among senior engineers and product managers — that BABOK-style elicitation is a waterfall artifact, that "the requirements conversation" has been replaced by the Product Owner role, the continuous-discovery loop, and sprint review feedback, and that the BA role itself has been largely absorbed or eliminated in many agile organizations.
- **Why it matters:** The document's audience is "senior developers transitioning into agent-managed work." That audience has lived through the agile transition and may have strong priors against BABOK as legacy process. Failing to engage this perspective makes the document less credible to its target reader. The BA / Product Owner boundary is genuinely contested (Scrum.org forum discussions, IIBA's own Guide to Product Ownership Analysis, 2022).
- **Suggested sources:** [IIBA Guide to Product Ownership Analysis](https://www.iiba.org/knowledgehub/guide-to-product-ownership-analysis/) (IIBA's own attempt to reconcile these traditions); Scrum.org forum discussions on whether POs should conduct requirements elicitation; Torres, *Continuous Discovery Habits*, 2021 (primary statement of the "replace requirements doc with continuous interview loop" position).

### 2. Cultural and International Context

- **What's missing:** BABOK was created by a North American professional body and encodes culturally specific assumptions about stakeholder directness, meeting norms, and the legitimacy of the "BA as neutral facilitator" role. A growing literature examines how these assumptions fail in non-western contexts — Thai culture research shows cultural context materially affects which techniques work; global-software-development literature (Overcoming Obstacles in Global Requirements Elicitation, ResearchGate, 2024) identifies cultural and linguistic barriers as primary threats. The document is silent on all of this.
- **Why it matters:** Senior engineers in 2026 routinely work with offshore teams, distributed stakeholders, and clients in other national contexts. A guide to requirements elicitation that omits cultural contingency is incomplete for that audience.
- **Suggested sources:** [Overcoming Obstacles in Global Requirements Elicitation: A Multicultural Perspective](https://www.researchgate.net/publication/381263734_Overcoming_Obstacles_in_Global_Requirements_Elicitation_A_Multicultural_Perspective) (2024); [Cultural Context and its Impact on Requirements Elicitation in Thailand](https://www.researchgate.net/publication/293181253_Cultural_Context_and_its_Impact_on_Requirements_Elicitation_in_Thailand); [Cost-effective communication model for requirements elicitation in global software development](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10618438/) (Scientific Reports, 2023).

### 3. Non-English and Non-US Practitioner Experience

- **What's missing:** Related to cultural context but distinct: how does the BABOK framework transfer to practitioners who work in languages other than English, or to organizations in regions with different professional norms? This is briefly implied by the international-stakeholder gap above but deserves its own note — BABOK's "Stakeholder" concept, its workshop norms, and its conflict-resolution framing all encode specific cultural assumptions.
- **Why it matters:** Smaller concern for the specific audience (senior US/anglophone developers) but worth one sentence of acknowledgement in the Counter-Evidence section.
- **Suggested sources:** IIBA's own accessibility claim for the 2025 Business Analysis Standard ("available to everyone as a free PDF, regardless of region or resources") signals awareness of this gap.

---

## Unaddressed Counterarguments

### 1. Paper Prototyping Outperforms Structured Interviews (Rueda et al. 2020)

- **The document says:** Interviews — preferentially structured — are the most effective elicitation technique, citing Davis et al. 2006 and Pacheco et al. 2018.
- **The counter-evidence says:** Rueda et al. 2020, "Requirements Elicitation Methods based on Interviews in Comparison: A Family of Experiments" (*Information and Software Technology*, 167 subjects, 4 replications over 3 years), found that Paper Prototyping yields the best results for maximum requirement count and most functional requirements; JAD yields the best results for non-functional requirements and minimum overlapping; and Unstructured Interviews is fastest but yields poor quality. This is not a refutation of structured interviews (the Rueda study compared unstructured interviews, JAD, and paper prototyping — not structured interview specifically), but it substantially complicates the "interviews are the workhorse" conclusion.
- **Sources:** [Rueda et al. 2020 — ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0950584920301282); [ResearchGate PDF](https://www.researchgate.net/publication/341813408_Requirements_Elicitation_Methods_based_on_Interviews_in_Comparison_A_Family_of_Experiments); [Semantic Scholar record](https://www.semanticscholar.org/paper/Requirements-elicitation-methods-based-on-in-A-of-Rueda-Panach/a114d7f98bc620530abcbf3f14aac51fdef64c85).
- **Recommendation:** Acknowledge. Add a note in Guiding Question 2 or Counter-Evidence that the Rueda et al. 2020 family-of-experiments study finds prototyping superior for requirement count and JAD superior for non-functional requirements — which is consistent with Pacheco et al.'s "prototyping effective for complex systems" but directly challenges the unqualified "interviews most effective" reading. The document's existing caveat (Davis et al.'s authors themselves flag that findings are not replicated) would be stronger if it cited a study that found a different ordering.

### 2. LLM-Automated Requirements Elicitation (Temporal Gap — 2025)

- **The document says:** The elicitation skill gap is a human-skill problem: technique repertoire, question construction, active listening, facilitation. The document frames the problem as a permanently human skill.
- **The counter-evidence says:** A 2025 paper presented at Requirements Engineering 2025 (Korn et al., "LLMREI: Automating Requirements Elicitation Interviews with LLMs") tested LLM-based automated interviewing in 33 simulated stakeholder interviews. Findings: LLMREI makes a similar number of errors compared to human interviewers, extracts a large portion of requirements, and generates highly context-dependent questions. A parallel 2025 study evaluates LLM performance in generating functional and non-functional requirements from elicitation transcripts.
- **Sources:** [LLMREI paper — arxiv](https://arxiv.org/abs/2507.02564); [Requirements Engineering 2025 conference record](https://conf.researchr.org/details/RE-2025/RE-2025-Research-Papers/2/LLMREI-Automating-Requirements-Elicitation-Interviews-with-LLMs); [ReqElicitGym benchmark](https://arxiv.org/html/2602.18306).
- **Recommendation:** Acknowledge as a temporal gap, flagged in Implications. The project's thesis ("the human is the bottleneck") is challenged — or reinforced in a different direction — if the BA's interview function is partially automatable. The document should note, even briefly, that the LLM-as-interviewer literature is live and that the tacit-knowledge problem is the limiting factor where automation currently fails.

### 3. The "Analyst Experience Doesn't Matter" Finding Needs Qualification

- **The document says:** "Analyst experience does not appear to be a relevant factor" — citing Davis et al. 2006.
- **The counter-evidence says:** Hickey and Davis's own later work (2003–2004) found that experienced analysts select techniques based on a richer model of situational contingency, while less experienced analysts default to either the only technique they know or "what worked last time." This is not a contradiction — experience may matter for technique selection without mattering for raw elicitation effectiveness holding technique constant — but the document does not draw this distinction. The Hickey-Davis contingency model work is cited in the document's Guiding Question 2 section but only for the conclusion that BABOK does not cite it; the implication that the model resolves the "experience paradox" is not drawn.
- **Sources:** [Hickey & Davis, "A Unified Model of Requirements Elicitation," *Journal of Management Information Systems*, 2004](https://www.researchgate.net/publication/220591897_A_Unified_Model_of_Requirements_Elicitation); [Hickey & Davis, "Elicitation Technique Selection: How Do Experts Do It?", RE 2003](https://www.researchgate.net/publication/221222199_Elicitation_Technique_Selection_How_Do_Experts_Do_It); [Semantic Scholar record for the How Do Experts Do It paper](https://www.semanticscholar.org/paper/Elicitation-technique-selection:-how-do-experts-do-Hickey-Davis/d8792c648bfb97c656d237a2106c310bb00c5518).
- **Recommendation:** Refine. The document should distinguish (a) "analyst experience does not predict elicitation effectiveness holding technique constant" (Davis et al. 2006) from (b) "experienced analysts select better-fit techniques, which is how experience expresses itself" (Hickey & Davis 2003–2004). Both claims can be true. The current framing suggests that experience doesn't matter at all, which the Hickey-Davis work substantially qualifies.

---

## Logical & Reasoning Gaps

- **Gap:** The document concludes that the "structured interview" is the default and most effective technique, but the Davis et al. 2006 review compared interviews to card sorting, ranking, and thinking aloud — not to prototyping or contextual inquiry. The scope of the comparison is not made explicit when the document generalizes "interviews are the workhorse." The Rueda et al. 2020 finding (prototyping wins on requirement count) is relevant here precisely because it tests a different comparison set.
  - **Location:** Guiding Question 2, Findings paragraph on Davis et al. 2006; Counter-Evidence section first paragraph.
  - **Suggestion:** Add a parenthetical noting which techniques Davis et al. actually compared interviews against, so the reader understands the generalization's limits.

- **Gap:** The document treats the Coughlan and Macredie 2002 "conflict as resource" finding as if it generalizes to requirements-engineering contexts, but C&M's paper is a methodological comparison, not an outcome study. The claim that conflict can "become a mechanism for enabling learning" is an interpretive argument by C&M, not an empirical finding.
  - **Location:** Guiding Question 5, "Coughlan and Macredie on conflict as resource" subsection.
  - **Suggestion:** Add a confidence tag ([reported] or note as interpretation) to the conflict-as-resource claim. It's useful framing, but it is not evidenced the same way the Davis/Pacheco findings are.

- **Gap:** The document's Implications section claims the BA literature is "the most mature, codified body of practice for the *named* problem." This comparative claim — most mature relative to all other traditions — is asserted without evidence. The clinical interview literature (covered elsewhere in this domain) may have a stronger empirical base on many of the same underlying skills. The document itself notes that the "neighbouring lenses" fill gaps BABOK leaves open, which quietly undermines the "most mature" framing.
  - **Location:** Implications, first paragraph.
  - **Suggestion:** Qualify: "the most mature, codified body of practice *under a formal standards umbrella*" or "the tradition with the most developed vocabulary for named elicitation technique," which is what the evidence actually supports.

---

## Temporal Gaps

- **Development:** IIBA released the 2025 Business Analysis Standard — a new 60-page document that replaces the static-book BABOK model with a modular, adaptable ecosystem. The six knowledge areas and 30 task descriptions remain, but IIBA now frames the Standard as the "direction for the future of the BABOK Guide" rather than BABOK v3 as the definitive text. The document under review is written entirely against BABOK v3 (2015), with no mention of this update.
  - **Date:** February 2025 (PDF release); ongoing 2025 rollout.
  - **Impact:** Moderate. The BABOK v3 taxonomy, section numbers, and technique list the document relies on remain accurate — the Standard does not replace them. But the framing that "BABOK is the most-used standard" should note the ecosystem is in transition. The document's failure to mention the 2025 Standard also means a reader in 2026 may find the document slightly dated on the standards-landscape question.
  - **Source:** [IIBA Business Analysis Standard landing page](https://www.iiba.org/knowledgehub/the-business-analysis-standard/); [IIBA blog: "The Updated Business Analysis Standard"](https://www.iiba.org/business-analysis-blogs/the-updated-business-analysis-standard-your-foundation-for-success/); [PDF of the Standard itself](https://rgfgroup.com/wp-content/uploads/2025/02/IIBA-The-Business-Analysis-Standard.pdf).

- **Development:** LLMREI and related LLM-as-interviewer research (2025) is a genuinely new development in the elicitation field. See the counterargument section above for full treatment.
  - **Date:** 2025 (RE 2025 conference).
  - **Impact:** Moderate for this document. Significant for the project's broader thesis about "the human as bottleneck."
  - **Source:** [LLMREI — arxiv](https://arxiv.org/abs/2507.02564).

---

## Scope Coverage

**Lens guiding questions addressed:**

- **GQ1: What is BABOK's elicitation taxonomy?** — Well covered. The full 50-technique list, three types, five tasks, and Robertson parallel are all present. The Robertson apprenticing / MTRP parallel is appropriately flagged as secondary source.
- **GQ2: What does each technique optimize for, and when is each appropriate?** — Partially covered. Covered well for the eight major techniques (interviews, workshops, observation, brainstorming, document analysis, focus groups, surveys, prototyping). The "when is each appropriate" question — contingency — is answered mainly in the negative ("BABOK doesn't give a reliable contingency model"). The Hickey-Davis contingency model exists and is named but its content is not summarized. The gap between "BABOK doesn't tell you when to use what" and "here's what the literature does tell you" is not fully closed.
- **GQ3: What does the BA literature say about facilitator skill and what is trainable?** — Partially covered. The trainable-components list is concrete. The "evidence is thin" conclusion is honest. Missing: a cleaner statement of what the Hickey-Davis work found about expert vs. novice technique selection, which is the most specific evidence on facilitator judgment in the academic literature.
- **GQ4: Where does BA practice address the implicit-knowledge problem?** — Well covered. The Polanyi premise, BABOK's tangential engagement via Observation 10.31, the Robertson apprenticing technique, Coughlan and Macredie's explicit framing, and Ferrari et al.'s ambiguity-as-signal contribution are all present and well-integrated.
- **GQ5: How does BA practice handle multi-stakeholder situations?** — Partially covered. BABOK's primitives (stakeholder matrix, onion diagram, personas, RACI) are covered; the conflict-facilitation literature is engaged via Coughlan & Macredie and the Curtis et al. field study. Missing: the document does not address power asymmetry among stakeholders — what happens when the person with formal authority is not the person with the most relevant knowledge. This is a practically important gap for senior engineers who work where technical authority and organizational authority diverge.

**Sub-topics within scope but not covered:**

- **Power asymmetry in stakeholder constellations** — The document covers "conflicting requirements" but not the specific case where the stakeholder with decision authority (RACI "Accountable") has less domain knowledge than the stakeholder in the subject-matter-expert role. This is a routine problem in enterprise consulting and in the senior-developer-as-consultant context the project targets. The Hickey-Davis literature and Coughlan-Macredie both touch this obliquely.
- **Non-functional requirements elicitation** — The document notes that workshops help with "stakeholder collaboration and conflict resolution" per Pacheco et al., and the Rueda et al. 2020 study found JAD superior for non-functional requirements, but the document does not engage the specific problem of eliciting NFRs. For senior engineers, NFR elicitation (performance, security, scalability, availability) is often where the gap between what clients say and what they need is widest.
- **Written/async elicitation** — BABOK's Survey or Questionnaire (10.45) is covered, but the document doesn't address the increasingly common scenario where elicitation happens primarily through written channels (Slack, email threads, shared documents, async video) rather than synchronous conversation. This is a real gap for distributed-team contexts.

---

## Cross-Lens and Cross-Domain Connections

- **Connection to The Ethnographer & User Researcher lens:** The document mentions contextual inquiry and apprenticing as tacit-knowledge techniques but defers to the ethnographer lens for their full treatment. This is correct. What is not noted: the Rueda et al. 2020 study's paper-prototyping finding connects directly to the JTBD interview tradition in the ethnographer lens — both emphasize that giving the stakeholder something concrete to react to outperforms open-ended questioning for requirement completeness. This cross-lens bridge is worth noting explicitly in a future synthesis.

- **Connection to The Clinician's Interview lens:** The document mentions (in Guiding Question 3) that the "clinical-interview lens of this domain ... will treat motivational interviewing as a much more developed evidence base for the same skill." This is a good forward-pointer. What's missing: the document does not note that the clinician lens's evidence base (motivational interviewing, reflective listening) directly addresses the "what is actually trainable" gap — which is where the BA literature is thinnest. The cross-lens connection should note that the MI evidence base partially fills the BA literature's "judgment layer" gap.

- **Connection to Tradecraft / Elicitation lens:** Tradecraft's structured-elicitation literature (HUMINT, cognitive interviewing) is not mentioned in this document. The DA domain's HUMINT source-handling document covers rapport and source management — both of which are practically identical to the BA facilitator skill the document finds under-evidenced. A cross-domain connection noting that the structured elicitation literature in Tradecraft offers the strongest evidence base for the "judgment layer" the BA document cannot locate in its own literature would strengthen the Implications section.

- **Connection to The Knowledge Front lens:** The document's treatment of the tacit-knowledge problem (Guiding Question 4) is the most direct point of connection to Domain 4 (Karpathy's LLM-as-knowledge-base thesis). Both are asking: how do you get knowledge out of a person's head and into a typed artifact? The BA document's conclusion — that contextual-inquiry-style techniques outperform abstract questioning for tacit knowledge — directly parallels the Knowledge Front question of whether a real-time AI assistant changes the elicitation dynamics in a BA-style conversation.

---

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Rueda et al. 2020 family-of-experiments finding (paper prototyping > unstructured interview on requirement count; JAD > both on NFRs) is absent — directly complicates the "interviews are the workhorse" conclusion | Unaddressed counterargument | Add 2-3 sentences in Guiding Question 2 and/or Counter-Evidence noting the Rueda et al. finding and how it qualifies the Davis et al. conclusion; cite the ScienceDirect record |
| 2 | 2025 IIBA Business Analysis Standard is unacknowledged — document is written as if BABOK v3 (2015) is the current state of the art | Temporal gap | Add a note in Overview or Sources noting the 2025 Standard exists; clarify that BABOK v3 section numbers and technique list remain accurate but the standards ecosystem is in transition |
| 3 | Cultural/international context is entirely absent — BABOK's technique defaults encode cultural assumptions that fail in non-western contexts | Missing perspective | Add a brief acknowledgement in Counter-Evidence that BABOK's facilitator-as-neutral-third-party and direct-questioning assumptions have documented cross-cultural limitations; cite the 2024 multicultural RE paper |
| 4 | The "analyst experience doesn't matter" finding is stated too strongly — Hickey-Davis 2003–2004 work shows experience expresses itself through technique selection, not raw elicitation effectiveness | Logical gap / incomplete framing | Distinguish: experience matters for selecting the right technique, not for effectiveness of a given technique once selected; this distinction is important for the "what is trainable" question |
| 5 | LLM-as-interviewer literature (LLMREI 2025) is a live development that directly bears on the project's thesis about humans as the bottleneck | Temporal gap | One-sentence acknowledgement in Implications that automated RE interview research is live, with the tacit-knowledge problem as the current limiting factor where automation under-performs |
