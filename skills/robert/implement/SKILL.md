---
name: implement
description: Implement provided ticket.
---

Implement the provided ticket or spec. Given a ticket reference, fetch the ticket and its spec, if
any, from the issue tracker and state its title before starting; ask if the reference is ambiguous.

1. Write tests at pre-agreed seams, using /tdd where the project's test setup makes
   it practical. Typecheck often and run scoped tests while iterating.
2. Commit per /git-commits.
3. Run /multi-axis-code-review and address what it raises, still test-first. Fold the fixes into
   the commits from step 2, per /git-commits.

Don't push or open a PR unless asked.

Done when: the ticket is implemented, the full checks and test suite pass, review items are
addressed, and the worktree is clean with everything committed.

## Completion report

The user may not read this session, so put anything worth saying in a comment on the issue, or under
`## Implementation` in the relevant markdown file. As a subagent, keep your report to the
orchestrator under 10 lines.
