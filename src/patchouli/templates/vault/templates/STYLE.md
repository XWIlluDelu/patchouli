# Writing research pages

Write for a reader who may return to the question long after the discussion.
State the result with the conditions that give it meaning. Explain enough of
the method for the reader to judge the inference. Use the template headings
that help and adapt the rest. Give each page a short, informative `summary`.

The examples below use two fictional studies. The evidence they draw on is
shown here so you can judge each inference.

```text
study-a
L10  We fitted M and the baseline separately in each of 12 recording sessions.
L11  We tested on held-out trials from the same session.
L12  Mean squared error averaged 0.27 for M and 0.30 for the baseline.
L13  We hypothesize that M captures a mechanism shared across sessions.

study-b
L20  Study A reported errors of 0.27 and 0.30 on held-out trials.
L21  We pooled the original 12 sessions for training and tested on 8 new sessions.
L22  Mean squared error on the new sessions was 0.34 for both models.
```

## Source pages

Describe what the authors asked, what they measured and what they inferred.
Keep a prediction or hypothesis in the authors' own terms. Identify any
result they took from other work. Include the comparison, relevant controls
and uncertainty when reporting a finding.

“Model M generalizes better” leaves the reader guessing what was held out.
This account of Study A specifies the test and separates the authors'
hypothesis from an assessment of its support.

```markdown
## Method and evidence

The authors fitted both models separately in each of 12 recording sessions
and tested them on other trials from that session.[^1]

## Key claims

- Mean squared error was 0.27 for M and 0.30 for the baseline.[^2]
- The authors propose that M captures a mechanism shared across sessions.[^3]

## Interpretation

Each test session supplied training trials, so this comparison leaves
open whether the advantage transfers to a new session.[^4]

[^1]: [study-a L10–11](../../text/study-a.md#L10-L11)
[^2]: [study-a L12](../../text/study-a.md#L12)
[^3]: [study-a L13](../../text/study-a.md#L13)
[^4]: Interpretation (high) — [study-a L10–11](../../text/study-a.md#L10-L11)
```

## Concept pages

Organize the page around the concept, its variants and why the distinction
matters. For a model or dataset, identify the version when it affects the
claim. Explain how the evidence relates across sources.

```markdown
## Variants across sources

Study A holds out trials within a session.[^1]
Study B holds out entire sessions.[^2]

## Evidence and limits

Study B cites Study A's estimate of the within-session advantage.
The two papers therefore provide a single estimate of that effect.[^3]

[^1]: [study-a L10–11](../../text/study-a.md#L10-L11)
[^2]: [study-b L21](../../text/study-b.md#L21)
[^3]: Judgment (high) — [study-a L12](../../text/study-a.md#L12) and [study-b L20](../../text/study-b.md#L20)
```

## Synthesis pages

Develop an argument around a question. Show how the studies bear on it,
what challenges the conclusion and what would resolve the uncertainty.
A table can clarify differences in design. Explain their consequences in prose.

```markdown
## Question and thesis

Does M's advantage extend to new sessions? Study B reported the same
mean squared error for both models on eight new sessions.[^1]

## Agreement and divergence

Study A found lower error for M on held-out trials.[^2] Study B changed
both the test split and the training procedure. The comparison cannot
isolate the effect of testing on a new session.[^3]

## Judgment

M may benefit from features specific to individual sessions.[^4]

## Open questions

With the same fitted models, how does the advantage change between new
trials from the training sessions and trials from entirely new sessions?

[^1]: [study-b L21–22](../../text/study-b.md#L21-L22)
[^2]: [study-a L10–12](../../text/study-a.md#L10-L12)
[^3]: Judgment (high) — [study-a L10–11](../../text/study-a.md#L10-L11) and [study-b L21](../../text/study-b.md#L21)
[^4]: Judgment (speculative) — [study-a L10–12](../../text/study-a.md#L10-L12) and [study-b L21–22](../../text/study-b.md#L21-L22).
    Pooling the training data could also explain the difference.
```

## Answers and hubs

An answer should stand on its own. Lead with the conclusion, show the
decisive evidence and say what remains open. For example, equal reported
means alone cannot establish equivalence. A reader would need the precision
of the estimated difference and a meaningful tolerance.

Use a hub to guide readers to the relevant arguments. Keep the evidence
on the pages it introduces.

## Citations and links

- Attach a footnote to each claim a reader may rely on. Use a fresh label and
  define it once. Get line links from `patchouli read ID -l A-B` or
  `patchouli search` and verify the passage in context. Replace all example
  identifiers and line numbers with the ones from your vault.
- A bare citation records what a source states. Start the footnote with
  `Interpretation (moderate)` for your reading of a source or `Judgment (moderate)`
  for an inference across sources. Choose `high`, `moderate`, `low` or `speculative`
  to reflect the evidence. For a tentative inference, explain what could
  undermine it. Keep these markers and `## Revision notes` in English.
- For evidence missing from the extraction, cite the original directly,
  e.g. `[study-b fig. 2](../../raw/study-b.pdf#page=4)`. Put problems with
  the conversion under **Extraction caveats** and limits of the research
  under **Conditions and limits**.
- Link related pages with relative paths. To name a relationship, put
  the label before the link in a list item. Choose a precise label such
  as `Extends` or `Refines`. Use `Contradicts` for incompatible claims under
  comparable conditions. These appear under **Tensions** in the index.

```markdown
- Extends: [Study A](../sources/study-a.md) — adds a test on new sessions.
```

Quote when the wording matters. Preserve it exactly. Place the citation
immediately after an inline quotation or directly below a block quotation.

```markdown
> We hypothesize that M captures a mechanism shared across sessions.

— [study-a L13](../../text/study-a.md#L13)
```
