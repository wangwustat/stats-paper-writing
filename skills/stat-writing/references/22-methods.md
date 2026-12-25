# Methods section guidance

## Goal
A strong Methods section lets a reader understand **what is being estimated**, **under what assumptions**, **how it is estimated**, and **how uncertainty is quantified**.

## Principle: intuition before notation
Start with a plain-language overview (what the method does, what problem it solves) before introducing full notation.

## Minimum elements checklist
1. **Problem setup & estimand**
   - Define the target quantity (estimand) in words.
2. **Assumptions**
   - State modeling or identification assumptions explicitly.
3. **Notation**
   - Define symbols once, keep consistent.
4. **Model / procedure**
   - Specify the model or algorithm steps.
5. **Inference / uncertainty**
   - Standard errors, confidence intervals, tests, or posterior summaries.
6. **Tuning / implementation details**
   - Only what is necessary to reproduce.

## Suggested paragraph outline
1. High-level method summary.
2. Notation and data structure.
3. Model/estimand.
4. Estimation procedure.
5. Uncertainty + inference.
6. Practical notes (computation, hyperparameters, diagnostics).

## Writing tips
- Keep each paragraph focused on one idea.
- If you introduce new notation, define it immediately.
- If you compare to existing methods, explicitly state what differs.

## What good Methods writing looks like

The checklist above says what a Methods section must contain. This section says how
to judge one, and which direction to move when it falls short. Use it to decide what
to change, not only to check what is present.

### Three tests to apply before changing anything

**The rebuild test.** Cover the Methods section and ask whether a competent reader
could re-implement the procedure from the text alone. Every gap is a finding. The
direction of the fix is always towards explicitness: display the criterion instead
of describing it, state the tie-breaking rule, name the software and its version,
give the recursion rather than its name.

**The assumption test.** For each result the paper claims, point to the sentence
that states the assumption it depends on. When no such sentence exists, decide which
of two things is true. If the assumption holds but was never written, the fix is to
write it. If the claim genuinely depends on an unstated assumption, that is a content
note for the author, not a wording fix.

**The regime test.** Ask whether the section says where the method is meant to work
and where it is not. A method described without its regime reads as universally
valid, which is almost never true. The fix is to state the regime in the same
paragraph as the method, not to defer it to a theory section or a discussion.

### The order that makes a section readable

Each step is only intelligible once the previous one is fixed. A reader cannot judge
an estimator without knowing what it estimates, and cannot judge an algorithm without
the criterion it minimises.

1. Estimand, in words.
2. Assumptions, labelled so that later results can refer to them.
3. Notation.
4. Criterion or model, displayed.
5. Algorithm or estimator.
6. Uncertainty.
7. Practical notes.

When the order is broken, the fix is to move material, not to add transitions.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Estimand | stated in words that do not depend on the model | “we estimate $\theta$” and nothing more | say what the quantity means in the substantive setting |
| Assumptions | numbered, checkable, each tied to the result that needs it | scattered prose, unlabelled, or implied by a formula | list them, label them, and name the result each one supports |
| Notation | each symbol defined once, at first use, with no collision | a symbol reused for a second meaning, or defined late | define at first use; rename the less important of two colliding symbols |
| Criterion or model | displayed, with every term named | described in prose, or a term left unnamed | display it and name each term in one sentence |
| Algorithm | steps a reader could execute, with complexity and tie rules | “we solve this by dynamic programming” | give the recursion, the cost per step, and the tie rule |
| Uncertainty | the method named, with the assumption it needs | “standard errors are reported” | name the estimator and state the assumption it relies on |
| Practical notes | only what is needed to reproduce | timings and trivia with no bearing on reproduction | keep what a replicator needs; move the rest to a supplement |

### Field-specific expectations

**Statistics, theory and methods papers.** The section states the criterion, the
algorithm and the regime. Proofs belong in the supplement, but the assumption labels
are introduced here so that the theory section can refer to them. The estimator must
be defined precisely enough to be implemented, and the computational cost stated.

**Statistics and biostatistics, applied papers.** The section carries the analysis
plan, because design includes the specification of the primary analysis plan
(Rubin, 2008). Name the analysis population, the outcome, the handling of missing
data together with the assumption it rests on, the multiplicity adjustment, and the
software with versions. Follow the reporting guideline that matches the design.
CONSORT for randomised trials and STROBE for observational studies are reporting
guidelines: they say what to report, not what to do, and neither is an instrument
for judging the quality of a study.

**Econometrics.** The section states the identification strategy and the assumption
that makes the variation valid, the sample construction with the exclusions and their
reasons, the variable definitions, the estimator, and the level at which standard
errors are clustered. The AEA data and code availability policy requires the data,
the code and the details of the computations sufficient to permit replication, which
is why data provenance and variable documentation belong here or in the data section.

### What a Methods section must not do

- **Advertise.** Describe, do not sell. “Our method is powerful and flexible” is not a
  method.
- **Claim guarantees.** Those belong in a theory section, with their conditions.
- **Hide an assumption inside a formula.** A formula that only works under an
  assumption needs a sentence stating the assumption.
- **Report results.** Findings belong in Results; the Methods section says how they
  were produced.
- **Cite instead of describing.** “We use the method of X” is enough only when the
  method is standard and used unmodified. Otherwise say what differs.

### Self-check for a Methods section

1. Could a reader re-implement the procedure from this section alone?
2. Can each claimed result be traced to the sentence that states its assumption?
3. Does the section say where the method works and where it does not?
4. Is the estimand stated in words, before the estimator?
5. Is every symbol defined once, at first use, without collision?
6. Is the criterion displayed and its terms named?
7. Are the algorithm steps, the cost and the tie rules stated?
8. Is the method of quantifying uncertainty named, with its assumption?
9. Are the software and versions given where reproduction depends on them?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/27-methods-reading.md`.

## Output format tips (LaTeX)
- Use `\subsection{Method}` etc.
- Put long derivations in an appendix.

## Placeholders
- `\todo{define estimand}`
- `\todo{state assumptions}`
- `\todo{add algorithm pseudo-code}`

Never invent theoretical guarantees.
