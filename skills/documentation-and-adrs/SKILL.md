---
name: documentation-and-adrs
description: Create and maintain architecture decision records, API documentation, changelogs, and documentation-drift reviews grounded in repository evidence. Use when documenting a significant decision, changing a public API or user-facing behavior, checking whether docs match current code, or preserving design rationale.
---

# Documentation and ADRs

## Overview

Document decisions, not just code. Code shows what was built. Useful documentation also explains why it was built this way, which constraints applied, and which alternatives were rejected.

Every factual claim must be traceable to evidence available in the current task. Do not turn a plausible explanation into a recorded decision.

## Evidence and Git safety

Before writing or editing documentation:

1. Read the applicable project instructions and existing documentation conventions.
2. Inspect the current source, schemas, tests, configuration, and relevant history that support the requested document.
3. Distinguish direct observations, user-supplied context, and inference. Mark unresolved claims as unverified instead of filling gaps with guesses.
4. Cite precise local evidence such as `path:line`, a symbol, a test, or a full commit hash. Cite only files and history actually inspected.
5. Preserve conflicting evidence and uncertainty in the document or report it to the user.

Git inspection is read-only. Suitable commands include `git status`, `git log`, `git show`, `git diff`, `git blame`, and `git merge-base`. Do not automatically commit, push, stage, tag, merge, rebase, reset, restore, clean, switch branches, or change Git configuration. Run a Git mutation only when the user explicitly requests that action. Editing a requested documentation file does not authorize a Git mutation.

## When to use

- Making a significant architectural decision
- Choosing between competing approaches
- Adding or changing a public API
- Shipping a feature that changes user-facing behavior
- Onboarding new team members or agents
- Reviewing documentation that may be stale
- Explaining a recurring non-obvious constraint

Do not document obvious code, restate every line in comments, or create durable docs for a throwaway prototype unless the user asks.

## Workflow

1. **Establish scope.** Identify the audience, decision or behavior, requested output, and existing project conventions.
2. **Collect evidence.** Read current source and tests first. Use Git history to recover rationale or chronology when present, not as a substitute for current code.
3. **Draft with provenance.** Record verified facts, relevant assumptions, rejected alternatives, and unresolved questions. Do not invent issue numbers, dates, ownership, benchmarks, or rationale.
4. **Verify.** Check names, commands, API signatures, paths, links, and examples against their sources. Run existing validation commands when useful and available, without installing dependencies automatically.
5. **Report limits.** Summarize files changed and checks run. State what could not be established and confirm that no automatic Git mutation was performed.

## Architecture Decision Records

Use ADRs for framework or dependency choices, data models, authentication strategies, API architecture, infrastructure, and other decisions that are expensive to reverse.

### Match the existing convention first

Inspect existing ADRs, project instructions, and ADR configuration such as `.adr-dir`. An established convention overrides the defaults below. Match:

- **Location and format:** directory, extension, Markdown or reStructuredText, and templates such as MADR
- **Numbering and naming:** continue the existing sequence rather than restarting at 001
- **Headings:** reuse the project's section names and status values

If evidence conflicts, surface the conflict. Do not silently introduce another scheme. If no convention exists, use `docs/decisions/` with sequential names such as `0001-use-postgresql.md`.

### Default ADR structure

```markdown
# ADR-001: <Decision title>

## Status
Proposed

## Date
<ISO date of this record>

## Context
<Verified requirements, constraints, and forces. Identify the source of each important fact.>

## Decision
<The chosen approach and its scope.>

## Evidence
<Source paths and lines, test results, full commit hashes, or user-provided decision context.>

## Alternatives Considered
### <Alternative>
- Evidence: <what was actually established>
- Trade-offs: <verified or explicitly inferred trade-offs>
- Rejected because: <recorded rationale, or state that the rationale is unavailable>

## Consequences
<Expected positive, negative, operational, and reversible consequences. Label predictions as expectations.>

## Verification
<Checks or observations that will show whether the decision works.>
```

Do not delete old ADRs. When a decision changes, add a new ADR that supersedes the old one and update the old status according to project convention. Preserve historical context.

## Inline documentation

Comment on why, not on what the code already says.

```typescript
// Fixed windows reopen on the first request after expiry rather than on a
// clock schedule. A client can spend the full limit on either side of expiry.
if (now - windowStart > WINDOW_SIZE_MS) {
  counter = 0;
  windowStart = now;
}
```

Do not add comments that rename the next statement, leave placeholder work comments for tasks that should be completed now, or retain commented-out implementations. Document verified gotchas where they matter and link to the relevant ADR when one exists.

## API documentation

For REST, GraphQL, and library interfaces, document the actual contract:

- Purpose, parameters, return values, errors, authentication, and side effects
- Constraints and defaults verified in implementation or schema
- Examples tested or checked against current types and validation logic
- Deprecation and migration behavior with supporting evidence

Prefer types and inline documentation when the project already uses them. Keep OpenAPI, GraphQL schemas, and generated references synchronized with their source of truth. Do not claim an error code or validation limit that is not present in evidence.

```typescript
/**
 * Creates a task.
 *
 * @param input Task creation data; title is required by CreateTaskInput.
 * @returns The created task with its server-generated ID and timestamps.
 * @throws {ValidationError} When input fails the documented schema.
 */
export async function createTask(input: CreateTaskInput): Promise<Task> {
  // Implementation remains the source of truth for this contract.
}
```

## README and changelog maintenance

A project README should help a reader run and understand the current project. Include a concise description, prerequisites, setup, development commands, testing, architecture overview, and contribution path as applicable. Verify every command and path before presenting it as working.

For shipped changes, follow the existing changelog format. Record only changes supported by the actual diff, release notes, issues, or user input. Do not invent release numbers or dates.

When correcting a document with a change log, append a dated entry explaining why it changed. Never rewrite or collapse earlier entries. Git may retain old text, but the log records the reasons.

## Documentation for agents

Keep project instruction and specification files current, including `AGENTS.md`, `SKILL.md`, `README.md`, and project-specific rules where present. ADRs help future agents avoid reopening settled decisions. Inline gotchas warn them about verified traps. Do not copy repository-specific instructions into unrelated projects or global configuration.

## Prose review

After checking technical content:

1. Mark details that must survive editing: names, numbers, units, commands, paths, links, conditions, trade-offs, and uncertainty.
2. Replace stock introductions, promotional adjectives, and repeated summaries with concrete information.
3. Do not replace an unsupported claim with an invented example or a stronger guarantee.
4. Compare the edit with the original and its sources. Restore lost qualifiers and explain unresolved factual questions rather than polishing them away.

## Documentation drift

A document that was once accurate can still read as authoritative after code changes. Decide from current files and version-control evidence, not from tone.

A read-only comparison for a tracked code and documentation pair can use:

```bash
code=$(git log -1 --format=%H -- src/rate-limiter.js)
doc=$(git log -1 --format=%H -- docs/rate-limiter.md)
if [ -z "$code" ] || [ -z "$doc" ]; then
  printf '%s\n' "can't tell: missing path history"
elif [ "$code" = "$doc" ]; then
  printf '%s\n' "changed together most recently"
elif git merge-base --is-ancestor "$doc" "$code"; then
  printf '%s\n' "possibly stale: code changed after the doc"
elif git merge-base --is-ancestor "$code" "$doc"; then
  printf '%s\n' "doc changed after the code"
else
  printf '%s\n' "can't tell: history is unordered"
fi
```

This is a triage signal, not proof of semantic accuracy. Read the current content either way. Divergent branches, rebases, shallow clones, missing history, and absent Git metadata can make ordering indeterminate. Report `can't tell`, never `current`, in those cases.

## Common rationalizations

| Rationalization | Reality |
|---|---|
| "The code is self-documenting" | Code shows what. It does not reliably preserve why, alternatives, or constraints. |
| "We will document the API when it stabilizes" | Writing the contract exposes ambiguity and helps stabilization. |
| "History proves the rationale" | A commit shows what changed. Rationale requires a message, record, or explicit inference label. |
| "The prose sounds confident, so it is current" | Confidence is not evidence. Compare source and history. |
| "I will tidy old changelog entries" | Rewriting them destroys historical reasons. Append corrections. |

## Red flags

- Architectural decisions with no written rationale or evidence
- Public API claims that disagree with code or schema
- Commands, links, issue references, or dates invented to complete a template
- Documentation called current when commit ordering is indeterminate
- Placeholder work comments or commented-out code left as documentation
- Changelog history rewritten rather than appended
- Git mutations performed as a side effect of documentation work

## Verification

Before declaring documentation complete:

- [ ] Significant decisions follow the existing ADR convention and preserve evidence
- [ ] Facts are grounded in inspected source, tests, user context, or Git evidence
- [ ] Inferences and unresolved questions are labeled
- [ ] API contracts and examples match current implementation
- [ ] README commands and paths are verified or clearly marked unverified
- [ ] Prose edits preserve names, numbers, trade-offs, and qualifiers
- [ ] Change logs were appended rather than rewritten
- [ ] Drift with indeterminate ordering is reported as `can't tell`
- [ ] Existing relevant checks were run when available, with results reported
- [ ] No Git mutation was performed automatically
