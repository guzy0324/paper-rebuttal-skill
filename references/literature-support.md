# Literature Support

## Search Decision

External literature search or reference analysis is required when:

- A reviewer explicitly mentions reference papers, titles, authors, or links.
- A reviewer names a method, dataset, benchmark, or baseline not clearly part of the submitted paper.
- A reviewer asks for comparison with X, ablation on Y, or baseline Z.
- The paper context does not contain enough evidence to answer responsibly.

No search is required when:

- Existing paper sections, tables, figures, equations, or appendices directly answer the concern.
- The concern is only formatting, typo-level, or local writing clarity.
- The user asks to draft based only on provided content and forbids external lookup.

If browsing is unavailable or not requested, state that reference handling is based only on provided reference text.

## Query and Link Rules

- Generate fewer than 5 search queries when possible.
- Use topic phrases and exact method/dataset names.
- Do not fabricate titles, authors, or links.
- If a reviewer supplied links, keep those links exactly.
- If a reviewer supplied both a title and a link for the same work, prefer the link.
- Keep distinct query points separate; do not combine unrelated methods or datasets into one query.

When a structured search decision is useful, output valid JSON:

```json
{
  "need_search": true,
  "queries": [
    "method name dataset benchmark"
  ],
  "links": [
    "https://example.com/reviewer-provided-link"
  ],
  "reason": "Reviewer requests comparison with the named baseline."
}
```

For no search:

```json
{
  "need_search": false,
  "queries": [],
  "links": [],
  "reason": "Existing paper evidence in Sec. X and Tab. Y is sufficient."
}
```

## Filtering Retrieved References

Keep only references that significantly help the rebuttal. Fewer is better; usually select no more than 6.

Reject papers that are merely topically related but do not strengthen the specific response.

When filtering candidates, reason about:

- Candidate title and abstract content.
- Direct relevance to the reviewer concern.
- How it helps the rebuttal.
- Redundancy with other candidates.
- Mismatch with the submitted paper's task, setting, assumptions, or data.

If multiple candidates make the same point, keep the most relevant one.

If output needs to be machine-readable, use:

```json
{
  "selected_papers": [1, 3],
  "reason": "Selected papers directly address the requested baseline and dataset; rejected others as only broadly related."
}
```

## Analyzing a Reference

For each useful reference, extract only information supported by the provided reference text. Do not mix the reference paper with the submitted paper.

Use this structure:

```text
(1) Paper title
(2) One-paragraph summary of the reference paper
(3) Direct relevance to the current reviewer comment
(4) Content we can safely cite in the rebuttal
(5) Limitations or mismatches
(6) Reference paper URL
```

If the reference is blank, say: `This reference is blank. Please skip it`.

If only an abstract is available, use only abstract-supported claims and avoid details not present in the abstract.
