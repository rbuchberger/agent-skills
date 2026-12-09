---
name: multi-axis-code-review
description: Review changes since a commit, branch, or tag on separate axes, Standards, Spec and Tests, in parallel subagents. Use to review a branch, PR, or work-in-progress, or "review since X".
---

Review the changes since a fixed point, committed or not, on separate axes:

- **Standards**: does it follow the repo's documented coding standards?
- **Spec**: does it implement the originating issue or spec?
- **Tests**: does every test it adds or changes earn its place?

## 1. Pin the fixed point

Use the ref the user gave (SHA, branch, tag, `HEAD~5`); ask if none. The diff is
`git diff --merge-base <ref>` plus the untracked files (`git ls-files --others --exclude-standard`).
Confirm `git rev-parse <ref>` resolves and the diff is non-empty before going further. List commits
with `git log <ref>..HEAD --oneline`.

## 2. Find the spec

In order:

1. Issue refs in commit messages (`#123`, `Closes #45`, `!67`), fetched per
   `docs/agents/issue-tracker.md`.
2. A path the user passed.
3. A spec under `docs/`, `specs/`, or `.scratch/` matching the branch or feature.
4. Ask the user. If there is no spec, skip the Spec axis.

## 3. Find the standards

Repo docs on how code should be written, such as `CODING_STANDARDS.md` or `CONTRIBUTING.md`, and
separately the repo's docs on writing tests (a `testing.md`, a test-writing skill). If the diff adds
or changes no tests, skip the Tests axis.

## 4. Dispatch every axis in one message

One `general-purpose` agent per axis, each with a fresh context window, all in the foreground.
Give each both diff commands and the commit list, plus:

**Standards**: the standards files, and this brief: "Read `<this skill's directory>/smells.md`.
Report per file/hunk: (a) every violation of a documented standard, citing file and rule; (b) any
smell from smells.md, named, with the hunk quoted. Documented-standard breaches can be hard
violations; smells are always judgement calls, and a documented standard overrides them. Skip
anything tooling enforces. Under 400 words."

**Spec**: the spec path or contents, and this brief: "Report: (a) requirements missing or partial;
(b) behaviour in the diff not asked for (scope creep); (c) requirements that look implemented but
wrong. Quote the spec line for each. Under 400 words."

**Tests**: the repo's testing docs, and this brief: "Read `<this skill's directory>/tests.md`; the
repo's testing docs override it. Be a hawk: put every test the diff adds or changes to the three
questions and every rule. Report per test: file and test name, the rule it breaks, and the fix
(delete, fold into a named test, move to a named level, assert a named outcome). Prune and move
only: missing coverage belongs to the Spec axis. Under 400 words."

## 5. Report

Each axis's report under its own heading (`## Standards`, `## Spec`, `## Tests`), verbatim or
lightly cleaned. Keep the axes separate so one can't mask another: no merging or reranking. End with
one line: finding count per axis and the worst issue within each, with no overall winner. Note any
axis skipped.
