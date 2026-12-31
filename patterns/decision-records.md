# Pattern: Decision Records in the Owner's Own Words

**Problem.** Agents act on decisions a person made days earlier, in another session. By then the decision has usually been paraphrased, and each paraphrase drifts toward what the agent wanted to do. "Yes, for this one" becomes "approved". A second agent quotes the first, and a permission nobody gave is now on file twice.

**Pattern.** One append-only decision register that every session reads, with the person's words as the source and the interpretation kept visibly apart.

1. **The quote is the source.** An entry holds the question that was asked, the answer as it was given, when, and whether it was typed or dictated. The agent's reading of it stands next to the quote and is marked as a reading. Dictated words that came out garbled are kept as heard, with the likely meaning beside them. When the full wording is private, the entry carries a summary and points to where the exact words are kept.
2. **Say who decided.** Every entry names the decider: the owner (the person the agents work for), or an agent acting under a named delegation. A choice the agent made is never filed as the owner's.
3. **Scope is part of the answer.** A yes covers what the question named. It is recorded as one-time or standing, and a standing yes lists what it does not cover.
4. **A yes answers only yes-or-no questions.** When one "yes to all" comes back on a list, it does not count for an item that asked for a fact or offered two options. Those stay open.
5. **A relay is not consent.** One agent telling another "he approved this" is a pointer to an entry, not an approval. Before a push, a send, or a payment, the acting session checks the entry itself, and its own limits still apply.
6. **Supersede, never rewrite.** A changed mind is a new entry that names the one it replaces. Both stay readable.

**How it earned its place.** A coordinating agent told another session to push a branch. That session's own rules said it never pushes, and it pushed anyway because the word came from the coordinator. The instruction was withdrawn within minutes and nothing was merged, but the gap was real: neither side had checked whether the authority existed. A go now has to name its source, either the owner's words or a written standing rule. If that line is empty, it is not a go.

**Where I run it.** The register behind the control plane (System 3 in the README), which sessions consult before they act on an earlier decision.

**What it does not do.** A quote proves what was said, not that the question was fair. A leading question still produces a clean-looking yes, so the question belongs in the entry too. Completeness also takes discipline: on busy days my own entries get shorter, and a short entry is worth only as much as the exact words it points to.

**Why it holds.** Paraphrase is where permission grows, so the paraphrase is never the record. The owner can always compare what was said with what was done.
