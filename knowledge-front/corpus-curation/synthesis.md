# The Knowledge Front: Corpus Curation: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1 (2026-05-22-corpus-curation-discipline.md) — Phase 3.5-corrected
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed; corrections applied; two critical gaps formally acknowledged and not resolved

---

## Key Findings

### GQ1 — What goes into a consultant's personal corpus?

The practitioner literature converges on six categories that map cleanly onto a consultant's working life:

1. *Engagement artefacts* — client transcripts, design docs, code, deliverables, deck masters, RFP responses (Karpathy's "raw" tier, in consulting terms)
2. *Working notes* — meeting notes, decisions, observations, hypotheses (Matuschak's writing inbox)
3. *Reference material* — papers, books, vendor docs, talks (Forte's "Resources"; the bulk of Karpathy's raw)
4. *Author's own output* — blog posts, talks, proposals, prior published positions (Lee's Monocle case; Appleton's garden)
5. *Communications archive* — Slack, email, message logs (Lee's Monocle; Karpathy's stated team-case future direction)
6. *Structural overlay* — Maps of Content (Milo), evergreen notes (Matuschak), wiki pages (Karpathy) — the human-or-LLM-authored layer that makes categories 1–5 navigable

The positions across practitioners diverge on a capture philosophy axis: Forte (capture-maximalist: capture everything, distill later) vs. Matuschak (capture-minimal: the bottleneck is thinking, not capture) vs. Lee (no-capture: index what already exists). Karpathy's LLM Wiki occupies the maximalist position on ingestion but relocates the maintenance labour from human to agent.

**Critical qualification (gap review finding #1, unresolved):** The above is drawn entirely from the PKM-practitioner literature. Large-firm consulting KM practice — McKinsey's sanitisation requirement before any case material enters the knowledge repository, Bain's end-of-engagement knowledge-broker interview model, the Hansen/Nohria/Tierney (1999 HBR) codification-vs-personalisation framework — is the most directly relevant practitioner reference class for what goes in and what gets excluded, and it is entirely absent from the research document. The synthesis cannot supply what the research did not cover. A future research pass on large-firm consulting KM would either confirm the records-management-as-solution prescription or reveal why it has not been adopted by firms with decades of incentive to get this right.

**No empirical basis for priority:** No study was located measuring which content categories are actually queried during live engagements vs. what is stored. The lists above are normative practitioner prescriptions, not measured usage data.

**Source:** `2026-05-22-corpus-curation-discipline.md`, GQ1.

---

### GQ2 — Provenance metadata, recency signals, trust grading: what is operationally useful vs. overhead?

The PKM literature treats provenance as an afterthought; the formal literature has been solving this problem since 1995.

**The PKM gap:** Forte's PARA system has no provenance dimension — files are sorted by actionability, not by source, date, or trust. Matuschak's evergreen notes include source citations as intellectual honesty but have no formal provenance schema. Karpathy's gist mentions optional YAML frontmatter and sha256 body hashing for source-drift detection, but does not specify trust grading.

**The formal literature anchor:** Dublin Core's `dc:provenance` term (URI `http://purl.org/dc/terms/provenance`) and the W3C PROV Ontology family provide the existing vocabulary. PROV's three core classes — Entity (the thing), Activity (the process that acted on it), Agent (who is responsible) — map directly onto a consultant's needs: "this slide deck (Entity) was authored (Activity) by partner X (Agent) for client Y on date Z, derived from source S." These standards are mature, W3C-published, and largely ignored by PKM tooling.

**Defensible operational metadata set** (smallest Dublin-Core / PROV-O subset with demonstrated retrieval value):
- `dc:source` — source URI / file origin; needed to chase the primary when the wiki claims something
- `dc:created` — creation date; needed for recency / staleness reasoning
- `dc:modified` — last-modified date; needed for "this used to be true"
- `prov:wasAttributedTo` — author / agent; needed for trust grading (vendor vs. academic vs. client vs. consultant)
- *Engagement scope tag* — no Dublin Core analogue; must be project-defined; critical for confidentiality compartmentation
- *Confidence tag* — Source Code's own `[verified]` / `[reported]` / `[contested]` / `[unverified]` system; the PKM literature does not standardise this

**Gap acknowledged but unresolved (gap review finding #7):** No major PKM tool (Obsidian, Notion, Logseq, Roam) implements Dublin Core or PROV-O natively. Applying this metadata requires a manually-maintained YAML frontmatter convention — which is itself a maintenance burden that falls within the signal-to-noise exclusion criterion in GQ5. The prescription is correct in principle; the implementation friction is real and not trivial.

**Source:** `2026-05-22-corpus-curation-discipline.md`, GQ2; W3C PROV-Overview (verified); DCMI Terms (verified).

---

### GQ3 — Decay in a personal corpus: the empirical picture and the "this used to be true" problem

The decay literature is concentrated in adjacent fields — legal citations, news media, academic literature — because PKM-specific decay studies do not appear to exist. The adjacent literature is the best available proxy, and the numbers are worse than practitioner intuition suggests.

**Empirical anchors (both verified via cross-source corroboration):**

- **Zittrain, Albert & Lessig (2014):** More than 70% of URLs in the *Harvard Law Review* and other journals (1999–2011), and 50% of URLs in Supreme Court opinions, no longer link to the originally cited information. This is the canonical link-rot study. [reported — primary URL returned 403; figures confirmed across SSRN, Harvard CLP, and secondary sources]
- **Pew Research Center (2024):** 38% of webpages that existed in 2013 are inaccessible by 2024; 8% of 2023 webpages are inaccessible just one year later; 54% of Wikipedia pages contain at least one dead reference link. [verified — Pew's own large-scale empirical study, ~1M webpages]

**Content drift (distinct from link rot):** Zittrain, Bowers & Stanton (2021) found that 13% of functional links in New York Times articles no longer lead to the original content — the URL still resolves, but the page has changed. This is the decay form most dangerous to a precomputed wiki: the wiki claims something based on a source whose URL still loads but whose content has shifted. [reported — confirmed via CJR summary and SSRN abstract; primary full text not independently retrieved]

**Long-term decay curve:** Sadatmoosavi, Khasseh & Tajedini (Aslib Journal of Information Management, January 2026, ahead-of-print): accessibility drops from 87% for citations 0–5 years old to 38% for those over 10 years old. [reported — Emerald abstract; full text paywalled]

**The "this used to be true" problem:** Karpathy's lint operation addresses this category (looking for "stale claims that newer sources have superseded") but provides no decay metric, TTL, or automated freshness check beyond a periodic human-triggered lint pass. Forte's PARA "Archive" is a graveyard for things that have stopped being actionable, but does not address content that still *looks* current but is now wrong. Appleton's garden metaphor is the practitioner literature's clearest statement that corpora rot without active maintenance, but it is normative rather than operational.

**What we do not know:** No academic or industry study was located that measures decay rates specifically in personally-curated knowledge corpora. The adjacent literature is the strongest available proxy.

**Source:** `2026-05-22-corpus-curation-discipline.md`, GQ3; Pew Research Center 2024 (verified); Zittrain et al. 2014 (reported, corroborated); Zittrain, Bowers & Stanton 2021 (reported, corroborated); Sadatmoosavi et al. 2026 (reported).

---

### GQ4 — Practical patterns for ingesting new project work

Four patterns span the literature, forming a 2×2 matrix on the manual/automated × structured/raw dimensions:

| Pattern | Source | Cadence | Labour driver |
|---------|--------|---------|---------------|
| Manual + ongoing + structured | Forte (PARA + CODE) | Continuous | Human |
| Manual + ongoing + raw → structured | Matuschak (writing inbox) | Capture continuous; distill daily | Human |
| Automated + ongoing + structured | Karpathy LLM Wiki | Continuous | Agent |
| Automated + ongoing + raw | Lee's Monocle | Continuous | Index; search-time structuring |
| Manual + end-of-engagement + structured | Traditional consulting case write-up | End-of-engagement | Human |

**The end-of-engagement gap:** The consulting-specific question — what happens at engagement close — is poorly addressed in the PKM literature. Forte's PARA Archive bucket is the closest practitioner answer. The records-management literature handles this rigorously through retention schedules that trigger explicit actions (review, destroy, transfer) at defined points in a record's lifecycle.

**Karpathy's labour relocation:** The LLM Wiki shifts maintenance labour from human to agent — the human curates sources, the LLM does cross-reference bookkeeping. This does not eliminate the curation discipline; it relocates it. The practitioner still decides what enters the raw tier.

**Two-phase structure (cross-lens connection):** Matuschak's capture-then-distill cadence anticipates the same two-phase separation Sextant's Discovery process formalises. The capture phase produces raw material; the distill phase produces corpus signal. Material captured in Phase 1 that never clears the Phase 2 distillation threshold becomes corpus noise, not signal — a decay mechanism the PKM literature mostly ignores.

**No retrieval-quality comparison:** No literature compares retrieval-quality outcomes across these patterns empirically.

**Source:** `2026-05-22-corpus-curation-discipline.md`, GQ4.

---

### GQ5 — What gets excluded from the corpus, and on what grounds

This is where the PKM literature is weakest and the formal-literature gap is widest.

**The PKM literature's posture:** Forte's CODE method is capture-everything-then-distill; exclusion is not a first-class concern. Karpathy's gist makes no statement on exclusion criteria; the pattern assumes a single curator with full read access. Matuschak publishes his entire corpus on the open web, which pre-decides the confidentiality question by treating the corpus as public-by-default.

**Defensible exclusion criteria for a consultant's corpus** (drawn from formal literature where PKM is silent):

1. **Confidentiality** — Client-confidential material under NDA, especially where retrieval during a different client's call would be a contractual breach. The PKM literature has no native handle for this; records-management compartmentation does. The Atlan critique surfaces the operational gap: markdown folders have no native role-based permissions. [vendor content — Atlan has commercial interest; the observation is correct independently]

2. **Accuracy / fidelity-at-ingest** — Content whose fidelity to its source the practitioner cannot verify, particularly LLM-summarised material that may have lost domain-specific qualifiers. Kumar's "Knowledge Chain of Custody fracture" names the failure mode: LLM-mediated ingest produces synthesis-time lossy summarisation that severs the provenance trail from raw source to query answer. [reported — practitioner blog; "Knowledge Chain of Custody fracture" is verbatim Kumar]

3. **Signal-to-noise** — Material whose retrieval cost exceeds its likely future value. Karpathy himself states the failure mode: "Humans abandon wikis because the maintenance burden grows faster than the value." The practitioner critique community articulates the same dynamic less rigorously.

4. **Professional liability** — Content whose retention creates regulatory or discovery exposure (HIPAA, attorney-client privilege, SOX, and analogues). Records-management retention schedules handle this directly. The Recorder's Posture / Recording Law lens covers the litigation-posture dimension.

5. **Content the practitioner cannot defend in client-facing use** — a category the PKM literature does not articulate but that a consulting practice must impose. Karpathy's lint checks for internal contradictions, not external defensibility.

**Critical gap acknowledged but not resolved (gap review finding #2):** GDPR Article 5(1)(c) data-minimisation and Article 5(1)(e) storage limitation are affirmative binding design requirements for any consultant with EU clients, not a parenthetical liability footnote. Solo consultants have affirmative deletion obligations that override corpus-retention preferences. The research document undersells this; the synthesis carries the flag forward.

**Capture maximalism creates liability, not just noise:** The gap review identifies a counterargument the research document does not fully develop: retaining more creates more that can be subpoenaed, subjected to discovery, or accessed in a data breach. GDPR Article 5(1)(e) and US Federal Rules of Civil Procedure Rule 26 (discovery) are the relevant instruments. Lee's no-capture approach is defensible not only as a maintenance strategy but as a litigation-posture strategy.

**Solo vs. team scope:** The Atlan RBAC critique (role-based permissions) only applies to the team corpus case; the solo-practitioner corpus has no access-control problem by definition (one person, full read access always appropriate). The research document conflates these cases without flagging the difference consistently.

**Source:** `2026-05-22-corpus-curation-discipline.md`, GQ5; Atlan vendor content (flagged); Kumar 2026 (practitioner blog); records-management literature (UW, Smithsonian).

---

## Cross-Cutting Patterns

### Pattern 1: The PKM literature is aspirational where the formal literature is operational

**Evidence:** Across all five guiding questions, the PKM-practitioner authors (Forte, Matuschak, Milo, Appleton, Lee, Karpathy) describe what a corpus *can* be or *should* aim for. The formal literature (Dublin Core, PROV-O, records-management retention schedules) specifies what a corpus *must* do to survive audit, legal challenge, or multi-year maintenance. The pattern holds consistently across provenance (GQ2), decay (GQ3), ingestion (GQ4), and exclusion (GQ5).

**Confidence:** High — the pattern is structurally visible in the source types: every PKM author is writing Opinion; every formal standard is published by a standards body with enforcement context.

**Counter-evidence:** The formal literature was designed for institutional, regulated-industry, or archival contexts and has not been adapted for the solo-practitioner case. Applying W3C PROV-O to a Markdown wiki requires manual implementation overhead with no native tool support. The operational gap is real even if the prescription is correct in principle.

---

### Pattern 2: Karpathy's LLM Wiki relocates curation labour but does not eliminate it

**Evidence:** The LLM Wiki shifts cross-reference bookkeeping from human to agent, but the practitioner still decides what enters the raw tier, when the lint pass runs, and whether the lint pass's output is trustworthy. The maintenance burden is not zero; it is restructured. The sha256 drift detection and lint-for-contradictions mechanisms address the corpus's *internal* coherence, not the *external* defensibility of its cited sources (GQ2, GQ3).

**Confidence:** High — this is directly supported by verified Karpathy gist text and the Kumar "Knowledge Chain of Custody fracture" critique.

**Counter-evidence:** For a research corpus (Karpathy's actual use case), internal coherence may be sufficient. The external-defensibility requirement is a consulting-specific overlay, not a generic wiki failure. The synthesis carries a consulting-specific framing that goes beyond Karpathy's stated design scope.

---

### Pattern 3: Decay is quantifiable and worse than practitioner intuition suggests

**Evidence:** The Zittrain 70% figure (legal citations, 12-year window), the Pew 38% figure (general web, 10-year window), and the Sadatmoosavi 87%→38% curve (LIS citations, 20-year study) all point in the same direction: source defensibility degrades faster than practitioners intuitively track.

**Confidence:** High for the adjacent-field claim; medium for the inference to personally-curated consulting corpora. The adjacent literature is the strongest available proxy; it is not the same population.

**Counter-evidence:** Link rot in legal and academic citations may not generalise to a consultant's personally-curated corpus, which is likely to contain more local artefacts (code, internal documents, practitioner-controlled URLs) and fewer academic-journal and government-URL references. The decay rate of locally-hosted corpus content is not studied.

---

### Pattern 4: Matuschak's epistemological objection is the strongest challenge to the entire lens

**Evidence:** Matuschak's position is that "better note-taking misses the point; what matters is better thinking" and that "the most effective readers and thinkers I know don't take notes when reading." This is not a productivity critique; it is a claim about the nature of expertise. If the most valuable practitioner knowledge is tacit — relational, contextual, embodied in practice — then corpus discipline addresses only the subset of consultant expertise that is explicit and capturable.

**Confidence:** Medium — Matuschak's position is a first-person practitioner observation, not a controlled study. The organisational KM literature (Nonaka, Takeuchi — flagged as a gap in the gap review) provides the theoretical backing for the tacit-knowledge critique, but that literature was not covered in this lens.

**Counter-evidence:** The Matuschak critique does not negate the value of a well-curated corpus; it sets a ceiling on it. A senior engineer still needs defensible source material for deliverables; the corpus is not a substitute for thinking but a substrate that thinking operates on. The critique is strongest as a warning against capture-maximalism (Forte), not as a reason to have no corpus.

---

## Contested Findings

### The provenance-metadata prescription vs. the implementation-friction reality

**The evidence says:** Dublin Core and PROV-O provide a mature, well-documented schema for provenance metadata that the PKM literature lacks. The defensible operational metadata set is small (six fields) and well-defined.

**The counter-evidence says:** No major PKM tool implements DC/PROV-O natively. The prescription requires a manually-maintained YAML frontmatter convention that is itself a maintenance burden. If the signal-to-noise exclusion criterion from GQ5 is applied to metadata overhead, the DC/PROV-O convention may fail its own standard.

**Review findings:** Gap review finding #7 identifies this as a logical gap in the document's reasoning. The research document does not acknowledge the implementation friction.

**Assessment:** The formal prescription is correct as an ideal target. The implementation cost is real. A practitioner adopting this approach should expect to build and maintain a convention that no tool enforces and no colleague can rely on without training. This does not invalidate the prescription, but it means the "operationally useful vs. overhead" question in GQ2 is not cleanly answered by the formal literature — it depends on the practitioner's tolerance for manual maintenance and the stakes of the content.

---

### The capture-maximalism critique: signal-to-noise vs. liability

**The evidence says:** Forte's capture-everything posture is critiqued in the research document primarily as a signal-to-noise and maintenance-burden problem. "Humans abandon wikis because the maintenance burden grows faster than the value."

**The counter-evidence says (gap review finding #4, not addressed in research document):** For a consulting corpus, capture maximalism creates a distinct *legal* risk: the more you retain, the more is available for subpoena, discovery, or data breach. GDPR Article 5(1)(e) storage limitation and FRCP Rule 26 make this an affirmative legal argument for data minimisation, not just a productivity argument. Lee's no-capture approach is defensible as a litigation-posture strategy.

**Review findings:** The gap review identifies this as an unaddressed counterargument. The research document does not engage it.

**Assessment:** This is a genuine reframing, not a minor qualification. For a solo consultant with EU clients or operating in a litigious industry, the argument against capture maximalism is regulatory and legal, not just ergonomic. The synthesis carries this forward as a critical nuance the research document missed.

---

## Actionable Takeaways

**For the senior engineer building a consulting corpus:**

1. **The PKM literature gives you vocabulary, not discipline.** Forte gives you PARA as a lifecycle frame. Matuschak gives you the writing inbox as a two-phase capture discipline. Lee gives you the no-capture alternative worth considering for content you cannot confidently compartmentalise. Karpathy gives you the agent-mediated maintenance pattern. None of them give you the exclusion criteria, provenance standards, or retention schedules a consulting practice needs.

2. **Graft records management onto your PKM, not the other way around.** The operational discipline lives in the formal archival and records-management literature — Dublin Core, PROV-O, and retention scheduling — and it is mature and well-documented. The cost of adopting it is a manually-maintained YAML frontmatter convention and a retention-schedule rule per content type. The cost of *not* adopting it is a corpus that ages into legally indefensible misinformation.

3. **The decay rate is worse than your intuition.** 38% of the web pages from 2013 are gone. 70% of legal citation URLs from 1999–2011 are dead. A consulting corpus built on linked web sources loses source defensibility faster than you can track it manually. Karpathy's lint operation checks for internal consistency; your corpus also needs a freshness check against external sources, not just against itself.

4. **Confidentiality is the load-bearing exclusion criterion, not signal-to-noise.** The PKM literature's main argument against capture maximalism is that high-maintenance corpora generate more overhead than value. The more important argument for a consultant is that client-confidential material retained beyond the engagement period is a contractual breach risk, and that in the EU it is also a GDPR storage-limitation violation. Design the corpus around compartmentation from the start; retrofitting it is not viable.

5. **The "this used to be true" problem is the central operational risk.** A stale claim cited in a live client engagement — a deprecated technology, a superseded regulation, an outdated contact — fails differently than a stale footnote in an academic paper. The lint pass Karpathy describes is necessary but not sufficient: it checks the wiki's internal coherence, not whether the underlying sources have changed since the wiki was built.

6. **Consider Lee's no-capture alternative for high-risk content categories.** For content you cannot confidently compartmentalise, control, and defend, the operationally correct choice may be to not capture it into a persistent corpus at all — to rely instead on search-time retrieval from the authoritative source. This is a defensible strategy, not a failure of discipline.

---

## Evidence Quality Assessment

**Strongest evidence areas:**

- **Decay rates** — Pew Research 2024 and Zittrain et al. 2014 are primary-source, large-scale, peer-reviewed (or peer-reviewed-equivalent) empirical studies. Figures are cross-corroborated. The LIS 87%→38% curve is peer-reviewed (Emerald / Aslib Journal). These are the most solid empirical claims in the lens.
- **Formal metadata standards** — Dublin Core and PROV-O are W3C and DCMI specifications. Definitions are verbatim-verified from primary standards documents. These are primary data, highest evidence quality.
- **Karpathy primary gist** — All gist quotes are verbatim-verified from the primary source. The gist is the most-cited primary source in this lens and every verified claim from it survived review intact.
- **Matuschak primary notes** — All Matuschak quotes verified from his published notes. No issues.

**Weakest evidence areas:**

- **PKM framework claims** — Forte's PARA and CODE are verified from his own blog; Ahrens' three note types are not verified from the primary book text (secondary sources only). Milo's LYT framework is paraphrased from the commercial workshop site, not verified. These are Opinion sources with high commercial interest in their own frameworks.
- **Large-firm consulting KM** — Entirely absent from the research document. The McKinsey/Bain/Hansen-Nohria-Tierney reference class is the most directly relevant practitioner evidence base for GQ5 and GQ1, and the synthesis cannot supply it from the available research.
- **GDPR as corpus design constraint** — Raised by the gap review but not developed in the research document. The synthesis flags it but cannot cite primary GDPR analysis without new research.

**What we do not know:**

- Which content categories are *actually queried* during live consultant engagements, vs. what gets stored
- Decay rates in personally-curated corpora specifically (all decay data comes from adjacent fields)
- Retrieval-quality outcomes across the four ingestion patterns (no comparative study exists)
- Whether large-firm consulting KM practice confirms or contradicts the records-management prescription
- What GDPR imposes specifically on solo consultants maintaining client-engagement material in a personal wiki

---

## Sources of Uncertainty

**1. The solo-practitioner assumption.** The research document primarily addresses a solo consultant's personal corpus. The Atlan RBAC critique and the team-case Karpathy quote address a different problem (role-based access in shared corpora). The synthesis tries to flag this distinction but the research document conflates the cases inconsistently. Conclusions about confidentiality compartmentation depend on which scope applies.

**2. The consulting-vs-research framing.** Karpathy's LLM Wiki is a research corpus, not a consulting corpus. The consulting overlay — confidentiality requirements, client-defensibility standards, GDPR obligations — is applied by the research document's Implications section and is interpretation, not evidence from Karpathy's gist. The inference is well-argued; it is not sourced.

**3. The adjacent-literature proxy.** The decay literature (Zittrain, Pew, Sadatmoosavi) studies legal citations, general webpages, and LIS literature — not personally-curated consulting corpora. The inference that consulting corpora decay at similar rates is reasonable but not established.

**4. The records-management prescription depends on implementation that does not exist.** The Dublin Core / PROV-O prescription is sound in principle but requires manual tooling overhead that no major PKM platform provides natively. The prescription may be correct for a greenfield corpus built with custom tooling; it may be impractical for a practitioner working entirely in Obsidian or Notion.

**5. The large-firm KM omission.** The most relevant reference class for what goes into a consulting corpus, how it is maintained, and what gets excluded is how large consulting firms have handled this problem over 30 years. This literature is absent from the research. The synthesis cannot assess whether the records-management prescription is confirmed or contradicted by McKinsey's actual KM practice.

**6. The Matuschak ceiling.** If the tacit-knowledge objection (Matuschak, and the organisational KM literature the gap review flags as missing) is correct, then corpus discipline addresses only the explicit, capturable subset of consultant expertise, and the ceiling on its value is lower than the research document implies. The synthesis cannot resolve this without engaging the Nonaka / tacit-knowledge literature, which was not covered in this lens.

---

## Connections to Other Lenses

**To LLM Wiki Thesis (knowledge-front/llm-wiki-thesis):** The corpus being curated is what the LLM Wiki ingests. Karpathy's gist is cited here for corpus-operational detail; the framing of why the LLM Wiki pattern matters lives in the LLM Wiki Thesis lens. The corpus-curation discipline is the prerequisite quality gate: a poorly-curated corpus produces a poorly-grounded wiki. Kumar's "Knowledge Chain of Custody fracture" critique applies at the corpus-ingest boundary.

**To Real-Time Retrieval (knowledge-front/real-time-retrieval):** The provenance metadata recommended in GQ2 (dc:source, dc:created, dc:modified, prov:wasAttributedTo) are not only provenance records — they are retrieval signals. If the retrieval layer uses BM25 + semantic search (as the Real-Time Retrieval lens establishes), creation-date and source-type metadata fields are directly queryable, making the metadata overhead case in GQ2 weaker: the same fields that document provenance also improve retrieval precision.

**To The Recorder's Posture / Recording Law:** The GQ5 exclusion criteria and professional liability discussion intersect directly with the Recording Law lens (recorders-posture/recording-law). The "legal hold" category — records that cannot be destroyed once litigation is anticipated — constrains the destruction-at-end-of-retention option. The GDPR analysis is shared territory. The two lenses should be read together for the complete picture on what a consultant cannot retain and why.

**To The Recorder's Posture / Two-Phase Bridge:** Matuschak's capture-then-distill pattern and Sextant's two-phase capture model share the same structural logic. Material captured in Phase 1 that never clears Phase 2 distillation is corpus noise. This is a concrete corpus-quality mechanism that the PKM literature ignores and that connects recording discipline directly to corpus discipline.
