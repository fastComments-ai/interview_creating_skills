# Skills Index / 技能索引

This folder contains one directory per skill. Each directory has a `SKILL.md`
(bilingual: English body + `## 中文版` section) and optional `references/`.

| Directory | Skill | 用途 |
|---|---|---|
| `interview-machine/` | Interview Machine | Orchestrates the full prep loop: evidence → bank → mock → review → offer. |
| `resume-deep-dive/` | Resume Deep Dive | Resume polish, real-面经 search, layered deep-dive, PDF export. |
| `question-bank-builder/` | Question Bank Builder | Resume items → main questions + follow-ups; per-role round drills. |
| `project-code-walkthrough/` | Project Code Walkthrough | Repo → source walkthrough + code-located interview Q&A. |

## Choosing a skill / 如何选择

- **"I have a resume and a JD, help me get ready end-to-end."**
  → `interview-machine`
- **"Polish my resume and drill me increasingly deep, with real interview experiences."**
  → `resume-deep-dive`
- **"Turn my resume bullets into a question bank with follow-ups per role/round."**
  → `question-bank-builder`
- **"Explain my project code like an interviewer and predict follow-ups on my resume."**
  → `project-code-walkthrough`

## Adding a new skill

1. Create `skills/<slug>/SKILL.md`.
2. Frontmatter must include `name` and `description` (bilingual trigger keywords).
3. Add reference material under `skills/<slug>/references/`.
4. Update this index and the top-level `README.md`.
