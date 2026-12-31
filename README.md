# AI Systems Showcase

**Hector Gonzalez-Stahl** · AI Adoption & Enterprise Transformation Leader
[LinkedIn](https://www.linkedin.com/in/hector-gonz/) · M.S. AI Management & Policy, Purdue University (expected 2027)

I build governed multi-agent AI systems and use them for real work: engineering delivery, research, and knowledge management. The production repositories are private; this showcase documents the architecture and the patterns that make them safe to operate.

The question behind all of it: when AI works from written knowledge, who decides which version is true, and how does it stay true?

## Guided tour (10 minutes)

If you want to understand these systems in one pass, read in this order:

1. **Memory governance.** [patterns/memory-governance.md](patterns/memory-governance.md) covers how agent-written memory is kept from silently becoming truth: supersede-never-overwrite, demand-driven verification, and a lint that had to fail before it was trusted.
2. **Provenance.** [patterns/provenance-gates.md](patterns/provenance-gates.md) shows how every externally-facing claim is traced to a source line before anything ships.
3. **Deterministic gates.** [patterns/deterministic-gates.md](patterns/deterministic-gates.md) covers why a process reporting success is not evidence, and how ground-truth verification catches the failures that self-reports hide.
4. **Architecture overview.** The [System 2 diagram](#system-2-claude-arsenal-personal-multi-agent-framework) below shows the shape every system here shares: orchestrator, specialist agents, deterministic gates, persistent memory.
5. **Least privilege as code.** [examples/agent-definition.md](examples/agent-definition.md) is a full, sanitized agent definition showing how a tools allowlist makes the permission boundary physical rather than aspirational.
6. **Untrusted-input isolation.** [patterns/untrusted-input-isolation.md](patterns/untrusted-input-isolation.md) shows how external content is parsed without ever becoming instructions.

**Added in December 2026**, three patterns that came out of running these systems every day:

- **Staged go-live.** [patterns/staged-go-live.md](patterns/staged-go-live.md) covers how a change to something that already runs is proven, re-checked by a context that did not write it, approved byte for byte, and easy to undo.
- **Decision records.** [patterns/decision-records.md](patterns/decision-records.md) shows how the owner's own words stay the source of a decision, so that a permission cannot grow by paraphrase.
- **Shared capacity.** [patterns/shared-capacity.md](patterns/shared-capacity.md) covers the one slot rule that lets many agent sessions and scheduled jobs share a single machine.

---

## System 1: One governed body of knowledge (personal AI second brain)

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

## System 2: Claude Arsenal (personal multi-agent framework)

A multi-agent system built on Claude Code that runs my engineering and research workflows end to end.

- **35 specialist agents** organized under domain orchestrators: engineering (architecture, backend, frontend, database, integration, testing, security, performance, observability, DevOps, debugging), marketing, finance, UX persona testing, competitive research, and a defensive prompt red-team agent.
- **84 skills**, reusable procedures and quality gates: code review, adversarial review, systems diagnosis, no-fabrication provenance checks, staged go-live, retrospective learning capture. Plus **9 path-scoped rule files** that load domain conventions on demand.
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

*Counts are computed from the version-controlled source tree on December 31, 2026 (35 agent definitions, 84 skills, 9 rule files), never estimated or rounded up. Stating a computed number is itself one of the system's provenance rules.*

## System 3: Switchboard (evidence-gated model routing)

The control plane for the systems above. It decides which engine each routine step runs on.

- **Evidence-gated routing.** Workflows stay in code. At each step that needs judgment (classify, extract, score, draft), they call one client. It routes by a table that only test results may change: a new engine first runs in shadow beside the current one, then on a small share of live runs, then as the default, each stage behind a kill switch. The client also refuses any engine that the sensitivity tier of the step's data does not allow. A measured baseline started it: 62.8% of measured usage ran on the most expensive model, and 13 of 226 sessions accounted for 69.8% of it.
- **Privacy at every boundary.** Every push is scanned for keys, contact details and leak-register terms before it leaves the machine.
- **Status, December 2026.** The routing client and its contracts are built and reviewed. Routes stay off until their probes pass, so no production traffic is routed yet.

```mermaid
flowchart LR
    STEP[Fuzzy step] --> LLM[One client]
    LLM --> RT{Routing table<br/>tier gate · probe results only}
    RT --> ENG[Cheapest engine that passed]
    ENG --> MET[(Usage meter)]
```

---

## Governance and safety by design

The common thread, and the subject of my graduate work in AI management and policy:

| Principle | Implementation |
|---|---|
| Untrusted input never becomes instructions | Isolated reader agents, data-only parsing contracts |
| No fabricated claims | Provenance maps: every external claim traces to a sourced line |
| Irreversible actions are limited | A person makes every payment and decides, case by case or by a standing rule, which messages to people may go out; destructive commands are blocked by deny rules |
| Least privilege | Per-agent tool allowlists; secrets never enter repositories or memory |
| Adversarial verification | Red-team agent for prompts, refute-first review panels for findings |
| No change to an unattended job goes live on its author's word | A second context re-checks it, the owner approves exact bytes, and the way back exists first; see [patterns/staged-go-live.md](patterns/staged-go-live.md) |
| Permission is quoted, not paraphrased | An append-only decision register with the owner's words as the source; see [patterns/decision-records.md](patterns/decision-records.md) |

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
