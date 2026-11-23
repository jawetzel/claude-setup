---
name: testing-protocol
description: Write and run the project's automated tests, deciding what a change needs (unit or end-to-end), where it goes, which command to run, and the green-before-checkpoint gate. Use when adding tests for a change, when a test fails, or as the testing step of a checkpoint protocol.
---

# Testing protocol

## First: read the project's own test conventions

1. **`tests/CLAUDE.md`** or `tests/README.md`. Many projects keep a full guide here: helpers,
   fixtures, auth shortcuts, known flakes. It is authoritative over this skill.
2. **`package.json` `scripts`**. `npm test` might run unit only, unit plus e2e, or a custom runner.
   Read it rather than assuming.
3. **An existing test near the code you changed**, and match its imports, mocking style and naming.

## What a change needs

| The change is | Write |
|---|---|
| A calculation, business rule, validator, or pure helper | **Unit test.** Assert the rule directly, including boundaries and failure cases. |
| A new or changed user-visible flow | **End-to-end test** covering the happy path plus the one failure a user would actually hit. |
| A bug fix | **A test that fails without the fix.** Write it first where you can; otherwise verify it fails by reverting the fix. A regression test that passes on the broken code is not one. |
| A scheduled job, worker, or webhook | **Unit test** the gating and payload logic, driving it through whatever test trigger the project exposes. |
| Pure refactor, no behavior change | Nothing new. The existing suite passing *is* the assertion. Say so explicitly. |
| Copy, styling, or layout only | Usually nothing. Add a check only where the copy encodes a claim that could go stale. |

Test the **rule**, not the implementation. A test asserting that a function calls another function
breaks on every refactor and catches nothing.

## Where tests go

Follow the structure already present: unit tests inside the module they test, by ring, end-to-end
specs kept separately. Put a new test next to the tests for the thing it tests.

**There are usually three categories.** Between unit and end-to-end sit **adapter integration
tests**, exercising one adapter against a real dependency instead of a fake. Where the project
marks them in the filename, commonly an `int` segment, keep using it: that mark is normally the
only thing telling them apart, since the runner collects both.

## Running

- **While iterating, run the narrow subset**, filtered by path or test name. Full end-to-end runs
  are slow and noisy; save them for the checkpoint.
- **End-to-end suites usually have preconditions**: a running dev server, a seeded database, an env
  var pointing at the right host. A suite that can't reach the app fails in ways that look like app
  bugs, so check the test guide before concluding a failure is real.
- **Re-seed when tests share state**, before drawing conclusions from a run after one that mutated
  fixtures.

## The gate

The unit suite must be **green** before a checkpoint, and the type and lint checks clean.

When a test fails, in this order:

1. **Is the test wrong?** Only where the intended behavior genuinely changed. Update it and say so.
2. **Is the harness wrong?** Missing server, stale seed, expired credential.
3. **Otherwise the code is wrong.** Fix the code.

**A skipped test is a failed test.** Read the skipped count as well as the failure count. A `skipIf`
on an environment variable nobody sets never runs on any machine, and the run looks identical to
one where those tests passed, so an entire layer can sit uncovered behind a green suite. Find out
what gates a skipped block and whether that gate is ever satisfied.

An integration needing a secret has three honest options, in order. **Mock the transport**, so the
adapter's parsing, error and fallback branches run offline, which usually reaches more than a live
call. **Boot the dependency yourself** where it is something you can run locally. Failing both,
**do not implement it**: a last resort rather than a peer of the other two. Take it explicitly and
record the gap. Writing the test and letting it skip buys the appearance of coverage and none of
the substance.

Never skip, delete, weaken or `.fixme` a test to reach green. A failing test is information, and
suppressing it destroys the information while keeping the bug. Where a test exposes a real bug that
is out of scope, say so and let the user decide.

## Coverage map

Where the project keeps a document mapping planned scenarios to test files, update it whenever you
add or remove coverage. An out-of-date coverage map reports safety that isn't there.

## Done means

- New logic has a test that would fail without it.
- The unit suite is green and the type check clean, with the actual output rather than an
  assumption.
- Any coverage map reflects what now exists.
- You can state the test counts and what you added.
