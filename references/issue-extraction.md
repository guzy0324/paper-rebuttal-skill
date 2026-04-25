# Issue Extraction

## Goal

Turn reviewer comments into actionable, traceable issues for rebuttal planning.

Inputs:

- Compressed or full paper context.
- Original reviewer comments, ideally with reviewer IDs.
- Optional previous discussion context for multi-round rebuttal.

## Multi-Round Handling

For follow-up rounds:

- Extract only new issues or unresolved concerns in the current round.
- Do not re-extract issues already addressed unless the reviewer explicitly remains dissatisfied.
- If a reviewer says they are satisfied, avoid creating new issues from that acknowledgement.

## Deconstruct, Filter, Consolidate

Deconstruct long paragraphs into atomic technical points.

Filter out:

- Generic praise.
- Empty template fields such as no ethical concerns.
- Scores, confidence, summary, ethics, or soundness headings unless they contain specific actionable flaws.

Consolidate issues only when they share the same core objection and can be answered with the same response logic.

## Splitting Rules

Do not merge when different evidence is needed:

- Baseline X vs. Baseline Y are separate if they require different experiments.
- Novelty criticism and clarity criticism are separate.
- A compound comment about speed and accuracy should split into efficiency and performance.

Merge when:

- Reviewers ask the same question in different words.
- Multiple reviewers request the same missing reference.
- Multiple reviewers express the same confusion about one section or method component.

## Priority

- P1 Critical: fatal flaws, missing key baselines, wrong math, invalid experimental design, major rejection reasons.
- P2 Important: clarity problems, missing citations, minor experiments, moderate methodological concerns.
- P3 Minor: typos, formatting, optional suggestions, small presentation fixes.

## Output Format

Use this exact block format when the user asks for extracted issues:

```text
[q1]
(1) Issue: Concise professional summary of the concern. Include full paper titles or links if reviewers mentioned them.
(2) Sources: ReviewerID-Type (line/para): "verbatim quote"; ReviewerID-Type (line/para): "verbatim quote"
(3) Paper hooks: Sec. X, Eq. Y, Fig. Z, Tab. W, Appendix A, or Global
(4) Priority: P1
[q1]
```

Do not include extra commentary around the issue blocks unless the user asks for explanation.

## Extraction Checks

Before returning, verify:

- No major reviewer request is missing.
- Every issue has at least one source quote.
- Paper hooks are specific where possible.
- Issue titles are not vague labels such as "clarity" without the target object.
