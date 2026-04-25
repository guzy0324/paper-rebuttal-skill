# Rebuttal Writing

## Goal

Write or revise a formal conference-style author response from reviewer comments and rebuttal strategies.

Inputs:

- Original paper or compressed paper context.
- Original reviewer comments.
- Extracted issues.
- Rebuttal strategies and author to-do lists.
- Optional final author-provided results.

## Required Tone

Use a professional, respectful, objective, and grateful tone. Even for harsh reviews, respond diplomatically.

Do not:

- Argue that the reviewer is wrong without evidence.
- Tell one reviewer to read another reviewer's response.
- Ignore a specific reviewer because the topic appeared in a common response.
- Use exaggerated certainty unsupported by evidence.

## Structure

Use this structure by default:

```text
Common Response
<Only if multiple reviewers share the same concern. Keep concise.>

Response to Reviewer 1
Q1/Comment: <short paraphrase or quote>
Response: <answer>

Q2/Comment: <short paraphrase or quote>
Response: <answer>

Response to Reviewer 2
...
```

Adapt reviewer names to the source format: R1/R2/R3, Reviewer A, AC, Meta-reviewer, etc.

## Missing Results Rule

Never fabricate numerical results, metrics, table values, p-values, ranks, runtime, parameter counts, or scores.

Use `[TBD]` whenever a specific number is needed but not provided.

Correct:

```text
We will add the comparison with X. Our preliminary result is [TBD], compared with [TBD] for the baseline.
```

Incorrect:

```text
Our method improves accuracy by 2.3%.
```

unless the user explicitly supplied 2.3%.

## LaTeX and Formatting

- Use LaTeX syntax for math such as `$L_{aux}$`, `$\alpha$`, and `$O(N^2)$`.
- Use tables only for numeric experimental data, not for lists of text responses.
- Keep each answer concise but complete.
- If word limits are provided, prioritize P1/P2 concerns and compress repeated thanks.

## Drafting Rules

For each reviewer:

- Precisely identify their question from the original review.
- Use the prepared strategy for the matching issue.
- Cite paper sections, equations, figures, or tables when available.
- State planned additions as planned work.
- Use author-provided new results exactly, with units and metrics.
- Include caveats when evidence is partial.

## Final Review Pass

When revising a draft, inspect for:

- Overly argumentative wording.
- Missing response to requested experiments or baselines.
- Confusion between reviewers.
- Unsupported claims about the paper or references.
- Missing `[TBD]` placeholders.
- Tone that sounds defensive or dismissive.

Unless the user asks for critique, output only the final revised rebuttal.
