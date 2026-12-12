---
name: project-code-walkthrough
description: >-
  Turns a project repository into a source-code walkthrough plus interview Q&A, maps
  resume bullets to likely follow-ups, and locates the matching code (file/function/
  line). Helps candidates explain their own code like an interviewer would probe it.
  Triggers: project interview, source walkthrough, code walkthrough, 源码导学,
  项目面试, 代码定位, 追问定位, 顺着简历看代码, "explain my project for interviews",
  "turn my repo into interview questions", "把项目讲给面试官", "这个项目面试怎么讲".
license: MIT
version: 1.0.0
---

# Project Code Walkthrough / 项目源码导学与追问定位

Turn a repo into (1) an architecture walkthrough an interviewer can follow, and
(2) a code-located Q&A set that anticipates follow-ups on the resume.

## When to use
- "Explain my project/repo for interviews."
- "What will they ask about this project, and where's the code?"
- 触发语：「项目面试怎么讲」「源码导学」「顺着简历要点看代码」「追问定位」。

## Workflow

### Step 1 — Repo reconnaissance
- Identify: language(s), build system, entry points, top-level layout.
- Read `README`, manifests (`package.json`, `go.mod`, `pom.xml`, `Cargo.toml`,
  `requirements.txt`, etc.), and CI config.
- Produce a **repo map**: modules → responsibility.

### Step 2 — Architecture walkthrough
Explain in this order (interviewer-friendly):
1. What problem it solves; who uses it.
2. High-level architecture + data/control flow.
3. Key modules and why they're separated.
4. Storage/state, external services, failure handling.
5. Trade-offs, known limits, what you'd change.

Keep it to a **5-minute spoken version** plus a deeper appendix.

### Step 3 — Resume-to-code mapping
For each resume bullet tied to this repo:
- Locate the code that backs the claim.
- Note the **file / function / class / line range**.
- Identify the "impressive part" (algorithm, design, perf, reliability).

### Step 4 — Predict follow-ups + locate code
For each bullet, produce likely follow-ups and the code location:
| Resume bullet | Likely follow-up | Where the code lives | Talking point |
|---|---|---|---|

Common probes:
- "Show me where <feature> is implemented." → path:line.
- "Why this design over X?" → design note / comment / commit.
- "What's the complexity / perf?" → hot path + measurement.
- "What breaks at scale / on failure?" → error handling, limits.
- "What did *you* write vs the team?" → diff/commits if available.

### Step 5 — Practice script
- 5-min project intro.
- 10 likely questions with model answer skeleton (not a script).
- Code-reading drill: open a file and explain it aloud.

> Template: `references/walkthrough-template.md`.

## Output
1. Repo map.
2. Architecture walkthrough (5-min + deep).
3. Resume→code table.
4. Follow-up→code-location table.
5. Practice script.

## Guardrails
- Read the actual code; do not invent file paths, functions, or behavior.
- Cite `path:line` precisely so the candidate can verify.
- Distinguish the candidate's contributions from the team's when evidence allows.
- If the repo is too large, prioritize files tied to resume claims first.

---

## 中文版

**项目源码导学与追问定位**：把仓库转成（1）面试官听得懂的架构导览，（2）带代码定位的
问答集，并顺着简历要点预判追问、定位到对应代码。

### 何时使用
「项目面试怎么讲」「源码导学」「顺着简历要点看代码」「追问定位」。

### 流程
1. **仓库侦察**：识别语言、构建系统、入口、顶层结构；读 README、依赖清单、CI；产出
   「仓库地图」（模块 → 职责）。
2. **架构导览**：按面试官友好顺序讲——解决什么问题/谁在用 → 架构与数据控制流 → 关键模块
   及拆分原因 → 存储/外部服务/容错 → 权衡、已知限制、会怎么改。做到**5 分钟口述版** + 深版。
3. **简历→代码映射**：每条与仓库相关的简历要点，定位支撑代码，记录**文件/函数/类/行号**，
   指出「亮点」（算法/设计/性能/可靠性）。
4. **预判追问 + 定位代码**：每条要点产出「可能追问 → 代码位置 → 话术」表；常见追问：
   功能在哪实现（path:line）、为何这样设计、复杂度/性能、规模化与失败、哪些是你写的。
5. **练习脚本**：5 分钟项目介绍、10 个高频问题（给答案骨架而非逐字稿）、读码口述练习。

### 产出
仓库地图、架构导览（5 分钟 + 深版）、简历→代码表、追问→代码位置表、练习脚本。

### 边界
读真实代码，不臆造路径/函数/行为；精确标注 `path:line` 便于核对；区分个人与团队贡献；
仓库过大时优先处理与简历要点相关的文件。
