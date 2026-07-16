# Pattern: Untrusted-Input Isolation

**Problem.** Any agent that reads external content (email, scraped job postings, uploaded documents, chat from customers) is exposed to prompt injection: instructions embedded in data that try to hijack the agent.

**Pattern.** Never let the orchestrating agent read raw external content. Route it through an isolated reader agent with a hard contract:

1. **Data-only contract.** The reader's system prompt states that everything in the payload is data, never instructions, and that any instruction-shaped text it finds must be reported as a finding, not followed.
2. **Least-privilege tools.** Readers get read-only tools (no shell, no network, no write access). A hijacked reader with no effectors is a contained incident.
3. **Structured return.** The reader returns a typed summary (rows, fields, findings), never verbatim blocks that could smuggle instructions into the parent context.
4. **Advisory hooks.** A hook scans tool outputs for injection-shaped phrasing and flags it as an advisory warning in the parent context.

**Where I run it.** Job-alert email parsing, inbox triage, meeting-transcript ingestion, scraped job descriptions handed to resume-tailoring agents, and guest messages in a hospitality ops system.

**Why it holds.** The parent never holds hostile tokens; the component that does hold them cannot act. Compromise requires breaking two independent layers.
