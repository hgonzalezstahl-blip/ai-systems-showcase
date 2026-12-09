# Fleet registry: one file that says what runs where, on which account

**The problem.** A small AI operation grows sideways. Scheduled tasks on one machine, loops on another, cloud crons, CI jobs and long interactive sessions all draw on the same few model subscriptions, and each has a weekly limit. Without one map, three failures follow:
- a limit stops routine work in the middle of the week, and nobody saw it coming;
- two automations collide on a shared resource and one silently skips;
- a job ends up on the wrong account, and nobody notices.

**The pattern.** Keep one validated registry of every host, every account (a "lane"), every shared resource and every workload. Check it against the live machines every day, and project each account's week from a meter. Placement changes only by editing the registry and following a runbook, never by drift.

## The pieces

| Piece | What it does |
|---|---|
| **The registry** (one YAML file, a closed schema) | Lists the hosts (an always-on mini PC, a laptop, a VPS, a cloud platform, CI) and the lanes (each subscription account, API credits, open models, plain code). It also holds the shared resources (browser profiles, the one-headless-run slot per host) and every workload, with its host, lane, model, schedule, owner and human gates. |
| **Static checks** | Schema, references and policies. There is also a privacy lint that refuses any account id, email address, phone number or key pattern in the file itself. |
| **Live drift checks** (does the machine match the file?) | Compare the registry with the host's real scheduler, loop configs and host markers, and check as a yes or no that the host is logged in to the account the registry expects. Unregistered tasks, missing tasks, a swapped model or a wrong login show up as RED within a day. |
| **The load model** | Reads the usage meter, assigns use to workloads, and projects each lane to its weekly reset. When a lane runs short it proposes moving a whole workload, never a slice. |
| **Runbooks** | Short checklists to move a workload, add a host or VM, add an account, or add a model. Each ends with the drift check passing on both hosts. |

## Rules that make it work

1. **One login per host.** A workload bills whatever account its host is logged into, so it changes account only by changing host. This removes a whole class of silent mistakes.
2. **One workload, one account.** Never split a workload across accounts to stay under limits. Move it whole, or not at all.
3. **Shared resources are declared.** If two workloads need the same browser profile or the same headless slot, the registry says so, and the check flags the overlap.
4. **A status nobody reads is not monitoring.** The daily result goes to a reader that already exists: an email to the owner when something turns red, or turns amber for the first time, plus a weekly line, so a silent week is noticed too.
5. **The checker never fixes things itself.** It reports. Owners change their own code, and the check confirms the result.
6. **Account fallback is a decision, not a reflex.** The rule set in advance: fall back to the second account only when more than 12 hours of work would otherwise be lost before the reset. Shorter gaps just pause.

## What a first audit found

Before the registry existed, a read-only audit inventoried 60 planned and running workloads across 5 hosts and classified each one: runs on its own, first run pending, blocked on a human, broken, off, or on a machine the audit could not see. Two findings shaped the design:
- **Hidden contention.** 3 of 7 recent unattended (headless) job runs were skipped because they shared one browser profile with interactive work. The chosen fix, not yet live, gives each unattended browser workload its own profile. Every tool flag was verified against the installed versions first, and the new profile will start empty rather than copying sign-ins and saved payment methods.
- **A pace problem in plain numbers.** One busy morning put an account's week on pace to run out before its reset. That made the load model and the fallback rule urgent instead of nice to have.

## How it grows

- **A new machine** is one host entry. Its login is registered by an attended check that proves it starts no session and stores only a hash of the account's organization id. Then the drift check runs there.
- **A new account** is one new lane.
- **A new model** enters through the same graduation the routing layer uses: shadow, canary, primary, each behind a kill switch. It never arrives as a silent swap.

## Anti-patterns this replaces

- Spreadsheets or notes that describe the fleet but are never checked against it.
- Load balancing one workload across subscriptions.
- "Self-healing" scripts that re-enable tasks or rewrite configs unattended.
- One shared browser profile for everything, including untrusted pages.
