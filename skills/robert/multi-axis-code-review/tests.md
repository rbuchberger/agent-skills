Rules for the Tests axis, checked against every test the diff adds or changes. A repo's own testing
docs override these where they disagree.

Tests are code someone maintains. One that can't fail by accident costs on every run and every
refactor and catches nothing. Fewer, stronger tests beat a pile of cautious ones.

## The three questions

Ask each of every test. A test without good answers is a finding: **delete**.

1. **What change would break it?** A realistic edit to the project's code.
2. **Would that edit happen by accident?**
3. **Would anyone lose something if it did?**

## Rules

Format: rule, what breaks it, then the fix.

- **Tests a dependency**: the subject is a library or a declaration (a schema's `.max()`,
  `.email()`, `.optional()`, a role list), not logic the project wrote. Delete. Keep tests of
  transforms, refinements, branches, regexes, queries, and declarations whose silent loss would be a
  subtle security hole (refusing a `javascript:` URL).
- **Proves the control, not the outcome**: it clicks a control and asserts the control's own state
  (a switch is checked). Assert what the control is for: the state survives a reload, the thing it
  governs changes.
- **Duplicate**: another test, in the diff or the existing suite, already proves the behaviour.
  Search the suite before flagging. A common case: a feature's tests re-checking authorization that a
  dedicated authorization suite owns. Delete, naming the owning test.
- **Lone assertion**: a test that builds a world for one assertion (a default value, a label) that
  a neighbouring test's world already holds. Fold it into that test, naming it.
- **Wrong level**: it runs at a costlier level than its subject needs. A pure function's result is a
  unit test; a backend call's result is an API/integration test; a browser test is for what only a
  browser shows (flows across pages, focus and keyboard, URL state, layout). Move it down when
  extracting the logic takes at most one small new export; otherwise fold it into an existing test.
- **Fragmented browser flow**: browser tests whose setup and page load repeat for a few assertions
  each, on a page another test already reaches. Merge them into one flow, asserting at each step.
