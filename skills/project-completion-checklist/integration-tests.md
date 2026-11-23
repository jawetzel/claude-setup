# Key stories: integration tests

The happy path of every key user story runs as an automated test through the whole stack, so the
paths the site exists for cannot break unnoticed.

## Which stories are key

- [ ] **Key stories are marked in `docs/scope/`.** A story is key when the site fails its purpose
      without it: signing up and in, the core action the product exists for, paying, and anything
      that moves money or sends something to a customer.
- [ ] **Every key story is in scope**, with acceptance criteria per [acceptance.md](acceptance.md).

## Every key story has a test

- [ ] **Each key story's happy path has an integration test** that follows the story's steps from
      the user's entry point to the outcome they see.
- [ ] **It runs through the real stack**: a browser driving the running app (Playwright or the
      project's equivalent), the real server, and a real database the test run boots and discards
      itself.
- [ ] **Third parties are faked at the transport** (payments, email, SMS, external APIs), so the
      test runs offline and on any machine. A live call to a vendor is a separate, deliberate
      check outside the suite.
- [ ] **It asserts the story's acceptance criteria**: what the user sees at the end and the state
      it left behind (the record saved, the email queued), not merely that pages loaded.
- [ ] **It never skips.** A test gated on a credential nobody sets counts as missing.
- [ ] **It runs by one documented command** and is green before release.
- [ ] **The test names its story**, so a failure reads as "checkout is broken" and the mapping from
      story to test is visible.

## How to check

List the key stories from `docs/scope/`. For each, find its integration test, confirm it drives
the real app, and run the command. Report key stories with no test, tests that skip or reach a
live vendor, and any failure.
