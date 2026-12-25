# Simulation study guidance (ADEMP)

Simulation sections are often where statistical papers fail: too many scenarios, unclear goals, or tables with no narrative.

Use **ADEMP** to structure the section:
- **A**im
- **D**ata generating mechanism
- **E**stimand
- **M**ethods compared
- **P**erformance measures

## ADEMP checklist
### Aim
- What do you want to learn? (robustness, finite-sample bias, CI coverage, power, runtime, etc.)

### Data generating mechanism
- Describe the generative model in words (and optionally compact notation).
- Give the parameter values, distributions, sample sizes, correlation structures, and missingness mechanisms.
- Keep scenarios limited and motivated.

### Estimand
- Define the target parameter for the simulation.
- If multiple estimands, say why.

### Methods
- List methods compared (baseline + competitors + your method).
- Make sure each is implemented fairly and tuned appropriately.

### Performance measures
- Bias, RMSE/MSE, coverage, type I error, power, interval width, runtime.
- Report Monte Carlo error where feasible (or at least number of replicates).

## Reporting tips
- State the number of Monte Carlo replications and any random seed policy.
- Use tables/figures, but also include narrative: highlight *the main pattern*.
- Don’t bury the key message in a 20×20 table.

## What good simulation writing looks like

The ADEMP checklist says what a simulation section must contain. This section says
how to judge one, and which direction to move when it falls short.

### Three tests to apply before changing anything

**The aim test.** State in one sentence what the simulation is for. A simulation
with no aim is a table of numbers, and the fix is to write the aim, not to add
scenarios.

**The fairness test.** For each competing method, ask whether it is implemented and
tuned as its own authors would tune it. An unfairly tuned competitor is a finding,
and the direction of the fix is to give the competitor its own tuning, or to say
explicitly why it cannot have one.

**The uncertainty test.** Is Monte Carlo uncertainty reported? Morris, White and
Crowther (2019) note that few reports acknowledge that a Monte Carlo procedure
returns different results on a different set of random numbers, and that failing to
report measures of uncertainty would be unacceptable in medical research. The fix is
to report the number of replications and, where feasible, a Monte Carlo standard
error for each performance measure.

### Why ADEMP is in that order

Aim, then data-generating mechanism, then estimand, then methods, then performance
measures. Each step is only intelligible once the previous one is fixed. A
data-generating mechanism is meaningless until the aim says what is being learned, and
a performance measure is meaningless until the estimand says what is being measured.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Aim | one sentence saying what is being learned | a list of scenarios with no question | write the aim and cut the scenarios that do not serve it |
| Data-generating mechanism | parameters, distributions, sample sizes, dependence and missingness all given | “data were generated from a normal model” with no parameters | give every parameter value and the structure of the dependence |
| Estimand | the target parameter named, and why if there is more than one | a performance measure with no target | name the target before the measure |
| Methods compared | baseline, main competitors and the proposed method, each implemented fairly | a competitor that is not tuned, or a missing baseline | add the baseline, or tune the competitor and say how |
| Performance measures | bias, RMSE, coverage, size, power, width, runtime, with Monte Carlo uncertainty | a point estimate with no standard error | add the number of replications and a Monte Carlo standard error |
| Presentation | the main pattern stated in prose, supported by a table or figure | a large table that the reader must interpret unaided | state the pattern first, then cite the table |

### Field-specific expectations

**Statistics, theory and methods papers.** The simulation should probe either the
regime where the theory does not apply or the regime where the method is claimed to
work. Scenarios should be motivated by the theory, and the number kept small enough
that each one answers a question.

**Statistics and biostatistics, applied papers.** Scenarios should be motivated by
the application, so that the data-generating mechanism resembles the data the method
will meet. Report the number of replications, the seed policy and Monte Carlo
uncertainty.

**Econometrics.** The simulation should probe the identification assumption, not only
the estimator. A design that is identified in the simulation but not in the
application teaches nothing about the application.

### What a simulation section must not do

- **Add scenarios instead of writing the aim.**
- **Bury the message in a large table.** State the main pattern and let the table
  support it.
- **Compare against a strawman.** A competitor that is not tuned as its authors would
  tune it is not a comparison.
- **Report a point estimate with no Monte Carlo uncertainty.**
- **Claim generality from a narrow design.** State the regimes the scenarios cover and
  the ones they do not.

### Self-check for a simulation section

1. Is the aim stated in one sentence?
2. Is every parameter of the data-generating mechanism given?
3. Is the estimand named before the performance measure?
4. Is each competitor implemented and tuned as its own authors would?
5. Is the number of replications stated, with a seed policy?
6. Is Monte Carlo uncertainty reported for each performance measure?
7. Does the prose state the main pattern, or does it point at the table?
8. Does the section say which regimes the scenarios do not cover?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/29-simulation-reading.md`.

## Common reviewer complaints
- “Unrealistic simulations.” → Motivate scenarios based on the application.
- “Too many scenarios, no story.” → Reduce and add narrative.
- “No competitors.” → Include the main baselines.

## Output format hints
- Use a short subsection structure: Setup → Results → Summary.
- Reference key tables/figures explicitly in the text.
