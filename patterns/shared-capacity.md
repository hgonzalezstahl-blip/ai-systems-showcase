# Pattern: One Slot Rule for Heavy Jobs on a Shared Machine

**Problem.** Several agent sessions and scheduled jobs share one computer. Each is well behaved on its own, and none can see the others. Two heavy jobs start together, both slow down, a safety check in a third one times out, and the log of each job blames something local.

**Pattern.** Treat heavy work as a shared resource with one allocator and one check that everybody runs.

1. **One allocator.** A single registry lists what runs where, when, and for how long at most. A new schedule is checked against it before it is added.
2. **One gate, read by program.** Before starting heavy work, a session runs the same small script and starts only on a clear yes. Reading the situation "by feel" is not allowed, because every session feels alone.
3. **Wait with a limit, then skip loudly.** A job that finds the slot taken waits up to a set time, then skips and writes a line naming what blocked it. A silent skip looks exactly like a success with nothing to do.
4. **Light work stays free.** Single commands and reading need no slot. Only work that starts many programs at once does: test suites, builds, groups of agents. It runs at low priority with a cap on parallel starts.
5. **Quiet means quiet.** While a sensitive job runs, nobody starts heavy work, including the coordinator.
6. **Raise the limit by changing the check.** More memory or a larger budget does not lift the rule by itself. Each launcher's own check is changed and reviewed first; until then the old limit applies to it.

**Three lessons from running it.** First, the bottleneck was not the one I assumed. The machine had memory and computing power to spare; what stalled the jobs was the number of programs being started, because every agent action starts several small ones. Second, an overlap checker had already flagged a clash before it happened, but the line sat among many known warnings and nobody acted. A warning that lives among accepted warnings is not a control. Third, the gate once said "quiet" at the very minute a job was due: the scheduler had already moved on to showing the next run, so the gate now also has to look at what started in the last few minutes.

**Where I run it.** The machine that hosts my scheduled agents, builds, and interactive sessions.

**What it does not do.** This is cooperation, not enforcement by the operating system. A program that never asks the gate is not stopped by it, so every launcher has to carry the check.

**Why it holds.** The question "is it safe to start now?" has one answer from one place, and a job that did not run says so.
