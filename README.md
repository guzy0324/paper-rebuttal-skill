# Paper Rebuttal Skill

Human-in-the-loop skill for academic rebuttals. It turns reviewer comments and manuscript materials into stage-separated logs, then pauses at a dedicated human-feedback checkpoint before final writing or manuscript edits.

The main idea is simple: do not let the agent rush from review analysis to final writing. The workflow generates the preparatory logs continuously, stops at `human-feedback-revisions`, lets the author correct misunderstandings or constraints, and only then proceeds.

## Why This Skill

- **Human-in-the-loop by default**: the workflow stops at a dedicated author-feedback checkpoint before final output.
- **Stage-separated logs**: each analysis step writes a separate log without interrupting the first pass.
- **Traceable reasoning**: reviewer issues are linked to source quotes and paper hooks.
- **Manuscript revision examples**: strategies include both response snippets and concrete paper-body edit examples.
- **No fabricated results**: missing metrics or experiments are marked with `[TBD]`.
- **Safe LaTeX editing**: manuscript changes use versioned `_vN.tex` files instead of overwriting source files.

## Workflow

| Step | Output Log | What It Does | Pause? |
|---|---|---|---|
| 1. Paper Context | `00-paper-context.md` | Summarize the manuscript context with section, figure, table, metric, dataset, and claim anchors. | No, unless requested. |
| 2. Issues & Evidence | `01-extracted-issues.md`, `02-literature-decisions.md` | Extract reviewer issues and decide what needs existing paper evidence, literature, experiments, citations, or clarification. | No, unless requested. |
| 3. Strategy & To-Dos | `03-strategies-and-todos.md` | Produce per-issue response strategy, author to-do list, draft response snippets, and manuscript revision examples. | No, unless requested. |
| 4. Human Feedback | `04-human-feedback-revisions.md` and later `_vN` files | Stop for author inspection; feedback ledgers record what changed and point to the current stage versions. | Yes. |
| 5. Final Response & Edits | `05-final-rebuttal.md`, `99-quality-gate.md` | After approval, draft/polish the final response and apply approved safe LaTeX manuscript edits. | Final report. |

The user proceeds by replying:

```text
continue
```

## Installation

Clone this repository into your local skills directory:

```powershell
git clone https://github.com/<your-name>/paper-rebuttal-skill.git "$env:USERPROFILE\.codex\skills\paper-rebuttal"
```

Or copy the repository folder manually to:

```text
C:\Users\<you>\.codex\skills\paper-rebuttal
```

Start a new Codex session after installation so the skill metadata is loaded.

## Usage

Use the skill explicitly:

```text
Use $paper-rebuttal.

Help me prepare a rebuttal. Use human-in-the-loop checkpoint mode.
Write separate logs for each preparatory stage.
Do not pause after the preparatory stages.
Stop at human-feedback-revisions so I can inspect the logs before final writing or manuscript edits.

[manuscript]
path/to/manuscript.pdf

[previous response materials, optional]
path/to/previous-materials.pdf

[reviewer comments]
path/to/reviews/
```

To skip checkpoints, explicitly request:

```text
Use $paper-rebuttal and run without stopping.
```

## Log Directory

By default, each run creates one log directory:

```text
paper-rebuttal-logs/rebuttal-workflow-<timestamp>/
├── index.md
├── 00-paper-context.md
├── 01-extracted-issues.md
├── 02-literature-decisions.md
├── 03-strategies-and-todos.md
├── 04-human-feedback-revisions.md
├── 04-human-feedback-revisions_v1.md
├── 03-strategies-and-todos_v1.md
├── 05-final-rebuttal.md
└── 99-quality-gate.md
```

`index.md` only tracks status and links. Full content stays in the stage-specific log files.

Human-feedback iterations are versioned. The skill should not overwrite older stage logs or `04-human-feedback-revisions*.md` files. Actual revised content goes into the affected stage log, such as `03-strategies-and-todos_v1.md`, together with unchanged content. The `04-human-feedback-revisions_vN.md` files are change ledgers only: they record the feedback, affected files, current active versions, and remaining confirmations.

Log explanations are written in Chinese by default. Verbatim reviewer quotes, paper excerpts, citations, file paths, LaTeX snippets, generated rebuttal text, and manuscript edits preserve their original language.

## LaTeX Safety Rules

- `main.tex` may only be edited in place for `\input{...}` or `\include{...}` path changes.
- Substantive content in any `.tex` file must be edited through a versioned copy such as `method_v1.tex`.
- If `method_v1.tex` already exists, create `method_v2.tex`, and so on.
- Manuscript edits are not allowed before the author approves the human-feedback checkpoint for the strategy and to-do list.

## Contents

```text
SKILL.md
agents/openai.yaml
references/workflow.md
references/issue-extraction.md
references/literature-support.md
references/strategy-generation.md
references/rebuttal-writing.md
```

## Attribution

This skill is inspired by the Paper2Rebuttal / RebuttalAgent multi-agent rebuttal workflow. It repackages similar staged rebuttal ideas as a lightweight reusable skill.

This repository does not include the full Paper2Rebuttal application code, datasets, or model-serving components.

## License

MIT License. See [LICENSE](LICENSE).
