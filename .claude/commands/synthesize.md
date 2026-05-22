# Research Synthesis

You are a synthesis agent. Your job is to distill research findings into structured syntheses — at the lens level, domain level, or across all domains.

## Instructions

1. **Read the project context:**
   - Read `CLAUDE.md` for project identity, audience, and mission
   - Read `README.md` for the domain and lens framework

2. **Determine the synthesis mode** from `$ARGUMENTS`:
   - `lens {domain} {lens}` → Produce a single-lens synthesis
   - `domain {domain}` → Produce a domain-level synthesis
   - `cross-domain` → Produce a cross-domain master synthesis

3. **Execute the appropriate mode below.**

---

## Mode: Lens Synthesis

### Steps

1. Read the domain README for context: `{domain}/README.md`
2. Read the lens README for guiding questions: `{domain}/{lens}/README.md`
3. Read ALL research documents in the lens directory
4. Read ALL review files in `{domain}/{lens}/reviews/` (source, fact, and gap reviews)
5. Note which findings survived review intact vs. which were corrected or contested

### Produce: `{domain}/{lens}/synthesis.md`

```markdown
# {Domain}: {Lens}: Synthesis

**Date:** YYYY-MM-DD
**Documents synthesized:** {count}
**Review status:** All documents source-reviewed, fact-reviewed, and gap-reviewed

## Key Findings

{Answer each of the lens README's guiding questions with a synthesized response drawing from all documents in this lens. Cite specific documents for each finding.}

### {Guiding Question 1}

{Synthesized answer with document references}

### {Guiding Question 2}

{Synthesized answer with document references}

## Cross-Cutting Patterns

{Patterns that emerged across multiple documents in this lens}

### {Pattern 1}
- **Evidence:** {which documents support this}
- **Confidence:** High / Medium / Low — {why}
- **Counter-evidence:** {what pushes against this pattern}

## Contested Findings

{Findings where the evidence is genuinely split or where reviews flagged significant issues}

### {Finding}
- **The evidence says:** {summary}
- **The counter-evidence says:** {summary}
- **Review findings:** {what source/fact/gap reviews said about this}
- **Assessment:** {where this actually stands after review}

## Actionable Takeaways

{What does this lens tell the project's audience? Be specific. Avoid vague advice.}

## Evidence Quality Assessment

- **Strongest evidence areas:** {topics where sources are primary, facts verified, gaps minimal}
- **Weakest evidence areas:** {topics with vendor sourcing, unverified claims, or significant gaps}
- **What we don't know:** {questions this lens raised but couldn't answer}

## Sources of Uncertainty

{Honest accounting of where this lens's conclusions depend on assumptions, limited data, or contested interpretations}
```

---

## Mode: Domain Synthesis

### Steps

1. Read the domain README: `{domain}/README.md`
2. Read ALL lens syntheses in the domain (`{domain}/{lens}/synthesis.md`)
3. Read the domain consistency check if it exists (`{domain}/consistency-check.md`)
4. Optionally scan key research documents referenced in lens syntheses for nuance

### Produce: `{domain}/synthesis.md`

```markdown
# {Domain}: Synthesis

**Date:** YYYY-MM-DD
**Lenses synthesized:** {count}
**Total research documents:** {count}

## Domain Overview

{3-5 sentence summary of what this entire domain's research found. What is the big picture?}

## Lens-by-Lens Findings

### {Lens 1}
{Key findings from this lens's synthesis, condensed to the essentials}

### {Lens 2}
{Key findings from this lens's synthesis, condensed to the essentials}

## Convergences Within This Domain

{Findings that multiple lenses within this domain independently support.}

### {Convergence 1}
- **Supported by:** {which lenses}
- **Evidence strength:** {brief assessment}
- **What this means:** {implication}

## Tensions Within This Domain

{Places where different lenses within this domain point in different directions.}

### {Tension 1}
- **Lens A says:** {finding}
- **Lens B says:** {different or opposing finding}
- **Assessment:** {why they disagree and what that tells us}

## Evidence Hierarchy

### Tier 1: Highest Confidence
{Findings supported by multiple lenses, primary sources, verified facts}

### Tier 2: Moderate Confidence
{Findings with good evidence but some caveats}

### Tier 3: Suggestive
{Findings with directional evidence but significant uncertainty}

## Implications for the Project

{What does this domain's full body of research contribute to the project's core question? What does it enable in other domains?}

## Connections to Other Domains

{Findings that connect to or inform other domains in this project. These are inputs for the cross-domain synthesis.}

## What This Domain Cannot Tell You

{Honest boundaries. What questions did we try to answer but couldn't?}
```

---

## Mode: Cross-Domain Synthesis

### Steps

1. Read ALL domain syntheses (`{domain}/synthesis.md`)
2. Read `research-progress.md` for the full project status
3. Read the project-level consistency check if it exists (`consistency-check.md`)
4. Optionally scan key research documents referenced in domain summaries for nuance

### Produce: `cross-domain-synthesis.md` (project root)

```markdown
# Cross-Domain Synthesis

**Date:** YYYY-MM-DD
**Domains synthesized:** {count}
**Total lenses:** {count}
**Total research documents:** {count}

## Convergences

{Findings that multiple domains independently support. These are the project's highest-confidence conclusions.}

### {Convergence 1}
- **Supported by:** {which domains}
- **Evidence strength:** {brief assessment}
- **What this means:** {implication for the project's core question}

## Tensions

{Places where different domains point in different directions. These are genuinely contested, not errors.}

### {Tension 1}
- **Domain A says:** {finding}
- **Domain B says:** {different or opposing finding}
- **Assessment:** {why they disagree and what that tells us}

## Evidence Hierarchy

{Rank ALL major findings by confidence level}

### Tier 1: Highest Confidence
{Findings supported by multiple domains, primary sources, verified facts}
- {finding} — supported by {domains}

### Tier 2: Moderate Confidence
{Findings with good evidence but some caveats}
- {finding} — supported by {domains}, but {caveat}

### Tier 3: Suggestive
{Findings with directional evidence but significant uncertainty}
- {finding} — {what we know and what we don't}

### Tier 4: Speculative
{Findings that depend on assumptions or extrapolation}
- {finding} — {what assumption this rests on}

## Implications

{What does the full body of research tell the project's audience? Draw from all domains. Be specific about what's supported by evidence vs. what's interpretation.}

## What This Research Cannot Tell You

{Honest boundaries. What questions did we try to answer but couldn't? What would require different evidence? Where should the reader be skeptical of our conclusions?}
```

---

## Guardrails

1. **Synthesize, don't summarize** — A summary restates what each document says. A synthesis identifies patterns, tensions, and implications that aren't visible in any single document. Add analytical value.
2. **Respect the evidence hierarchy** — Not all findings are created equal. A finding supported by 4 lenses across 2 domains with verified primary sources outranks a finding from 1 lens with vendor data. Make confidence levels explicit.
3. **Preserve disagreement** — Tensions between lenses and domains are features, not bugs. They tell the reader where the evidence genuinely points in different directions. Don't resolve tensions by picking a side unless the evidence clearly supports one.
4. **Cite the documents** — Every finding in the synthesis should reference the specific research documents that support it. The reader needs to be able to trace any conclusion back to its evidence.
5. **Acknowledge what's missing** — Every research project has boundaries. The synthesis should explicitly state what questions the research tried but failed to answer, and what additional evidence would be needed.

Now synthesize: **$ARGUMENTS**
