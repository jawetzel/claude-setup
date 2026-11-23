---
name: check-for-problems
description: Audit a named feature set end to end, as the code runs and as each person it touches lives with it, covering every failure it can reach, every place a user gets stuck, every need with no way to meet it, every contradiction between roles and paths, and every unclear next action, then report findings rated by severity. A process audit that finds and reports, never fixes. Use when the user says "check for problems" about a feature, flow, or screen set, or asks what is wrong with something before it ships.
---

# Check for problems

A **process audit**, the counterpart to `write-it-up`. That protocol records work the user is
satisfied with; this goes looking for the reasons they shouldn't be yet. It **finds and reports; it
never fixes.**

Triggered by the user naming a feature set: *"check checkout for problems"*.

## The six questions

The standing definition of "a problem":

1. **How could this go wrong?** Every failure the flow can reach, including the ones that only
   happen after money moves or a third party has been called.
2. **Where will the user get stuck?** Dead ends, refusals with no route out, states nothing can
   leave. For each, can an admin see that this user is stuck here, and is there an
   action that frees them? A stuck state invisible to the admin is a finding of its own.
3. **What doesn't look right?** Contradictions on one screen, two words for one concept, a control
   that lies about what it will do.
4. **Where is the next action not obvious?** After a success, after a failure, and on arrival.
5. **What would this person expect, and what happens instead?** Behaviour that runs exactly as
   coded and still breaks the person's model of it: an outcome they would not predict, a control
   that does less or more than its label, a date or count they would read differently.
6. **What do they need here that doesn't exist?** A job the person has at this point with no way
   to do it. Orphaned capability is code with no need; this is the reverse, a need with no code,
   and no walk of the code will surface it.

## The steps

| # | Step | Skill |
|---|---|---|
| 1 | **Scope it.** Name every surface the feature set spans and **every entry point and exit** before auditing any of them. An audit covering only the screens you happened to open reports a clean flow with a hole in it, and "there is exactly one door to this page" is a finding you reach only by counting the doors first. Then name **every actor**: each role that acts, receives a message, or is affected by someone else's action, including the admin and any scheduled job. For each, write their **arc**: start it, live with it while it runs, change it, end it, come back to it later. | none |
| 2 | **Walk it end to end, through modules and layers.** Follow each action from the control to where it lands, the middleware layer (where the project has one) → driving adapter → module's public use case → port → adapter, and back to what the screen shows. Name every hop from one module into another: each is a place where two owners' assumptions meet. **The severe findings are rarely visible at the screen**: a gate on the wrong predicate, a lock never released, a status the client never refreshes. | none |
| 3 | **Walk it as each actor.** Follow each arc in order and ask the six questions as that person, at each step. At every state the thing can rest in for days or weeks: can they see where it stands and what comes next, and can they find it again once the message or page that led them there is gone? For every change one actor makes: who else is affected, how do they learn of it, and where does a decision waiting on them show up? A capability reachable only from one message is lost with that message. | none |
| 4 | **Ask the six questions** of each step in the code walk, and of each state the flow can rest in, including refunded, expired, declined, half-finished, lapsed and imported. Then of **sequences**: each action followed by another from a different part of the feature (edit then renew, cancel then restart). Each path is usually tested alone and the pair is not. | none |
| 5 | **Compare actors and paths.** Where two roles can take the same action, does it behave the same, and is every difference deliberate? Can one role reverse another's decision, and should it? Where several paths reach one concept (granting a permission, asking for approval, starting the same thing from two screens), do they all apply one rule? One concept with two rules is a finding even when each path is correct on its own. | none |
| 6 | **Cross-examine the prose against the code.** Doc comments, the documentation tree and `CLAUDE.md` all assert how things behave. A false assertion is **both a finding and a defect**: a wrong comment is a bug, because it is trusted. A comment describing a recovery path the code cannot perform is the highest-yield thing this step finds. **User-facing copy is prose too**: read every screen line and message as each recipient, in each state they can receive it. A line true for one state shown to another is a false assertion, and a template reused for a different event says the wrong thing. | none |
| 7 | **Hunt orphaned capability.** A port method with no caller, a branch that cannot fire, a component state never set, an error message for a condition nothing produces, a graceful fallback behind a flag that is never false. Each is either dead code or, more often, **a job someone still has to write**. | none |
| 8 | **Module fit.** Hold each module the walk crossed against its line in the `CLAUDE.md` module map. Report the split signals: a map line that needs an "and" to stay true, a group of use cases touching none of the rest's entities or ports, one module talking to two vendors, a pair of modules calling each other constantly. | none |
| 9 | **Form pass.** Every form in scope, control by control, against the forms section of the UX rule: an `autocomplete` token naming the field, a `section-<name>` shared by each group (plus `shipping`/`billing` on addresses), tokens in order, exact account tokens, `off` justified, a real `<form>` with a submit button, a keyboard and Enter key matching the data, groups in a `<fieldset>`. **Read the rendered DOM, not the JSX**: a wrapper component that drops `autocomplete` or `name` on the way to the `<input>` fails every form using it, so check the primitive first. Two groups whose token lists match will fill each other: list every token in a form and look for repeats. | none |
| 10 | **Heuristic pass.** Rate every issue 0-4, run the Quick Diagnostic, and score each surface and the whole set out of 10. State the highest-severity issues and the fixes that reach 10/10. | `ux-heuristics` |
| 11 | **Report.** Severity-ordered. Each finding: what breaks, the evidence, the fix. Then an order sequenced by what unblocks what. Then **decisions needed**: each behaviour the audit reached that no recorded product decision covers, with the options, so it gets decided rather than patched. Module fit goes in its own section after those. | none |

## Rules

- **Find, don't fix.** Fixing mid-pass is how findings get dropped: attention goes to the one being
  repaired and the rest of the walk never happens. Fixes are separate work the user schedules.
- **Read-only over the code under audit.**
- **Severity is the user's cost.** Rate on frequency × impact × persistence. A clean abstraction
  that dead-ends a user outranks a messy one that works. Architectural taste is not a finding.
  Module fit is reported separately for that reason: its cost lands on whoever changes the code
  next, not on the user, so it never outranks a finding.
- **A missing capability is rated like a defect.** A need with no way to meet it costs the person
  as much as a broken control, and it persists until someone builds it.
- **Nothing durable lives only in the report.** It is working scaffolding; behaviour that gets fixed
  is recorded by `write-it-up`.
