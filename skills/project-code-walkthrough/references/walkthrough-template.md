# Walkthrough Template / 导览模板

## 1. Repo map

```markdown
| Module / dir | Responsibility | Key files |
|---|---|---|
| src/api | HTTP handlers | src/api/router.go |
| src/core | business logic | src/core/service.ts |
```

## 2. Architecture walkthrough

```markdown
### What it does (30s)
<problem, users, one-line value>

### Architecture (2 min)
<diagram-in-words: components + data/control flow>

### Key modules (1 min)
<module → why separate>

### Storage / external / failures (1 min)
<datastores, services, error handling>

### Trade-offs & limits (30s)
<what you'd change, known constraints>
```

## 3. Resume → code table

```markdown
| # | Resume bullet | Backing code (path:line) | Impressive part |
|---|---|---|---|
| 1 | "Built real-time sync" | src/sync/engine.ts:42-180 | CRDT merge |
```

## 4. Follow-up → code location

```markdown
| Likely follow-up | Where to look | Talking point |
|---|---|---|
| "How do you handle conflicts?" | src/sync/merge.ts:10 | CRDT + tests |
| "What's the perf cost?" | bench/sync.md | O(n) per op |
| "What fails at scale?" | src/sync/limit.ts:5 | backpressure |
```

## 5. Practice script

```markdown
### 5-minute intro
1. Problem & users
2. Architecture in one breath
3. My specific contribution
4. Hardest decision + trade-off
5. What I'd redo

### 10 likely questions
1. ...
   - skeleton: <point 1> / <point 2> / <point 3>
```

## 6. Code-reading drill
Pick one file tied to a resume claim; explain aloud:
- purpose, inputs/outputs, control flow, edge cases, complexity.
- Then answer: "Where would you change this to handle 10× load?"
