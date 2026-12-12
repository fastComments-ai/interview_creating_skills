---
name: question-bank-builder
description: >-
  Builds an interview question bank ("机经/题单") from resume items: extract each
  claim into a master question plus a follow-up checklist, then simulate multi-round
  follow-ups. Includes role libraries for frontend, Java/Go/C++ backend, and AI
  application development, and adapts to any other role. Triggers: question bank,
  interview questions from resume, 简历题单, 主问题, 追问清单, 逐轮追问, 面试题库,
  前端面试, Java 后端, Go 后端, C++ 后端, AI 应用开发, "make questions from my resume",
  "生成面试题", "按简历出题", "追问怎么答".
license: MIT
version: 1.0.0
---

# Question Bank Builder / 简历题单与逐轮追问

Convert a resume into a **question bank**: every bullet becomes a master question and
a follow-up checklist; then rehearse round by round. Works for any role, with deep
libraries for common tech tracks.

## When to use
- "Turn my resume into interview questions."
- "Generate master questions and follow-up lists."
- "Simulate the next round of follow-ups."
- 触发语：「按简历出题」「生成题单/机经」「追问清单」「逐轮追问」。

## Workflow

### Step 1 — Extract resume items
- Split the resume into atomic **items** (one claim each).
- Tag each: role-relevant? technically deep? behavioral? domain?
- Drop duplicates; merge related bullets.

### Step 2 — Master question per item
For each item write **one** primary question an interviewer would lead with, e.g.
- Project: "Walk me through <project> and your specific role."
- Metric: "You claim <metric>; how did you measure it?"
- Skill: "You list <skill>; describe a hard problem you solved with it."

### Step 3 — Follow-up checklist per item
Give 4–8 likely follow-ups grouped by intent:
- **Scope**: your role vs team.
- **Method**: how, step by step.
- **Why**: alternatives, trade-offs.
- **Metric**: baseline, measurement, impact.
- **Edge**: failure, scale, security, cost.
- **Behavioral**: conflict, deadline, mistake.

Format as a checklist the candidate can self-test.

### Step 4 — Round simulation
Structure by interview rounds (adjust to the company's actual process):
- Round 1 — screen: fit + one deep item.
- Round 2 — technical/core: depth + breadth on the role's core.
- Round 3 — system/case: design or scenario.
- Round 4 — behavioral/manager: ownership, conflict, growth.

For each round, pick items + role-library questions (see
`references/role-question-libraries.md`). Ask one at a time; log answers.

### Step 5 — Score & iterate
Score with the shared rubric (structure/evidence/depth/communication/honesty) and
regenerate the bank to target weak items.

## Role libraries
`references/role-question-libraries.md` covers:
- **Frontend** (JS/TS, framework, browser, performance, security).
- **Backend — Java** (JVM, concurrency, Spring, DB, distributed).
- **Backend — Go** (goroutine/channel, memory, net, microservices).
- **Backend — C++** (memory, templates, concurrency, performance).
- **AI application dev** (RAG, agents, eval, latency/cost, safety).

For other roles (product, ops, data, design, sales, finance, HR…), derive questions
from the JD + resume using the same master-question + follow-up pattern.

## Output
- **Bank table**: item → master question → follow-ups → round tag → difficulty.
- Per-round drill sheets.
- Gap list (items with weak evidence).

## Guardrails
- Ground every question in a real resume item or JD requirement.
- Do not reveal the answer key to the candidate before they attempt it.
- Keep questions role-accurate; avoid trivia unrelated to the job.

---

## 中文版

**简历题单与逐轮追问**：把简历拆成原子条目，每条生成「主问题 + 追问清单」，再按轮次演练。
适用于任意岗位，并对常见技术方向提供深库。

### 何时使用
「按简历出题」「生成题单/机经」「给我追问清单」「逐轮追问」。

### 流程
1. **提取简历条目**：拆成原子 claim，标注相关度/技术深度/行为/领域，去重合并。
2. **主问题**：每条写一个面试官最可能的开场问题（项目/指标/技能三类）。
3. **追问清单**：每条 4–8 个追问，按意图分组——范围（你的角色）、方法、为什么、指标、
   边界（失败/规模/安全/成本）、行为（冲突/截止/失误）；做成可自测清单。
4. **逐轮模拟**：按公司真实流程分轮（初筛 → 技术核心 → 系统/案例 → 行为/主管）；每轮挑
   条目 + 角色库问题（见 `references/role-question-libraries.md`），一次一问并记录。
5. **评分迭代**：用统一量表（结构/证据/深度/表达/诚实）打分，针对弱项重出题。

### 角色库
覆盖：前端、后端（Java / Go / C++）、AI 应用开发。其他岗位（产品、运营、数据、设计、
销售、财务、HR 等）按「主问题 + 追问」同一模式，从 JD + 简历推导。

### 产出
题库表（条目 → 主问题 → 追问 → 轮次 → 难度）、分轮练习单、缺口清单。

### 边界
每题都要有简历条目或 JD 依据；作答前不剧透答案；避免与岗位无关的冷知识。
