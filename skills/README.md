# Skills

Reusable procedure chunks. The single-purpose ones are standalone; the two **protocols** chain them
into a fixed sequence. Pick what a project needs and leave the rest.

**Protocols**, invoked by a trigger phrase, each chaining the skills beneath it.

| Skill | Use |
|---|---|
| `write-it-up` | The checkpoint: changelog, docs, tests, green gate, commit message. Never runs git. |
| `check-for-problems` | The process audit: walk a feature end to end, report severity-ordered findings. Never fixes. |
| `project-completion-checklist` | The definition of done, one topic per file: report each item met, unmet or not applicable, with evidence. Names `docs/scope/` and `docs/admin/` and leans on the audit skills. |
| `spec-protocol` | The feature interview: question the user in rounds, run the edge-case passes with `ux-heuristics`, write the agreed feature into `docs/spec/`. |

**Single-purpose**, each usable on its own.

| Skill | Use |
|---|---|
| `git-summary` | Summarize the working diff; write a commit subject and body. Read-only git. |
| `changelog-protocol` | Append a dated changelog entry with a mandatory *why*; keep the index current. |
| `documentation-protocol` | Sync living docs with shipped behavior; hunt down repeated stale claims. |
| `testing-protocol` | Decide unit against E2E, where tests go, and enforce the green gate. |
| `smoke-test` | Seed, walk the smoke plan in a real browser, record pass or fail with evidence. |
| `ux-heuristics` | Usability bar for any view or flow: Krug, Nielsen's 10, severity ratings, dark patterns, WCAG. Third-party (MIT, wondelai). |
| `architecture-setup` | Scaffold the hexagonal modular monolith in any language and write the import-graph and lint gates that hold it: location, layers, module order, data ownership, client boundary, port size, test rings, dead code. |

**`ux-heuristics` is split across both tiers.** Its *principles* are distilled into
`../rules/ux.md`, which is `@import`ed and always in force while a view is written. The *skill*
holds the evaluation method: severity ratings, 10/10 scoring, the audit template, and the deep
references. **Rules govern building; the skill governs judging.**

That is the general shape whenever a skill contains both. Always-true design rules left behind an
audit-shaped description only fire when someone asks "is this usable?".

## The division of labour

- **Skills are procedure.** What to do, in what order, what "done" means. Loaded on demand.
- **`CLAUDE.md` is facts and orchestration.** Commands, file names, accounts, business rules and
  conventions, always loaded because they're true on every file you touch. It names each protocol's
  trigger phrase; the steps live in the skill.

Keep always-true facts out of a skill. A skill loads only when its description matches, so anything
hidden behind that match is silently absent the rest of the time.

## They're portable, and they're independent

A single-purpose skill names no project's files, commands or accounts. Each opens with a discovery
step reading `package.json`, `CLAUDE.md` and any `tests/CLAUDE.md`, and states that **`CLAUDE.md`
wins** where the two disagree. It never calls another, so copying one folder into another repo
gives you something that works alone.

A **protocol** skill is the other way round: it prescribes the layout a project adopting it builds,
names its paths outright, and defers to nothing. The two are the deliberate exception to the
no-calling rule, since sequencing the others is the whole job.

## Adding a skill

A folder with `SKILL.md` and YAML frontmatter (`name`, `description`). Supporting files sit beside
it and load when the body links them.

The **description** is the only part loaded up front and is what Claude matches against, so write
it with the phrases a user would actually say.

New skills are picked up at session start; restart Claude Code after adding one.
