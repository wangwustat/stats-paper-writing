# Data section guidance

## Goal
Describe the data well enough that a reader understands:
- where the data came from,
- what population/time period it covers,
- what variables/outcomes are used,
- what preprocessing was done,
- and why the data are appropriate for the research question.

## Minimum contents checklist
1. **Source**: dataset name, owner, collection mechanism.
2. **Units and sample size**: number of subjects/rows/events, inclusion/exclusion criteria.
3. **Time/space coverage**: dates, geography, follow-up time.
4. **Outcomes and covariates**: define key variables.
5. **Missingness and filtering**: how much missing data, how handled.
6. **Ethics**: IRB/consent/de-identification if relevant.
7. **Exploratory summary**: key summary stats/plots that motivate the modeling.

## Writing tips
- Use **past tense** for data collection (what you did), present tense for general facts.
- Prefer a small number of informative figures/tables over long prose lists.
- If you transform variables, state the transformation and rationale.

## What good Data writing looks like

The checklist above says what a Data section must contain. This section says how to
judge one, and which direction to move when it falls short.

### Three tests to apply before changing anything

**The provenance test.** Could a reader locate the exact data the analysis used?
Naming a dataset is not the same as naming the extract. When the source is named but
the extract is not, the direction of the fix is to name the version, the extract and
the access date.

**The variable test.** For each variable that enters the analysis, point to the
sentence that defines it. An undefined variable is a finding, and the direction of
the fix is to define it here rather than in the analysis section, so that the reader
checks it once.

**The exclusion test.** For each exclusion, is the reason stated? “We dropped
observations with missing covariates” states the action but not the reason. The fix
is to state the reason and what the exclusion does to the target population.

### Why the order matters

Source, then units and sample size, then coverage, then variables, then missingness
and filtering, then ethics, then the exploratory summary. Each step narrows what the
reader must hold. A variable definition is not checkable until the unit is fixed, and
a filter is not checkable until the reader knows what was filtered.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Source | dataset, owner, collection mechanism, version or extract, access date | a name with no version or extract | name the extract, the version and the access date |
| Units and sample size | the unit of observation, the count, and the inclusion criteria | a total with no unit, or criteria implied by a later filter | state the unit, the count at each stage, and the criteria |
| Coverage | dates, geography, follow-up time | “recent data” with no period | give the period and the geographic or institutional scope |
| Variables | each analysis variable defined, with its scale and its transformation | a variable named in the analysis but never defined | define it here, with the transformation and its rationale |
| Missingness and filtering | how much is missing, how it was handled, and the assumption behind the handling | “missing values were removed” with no count | give the amount, the mechanism assumed, and the consequence |
| Ethics | approval, consent, de-identification where relevant | silence where human subjects are involved | state the approval and the consent basis |
| Exploratory summary | a few summaries that motivate the model | a long list of descriptive statistics with no purpose | keep the summaries that motivate the model, drop the rest |

### Field-specific expectations

**Statistics, theory and methods papers.** The data section is often short, or folded
into the application section. It must still carry the source, the sample size, and
any transformation that changes the estimand.

**Statistics and biostatistics, applied papers.** Name the study design, the target
population, the eligibility criteria, the outcome and exposure definitions, the
analysis population, and the ethics approval. Follow the reporting guideline that
matches the design. CONSORT and STROBE are reporting guidelines: they say what to
report, not what to do, and neither is an instrument for judging the quality of a
study.

**Econometrics.** State the sample construction with every exclusion and its reason,
the variable definitions, the unit of observation, and the level at which the data
vary. The AEA data and code availability policy requires a data availability
statement covering provenance, and metadata giving each variable a meaningful name.

### What a Data section must not do

- **Argue.** Whether the data are appropriate belongs in the Introduction or the
  Discussion.
- **Hide an exclusion.** An unstated exclusion is a finding, not a style issue.
- **Define a variable in the analysis section.** Definitions belong here.
- **Report results.** Summary statistics that motivate the model are fine; findings
  are not.
- **Invent detail.** When a detail is unknown, mark it and ask the author.

### Self-check for a Data section

1. Could a reader locate the exact extract the analysis used?
2. Is every analysis variable defined here, with its scale and transformation?
3. Is every exclusion stated with its reason and its consequence?
4. Is the unit of observation named, with counts at each stage?
5. Is the amount of missingness given, with the assumption behind the handling?
6. Is the ethics basis stated where human subjects are involved?
7. Do the summary statistics motivate the model, or merely fill space?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/28-data-reading.md`.

## Output format hints (LaTeX)
- Use `\subsection{Data}` (or template section).
- Reference figures/tables in text (e.g., `Figure~\ref{fig:eda}`).

## Placeholders (if info missing)
If some details are unknown, insert:
- `\todo{report sample size}`
- `\todo{describe inclusion criteria}`

Never invent data details.
