---
name: branch-review-design-doc
description: Generate a Chinese project scheme/design document for review materials based only on the current Git branch's actual changes. Use when the user asks for a 项目方案设计文档, 方案设计, 设计文档, 评审材料, 工作量说明, or Mermaid flowcharts that must explain the current branch/module work rather than the whole repository.
---

# Branch Review Design Doc

Use this skill to produce a review-ready Chinese design document scoped to the current Git branch. The document must explain the branch's deliverables, design, data structures, flows, errors, and workload evidence without overclaiming unrelated system-wide work.

## Core Rule

Scope the document to the current branch's actual changes. Do not write a full system design unless the branch genuinely implements the whole system. Make the review boundary explicit near the top.

## Evidence Workflow

1. Inspect the repository facts before writing:
   - Branch: `git branch --show-current`
   - Status: `git status --short`
   - Recent commits: `git log --oneline --decorate -n 20`
   - Branch base: prefer `git merge-base HEAD origin/master`; if unavailable, try `origin/develop`, `origin/HEAD`, then local `master`/`develop`.
   - Diff evidence: `git diff --stat <base>..HEAD`, `git diff --name-status <base>..HEAD`, and targeted `git diff <base>..HEAD -- <paths>`.
2. If Git reports dubious ownership, use read-only inspection with:
   - `git -c safe.directory=<absolute-repo-path> ...`
   - Do not change global Git config unless the user explicitly asks.
3. Identify the real review object:
   - Current branch name and theme.
   - Main module/product affected.
   - New files and heavily changed files.
   - User-facing capabilities delivered.
   - Bug fixes and specification-alignment changes.
   - Workload metrics from diff stats and commit history.
4. Read representative source files before writing:
   - Entry/routing files.
   - Newly added UI pages.
   - Core business/config/communication files.
   - XML/model/resource files if the branch is resource-driven.
   - Translation/resource files if multilingual support is part of the work.

## Document Scope Rules

- Open with branch scope and review scope, for example:
  - `当前分支：custom/TcmHB1402`
  - `评审范围：仅说明当前分支围绕 XXX 模块新增、适配、修正的设计与工作量，不展开全量系统设计。`
- Include branch evidence but keep it review-friendly. Mention diff counts only as "工作量参考", and note if they include prerequisite/refactor/multilingual changes.
- Distinguish:
  - 本分支新增
  - 本分支适配
  - 本分支修复
  - 复用既有能力
  - 非本次评审范围
- Do not attribute old repository features to the current branch.
- If authorship or ownership is unclear, phrase cautiously: `本分支完成/本次工作覆盖/当前改动涉及`, not `我独立完成`.

## Required Output Shape

When creating or rewriting a document, use the user's outline if provided. For the common outline below, keep the same numbering:

```markdown
# <当前分支主题>项目方案设计文档

> 当前分支：`...`
> 评审范围：...
> 工作量口径：...

## 2 系统概述
### 2.1 需求概述
### 2.2 系统结构图
### 2.3 功能模块列表

## 3 功能模块设计
### 3.1 <模块1>设计
#### 3.1.1 模块功能描述
#### 3.1.2 模块输入输出接口说明
#### 3.1.3 流程图
### 3.2 <模块2>设计
...

## 4 数据结构设计
### 4.1 数据结构设计
### 4.2 数据结构与程序的关系

## 5 错误处理设计
### 5.1 错误处理设计描述
### 5.2 错误输出信息

## 6 参考资料
```

## Mermaid Guidance

Use Mermaid code blocks for diagrams:

- System/module structure: `flowchart TB` or `flowchart LR`
- Runtime process: `flowchart TD`
- Data models: `classDiagram`
- Keep diagrams focused on branch work, not the entire repository.
- Use Chinese labels that match review wording.

Useful branch-scoped diagrams:

1. Branch feature structure diagram.
2. New module routing/entry flow.
3. Upload/download/configuration flow.
4. Status monitoring/online polling flow.
5. Data model relationship diagram.
6. Error handling flow.

## Content Guidance

### 2.1 需求概述

Describe why this branch exists and what capabilities it adds. List concrete deliverables. Include "不属于本次评审重点" when the repository is large.

### 2.2 系统结构图

Show only affected systems and interactions. Include reused existing modules only as context.

### 2.3 功能模块列表

Use a table with:

- 序号
- 当前分支模块
- 本分支工作内容
- 关键文件/目录

### 3 功能模块设计

For each branch deliverable:

- Explain what was added/adapted/fixed.
- Identify main inputs and outputs.
- Include one Mermaid flowchart for the key runtime path.
- Cite local files by path in prose when helpful.

Strict subsection format:

- Every module under `## 3 功能模块设计` must use `### 3.x <模块名>模块设计`.
- Every module must contain exactly these three child headings:
  - `#### 3.x.1 模块功能描述`
  - `#### 3.x.2 模块输入输出接口说明`
  - `#### 3.x.3 流程图`
- The interface section must use a three-column table with headers `类型`, `名称`, `说明`.
- Use `输入` and `输出` in the `类型` column.
- The flowchart section must contain a fenced `mermaid` block, normally `flowchart TD`.
- Do not insert extra peer headings under a module unless the user explicitly asks.

Good module categories:

- 型号/资源定义
- 独立使用场景
- 适配器下挂/集成场景
- 参数配置
- 状态监控
- 固件升级/导入导出
- 多语言/文本资源

### 4 数据结构设计

Focus on new or modified branch data structures:

- constants/type IDs
- XML/model schema
- UI page data objects
- config byte arrays
- status item models
- error/result models

Do not document unrelated legacy structures unless they are directly used by the branch.

### 5 错误处理设计

List branch-specific error scenarios:

- device type mismatch
- communication failure
- invalid parameter/range
- config length mismatch
- failed import/export
- monitoring read failure
- missing translation/resource

For each, describe detection point, output message, and strategy.

### 6 参考资料

Include:

- branch name
- commit range or theme
- diff stat as workload reference
- key changed files
- newly added directories
- relevant XML/resources

## File Writing

If the user asks to create/update a local document, write a Markdown file unless they explicitly request DOCX. Prefer a repo documentation folder such as `Document/`. If replacing an earlier over-broad document, state that the new version is branch-scoped.

Before finalizing, verify:

- The document top says current branch and review scope.
- It does not describe the whole project as if it were branch work.
- Mermaid blocks are fenced with `mermaid`.
- The file exists and has nontrivial length.
