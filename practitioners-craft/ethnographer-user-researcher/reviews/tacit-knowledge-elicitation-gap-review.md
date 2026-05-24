# Gap Review: The Practitioner's Craft: The Ethnographer & User Researcher: Contextual Inquiry, Laddering, JTBD, and the Tacit-Knowledge Elicitation Traditions

**Reviewed:** 2026-05-22
**Original document:** `practitioners-craft/ethnographer-user-researcher/2026-05-22-tacit-knowledge-elicitation.md`
**Gaps identified:** 9
**Critical gaps:** 2

---

## Summary

The document is substantively comprehensive for its scope — all five lens guiding questions are addressed, the key internal critiques of each tradition are present, and the JTBD provenance dispute is handled with more rigour than most treatments. Two critical gaps stand out: (1) the 2017 second edition of *Contextual Design* (*Design for Life*) by Holtzblatt and Beyer is entirely absent, which matters because it modernises the method for mobile and digital-age contexts and represents the practitioner-current version of the framework; and (2) the document never bridges from elicitation-in-the-field to elicitation-in-a-meeting-room at the technique level — it names the gap in the Implications section but does not populate it with the available literature on rapid/adapted methods. Secondary gaps include missing coverage of worker-subject perspectives and consent, the absence of JTBD's known failure on emotional and identity-based needs, and the remote/distributed-work challenge for contextual inquiry.

---

## Missing Perspectives

### The Subject's Perspective: Informed Consent and Power Dynamics in Organisational Fieldwork

- **What's missing:** The document discusses corporate ethnography primarily from the researcher's and sponsor's vantage point. Workers who are observed (not the sponsor, not the researcher) have no voice. The literature on informed consent in organisational ethnography identifies a specific structural problem: gatekeeper consent (management approves the study) does not equal participant consent (the worker being watched), and workers in hierarchical settings cannot meaningfully refuse observation without career risk.
- **Why it matters:** For the senior-developer audience doing consulting work embedded in a client's organisation, this is a live ethical exposure — watching a team work in order to understand process is not ethically neutral, and the document's current framing treats it as methodologically complex but not ethically so. This is a gap relative to the Suchman "Anthropology as Brand" thread the document already cites — Suchman's critique is partly *ethical* (whose interests does the research serve?) not merely epistemic.
- **Suggested sources:**
  - [Informed Consent as Process: Problematizing Informed Consent in Organizational Ethnographies, *Qualitative Sociology*, 2011](https://link.springer.com/article/10.1007/s11133-011-9212-2) — peer-reviewed; documents the gatekeeper-vs-participant consent split in organisational fieldwork
  - [Can Workers Meaningfully Consent to Workplace Wellbeing Technologies?, arxiv 2023](https://arxiv.org/pdf/2303.07242) — extends the consent problem into sensor-based observation, directly relevant to any modern contextual inquiry

### The B2B Multi-Stakeholder Problem

- **What's missing:** The entire document treats the "customer" or "user" as a single person. In the B2B consulting context that the document's audience inhabits, the "job to be done" or the "tacit knowledge to elicit" is distributed across multiple stakeholders with different jobs, different influence over the decision, and different tacit knowledge bases. Ulwick's ODI taxonomy explicitly distinguishes Job Executor, Product Lifecycle Support Team, and Buyer as separate subjects of elicitation. The Klement/Moesta interview technique as documented in Chin (Commoncog) also assumes a single customer recounting a single purchase. Neither approach is interrogated for how it scales to multi-stakeholder organisational intake.
- **Why it matters:** The Implications section gestures at this ("ask the client to walk through a specific recent incident") but the gap between "one customer, one decision" and "one client org, six stakeholders, diffuse decision" is the senior developer's actual predicament and is left for the reader to bridge unaided.
- **Suggested sources:**
  - [Jobs to Be Done in B2B — Hyperact](https://www.hyperact.co.uk/blog/jobs-to-be-done-b2b) — practitioner-level treatment of multi-stakeholder JTBD; useful as a source-classification "industry" source with appropriate caveats
  - [Gartner B2B buyer jobs taxonomy (six jobs: Problem Identification through Consensus Creation)](https://www.membrain.com/blog/a-brief-history-of-jobs-to-be-done-and-how-to-use-it-in-b2b-sales) — the B2B-specific framing that parallels Ulwick's ODI for organisational decisions

---

## Unaddressed Counterarguments

### JTBD's Documented Failure on Emotional, Identity-Based, and Aspirational Needs

- **The document says:** JTBD, particularly the Klement/Moesta interview, surfaces purchase logic by reconstructing the timeline and using the push/pull/anxiety/habit force framework. It is described as one of the most directly useful sub-traditions for consultant intake conversations.
- **The counter-evidence says:** A documented limitation of the JTBD framework across multiple practitioners and researchers is that it handles functional jobs well but handles emotional and identity-based needs poorly. The "emotional job" category in Christensen's framing became, as critics note, "a vague, catch-all category, covering everything from momentary feelings to long-term identity and social perception, which made emotional jobs hard to define, prioritize, or act on." For a senior developer doing consulting intake — where the client's decision to hire them is often partly about how it makes the client feel, not just what functional job the consultant performs — this is a real blind spot.
- **Sources:**
  - [Exploring the Limitations of the Jobs to be Done Framework, *Medium*, Shah Mohammed](https://shahmm.medium.com/exploring-the-limitations-of-the-jobs-to-be-done-framework-ebd387fd12e0) — opinion, but cites the core structural problem accurately
  - [Functional, Emotional & Social Jobs, JTBD Made Simple, Sivo Insights](https://mrx.sivoinsights.com/blog/understanding-the-types-of-jobs-consumers-hire-products-for) — practitioner treatment that documents how the emotional/social jobs taxonomy was introduced without empirical support
- **Recommendation:** Acknowledge in the JTBD section that the technique was designed for and validated against functional purchase decisions and may systematically under-recover the emotional and identity-based dimensions of a client's "hiring" decision. This is load-bearing for the Implications section's recommendation to use JTBD in consulting intake.

### Remote Contextual Inquiry as a Structurally Compromised Variant

- **The document says:** Contextual inquiry's mechanism is "structurally weaker" for knowledge work than for visible physical tasks (Counter-Evidence section), and that the 60–90 minute session length is "operationally important."
- **The counter-evidence says:** The document does not engage the literature on *remote* contextual inquiry, which is now the practical reality for distributed consulting work. NN/g published a dedicated article on remote contextual inquiry documenting that it is not a true field study ("semicontextual inquiry"), misses physical context (what's on the desk, body language, paper notes alongside digital tools), and researchers find it harder to catch workarounds, distractions, and interruptions. For the senior-developer audience whose client work is often remote, the method as described (60–90 minutes in-person in the user's work environment) may not be the accessible version.
- **Sources:**
  - [Remote Contextual Inquiry: Lessons Learned, NN/g](https://www.nngroup.com/articles/remote-contextual-inquiry/) — industry research; directly addresses the structural limitations of remote adaptations
  - [Exploring the Future of Remote User Research, arXiv 2022](https://arxiv.org/pdf/2208.03349) — peer-reviewed; broader treatment of remote research validity
- **Recommendation:** Add a brief note in Guiding Question 1 or the Implications section flagging that remote contextual inquiry loses key affordances of the in-person version, with a pointer to the NN/g article. This closes a gap between the method as described and the method as accessible to the target audience.

---

## Logical & Reasoning Gaps

### Gap: The Implications section bridges from field-research techniques to meeting-room practice, but the bridge is populated with assertions rather than documented adaptations

- **Gap:** The Implications section translates the four traditions into the senior developer's meeting-room situation: "walk through a specific recent incident rather than asking about preferences in the abstract; reconstruct a buying-decision timeline rather than ask which features they want; pay attention to the artifacts they bring to the meeting." These are good practical moves, but they are presented as inferences from the reviewed literature, not as documented techniques. The Soft Systems Methodology literature, the Commoncog tacit-expertise-extraction article (which applies some of these moves directly to the software engineering context), and the cognitive-task-analysis tradition all document exactly these adaptations with practitioner evidence. The implication is presented as the document's synthesis, but it is available as documented practice.
- **Location:** Implications section, paragraph 1 and 2
- **Suggestion:** Cite Commoncog's "Tacit Expertise Extraction, Software Engineering Edition" ([https://commoncog.com/tacit-expertise-extraction-software-engineer/](https://commoncog.com/tacit-expertise-extraction-software-engineer/)) and/or the Springer article on Soft Systems Methodology for tacit knowledge elicitation ([https://link.springer.com/article/10.1007/s11213-018-9472-9](https://link.springer.com/article/10.1007/s11213-018-9472-9)) to ground the practical bridge with sources rather than presenting the recommendations as the document's own inferences.

### Gap: The document describes three "convergent design principles" as emergent from the literature, but does not note that none of the four traditions independently validated all three principles against each other

- **Gap:** In Guiding Question 5, the document synthesises three design principles ("Observe behaviour rather than ask about it," "Make the conversational stimulus concrete, not abstract," "Spend enough time to neutralise the observer effect") and presents them as convergent across traditions. This is a valid synthesis move, but the presentation implies the convergence is evidence for the principles' correctness. A reader could reasonably ask: what if four independently-developed traditions share the same assumption and are all wrong about it in the same direction? The self-report-distrust premise is shared but not independently verified across traditions.
- **Location:** Guiding Question 5, "Three convergent design principles emerge" section
- **Suggestion:** Add a brief acknowledgment that convergent conclusions from related traditions are not the same as independent replication — all four traditions emerged from the same intellectual milieu (post-Polanyi, post-cognitive-science, post-1980s human-factors research) and may share a common blind spot about when self-report is more reliable than reconstruction. This is not a reason to reject the principles, but the current framing overstates the evidentiary weight of convergence.

---

## Temporal Gaps

### Beyer and Holtzblatt 2017 Second Edition Absent

- **Development:** Holtzblatt and Beyer published *Contextual Design: Design for Life* (Second Edition) in 2017, a substantial revision that introduced the "Cool Concepts" (pleasure, accomplishment, connection, identity) as a redesigned ideation scaffold, new Experience Models, and a specific overhaul of the method to account for smartphone-era, always-on, always-carried technology. The IxDF chapter cited in the document is the 2nd edition's content. The ACM Digital Library and Elsevier Shop entries confirm the 2017 publication.
- **Date:** 2017
- **Impact:** The document describes the Contextual Design method by citing the 1998 monograph as the canonical source (with the four principles), and notes the 2004 *Rapid Contextual Design* companion. The 2017 second edition is entirely absent. For a senior-developer audience in 2026, the 2017 update is the current practitioner version of the method, including its explicit treatment of how the method applies when the "context" is digital rather than physical. Citing only the 1998 edition gives the reader a method that is twenty-eight years old, without noting that the authors themselves substantially updated it.
- **Source:** [Contextual Design: Design for Life, 2nd ed., Elsevier/Morgan Kaufmann, 2017 — Elsevier Shop](https://shop.elsevier.com/books/contextual-design/holtzblatt/978-0-12-800894-2); [Amazon listing](https://www.amazon.com/Contextual-Design-Life-Interactive-Technologies/dp/0128008946)
- **Recommendation:** Add the 2017 second edition to the source list and note in Guiding Question 1 that the four-principle method has been updated; the 2017 version is the current practitioner reference. Flag any claims specifically drawn from the 1998 edition as such.

### Klement's *When Coffee and Kale Compete* Available as Free PDF

- **Development:** The document flags the Klement book as not full-text accessible (the author site listing is the citation). In practice, Alan Klement released the book as a free PDF from the start; multiple authoritative-looking archives host it, and bookey.app hosts a direct PDF. This is not a temporal development but a verification-path gap: the book was likely text-accessible via its free PDF edition at the time of research.
- **Date:** 2016 (published), free PDF hosted continuously
- **Impact:** The document cites Commoncog's practitioner write-up and the QRCA review as primary sources for the Klement/Moesta interview method, rather than Klement's own text. If the book's free PDF is accessible, the Commoncog summary should be supplemented or replaced with direct citations to Klement's text.
- **Source:** [When Coffee & Kale Compete — free PDF via crossways.com.au](https://crossways.com.au/wp-content/uploads/2020/07/When-Coffee-Kale-Compete_Alan-Klement.pdf)
- **Recommendation:** Verify whether the Klement PDF is the author-released version (not an unauthorised scan); if so, reclassify from "primary (not full-text accessed)" to "primary (text accessed)" and replace Commoncog citations where direct Klement text can be cited.

---

## Scope Coverage

**Lens guiding questions addressed:**

| Guiding Question | Coverage |
|---|---|
| 1. What is contextual inquiry (Beyer & Holtzblatt), and how does it differ from interview-as-conversation? | Well covered — four principles, master-apprentice framing, BABOK comparison, session duration |
| 2. What is laddering, and what does the literature say about its effectiveness? | Well covered — source, A-C-V framework, soft/hard distinction, critique literature, UXmatters practitioner evidence |
| 3. What does JTBD interviewing look like? | Well covered — all three provenances, the provenance dispute, Klement/Moesta interview method, ODI vs. story-based approaches |
| 4. How do ethnographers handle participant observation in commercial settings? | Partially covered — Suchman, Orr, Bell, EPIC lineage well documented; what is compromised is identified; but the worker-subject perspective and consent dimension is absent (see Gaps above) |
| 5. What does this literature say about getting at tacit knowledge? | Well covered — all four techniques mapped to the tacit-knowledge problem; three convergent principles synthesised; hardest cases acknowledged |

**Sub-topics within scope but not covered:**

- **Diary studies and experience sampling methods** — The document mentions "diary studies and remote ethnography that scale" in Guiding Question 4 as new practices that emerged, but provides no sources and no methodological description. Diary studies are a distinct elicitation modality with their own literature (ecological momentary assessment, day reconstruction method) and are relevant to the document's tacit-knowledge thesis: capturing micro-moments across time as they happen avoids retrospective reconstruction bias. A brief treatment with citations would close this gap.
- **Cognitive task analysis (CTA) and critical decision method** — The document identifies "non-performable, non-narratable" knowledge as the hardest case and recommends triangulation and artifact analysis, but does not mention CTA or the critical decision method (Klein, 1989), which were designed specifically for this case — eliciting expert decision logic that cannot be directly observed. CTA is directly cited in the tacit-knowledge-in-software-engineering literature and is a natural complement to the document's existing four traditions.

---

## Cross-Lens and Cross-Domain Connections

- **Connection to Business Analyst lens:** The document explicitly cross-references the BA document for the Polanyi premise and the BABOK §10.31 observation limitation, which is appropriate. One additional connection worth noting: the Volere "apprenticing" technique (cited in the BA document) maps directly onto the master-apprentice principle in Beyer and Holtzblatt's *Partnership* principle — the document acknowledges this but does not quote the Volere framing, which would show the convergence more cleanly.

- **Connection to Tradecraft lens (Domain 1):** The HUMINT elicitation tradition distinguishes between "elicitation" (drawing out information without the subject knowing they are being interviewed) and "direct questioning." The JTBD buying-timeline reconstruction is structurally closer to indirect elicitation than to direct interview — the subject is asked to tell a story and the analyst extracts the motivational structure from the narrative, rather than asking "what do you value?" This parallel is not drawn and could strengthen the cross-domain thread.

- **Connection to The Recorder's Posture (Domain 3):** Orr's finding that tacit professional knowledge travels through *war stories* technicians tell each other has a direct connection to the two-phase capture model in Domain 3: the war story is the first-phase capture medium. The structured representation that makes the knowledge reusable is the second phase. This connection is not drawn and is worth noting in synthesis.

- **Connection to The Knowledge Front (Domain 4):** The document's focus on surfacing tacit knowledge for real-time conversation has an obvious connection to Domain 4's corpus-curation thesis — once elicited, tacit knowledge needs to be encoded into a form that makes it available for real-time retrieval. The document stops at elicitation and does not point toward the next stage. This is appropriate scope discipline, but the synthesis should make the connection explicit.

---

## Prioritised Recommendations

| Priority | Gap | Type | Action |
|----------|-----|------|--------|
| 1 | Beyer & Holtzblatt 2017 second edition absent — document cites only 1998 as if it is the current practitioner reference | Temporal | Add the 2017 *Design for Life* edition to sources; note in GQ1 that the method has been substantially updated and the 2017 edition is the current reference |
| 2 | JTBD failure on emotional/identity-based needs not addressed — the Implications section recommends JTBD for consulting intake without noting this limitation | Unaddressed counterargument | Add a clause in the JTBD section or Implications noting the framework's documented weakness on emotional/identity jobs, with citation to the critique literature |
| 3 | Implications section bridge to meeting-room practice presented as inference, not cited practice | Logical/reasoning | Cite Commoncog's "Tacit Expertise Extraction, Software Engineering Edition" and/or the SSM paper to ground the practical adaptations as documented techniques, not just the author's synthesis |
| 4 | Remote contextual inquiry not addressed — the method as described requires in-person field access, which the target audience may not have | Unaddressed counterargument | Add a note in GQ1 or Implications citing the NN/g remote contextual inquiry article and its documented limitations |
| 5 | Worker-subject consent and power dynamics absent from the corporate ethnography section | Missing perspective | Add a paragraph to GQ4 or Counter-Evidence noting that gatekeeper consent does not equal participant consent, and cite the Qualitative Sociology informed-consent paper |
| 6 | Klement book accessible as free PDF — reclassify from "not accessed" | Temporal / verification path | Verify the free PDF's provenance; if author-released, reclassify and add direct Klement citations where available |
| 7 | B2B multi-stakeholder problem absent — all four methods are described for a single-subject interview | Missing perspective | Note in Implications that JTBD, contextual inquiry, and laddering were each developed for single-user contexts; point to the B2B adaptation literature for multi-stakeholder consulting situations |
| 8 | Convergence of three design principles presented as stronger evidence than it is | Logical/reasoning | Add a brief caveat that four traditions from the same intellectual lineage converging on the same principle is not independent replication |
| 9 | Diary studies and cognitive task analysis (CTA) absent from scope | Scope | Note diary studies as a distinct modality (brief); consider adding a paragraph on CTA/critical decision method as the canonical technique for non-performable, non-narratable expert knowledge |
