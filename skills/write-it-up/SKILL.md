---
name: write-it-up
description: Run the project's checkpoint protocol, which surveys the diff, decides notifications, appends the changelog, syncs the docs, covers the change with tests, clears the lint warnings the change raised, gates on green, and prepares a commit message for the user to review. Use when the user says "write it up", asks to record or wrap up the session's work, or wants a checkpoint before committing.
---

# Write it up

The **checkpoint protocol**, recording work the user is satisfied with. Its counterpart is
`check-for-problems`. This skill is the orchestration; most steps delegate. Run them in order.

## The steps

| # | Step | Skill |
|---|---|---|
| 1 | **Survey the changes.** Read the diff, untracked files, and the session. Identify every behavioural change. | `git-summary` |
| 2 | **Module fit.** For each module the diff touched, read its line in the `CLAUDE.md` module map and check the change sits inside what it owns. A change that only fits if the line grows an "and" is a candidate split: put the evidence in the report and leave the decision to the user. A module added, split or merged without the map updated is a gap to close here. | none |
| 3 | **Notifications.** For each behavioural change, decide whether it should start or stop firing a per-user notification. Wire it now, dispatching **after** the unit of work commits, or say it is deferred. Skip where the app sends none. | none |
| 4 | **Changelog.** Append to `changelog/{YYYY}/{MM}/{DD}.md` and update `changelog/index.md`. | `changelog-protocol` |
| 5 | **Documentation.** Sync `/docs/application` and `/docs/user`; keep both `index.md` files link-clean. | `documentation-protocol` |
| 6 | **Handover docs.** Where the project keeps `docs/admin/` or `docs/scope/`: a new vendor or service gets its entry in `docs/admin/` (where it lives, access, ownership, wiring, billing, keys); a new user flow is marked key or not in `docs/scope/`, and a key flow gets its telemetry events and a place in the admin's view of who is stuck. Written now, while the person who wired it is here; written at handover, it is reconstructed from memory. | none |
| 7 | **Tests.** Cover the logical changes per the layer table in `.claude/rules/testing.md`. | `testing-protocol` |
| 8 | **Lint warnings.** Run lint and read the **warnings**, not only the errors. Every warning in code this checkpoint touched is either **fixed** or **explained**. | none |
| 9 | **Gate.** Suite green, type check clean, no warning left unaddressed in touched code. **If anything fails, stop and report, producing no commit message.** | none |
| 10 | **Commit message.** Subject and body for the user to review. Output text only. | `git-summary` |
| 11 | **Report.** Changelog entry, docs touched, handover docs, module fit, test results, warnings fixed or explained, notifications wired or deferred, the commit message, anything needing attention. | none |

## Rules

- **Additive only.** This protocol adds a changelog entry, syncs docs, and writes tests. **It never
  touches `TODO.md`** or any other steering file. Where a checkpoint closes something tracked
  there, say so in the report and leave the file alone.
- **No git actions, ever.** Commit text goes to chat; the user runs `git add` and `git commit`.
- **A failing test blocks the checkpoint.** Never skip, delete or weaken one to reach green.
- **Warnings are evaluated, and that is why this step exists.** They do not fail a build, so
  nothing else will make anyone look at them, and a checkpoint is the moment the person who wrote
  the code is still there to judge. Two kinds:
  - **Dead code and typing warnings** (an unused variable, an `any`) are defects. **Fix them.**
  - **Size and complexity warnings** are a **prompt for a seam review, not an instruction to
    split.** Decompose where there is a real seam; where the length is inherent, say so in the
    report and leave it. Splitting a file to quiet a counter produces pass-through wrappers.

  **Never silence a warning with an inline disable comment.** A suppressed warning destroys the
  information exactly as a deleted test does.
- **Scope the warning pass to what this checkpoint touched.** Pre-existing warnings elsewhere are
  the project's backlog; mention the count where it is growing.
- **Docs are implementation-agnostic**: no file paths, class names or code in `/docs`.
- **Architecture decisions live in `CLAUDE.md` and `.claude/rules/`**, outside this protocol.
