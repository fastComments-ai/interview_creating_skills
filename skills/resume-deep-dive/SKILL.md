---
name: resume-deep-dive
description: >-
  Resume generation/polish plus real interview-experience research and multi-layer
  progressive deep-dive questioning, with PDF export. Searches the web for authentic
  interview reports ("面经") matching the target role/company, rewrites resume bullets
  to be truthfully sharp, then drills the candidate level by level. Triggers: resume
  polish, resume review, 简历润色, 简历修改, 简历生成, 真实面经, 面经搜索, 深挖,
  多层追问, export PDF, 导出 PDF, "polish my resume", "find real interview questions",
  "drill me on my resume", "帮我改简历", "搜一下面经".
license: MIT
version: 1.0.0
---

# Resume Deep Dive / 简历深挖

Polish the resume truthfully, ground preparation in **real interview reports**, then
deep-dive the candidate with progressive questioning. Export to PDF on request.

## When to use
- "Polish/rewrite my resume." "Find real interview questions for <role> at <company>."
- "Drill me on my resume, go deeper each round." "Export to PDF."

## Workflow

### Step 1 — Intake
Collect: resume, target role/company, seniority, and any known interview format.
Ask ≤3 questions if unclear.

### Step 2 — Resume polish (truthful)
- Rewrite bullets with **Action + Object + Method + Metric**.
- Remove filler; cut adjectives that claim without proof.
- Keep the candidate's real scope; never invent employers, titles, or numbers.
- Flag weak bullets with `[needs evidence]` instead of fabricating.
- Offer a **before → after** table so the user can approve each change.

### Step 3 — Real 面经 research (web search)
- Search for authentic interview reports for the target role/company.
- Use queries like: `<company> <role> 面经`, `<role> interview questions 2025`,
  `<company> interview experience site:...`; vary languages and sources.
- **Verify** what you cite; distinguish official/aggregated/community sources.
- Summarize recurring themes: rounds, question types, difficulty, red flags.
- If web access is unavailable, say so and fall back to role-standard questions.

> See `references/deep-dive-ladder.md` for the questioning method.

### Step 4 — Multi-layer progressive deep dive
Build a **ladder per resume claim** (5 levels):
1. Clarify the claim.
2. How it was done.
3. Why that choice.
4. Trade-off / metric.
5. Failure, scale, or redesign.

Drill one rung at a time; increase difficulty across rounds. Mix in questions derived
from the real 面经 research.

### Step 5 — PDF export
- Produce a clean Markdown/HTML version (resume or prep pack), then convert to PDF
  using an available tool (e.g., `pandoc`, headless Chrome, or a PDF library).
- Name files clearly, e.g. `resume.<role>.<date>.pdf`, `interview-pack.<role>.pdf`.
- If no PDF tool exists, deliver print-ready Markdown/HTML and say how to export.

## Output
1. Polished resume (before/after diff + final).
2. Real 面经 research summary (sources + recurring themes).
3. Deep-dive ladder + drill transcript.
4. Optional PDF export.

## Guardrails
- Truthful edits only; never fabricate experience or metrics.
- Cite web sources; note uncertainty and dates.
- Tell the user when research access is limited.
- Prefer strong-but-honest phrasing over keyword stuffing.

---

## 中文版

**简历深挖**：真实地润色简历 → 用**真实面经**作为依据 → 多层递进追问 → 按需导出 PDF。

### 何时使用
「帮我改简历 / 润色简历」「搜目标岗位/公司的真实面经」「顺着简历一层层深挖我」
「导出 PDF」。

### 流程
1. **收集**：简历、目标岗位/公司、职级、已知面试形式；不清时最多问 3 个问题。
2. **简历润色（真实）**：按「动词 + 对象 + 方法 + 指标」改写；删空话与无证据形容词；
   保留真实职责，绝不编造公司/头衔/数字；弱条目标 `[需补充证据]`；给出**修改前 → 修改后**
   对照表，逐条确认。
3. **真实面经检索（联网）**：检索目标岗位/公司的真实面经（如 `<公司> <岗位> 面经`、
   `<role> interview questions 2025`，中英文与多来源）；**核实**来源，区分官方/聚合/社区；
   总结高频轮次、题型、难度与红旗；无联网能力时说明，并回退到岗位通用题库。
4. **多层递进深挖**（见 `references/deep-dive-ladder.md`）：每条简历要点建 5 层梯子——
   澄清 → 怎么做 → 为什么 → 权衡/指标 → 失败/规模化/重做；一次一问，逐轮加难；混入
   面经衍生问题。
5. **导出 PDF**：先做干净 Markdown/HTML，再用可用工具（pandoc、无头 Chrome 或 PDF 库）
   转 PDF，文件命名清晰（如 `简历.<岗位>.<日期>.pdf`）；无 PDF 工具时交付可打印版本并说明。

### 产出
润色简历（前后对照 + 终稿）、真实面经摘要（来源 + 高频主题）、深挖梯子与问答记录、
可选 PDF。

### 边界
只做真实修改，不编造经历/数字；引用来源并标注不确定性；联网受限要明说；宁可诚实有力，
不要关键词堆砌。
