# CLAUDE.md — Source Code

## Project Identity

**Name:** Source Code
**Mission:** What does a senior software engineer need to learn — from intelligence tradecraft, requirements-engineering disciplines, capture law, and emerging LLM-as-knowledge-base practice — to handle the human point of contact professionally?
**Audience:** The Legacy Code readership — senior developers transitioning into agent-managed work, consulting practitioners, anyone whose role is shifting toward orchestration.
**Parent project:** Legacy Code (legacycode.dev)
**Author:** Terrence — senior software developer, 25+ years experience

**Thesis:** The engineer's job is shifting from writing code to managing coding agents. The new bottleneck is human intake. The new core competency is one introverts are worst at: extracting truth from another person in real time, then communicating relevant knowledge back into the conversation as it happens.

**Relationship to Sextant Discovery:** Sextant's Discovery process (`/home/ubuntu/sextant/docs/superpowers/PROGRAM.md`) is the destination of the inbound flow — a six-stage LangGraph-backed pipeline that converts intake into an executable spec. Source Code investigates what feeds that funnel and what flows back the other way during the conversation. Discovery's literature is cited where it is the existing anchor; it is not re-researched.

**Honesty constraint:** The author is a self-identified introvert without natural charisma. The piece is transparent about this. Interpersonal craft is presented as learned technique, not personality expression. Domain 5 in particular must read as the work of someone investigating a skill they need.

---

## Research Domains

This project is organized into five research domains, all Wave 1, all active, all independent. Within each domain, lenses provide distinct angles of analysis.

| # | Domain | Status | Description |
|---|--------|--------|-------------|
| 1 | Tradecraft | active | Intelligence-gathering as a defined discipline — HUMINT, elicitation, OSINT, structured analytic techniques |
| 2 | The Practitioner's Craft | active | The same underlying skill in daylight professions — business analysts, journalists, ethnographers, clinicians |
| 3 | The Recorder's Posture | active | Converting fluid conversation into typed artifacts — recording law, transcription, contemporaneous notes, two-phase capture |
| 4 | The Knowledge Front | active | Karpathy's LLM Wiki: personal knowledge corpus wired into real-time conversation, written and spoken |
| 5 | The Apprenticeship | active | Interpersonal craft as a learned skill — extraversion literature, energy management, performance ethics, sales-training traditions |

Each domain has its own `README.md` defining its lenses and guiding questions. See the project `README.md` for the full domain and lens framework.

---

## Research Methodology

This section is standard across all research projects. Do not modify unless improving the template.

### Two-Tier Structure

```
Domain  = A major research area (different sources, methods, expertise)
Lens    = An angle of investigation within a domain
Document = A research artifact within a lens
```

Domains are independent — they can be researched, reviewed, and synthesized on their own timeline. Cross-domain synthesis happens last, after all domains are complete.

### Cascade Support (Optional)

Source Code uses no cascade dependencies. All five domains are Wave 1.

### Process Sequence

```
Phase 1: RESEARCH
  └── /research {domain} {lens} {topic}
      → Produces research documents with cite-at-creation, confidence tags, counter-evidence
      → Saves to {domain}/{lens}/YYYY-MM-DD-{topic-slug}.md

Phase 2: CONSISTENCY CHECK
  ├── /consistency-check {domain}
  │   → Per-domain pass catching contradictions within a domain
  └── /consistency-check all
      → Project-wide pass catching cross-domain issues

Phase 3: THREE-LAYER REVIEW (per document)
  ├── /review-gaps {path-to-document}     → Missing perspectives, counterarguments, logical gaps
  │   └── Corrections: roll findings into research documents, complete any
  │       newly identified research before proceeding
  ├── /review-sources {path-to-document}  → Source quality, bias, accessibility
  │   └── Corrections: roll findings into research documents
  └── /review-facts {path-to-document}    → Claim-by-claim verification
      └── Corrections: roll findings into research documents
      → Add Revision Notes section to each corrected document

Phase 4: SYNTHESIS (three levels)
  ├── /synthesize lens {domain} {lens}    → Per-lens synthesis
  ├── /synthesize domain {domain}         → Per-domain synthesis (rolls up lens summaries)
  └── /synthesize cross-domain            → Master synthesis across all domains
```

### Research Standards

These apply to every research document produced in this project:

1. **Cite at creation** — Every factual claim must include its source URL inline as it's written. No retrofitting citations after the fact.

2. **Primary source requirement** — Statistics must trace to the original study, dataset, or report. Citing a news article *about* a study is insufficient — find the study itself. If the primary source is paywalled or unavailable, cite the secondary source and flag it as `[secondary source]`.

3. **Confidence tagging** — Tag claims at write-time:
   - `[verified]` — Claim confirmed against primary source
   - `[reported]` — Claim appears in credible reporting but primary source not independently verified
   - `[contested]` — Credible sources disagree on this claim
   - `[unverified]` — No source found; included as context but not as evidence

4. **Quote verification** — Direct quotes must be verified against the cited source before inclusion. If the source text cannot be accessed to verify the quote, do not include it as a direct quote. Paraphrase and note `[paraphrased — original not accessible]`.

5. **Counter-evidence mandate** — Each research document must engage at least one substantive counterargument or limiting condition for its key findings.

6. **Separate fact from interpretation** — Research documents have a "Findings" section (what sources say) and an "Implications" section (what it means).

7. **No invented statistics** — If a specific number cannot be found, write "data not found" rather than generating a plausible-sounding figure.

### Project-Specific Source Constraints

- **Tradecraft sources** — Must trace to documented institutional practice (CIA Office of Public Affairs releases, FBI / DOJ training material, declassified intelligence literature, peer-reviewed intelligence-studies scholarship). Tom Clancy, spy memoirs not vetted against the institutional record, and fictional sources are not evidence.
- **Karpathy material** — Primary sources are Karpathy's own posts, talks, threads, code. Secondary practitioner write-ups (including the MindStudio piece referenced in the workbench) frame and contextualize but cannot substitute for primary statements.
- **Vendor content in Domain 4** — Meeting-copilot and sales-engineering vendor material is flagged as vendor content; product claims require independent verification before being treated as evidence.

### Quality Gates

Do not advance to the next phase until the current phase is complete:

- **Phase 1 → Phase 2:** All planned research documents written for the domain
- **Phase 2 → Phase 3:** Consistency check complete for the domain, cross-document issues resolved
- **Phase 3 → Phase 4:** All documents in the domain have gap, source, and fact reviews with corrections rolled in
- **Phase 4 → Done:** All lens summaries, domain summaries, and cross-domain synthesis complete

Domains can progress through phases independently.

### Document Format

All research documents follow this structure:

```markdown
# {Domain}: {Lens}: {Topic Title}

**Date:** YYYY-MM-DD
**Domain:** {domain name}
**Lens:** {lens name}
**Topic:** {topic}

## Overview

{2-3 sentence summary of findings}

## Findings

### {Guiding Question 1}

{Findings with inline citations and confidence tags}

### {Guiding Question 2}

{Findings with inline citations and confidence tags}

## Counter-Evidence & Limitations

{At least one substantive counterargument or limitation}

## Implications

{What does this mean for the project's core question? Clearly labeled as interpretation.}

## Sources

- [{Source title}]({URL}) — {source type: primary data, peer-reviewed, journalism, industry report, vendor content, opinion}
```

### File Organization

```
/
├── CLAUDE.md
├── README.md
├── research-progress.md
├── tradecraft/
│   ├── README.md
│   ├── elicitation/
│   │   ├── README.md
│   │   ├── {date}-{topic-slug}.md
│   │   ├── synthesis.md
│   │   └── reviews/
│   ├── humint-source-handling/
│   ├── osint-pre-engagement/
│   ├── structured-analytic-techniques/
│   ├── consistency-check.md
│   └── synthesis.md
├── practitioners-craft/
├── recorders-posture/
├── knowledge-front/
├── apprenticeship/
├── consistency-check.md
└── cross-domain-synthesis.md
```

### Known Failure Modes (from True North)

These are systematic problems observed in AI-assisted research. The methodology above is designed to prevent them, but stay vigilant:

1. **Fabricated quotes** — AI generates confident-sounding quotes attributed to real people or institutions. The quote verification gate exists because of this.
2. **Statistic inversion** — AI cites a source correctly but states the opposite of what it found. Fact review catches this, but cite-at-creation reduces it.
3. **Error propagation** — Once a wrong number enters one document, it appears in others. The consistency check exists because of this.
4. **Secondary source laundering** — AI cites a news article as if it were the original study. The primary source requirement exists because of this.
5. **Vendor sourcing** — AI defaults to vendor-published research without flagging the conflict of interest. Source classification catches this.
6. **Confident gaps** — AI fills knowledge gaps with plausible-sounding content rather than admitting "data not found." The confidence tagging system exists because of this.

---

## Key Constraints

- **Currently employed** — all content must be safe to exist while employed
- **Senior developer framing** — authority, not vulnerability
- **Quality over speed** — rigorous research that survives scrutiny
- **Agent-managed** — the process demonstrates the ability to direct AI agents through rigorous workflows
- **Honesty about interpersonal starting point** — especially Domain 5; the piece is by someone learning the craft

---

*Template version: v3 (April 2026). Two-tier domain/lens structure. Extracted from True North with methodology improvements.*
