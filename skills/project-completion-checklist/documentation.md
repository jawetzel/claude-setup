# Documentation: user stories

Every operation a user can perform is written down as a user story, and every story has been
audited for the places a user gets stuck.

## Every operation has a story

- [ ] **The operations are inventoried from the code**, not from memory: every page, every form
      and action, every route or server action a control calls, every email or notification link
      that lands a user somewhere, for every role (signed out, signed in, each account type,
      operator).
- [ ] **Each operation is covered by at least one story**, and the inventory maps operation to
      story so a gap is visible. An operation with no story is unmet.
- [ ] **Each story states:** the role, what they are trying to achieve, the state they start in,
      the steps, and what they see at the end.
- [ ] **Each story covers its unhappy paths**, not only the success: invalid input, the refusal
      the server can return, a third party failing or declining, an expired link or session,
      arriving with nothing yet (empty state), and leaving halfway and coming back.
- [ ] **Stories are written in the user's words**, describing what they see and do, with no file
      paths, route names or code, so they stay true through a refactor.
- [ ] **Stories live where the smoke test reads them**, so the same list is walked in a real
      browser by the `smoke-test` skill.

## Every story has been audited

- [ ] **Every story has been run through the `check-for-problems` skill**: walked end to end,
      with the six questions asked of every step and every state it can rest in, and walked
      as each actor it touches.
- [ ] **Pass is no open severity 3 or 4 finding.** Lower findings are fixed or listed as known.
- [ ] **The audit is current**: a story whose flow changed since its last audit is re-audited.

## How to check

1. Build the operation inventory from the code and compare it with the stories.
2. For each story, find its most recent `check-for-problems` report and whether the flow changed
   after it.
3. Report operations with no story, stories missing unhappy paths, and stories never audited or
   audited before their last change.
