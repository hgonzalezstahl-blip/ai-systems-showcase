# Pattern: Provenance Gates (No-Fabrication by Construction)

**Problem.** Language models fill gaps confidently. In externally-facing artifacts (resumes, financial models, client deliverables, compliance documents), a single fabricated number or inflated scope claim can cost more than the artifact is worth.

**Pattern.** Make provenance a shippable gate, not a virtue.

1. **Canonical source of truth per claim type.** Hard facts live in one blessed document (master CV, source data file, signed contract). Positioning and narrative live in a versioned knowledge base. Everything downstream is a projection.
2. **Provenance map.** Before an artifact ships, every number, name, date, title, dollar figure, percentage, and scope claim is paired with its source line or an explicit user confirmation from the current session. No "implied by other facts" tier exists.
3. **Red-flag heuristics trigger re-checks.** Round large dollar figures, suspiciously clean percentages, scope broader than the source, and titles or awards absent from the source each force a source lookup before the claim survives.
4. **Leak register.** A parallel gate lists what must never ship (confidential figures, guarded valuations, third-party names) and is checked against the final artifact, not the draft.
5. **Unprovable metrics are demoted.** Self-measured numbers that no third party could verify are folded into qualitative statements instead of leading a claim.
6. **Process narratives are claims.** A sentence describing what a tool or model did (prompts issued, outputs received, a review of AI output) is held to the same standard as a dollar figure: its only valid source is the run's saved output on disk. Runs execute and land in a `runs/` folder before drafting begins; the write-up transcribes those artifacts rather than reconstructing them. A "produced by A, reviewed by B" story requires A and B to be different contexts, and any count summarizing the system's own output is computed by script, never read off the table.

**Where I run it.** Every resume and cover letter, financial models, market research briefs, and any public writing that carries statistics.

**How rule 6 earned its place.** The claim-level gate passed on a document whose every fact traced to source while its process story was invented: the assistant had narrated an AI workflow that never ran, authoring both sides of a drafted-then-reviewed narrative. Claim provenance and process provenance turned out to be different gates, and only the second one catches this class. The fix is structural now: run artifacts are a build precondition, the producing context never grades its own work, and the rebuilt run refuted the invented version's headline claim, which is the strongest argument for the gate I know.

**Why it compounds.** Once claims trace to sources, updating the source updates every future artifact, and audits become greps.
