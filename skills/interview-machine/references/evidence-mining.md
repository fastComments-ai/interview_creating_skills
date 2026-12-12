# Evidence Mining / 证据挖掘

Turn resume lines and project docs into **defensible story units**.

## 1. Sources to read
- Resume / CV (any format).
- Project docs: `.docx`, `.xlsx`, `.md`, PDF, repo READMEs.
- For `.docx`/`.xlsx`: use a tool or script to extract text/tables; don't guess contents.
- Metrics dashboards, PR descriptions, design docs, postmortems.

## 2. Claim extraction
A **claim** is any resume statement that asserts ability or impact. For each claim, extract:

| Field | Prompt |
|---|---|
| Situation | What was the context/constraint? |
| Task | What were you responsible for? |
| Action | What did *you* specifically do? |
| Result | What changed? Quantify if possible. |
| So-what | Why does this matter to the target role? |
| Evidence | Where is this backed (doc/metric/code)? |

## 3. Evidence Table template

```markdown
| # | Claim (resume line) | S | T | A | R (metric) | So-what | Evidence source | Strength |
|---|---|---|---|---|---|---|---|---|
| 1 | "Cut checkout latency 40%" | ... | ... | ... | -40% p95 | scale/reliability | dashboard, PR #123 | strong |
```

Strength scale: **strong** (metric + your action clear) / **partial** (some proof) / **gap** (claim without backing).

## 4. Quantification ladder
If a number is missing, help estimate honestly, label as estimate:
- Absolute → relative ("from 2s to 1.2s" → "−40%").
- Volume → rate ("10k rows" → "per day").
- Team → personal share ("I led 3 of 8 modules").
- Time → leverage ("shipped in 2 weeks vs 6-week plan").

## 5. Weak-claim fixes
- **No metric** → find or estimate; else downgrade wording ("contributed to").
- **Vague action** → force a verb + object + method ("designed X using Y").
- **Team credit** → clarify your slice; interviewers probe this.
- **Unverifiable** → drop or mark `[TBD]`; never fabricate.

## 6. Output
- One Evidence Table per candidate (Markdown or CSV).
- A short "interview risk" list: claims most likely to be challenged.
