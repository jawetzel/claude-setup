---
name: spec-protocol
description: Interview the user about a feature they describe, asking questions in rounds to pin down the problem it solves, how the user knows it worked, scope, roles, prerequisites, steps and end result, then running a usability and failure pass to surface edge cases, and write the agreed result, with a plain-language acceptance criteria checklist, into docs/spec as a feature folder with roles, a mermaid flow and step-by-step details. Use when the user says "spec a feature", "spec this", "help me define a feature", "add a feature to the spec", or describes something they want built and asks to scope it.
---

# Spec protocol

The user describes a feature; you interview them until it is defined, then write it down. The
user owns every decision. Your job is to find the questions they have not answered yet and offer a
sensible answer to each.

**This is a product manager's spec.** It says what the people using the product experience and
what must be true for them, and leaves how it is built to engineering. Ask the questions a PM
answers: who, why, what they see, what happens when it goes wrong. Where a question is really an
engineering choice, leave it out; where it changes what a user experiences, ask it in those terms.

Someone who has never seen the product should be able to read the finished feature folder, walk the
flow, name every actor in it, and say what state it leaves behind.

## The steps

| # | Step | Skill |
| --- | --- | --- |
| 1 | **Load context.** Read `CLAUDE.md`, `docs/spec/index.md` and `docs/spec/roles.md` where they exist. `CLAUDE.md` wins where it names a different location. Check what the product already does in this area, from the code or the docs, so status is honest and questions do not ask what is already settled. | none |
| 2 | **Play it back.** Restate the feature in three lines: who starts it, what they want, what is true when it is done. Ask the user to correct it. Every later question builds on this, so get it right first. | none |
| 3 | **Why.** Ask what problem this solves for the user, in their terms: what they cannot do today, or what costs them time or confidence. Then ask how the user knows they succeeded: the thing they see, receive or can now do. Both answers settle later scope questions, so get them before scope. | none |
| 4 | **Scope.** Ask what is in and what is out. Name the nearest neighbours the user might assume are included and ask about each. Hold each against the why: a neighbour that does not serve it is out. | none |
| 5 | **Roles.** Match each actor to a role in `roles.md`. Where none fits, propose a new role with what it can and cannot do. Ask whether System does anything: a notification, an expiry, a scheduled step. | none |
| 6 | **The happy path.** Prerequisites, entry points, then the steps one by one, then the end result: what the actor sees, what is saved, who else is told. | none |
| 7 | **Edge cases.** Run the passes below and turn each gap into a question with a proposed answer. | `ux-heuristics` |
| 8 | **Draft and confirm.** Show the feature `index.md`, the diagrams and the details in the reply. Write them only once the user accepts, or with the changes they ask for. | none |
| 9 | **Write.** Create or update the files, add any new role, update the root index, check every link. Generate the acceptance criteria, described below, from what was agreed as part of this step. | none |

### How to ask

- **Rounds of at most four questions**, grouped by step. Wait for the answers before the next
  round; an answer usually changes the next question.
- **Every question carries a proposed answer**, marked as your recommendation, and two or three
  alternatives where they exist. The user picks faster than they compose.
- **Ask about what changes the spec.** Skip a question when every answer leads to the same
  document.
- **Skip what is already decided**, in the user's description, an existing feature, `roles.md` or
  what the product already does. Say what you assumed instead.
- **Speak product, not engineering.** "What should they see if the payment provider is down?",
  never "should we retry with backoff?".
- **"Don't know yet" is an answer.** It becomes an open question in the feature, never a guess.
- **Stop interviewing when the remaining questions are minor.** List them as open questions in the
  draft rather than running another round.

### The edge-case passes

Walk the happy path once per pass. Each gap found becomes a question.

**Failure.** At each step: what if they enter something wrong, they are not allowed to do it,
what they are acting on has changed or gone, a service the product relies on is down, or they do
it twice? Every failure ends
somewhere the actor can go. A failure with nowhere to go is a dead end and the first thing to ask
about.

**States.** What does the actor see before there is anything to show, while they wait, when it
fails, and when it is done? What if they leave mid-flow and
come back, or two actors do it at once?

**Usability.** Run the step through `ux-heuristics`: do they know it is working, can they undo it
rather than confirm it, can the mistake be prevented, does an error tell them how to fix it, can
they pick rather than remember, is there one obvious next action? Ask only where the answer shapes
the flow; leave layout and visual design to whoever designs the screen.

**Lifecycle.** What happens to what this feature created when its owner's role changes, their
account closes, it expires, or something it belongs to is deleted?

**Stuck.** For each place the flow can stop, can support see that the user is stuck there, and can
they get them moving again?

### The acceptance criteria

A checklist someone can tick by using the product, with no access to the code. It is how the PM
signs the feature off.

- **One observable outcome per line**, written as a plain statement of what is true: "A follower
  gets one notification when a post goes live." Something a person could check by doing it.
- **Built from what was agreed.** The success signal from the why, each end result, each row of
  each failure table, each rule, and each scope "out" worth guarding: "Unpublishing is not
  offered."
- **Grouped by scenario**, with a short group for things that hold across all of them.
- **Nothing new.** A criterion that would state something the interview never settled goes to
  open questions instead.

## The layout

```
docs/spec/
  index.md               every role and every feature, one line each
  roles.md               every actor: each kind of user, and System
  <feature>/
    index.md             why, roles, scope, prerequisites, entry points, end result,
                         acceptance criteria, links
    flow.md              the mermaid diagram, one per scenario
    details.md           the steps, scenario by scenario
```

- **A feature is one goal a role sets out to reach and can finish.** "Sign in", "publish a post",
  "refund an order". A screen is not a feature, and neither is a technical component.
- **Name the folder for the goal**, kebab-case: `sign-in/`, `publish-a-post/`.
- **Split `details.md` once it passes about 300 lines** into `details/<scenario>.md`, each linked
  from the feature `index.md`. Other supporting files sit beside them, linked the same way.

## The files

### `index.md` (root)

```markdown
# Spec

[Roles](roles.md): who uses the product and what each can do.

| Feature | Started by | Status | Summary |
| --- | --- | --- | --- |
| [Sign in](sign-in/index.md) | Visitor | Built | A visitor proves who they are and lands on their dashboard |
```

### `roles.md`

One section per role, `System` included. System is the actor for scheduled jobs, webhooks, queues
and anything else that runs with nobody at the controls.

```markdown
## Member

**Who:** someone who has signed up and verified their email.
**How they become one:** completes sign-up, then follows the verification link.
**Can:** everything a Visitor can, plus create and edit their own posts.
**Cannot:** see or change another member's drafts.
**Starts:** [Publish a post](publish-a-post/index.md), [Close account](close-account/index.md)
```

Roles are defined by what they may do, not by a job title.

### `<feature>/index.md`

```markdown
# Publish a post

A member makes a draft visible to everyone.

**Status:** Planned | Partial | Built. One line on the gap where it is not Built.

## Why

**Solves:** a member's draft is only visible to them, and sharing it means copying it elsewhere.
**They know it worked when:** they see the live post at its own address and can open it signed
out.

## Roles

| Role | Part |
| --- | --- |
| Member | Starts it |
| System | Sends the follower notification |

## Scope

**In:** publishing now, scheduling for later.
**Out:** unpublishing (its own feature), co-authored posts.

## Prerequisites

- Signed in as a Member.
- A saved draft with a title.

## Entry points

- The draft editor's publish control.
- The drafts list, per row.

## End result

- The post is public at its address and listed on the member's profile.
- Followers are notified once.

## Acceptance criteria

**Publish now**

- [ ] A member can publish a saved draft from the editor and from the drafts list.
- [ ] After publishing, the member sees the live post and its address.
- [ ] The live post opens for someone who is signed out.
- [ ] A draft with no body cannot be published, and the member is told the body is missing.
- [ ] The draft no longer appears in the drafts list once published.
- [ ] Each follower gets exactly one notification.

**Always**

- [ ] Publishing an already-live post changes nothing.
- [ ] Unpublishing is not offered.

## Scenarios

- [Publish now](details.md#publish-now)
- [Schedule for later](details.md#schedule-for-later)

[Flow](flow.md)

## Open questions

- What happens to a scheduled post when the member's account closes?
```

### `<feature>/flow.md`

One mermaid diagram per scenario, under a heading matching the scenario in `details.md`.
Participants use role names exactly as `roles.md` spells them, plus `Product`.

- **`sequenceDiagram`** when more than one actor takes part.
- **`flowchart`** when one actor moves through branches and states.

Draw the failure branches the edge-case passes agreed on, not only the happy path.

### `details.md`

One section per scenario, each in this shape:

```markdown
## Publish now

**Started by:** Member
**Prerequisites:** a saved draft with a title; signed in.
**Gets there by:** opens the draft from the drafts list, then chooses Publish.

**Steps**

1. **Member** chooses Publish.
2. **Product** checks the draft has a title and a body.
   *Now:* nothing has changed; the publish control shows it is working.
3. **Product** makes the post public and records the publish time.
   *Now:* the post is public; the draft no longer appears in the drafts list.
4. **System** notifies the member's followers.

**End result**

- The member sees the live post and its address.
- The post appears on their profile, newest first.
- Each follower receives one notification.

**When it goes wrong**

| At step | What happens | What the actor sees | Where they can go |
| --- | --- | --- | --- |
| 2 | Body is empty | The body field is named as missing | Stays in the editor, draft intact |
| 4 | Notification fails | Nothing; the post is already live | Followers are notified later; the member is not told |

**Rules**

- A post is published at most once. Publishing a live post does nothing.
```

- **Every step names its actor**, bold: a role from `roles.md`, `Product` or `System`.
- **`Now:` lines are the intermediate states**: what is saved and what the actor sees between
  steps. Write one wherever the flow could be interrupted.

## The rules

1. **The user decides; you propose.** Nothing enters the spec that the user did not state or
   accept. A recommendation they did not answer is an open question.
2. **The why is the user's.** "Solves" names the user's problem, not the business's goal or the
   feature's mechanism. "They know it worked when" is something the user can see or do, and every
   scenario's end result shows it. A signal only an operator can see belongs in the end result,
   not here.
3. **Every actor named anywhere is defined in `roles.md`.** A new actor adds its role in the same
   change.
4. **What, never how.** Describe what the actor does and sees and what becomes true. No file
   paths, endpoints, tables, code or technical design. Where the user says "engineering decides",
   leave it out of the spec.
5. **Status tracks the build.** A new feature is `Planned`, or `Partial` with the gap where some of
   it exists. It moves to `Built` only when the code does all of it.
6. **Update in place.** Extending a feature changes the scenario where the behaviour lives. Never
   append a "changes" section, and never regenerate a feature from scratch.
7. **Indexes stay link-clean.** The root index lists every feature and `roles.md`; each feature
   index links every scenario and supporting file.
8. **Style.** Terse, one point stated once. No em-dashes. No stanzas. State what a thing is rather
   than stacking what it is not.

## Done means

- The user accepted the draft, and the written files match it.
- The feature folder has `index.md` with status, why (the problem solved and the user's success
  signal), roles, scope, acceptance criteria, prerequisites, entry points and end
  result, plus `flow.md` and `details.md` covering every scenario agreed.
- Each scenario names its starter, prerequisites, how they get there, actor-labelled steps,
  intermediate states, end result and failure paths, each failure ending somewhere.
- Every actor is in `roles.md`, and each role lists the features it starts.
- The root index lists the feature, with no dead links anywhere in `docs/spec/`.
- Every unresolved question is in the feature's open questions, and the reply lists them.
