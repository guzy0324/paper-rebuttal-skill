# Strategy Generation

## Goal

Create a rigorous rebuttal strategy, practical author to-do list, draft response snippet, and manuscript revision example for each extracted issue where a paper-body change is appropriate.

Inputs:

- Original or compressed paper.
- Extracted review issue.
- Optional reference paper summaries.
- Optional author constraints or human feedback.

## Core Principle

Data beats sophistry. Prefer evidence, experiments, ablations, analysis, citations, or precise clarification over defensive argument.

Avoid:

- "Our method is orthogonal, so comparison is unnecessary."
- "This baseline is outdated, so we need not compare."
- Superficial fixes such as "optimize code comments" for efficiency concerns.
- Overpromising theoretical proofs or major new systems when a simple ablation would answer better.

Prefer:

- "We will add comparison with Method X using official/open-source implementation."
- "We will add ablation removing component Y to quantify its contribution."
- "We will add latency breakdown to identify the bottleneck and discuss trade-offs."
- "Sec. X already reports Y; we will clarify this connection in the rebuttal and revision."

## Feasibility Filter

Treat the rebuttal window as short. Recommend feasible actions:

- Running existing models on new metrics.
- Adding a baseline if code/results are accessible.
- Small ablations or component removals.
- Theoretical derivation, proof sketch, or equation clarification.
- Visualization such as t-SNE, Grad-CAM, qualitative examples, or error cases.
- Reformatting existing results into clearer tables.

Avoid infeasible promises:

- Training large backbones from scratch on massive datasets.
- Collecting new real-world datasets.
- Major architectural redesign.
- Long multi-week experiments or new annotation pipelines.

Do not mention day-by-day schedules or the phrase "less than 5 days" in final strategy output.

## Evidence Labels

Internally separate:

- Existing-in-paper: already in submitted paper. Phrase as "Sec. X shows..." or "Tab. Y reports...".
- Planned-supplement: new analysis or experiment authors can add. Phrase as "We will add..." or "We plan to report...".
- Author-provided-result: result supplied by the user. Use exact numbers only if provided.

Never claim planned work is already in the paper.

## Strategy Output

For each issue, produce:

```text
Issue: <short issue title>

Response Strategy:
- <main response logic>
- <existing paper evidence or planned evidence>
- <how to avoid the reviewer's concern>

Author To-Do List:
- <specific experiment, clarification, citation, table, or wording change>
- <specific check needed from authors>

Draft Response Snippet:
<polite concise paragraph or two, using [TBD] for missing numbers>

Manuscript Revision Example:
- Target: <section/equation/figure/table/file if known>
- Intent: <what the paper body should clarify or add>
- Example Text:
  <candidate sentence/paragraph/table caption/LaTeX snippet, using [TBD] for missing numbers>
- Safety: <whether this is only a proposed wording or an approved edit; if editing .tex, use a versioned _vN file and only change main.tex for input/include routing>
```

Include the manuscript revision example when the rebuttal would be stronger if the final manuscript changes, not only when the reviewer explicitly requests a paper edit. Keep it short and concrete. If no paper-body change is needed, write `Manuscript Revision Example: Not needed; response-only clarification is sufficient because <reason>.`

Good manuscript revision examples:

```text
Manuscript Revision Example:
- Target: Sec. 3.2, after the definition of semantic distance.
- Intent: Clarify that semantic distance is an analytic proxy, not a learned metric.
- Example Text:
  "We use semantic distance as an analytic proxy for estimating overlap between <concept A> and <concept B>; it is not optimized as a training objective and is used only to guide the post-hoc analysis."
- Safety: Proposed wording only. If accepted, edit the next versioned section file, e.g. `method_v1.tex`, and update `main.tex` only if its `\input{...}` path must point to the versioned file.
```

```text
Manuscript Revision Example:
- Target: Tab. 4 caption and Sec. 4.3.
- Intent: Add the missing ablation promised in the response without inventing results.
- Example Text:
  "We will add an ablation that removes the negative filtering step and report the resulting <metric> as `[TBD]`, showing whether the heuristic contributes independently of <main component>."
- Safety: Proposed wording with missing values marked `[TBD]`; do not claim the result exists until authors provide the number.
```

## Human Feedback Refinement

When authors provide feedback:

- Incorporate their specific constraints, preferred framing, or real results.
- Preserve rigor and traceability.
- Remove actions authors say are impossible, but replace them with the best feasible alternative.
- Keep manuscript revision examples aligned with the revised strategy.
- When the workflow is in `human-feedback-revisions`, write the complete revised strategy into the next versioned strategy log, for example `03-strategies-and-todos_v1.md`. Keep unchanged issues in that same file so the current strategy can be read from one stage log.
- Use `04-human-feedback-revisions_vN.md` only as a change ledger. Do not place the full revised strategy, to-do list, or manuscript revision examples there.

If author feedback would weaken the rebuttal, state the risk briefly and provide the strongest compatible version.

Use this structure for the revised strategy stage log:

```text
# 阶段 3 - 回复策略与待办 v<N>

Revision Source:
<human-feedback ledger filename and short summary>

Current Complete Strategy:
<all issues, including unchanged items and revised items>
```

Use this structure for the human-feedback change ledger:

```text
This Round's Feedback:
<author feedback, preserving original language when useful>

Affected Stage Logs:
- <old stage file> -> <new stage file>: <what changed>

Changes from Previous Version:
- <specific change>

Current Active Content:
- Issues: <current issue log>
- Evidence decisions: <current evidence log>
- Strategies and manuscript examples: <current strategy log>

Ledger History:
- <previous human-feedback log filename>: <one-line summary>

Still Needs Author Confirmation:
- <missing result, risky claim, infeasible request, or wording choice>
```

## Strategy Review Checklist

Before returning, check:

- Does this directly answer the reviewer?
- Is the proposed evidence feasible?
- Are missing numeric values marked `[TBD]`?
- Are new experiments clearly marked as planned unless results are provided?
- Does each issue that needs a paper-body change include a concrete manuscript revision example?
- Is the tone constructive rather than defensive?
- Is the response technically specific enough to convince an expert reviewer?
