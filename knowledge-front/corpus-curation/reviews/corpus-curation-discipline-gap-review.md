# Gap Review: The Knowledge Front: Corpus Curation: Personal corpus curation as discipline

**Reviewed:** 2026-05-22
**Original document:** `knowledge-front/corpus-curation/2026-05-22-corpus-curation-discipline.md`
**Gaps identified:** 10
**Critical gaps:** 2

---

## Summary

The document is substantively comprehensive for its scope and addresses all five guiding questions with appropriate rigour. The PKM-practitioner literature is covered with commendable breadth; the formal-literature anchors (Dublin Core, PROV-O, records management) are genuinely useful differentiators from the practitioner canon. The two critical gaps are: (1) the document examines PKM almost exclusively through an *individualistic* frame without engaging the social/organisational knowledge-transfer literature that directly contests that frame — particularly relevant for a consulting context where knowledge must flow across people; and (2) large-firm consulting knowledge management practice (McKinsey, Bain, Deloitte) is entirely absent as a reference class, despite the fact that these firms have evolved sophisticated confidentiality-compartmentation and engagement-closeout practices over decades that directly answer the "exclusion criteria" question the PKM literature fails to answer. Together these two gaps leave the document's core prescriptive argument — that formal records management must be grafted onto PKM — without the most practically-grounded evidence base that would support it.

---

## Missing Perspectives

### 1. Large-firm consulting knowledge management as a reference class (CRITICAL)

- **What's missing:** The document argues that PKM lacks the operational discipline a consulting practice needs — particularly on confidentiality exclusion and engagement-closeout rituals. The obvious reference class is how large consulting firms (McKinsey, Bain, BCG, Deloitte, Accenture) actually handle this problem, and it is entirely absent. McKinsey's firm-wide sanitization requirement before any case material enters the knowledge repository, Bain's end-of-engagement knowledge-broker interview model, and the broader "personalisation vs. codification" knowledge strategy distinction (popularised in Hansen, Nohria & Tierney 1999 in *Harvard Business Review*) are the most-cited practitioner anchors in the formal knowledge-management literature for exactly the exclusion-and-retention questions this lens addresses.
- **Why it matters:** The document's prescriptive conclusion — graft records-management retention scheduling onto Karpathy-shaped PKM — is essentially reinventing a wheel that large-firm KM has been turning for 30 years. Engaging this material would either (a) strengthen the prescription with empirical precedent, or (b) identify why the large-firm approach fails for solo practitioners, sharpening the argument. Currently the conclusion floats without the most directly relevant comparator.
- **Suggested sources:**
  - [Document360 — Knowledge Management in large consulting firms](https://document360.com/blog/knowledge-management-in-large-consulting-firms/): McKinsey's sanitization enforcement and expert-directory model
  - [Bain, "Helping Knowledge Management Be All It Can Be"](https://www.bain.com/insights/helping-knowledge-management-be-all-it-can-be/): Bain's end-of-engagement knowledge-broker model
  - Hansen, Nohria & Tierney, "What's Your Strategy for Managing Knowledge?" *Harvard Business Review*, March–April 1999 — the canonical codification-vs-personalisation framework

### 2. GDPR / data-minimization obligations as a first-class exclusion criterion

- **What's missing:** Guiding Question 5 (exclusion criteria) lists "professional liability" and "PII subject to GDPR / data-protection-law constraints" as sub-bullets, but does not develop the GDPR data-minimization principle as an affirmative *corpus design constraint*. Under GDPR Article 5(1)(c), personal data should be "adequate, relevant and limited to what is necessary" — which translates directly to a corpus rule: client personal data must not be retained in a personal wiki after it is no longer necessary for the original purpose. For a solo consultant operating under GDPR (i.e., any consultant with EU clients), this is not an edge case; it is a binding design requirement that the document's exclusion-criteria synthesis undersells.
- **Why it matters:** The document correctly flags confidentiality as the biggest PKM gap but treats it primarily through the lens of NDA / contractual breach, not through the regulatory lens. A solo consultant with an EU client base has affirmative GDPR deletion obligations that override any corpus-retention preference — and these are not the same as the UW records-retention schedules cited, which are US-institutional instruments.
- **Suggested sources:**
  - [GDPR Advisor, "GDPR Compliance for Freelancers and Independent Contractors"](https://www.gdpr-advisor.com/gdpr-compliance-for-freelancers-and-independent-contractors/): data minimisation, deletion obligations
  - [A Guide to GDPR for Professional Consultants](https://blog.constructaquote.com/gdpr-guide-professional-consultants/): consultant-specific GDPR obligations

### 3. The social / organisational dimension of knowledge management

- **What's missing:** The PKM literature (Forte, Matuschak, Milo, Appleton, Lee, Karpathy) is almost entirely individualistic — one person, one corpus. The organisational knowledge management literature (Nonaka, Takeuchi, Davenport, the SECI model of tacit-to-explicit conversion) argues that the most valuable practitioner knowledge is tacit and social, and that it cannot be adequately captured in a personal corpus — not because of a technology failure but because of the nature of tacit knowledge itself. The document acknowledges the empirical-evidence gap but does not engage the theoretical reason *why* that gap exists.
- **Why it matters:** A senior engineer arguing that the value in their corpus is primarily in explicit, capturable artefacts is implicitly claiming something that the KM literature contests. Engaging the tacit-knowledge critique would sharpen the document's conclusions: if much of the consultant's expertise is tacit (relational, contextual, embodied in practice), then the corpus discipline question is structurally bounded — there is a ceiling on how much corpus curation can do, and the ceiling is partly set by the nature of the knowledge.
- **Suggested sources:**
  - Nonaka, "A Dynamic Theory of Organizational Knowledge Creation," *Organization Science*, 1994 (primary; behind paywall — JSTOR accessible via institutional access)
  - [Wikipedia, Personal Knowledge Management — academic critique section](https://en.wikipedia.org/wiki/Personal_knowledge_management): Jones (2010) posit that PKM is a subset of PIM and cannot directly manage knowledge, only information
  - [ResearchGate — PKM as foundation of organizational KM](https://www.researchgate.net/publication/275824027_Personal_knowledge_management_The_foundation_of_organizational_knowledge_management)

---

## Unaddressed Counterarguments

### 4. The "capture maximalism creates liability, not just noise" critique

- **The document says:** Forte's capture-maximalist approach is critiqued primarily for signal-to-noise and maintenance-burden reasons.
- **The counter-evidence says:** For a consulting corpus, capture maximalism creates a distinct *legal* risk that the document does not name: the more you capture, the more you hold that can be subpoenaed, subjected to discovery, or accessed in a data breach. The legal concept of "data minimisation as risk management" argues that retaining less is a defensible strategy not just for productivity but for liability. This reframes the exclusion-criteria question entirely: the primary reason to exclude may not be signal-to-noise but regulatory and litigation posture.
- **Sources:** The Recording Law lens document at `recorders-posture/recording-law/2026-05-22-consent-law-and-litigation-posture.md` covers this from a different angle; the corpus-curation document cross-references it but does not pull the argument forward. GDPR Article 5(1)(e) ("storage limitation") and US discovery law (Federal Rules of Civil Procedure Rule 26) are the relevant instruments.
- **Recommendation:** Acknowledge in the exclusion-criteria section that retention risk is a positive reason to prefer Lee's no-capture approach for some content categories, not just a maintenance concern.

### 5. The "evergreen notes" approach is not just a counter to Forte — it is a distinct epistemology

- **The document says:** Matuschak is presented primarily as a "capture-minimal" counterpoint to Forte.
- **The counter-evidence says:** Matuschak's critique is more radical than "capture less." His argument is that the corpus frame is wrong — that knowledge is not a thing to be stored but a process to be practised, and that the right model is not a corpus at all but a *practice of writing*. This is structurally different from records-management retention scheduling, and the document does not engage with whether Matuschak's epistemological objection undercuts the entire frame the document is operating within.
- **Recommendation:** The Counter-Evidence section already gestures at this (Counter-Evidence #1) but treats it as one item in a list. Given the audience — a senior engineer considering whether to invest in corpus discipline — this is the most important challenge to engage directly. Either Matuschak's critique is wrong (and the document should say why), or it sets a ceiling on the relevance of everything else in the document.

### 6. The ACM 2025 "PKM to Personal AI Companion" transition is not engaged

- **The document says (implicitly):** The Karpathy LLM Wiki is positioned as a relatively stable target architecture for corpus augmentation.
- **The counter-evidence says:** A January 2025 ACM paper ("From Personal Knowledge Management to the Second Brain to the Personal AI Companion," Aal & Rüller, GROUP Companion '25) argues that the field is moving past PKM and second-brain frameworks toward *active AI companion* models that don't require explicit corpus curation at all — the AI integrates multiple data streams (calendar, email, browser, voice) into a dynamic knowledge base. If this trajectory is correct, the corpus-curation discipline the document develops is transitional technology on the way to a different paradigm.
- **Sources:** [ACM DL — Aal & Rüller 2025](https://dl.acm.org/doi/10.1145/3688828.3699647)
- **Recommendation:** Acknowledge as a temporal/transitional gap — the discipline being documented may have a shorter shelf life than the document implies. This can be a one-paragraph note in Counter-Evidence rather than a structural revision.

---

## Logical & Reasoning Gaps

### 7. The Dublin Core / PROV-O prescription assumes tool adoption that doesn't exist

- **Gap:** The document recommends applying Dublin Core / PROV-O metadata fields to a consultant's corpus as the operational solution to the provenance problem. However, the document also acknowledges that "PKM tools generally do not adopt this discipline." The gap is not addressed: if no major PKM tool (Obsidian, Notion, Logseq, Roam) implements DC/PROV-O natively, the prescription requires either custom tooling or manual frontmatter — a non-trivial implementation overhead that the document does not quantify or acknowledge honestly.
- **Location:** Guiding Question 2, "What is operationally useful vs. overhead — the honest answer"
- **Suggestion:** Add a sentence acknowledging that adopting DC/PROV-O in Markdown-based PKM tools requires a manual YAML frontmatter convention, and that this convention needs to be self-maintained — which is itself a maintenance burden that falls within the signal-to-noise exclusion criterion in GQ5.

### 8. The synthesis conflates the solo practitioner with the team use case without flagging the conflation

- **Gap:** The document moves between Karpathy's solo-researcher corpus (his actual use case), a hypothetical consulting solo practitioner, and Karpathy's named "Business/team" variant without consistently flagging which use case is being addressed. The confidentiality compartmentation problem looks completely different in a solo-practitioner corpus (one person, one corpus, full read access always appropriate) vs. a team corpus (role-based access required). The Atlan RBAC critique only applies to the team case.
- **Location:** Throughout GQ2 and GQ5; especially the Atlan citation
- **Suggestion:** Add a one-line scope statement at the start of GQ5 clarifying that the document's exclusion criteria are being developed for the solo-practitioner case, and that the team-corpus case (where the Atlan RBAC critique is load-bearing) is a distinct problem addressed separately.

### 9. Ahrens / Luhmann coverage relies entirely on secondary sources

- **Gap:** The document flags that "direct verification of Ahrens' text not performed for this document" and relies on the Ernest Chiang secondary blog for the Ahrens contribution narrative. This is inconsistent with the document's source discipline elsewhere (Matuschak, Forte, Karpathy, Dublin Core, PROV-O are all verified from primary sources). Ahrens' book is in wide circulation; primary access is not technically difficult. The gap matters because the document's claim about the Zettelkasten → PKM inheritance chain rests partly on characterisations of Ahrens that have not been verified.
- **Location:** GQ1, "Sönke Ahrens / Luhmann — the structural ancestor" section
- **Suggestion:** Either obtain and verify the Ahrens primary text for the specific claims made (three note types, the Luhmann productivity claim) or downgrade the Ahrens coverage to clearly secondary-source-only framing throughout.

---

## Temporal Gaps

### 10. IBM Research Brazil empirical study on PKM (arXiv 2025) is not cited

- **Development:** An empirical case study, "How People Manage Knowledge in their 'Second Brains' — A Case Study with Industry Researchers Using Obsidian" (arXiv 2509.20187, 2025), provides actual observed data on how industry researchers build and explore personal knowledge bases using Obsidian. It finds that participants' knowledge *retrieval* strategies influence how they build and maintain their content — a direct empirical finding relevant to GQ1 (what goes in) and GQ4 (ingestion patterns). This is the closest thing to empirical evidence on actual PKM practice from industry professionals currently available in the public literature.
- **Date:** Published 2025
- **Impact:** The document's Counter-Evidence #7 explicitly states that "empirical studies of how consultants actually use their personal corpora during live engagements were not located." The IBM Research study is not about consultants, but it is the only available empirical study of how *industry professionals* (researchers at a major corporation) actually build and query second-brain corpora, and it contradicts the pure-prescriptive framing of the PKM literature. Its absence means the claim that "no empirical work exists" is not quite accurate.
- **Source:** [arXiv 2509.20187](https://arxiv.org/pdf/2509.20187)

---

## Scope Coverage

**Lens guiding questions addressed:**

- **GQ1 — What goes into a consultant's personal corpus?** — Well covered. Six distinct practitioner positions surveyed; a clean synthesis taxonomy produced. The only gap (logged above) is the absence of the large-firm consulting reference class.
- **GQ2 — Provenance metadata, recency signals, trust grading?** — Well covered. The Dublin Core / PROV-O anchors are a genuine contribution. Implementation overhead gap noted above (Gap #7).
- **GQ3 — Decay in a personal corpus?** — Well covered. Zittrain and Pew data are the right empirical anchors. The "this used to be true" problem is clearly articulated. The empirical-study gap on PKM-specific decay is honestly flagged.
- **GQ4 — Practical patterns for ingesting new project work?** — Well covered. The four-pattern matrix (manual/automated × ongoing/end-of-engagement × structured/raw) is a useful analytical frame. The end-of-engagement gap in the PKM literature is correctly named.
- **GQ5 — What gets excluded?** — Partially covered. Confidentiality, fidelity, signal-to-noise, and professional liability are identified. GDPR data-minimization as an affirmative design constraint is underserved (Gap #2). The solo-practitioner vs. team-corpus conflation is a logical gap (Gap #8).

**Sub-topics within scope but not covered:**

- **Corpus search discipline** — The document covers what goes in and what gets excluded but does not address how the corpus is queried. For a consulting corpus, search strategy (what queries are run, at what point in an engagement, against which content categories) is part of the curation discipline — if the content that gets searched is different from the content that gets stored, the exclusion criteria should be informed by that asymmetry.
- **Version control and edit history** — The document discusses the "this used to be true" problem but does not address version control as a solution. A corpus entry that is updated destroys the old claim unless version history is preserved. Git-based tools (which Karpathy's gist implicitly assumes) handle this natively; most PKM tools do not. This is a concrete, solvable gap in the operationalisation of the "was true" problem.

---

## Cross-Lens and Cross-Domain Connections

- **Connection to The Recorder's Posture / Recording Law:** The exclusion-criteria discussion (GQ5) correctly cross-references the litigation-posture overlap with the Recording Law lens. The connection is made but not developed. Specifically, the "legal hold" category in records management (records that cannot be destroyed once litigation is anticipated) should appear in the exclusion-criteria synthesis because it directly constrains a solo consultant's destruction-at-end-of-retention option.

- **Connection to The Recorder's Posture / Two-Phase Bridge:** The ingestion-patterns discussion (GQ4) maps cleanly onto the two-phase capture model (capture → processing), and the document briefly notes this analogy. It does not, however, note that the two-phase model implies a *decay point at capture time* — material captured in Phase 1 that never makes it through Phase 2 distillation becomes corpus noise, not corpus signal. This is a concrete corpus-quality mechanism that the PKM literature mostly ignores.

- **Connection to The Knowledge Front / LLM Wiki Thesis:** The document correctly defers Karpathy's framing to the LLM Wiki Thesis document and cites specific gist passages without re-litigating the thesis. The cross-lens division of labour is clean and appropriate.

- **Connection to The Knowledge Front / Real-Time Retrieval:** The corpus-curation document does not explicitly connect its provenance-metadata recommendations to the retrieval layer. If the retrieval layer uses BM25 + semantic search (as the Real-Time Retrieval lens establishes), then source-URI and creation-date metadata fields are directly queryable — meaning the Dublin Core fields recommended in GQ2 are not just provenance records but retrieval signals. This connection, which would strengthen the case for the overhead-vs-useful distinction in GQ2, is not made.

---

## Prioritized Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Large-firm consulting KM (McKinsey, Bain) absent as reference class | Missing perspective | Add a paragraph in GQ5 (exclusion criteria) surveying how large consulting firms handle the confidentiality-and-engagement-closeout problem; cite Hansen/Nohria/Tierney 1999 HBR and the McKinsey sanitization / Bain knowledge-broker models as the practitioner precedents the PKM literature ignores |
| 2 | GDPR data-minimization as affirmative corpus design constraint | Missing perspective | Upgrade the GDPR mention in GQ5 from a parenthetical sub-bullet to a first-class exclusion category with specific obligations (Article 5(1)(c) adequacy/minimization; Article 5(1)(e) storage limitation; deletion on request) for solo consultants with EU clients |
| 3 | Matuschak's epistemological objection not fully engaged | Counterargument | In Counter-Evidence #1, add a paragraph explicitly addressing whether the "knowledge-as-practice-not-corpus" objection sets a ceiling on the relevance of the entire document's frame — and either refute it or acknowledge the ceiling |
| 4 | Dublin Core / PROV-O adoption requires manual tooling overhead | Logical gap | In GQ2, add one honest paragraph acknowledging that no major PKM tool implements DC/PROV-O natively, the prescription requires manual YAML frontmatter, and this is itself a maintenance burden that the practitioner must weigh against the provenance benefit |
| 5 | IBM Research Brazil Obsidian empirical study (2025) is the closest available empirical evidence | Temporal gap | Add citation in Counter-Evidence #7 — does not disprove the "no empirical work exists" claim but qualifies it; note the study's industry-researcher sample as the closest available proxy for the consultant-practitioner case |
