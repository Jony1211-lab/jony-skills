---
name: init
description: Initialize a new CLAUDE.md file with codebase documentation. The generated CLAUDE.md MUST be written in Simplified Chinese (简体中文). Use this skill when the user runs /init or asks to generate/initialize a CLAUDE.md project documentation file.
---

# /init — 生成中文 CLAUDE.md

## 目的

为当前代码仓库生成一份 `CLAUDE.md` 文档，作为未来 Claude Code 会话的项目上下文。**生成内容必须使用简体中文**（代码示例、命令、文件路径、标识符等保留原文）。

## 执行步骤

1. **检查现有文件**：先用 `Read` 查看根目录是否已存在 `CLAUDE.md`。如果已存在，询问用户是否要覆盖、追加，还是停止。
2. **探索仓库**：并行调用工具收集信息：
   - `Glob` 查找关键配置文件（`package.json`、`pyproject.toml`、`Cargo.toml`、`go.mod`、`pom.xml`、`Makefile`、`README*`、`.env.example` 等）
   - `Read` 阅读 README 和主要配置文件
   - `Glob` 了解项目目录结构（顶层与 `src/`、`app/`、`lib/` 等）
   - 如有 `package.json` / `pyproject.toml`，读取 scripts / dependencies
3. **必要时启动子代理**：若仓库较大，使用 Explore agent 进一步搜集架构信息。
4. **撰写 CLAUDE.md**（中文）：包含以下章节（按需取舍，没有内容的章节可省略）：
   - `# 项目概览` — 一句话说明这个项目是做什么的
   - `## 技术栈` — 语言、框架、关键依赖
   - `## 目录结构` — 关键目录及其职责
   - `## 常用命令` — 安装、构建、测试、运行、lint 等（命令本体保留英文/原文）
   - `## 开发约定` — 代码风格、命名、测试规范、Git 流程（如能从仓库推断）
   - `## 架构要点` — 核心模块、数据流、关键设计决策
   - `## 注意事项` — 容易踩坑的地方、环境变量、外部依赖
5. **写入文件**：使用 `Write` 在仓库根目录创建/覆盖 `CLAUDE.md`。
6. **告知用户**：用一两句话总结生成了什么，并提示用户检查后按需修改。

## 写作风格

- 中文为主，技术术语首次出现时可中英对照（例如：依赖注入 (Dependency Injection)）。
- **代码块、命令、路径、标识符保留原文**，不要翻译 `npm run build`、`src/index.ts` 等。
- 简洁实用，每节控制在必要篇幅内 —— 这是给未来 Claude 看的上下文，不是给人读的说明书。
- 不要编造仓库里不存在的内容。无法从仓库推断的信息就省略，而不是猜测。
- 不要包含个人意见、营销语、emoji。

## 反例（不要这样写）

- ❌ 写成英文（除非用户明确要求英文）
- ❌ 把 `npm install` 翻译成 "节点包管理器安装"
- ❌ 复制粘贴 README 全文 —— 应当提炼
- ❌ 添加 "本项目使用了先进的微服务架构" 这类没有依据的描述
