# Pattern: Provenance Gates (No-Fabrication by Construction)

**Problem.** Language models fill gaps confidently. In externally-facing artifacts (resumes, financial models, client deliverables, compliance documents), a single fabricated number or inflated scope claim can cost more than the artifact is worth.

**Pattern.** Make provenance a shippable gate, not a virtue.

1. **Canonical source of truth per claim type.** Hard facts live in one blessed document (master CV, source data file, signed contract). Positioning and narrative live in a versioned knowledge base. Everything downstream is a projection.
2. **Provenance map.** Before an artifact ships, every number, name, date, title, dollar figure, percentage, and scope claim is paired with its source line or an explicit user confirmation from the current session. No "implied by other facts" tier exists.
3. **Red-flag heuristics trigger re-checks.** Round large dollar figures, suspiciously clean percentages, scope broader than the source, and titles or awards absent from the source each force a source lookup before the claim survives.
4. **Leak register.** A parallel gate lists what must never ship (confidential figures, guarded valuations, third-party names) and is checked against the final artifact, not the draft.
5. **Unprovable metrics are demoted.** Self-measured numbers that no third party could verify are folded into qualitative statements instead of leading a claim.

**Where I run it.** Every resume and cover letter, financial models, market research briefs, and any public writing that carries statistics.

**Why it compounds.** Once claims trace to sources, updating the source updates every future artifact, and audits become greps.
