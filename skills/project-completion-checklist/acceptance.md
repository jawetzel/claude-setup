# Acceptance: when we are done

The project is done when every story in scope has acceptance criteria, every criterion has been
shown to hold, and the person who owns the scope has accepted each story as complete.

## Scope is written down

Scope, its changes and every acceptance record live in `docs/scope/`.

- [ ] **`docs/scope/` exists** and holds everything below.
- [ ] **The in-scope stories are listed** for this release, drawn from the stories in
      [documentation.md](documentation.md).
- [ ] **What is out of scope is listed too**, so a missing feature reads as a decision rather than
      a gap.
- [ ] **The scope owner is named**: the person whose acceptance closes a story.
- [ ] **A change to scope is recorded** (added, dropped or deferred, and by whom), never made by
      quietly leaving a story unfinished.

## Every story has acceptance criteria

- [ ] **Each in-scope story has acceptance criteria**: observable outcomes a person or a test can
      check as true or false. "Works well" and "is fast" are not criteria; "the receipt email
      arrives with the order total" is.
- [ ] **Criteria cover the unhappy paths** the story names, not only the success.
- [ ] **Each criterion says how it is verified**: an automated test, a smoke-test step, or a manual
      check with evidence.
- [ ] **Criteria that are product promises are automated tests**, so a later change cannot
      silently reverse them.

## Every story is accepted

- [ ] **Every criterion has passed**, with evidence: the test name, the smoke run, or the
      screenshot.
- [ ] **The scope owner has accepted each story**, recorded with the date and against what was
      shown to them.
- [ ] **A story accepted with known issues** lists them, and each is either in a later scope or
      explicitly accepted as is.
- [ ] **Nothing in scope is left unaccepted.** One unaccepted story means the project is not done.

## How to check

Read `docs/scope/` and list the in-scope stories. For each: its criteria, each criterion's verification and evidence, and
its acceptance record. Report stories without criteria, criteria without evidence, and stories
not yet accepted. The project is done only when all three lists are empty.
