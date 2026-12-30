# Pattern: Evaluator-Optimizer Loops with Reader Panels

**Problem.** Single-pass generation produces plausible output, not output that survives its real audience. A written standard must survive a first-time reader, an expert, and an auditor; code must survive review, security audit, and production.

**Pattern.** Separate the generator from its evaluators, make the evaluators simulate the real gatekeepers, and loop until every gate passes.

1. **Generator** produces the artifact from canonical sources (a master document, a style guide, a spec).
2. **Reader panel**: independent evaluator agents each embody one real reader (for example a first-time reader, a subject expert, and a security reviewer). Each returns ADVANCE / HOLD / REJECT with concrete findings.
3. **MUST-FIX routing.** Findings marked must-fix go back to the generator; nice-to-haves are logged. The loop re-tests until all readers advance, with a hard iteration cap (3) to prevent thrash.
4. **Calibration against reality.** Real-world outcomes are logged per deliverable and fed back by editing the evaluators' exemplar corpus, so the panel's judgment converges on what really happens.

**Variants I run.** Code review panels with perspective-diverse verifiers (correctness, security, reproduction), adversarial refute-first verification where findings die unless they survive skeptics, and marketing copy gated by a curation scorer with a numeric floor.

**Key discipline.** The evaluator must be prompted to find problems, not to approve. An approval-biased evaluator is decoration.
