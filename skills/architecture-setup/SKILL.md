---
name: architecture-setup
description: Set up a project's architecture in any language and the gates that hold it, scaffolding the hexagonal modular monolith (modules with domain, application, ports and infrastructure, a kernel, composition, driving adapters, the client tree) and writing the import-graph rules (dependency-cruiser, import-linter, ArchUnit, depguard and the like) and lint rules that enforce it, covering file location, layer direction, module boundaries and order, data ownership, the client/server split, vendor packages, environment reads, port size, client state, test rings and dead code. Use when starting a new project, when asked to "set up the architecture", "set up the hexagon", "what lint rules should this have", "set up dependency cruiser", "enforce the module boundaries" or "enforce collection ownership", or when a layered project gains its first module.
---

# Architecture setup

Builds the shape the global `architecture.md`, `client-architecture.md`, `di-transactions.md` and
`testing.md` rules describe, then turns it into checks that fail the build. Rules are stated over
two things every language has, **the import graph** and **the syntax tree**; pick the tool that
sees each, and the logic holds.

`CLAUDE.md` wins wherever it disagrees with this skill.

## 1. Read before writing

- The project's `CLAUDE.md`: layer root, module map, gate commands.
- Existing graph and lint configs, and the build script. Extend a working rule; never replace one.
- For an existing project: what it is today. Moving a layered project into modules is its own
  change, one capability at a time, agreed with the user.

## 2. Scaffold the hexagon

Under the layer root (repo root or `src/`, declared in `CLAUDE.md`):

```
modules/<capability>/
  domain/  application/  ports/  infrastructure/
  module.ts      factory: createXModule(kernel, config, deps); optional createXRecords(kernel)
  index.ts       the public surface: use-case types, DTOs, error codes, the factory's return type
  tests/<ring>/  domain, application (fakes), infrastructure (real dependency)
kernel/          Result, AppError, clock, ids, TransactionManager; its pure half at the top level
  infrastructure/  shared clients: database, vendor SDKs, email transport, observability
composition/     config (the one environment reader), the container, scheduled jobs
<driving>/       routes, actions, CLI, cron entry points: parse, call a use case, return
<client>/        features/<module>/ slices, components/ui primitives
shared/          pure helpers both sides import
```

- **Build one reference module first**, end to end: entity, use case with its schema, a port with
  its fake beside it, an adapter, the factory, `index`, a test in each ring, and the module map
  entry in `CLAUDE.md`. Every later module copies it.
- **The kernel starts small**: the result type, the base error, clock, ids, the transaction port and
  its adapter, the database client. It grows by rule-of-three.
- **Composition** reads config once, builds the kernel, builds every records object, then each
  module in `MODULE_ORDER`, and exposes a per-request container.
- **Commit the example environment file** with every variable composition reads.

## 3. Decide the facts the rules read

Each is a named constant at the top of its config with a one-line why, so a change to the
architecture is an edit to a list.

| Fact | What it is |
|---|---|
| `LAYOUT` | The folders a source file may sit in, as an allowlist, plus named boot files the framework loads by name. |
| `ENTRY_POINTS` | What runs in anger: framework route files, boot files, scripts. Tests are absent on purpose, so code only a test reaches shows as dead. |
| `CLIENT_TREE` | Folders that ship to the browser or device. |
| `SERVER_PACKAGES` | Drivers and vendor SDKs, by exact package name, so a vendor's browser half is not caught by its server half's pattern. |
| `PURE_PACKAGES` | What pure code may import: date math, the schema library. A narrower list for `shared` where it ships to the client. |
| `PURE_CORE` | `domain`, `application`, `ports`, the kernel's pure half, `shared`. |
| `MODULE_ORDER` | Every module, lowest first. |
| `DATA_OWNERS` | Each module's tables or collections, plus `kernel` for shared plumbing. Every module appears, even owning none. |
| `NAMED_EXCEPTIONS` | Files exempt from ownership, each listed by path with its reason. No folders, no patterns. |

## 4. Choose the tools

| Language | Import graph | Syntax rules |
|---|---|---|
| TypeScript / JavaScript | dependency-cruiser | ESLint, custom rules in a local plugin file |
| Python | import-linter (layers, forbidden, independence contracts) | Ruff; a flake8 plugin or Semgrep for custom rules |
| Java / Kotlin | ArchUnit, run as a test | ArchUnit, or Error Prone |
| C# | NetArchTest; project references for hard walls | Roslyn analyzers |
| Go | depguard (golangci-lint); `internal/` for hard walls | a `go/analysis` pass |
| Rust | crates and `pub(crate)` | Clippy, or a dylint lint |
| Anything else | Semgrep import patterns | Semgrep |

Where the language enforces visibility (Go `internal/`, Rust crates, .NET assemblies), use it for
module walls and keep the checker for what visibility cannot say: module order, the client
boundary, vendor packages. Verify config syntax against the installed version, never from memory.

## 5. Graph rules

"Same module" needs the tool to match the module captured in `from` against `to`
(dependency-cruiser's `$1` group matching; elsewhere, generate one rule per module from
`MODULE_ORDER`). State a ban as "everything under the source root except", so a folder added later
is covered.

**Location**
- A file outside `LAYOUT` is an error. Graph tools report edges, so cover all three cases: it
  imports, it is imported, it is an orphan.

**Shared and kernel**
- `shared` imports only itself and `PURE_PACKAGES`.
- `kernel` imports only itself and `shared`. Its pure half skips `kernel/infrastructure` and any
  package outside `PURE_PACKAGES`.

**Inside a module**
- `domain` reaches its own `domain`, the kernel's pure half and `shared`.
- `application` and `ports` reach their own `domain`/`application`/`ports`, another module's
  `index`, the kernel's pure half and `shared`.
- `domain`, `application` and `ports` import only `PURE_PACKAGES`.
- `infrastructure` never reaches a factory, composition, driving adapters or the client tree.

**Between modules**
- A module reaches another only through its `index`.
- One rule per module from `MODULE_ORDER`: it imports none above it, type-only imports included.
- `index` never reaches its own `infrastructure`, its factory, or kernel infrastructure.
- Code outside the modules reaches one only through `index`; composition may also reach the
  factory, and nothing else does.

**Wiring and vendors**
- Only composition, a factory and infrastructure folders import infrastructure. A boundary logger
  the driving adapters need is the one named exception.
- `SERVER_PACKAGES` are imported only from infrastructure folders; type-only imports may be exempt
  where they erase at compile time.

**Client boundary**
- `CLIENT_TREE` imports no runtime code from `modules`, `kernel` or `composition`. Type-only DTO
  imports are exempt explicitly: make type edges visible, then exclude them by type.
- `CLIENT_TREE` imports no infrastructure at all, type-only included; no `SERVER_PACKAGES`; no
  runtime built-ins (file system, crypto, process).
- A narrower runtime (edge middleware, a worker) gets its own ban on drivers.
- Where the tool cannot see a directive such as `"use server"`, the exemption is by filename and a
  comment says the name is load-bearing.

**Test rings**
- `tests/application/` and fakes import no adapter, factory, composition, kernel infrastructure or
  I/O package; the test runner is allowed. A test needing one is an adapter test and moves to
  `tests/infrastructure/`.
- Module tests may build their own adapters; they still reach other modules only through `index`.

**Hygiene and dead code**
- Circular imports: warn.
- Orphans and code unreachable from `ENTRY_POINTS`: warn. Fakes, type declarations, stylesheets
  and tests are not dead.

## 6. Syntax rules

What the graph cannot see, because it is not an import. Severity tracks blast radius: error where a
violation corrupts an invariant, warn where it is debt in leaf UI.

**Hexagon**
- **Environment reads** are errors in `PURE_CORE`. Composition reads config and injects values.
- **Data ownership.** A custom rule matching the call that opens a table (`db.collection("x")`,
  `session.query(X)`, `from("x")`) and checking `DATA_OWNERS`:
  - inside a module, opening anything but its own tables is an error, unlisted tables included, so
    a new table has to be claimed;
  - outside the modules, opening an owned table is an error, except kernel files for kernel
    tables and files in `NAMED_EXCEPTIONS`;
  - a name the rule cannot resolve to a literal or an in-scope constant is an error. A rule that
    skips what it cannot read is bypassed by a variable;
  - where an ORM maps one class per table, a graph rule banning another module's model classes
    does the same job.
- **Port size.** An interface with more than ~15 methods is an error: ports are named by role, and
  a port that grows by table forces every fake and consumer to carry all of it. Count methods, not
  data fields.

**Client**
- **State sprawl.** A component with more than ~15 local state cells and no reducer or state
  machine is an error. Count per enclosing function, so nested components are judged alone.

**Types and hygiene**
- Escape hatches (`any`, `unsafe`, `# type: ignore`): error in server code, warn in the client, off
  in tests and fakes.
- Unused names: warn, with a `_` prefix as the deliberate "unused on purpose" signal.
- Size and complexity (file length, function length, complexity, nesting) warn only, and are off
  in tests. They prompt a seam review; decomposition follows seams, not line counts.
- The formatter's "disable stylistic rules" config goes last, so the linter finds defects and the
  formatter owns layout.

**Scoping traps**
- A rule override scoped to files a plugin was never registered for can crash the linter at
  startup; scope framework-plugin overrides to the files that plugin covers.
- Files that are not the app (end-to-end specs, generated output, raster-rendered image routes) get
  ignored or scoped out with a comment saying why, rather than having rules switched off globally.

## 7. Prove and wire

1. **Probe every rule.** Plant one violation per rule, run, see it named, remove it.
2. **Check the vacuous-pass traps.** A package excluded from the graph makes every rule about it
   pass; keep packages as unfollowed leaves. Path patterns accept both separators where the tool
   reports OS paths. Anchor patterns so they cannot backtrack catastrophically.
3. **Existing code:** a rule that fires on the current tree starts at warn with its count, ratchets
   down change by change, and becomes an error at zero. Never relax a rule to reach green.
4. **Wire the gates into the build**: graph check, lint, typecheck, unit tests, so a broken boundary
   fails the deploy. A lint config the build never runs enforces nothing.
5. **Write the facts into `CLAUDE.md`**: layer root, the module map in `MODULE_ORDER` order, the
   gate commands, and where `DATA_OWNERS` and `NAMED_EXCEPTIONS` live.

## Done means

The reference module exists in every ring; every applicable rule above exists, was seen to fire and
runs on every build; the module map, `MODULE_ORDER` and `DATA_OWNERS` list the same modules; the
tree is at zero errors.
