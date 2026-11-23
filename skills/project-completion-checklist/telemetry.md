# Telemetry and admin visibility

The admin can see how every main user flow is going, find the users who are stuck, has what they
need to unstick them, and has a KPI dashboard showing how the site is doing.

## What is recorded

- [ ] **Every main user flow emits an event at each step**: started, each step reached, completed,
      failed, and abandoned (inferred from no progress within a set time). Main flows are at least
      the key stories in `docs/scope/`.
- [ ] **Each event carries** the flow and step, the user or account, a timestamp, the request id
      that ties it to the server's logs, and the outcome.
- [ ] **Every entity a user waits on has a visible status**: an order, a booking, a payment, an
      upload, a verification. Each status change is recorded with when and why.
- [ ] **Refusals and faults are recorded**: every validation or business-rule refusal answered to
      a signed-in user, every server fault, and every third-party call that failed, with what the
      user sent and what they were told.
- [ ] **Records hold no secrets** (tokens, passwords, card data, file contents) and go only to a
      store the operators alone can read.
- [ ] **Retention is decided and enforced**, and analytics that need consent ask for it first.

## Where users are stuck

- [ ] **Stuck is defined per flow**: a state held longer than expected, a step abandoned, the same
      refusal repeated, a payment declined, a verification never completed.
- [ ] **The admin sees who is stuck**, listed by flow and state, without querying the database.
- [ ] **Each user has a timeline**: their flow events, refusals, faults and status changes in
      order, so an admin can see exactly where and why they stopped.

## Unsticking them

- [ ] **Every stuck state has an admin action**, or a written reason why none is possible: resend
      the email, resend the verification, retry or refund the payment, extend the link, unlock the
      account, correct the record.
- [ ] **Each action shows the admin what they need to decide**: the user's state, the last error,
      what the action will do.
- [ ] **Every admin action is audited**: who did what to whom, when, and the result.
- [ ] **A stuck state with no action and no reason is unmet.**

## KPI dashboard

The dashboard is the admin's, behind admin access; site visitors never see it.

- [ ] **The KPIs are chosen and written down**, each with a definition, its source and its period.
      A typical set: visitors, sign-ups, activation (reached the core action), conversion, revenue,
      retention, failed flows, error rate, response time.
- [ ] **The dashboard shows each KPI's current value and trend** against the previous period.
- [ ] **Numbers reconcile with their source of truth**: revenue matches the payment provider,
      sign-ups match the accounts store.
- [ ] **The admin is told when something breaks**: a key flow's completion rate drops, errors
      spike, or a third party starts failing, without having to be looking at the dashboard.

## How to check

For each main flow, trigger a success, a failure and an abandonment, and confirm each appears in
the admin view and on the user's timeline. For each stuck state, find its admin action and run it.
Compare each KPI with its source of truth for one period.
