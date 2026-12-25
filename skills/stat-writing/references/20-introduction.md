# Introduction guidance

## Core job of the Introduction
A strong Introduction should answer (explicitly or implicitly):
1) **Why does this matter?**
2) **What has already been done?**
3) **What is new here?**

Then it should end with a **roadmap**.

## Recommended structure (5–8 paragraphs)
1. **Context + importance**: broad to narrow.
2. **Problem statement**: what is hard/unsolved.
3–4. **Related work** grouped by theme (not a laundry list).
5. **Gap/limitation** in existing work.
6. **Contributions**: make them explicit (often as bullet-like sentences embedded in text).
7. **Roadmap**: one sentence per major section.

## How to write contributions clearly
Write 3–6 contributions, each starting with a verb:
- “We propose …”
- “We establish …”
- “We provide …”
- “We demonstrate …”

Avoid vague claims like “We improve performance” without specifying **relative to what** and **how**.

## Literature framing tips
- Group prior work by approach/assumptions/application.
- Explain relationships: “X handles … but assumes …; Y relaxes … but …”
- Cite **old + recent** work to show awareness.

## What a good Introduction looks like in statistics, biostatistics and econometrics

The funnel above is common to all three fields. What differs is **what the reader
expects to find**, **how early**, and **how much of the result the Introduction
carries**. A generic funnel that omits the field's own requirements reads as a
computer-science Introduction with a statistics example attached.

### Two requirements shared by all three fields

**Name the estimand in words, outside the model.** An Introduction that says only
“we propose a new estimator” leaves the reader unable to tell what the estimator
estimates. State the target quantity in terms that do not depend on the model, and
name the assumptions that connect it to the data. Lundberg, Johnson and Stewart
(2021) separate three steps: a theoretical estimand tied to the substantive
question, an empirical estimand that is informative about it under stated
identification assumptions, and an estimation strategy. The Introduction should
carry at least the first two. In a clinical-trial setting the ICH E9(R1) addendum
makes the same demand concrete: an estimand is specified by the treatment, the
population, the variable, the population-level summary and the strategies for
intercurrent events, and the analysis must be aligned to it.

**Make the question type identifiable in one sentence.** Leek and Peng (2015)
distinguish descriptive, exploratory, inferential, predictive, causal and
mechanistic questions, and report that mistaking the type is the most frequent
failure in data analysis. The type decides what evidence would answer the question
and what language is legitimate, so a reader who cannot tell the type will misread
the results. Write the type into the problem statement, and keep the verb
consistent with it later: “is associated with” for an inferential question, “would
change” only for a causal one.

### Open with the problem, not the method

Box (1976) describes science as a motivated iteration between theory and practice,
and observes that major advances in statistics have come from that iteration rather
than from technique alone. An Introduction that opens with the estimator and works
backwards to a motivation reads as a solution looking for a problem. Open with the
problem, state the estimand, then the method.

### Four tests to apply before changing anything

**The first-sentence test.** Read only the first sentence of each paragraph. Does the
argument survive? When it does not, the topic sentences state topics rather than
conclusions. The direction of the fix is to rewrite each first sentence as the
paragraph's conclusion.

**The gap test.** Point to the sentence that states what existing work cannot do. When
no such sentence exists, decide which of two things is true. If the gap is real but
was never written, the fix is to write it as a declarative statement. If the paper's
claim has no gap behind it, that is a content note for the author, not a wording fix.

**The novelty test.** State in one sentence what is new here, relative to the closest
prior work. When the closest prior work carries no limitation sentence, the
contribution reads as incremental. The direction of the fix is to write that
limitation with its technical reason, not to strengthen the contribution claim.

**The stranger test.** Can a reader outside the subfield follow the first paragraph? A
first paragraph built on acronyms and field jargon fails, and the fix is to start two
or three levels narrower and move the jargon down.

### Why the order matters

The structure listed above is not arbitrary. Each step is only intelligible once the
previous one is fixed, because a reader cannot judge a gap without the problem, and
cannot judge a contribution without the gap. When the order is broken, the fix is to
move material, not to add transitions.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Context and importance | broad to narrow, ending at the paper's own problem | opens on the field rather than the problem; acronyms in the first paragraph | start two or three levels down; delete sentences that would fit any paper in the field |
| Problem statement | the hard part named, with why it is hard | “this is an important problem” with no difficulty | name the difficulty, not the importance |
| Related work | grouped by approach or assumption, each group with a limitation | a list of papers; a claim whose scope is ambiguous | group by theme, give each group a limitation sentence, scope each claim to one method |
| Gap | a declarative statement of what existing work cannot do, with the technical reason | a rhetorical question; a novelty claim (“no one has studied X”) | rewrite as a limitation of existing work and state its consequence |
| Contributions | three to six verb-led sentences in an embedded paragraph, each tied to evidence | vague claims (“we improve performance”); an itemized list in a statistics journal | name what it is relative to and how; convert the list into a paragraph |
| Thesis | the paper's one-sentence claim appears here | the thesis appears only in the Discussion | move it forward, together with the result that depends on it |
| Roadmap | one sentence per section, saying what it establishes | “Section 3 studies X” | name the result each section settles |

### Field-specific expectations

**Statistics, theory and methods papers.**
- Open with the **statistical problem**, not the estimator.
- State the **regime**: what is observed, what is assumed about the design, and what
  is known about the parameter.
- Name the **closest existing method** and the specific assumption it makes that
  fails here. A limitation sentence needs the phenomenon, the technical reason and
  the consequence.
- State the **main result as a claim with its conditions** (“under X, the estimator
  achieves Y”), not as an activity (“we study the problem”).
- Say what the paper **does not cover**.
- Keep it short. Theory journals expect one to three paragraphs; a methods journal
  accepts more.

**Statistics and biostatistics, applied papers.**
- Open with the **scientific question and the study design**. Rubin (2008) defines
  design as everything done before seeing outcome data, including the specification
  of the primary analysis plan, so the design and the plan belong in the
  Introduction rather than being deferred to Methods.
- Name the **target population** and the limit of generalizability.
- State the **estimand in the design's terms**; for a trial, name the population,
  the variable and the summary, and say how intercurrent events are handled.
- Give the **analysis plan in one sentence**. Details belong in Methods.
- Report the **main finding as an effect with its uncertainty**, not as a verdict on
  a threshold. The ASA statement on p-values (Wasserstein and Lazar, 2016) puts it
  directly: no single index should substitute for scientific reasoning.
- Use the vocabulary of the relevant **reporting standard**, so that the design is
  recognisable to a reader of that literature.

**Econometrics.**
- Open with the **economic question and a puzzle**, not with the technique.
- State the **research question in one sentence**, early enough that a reader can
  find it.
- State the **identification strategy**: what variation identifies the parameter, and
  the assumption that makes the variation valid. Angrist and Pischke (2010) argue
  that the quality of the research design, rather than the sophistication of the
  estimator, has driven the improvement in empirical credibility. They also record
  the standing criticism that design-driven work risks “good answers instead of good
  questions”, which is an Introduction-level problem: the question must be stated
  before the design.
- **Report the main results in the Introduction.** Field practice in top applied
  journals devotes a substantial share of the Introduction to results, often a
  quarter to a third of its length, so that a reader can cite the paper after
  reading only the Introduction.
- Put the **bulk of the literature discussion late**. Describe the related papers
  enough that the reader understands the contrast; do not survey.
- Write for a **dual audience**. The first paragraph must be readable by a reader
  outside the subfield, and the Introduction must not withhold the finding.

### What each field expects to find

| Element | Theory/methods statistics | Applied statistics and biostatistics | Econometrics |
|---|---|---|---|
| Substantive or statistical problem | first paragraph | first paragraph | first paragraph |
| Estimand in words | required | required, in the design's terms | required, as the parameter of interest |
| Question type | required | required | required |
| Design or identification strategy | the assumed regime | the study design and analysis plan | the variation and the assumption |
| Closest prior method and its limitation | required | required | required, with the contrast spelled out |
| Main result | as a claim with conditions | as an effect with uncertainty | reported in the Introduction, often at length |
| Literature discussion | grouped by theme, mid-Introduction | grouped by theme | mostly late |
| Roadmap | required | required | required |

### What an Introduction must not do

- **Survey.** Group and contrast; do not list.
- **Ask the reader to supply the claim.** A rhetorical question is not a gap
  statement.
- **Claim novelty.** “No one has studied X” invites one counterexample; a limitation
  of existing work does not.
- **Advertise.** “Our method is powerful and general” is not a contribution.
- **Withhold the finding.** An Introduction that hides the main result makes the
  reader work for it.
- **Repeat the abstract.** The Introduction sets up the argument; it is not a second
  abstract.
- **Carry mechanism.** The intuition and the claim belong here; the recursion and the
  iteration belong in Methods.

### Self-check for an Introduction

1. Do the first sentences alone carry the argument?
2. Can a reader outside the subfield follow the first paragraph?
3. Is the estimand stated in words that do not depend on the model?
4. Is the question type identifiable, and does the verb match it?
5. Is the design or the identification strategy named before the estimator?
6. Does the closest prior method get a limitation sentence with a technical reason?
7. Is the main result stated as a claim with its conditions, or as an effect with its
   uncertainty?
8. Does the gap describe a limitation of existing work rather than a claim of novelty?
9. Does the roadmap say what each section establishes rather than what it contains?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/26-introduction-reading.md`.

## Roadmap template (LaTeX-ready)
A common final paragraph:

> “Section~\ref{sec:data} describes the data … Section~\ref{sec:methods} presents the methodology … Section~\ref{sec:sim} reports simulations … Section~\ref{sec:disc} concludes.”

## Common reviewer complaints (and fixes)
- **“No clear contribution.”** → Add an explicit contributions paragraph.
- **“Motivation unclear.”** → Strengthen the importance + gap paragraphs.
- **“Related work is a list.”** → Reorganize by themes and contrast approaches.
- **“No roadmap.”** → Add a roadmap paragraph.

## Output expectations
If rewriting:
- Provide a short bullet “what changed” summary.
- Return the revised Introduction in LaTeX.
