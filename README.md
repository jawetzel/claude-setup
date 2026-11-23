# Claude Code user config

Global instructions, rules and skills for Claude Code. They apply to every project on the machine.

## Where it lives

The repo is the Claude Code user config folder itself, `.claude` in your home directory:

| OS | Path |
| --- | --- |
| Windows | `C:\Users\<you>\.claude` (`%USERPROFILE%\.claude`) |
| macOS | `/Users/<you>/.claude` (`~/.claude`) |
| Linux | `/home/<you>/.claude` (`~/.claude`) |

Claude Code reads it only from there. A clone anywhere else does nothing.

## Setting up a new machine

Claude Code creates `.claude` on first run and keeps its own state in it, so clone into the
existing folder rather than replacing it:

```sh
cd ~/.claude
git init
git remote add origin <repo-url>
git fetch
git checkout -f master
```

`-f` overwrites any default `CLAUDE.md` or `settings.json` the install created. Everything else
in the folder is ignored, so the machine's own state is left alone.

Then:

- Sign in to Claude Code. Credentials are never in the repo.
- Start a session. Plugins listed in `settings.json` reinstall, and skills from claude.ai sync
  down into `skills/synced/`.

## What is tracked

`.gitignore` is an allowlist: it ignores everything, then opts in what is hand-written.

| Path | Holds |
| --- | --- |
| `CLAUDE.md` | Instructions loaded in every session |
| `settings.json` | Permissions, model, plugins and marketplaces |
| `rules/` | Rules loaded in every session |
| `skills/` | Skills invoked by name or by matching a request |
| `agents/`, `commands/`, `hooks/`, `output-styles/`, `keybindings.json`, `statusline*` | Picked up automatically if created |

Everything else stays local: credentials, `settings.local.json`, transcripts and memory under
`projects/`, prompt history, caches, installed plugins and the synced skills.

Memory can be tracked by uncommenting the three marked lines in `.gitignore`. It holds notes about
each project, including names and email addresses, so only do this with a private remote.

## What's in it

### `CLAUDE.md`

Standing instructions for every project: what Claude may edit and delete without asking, no git
actions without permission, never reading `.env` files, the writing style for anything it writes,
and how to decide whether a test is worth writing.

### Rules

Loaded into every session, so they apply while code is being written, without being asked for.

| Rule | Governs |
| --- | --- |
| `architecture` | Server code layout: ports and adapters arranged as one module per business capability, the dependency direction, naming, and where a new concept goes |
| `client-architecture` | Client code: feature slices, behaviour in hooks, no global store, one UI primitive library, cascade layers |
| `di-transactions` | Singleton adapters with a per-request container; transactions as a scope function with the `tx` passed explicitly |
| `error-strategy` | `Result` for expected failures and throws for faults, one `AppError` shape, logging once at the boundary, problem-details responses, request ids |
| `authorization` | Every lookup of a user-owned record scoped to its owner, with the owner taken from the session |
| `public-forms` | A honeypot on every signed-out create path |
| `secrets` | Credentials come only from the environment, read once in the wiring layer and declared in the example env file |
| `comments` | A comment explains why; no dates, ticket numbers, names or links to docs |
| `testing` | Tiers for deciding what earns a test, parsers shipping with writers, no skipped tests, an ephemeral database per worker |
| `ux` | Usability while building: plain labels, Nielsen's heuristics as rules, autofill and keyboard on every form field, the four states of every view, focus |
| `run-artifacts` | Screenshots and other tool output go in a git-ignored `/screenshots/` |

### Skills

Loaded when invoked by name or when a request matches the skill's description.

**Protocols**, which chain the single-purpose skills:

| Skill | Say | Does |
| --- | --- | --- |
| `write-it-up` | "write it up" | The checkpoint: changelog, docs, tests, lint warnings, a green gate and a commit message. Never runs git |
| `check-for-problems` | "check for problems" | Audits a feature through its code and as each person it touches, then reports findings by severity. Never fixes |
| `project-completion-checklist` | "project completion checklist" | Checks the project against the definition of done, topic by topic |
| `spec-protocol` | "spec a feature" | Interviews you about a feature in rounds and writes the agreed spec with acceptance criteria |

**Single-purpose:**

| Skill | Does |
| --- | --- |
| `git-summary` | Summarises the working diff and drafts a commit message. Read-only git |
| `changelog-protocol` | Appends a dated changelog entry with a required why |
| `documentation-protocol` | Brings the living docs in line with what the code does |
| `testing-protocol` | Decides what tests a change needs, where they go, and enforces the green gate |
| `smoke-test` | Seeds data and walks the smoke plan in a real browser, recording pass or fail |
| `ux-heuristics` | Usability evaluation: severity ratings, a 10-point score, dark patterns, WCAG. Third-party, MIT |

## Making changes

Edit the files here and commit. Every session on the machine picks up the change at its next
start.
