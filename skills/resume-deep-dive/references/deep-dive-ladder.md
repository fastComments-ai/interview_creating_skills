# Deep-Dive Ladder & 面经 Research / 深挖梯子与面经检索

## A. Research real 面经 (web search)

### Query patterns
- Chinese: `<公司> <岗位> 面经`, `<岗位> 面试题 2025`, `<公司> 面试 几轮 难度`.
- English: `<company> <role> interview questions`, `<role> interview experience 2025`,
  `<company> interview process rounds`.
- Add `site:` to target known sources (job boards, forums, blogs).
- Vary seniority: intern / new grad / mid / senior / staff / manager.

### What to extract
| Theme | Capture |
|---|---|
| Rounds | Count, order, format (screen/onsite/panel/take-home) |
| Question types | Coding, case, behavioral, system design, domain |
| Difficulty | Distribution and hardest topics |
| Red flags | Ghosting, trick questions, culture signals |
| Recurring asks | Same question across reports |

### Verification
- Prefer dated, specific, first-person reports.
- Cross-check across ≥2 independent sources when possible.
- State source type and date; never present one anecdote as fact.

## B. The 5-level ladder

For each resume claim:

| Level | Goal | Example prompt |
|---|---|---|
| L1 Clarify | Confirm scope & your role | "What exactly did you own?" |
| L2 How | Method & steps | "Walk me through how you did it." |
| L3 Why | Reasoning & alternatives | "Why this approach over others?" |
| L4 Trade-off | Cost, metric, impact | "What did it cost? What improved, by how much?" |
| L5 Edge/Failure | Robustness & learning | "What breaks at 10×? What would you redo?" |

### Progression rule
- Round 1: L1–L2. Round 2: L3. Round 3: L4–L5.
- If an answer is weak at level N, drop back one and rebuild before advancing.
- Mix in 面经-derived questions to stay role-accurate.

## C. PDF export

1. Build a clean Markdown/HTML document (resume or prep pack).
2. Convert:
   - `pandoc input.md -o output.pdf` (with a suitable engine), or
   - headless Chrome print-to-PDF, or
   - a PDF library in the user's language.
3. Verify the PDF opens and pagination is sane.
4. Name: `resume.<role>.<YYYY-MM-DD>.pdf`, `interview-pack.<role>.pdf`.
5. No PDF tool? Deliver print-ready HTML/Markdown + one-line export instructions.
