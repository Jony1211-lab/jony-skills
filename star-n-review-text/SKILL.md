---
name: star-n-review-text
description: Generate Chinese project review or promotion assessment text using STAR+N structure. Use when the user asks for a project background, task description, difficulty explanation, results/effects, personal contribution ratio, grade-review material, rating-review material, or a copyable Word-ready narrative, especially based on a current code branch or module change; output text only and do not create local Word/DOCX files unless explicitly asked.
---

# STAR+N文档生成

## Core Rule

Generate copyable Chinese text only. Do not create `.docx`, call Word MCP, or save files unless the user explicitly asks for a file after this skill triggers.

## Workflow

1. Ground the material in facts before writing:
   - Inspect branch name, status, relevant commits, changed files, and module-specific searches when a repo is available.
   - Prefer `git log`, `git diff --stat`, `git diff --name-only`, `git shortlog`, and `rg` to collect evidence.
   - If Git reports dubious ownership, use `git -c safe.directory=<repo>` for read-only inspection instead of changing global config.
2. Identify the review object:
   - Project/module name.
   - Target system or product.
   - Main scenarios supported.
   - Main deliverables, such as XML/model definitions, UI pages, communication logic, firmware update, multilingual resources, tests, or fixes.
3. Choose conservative review wording:
   - If the user already gave difficulty level or contribution ratio, use it.
   - If not given, infer from evidence and clearly phrase it as an estimated review口径.
   - Do not overclaim ownership when commit authorship or evidence shows shared work.
4. Output a polished Chinese narrative that the user can paste into Word.

## Required Output Shape

Use this section order unless the user asks for a different template:

1. `# <项目名>项目说明文档`
2. `## STAR+N结构化说明`
   - `### S（Situation）背景`
   - `### T（Task）任务`
   - `### A（Action）行动`
   - `### R（Result）结果`
   - `### N（Number）量化与占比`

Only keep the title plus the single top-level section `## STAR+N结构化说明`. Do not create a separate `项目背景` section; fold project background into `S`, technical difficulties into `T` and `A`, project effects into `R`, and contribution ratio/explanation into `N`.

Keep headings copy-friendly. Use paragraphs and short numbered lists. Avoid markdown tables unless the user asks for tables.

## STAR+N Content Guidance

- `S`: Explain the business/project context, current gap, why the work was needed, whether it was new work or based on an existing foundation, and include all content that would otherwise appear in a separate `项目背景` section.
- `T`: State the individual's concrete responsibilities and include the specific hard parts/technical difficulties, not just the team goal.
- `A`: Describe the technical actions, design choices, implementation areas, and how the technical difficulties were handled.
- `R`: Describe delivered capability plus the measurable or observable project effects; do not split effects into a separate section.
- `N`: Include quantification and contribution explanation: file/change scale, commit count, module count, feature count, version delivered, time saved, defect reduction, contribution percentage, and conservative wording for personal contribution. Use available repo evidence.

## Tone

Write in a formal but natural Chinese review style. Make the text sound like an engineer describing real work:

- Specific enough for评审材料.
- Not exaggerated or slogan-like.
- Emphasize personal responsibility, core difficulty, and delivered value.
- If evidence is incomplete, use cautious phrasing such as “约”“主要”“可作为评审口径”.

## Avoid

- Do not generate local Word files.
- Do not say the text is final if key facts are unknown; state assumptions briefly.
- Do not fabricate dates, versions, metrics, or personal contribution ratios when they cannot be inferred or were not provided.
- Do not include raw command output unless the user asked for evidence.
