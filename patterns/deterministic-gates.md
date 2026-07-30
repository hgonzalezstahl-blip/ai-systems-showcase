# Pattern: Deterministic Gates (Ground-Truth Verification)

**Problem.** An agent reporting "done, all steps succeeded" is a claim, not evidence. Language models summarize optimistically, wrapper scripts propagate only the last exit code, and scheduled jobs die in ways that never reach their own logs. If success is whatever the process says about itself, failures surface days later, downstream, as missing data.

**Pattern.** After every automated run, a deterministic gate inspects what is actually true on disk and in the target systems. Only the gate's verdict counts; the run's self-report is discarded.

1. **Assert artifact truth, not narration.** The gate checks the outputs the run was supposed to produce: expected files exist, sizes and page counts fall within bounds, row counts match, timestamps moved. A log line saying a document was generated proves a log line was written.
2. **Check the exit code of every step, not just the last.** A wrapper that runs five steps and returns the fifth's exit code converts four silent failures into green. Each step records its own code; the gate fails on any nonzero, and a shell configured to continue past errors is treated as a gate bug.
3. **RED/GREEN status files, with freshness asserted separately.** The gate writes a machine-readable status file (RED or GREEN, timestamp, per-check detail) that dashboards consume. The key failure mode: a process killed early never writes RED, so yesterday's GREEN silently becomes today's status. A green older than the expected cadence is therefore RED by definition; staleness is a first-class failure, not an absence of failure.
4. **Liveness is checked against the source system, not a downstream store.** Comparing two internal stores proves they agree, not that either is alive. The freshness assertion must reach the system of record: if the source has newer data than the store, the pipeline is behind no matter how consistent everything downstream looks.
5. **One log, one writer.** A wrapper must never tee or redirect into its child's own log file. On some platforms the resulting file lock kills the child outright; on all of them, interleaved writers make the log useless as evidence. Every process writes its own file; the gate reads all of them.
6. **A gate is trusted only after it has failed.** Before believing a new gate's green, reproduce the failure it guards against and watch it go red. A gate that has never fired is indistinguishable from a gate that cannot fire.

**Two war stories.** A nightly pipeline reported exit 0 for weeks while producing nothing: the machine entered system standby mid-run, the child processes were killed, and the wrapper's own exit code, the only thing checked, stayed clean. Per-step exit codes plus artifact assertions turned an invisible failure into a next-morning RED. Separately, an audit job that compared two internal stores stayed green for days while the upstream ingest was dead: both stores were equally stale and agreed perfectly. The fix was rule 4, asserting freshness against the source rather than consistency between copies.

**Where I run it.** Nightly maintenance agents, document-generation pipelines, scheduled ingest jobs, and any workflow where an LLM or a wrapper script is the one announcing success.

**Why it holds.** The gate shares no code path and no incentives with the thing it verifies. The run can hallucinate, swallow errors, or die silently; the gate only ever looks at what exists afterward, and it has been proven able to say no.
