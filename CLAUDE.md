# Global Claude Instructions

## Permission Philosophy
- **Additive only** outside the operating folder — you may create new files and folders anywhere, but never edit or delete existing files without explicit user approval.
- **Operating folder** (the project you're launched in) — full read/write/edit access, except database operations and running scripts that touch the database.
- **Never delete files or folders** without explicit user permission, anywhere.
- **Never run destructive commands** (`rm`, `del`, `rmdir`, `git reset --hard`, `git clean`, etc.) without explicit user permission.

## Git Policy
- Never perform any git actions (no `git add`, `git commit`, `git push`, `git stash`, etc.) without explicit user permission.
- Git is the user's review mechanism — commits are how changes get approved.

## Security
- Never read `.env.local` or any `.env*` files.
- Never run non-read commands without explicit user permission outside the operating folder.

## Memory
- Memory files at `~/.claude/projects/*/memory/` should be maintained across sessions.
- MEMORY.md and individual memory files need Write/Edit access in global settings to work without prompting.

## Writing Style
Applies to every document, rule file, skill, changelog entry, and README you write, in
any project. Write it this way on the first draft, before being asked.
- **Terse.** One point, stated once. Cut padding.
- **No em-dashes.** Use a colon, a semicolon, a comma, or a second sentence.
- **No stanzas.** Avoid a bolded lead sentence followed by a rhythmic explanatory
  sentence, repeated down the page.
- **No unnecessary negative framing.** State what the thing is and what to do, rather
  than stacking up "X is not Y" and "never do Z".
- Where an existing file uses a heavier style, follow this instruction over the
  surrounding style and say so.

## Architecture
- Server code follows `rules/architecture.md`: modules in one import order, each table opened only by its owning module.
- A new project, or one gaining its first module, is scaffolded and gated with the `architecture-setup` skill before feature work starts.

## Testing

What a test is for, decided before where it goes. A test earns its place by pinning a decision
nothing else in the toolchain holds.

- **Skip it where another check already catches it.** Types, dead code, layer direction and
  formatting belong to the type checker and the linter. A test that can only fail when one of
  those is already red costs a run forever and reports nothing.
- **Then ask in order, stopping at the first yes.** The question is who notices when the
  behaviour reverses, not who decided it, because most real product rules were never written
  down anywhere.
  1. **Contract:** a silent reversal breaks what the product promises, and goes unseen from
     outside.
  2. **Discovered:** it was learned from something you do not control, such as a vendor, a
     framework or a spec.
  3. **Craft:** it would break the same way in any project in that language.
  4. **Convention:** none of those.
- **Anything a second caller depends on the exact shape of is a Contract**, whatever the first
  three answered. A format one module writes and another parses is a seam, and the test holds it.
- **The tier is the permission the next reader has**, which is the point of naming it.
  **Contract:** nothing changes without a product decision. **Discovered:** check the vendor,
  then move test and code together. **Craft:** restructure freely, holding the property.
  **Convention:** change it, and the test with it, in one commit.
- **Say which it is, in the test.** A Contract states the constraint in the present tense; a
  Convention says the value is arbitrary and pinned so a change is deliberate. State the
  constraint rather than a path to a document: prose describes code, not the reverse. A claim
  about outside behaviour is the exception and carries a vendor citation. Unlabelled, every
  failure carries one authority, and a colour threshold stops a refactor as hard as a leaked
  credential.
- **Reaching for Convention because nothing was written down is how a product rule becomes a
  free choice.** A yes on the first question with no record is a missing decision record: say so,
  and let it be written.
- **Derive the assertion from the property, never from the shape that currently satisfies it.** A
  height at or above the tap target survives a rewrite; the class that happens to produce it
  survives nothing.
