# Interview Creating Skills

A bilingual (English / 中文) skill collection for **building interview preparation material ("面经 / 机经") for any job**. Designed to run as **Claude skills** or with any general-purpose agent that can read `SKILL.md` files and use tools (file reading, web search, code reading, PDF export).

The goal: turn a candidate's resume, project repositories, and a target job description into a **structured, evidence-based, deeply layered interview question bank** plus rehearsal and review workflows — for **any role**, not just software.

> 一套中英双语的「面试机经制作」技能集，面向**任意岗位**：把简历、项目源码、目标 JD 转化为结构化、有证据支撑、层层递进的面试题库，并配套模拟面试、复盘与 Offer 比较。

## Skills

| Skill | What it does | 技能说明 |
|---|---|---|
| [`skills/interview-machine`](skills/interview-machine/SKILL.md) | End-to-end prep: mine evidence from Word/Excel, role-based prep, mock interviews (standard / intensive / high-pressure), retrospective, offer comparison. Covers product, operations, data analysis, tech, AI product & management. | 全流程备面：从 Word/Excel 挖掘项目证据、按岗位备面、模拟面试（标准/强化/高压）、复盘、Offer 比较。 |
| [`skills/resume-deep-dive`](skills/resume-deep-dive/SKILL.md) | Resume generation/polish + real interview-experience web search + multi-layer progressive deep-dive questioning + PDF export. | 简历生成/润色 + 联网搜真实面经 + 多层递进深挖 + 导出 PDF。 |
| [`skills/question-bank-builder`](skills/question-bank-builder/SKILL.md) | Extract resume items → master questions + follow-up checklists; per-round follow-up simulation for frontend, Java/Go/C++ backend, and AI application development. | 提炼简历条目 → 主问题与追问清单；前端、Java/Go/C++ 后端、AI 应用开发逐轮追问模拟。 |
| [`skills/project-code-walkthrough`](skills/project-code-walkthrough/SKILL.md) | Turn a project repository into a source-code walkthrough and interview Q&A; follow resume points to likely follow-ups and locate the matching code. | 把项目仓库转成源码导学与面试问答；顺着简历要点预判追问并定位对应代码。 |

## How the skills fit together

```
Resume + JD + Project repo
        │
        ├─ resume-deep-dive ......... polish resume, pull real 面经, build deep-dive ladder
        ├─ question-bank-builder .... resume item → main Q + follow-ups, per-round drills
        ├─ project-code-walkthrough . repo → walkthrough + code-located Q&A
        └─ interview-machine ........ orchestrate mock rounds, review, offer comparison
```

Use them independently, or let `interview-machine` orchestrate the full loop:
**evidence → question bank → mock → retrospective → offer decision**.

## Design principles

1. **Evidence first.** Every question should trace back to a resume claim, a JD requirement, or real interview experience — never invented filler.
2. **Layered depth.** Start broad, then drill down 3–5 levels ("why / how / what if / trade-off / failure mode").
3. **Any role.** Role playbooks are examples, not limits. Adapt to the JD.
4. **Bilingual.** Every skill ships English and 中文 content with matching trigger words.
5. **Tool-agnostic.** Plain Markdown; works with Claude, other agent runtimes, or manual use.
6. **Do-no-harm / honesty.** Flag gaps and weak claims rather than fabricating experience.

## Usage

**Claude / agent runtimes:** point the runtime at `skills/` (each skill is a folder with a `SKILL.md`), or copy a skill folder into your skills directory.

**Manual / any agent:** open the relevant `SKILL.md`, follow the workflow, and use the files under `references/`.

## Language

Each `SKILL.md` is bilingual: an English body followed by a `## 中文版` section. The YAML `description` includes both English and Chinese trigger keywords so the skill activates in either language.

## License

[MIT](LICENSE) © 2026 fastComments-ai
