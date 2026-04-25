# End-to-End Workflow

## Workflow Log

For any broad or multi-stage rebuttal task, write a log directory containing one separate Markdown file per completed stage. Do not mix all stages into one Markdown file. Broad requests include "help me rebuttal", "帮我rebuttal", "write the rebuttal", or requests that provide review/paper paths and ask for an overall response.

Default behavior is a single human-in-the-loop checkpoint: run the preparatory logs continuously through strategy generation, then stop at `04-human-feedback-revisions.md` for author inspection. Do not pause after each preparatory log unless the user explicitly requests per-stage pauses.

Default directory:

```text
paper-rebuttal-logs/rebuttal-workflow-<YYYYMMDD-HHMMSS>/
```

If the user provides a log directory, use that exact directory. If the directory does not exist and file writing is allowed, create it. If the user provides a single `.md` log path for a multi-stage workflow, create a sibling directory based on that filename stem and explain the chosen directory.

Use these files:

```text
index.md
00-paper-context.md
01-extracted-issues.md
02-literature-decisions.md
03-strategies-and-todos.md
04-human-feedback-revisions.md
05-final-rebuttal.md
99-quality-gate.md
```

`index.md` is optional and must contain only status, file links, checkpoint state, and current active version pointers. Do not duplicate full stage content there. It may be updated as the current status pointer while preserving all versioned stage logs.

Use Chinese for log prose by default. Keep original language only for verbatim reviewer quotes, paper excerpts, provided response text, citations, file paths, commands, LaTeX snippets, and generated or modified manuscript/rebuttal text.

Use this `index.md` structure:

```markdown
# 论文 Rebuttal 工作流日志索引

生成时间：<timestamp>
任务概述：<short user task summary in Chinese>
输入材料：<paper/reviews/author constraints/reference notes availability in Chinese>
当前检查点：<若处于默认模式，写“已生成前置分析日志，停在 human-feedback-revisions 检查点，等待作者确认或反馈”>

## 阶段文件
- [阶段 0 - 论文上下文](00-paper-context.md): <状态；若有修订，标明当前有效版本>
- [阶段 1 - 审稿意见问题提取](01-extracted-issues.md): <状态；若有修订，标明当前有效版本如 01-extracted-issues_v1.md>
- [阶段 2 - 文献与证据决策](02-literature-decisions.md): <状态；若有修订，标明当前有效版本如 02-literature-decisions_v1.md>
- [阶段 3 - 回复策略与待办](03-strategies-and-todos.md): <状态；若有修订，标明当前有效版本如 03-strategies-and-todos_v1.md>
- [阶段 4 - 人类反馈变更记录](04-human-feedback-revisions.md): <状态；若有迭代，链接当前变更记录如 04-human-feedback-revisions_v2.md>
- [阶段 5 - 最终回复](05-final-rebuttal.md): <状态>
- [质量检查](99-quality-gate.md): <状态>

## 当前有效版本
- 论文上下文：<current active file>
- 问题提取：<current active file>
- 文献与证据决策：<current active file>
- 回复策略与待办：<current active file>
- 人类反馈变更记录：<current active ledger file>
```

Use these stage file structures:

```markdown
# 阶段 0 - 论文上下文
<中文说明；必要的论文原文摘录保持原语言>
```

```markdown
# 阶段 1 - 审稿意见问题提取
<中文问题归纳；Sources 中的 reviewer quote 保持原文>
```

```markdown
# 阶段 2 - 文献与证据决策
<中文决策说明；查询词、标题、链接、引用保持原文>
```

```markdown
# 阶段 3 - 回复策略与待办
<中文策略和待办；英文 draft snippet 保持英文；正文修改示例和 LaTeX 片段保持目标语言/原样>
```

```markdown
# 阶段 4 - 人类反馈变更记录
<中文变更台账；作者反馈原文可保持原语言；只记录变更，不放完整修订内容>
```

```markdown
# 阶段 5 - 最终回复
<中文说明；最终 rebuttal 正文保持目标语言>
```

```markdown
# 质量检查
<中文检查项和结论>
```

Update the relevant stage file after each stage, not only at the end. If a later stage is skipped, create that stage file and write the reason in Chinese.

Stage revisions and human-feedback ledgers are versioned separately:

- Initial stage logs use the base filenames such as `03-strategies-and-todos.md`.
- When feedback changes a stage, create the next available stage version such as `03-strategies-and-todos_v1.md`. If `_v1` exists, use `_v2`, and so on.
- A versioned stage log must contain the complete current version of that stage: modified items plus unchanged items kept together for review.
- Initial checkpoint ledger: write `04-human-feedback-revisions.md`.
- First feedback ledger: write `04-human-feedback-revisions_v1.md`; next ledgers use `_v2`, `_v3`, and so on.
- Human-feedback ledgers must record only the change history, affected files, and current active version pointers. Do not duplicate the full revised stage content in `04-human-feedback-revisions*.md`.
- Do not overwrite any existing stage log or human-feedback ledger.

## Checkpoint Protocol

Use human-in-the-loop checkpoint mode by default:

1. In the first pass, complete Stage 0 through Stage 3 continuously and write their separate log files.
2. Write `04-human-feedback-revisions.md` as the checkpoint summary for author inspection.
3. Stop and tell the user the log directory, the generated preparatory logs, the checkpoint log path, and the exact next action.
4. Ask the user to inspect the logs and either provide feedback/corrections/constraints or reply `continue`.
5. Do not draft the final rebuttal or edit manuscript files until the user approves this checkpoint.

If the user requests changes at the checkpoint, first identify which stage logs are affected:

- Feedback about missing/misread paper context -> create a new `00-paper-context_vN.md`.
- Feedback about issue grouping, priority, or reviewer coverage -> create a new `01-extracted-issues_vN.md`.
- Feedback about citations, evidence needs, baselines, or search decisions -> create a new `02-literature-decisions_vN.md`.
- Feedback about response logic, to-dos, draft snippets, or manuscript revision examples -> create a new `03-strategies-and-todos_vN.md`.

Each affected stage version must be a complete replacement for that stage, with the revised content integrated next to all unchanged content. Do not make the reader combine the old file and the feedback ledger to reconstruct the current plan.

After writing affected stage versions, create the next versioned `04-human-feedback-revisions_vN.md` ledger. Do not rewrite `04-human-feedback-revisions.md` or older `_vN` ledgers. The ledger must record what changed and where the current content now lives.

If the user says `continue`, load the existing log directory, identify the current active stage versions from `index.md` and the latest human-feedback ledger, then proceed to final rebuttal writing and approved manuscript edits.

Only skip checkpoint mode when the user explicitly asks to run without stopping. If the user explicitly requests per-stage pauses, complete one stage per turn and stop after each stage.

In each checkpoint chat response, provide the log directory, the current checkpoint log file, and the exact next stage. Do not paste the full log unless file writing is unavailable.

## Stage 0: Prepare Paper Context

If the paper is long, compress it before extracting issues. Preserve specific anchors:

- Section, equation, figure, table, appendix, citation, dataset, metric, baseline, method, and variable names.
- Numeric claims and experimental settings.
- Claim -> evidence -> conclusion logic.
- Limitations, assumptions, failure cases, and stated future work.

Use concise technical English. Do not replace details with generic summaries.

## Stage 1: Extract Reviewer Issues

Read `issue-extraction.md`. Output atomic issues with reviewer quotes, paper hooks, and priority. For multi-round review, focus on new or unresolved concerns, not already satisfied comments.

## Stage 2: Decide Literature Support

Read `literature-support.md` when:

- Reviewers mention external papers, links, method names, datasets, or missing related work.
- Reviewers ask for comparison with a baseline or related method.
- The current paper context is insufficient to answer.

If no search is needed, explicitly state why the paper already contains enough evidence.

## Stage 3: Build Per-Issue Strategy

Read `strategy-generation.md`. For each issue:

- Identify what can be answered from existing paper evidence.
- Identify what should be added as planned supplementary analysis, experiment, clarification, or citation.
- Produce a to-do list authors can execute.
- Include a short draft response snippet.
- Include a manuscript revision example when the issue should be addressed in the paper body. Use `[TBD]` for missing values and obey the LaTeX versioning rules before applying edits.

## Stage 4: Human-in-the-Loop Refinement

Create this stage as the mandatory checkpoint after Stage 3, even before the author has provided feedback. It should summarize what the author should inspect across the generated logs. Treat Stage 4 as a change ledger, not as a place to store the revised strategy itself.

Initial `04-human-feedback-revisions.md` should include:

- 当前检查范围：需要作者检查的问题覆盖、证据决策、策略、待办和正文修改示例。
- 待确认事项：缺失数字、不可行实验、需要作者选择的措辞或承诺。
- 当前有效版本：列出 `00` 到 `03` 的当前有效日志文件。
- 默认下一步：作者回复 `continue` 后进入最终回复和已批准的正文修改。

If authors provide constraints or feedback, revise the strategy while preserving rigor:

- Respect real constraints from authors.
- Keep concrete evidence/action where feasible.
- Do not retain infeasible or fabricated claims.
- Write revised complete content into the affected stage version file(s), not into the human-feedback ledger.
- Write a new `04-human-feedback-revisions_vN.md` that records the feedback, affected files, old active versions, new active versions, concise changes, and unresolved confirmations.
- Stop again after each feedback revision and ask the author to inspect the current version or reply `continue`.

Use this human-feedback ledger structure:

```markdown
# 阶段 4 - 人类反馈变更记录 v<N>

## 本轮作者反馈
<作者反馈原文；必要时保持原语言>

## 受影响的阶段日志
| 阶段 | 上一有效版本 | 新有效版本 | 处理方式 |
|---|---|---|---|
| <阶段名> | `<old file>` | `<new file>` | <新增/替换/合并/无变化> |

## 相比上一版的变化
- <中文概括具体变化>

## 当前有效内容位置
- 论文上下文：`<current active file>`
- 问题提取：`<current active file>`
- 文献与证据决策：`<current active file>`
- 回复策略与待办：`<current active file>`

## 历史变更记录
- `04-human-feedback-revisions.md`: <初始检查点摘要>
- `04-human-feedback-revisions_v1.md`: <上一轮变更摘要>

## 仍需作者确认
- <缺失数字、取舍、风险或待办>
```

## Stage 5: Write Final Rebuttal

Read `rebuttal-writing.md`. Draft a response that maps back to reviewers, not just to merged issues. Use Common Response only for shared concerns, then respond to each reviewer separately.

## Quality Gate

Before finalizing, check:

- Every important reviewer concern has a response.
- No reviewer is told to read another reviewer's response.
- Each planned experiment is clearly future/planned unless results are supplied.
- Missing numbers use `[TBD]`.
- Tone is respectful and non-defensive.
- Claims about related work or external papers are supported by provided reference content.
