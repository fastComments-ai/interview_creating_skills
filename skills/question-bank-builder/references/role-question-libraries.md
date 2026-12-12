# Role Question Libraries / 角色题库

Question seeds per track. Always pair with the candidate's own resume items; these are
the **role layer**, not a substitute for personalized questions.

## Frontend / 前端
- JS/TS: event loop, closures, `this`, prototype, async/await vs promises, modules.
- Framework (React/Vue): rendering, state, hooks/lifecycle, reconciliation, keys.
- Browser: DOM, reflow/repaint, caching, CORS, storage, service workers.
- Performance: Core Web Vitals, bundle size, lazy loading, virtual lists.
- Security: XSS, CSRF, CSP, same-origin, sanitization.
- Follow-ups: "Why this abstraction?", "How did you measure the improvement?",
  "What breaks on slow networks / old browsers?"

## Backend — Java / Java 后端
- JVM: memory model, GC, class loading, JIT.
- Concurrency: threads, locks, `volatile`, `synchronized`, thread pools, CAS.
- Spring: DI, AOP, transactions, MVC flow.
- DB: indexing, isolation levels, deadlocks, query plans.
- Distributed: caching, messaging, idempotency, consistency, rate limiting.
- Follow-ups: "How did you diagnose it?", "What's the failure mode at 10×?",
  "How do you guarantee exactly-once / idempotency?"

## Backend — Go / Go 后端
- Runtime: goroutine scheduling (GMP), `GOMAXPROCS`, escape analysis.
- Concurrency: channels, `select`, context cancellation, races, `sync` primitives.
- Memory: GC, allocation, slices/maps growth, leaks.
- Networking: net/http, timeouts, connection reuse.
- Microservices: gRPC, retries, backoff, observability.
- Follow-ups: "Where does it deadlock?", "How do you cap goroutines?",
  "What's your error-handling strategy?"

## Backend — C++ / C++ 后端
- Memory: RAII, smart pointers, move semantics, alignment, UB.
- Templates: SFINAE, concepts, CRTP, compile-time cost.
- Concurrency: atomics, memory order, mutex, lock-free basics.
- Performance: cache, profiling, zero-copy, SIMD.
- Build: linking, ABI, ODR.
- Follow-ups: "Where's the lifetime bug?", "Why this memory order?",
  "Hot path in a profile?"

## AI Application Development / AI 应用开发
- RAG: chunking, embeddings, retrieval, reranking, grounding, hallucination control.
- Agents: planning, tool use, memory, multi-agent, failure recovery.
- Evaluation: offline/online eval, human eval, regression, guardrails.
- Cost/latency: caching, batching, model routing, streaming.
- Safety: prompt injection, PII, moderation, access control.
- Follow-ups: "How do you measure quality?", "How do you stop prompt injection?",
  "What's the p95 cost/latency and how did you cut it?"

## Universal behavioral / 通用行为
- Conflict with a peer/manager; how resolved.
- Tight deadline; what you cut and why.
- Biggest mistake; what changed after.
- Influence without authority.
- Ambiguous goal; how you scoped it.

## Using the library
1. Pick 1–2 tracks matching the JD.
2. For each seed, write a **resume-linked** variant ("You mentioned <item>; how does
   <concept> apply?").
3. Attach 2–3 follow-ups; tag difficulty and round.
