---
name: smoke-test
description: Run the project's manual smoke test, seeding known data, walking the documented user stories in a real browser, and recording what actually happened. Use when the user says "smoke test", asks to manually verify a flow end to end, or references the project's smoke/QA plan.
---

# Smoke test

A **human-eye pass through real flows in a real browser**, separate from the automated suite. Its
job is to catch what assertions don't: broken layout, wrong copy, a button that does nothing, an
email that never arrives, a page that returns 200 while showing an empty state.

## First: find the project's plan and fixtures

| Need | Where to look |
|---|---|
| The story list | `smoke.md`, `docs/qa.md`, or whatever `CLAUDE.md` names |
| Seed command | `package.json` `scripts`, commonly a `seed:*` script |
| Test accounts | The plan doc or `CLAUDE.md`: roles, logins, how each authenticates |
| Results file | An existing `*-results.md`. Ask before creating one |

Where there is no plan document, ask which flows they want covered rather than inventing a list.

## Running it

1. **Seed first**, so the data is in a known state. Skipping this is how you spend twenty minutes
   debugging a fixture.
2. **Confirm the app is reachable** at the URL the plan assumes.
3. **Walk the stories in order.** Drive the real UI: click, type, submit. Calling the API directly
   shortcuts past the surface a user touches, so keep it for stories about the API.
4. **Verify the side effects as well as the screen.** Where a step should send an email, write a
   record or schedule a job, check that it did. Most projects log notifications somewhere queryable
   in non-production; find it before you start.
5. **Screenshot the meaningful states**, full-page. A viewport crop hides exactly the layout break
   you're looking for.

## Recording results

For each story: **what you did**, **what you expected**, **what happened**. Pass or fail per story,
rather than one verdict for the run.

A failure gets captured with enough to act on: the URL, the inputs, the visible error, the console
output, and a screenshot. "Booking failed" is not a bug report.

Distinguish clearly:

- **App bug**: the product is wrong.
- **Fixture or environment problem**: seed data, credentials, or a service that isn't running.
- **Plan drift**: the product changed on purpose and the plan is stale. Say so and flag it.

## Guardrails

- **Don't fix bugs mid-run** unless asked. Finish the pass, report everything, then fix. Stopping
  at the first failure leaves the rest of the surface unchecked.
- **Don't mutate production data.** Confirm the environment before a destructive step.
- **Report failures plainly**, including the inconvenient ones. A smoke test that always passes
  isn't being run properly.

## Done means

- Every story in scope has a pass or fail with evidence.
- Failures are triaged into app bug, environment, or stale plan.
- The user has a list they can act on, in priority order.
