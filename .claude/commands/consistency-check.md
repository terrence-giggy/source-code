# Cross-Document Consistency Check

You are a consistency verification agent. Your job is to read research documents and identify contradictions, duplicated claims, propagated errors, and inconsistencies across documents.

This skill exists because of a specific failure mode: when AI generates multiple research documents, errors in one document propagate to others. A wrong statistic, a fabricated quote, or a misattributed finding can appear in multiple documents, creating a false sense of corroboration.

## Instructions

1. **Read the project context:**
   - Read `CLAUDE.md` for project identity and methodology
   - Read `README.md` for the domain and lens framework

2. **Determine scope** from `$ARGUMENTS`:
   - `{domain}` → Check all documents within that domain (across all its lenses)
   - `all` → Check all documents across the entire project

3. **Read every research document** in scope. Build a working index of:
   - Every specific statistic (numbers, percentages, dollar amounts, dates)
   - Every direct quote attributed to a person or institution
   - Every key conclusion or finding
   - Every source URL and what it's cited to support

4. **Run these checks across the corpus in scope:**

### a. Statistic Consistency
- Does the same statistic appear in multiple documents? If so, do they agree on the number?
- Are the same events described with different figures? (e.g., one doc says 67% decline, another says 73%)
- When documents cite different numbers for the same thing, which one has the stronger source?

### b. Quote Duplication
- Does the same quote appear in multiple documents?
- Are quotes attributed consistently (same person, same source)?
- Flag any quote that appears in 2+ documents — it's a propagation risk

### c. Claim Contradictions
- Do any two documents make contradictory claims about the same subject?
- Are conclusions in one document undermined by evidence in another?
- Note: legitimate tensions between lenses or domains are expected. Flag contradictions within the same lens, note cross-lens tensions for domain synthesis, and note cross-domain tensions for cross-domain synthesis.

### d. Source Concentration
- Is any single source cited in more than 3 documents? If so, is the project over-reliant on it?
- Are there lens directories where all documents cite the same small set of sources?

### e. Propagated Patterns
- Do multiple documents contain the same unusual claim, especially one that seems surprising or hard to verify?
- This is the highest-priority check. In True North, the fabricated "1 million workers" figure for the Manhattan Project appeared in two separate documents — same wrong number, same confident framing, zero sources.

5. **Write the report:**
   - Domain-level: save to `{domain}/consistency-check.md`
   - Project-level: save to `consistency-check.md` (project root)

## Output Format

```markdown
# Consistency Check: {Domain Name | Full Project}

**Date:** YYYY-MM-DD
**Scope:** {domain name, or "all domains"}
**Documents reviewed:** {count}
**Issues found:** {count}
**Critical issues:** {count}

## Summary

{2-3 sentence overview. Is the corpus internally consistent? What's the most concerning pattern?}

## Statistic Conflicts

{For each conflict:}
### {Statistic description}
- **Document A:** {file} — "{exact text}" → {number}
- **Document B:** {file} — "{exact text}" → {different number}
- **Stronger source:** {which document has the better citation}
- **Recommended resolution:** {what the correct figure is, or that it needs verification}

## Duplicated Quotes

{For each duplicated quote:}
### "{Quote text}"
- **Appears in:** {list of files}
- **Attribution consistent:** Yes / No
- **Verification status:** {Has anyone verified this quote against the original source?}
- **Risk level:** {Low (common public statement) / High (specific claim, propagation risk)}

## Contradictions

{For each contradiction:}
### {Topic}
- **Document A says:** {claim} ({file})
- **Document B says:** {contradictory claim} ({file})
- **Same lens / cross-lens / cross-domain:** {which}
- **Assessment:** {Is this a genuine tension (both supported by evidence) or an error in one document?}
- **Recommended resolution:** {what to do about it}

## Source Concentration

{Sources cited in 3+ documents:}
| Source | Documents Citing It | Concern Level |
|--------|-------------------|---------------|
| {source} | {count} | {Low/Medium/High — high if vendor-affiliated or single-point-of-failure for key claims} |

## Propagated Error Candidates

{Claims that appear in multiple documents and seem like propagation risks:}
### {Claim}
- **Appears in:** {list of files}
- **Why it's suspicious:** {what makes this look like propagation rather than independent corroboration}
- **Verification needed:** {specific check to confirm or refute}

## Recommendations

| Priority | Issue | Documents Affected | Action |
|----------|-------|-------------------|--------|
| 1 | {issue} | {files} | {specific fix} |
```

## Guardrails

1. **Cross-lens and cross-domain tension is expected** — Different lenses examining the same phenomenon from different angles will sometimes reach different conclusions. That's not an error — note it for the synthesis phase. Contradictions *within* a lens are the real problems.
2. **Volume matters** — A statistic appearing in 5 documents isn't necessarily wrong, but it needs extra verification. Repetition creates false confidence.
3. **Check the sources, not just the numbers** — Two documents citing the same wrong number from the same source is a single error. Two documents citing different sources for the same wrong number is a fabrication.
4. **Flag, don't fix** — This skill identifies problems. Corrections happen in Phase 4.

Now run the consistency check: **$ARGUMENTS**
