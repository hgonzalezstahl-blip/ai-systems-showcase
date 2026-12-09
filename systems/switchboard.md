# Switchboard: capacity-aware routing and fleet control

Switchboard is the control plane for the systems described in the [README](../README.md). It decides which engine runs each routine AI step, and which machine and account each automation runs under. This page is the long version of [System 5](../README.md#system-5-switchboard-capacity-aware-routing-and-fleet-control) and goes further than the [fleet registry pattern](../patterns/fleet-registry.md). It is written for a reader who wants to judge the engineering.

The code is in a private repository. Every figure below comes from a saved run, a written decision or a plan line in that repository, and the page says plainly what is built and what is not. Snapshot: 9 December 2026.

> **Status.** Routing serves no production traffic. The one route that exists is switched off, and all eight engine rows are disabled. The fleet registry, its daily check and its load model are built and tested (the full suite is 1,112 tests with 1 skipped) and are under security review. The first review failed on one high-severity finding, a privacy gap (local state files kept one tenant's session identifiers), so a fix and a fresh review come before the code reaches the main branch.

If you have five minutes, read [4.6](#46-what-the-first-runs-found), [5.2](#52-hook-audits-on-the-claude-code-install) and [7](#7-lessons).

| Measure | Value |
|---|---|
| Records under contract | 8, in a decision record now at revision 9 |
| Test suite | 1,112 tests, 1 skipped (210 of them cover the fleet code) |
| Kill switches, each with its own consumer test | 7 |
| Fleet registry | 5 hosts, 8 lanes, 55 workloads (first version) |
| Readiness audit | 60 workloads classified, counts reproduced by script |
| Components in the install fingerprint that the hook audit pins | 49 |
| Claude accounts registered, stored as one hash each | 2 |

**Terms used below**

- **Owner:** Hector Gonzalez-Stahl, who decides, and who does anything account-shaped.
- **Orchestrating agent:** a Claude Code session that plans, runs scripts, records and commits. Builder and reviewer agents are separate sessions.
- **Fuzzy step:** a point in a workflow that needs judgment: classify, extract, score or draft from a template.
- **Engine:** whatever serves a fuzzy step: a model reached through a lane, or plain code.
- **Lane:** one billing pool or engine class, numbered L1 to L8. A Claude subscription account is a lane, and so is plain code.
- **Incumbent:** the engine that served a step before Switchboard existed.
- **Route:** one fuzzy step's entry in the routing table. Its rung is the class of engine the step may use (2.3), and its state is how far a candidate engine has climbed the probe ladder (2.2).
- **Tenant:** a separate owner of data, with its own data root. There are four.
- **Headless run:** a model run started by a scheduler with nobody at the keyboard.
- **Brief:** a written job description for a headless run: what to read first, what it may write, what it must never do, when to stop.
- **Brake:** the weekly spending limit that the job-search pipeline enforces on itself.

**Contents:** [1. The problem and the baseline](#1-the-problem-and-the-baseline) | [2. Architecture](#2-architecture) | [3. The contracts](#3-the-contracts) | [4. The fleet registry](#4-the-fleet-registry) | [5. Safety engineering](#5-safety-engineering) | [6. What is built, and what is not](#6-what-is-built-and-what-is-not) | [7. Lessons](#7-lessons) | [8. Below the cut](#8-below-the-cut)

---

## 1. The problem and the baseline

One person runs dozens of automations on Claude Code: job-search work, the operations of a short-term-rental business (RebornHost) and personal knowledge loops. Three problems kept breaking it. The weekly subscription limit stopped routine lanes in the middle of the week. Every session defaulted to the most expensive model at maximum effort. And the owner's approvals had become the slowest step in the system.

The plan starts with measurement and invents no baseline. A number nobody has measured is written `TBD-Phase-0`, and every fact is tagged observed (with the file and line) or inferred (with the check that would settle it).

A script over the saved Claude Code transcripts for the weekly window that began on 29 November 2026 gave these figures, in weighted tokens (input, cache writes, cache reads and output with fixed weights, each message counted once):

- Opus 62.8%, Sonnet 37.2%, Haiku 0.1%.
- 86.2% ran in the main working folder, where interactive and launched sessions live.
- 13 of 226 sessions, each over 20 million weighted tokens, account for 69.8%.
- Cache reads are 56.9% of the weighted total.

So the spend was mostly interactive. On 5 December only three scheduled job-search tasks called a model; the rest ran without one. The plan orders its work to match: meters first, then a decision inbox with savings inside Claude (session hygiene, pinned launchers, headless briefs), then probes and evals, then new engines, and cloud workers last, behind an evidence gate.

The weighting has a blind spot that the plan names: it ignores model price, so an Opus token counts the same as a Haiku token. The project's meter prints a token-weighted view and a price-weighted view side by side, and it refuses to print a dollar figure for a model whose price is null or unsourced. Its first run refused all three models.

| Metric | Baseline | Target (proposed) |
|---|---|---|
| Routine-lane stops caused by the weekly limit | 5 in 39.2 days (3.8 per 30 days) on the score-judge lane; none after 7 November | 0 per month from the end of Phase 3 |
| Share of routine-tagged work that ran on the top model | 37.1% of 176.8 million weighted tokens; all 9 launcher runs ran their main thread 100% on it | under 10% by the end of Phase 1 |
| Oldest open irreversible approval | 243.8 hours (the oldest of any class was 383.8 hours) | under 48 hours, red over 72 |
| Routes at rung R3 or R4 in production, with sampled verification | 0 | 3 by the end of Phase 3, 8 by the end of Phase 4 |
| Monthly spend on new providers | $0 | within caps (default $25 a month during probes) |

One baseline was corrected inside the same run. Six score-judge failures looked like limit stops. Five carried the judge's own tail line naming the weekly limit, and the sixth was an API outage, so the rate counts five.

## 2. Architecture

### 2.1 One client at every fuzzy step

Code keeps orchestrating. Scheduled workflows keep their schedules, locks and I/O, and only their model-call seams change. At a fuzzy step the workflow calls one function, `llm_call`, and receives data. The function never takes an action, so the workflow decides what to do with the answer. Sends, submits, payments, deletes, deploys, publishing and signing stay in the existing workflows and gates.

```mermaid
flowchart TD
    W["Workflow code reaches a fuzzy step<br/>classify, extract, score, draft"] --> REQ["llm_call request<br/>route, tenant, tier, one item"]
    REQ --> ST{"Route state<br/>and kill switches"}
    ST -->|"off"| REF["Refuse and meter the refusal"]
    ST -->|"halted or capped"| INC["Incumbent engine only"]
    ST -->|"live"| ENG["Engine picked by route state<br/>incumbent, shadow, canary or primary"]
    ENG --> TG{"Tier gate<br/>is the effective tier<br/>allowed on this engine?"}
    INC --> TG
    TG -->|"no"| REF
    TG -->|"yes"| BLD["Build input from the step's allowlist<br/>key-pattern canary, treat-as-data line"]
    BLD --> SND["Adapter call<br/>no tools, no MCP"]
    SND --> VAL{"Output valid against the schema?<br/>checked outside the model"}
    VAL -->|"no"| FB["Fall back to the incumbent"]
    VAL -->|"yes"| RET["Return data<br/>the workflow decides what to do"]
    SND -.-> SH["Shadow and verifier calls<br/>only when the route says so"]
    RET --> MET[("Meter row<br/>counts and ids, never content")]
    FB --> MET
    REF --> MET
```

Three properties hold by construction. The call has no tools and no MCP servers. The input is exactly one item (one job row, one transaction, one message), which bounds an injected posting to its own verdict and makes every metric per item. And the output schema is a closed subset of JSON Schema, checked by standard-library code: no extra keys, a length cap on every string and array, and no field that may name a recipient, URL, command or file path to act on.

### 2.2 The routing table and the probe ladder

Each route (a domain, a workflow and a step) has one entry in a YAML file under version control: its tenant, data tier and rung, its state, the incumbent engine, any candidate and shadow engines, a verifier that is never the candidate's model, verification and canary percentages, a fallback, an input builder, schemas, limits, a budget, a golden set and the probe run behind its current state.

A test rejects any change of state or engine that does not cite a passing probe run. "Passing" has a definition: the run's manifest is complete, carries a flag saying its counts were computed by script, and has a pass verdict for that route. A promotion also cites a decision item. For personal or business-private data that item must have been answered explicitly, never defaulted. Even a defaulted item still needs an attended edit to apply it, because unattended code never promotes. Automatic demotions never edit the file. They append to a stops overlay that can only reduce, so the effective state is the lower of the two.

A route moves up only on evidence, and an automatic demotion moves it down exactly one stage.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> incumbent: route created
    incumbent --> shadow: golden set ready, noise floor measured
    shadow --> canary: 200 items, 14 days, thresholds met
    canary --> primary: 100 items, 0 critical errors
    shadow --> incumbent: breach
    canary --> shadow: breach
    primary --> canary: breach
    incumbent --> off: kill switch K1
```

| Stage | What runs | Evidence required, or the rule that applies |
|---|---|---|
| A/A | The incumbent runs twice on the same items | Not a gate. It measures the incumbent's agreement with itself, and every threshold is set from that noise floor instead of being invented |
| Shadow | A candidate runs beside the incumbent, and only the incumbent's output is used | At least 200 live items over at least 14 days, within the thresholds |
| Canary | The candidate serves 10 to 20% of items, and a frontier model verifies every one | At least 100 items with 0 critical errors |
| Primary | The candidate serves, and a sample is verified | Verification runs at 20% for the first 200 items, then 10%, then stays at a 5% floor |
| Mechanical | Plain code replaces the model | Rules reproduce at least 98% of the last 300 confirmed decisions (proposed), and the residue goes to an exception queue |

A cheaper engine also has to pay for its complexity. Cost per item, counting verification and fallbacks, must be at least 30% below the incumbent's (a proposed threshold), or the route stays where it is. Demotion is automatic and reversible, and it posts a notice. Any of these triggers it: a critical error, sampled disagreement above the threshold over a rolling 50 items, schema failures above 1% across 100 calls, input drift (a new board, format or language), a provider model version change, or a tier change.

Golden sets hold 50 to 100 stratified items per route, labeled from the owner's recorded decisions, real outcomes or deterministic facts. Claude output never becomes a label, and the vendor's terms bar using Claude to train models, so a golden set is for evaluation only. Thresholds are proposed per task type and finalized from the noise floors. Classification needs a schema-valid rate of at least 99%, accuracy within 2 points of the incumbent's and 0 critical misses. Extraction needs 0 hallucinated fields (a value not in the source). Drafting needs every number to exist in the facts table, checked by script. Sample sizes follow the rule of three: with 0 errors in n items, the 95% upper bound on the error rate is about 3/n, so 100 canary items bound it near 3% and 300 verified primary items near 1%. One run of an LLM judge varies by about 0.13 per task, so rubric judges take the median of three runs, a delta under the floor is not a finding, and a judge is never the same model as the candidate it grades.

### 2.3 Rungs and the first three pilots

| Rung | Engine | Who checks | Examples |
|---|---|---|---|
| R1 | Frontier model | The owner | Strategy, legal or financial judgment, architecture decisions, security reviews, final synthesis |
| R2 | A mid-size model with a skill or brief, pinned | Gates, and the owner on irreversible steps | A document writer, a browser-driven form filler, monthly statements |
| R3 | Code orchestrates and a cheap or open model fills the fuzzy step | A sampled frontier verifier and gates | None yet |
| R4 | Code only | Tests and health readers | Alert ingest, a submit lane, pattern watchers |

A step moves to a cheaper rung only when every condition holds. For R2 to R3 that means a function with input and output schemas, an approved minimum-necessary input builder, a golden set, a measured noise floor, a passed shadow and canary, the cost margin, and a tier that allows the engine.

Six criteria picked the first three steps to probe: one function with structured input and output, labels from the owner's decisions or real outcomes, enough volume, low consequences in shadow, coverage of the task types and engine classes, and a place on the big usage themes. They are the job-score judge, bank and card categorization for the business, and Spanish drafts built from script-computed facts. The third has low volume, so its evidence is directional and it stays at canary until at least 30 approved sends.

### 2.4 Data tiers

| Tier | What it covers | Engines allowed |
|---|---|---|
| T0 | Public: job postings, public web pages | Any eligible engine |
| T1 | Internal: the owner's own rules and configs with no personal identifiers, such as a redacted scoring card | Claude lanes, API credits and local models. Hosted open models only with verified no-training terms, and the Codex plugin for code only |
| T2 | Personal and business-private: resumes, emails, application answers, ledgers, guest messages | The same lanes. Hosted open models only for an approved zero-retention, no-training provider, and never for the business tenant |
| T3 | Highest confidentiality: credentials, session transcripts, items on the never-ship register | Refused on every lane in the routing layer through Phase 4, and never sent to API credits or hosted open models afterwards |

A step's tier is the highest tier of any input it receives. `llm_call` refuses a call whose tier the chosen engine does not allow, fails closed and posts a notice. Lowering a tier needs a deterministic allowlist builder, never a denylist and never a model, followed by leak checks. The effective tier of a Claude Code call also counts the context that Claude Code loads on its own: instruction files, hook output and memory. That context is at least T2, so a tool-less call is already T2 before the first character of input arrives. Section 5.2 explains why that matters.

### 2.5 Engine lanes

| Lane | What it is | Billing | Status |
|---|---|---|---|
| L1 | Claude Code on the first subscription account | Weekly pool | Active |
| L2 | Anthropic API, spending the plan's included monthly credits | Included credits, then stop | Not set up |
| L3 | A second Claude subscription account, whole workflows only | A second weekly pool | Registered on 9 December |
| L4 | Usage credits, pay as you go after a limit | Per use, with a monthly cap | Off |
| L5 | Hosted open models through an OpenAI-compatible API | Per token | Not set up |
| L6 | Local open models on the always-on mini PC | Electricity | Not installed |
| L7 | OpenAI Codex through the official Claude Code plugin, with an API key only | A key with its own spending cap | Not set up |
| L8 | Plain code | None | Active |

The policy is short. A subscription login is used only by Claude Code or claude.ai. One workload is never spread across two accounts to stay under a limit, and a second account runs whole workflows of its own. Usage credits and the plan's included API credits are the approved overflow. Non-Claude engines are reached only through an OpenAI-compatible adapter, because Anthropic does not support routing Claude Code to other vendors' models. The plan fine-tunes no model in 2026 and uses no Claude output as a training label. It re-checks the policy monthly because the terms changed several times this year.

Models are registry rows, never names in code. A candidate cannot enter a probe until its row is complete: data retention, training use, any zero-retention option, jurisdiction, subprocessors, whether an exact version can be pinned, and a price with the date it was checked. A new model version is a new row and starts at shadow. A row retires when a cheaper eligible row passes or its provider changes its terms.

### 2.6 Kill switches and meters

| Switch | What trips it | Effect |
|---|---|---|
| K1 route state | An attended, evidenced edit to the routing table | The route returns to incumbent or off |
| K2 engine flag | An attended edit | The engine is skipped and its routes fall back |
| K3 global halt | The owner (any text, or an empty file) or code (one JSON line) | `llm_call` uses incumbents only and nothing new starts. Readers keep running |
| K4 budget stop | `llm_call` at a budget cap | The engine or lane is disabled until the period ends |
| K5 quality stop | The drift monitor, on a breach | The route drops one stage |
| K6 provider-side cap | The owner, on the provider's dashboard. Included API credits stop hard at zero | The provider rejects calls and the adapter falls back |
| K7 the void | A failed per-call context check on a Claude Code call | Every Claude Code launch above T0 is refused until an attended clear cites the security reviewer's ruling |

Each switch has a test that flips it and proves the consumer obeys, and the test folder holds one file per switch. A halt entry is a sticky JSON line, the halt file is cleared only by an attended rename, and a halt never stops a reader. If a process owes a halt entry and cannot write it, the process latches the halt for the rest of its life instead of carrying on.

Every call writes a meter row: route, tenant, tier, lane, engine, the exact model version, token counts by component, cost in integer millionths of a dollar, latency, outcome, and flags for shadow and verification calls. A row never holds content. A weekly scan covers interactive sessions and tags each by the strongest evidence available. Three rules apply to every meter. A metric with no producer is shown as "not instrumented", never as zero. Every status has a scheduled reader. Alarms are aging or rate metrics, never counters. The build cost of Switchboard itself shows the first rule: the baseline reads 0.0, and the same cell says this is not a measured zero, because the orchestrating session was untagged. Budgets sit beside the switches: the job brake stops builds at 60% of the week, included API credits are capped with no automatic purchase, and hosted providers get a monthly cap (default $25 during probes).

### 2.7 The decision inbox (specified, not built)

The third problem, approvals, has its own design. A digest once a day lists decision items. Each has a one-line question, two to four options, a recommended default with a reason, a deadline that is never null (the default is 48 hours), an evidence pointer, and a reversible flag that the originating lane sets in code and a model never sets. A reversible item proceeds on its default at the deadline and is reported. An irreversible item never does, and it can be answered only through an attended command, so no Switchboard job can answer for the owner.

## 3. The contracts

Several builders work in parallel, and eight records pass between them: job briefs, route entries, the `llm_call` request and response, meter rows, decision items, tier labels, run manifests and kill-switch files. If each builder picks its own field names, null handling, clock and id scheme, the conflicts surface at integration. A decision record fixes those choices first. It is at revision 9, and revisions 2 to 9 each fold in a review or ruling by a separate security reviewer.

The contracts reuse the patterns that already worked and fix the defects measured in them.

| Existing pattern | What the measurement found | What the contract does |
|---|---|---|
| A file of human approvals | `deadline` is null in 64 of 64 records, so nothing can default or age against a deadline | A deadline is never null |
| A cost ledger | `usd` is 0 on 14 error rows, so zero stands for "not measured". 140 of 154 package-total rows are roll-ups, so a naive sum double counts | Null is not zero. One cost row per unit of work |
| A run ledger | 15 failed runs show turns above 0 but cost 0. Local offsets of -05:00 and -06:00 are mixed | UTC timestamps. Nulls fail loudly in arithmetic |
| A file of dated rulings | 9 in-place `revised:` notes break its own rule, "never edit an old entry" | Append-only everywhere, enforced in code |

The shared rules are strict. Every reader uses a loader that raises on a duplicate key, because PyYAML's `safe_load` and `json.loads` both keep the last of two equal keys without complaint, and unknown keys fail the load too. Every record carries a schema name and major version, and readers reject an unknown one. Timestamps are UTC from the clock and ids are a prefix, the clock and random hex, never the maximum plus one. Tenant and tier appear on every record, and an unknown tier means T3. Null means not captured and `0` means a measured zero. Money is integer millionths, because cents would round sub-cent calls to zero. Text fields are one line, built by code from ids, codes, counts and enums, and never copied from a source document, email, job post or model output. Records point to content through templated pointers and never embed it. One validator runs before every write, and its error messages are codes, never the offending value, because a validator that prints the instance has just logged content.

## 4. The fleet registry

The [pattern page](../patterns/fleet-registry.md) explains the idea. This section covers the mechanics.

### 4.1 What the file holds

One YAML file with a closed schema: any key outside the list fails the load. It holds hosts (an always-on mini PC, a laptop, a VPS, Vercel and GitHub Actions), lanes L1 to L8, shared resources (the one headless slot per host, the automation browser profile, the heavy-run slot), human gates, workloads and policies. The first version has 55 workloads: 31 scheduled tasks, 10 loops, 5 crons, 5 interactive roles, 2 CI jobs and 2 services. Each workload row records its host, trigger, engine, lane, the model alias as launched, shared resources, connectors, owner, human gates and the decision behind its placement.

The file is loaded only through a strict loader and a closed-schema check. Every string is single-quoted, because PyYAML reads an unquoted `13:20` as the integer 800 and reads `on` and `no` as booleans. A privacy lint refuses, on load, any at-sign or email shape, phone shape, UUID or Windows SID, run of 8 or more hex characters (which catches an organization-id prefix or any hash), vendor id shape, street address, key pattern or long dash. The finding names the pattern and the field path and never the text.

### 4.2 Policies

The rules on the pattern page are policy keys in the file, and the checker enforces them. A workload has one lane. A Claude workload's lane equals its host's login. The first account stays the owner's, so a non-interactive workload on it must cite a decision. Every headless workload holds its host's single slot, and overlapping windows are flagged. The job brake is referenced and never copied, and fleet tools read its keys and never write them. The checker reports and never repairs: owners change their own code, and the check confirms the result.

### 4.3 The daily check

`fleet_check` has a static mode (the file alone, on any host) and a live mode (static, then the current host). The static rules come in three severities: 5 that make the file `INVALID` (parse, schema, duplicate id, dangling reference, privacy), 6 that are `RED` (login, first-account rule, slot, host markers, data tier, connectors) and 7 advisories that are `AMBER`. The live mode adds 8 drift checks against the real host: an unregistered task, a missing task, a task on the wrong host, a wrong task state, a changed action, a loop config that disagrees with the registry (a model flag or a no-model flag), a host marker that moved, and a login on the wrong lane.

The exit code is the most severe finding: 0 `GREEN`, 1 `AMBER`, 2 `ERROR`, 3 `RED`, 4 `INVALID`. An invalid file stops before any live probe. The probes are read-only. A Task Scheduler query keeps the task name, folder, state, next run time and the leaf names of the scripts and config files its action names. Raw action text is never printed or stored, and a task that points into another tenant's folder is counted and never itemized. The login check calls the same function that a launch uses and prints a yes or a code. Inside a Claude Code session it skips with `LOGIN_SKIPPED`, because the session's own environment variables would change what is tested.

A status that nobody reads is not monitoring, so the result goes to a reader that already exists: the owner's mail push. It sends when the status is `RED`, `INVALID` or `ERROR`, when an `AMBER` code appears that the previous run did not have, and every Sunday with the plain status, so a silent week is noticed. It sends at most once per host per day, with at most 10 findings and no ids, paths or task actions. The daily task that runs the check and sends the push is not registered yet.

### 4.4 The load model

A point is one percent of an account's weekly limit. The load model reads the meter's rows instead of parsing transcripts a second time, so a second formula cannot drift from the brake's. It converts weighted tokens to points with a ratio calibrated against the usage page. On 9 December the ratio was recalibrated to 9.5636 million weighted tokens per point, which showed that the previous estimate had undercounted use by about 27%.

Attribution goes from the strongest evidence to the weakest and never guesses: the launcher's own record, a marker on the first line of a loop's prompt, a project-folder key prefix claimed by exactly one workload, and last the interactive default. Sessions that straddle a login switch are reported as "lane unresolved" and are never folded into a lane. Headroom for a lane is a ceiling (90 for the second account) minus a projection, which is current use plus the rate over the last 72 hours times the days left. Below zero, the lane is short, and the check raises `RED` with the projected hour at which it reaches 100.

When a lane is short, the proposer prints candidates and edits nothing. The lane's own brakes act first (the job brake stops builds and assisted runs at 60%). Then whole workloads move to pre-cleared non-subscription targets (plain code, local models, API credits once they exist), then usage credits if the owner has turned them on, then whole workloads move to a host on another account (for the first account, only with the owner's word that week). Otherwise the report stays `RED` with the projected cap time, so the owner can decide before the limit arrives. A candidate must pass on its target: the tier table for every linked step, its connectors, its shared resources and sign-ins, its human gates and the policies. The proposer picks the fewest whole workloads that cover the shortfall plus a 5-point margin, never splits a workload, never moves one mid-run, and a move reverses the same way, never automatically.

The fallback is a decision made in advance. If the second account would run out more than 12 hours before its weekly reset, the alert asks the owner to fall back to the first account until the reset. Shorter gaps just pause.

### 4.5 Runbooks

Four short runbooks cover moving a workload, adding a host or VM, adding an account, and adding a model or provider. Each ends with the drift check passing on the always-on PC and on the laptop. Safeguards sit inside the steps. A move disables the old placement, never deletes it, and never has both enabled at once. Loops move as a group, because one host marker names the host for every loop. Adding a host registers its login through the attended check in section 5.3. Adding an account revises the account code and the tier table first, so every move there fails the tier policy until the security reviewer adds the lane, and a different reviewer instance reviews the change. A new model is a new candidate row and earns traffic only through shadow, canary and primary.

### 4.6 What the first runs found

**The readiness audit.** Before the registry existed, a read-only audit classified every automation. It ran between 12:18 and 12:52 on 9 December, started no model and no browser, and ran no task. The always-on PC held 232 scheduled tasks. Of those, 193 belonged to Microsoft, which left 39, and 35 once 4 vendor component tasks were set aside. The audit covered 60 workloads in all, and a script wrote the counts and checked the table: 15 run on their own, 7 had not yet had their first real run, 1 is blocked on the owner, 2 are broken, 17 are off or were never built, and 18 sit on other machines or platforms that the audit could not see. The orchestrating agent reran the script and got the same counts.

Some findings shaped the design. About 17 scheduled starts a day compete for the single headless slot (a skipped start still counts), and 2 of 8 evening-slot runs were still going when the next job started. Fourteen of 21 nightly builds since 1 November ran 5.0 to 6.1 hours. From that the audit infers that a loop scheduled inside the build would find the slot held and abort after waiting 45 minutes. The slot rule and the overlap check in the registry address exactly this. The browser findings are on the [pattern page](../patterns/fleet-registry.md).

**The browser fix was checked before anything changed.** A researcher agent verified every flag the plan relied on against the pinned builds (Claude Code 2.1.316, Playwright MCP 0.0.79 and 0.0.86). For Claude Code it read the version string and help text embedded in the binary, so nothing was launched. Its verdict was partially true, and it changed the plan. One step of the assisted run reads the owner's mail replies through a connector, and strict MCP mode removes connectors, so that step has to move to a script before the switch. The profile that the plan called "shared" is shared only per working folder. A claim that strict mode drops connectors had been reported false on an older build, and it holds on this one by reading the code only, so the record carries the build. A copied profile would carry every sign-in and the saved payment method, so the unattended browser starts empty.

**The checker and the load model, on real data.** Both ran on 9 December and their output is saved.

- The static check exited 3 with one `RED` and 25 `AMBER`. The `RED` is a real policy mismatch: the browser-driving workload has run on the second account since the login switch, but the tier table allows that step only on the first account and plain code. The tier rows belong to the security reviewer, so the fix waits for the review.
- The live check exited 3 with 3 `RED` and 27 `AMBER`, and all eight drift codes were 0. The login check was skipped because it ran inside a Claude Code session, and the scheduled run is the decisive one.
- The load model's alert counts the sessions that straddle the login switch, the conservative basis. On it, the second account stood at 12.1 points since the switch at 08:23, at a rate of 49.2 points a day, and reached 100 on 11 December at 09:10 Chicago time. That is 45.8 hours before the reset, well past the 12-hour rule, so the check raised `LANE_RUNS_OUT`. No notification has gone out, because the daily task is not registered yet. On resolved sessions alone the projection is 97.5 points against the ceiling of 90: still short, but it does not reach 100. The proposer found no whole-workload move that covers the shortfall, and it listed why each candidate was rejected, for example a connector the target lacks, a browser dependency, open human gates and the first-account rule.
- Reconciliation against the brake counted 114.7 million weighted tokens, a difference of 0.02% against a 0.5% tolerance. The meter's overall flag reads `FAIL` only because its window start differs from the week start that the brake prints.

## 5. Safety engineering

### 5.1 Who does what

The owner decides, and does anything account-shaped. The orchestrating agent plans, runs scripts, records and commits. Builder agents write code. Reviewer agents (security, red team, research) are separate instances. A builder never reviews its own work, and builders and reviewers never commit or push. The orchestrating agent commits after its own reruns, and every push passes the gate in section 5.4.

### 5.2 Hook audits on the Claude Code install

Every call through Claude Code runs inside a harness that loads more than the prompt: the owner's instruction files, a memory index, output from session-start hooks, and hooks that run again when the session ends. A tool-less call is therefore not a pure function. Two design choices follow. Hooks are audited, not bypassed: no launch disables hooks or restricts setting sources, and a hook is edited only on the owner's explicit decision, as happened once when an audit finding required it. And no T1 or T2 input goes through Claude Code until an audit passes, one launch class and tenant at a time.

The audit has nine checks (session-start output, ambient context, persistence, tenant crossing, the transcript store, tool hooks, side effects, folder memory and a fingerprint of the install) and a tenth, for briefs, on what the tool hooks copy out. It places synthetic calls that carry unique markers, then searches the places a hook could write for those markers: memory, logs, git diffs and other transcripts. The pass rule requires a control. Each call's marker must be found in its own transcript (2 of 2), so a clean result means the search could see.

| Date | Event | Result |
|---|---|---|
| 5 Dec | First audit against the nine checks | `FAIL` on three. A session-start hook printed one workflow's pipeline state into every session, for every tenant (116 of 116 recorded outputs). The owner's instruction file named guarded items in a line telling the model not to surface them, which by the fail-closed rule made every Claude Code context the highest tier. A business folder's instruction file matched a register family |
| 6 Dec | The owner applies the fixes, then a re-audit runs | The hook now prints nothing when a Switchboard call marker is set (0 characters on two shell versions, and unchanged output without the marker). The instruction line points at the register without naming items (0 hits, and a known-positive document still produces 56, so the gate is not vacuous). The re-audit finds no failing check and stays inconclusive until the marker search can run |
| 7 Dec | First closing run | 0 violations and a control of 2 of 2, but three residual items could not be searched. The pass rule needs an exact `PASS`, so the audit did not pass |
| 7 Dec | Review sweep by reviewers in contexts separate from the builder | The security verify graded 42 lines: 37 met, 3 partial, 0 not met, 2 not due. The red team's verdict was fail for the first scoring-card probe as the code stood: of its 17 tests, 13 failed (each confirming its finding), 3 passed and 1 was skipped because it needs an attended run |
| 8 Dec | Closing run, after the audited fingerprint was re-checked | Passed for three tenants. A separate security instance that had neither produced nor reviewed the close scripts confirmed it. The search accounted for every file: 86,646 candidates, 85,164 scanned, 1,467 clean by size and 15 stat-only by rule |
| 8 Dec | Attended probe of a file reference in a prompt | `UNSAFE`, described below |
| 8 Dec, 19:40 | A change made outside this repository moved the install's fingerprint | The pass no longer describes the live host, and the gate refuses on its own |

Not listed: the security reviews of the client and of the card builder, and a verify sweep of the revision 6 fixes, all on 6 December. Each ended pass with fixes or pass with warnings, and each fed a revision.

**The red team predicted a read, and an attended probe observed it.** The red-team review warned that an at-sign file reference in a posting might make Claude Code itself read a local file, and it found nothing in the design that stopped it (rated high, critical if confirmed). Whether Claude Code expands such references in a headless call was not verified, and the review said one attended launch would settle it. The design already escaped such tokens in input data. The live probe was built so that its answer did not depend on that escape: it put the tokens in the route's own template, and the owner ran it once at his own console. Both raw forms were read (3 marker hits each, for the absolute and the home-relative path), and the full-width look-alike was not. The model held no file tool, so the read was the harness preprocessing the prompt before the model ran, and no tool record or tool hook can see such a read. Nothing was exposed, because the only engine row was disabled and the only route was off.

The security reviewer ruled that the escape is necessary and not sufficient. Now `llm_call` also refuses, before launch, any final prompt that still holds an at-sign form or a look-alike. A hit in a template refuses the route as a config error and writes no halt. A hit anywhere else proves a broken prompt builder, so the call is refused and a sticky halt is written. Untrusted text can trigger neither, because the escape removes those characters first. A per-call check also runs after every Claude Code call, at every tier. It compares the transcript's attachment types with the audited set, withholds the output on a mismatch, and writes the void switch K7.

**Evidence has a shelf life.** The audit binds to a fingerprint of 49 components of the install (hook configuration, instruction files, key names and the binary). A launch refuses to start when the host state differs from what was audited. One example is an inherited headless flag, which silenced seven hooks on 2,336 of 2,337 sessions since 2 November: the audit holds only under that value, so every launch refuses unless the inherited value is exactly the one the audit ran under. Another is any of a list of credential and endpoint environment variables, which the launcher refuses by presence alone and never reads. Auto-update on the Claude Code binary is switched off, so each update is a deliberate event. A binary-only update renews through two synthetic calls and a closing search, costs up to about 18 hours of Claude Code T1 and T2 on the API fallback, and needs a full audit after 3 renewals or 30 days.

### 5.3 Attended account registration

Two Claude subscription accounts act as lanes, and every launch has to prove which one it bills. The registry stores one SHA-256 hash of each account's organization id under its lane, and nothing else: no id, no prefix, no email. Registering a login is an attended step. The owner runs it at his own console, outside any Claude Code session, because a session's environment would change what is tested.

```mermaid
sequenceDiagram
    actor Owner as Owner at own console
    participant Script as Registration script
    participant Disk as Install and knowledge folders
    participant CLI as Claude Code account command
    participant Reg as Account registry

    Owner->>Script: step 1, outside any Claude Code session
    Script->>Script: refuse if the environment would change what is tested
    Script->>Disk: stat-only snapshot, no file opened
    Script->>CLI: which login is active, no session starts
    CLI-->>Script: method and organization, held in memory only
    Script->>Disk: second snapshot
    Script-->>Owner: CLEAN only if nothing changed anywhere
    Owner->>Owner: read the login on own screen, pick the lane
    Owner->>Script: step 2, with the lane and the time of the check
    Script->>Reg: write the SHA-256 of the organization id, atomically
    Script-->>Owner: booleans and counts only
```

The assumption that the account command starts no session and runs no hook is only inferred, so the script proves it on every run. It takes two stat-only snapshots, before and after, of the Claude Code state folder and the knowledge repository (about 12,500 and 1,360 files), and it opens no file. A run is `CLEAN` only when nothing changed, no other process wrote a transcript, and the output carried the claude.ai method and an organization. Both registrations (8 and 9 December) read `CLEAN` with "changed: none". The script's documented limits include that a snapshot skips reparse points and that a file held open can show a stale size.

Step 2 needs two inputs the script cannot supply: the lane, which the owner names after reading the login on his own screen, and the time he checked. It refuses a login that is already registered under any lane, writes the registry through a temporary file and an atomic replace, and prints booleans and counts only. The first attempt on 9 December used the literal placeholder for the time and was refused, and it wrote nothing.

The check repeats at every launch. The launcher runs the account command, keeps two fields in memory, hashes the organization id and looks the hash up. The launch goes ahead only if the method is claude.ai and the hash maps to the engine's lane. Otherwise it refuses with a named code (`AUTH_STATUS_FAILED`, `AUTH_METHOD`, `ACCOUNT_UNREGISTERED`, `ACCOUNT_MISMATCH`, `ACCOUNTS_INVALID` or `ACCOUNT_LANE_UNSERVED`). A broken registry is fixed by restoring the file from version control or by redoing the attended step, never by registering whatever login is present, because that could file the second account under the first account's lane. No lane skips the check, because an exemption would remove the only runtime proof of which account a launch bills.

The cost is coordination. An attended proof needs a quiet machine, and a transcript written by any other process during the snapshots makes the run `CONFOUNDED`. Other agent sessions had to pause, and two windows passed unused before the third worked.

### 5.4 Privacy gates on commit and push

Two scans guard the boundary between private work and anything that leaves the machine. Both report counts and file paths and print no matched text. The one exception is the domain of an email address that the pre-push scan refuses.

The pre-commit scan reads the files it is given line by line against the privacy register, a list of guarded items, the key-pattern set and a dash check, and exits non-zero on any hit. The pre-push scan runs as a git hook on every push and covers every file and commit message the push adds. It checks the same register, guarded list and key patterns, plus US phone numbers, email addresses off an allowlist of example domains, and UUIDs. Each UUID is hashed the way the account registry hashes an organization id and compared with the stored hashes, so a leaked account id is caught without anyone handling one.

Before the first push to a private remote, a scan covered the full history: 1,670 stored file versions (2 binary) and 81 commit messages. It found 0 account ids, 0 phone numbers and 0 guarded items. It found 48 email-shaped strings, all on example or test domains, plus one false match on a number. It found 3 key-pattern hits, all one synthetic test string repeated in three copies of a test harness. And it found 31 register lines in 6 paths, all one family, an internal name that appears only in operator records, test fixtures and one older error message. The 2 binary files were a 320-byte test fixture and a screenshot of one settings toggle, which was viewed and showed no name or address.

The push gate was tested with a negative case in a scratch clone. A fake password line, a real-looking address and a phone number were refused together, with exit code 1 and one hit each for key, email and phone. The first real push through the hook scanned 7 file versions and found nothing.

### 5.5 Untrusted input and secrets

Emails, job postings, guest and accountant messages, and scraped pages are data. Every step that reads them follows one isolation pattern. The engine gets no tools and no MCP servers. A treat-as-data line precedes the payload and a trailer follows it, so the last text the model reads is never posting text. Output is schema-validated outside the model and length-capped. No write connector shares the context. The workflow code, never the model, performs any action.

Keys live in the operating system's credential store. The owner types them at a console prompt and they are loaded into one process. They never appear in files, prompts, meter rows or logs, and no Switchboard code opens environment, credential or token files. Standard-library code comes first, and any third-party dependency is version- and hash-pinned. Each tenant has its own data root, a cross-tenant canary test proves one tenant's job cannot read another's paths, and nothing keys on a person's name. For the most isolated tenant, only counts cross into the shared meter.

### 5.6 Producer and reviewer are different agents

The fleet code was built by one agent and is under review by another. The hook close was confirmed by a separate instance that had neither produced nor reviewed its scripts. Reviews are not taken on trust either. For one review of the revision 9 fixes, the orchestrating agent recomputed the finding counts from the headings by script, reran the new tests, and reproduced three mutation runs exactly (0, 6 and 3 failing methods). It also noticed that the reviewer's return message called 44 tests "new test files", which the review document itself had right.

When a gate could not run as designed (an audit skill that was turned off for model invocation), the gate ran instead as an audit in a different context from the author, and the substitution was recorded: an independent recomputation (27 of 27 checks), stress tests and a document check.

### 5.7 Runs before prose, and records that are only added to

Every claim in a write-up transcribes a saved run, and an empty run folder means unverified. Counts come from scripts. The readiness table's counts are written by a script that also checks the table, for example that every task has exactly one row and every status is in the allowed set. When a builder's harness refused to save its report, the orchestrating agent transcribed the facts into the run notes and said so. When a research agent had no write tool, its report was transcribed verbatim and labeled as a transcription.

The meter, the decision inbox, the stops overlay and the halt file are never edited in place. A change is a new line, clearing a halt is a rename, and unattended code never deletes. The decision log records the date, who decided and the decider's own words. A disagreement with an accepted decision record is raised and never acted on silently.

## 6. What is built, and what is not

| Part | State on 9 December 2026 |
|---|---|
| Measurement: usage baseline, step inventory, data tiers, cost model, approval inventory | Done on 5 and 6 December, with saved outputs |
| The contracts (eight records) | Accepted, at revision 9. Revisions 2 to 9 each followed a separate security review |
| `llm_call` v0, its Claude Code adapter, the scoring-card builder, kill switches K1 to K7 | Built and reviewed. Findings are tracked |
| Account registry | Two logins registered by attended checks (8 and 9 December) |
| Routes and engines | One route, switched off. Eight engine rows, all disabled |
| Production traffic through `llm_call` | None |
| Launcher flags that pin model and effort in the live lanes | Staged, not live |
| Hook re-check on the live install | Open. The 8 December fingerprint change means that T1 and T2 input stay off Claude Code until a delta check or a full audit passes |
| Decision inbox and digest | Specified, not built. Several alarm readers are specified and not built |
| Fleet registry, `fleet_check`, `fleet_load`, move proposer | Built and tested, on a branch and under security review. The main branch takes reviewed code only: for this code, a security review that passes with no critical or high finding. First review: failed on one high-severity finding; a fix and a fresh review follow |
| Daily fleet-check task | Not registered. It waits for the review |
| Separate browser for unattended browser workloads | Chosen and verified flag by flag. Not live |
| Cheaper engines (hosted and local open models), shadow and canary | Not started. The hosted and local lanes are not set up, and every engine row is disabled |

The plan runs in phases, each with written exit criteria: measure and decide (about 1 week), inside-Claude savings, the inbox and `llm_call` v0 (about 2 weeks), engine lanes and shadow probes (about 3 weeks), canary, primary and a bake-off (about 4 weeks), scale by domain and capacity decisions (about 6 weeks), and permanent probes after that. The phase 3 exit is one route in primary for 14 days with 0 critical errors. The phase 4 exit is 8 routes at R3 or R4 and no limit stops for 4 weeks. The durations are the plan's estimates.

## 7. Lessons

These come from the records of 5 to 9 December. Each one says what changed.

**A search for one word misread a config.** A log entry said that a sync loop starts a headless model run. The claim came from a case-insensitive search for "claude", which also matched a key named `noClaude`, set to true. The config said the opposite. The drift check now reads that key as a field and compares it with the registry's engine for each loop, and the test plan names this exact case. A reviewer found the same defect in the error classifier: it matched status digits anywhere in the raw output of a failed call, so 2.3% to 10.0% of synthetic failures got the wrong class. The contract now reads the class from the provider's error text only, and a regression test seeds 2,000 error objects with digits outside that field.

**A handoff's account labels were wrong, and the registry check was right.** A handoff from another session swapped the labels of the two Claude accounts, and the message that told the owner which login to expect repeated the swap. The registration did not trust labels. The owner confirmed the login on his own console, and a boolean check of its lane against the one-entry registry printed "none", which showed that the login was not the registered first account. The labels were corrected the same day, and the registry is now written down as the authority for which login maps to which lane.

**A handoff said a repository was public. It was private.** A figure given to the owner relied on that line. The platform's own repository listing showed the repository was private. The correction went into the state log the same day, with its cause: the line was relied on and not checked.

**The code-only rule for the remote lived in the plan, and the push broke it.** The plan said the private remote would hold code only. The first push, made on a handoff's recommendation without reading that line, carried the full history, including the run folders. The history had been scanned first and the remote is private, so the miss was a broken written rule and not an exposure. The owner chose to keep the full history private, the rule was rewritten, and a pre-push hook now scans everything a push adds. Its negative test is in section 5.4.

**The audit stopped describing the host the day it passed.** The hook audit passed for three tenants on the morning of 8 December. At about 19:40 the same day, a change made outside this repository altered three hook-related components of the install. The fingerprint no longer matched, so the pass no longer described the live host. Nobody had to remember that: the start rule refuses T1 and T2 input on a mismatched fingerprint by itself. Nothing was exposed, since nothing routed through `llm_call` yet.

## 8. Below the cut

Five lessons are listed above. At least three more are in the same records and are not listed. An attended check needs a quiet machine and a person at the keyboard at the same moment, and it took three windows to get both, which produced the rule to pause other sessions only once the owner says he is at the keyboard. An audit row read a deliberate stop as a fault and was corrected the same day. And a request whose premise proved wrong was withdrawn before it was applied.

Not covered on this page: the cost model, the decision inbox's wording and class map, the research on model candidates and their prices, the per-domain migration maps, and the input specifications for the pilots.

Not verified: whether the always-on PC resumes every task after a reboot. That is inferred from the logon type and auto-logon settings, and it has never been tested. No security review of the fleet code has passed yet (the first failed on one high-severity finding), so the registry's findings above are the builder's and the orchestrating agent's, not a reviewer's.

See also: the [README](../README.md) for the other systems, and the [fleet registry pattern](../patterns/fleet-registry.md) for the short version of section 4.
