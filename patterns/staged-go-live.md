# Pattern: Staged Go-Live with a Way Back

**Problem.** A fix to something that already runs unattended can be riskier than the bug it fixes. The next scheduled run uses whatever is on disk, nobody is watching, and a half-copied file or a wrong path fails silently at night. An agent that edits the live file and reports "fixed" has skipped every step where the mistake would have shown.

**Pattern.** Three roles, never held by one context: an author who prepares the change, a re-checker who did not write it, and an owner who decides. The owner is a person, or a coordinating session acting under that person's written standing rule, which it has to quote.

1. **Fingerprint the live version first.** Record its hash and keep a verified copy. That copy is the way back, and it exists before anything changes.
2. **Stage beside, never in place.** The new version goes to a separate path, and the diff is produced from the two files themselves, not from a description of them.
3. **Prove the staged version.** Replay the input that failed, and at least one case that already worked. External writes are stubbed. "It ran" is not a proof; a proof names the input, the expected result, and the observed result.
4. **Independent re-check.** A fresh context recomputes the hash, regenerates the diff, and reruns at least one proof itself. Its brief never contains the author's verdict.
5. **The go covers exact bytes.** The owner approves one hash inside one time window. Any later edit voids both the re-check and the go. A passed review is not a go; they are separate words from separate roles.
6. **Switch and read back.** The file is replaced in one atomic step, then its live hash is compared with the approved one. "Live" may be written only after they match.
7. **Keep the way back until the first real run is checked.** If that run fails, roll back first and diagnose second. A first run that has not happened yet is reported as unverified, not as fine.

**Release texts get the same treatment.** For a document or a deck the re-checker is a cold reader: a fresh context that sees only the finished pages and answers the questions the real audience will ask. A wrong answer is a defect in the page. After a fix, a new reader is used, because the first one already knows what the page meant to say.

**Two war stories.** A go-live script printed that another job was still running, then replaced the live file anyway: it reported the condition but did not act on it. The rule since then is that every condition of a go must be able to stop the script. Separately, a reviewed and drilled script was started inside a new wrapper with one different shell setting. The files it wrote became unreadable for one service, which stayed down until the permissions were repaired. The review had covered the script, not the wrapper, and the wrapper was untested code on a live server.

**Where I run it.** Scheduled scripts, task definitions, launchers, and the prompts that unattended agents read. Code in a repository with its own review and CI goes through that pipeline instead.

**What it does not do.** An author and a re-checker built on the same model can share a blind spot. That is why the re-checker must rerun a proof rather than only read one, and why the way back stays in place after everyone has agreed.

**Why it holds.** No single context can change what runs. The approval is tied to bytes instead of intentions, and a wrong decision costs one copy operation to undo.
