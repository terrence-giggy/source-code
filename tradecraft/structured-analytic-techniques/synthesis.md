# Tradecraft: Structured Analytic Techniques: Synthesis

**Date:** 2026-05-22
**Documents synthesized:** 1
**Review status:** Source-reviewed, fact-reviewed, and gap-reviewed; Phase 3.5 corrections applied

---

## Key Findings

### 1. What is Heuer's *Psychology of Intelligence Analysis*, and what are its core findings about analytic bias?

Richards J. Heuer Jr.'s *Psychology of Intelligence Analysis* (CIA Center for the Study of Intelligence, 1999) aggregates articles written for internal CIA use during 1978–1986 and represents the first systematic effort to import the Tversky-Kahneman heuristics-and-biases programme into intelligence analysis. The book's diagnostic core — Chapters 9–13 on cognitive biases — is still credible. The specific biases Heuer catalogues (anchoring, availability, representativeness, confirmation bias, hindsight bias, and several cause-and-effect misattributions) are now standard cognitive-psychology curriculum, and the research document judges the diagnostic portion to have "held up well in the broader judgment-and-decision-making literature."

The prescriptive core is a different matter. Heuer's argument in Chapters 4 and 8 is that most intelligence analysis operates in a *satisficing* mode — analysts fix on the first hypothesis that seems adequate, then treat incoming evidence as confirmation rather than as a test. The corrective ACH procedure is designed to counter this structurally by forcing parallel hypothesis generation and weighting disconfirmation over confirmation.

One clarification emerged from the fact review: the two specific quoted strings previously attributed to Heuer in earlier drafts ("most analysis is conducted in a manner very similar to the satisficing mode...") do not appear verbatim in any accessible source. The Chapter 8 text at the all.net mirror gives the actual language. All quotations in the research document were converted to paraphrases tagged `[paraphrased — original not accessible]` per project methodology.

**Source:** `2026-05-22-heuer-ach-and-the-sat-family.md`, §1; fact review, Claims 3–4.

---

### 2. What is Analysis of Competing Hypotheses (ACH), and how does it work in practice?

ACH is Heuer's seven-step procedure — identify hypotheses, list evidence, score each evidence item against each hypothesis (consistent/inconsistent/not applicable) in a matrix, focus on disproof rather than proof, and report the hypothesis with the least inconsistent evidence as the working conclusion. The matrix is the visible artifact; the methodological innovation is the inversion of natural reasoning: work *across* hypotheses for each piece of evidence, not *down* through evidence for a single hypothesis.

ACH is institutionally embedded. It appears in the CIA *Tradecraft Primer* (March 2009), is supported by dedicated software (PARC ACH 2.0, OpenACH), and is mandated by US statute (Intelligence Reform and Terrorism Prevention Act, 2004). Institutional adoption is wide; empirical support is not.

The research document's central finding — and the most important result for the project's audience — is the convergent peer-reviewed critique: six controlled experiments testing ACH, reviewed systematically by Wilcox & Mandel (2024, *Intelligence and National Security* 39:6), found that ACH "has little to no overall benefit on judgment quality, and may even harm it." Mandel, Karvetski & Dhami (2018, *Judgment and Decision Making* 13:6) found ACH-trained UK intelligence analysts slightly *less* accurate and coherent than untrained controls. Karvetski & Mandel (2020) found ACH participants less reliable across analytically equivalent cases. Whitesmith (2020, Edinburgh University Press) concludes the technique's "theoretical basis is significantly flawed."

Mandel & Tetlock (2018, *Frontiers in Psychology* 9:2640) provide the theoretical explanation: ACH's consistency-scoring step is ambiguous (is "consistency" the probability of evidence given a hypothesis, or the inverse?), and the procedure may inadvertently promote the representativeness heuristic rather than correct for it.

**Source:** `2026-05-22-heuer-ach-and-the-sat-family.md`, §2; all cited experimental papers verified at the level specified in the research document's confidence tags.

---

### 3. What other Structured Analytic Techniques are documented, and which transfer to requirements work?

Heuer & Pherson's *Structured Analytic Techniques for Intelligence Analysis* (3rd edition, SAGE/CQ Press) enumerates 66 techniques across six families. The CIA *Tradecraft Primer* covers a smaller named set organised into diagnostic, contrarian, and imaginative categories. The headline techniques that appear in both: Key Assumptions Check (KAC), Quality of Information Check, Devil's Advocacy, Team A / Team B, What If? Analysis, High-Impact / Low-Probability Analysis, Red Team Analysis, and Indicators and Signposts of Change.

For most of these techniques other than ACH, controlled-evaluation evidence is thin. Chang, Berdini, Mandel & Tetlock (2018) argue the SAT body as a whole lacks the empirical grounding for institutional mandates. The gap review notes that the 2017 RAND institutional output-comparison (RR1408) found that SAT-using IC publications "addressed a broader range of potential outcomes and implications" than non-SAT publications — a pro-SAT correlational finding the research document does not engage and which remains an open gap. A separate gap: the experimental literature distinguishes some within-family variation (brainstorming and devil's advocacy have some experimental support; ACH does not) that the research document's §3 underweights.

Three techniques transfer cleanly to consulting requirements work:

1. **Key Assumptions Check** functionally parallels Sextant Discovery's `assumption_record` field — both force surfacing of implicit assumptions, name an authority for each, and specify re-evaluation triggers. The mechanisms differ (facilitated workshop vs. machine-readable typed field), but the discipline is the same. This is the SAT that requires no matrix, no special software, and no adversarial team structure. A Phase 3.5 correction softened the original claim from "structurally identical" to "functionally parallels," appropriately distinguishing purpose from mechanism.

2. **Quality of Information Check** maps onto requirements traceability: trace each claim to its source, date, authority, and independent corroboration. It is the SAT closest to the cite-at-creation discipline this project itself enforces.

3. **Indicators and Signposts of Change** maps onto the consultant's early-warning discipline for scope creep and mid-engagement assumption drift. Structurally, it is the same habit as the Good Judgment Project's practice of decomposing forecasting questions into observable sub-events.

**Source:** `2026-05-22-heuer-ach-and-the-sat-family.md`, §3; gap review items 2 and 4.

---

### 4. How do SATs handle ambiguity, and how does that map to Sextant's three-state ambiguity model?

Sextant Discovery defines ambiguity with three machine-readable states: *resolved* (with rationale), *deferred-blocked* (awaiting named human decision), and *assumption-record* (what the agent assumes, who authorised it, re-evaluation trigger).

The SAT tradition maps onto this model instructively but not perfectly:

- **Resolved-with-rationale** maps structurally onto what ACH is designed to produce. Critically, the empirical critique of ACH does not undermine the value of the *rationale requirement itself* — the explicit statement of which evidence supports the resolution and which evidence is most sensitive. The useful piece is the rationale field; the contested piece is the matrix procedure that generates it.

- **Deferred-blocked** maps onto what Quality of Information Check operationalises for individual evidence items: name the gap, name the missing corroboration, treat it as a first-class problem rather than a silently discounted background fact.

- **Assumption-record** maps most cleanly onto Key Assumptions Check. Both demand: list the assumptions; name the authority; specify what would trigger re-evaluation. Sextant adds machine-readable structure and makes the assumption a persistent typed field across the engagement lifecycle, rather than the output of a one-time facilitated workshop.

The research document identifies one genuine gap in the mapping: the SAT tradition's competing-hypothesis structure has no direct analog in Sextant's three-state model. ACH's core discipline — generate multiple hypotheses first, treat each piece of evidence as a vote across the full set — addresses the case where multiple plausible answers each have non-trivial evidentiary support. Sextant's schema assumes a question can be resolved against *one* answer, deferred, or recorded as an assumption. It does not natively model "partially resolved, with two other competing readings retaining material support." The competing-hypotheses *idea*, divorced from the matrix scoring procedure that experiments have shown ineffective, is the SAT tradition's distinct structural contribution to the ambiguity-modelling problem.

**Source:** `2026-05-22-heuer-ach-and-the-sat-family.md`, §4; Sextant Discovery PROGRAM.md cross-reference verified at local repository.

---

### 5. What's the evidence base on whether SATs actually improve analytic outcomes?

The evidence is mixed, with an important asymmetry: the bias *diagnoses* are robust; the named *techniques* are not.

**Against the techniques:** Six controlled experiments (reviewed by Wilcox & Mandel 2024) converge on the finding that ACH does not improve analytic accuracy and may degrade coherence. The research community (Mandel at DRDC Canada; Tetlock at Penn; Chang, Karvetski, Dhami, Whitesmith as collaborators) is methodologically diverse — UK intelligence analyst trainees, Canadian non-analyst participants, mock intelligence cases, and probability-judgment tasks — and the convergence across populations and paradigms is the strongest argument that the lab findings are not purely artefacts of the study design.

**For the post-analytic methods:** What does work experimentally is not the SAT family. Mandel, Karvetski & Dhami (2018) found that statistical recalibration (*coherentization*) reduced mean absolute error by 35%; coherentization plus aggregation across the full analyst sample (N=50) reduced MAE by 61%. The IARPA Aggregative Contingent Estimation (ACE) programme — running 2011–2015, with the Good Judgment Project (Tetlock and Mellers at Penn) as the surviving team — produced 35–72% accuracy improvements over control groups via training, aggregation, and performance tracking, not via the SAT family.

**Against generalising either result:** The Tetlock forecasting-tournament findings measure a narrower question-type (probability-of-discrete-event-by-date) than intelligence analysis covers. The Mandel-Karvetski-Dhami 61% figure was measured in a controlled experiment on probability-judgment tasks with short-tenure analyst trainees; applying it structurally to Sextant's post-session ambiguity review is a plausible analogy, not a validated result. The gap review identified this as a qualifier the research document should carry more explicitly.

**At the practitioner adoption level:** Marrin (2007) reports that IC analysts in practice rely on intuition and regard structured approaches as "too cumbersome" under time pressure. Coulthart (2016), surveying 80 INR analysts, found SAT adoption is driven by training and perceived personal utility, not by institutional mandate alone. The IRTPA-mandated training has not been shown to produce measurable analytic-quality improvements in the peer-reviewed literature.

**Source:** `2026-05-22-heuer-ach-and-the-sat-family.md`, §5 and Counter-Evidence; fact review, Claim 16 and §5; gap review items 8 and 4.

---

## Cross-Cutting Patterns

### Pattern 1: The Diagnosis / Prescription Asymmetry

The bias diagnoses in Heuer 1999 have survived twenty-five years of cognitive-science research. The prescriptive techniques designed to correct those biases have not. This asymmetry runs through the entire lens: ACH was designed to fix confirmation bias, but the experimental literature finds it does not measurably do so and may introduce its own consistency-scoring ambiguity. The same pattern appears in the broader Tversky-Kahneman tradition: the heuristics-and-biases *findings* replicate; the *interventions* designed from those findings mostly do not.

- **Evidence:** §1 (Heuer 1999 diagnostic core), §2 (ACH experimental critique), §5 (post-analytic methods summary); Mandel & Tetlock 2018 *Frontiers in Psychology* verified primary.
- **Confidence:** High — the asymmetry is the explicit thesis of the Mandel-Tetlock research programme and is directly supported by six controlled experiments.
- **Counter-evidence:** The replication crisis in cognitive psychology has complicated several of the original Tversky-Kahneman bias findings; if the bias diagnoses are weaker than assumed, the asymmetry is less sharp but still structurally present.

---

### Pattern 2: Institutional Adoption Preceding Empirical Validation

SATs spread in the US IC not because evidence demonstrated their effectiveness but because influential insiders endorsed them and institutional incentives (IRTPA mandate, training infrastructure, Pherson Associates commercial ecosystem) made adoption the path of least resistance. Mandel & Tetlock (2018) name this the *goodness heuristic*: "if, upon mental inspection, an idea seems good, one should act on it as if it were in fact good because it probably is good." This is a general pattern in professional practice, not unique to intelligence analysis — the same dynamic appears in management consulting's adoption of frameworks that lack controlled-evaluation evidence.

- **Evidence:** §2 (institutional adoption and Tradecraft Primer), §5 (IRTPA, Marrin 2007, Coulthart 2016); Mandel & Tetlock 2018 verified verbatim.
- **Confidence:** High for the descriptive claim (adoption preceded validation); moderate for the causal mechanism (institutional isomorphism) — that mechanism is the paper's interpretation, not itself an experimental finding.
- **Counter-evidence:** The RAND 2017 output-comparison (RR1408) provides a non-lab institutional data point suggesting SAT-using publications cover more outcome space. This is a correlational finding and does not establish that SATs *caused* better coverage, but it complicates the pure "no evidence" characterisation. The research document does not engage this source — an acknowledged gap.

---

### Pattern 3: The Time-Pressure Problem as the Central Practitioner Constraint

Marrin (2007) and Coulthart (2016) converge on a practitioner finding: analysts do not use SATs under real time pressure, regardless of training or mandate. This maps directly onto the project's thesis: the client conversation is the highest-pressure point in the consulting intake sequence. Any technique that is "too cumbersome" for seasoned IC analysts under institutional mandate is unlikely to be applied by a consultant in a live client meeting. The transferable discipline is therefore the *reflex*, not the procedure — the habit of surfacing assumptions explicitly, generating competing interpretations before committing to one, and recording what is uncertain and why, without the matrix.

- **Evidence:** §5 (Marrin 2007 paraphrased, Coulthart 2016); gap review confirmed these sources are single-agency and potentially affected by social-desirability bias in self-report.
- **Confidence:** Medium — the directional finding (time pressure reduces SAT use) is consistent across two independent sources from different periods and agencies, but both are observational rather than experimental.
- **Counter-evidence:** Both sources are now dated (2007 and 2016); post-IRTPA training investments may have changed practitioner habits. Neither source directly measures consulting contexts.

---

## Contested Findings

### Finding: ACH's Empirical Case

**The evidence says:** Six controlled experiments, reviewed systematically in 2024, find ACH does not improve judgment quality and may harm it. The research community is converging, methodologically diverse, and peer-reviewed.

**The counter-evidence says:** All six experiments used short-tenure samples (mean experience 14 months in the Mandel et al. 2018 sample) and mock cases — conditions that may not capture how ACH operates across months of senior-analyst work. Heuer and Pherson argue that what experiments test is a thin operationalisation of ACH, not the procedure as experienced practitioners apply it. The technique's audit-trail value (analytic transparency, documented competing-hypothesis structure) is independent of whether the matrix improves probability-judgment accuracy. The Ard (2023) pragmatic rebuttal in *IJIC* — not engaged by the research document — argues practitioners see value in SATs even while doubting they substitute for expertise.

**Review findings:** The gap review identified this as a case where the document's counter-evidence section correctly describes the lab/field distinction but does not cite the most explicit published peer-reviewed defence (Ard 2023). The source review confirmed that the Mandel-Tetlock and Karvetski-Mandel findings verify accurately against accessible primary texts. The fact review found no errors in the experimental claims.

**Assessment:** The experimental case against ACH-as-accuracy-improver is solid. The case against ACH-as-audit-trail-discipline is not what the experiments test. The honest position distinguishes these: ACH does not appear to improve probability-judgment accuracy; it may still be worth doing as a transparency and competing-hypothesis-generation discipline even if it fails as a debiasing procedure. The synthesis carries this distinction forward.

---

### Finding: Post-Analytic Methods as the Proven Alternative

**The evidence says:** Coherentization plus aggregation (N=50) reduces MAE by 61% (Mandel et al. 2018, verified). GJP beat control by 35–72% (Good Judgment Project, IARPA ACE programme, reported). Post-analytic recalibration and small-group aggregation consistently outperform front-end technique in controlled studies.

**The counter-evidence says:** Forecasting tournaments measure a narrower skill than full intelligence analysis covers. The 61% figure is specific to a probability-judgment experimental paradigm with analyst trainees. Applying these results structurally to consulting intake post-session review is a plausible analogy, not a validated finding.

**Review findings:** Gap review item 8 explicitly flags this: "the 61% figure was measured in a probability-judgment experimental context, and the structural parallel to Sextant's post-session review is plausible but unvalidated at the consulting-intake domain level." The fact review (Claim 16) confirmed the 61% figure applies to N=50 aggregation, not 2–3 analysts — a Phase 3.5 correction applied in three places.

**Assessment:** The post-analytic direction is well-evidenced in the IC context. The structural analogy to Sextant's post-session review is credible and load-bearing for the project thesis, but it is an analogy. Do not report the 61% figure as if it applies directly to consulting intake.

---

## Actionable Takeaways

For the project's audience — senior engineers transitioning into agent-managed consulting work — the structured-analytic-techniques lens produces five actionable conclusions:

**1. Read Heuer Part III, skip Part II's procedural prescriptions.** Chapters 9–13 of *Psychology of Intelligence Analysis* (available free at the Internet Archive) are still the most efficient primer on the cognitive biases that distort analyst and consultant judgment. The ACH procedure in Chapter 8 is historically important but experimentally unsupported. The bias catalogue is the part worth internalising.

**2. The Key Assumptions Check reflex is worth adopting; the ACH matrix is not.** KAC requires no software, no adversarial team structure, and no scoring procedure. It requires only one discipline: before reasoning forward, surface and write down what you are assuming, who or what authorises each assumption, and what would change it. This is the SAT that translates directly into consulting intake without adaptation. It is also what Sextant's `assumption_record` field mechanises — so the discipline and the tooling are already aligned.

**3. Generate competing hypotheses before committing to any single interpretation.** ACH's matrix does not appear to improve accuracy. But the *habit* the matrix was designed to force — produce multiple plausible explanations before fixing on one, treat each piece of incoming information as evidence bearing on all of them — is independently sound and is the SAT tradition's most transferable cognitive contribution. In a live client conversation, this means holding two or three interpretations of an ambiguous statement simultaneously rather than collapsing to the first one that seems adequate.

**4. The leverage in post-session review is higher than the leverage in real-time procedure.** Ferrari et al. (2018, cited in Sextant Discovery PROGRAM.md) find that only 32% of detectable ambiguities surface during live sessions. Mandel et al.'s post-analytic methods (recalibration, aggregation) produce large accuracy gains in IC contexts. For consulting intake, the structural implication is: invest more in the post-session ambiguity review and the assumption-record discipline than in perfecting real-time elicitation procedures.

**5. Distinguish what is institutionally adopted from what is empirically supported.** SATs are mandated, trained, and commercially marketed. The peer-reviewed literature from 2018 onward has progressively dismantled their experimental case. This gap — between adoption and evidence — is visible and worth naming to consulting clients who ask why you are not using the intelligence-community playbook verbatim.

---

## Evidence Quality Assessment

**Strongest evidence areas:**
- The ACH experimental critique: Mandel & Tetlock 2018 (*Frontiers in Psychology*) is open-access, verified verbatim; Mandel, Karvetski & Dhami 2018 is verified at the Penn SJDM mirror full text; Karvetski & Mandel 2020 is verified at Cambridge Core abstract level. The Wilcox & Mandel 2024 systematic review is reported but its abstract is accurately reconstructed from multiple sources.
- The Sextant Discovery mapping: Sextant PROGRAM.md is a local verified primary source. The KAC functional parallel is the synthesis section's most directly applicable finding.
- The cognitive-bias core of Heuer 1999: the four-part structure and chapter breakdown are verified at the Internet Archive; the diagnostic content is corroborated across multiple independent reproductions.

**Weakest evidence areas:**
- Heuer's prescriptive claims (ACH procedure) rest on the all.net Chapter 8 mirror, secondary paraphrases, and the CIA primary that returned HTTP 403 in this research environment. The substance is well-attested; specific verbatim text requires institutional-access verification.
- Practitioner adoption evidence (Marrin 2007, Coulthart 2016) is self-report and potentially subject to social-desirability bias; both are single-agency studies from a period that predates the post-2018 critical literature.
- The RAND 2017 institutional output-comparison (RR1408) is absent from the research document and is an unaddressed gap. It represents the best available non-lab pro-SAT dataset.

**What we don't know:**
- Whether AI/LLM-orchestrated ACH (post-session, with an agent running the matrix) changes the time-pressure cost-benefit calculus. This is the most load-bearing unaddressed question for the project thesis: if an agent can execute ACH post-session, the "too cumbersome in real time" objection dissolves. No research was conducted on this.
- Whether SATs other than ACH have differential empirical support — the gap review flags brainstorming and devil's advocacy as possibly supported. Coulthart 2017 (*IJIC*) is the relevant source; it was not consulted.
- Whether the Mandel-Tetlock lab findings translate to consulting intake contexts with experienced practitioners across multi-week engagements.

---

## Sources of Uncertainty

**The lab/field translation problem** is the central uncertainty of this entire lens. The experimental critique of ACH is conducted on short-tenure samples with mock cases and time-limited tasks. The practitioner case for ACH is experiential, qualitative, and untranslated into controlled conditions. Neither side of the debate has resolved this tension; the synthesis cannot resolve it either. The prudent working position is: the matrix procedure is not experimentally validated; the habits the matrix was designed to instil (explicit assumptions, competing hypotheses, disconfirmation weighting) may still have independent value.

**The CIA primary-source access gap** is a persistent structural limitation across all four Tradecraft lens documents. CIA static resources blocked automated fetch in this research environment. Heuer 1999's Chapter 8 verbatim text, the 2009 *Tradecraft Primer* taxonomy, and related institutional documents were reconstructed from secondary mirrors. The findings are well-attested; the primary-source verification gap is real and should be noted by any reader who proposes to cite specific Heuer verbatim language.

**The competing-hypothesis gap in Sextant's ambiguity model** is a genuine open design question, not just a research gap. If the three-state schema (resolved / deferred-blocked / assumption-record) cannot cleanly represent "partially resolved, multiple competing readings each with material evidentiary support," then the Sextant pipeline may prematurely collapse ambiguities that the SAT tradition would preserve as competing-hypothesis bundles through the analysis phase. This is a structural implication of the lens's findings and is worth carrying into the cross-domain synthesis.

**The LLM-assisted SAT question** is the gap that is most directly load-bearing for the project thesis and most completely absent from the research. The document's "skip the matrix" recommendation is conditioned on the assumption that the matrix is applied in real time by a human analyst under time pressure. If an LLM agent can run ACH post-session on structured intake notes — without time pressure and without the cognitive overhead the practitioner literature describes — the recommendation may need to be inverted. This question cannot be resolved from the current research corpus.
