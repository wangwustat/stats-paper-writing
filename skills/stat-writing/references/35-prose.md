# Prose and style guidance

## Why this file exists

Section guides say what a Methods or a Discussion section must contain. This file
says how to write the prose inside any section, at every scale from a single word to
a whole section. It absorbs what used to be split across a general-style file and an
English-pitfalls file, so that a rule about word choice, sentence shape, paragraph
structure, notation or tense is stated once, here.

## Five tests to apply before changing anything

Each test names a failure and the direction of the fix.

1. **The topic-position test.** Copy the first six words of every sentence and read
   only those. Do they form an argument? If they do not, a reader who skims is
   reading a different paper. The fix is to move the argument to the front of the
   sentence.
2. **The stress-position test.** For each sentence, ask what the reader takes away.
   The takeaway is whatever sits at syntactic closure. If that is not the sentence's
   claim, the fix is to move the claim to the end.
3. **The verb test.** Can the real action become a verb and the real actor become the
   subject? If the action is a noun, the verb is doing nothing, and the fix is to
   resurrect the verb.
4. **The old-to-new test.** Does each sentence begin with something the reader
   already has? A sentence that opens with new material forces the reader to
   re-orient, and the fix is to move the familiar material to the front.
5. **The one-point test.** Read the first and last sentence of a paragraph. Do they
   say the same thing? If not, the paragraph carries more than one point, and the fix
   is to split it rather than to add a transition.

## Part I — Words

### Rules

- Prefer the verb to the noun made from it. A sentence whose real action is a noun
  has a verb that carries no information.
- Make the main actor the subject of the sentence.
- Cut phrases that carry no information.
- Cut modifiers that repeat what the noun or verb already says.
- Do not open with an empty subject. “There are several studies that have shown” is
  “Several studies have shown”.
- Keep one term per concept. Varying a synonym makes the reader ask whether a new
  category has been introduced. In a Methods section, repeating the term beats
  varying it.
- Use the field's standard term rather than a paraphrase of it.
- Break up a long noun stack. “High-dimensional sparse penalized regression
  estimator” is a stack the reader must unpack before the sentence begins.

### Clutter lookup table

| Cluttered | Replace with |
|---|---|
| Due to the fact that | Because |
| In light of the fact that | Because / Since |
| A majority of | Most |
| A number of | Several |
| Give rise to | Cause |
| Have an effect on | Affect |
| In the event that | If |
| At the present time | Now / Currently |
| In order to | To |
| On the basis of | Based on |
| It is worth noting that | *(delete, then state the point)* |
| It is important to note that | *(delete)* |
| It is interesting to note that | *(delete)* |
| In terms of | *(rewrite to be specific)* |

Dead-weight openers to delete rather than replace: “As it is well known …”,
“It should be emphasized that …”, “It can be regarded that …”,
“As it has been shown …”, “It is noteworthy that …”.

Redundant modifiers to cut: “successful solutions” → “solutions”; “completely
eliminate” → “eliminate”; “future plans” → “plans”; “unexpected surprise” →
“surprise”; “currently underway” → “underway”.

Negative constructions become positive when one word says the same thing: “did not
consider” → “ignored”; “not important” → “unimportant”; “not the same” →
“different”. Keep the negation when the negation is the point, as in “the difference
was not significant”.

### Nominalization lookup table

| Noun form | Verb |
|---|---|
| Provides a review of | Reviews |
| Offers a confirmation of | Confirms |
| Shows a peak | Peaks |
| Obtains an estimate of | Estimates |
| Conducts an assessment of | Assesses |
| Provides a description of | Describes |
| Makes an adjustment to | Adjusts |
| Performs an analysis of | Analyzes |
| Achieves a reduction in | Reduces |

### The passive-voice boundary

Convert passive to active when it hides who did what. Spot the pattern, identify the
actor, and rebuild the sentence as subject–verb–object.

Do not convert mechanically. Passive stays when the actor is genuinely unknown or
irrelevant, when it is the standard phrasing of a Methods section, or when the object
genuinely deserves the emphasis.

## Part II — Sentences

- Put the information the reader already has at the front of the sentence.
- Put the new and important information at the end. The end is where the reader
  expects to find what the sentence is for.
- The stress position coincides with syntactic closure. A list announced as all that
  remains of the sentence occupies it, and each member of the list has its own.
- Do not bury the predicate. If more than about twelve words separate the subject
  from its main verb, restructure.
- One idea per sentence. A sentence that strings three ideas together with “and”,
  “but”, “whereas” or “which” loses its main point.
- Vary sentence length deliberately. Four or more consecutive sentences of nearly the
  same length and shape read as monotonous.
- A dangling modifier attaches to the subject that follows it. Move the phrase next
  to what it describes.
- Do not open with a bare “this” or “these”. Name the referent: “This limitation
  motivates …”.
- Prefer two complete sentences to a colon where the colon would skip the logical
  relation. Keep colons in captions and in mathematical displays, where they are
  conventional.

## Part III — Between sentences

- The stress position of one sentence becomes the topic position of the next. A
  paragraph is a chain, and a reader who loses the chain re-orients at every break.
- Use the five cohesion devices deliberately: reference, substitution, ellipsis,
  conjunction and lexical cohesion. Lexical cohesion is the strongest of them in a
  Methods section.
- Choose a connective that names the actual relation: contrast (however,
  nevertheless, instead, conversely), addition (moreover, furthermore, additionally),
  cause and effect (therefore, consequently, hence, accordingly), sequence (meanwhile,
  subsequently, finally, next).
- Delete a connective when the relation is already clear.
- Cohesive devices do not create coherence. A passage can repeat terms and use
  pronouns throughout and still read as incoherent, because the sentences do not
  share a semantic relation.

## Part IV — Paragraphs

- A paragraph makes one point.
- The first sentence states that point, not the topic. “Several lines of research
  address this problem” is a topic; “Existing methods fall into three groups” is a
  conclusion.
- The point sits in the paragraph's stress position, and the supporting sentences
  serve it.
- Move out any sentence that does not serve the point.
- Order the supporting sentences so that each begins with what the previous one
  ended with.
- Split a paragraph that carries two points. Merge two paragraphs that carry half a
  point each.
- A paragraph that opens with a transition and no topic sentence hides its point.

## Part V — Between paragraphs

- The first sentence of a paragraph picks up what the previous paragraph ended with.
- Once a section has narrowed, do not widen it again. A paragraph of general context
  arriving after the gap resets the reader's sense of scope.
- When the order is broken, move material rather than adding transitions.
- A piece of background that seems to belong after the narrowing usually belongs
  before it.

## English usage in statistical writing

### Tense

- **Present tense** for general statements and for the structure of the paper
  (“Section 2 describes …”).
- **Past tense** for what you did: data collection, experiments, simulations
  (“We collected …”, “We simulated …”).

### “significant”

Use “statistically significant” only when you mean statistical significance. When you
mean large or important, use substantial, pronounced, considerable or meaningful,
depending on the context.

### “data”

In many scientific styles “data” is treated as plural: “the data are …”, “these data
show …”.

### Acronyms

Define an acronym once, then reuse it. Do not create an acronym the target readers
will not recognize.

### Script check

`scripts/check_tex.py` flags “data is/was/has”, and “significant” without
“statistically” nearby.

## Notation hygiene

- Define each symbol once, at first use.
- Use consistent math mode for symbols and signs.
- Do not reuse a symbol for a second meaning. When a collision appears, rename the
  less important of the two uses.
- Put punctuation around displayed equations where the sentence continues past them.

## Figures and tables

- Prefer vector formats (`.pdf`, `.eps`) for line graphics.
- Reference every figure and table in the text and interpret it. “See Table 1” is a
  pointer, not an interpretation.
- Keep captions self-contained.
- Use `\ref`, never a manual number, in prose.

## Storyline discipline

A statistical paper should read as one argument:

- The Introduction defines the need and the gap.
- Methods answer the gap.
- Results demonstrate the evidence.
- The Discussion closes the loop and states the limitations.

Keep headings informative and specific, so that a reader scanning the section list can
tell what each section settles.

## Common annoyances to avoid

- Missing punctuation around displayed equations.
- Inconsistent notation for the same quantity.
- Manual figure or table numbering in prose instead of `\ref`.
- Unordered or redundant keywords.
- Missing line numbers in review drafts.
- No reproducibility supplement plan.

## Field notes

- In statistics, “data” takes a plural verb, and “significant” is reserved for
  statistical significance.
- In biostatistics, report an effect with its uncertainty rather than a verdict on a
  threshold.
- In econometrics, interpret the magnitude in the units of the outcome, not only the
  sign and the significance.

## What prose must not do

- **Manufacture flow with connectives.** Flow comes from old information meeting new
  information, not from “moreover” and “furthermore”.
- **Vary a term to avoid repetition.** In a Methods section a synonym makes the reader
  think a new concept has appeared.
- **Use a colon to skip a logical relation.**
- **Attach a modifier to the wrong subject.**
- **Hide who did what behind the passive**, unless the actor is genuinely irrelevant.
- **Sacrifice precision for sentence-length variety.**

## Self-check

1. Do the first six words of each sentence form an argument on their own?
2. Does each sentence end on the material the reader should take away?
3. Is the real action of each sentence a verb, with the real actor as its subject?
4. Does each sentence begin with information the reader already has?
5. Do the first and last sentences of each paragraph say the same thing?
6. Is each term used consistently, with no synonym substitution?
7. Does each connective name the actual relation, and is it deleted when unnecessary?
8. Does the first sentence of each paragraph pick up the previous paragraph's ending?
9. Can the paper be summarized as problem, gap, method, evidence, conclusion?
10. Are all cross-references and citations clean, and is the manuscript readable
    without backtracking across sections?

## Further reading

The sources behind this file, with a one-line note on what each establishes, are
collected in `references/36-prose-reading.md`.
