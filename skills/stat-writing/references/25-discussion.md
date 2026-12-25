# Discussion / Conclusion guidance

## Goal
Close the loop: return to the motivation from the Introduction and clearly state what we learned.

## Minimum checklist
1. **Summary of contributions**: restate the 2–5 main contributions (in plain language).
2. **Answer the motivating question**: what is the key takeaway?
3. **Comparison to prior work** (brief): how does this differ/improve?
4. **Limitations**: be honest, specific (assumptions, data, computation, generality).
5. **Future work**: realistic next steps.
6. **Practical implications**: if applied, what should practitioners do?

## Strong closing paragraph template
- “We developed … to address … Under … we show … In simulations and an application to … we find … The method is most useful when …”

## What good Discussion writing looks like

The checklist above says what a Discussion must contain. This section says how to
judge one, and which direction to move when it falls short.

### Three tests to apply before changing anything

**The answer test.** Does the first paragraph answer the question the Introduction
posed? A Discussion that opens by restating the method has not answered anything, and
the direction of the fix is to move the answer to the front.

**The limitation test.** Point to a sentence for each assumption, dataset and
computation limit the reader should know about. A Discussion with no limitation is a
finding, and the fix is to state the limits specifically rather than to add a general
caveat.

**The reach test.** Does the last paragraph say what the reader should remember, or
does it list future work? The direction of the fix is to end with the take-home
message and to move the future work earlier.

### Why the order matters

Answer, then comparison with prior work, then limitations, then implications. The
funnel is inverted: it starts from this paper's answer and widens to what the answer
means for the field. A limitation placed before the answer reads as a retreat.

### Judging each element

| Element | Good looks like | Failure signal | Direction of the fix |
|---|---|---|---|
| Opening answer | the main finding stated as the answer to the Introduction's question | the method restated, or the results listed | state the answer in the first sentence |
| Comparison with prior work | agreement, disagreement, and why | a list of papers with no comparison | say where the findings agree, where they differ, and what explains the difference |
| Limitations | specific, tied to assumptions, data and computation | a single general caveat | name each limit and the result it bounds |
| Implications | what a practitioner should do differently | restated results | say what changes for the reader |
| Future work | realistic next steps, placed before the close | a list that ends the section | move it up and end on the take-home message |

### Field-specific expectations

**Statistics, theory and methods papers.** State what the theory settles and what it
does not. Name the regime the results cover, and say where the method should not be
used.

**Statistics and biostatistics, applied papers.** Interpret in the clinical or
scientific context, compare with the evidence base rather than with a single study,
and state the generalizability limit. Avoid a verdict on a threshold.

**Econometrics.** Say what the identification assumption buys and what it costs, and
state the external validity limit explicitly.

### What a Discussion must not do

- **Open by restating the method.**
- **Repeat the Results.** Refer to findings briefly; do not restate the numbers.
- **Introduce a result that was not shown.**
- **Overclaim.** “Guaranteed”, “solves”, “always” and “first” claim more than a study
  can support. Flag them as content notes for the author rather than editing them
  silently.
- **End with a future-work list.** The take-home message belongs last.

### Self-check for a Discussion

1. Does the first sentence answer the question the Introduction posed?
2. Is the comparison with prior work a comparison rather than a list?
3. Is each limitation specific, and tied to the result it bounds?
4. Does the section say where the method should not be used?
5. Is every claim here supported by a result shown earlier?
6. Are overclaims flagged rather than silently edited?
7. Does the last paragraph state what the reader should remember?

### Further reading

The sources behind this section, with a one-line note on what each establishes, are
collected in `references/34-discussion-reading.md`.

## Don’ts
- Do not introduce entirely new results that were not shown earlier.
- Do not overclaim (“guaranteed”, “solves all”).

## Output format
Return a LaTeX-ready Discussion/Conclusion section with clear paragraphing.
