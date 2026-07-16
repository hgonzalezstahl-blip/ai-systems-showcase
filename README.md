# AI Systems Showcase

**Hector Gonzalez-Stahl** · AI Adoption & Enterprise Transformation Leader
[steelworthpartners.com](https://steelworthpartners.com) · [LinkedIn](https://www.linkedin.com/in/hector-gonz/) · M.S. AI Management & Policy, Purdue University (expected 2027)

I build governed multi-agent AI systems and use them to run real work: engineering delivery, business operations, research, and knowledge management. The production repositories are private; this showcase documents the architecture and the patterns that make them safe to operate. Live demos are available on request.

---

## System 1: Claude Arsenal (personal multi-agent framework)

A multi-agent system built on Claude Code that runs my engineering and business workflows end to end.

- **40+ specialist agents** organized under domain orchestrators: engineering (architecture, backend, frontend, database, integration, testing, security, performance, observability, DevOps, debugging), marketing, finance, UX persona testing, competitive research, and a defensive prompt red-team agent.
- **50+ skills** acting as deterministic quality gates: code review, adversarial review, systems diagnosis, no-fabrication provenance checks, retrospective learning capture.
- **Model tiering and cost routing**: every agent spawn is right-sized (model and reasoning effort per task) with quality floors for security and architecture work.
- **Compounding memory**: persistent cross-session memory, post-ship retrospectives, and a self-improving loop that converts recurring patterns into reusable skills.

```mermaid
flowchart LR
    U[Task] --> O{Domain orchestrator}
    O --> A1[Specialist agents]
    A1 --> G[Quality gates<br/>review · security · QA · provenance]
    G -->|fail| A1
    G -->|pass| D[Deliverable]
    D --> R[Retrospective] --> M[(Persistent memory)]
    M --> O
```

## System 2: Personal AI Second Brain

An agentic RAG system over a 370+ document markdown knowledge hive.

- **Hybrid retrieval**: BM25 keyword, vector, and hypothetical-document (HyDE) search over indexed collections.
- **Isolated untrusted-input readers**: emails, scraped pages, transcripts, and third-party documents are parsed by sandboxed reader agents that treat content strictly as data, a working defense against prompt injection.
- **Provenance discipline**: durable claims carry citations to their source; a no-fabrication gate maps every externally-facing claim to a sourced line before anything ships.
- **Privacy engineering**: classification of every store (public, private, guarded), leak registers checked before external output, and automated nightly maintenance (triage, lint, index refresh) via scheduled headless agents.

## System 3: RebornOS (AI operations for a real business)

A company brain and AI ops layer running a live hospitality operation.

- **Two-bot architecture**: a guest-facing bot and a manager bot on a VPS, wired to an LLM, the property-management-system API, and a Supabase knowledge corpus.
- **26 operational skills across 7 departments**, from guest messaging to maintenance dispatch.
- **Reliability engineering**: fail-closed tool-loading guards (a session that cannot load its tools refuses to start rather than running degraded), session queuing, and deduplication.
- The replication pattern is documented so the system can be stood up for other businesses.

## System 4: Agentic job-application pipeline

An evaluator-optimizer pipeline that turns job sourcing into interview-ready applications.

- Multi-channel sourcing (API scrapers, job boards, email digest parsing through isolated readers) with a calibrated scoring rubric.
- Document generation gated by a **reader panel**: simulated ATS screener, recruiter, HR partner, and hiring manager must all advance a package before it ships; failures loop back with required fixes.
- **Human-in-the-loop submission**: a browser agent fills applications from a canonical profile; a human reviews and clicks every submit.
- Cell-level Google Sheets integration (own OAuth client, Sheets API) keeps a single source of truth between local state and cloud trackers.

---

## Governance and safety by design

The common thread, and the subject of my graduate work in AI management and policy:

| Principle | Implementation |
|---|---|
| Untrusted input never becomes instructions | Isolated reader agents, data-only parsing contracts |
| No fabricated claims | Provenance maps: every external claim traces to a sourced line |
| Humans gate irreversible actions | Approval gates on submissions, sends, deletions, and payments |
| Least privilege | Per-agent tool allowlists; secrets never enter repositories or memory |
| Adversarial verification | Red-team agent for prompts, refute-first review panels for findings |
| Cost governance | Model tiering per task with quality floors for critical work |

---

*This repository contains architecture documentation and pattern writeups only. See [patterns/](patterns/) for implementation-level detail.*
