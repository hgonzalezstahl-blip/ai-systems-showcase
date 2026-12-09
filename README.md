# AI Systems Showcase

**Hector Gonzalez-Stahl** · AI Adoption & Enterprise Transformation Leader
[steelworthpartners.com](https://steelworthpartners.com) · [LinkedIn](https://www.linkedin.com/in/hector-gonz/) · M.S. AI Management & Policy, Purdue University (expected 2027)

I build governed multi-agent AI systems and use them to run real work: engineering delivery, business operations, research, and knowledge management. The production repositories are private; this showcase documents the architecture and the patterns that make them safe to operate. Live demos are available on request.

## Guided tour (10 minutes)

If you want to understand these systems in one pass, read in this order:

1. **Architecture overview.** The [System 1 diagram](#system-1-claude-arsenal-personal-multi-agent-framework) below shows the shape every system here shares: orchestrator, specialist agents, deterministic gates, persistent memory.
2. **Least privilege as code.** [examples/agent-definition.md](examples/agent-definition.md) is a full, sanitized agent definition showing how a tools allowlist makes the permission boundary physical rather than aspirational.
3. **Untrusted-input isolation.** [patterns/untrusted-input-isolation.md](patterns/untrusted-input-isolation.md) shows how external content is parsed without ever becoming instructions.
4. **Deterministic gates.** [patterns/deterministic-gates.md](patterns/deterministic-gates.md) covers why a process reporting success is not evidence, and how ground-truth verification catches the failures that self-reports hide.
5. **Provenance.** [patterns/provenance-gates.md](patterns/provenance-gates.md) shows how every externally-facing claim is traced to a source line before anything ships.
6. **Memory governance.** [patterns/memory-governance.md](patterns/memory-governance.md) covers how agent-written memory is kept from silently becoming truth: supersede-never-overwrite, demand-driven verification, and a lint that had to fail before it was trusted.
7. **Fleet registry.** [patterns/fleet-registry.md](patterns/fleet-registry.md) shows how one validated file, checked daily against the live machines, keeps every automation on the right machine and account, and moves work before a weekly limit stops it.

---

## System 1: Claude Arsenal (personal multi-agent framework)

A multi-agent system built on Claude Code that runs my engineering and business workflows end to end.

- **35 specialist agents** organized under domain orchestrators: engineering (architecture, backend, frontend, database, integration, testing, security, performance, observability, DevOps, debugging), marketing, finance, UX persona testing, competitive research, and a defensive prompt red-team agent.
- **57 skills** acting as deterministic quality gates: code review, adversarial review, systems diagnosis, no-fabrication provenance checks, retrospective learning capture. Plus **9 path-scoped rule files** that load domain conventions on demand.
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

*Counts are computed from the live source tree at the time of writing (35 agent definitions, 57 skills, 9 rule files), never estimated or rounded up. Stating a computed number is itself one of the system's provenance rules.*

## System 2: Personal AI Second Brain

An agentic RAG system over a 370+ document markdown knowledge hive.

- **Hybrid retrieval**: BM25 keyword, vector, and hypothetical-document (HyDE) search over indexed collections.
- **Isolated untrusted-input readers**: emails, scraped pages, transcripts, and third-party documents are parsed by sandboxed reader agents that treat content strictly as data, a working defense against prompt injection.
- **Provenance discipline**: durable claims carry citations to their source; a no-fabrication gate maps every externally-facing claim to a sourced line before anything ships.
- **Privacy engineering**: classification of every store (public, private, guarded), leak registers checked before external output, and automated nightly maintenance (triage, lint, index refresh) via scheduled headless agents.

```mermaid
flowchart LR
    S[External sources<br/>email · web · transcripts] --> IR[Isolated readers<br/>data-only contract]
    IR --> H[(Markdown hive<br/>cited claims)]
    Q[Question] --> RET[Hybrid retrieval<br/>BM25 · vector · HyDE]
    H --> RET
    RET --> A[Cited answer]
    N[Nightly maintenance<br/>triage · lint · reindex] --> H
```

## System 3: RebornOS (AI operations for a real business)

A company brain and AI ops layer running a live hospitality operation.

- **Two-bot architecture**: a guest-facing bot and a manager bot on a VPS, wired to an LLM, the property-management-system API, and a Supabase knowledge corpus.
- **26 operational skills across 7 departments**, from guest messaging to maintenance dispatch.
- **Reliability engineering**: fail-closed tool-loading guards (a session that cannot load its tools refuses to start rather than running degraded), session queuing, and deduplication.
- The replication pattern is documented so the system can be stood up for other businesses.

```mermaid
flowchart LR
    G[Guest messages<br/>untrusted input] --> GB[Guest bot<br/>reader posture]
    M[Manager] --> MB[Manager bot]
    GB --> K[(Knowledge corpus)]
    MB --> K
    GB --> P[PMS API]
    MB --> P
    FC[Fail-closed guard<br/>no tools = no session] -.-> GB
    FC -.-> MB
```

## System 4: Agentic job-application pipeline

An evaluator-optimizer pipeline that turns job sourcing into interview-ready applications.

- Multi-channel sourcing (API scrapers, job boards, email digest parsing through isolated readers) with a calibrated scoring rubric.
- Document generation gated by a **reader panel**: simulated ATS screener, recruiter, HR partner, and hiring manager must all advance a package before it ships; failures loop back with required fixes.
- **Human-in-the-loop submission**: a browser agent fills applications from a canonical profile and stops before the final click. Questions without a sourced answer go to a human. Once every answer is known, the orchestrating agent, a Claude Code session, makes the final click under the human's standing approval.
- Cell-level Google Sheets integration (own OAuth client, Sheets API) keeps a single source of truth between local state and cloud trackers.

```mermaid
flowchart LR
    SRC[Sourcing<br/>APIs · boards · email digests] --> IR[Isolated readers] --> SC[Scoring rubric]
    SC --> GEN[Document generator]
    GEN --> RP{Reader panel<br/>ATS · recruiter · HR · HM}
    RP -->|must-fix| GEN
    RP -->|all advance| HS[Submit under human approval]
    HS --> T[(Tracker, single source of truth)]
```

## System 5: Switchboard (capacity-aware routing and fleet control)

The control plane for the systems above. It decides which engine each routine step runs on, and which machine and account each automation runs under.

- **Evidence-gated routing.** Workflows stay in code. At each step that needs judgment (classify, extract, score, draft), they call one client. It routes by a table that only test results may change: a new engine first runs in shadow beside the current one, then on a small share of live runs, then as the default, each stage behind a kill switch. The client also refuses any engine that the sensitivity tier of the step's data does not allow. A measured baseline started it: 62.8% of measured usage ran on the most expensive model, and 13 of 226 sessions accounted for 69.8% of it.
- **One fleet registry.** Every host, subscription account, workload and shared resource lives in one validated file. A check run on each machine compares it with that machine, and a load model projects each account's week, so work moves before a limit stops it. See [patterns/fleet-registry.md](patterns/fleet-registry.md).
- **Measured readiness.** A read-only audit of 60 planned and running workloads across 5 hosts found, for example, that 3 of 7 recent unattended job runs were skipped because they shared a browser profile with interactive work. The chosen fix, one profile per unattended workload, is not yet live: it was first verified flag by flag against the installed tool versions.
- **Privacy at every boundary.** Account logins are registered by an attended check that proves it starts no session and stores only a hash. Every push is scanned for keys, contact details and leak-register terms, and account ids are caught by hashing candidates against the stored hashes, so nobody handles a raw id.
- **Status, December 2026.** The routing client, its contracts and the account registry are built and reviewed. Routes stay off until their probes pass, so no production traffic is routed yet. The fleet registry, its drift check and the load model are built and tested. Their first security review failed on one high-severity finding, so a fix and a fresh review come before the daily schedule.
- **Read more.** The architecture, the safety engineering, what is built and what is not, and the lessons so far are in [systems/switchboard.md](systems/switchboard.md).

```mermaid
flowchart LR
    W[Workloads<br/>tasks · loops · crons · CI · headless runs] --> REG[(Fleet registry<br/>hosts · accounts · resources · policies)]
    REG --> CHK{Daily check<br/>drift · login lane · privacy}
    CHK -->|RED or new AMBER| AL[Alert to the owner]
    STEP[Fuzzy step] --> LLM[One client]
    LLM --> RT{Routing table<br/>tier gate · probe results only}
    RT --> ENG[Cheapest engine that passed]
    ENG --> MET[(Usage meter · weekly budget brake)]
    MET --> LOAD[Load model<br/>headroom per account]
    LOAD -->|lane runs short| MV[Move a whole workload]
```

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

These principles are operated as a five-part governance suite:

| Governance layer | Implementation |
|---|---|
| **Memory governance** | Agent-written memory is versioned, corrected by supersession (never overwritten), and verified on demand via a read-path pull log; see [patterns/memory-governance.md](patterns/memory-governance.md) |
| **Access governance** | Scheduled audits of repository visibility, collaborator grants, and share links against declared intent, so permission drift is detected instead of discovered |
| **Privacy governance** | Every store carries a classification (public, private, guarded); leak registers of never-ship items are checked against the final artifact, not the draft |
| **Process provenance** | Runs-before-prose: write-ups transcribe on-disk run artifacts, and deterministic gates verify ground truth instead of trusting a process's self-report |
| **Cost and model governance** | Every agent spawn is right-sized by model and reasoning effort, with quality floors below which security and architecture work never drops |

---

*This repository contains architecture documentation and pattern writeups only. See [patterns/](patterns/) for implementation-level detail and [examples/](examples/) for a sanitized agent definition.*
