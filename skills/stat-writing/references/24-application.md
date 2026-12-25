# Application / Results section guidance

## Goal
Tell the reader what the data analysis shows and how it answers the substantive question.

## Minimum checklist
1. Restate the analysis goal and how the methods connect to it.
2. Describe preprocessing / model fitting choices (briefly, with pointers to Methods).
3. Present results via a small number of well-designed tables/figures.
4. For each table/figure:
   - explicitly refer to it in the text,
   - summarise the *main trend* (do not just say “see Table 1”),
   - interpret the results in the domain context.
5. Include sensitivity checks if appropriate.

## Figure/table integration rules
- Every figure/table should be **mentioned and contextualised** in the text.
- Captions should be reasonably self-contained.
- Use non-breaking spaces: `Figure~\ref{fig:...}`.

## What good Application writing looks like

The checklist above says what an Application section must contain. This section says
how to judge one, and which direction to move when it falls short.

### Three tests to apply before changing anything

**The finding test.** For each table or figure, is there a sentence that states what
it shows? “See Table 3” is not a finding. The direction of the fix is to write the
finding first and then cite the table.

**The interpretation test.** Does the section interpret, or only report? A number with
no sentence saying what it means in the domain is a finding, and the fix is to add
the interpretation rather than more numbers.

**The scope test.** Does the language match the question type identified in the
Introduction? A causal verb attached to an associational result is a finding. When
the mismatch changes what the paper claims, it is a content note for the author rather
than a wording fix.

### Why the order matters

Analysis goal, then preprocessing and fitting choices, then the results, then the
sensitivity checks. The reader needs the goal before the numbers, and the sensitivity
checks only make sense after the main result.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Analysis goal restated | one sentence linking the analysis to the substantive question | the section opens with a table | restate the goal before the first number |
| Preprocessing and fitting choices | brief, with pointers to Methods | a second Methods section | keep what the reader needs to follow the results, point to Methods for the rest |
| Tables and figures | few, well designed, each cited in the text | a table cited only as “see Table 1” | state the finding, then cite the table |
| Interpretation in context | the magnitude read in the units of the outcome | the sign and the significance reported, the magnitude ignored | say what the estimate means in the domain |
| Sensitivity checks | pre-specified, reported whether or not they agree | a robustness check that appears only in the supplement | report it in the text, including when it disagrees |

### Field-specific expectations

**Statistics, theory and methods papers.** The application illustrates the method; it
is not the evidence for it. Say what the application is meant to show, and keep the
interpretation at the level the design supports.

**Statistics and biostatistics, applied papers.** Report the effect with its
uncertainty and interpret it in the clinical or scientific context. Do not report a
verdict on a threshold. Amrhein, Greenland and McShane (2019) report that around half
of surveyed articles read a non-significant result as no effect, and the ASA
statement warns against substituting an index for scientific reasoning.

**Econometrics.** Report the estimate, the standard error, the clustering level and
the sample size in the same place. Then interpret the magnitude in the units of the
outcome, not only the sign and the significance.

### What an Application section must not do

- **Read the table aloud.** State the finding, then cite the table.
- **Interpret a number the design cannot support.**
- **Introduce an analysis that Methods did not describe.** If it is new, it belongs in
  Methods.
- **Let a figure stand without a caption a reader can follow alone.**
- **Report significance as the finding.** The finding is the effect and its
  uncertainty.

### Self-check for an Application section

1. Does every table and figure have a sentence stating what it shows?
2. Is the main trend stated in prose before the table is cited?
3. Is each estimate interpreted in the units of the outcome?
4. Does the language match the question type from the Introduction?
5. Is every analysis in this section described in Methods?
6. Are the sensitivity checks reported, including the ones that disagree?
7. Can a reader follow each caption without reading the body?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/33-application-reading.md`.

## Common pitfalls
- Dumping results without narrative.
- Over-interpreting noisy effects.
- Using a table where a plot would communicate better (or vice versa).

## Output format hints
- Prefer a “big-picture then details” flow.
- If venue is applied: focus on interpretation, not derivations.
