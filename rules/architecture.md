# Architecture (server-side)

Hexagonal / Ports & Adapters (Clean, Onion), arranged as a modular monolith: one module per
business capability, each module a small hexagon. **Server-side code only.** Client architecture
is a separate concern; see `client-architecture.md`.

Working on a capability means working in one folder. Layers organise a module's inside; modules
organise the application.

## Modules

```
modules/<capability>/
  domain/            entities, value objects, rules, the module's error codes
  application/       use cases and their schemas
  ports/             interfaces this module consumes, each fake beside its port
  infrastructure/    adapters implementing those ports
  module.ts          createXModule(kernel, config, deps): builds adapters, returns the public API
  index.ts           the only file another module or a driving adapter imports
  tests/<ring>/
kernel/              what every module needs and none owns
  infrastructure/    shared clients: the database client, a vendor SDK client
composition/         the root: reads config, builds the kernel, calls every createXModule
app/                 driving adapters (framework routing)
```

### Inside a module

| Folder | Holds | May depend on |
| --- | --- | --- |
| `domain/` | Entities, value objects, pure business rules, domain errors and codes. **Zero I/O.** | its own `domain/`, the kernel's pure half |
| `application/` | Use cases and their schemas | its own `domain/` and `ports/`, another module's `index.ts`, the kernel's pure half |
| `ports/` | The interfaces this module consumes | its own `domain/` and `application/` DTOs, the kernel's pure half |
| `infrastructure/` | Adapters implementing this module's ports | its own `ports/`, `application/` and `domain/`, the kernel |
| `module.ts` | The factory. Builds adapters from kernel clients and plain config values | its own module, the kernel, another module's `index.ts` |
| `index.ts` | The public surface: use-case types, DTOs, error codes, the factory's return type | its own `application/` and `domain/`. **Never `infrastructure/` or `module.ts`** |

The factory lives in `module.ts` rather than `index.ts` so the public surface can never carry an
adapter, and only `composition/` imports it.

### Outside the modules

| Folder | Holds | May depend on |
| --- | --- | --- |
| `kernel/` | `Result`, `AppError`, clock, ids, `TransactionManager`, `EmailSender` | its own pure half; `kernel/infrastructure/` depends inward on it. **Never a module** |
| `composition/` | `config.ts`, the one file reading the environment, and the container | everything. **Only** importer of `module.ts` |
| `app/` | Framework routing and other driving adapters | a module's `index.ts`, `composition` |

### Between modules

- **Another module is reached through its `index.ts`**, by calling its public use cases. Where a
  seam should stay loose, the consumer declares a port in its own `ports/` and composition
  satisfies it with a thin adapter over the other module's API.
- **No cycles between modules.** Two modules that need each other are one module, or share a third
  concept neither owns.
- **Each entity has one owning module.** Others hold its id and ask the owner's API for anything
  more.
- **A use case writing through two modules is a boundary smell.** Where it is right, the public use
  case it calls takes the `tx`, per `di-transactions.md`.
- **Each module owns its error codes**, with their category, status and title tables. The HTTP
  boundary composes the modules' tables into one registry.
- **A module never reads the environment**, infrastructure included. `module.ts` receives plain
  values that `composition/config.ts` resolved.
- **The kernel grows by rule-of-three.** Something two modules share belongs to one of them and is
  exported from its `index.ts`.

### Module order

The project lists its modules lowest first, and a module imports only modules below it. Type-only
imports count: a borrowed type couples as surely as a call. A lower module needing a higher one
declares a port in its own `ports/`; the higher module implements it and composition hands it in.
The list lives in the dependency-graph config and the module map follows its order.

Composition builds in the same order. Where a lower module needs records a higher module owns,
that owner exports a `createXRecords(kernel)` from `module.ts`: its adapters over its own storage,
taking no module. Composition builds every records object first, then the modules, so nothing in
the container is looked up late.

### Data ownership

Each table or collection has exactly one owning module, and only that module's adapters open it:
reads and writes alike, with no co-writer or reader exceptions. The owner runs **every** query on
its records, including queries on fields whose meaning another module decides. That other module
decides what to write and calls the owner's records API to write it.

- **Where the meaning lives elsewhere,** the owner exposes a records port shaped for that caller
  (`InvoiceRecords`, `connectRecord`), and the caller's rules stay in the caller.
- **The ownership map is code**, beside the lint rule that reads it, so the record and the check
  cannot drift. A new module joins it in the change creating it, even owning nothing.
- **Shared plumbing the kernel owns** (a delivery log, job locks) is listed under `kernel`.
- **A permanent exception is a named list of files**, each with the reason it exists, such as
  test-support routes that plant fixtures across every module. Exempting a folder or pattern lets
  the next file in for free.
- **Moving data to change ownership is a migration, never a refactor.** Code moves to its owner
  first; the data moves only when the user asks for it as its own change.

## Deciding where a concept goes

**The module map** in the project's `CLAUDE.md` lists every module with one line for what it owns
and one for what it leaves to others. Read it before placing anything. Where the project has
none, the change creating its first module writes one. The map records the modules only, never how
they were decided.

At planning, before the first file of a new entity, port or vendor adapter, ask in order:

1. **Does an existing module's "Owns" line cover it without growing an "and"?** It goes there. Stop.
2. **Does it have its own lifecycle**, states it moves through that nothing else cares about?
3. **Does it bring its own external system?** A new vendor almost always means a new module.
4. **Is it the only writer of its data?** A capability that only writes fields on another
   module's records owns no data, and stays in or beside that owner unless the other answers
   carry it.
5. **Deletion test:** could the product drop it, leaving everything else working after wiring
   changes only?
6. **Does it change for different reasons**, or on a different cadence, than its neighbour?

**Two or more yeses from 2 to 6:** propose a new module, with the evidence. Creating one is the
user's decision. **Fewer:** it goes into the nearest module, in a subfolder of each layer it
touches. **When unsure, choose the existing module:** a well-foldered subfolder splits out cheaply,
while two modules that call each other constantly merge expensively.

**Split signals** for an existing module: its map line needs an "and"; a group of its use cases
touches none of the rest's entities or ports; it talks to two vendors; a sibling calls its public
API constantly.

Adding, splitting or merging a module updates the map in the same change.

## Dependency rule and enforcement

**Layer root:** `modules/`, `kernel/`, `composition/` and the driving folder sit at the repo root
or under `src/`, and the project's `CLAUDE.md` declares which. Rules match on the layer folder
inside a module, so foldering within a layer is free.

**Dependency direction:** driving adapter to a module's public API; inside the module,
`application` to `domain`, with `infrastructure` depending inward onto `ports`. Where the project
ships `.dependency-cruiser.cjs` this is machine-enforced. **Never weaken a rule to reach green:** one
relaxed the first time it fires never constrains anything again.

**Two gates split the work.** The dependency-graph checker owns everything an import edge shows:
file location, layer direction, the public surface, module order, the client boundary, vendor
packages, dead code. The linter owns what the syntax shows and the graph cannot: environment
reads, data ownership (which table name a call opens), port size, client state, and size. The
`architecture-setup` skill scaffolds this shape and lists the full rule set, in any language.

- **Every rule is probed once.** Plant a violation, watch it fire, remove it. A rule that cannot
  fire passes vacuously forever.
- **A new rule over existing code** starts as a warning with a count, ratchets down, and becomes an
  error at zero. It never sits at warn indefinitely.

**Framework APIs: verify against the installed source rather than recall.** Confirm the signature
in `node_modules/` first. Majors ship breaking changes faster than training data tracks them, and
the failure is silent code that looks right.

**Driving adapters** are the middleware layer, route and page handlers, form and RPC actions,
command-line entry points and scheduled jobs. Keep them thin: parse input, call a module's public
use case, render or return.
"Publish N drafts every 6 days" is a use case, not a cron body.

**The middleware layer** is the code that runs before every route it covers, whatever the
framework calls it. It holds two edge jobs only: assigning the request id per `error-strategy.md`,
and the cheap session pre-filter. The authoritative auth check stays in each handler and action,
because a change to what the middleware covers silently drops coverage.

**A project still in layers:** modules are the target. A new capability starts as a module, and
nothing new goes into top-level `domain/`, `application/` or `infrastructure/`. Existing code moves
one whole capability at a time, as a change of its own the user agreed to, never folded into a
feature. Where the project's gates describe only layers, the change creating the first module adds
the module boundaries to them.

## Ports

- **Consumer-owned:** in the consuming module's `ports/`. The kernel holds a port only when three
  or more modules consume it. Use `domain/ports/` where a pure domain service is the actual
  consumer.
- Name by **role or capability, not technology**. No `I` prefix.
- Role suffixes: `*Repository` (persistence), `*Sender` / `*Notifier` (messaging), `*Gateway` /
  `*Client` (third-party API), `*Provider` (config, clock, ids).

## Naming conventions

- **Modules** are named for the capability: `billing`, `booking`, `auth`. Factory:
  `createBillingModule()`.
- **Never use the word `services`** as a layer or folder name: it is ambiguous between application
  and infrastructure. Use cases live in `application/`; email, SMS and DB are `infrastructure`.
- **Adapters:** `<Technology><Port>`, such as `MongoUserRepository implements UserRepository`. Test
  doubles: `InMemoryUserRepository`, `FakeEmailSender`.
- **Use cases:** verb phrase, one per file. `register-user.ts` gives `RegisterUser`, either a class
  with `.execute(input)` or a factory `createRegisterUser(deps)`.
- **Factories:** `createX()`. Top-level wiring: `composeContainer()` / `createContainer()`.

## Use-case I/O & validation

- **Plain DTO in, plain DTO out.** A use case accepts a serializable input command DTO (primitives
  only) and returns an output DTO. Domain entities never cross the boundary.
  - The DTO types are owned by the application layer and exported from the module's `index.ts`:
    they are the use case's public contract.
  - Output DTOs are mandatory wherever a result is serialized: to the client, over the wire, onto
    a queue. Entities do not survive serialization.
  - Entity to DTO mapping is explicit and named, such as `toUserView(user)`.
- **Always-valid domain.** Invariants are enforced when the use case constructs value objects and
  entities: `Email.create(str)` rejects invalid input, and an entity cannot exist in an invalid
  state. Use cases hand-validate nothing.
- **Two-tier validation:** *structural* (shape, types, required, format) at the driving-adapter
  boundary via a schema, before the use case runs; *business invariants* in the domain, via
  construction.
- **The schema is colocated with the use case in `application/`**, the single source of truth, so
  the application layer depends on the schema library and every entry point validates identically.

Flow: `adapter: untrusted input → schema parse → Input DTO → useCase.execute(dto)` →
`useCase: construct value objects/entities (invariants) → orchestrate ports/domain → map →
Output DTO` → `adapter: render / JSON`.

## List reads: projection at the port

**Single-item reads** (`findBySlug` / `findById`, detail and write-path loads) return the fully
rehydrated entity with all invariants holding; the use case maps entity to DTO.

**List reads** (cards, rows, count badges, any many-row view) run one projected, sorted, limited
query in the database and return a flat `<Entity>Projection` DTO array, with no rehydration and no
full-document transfer.

Entities are then only built where the full document is present, which keeps the always-valid
domain intact while avoiding the failure the rule exists for: pulling tens of megabytes to render
a handful of cards.

## Testability goal

Every module is unit-testable in isolation by injecting fakes through its factory, and its tests
live in `modules/<capability>/tests/<ring>/`. Domain is pure and tested directly, application gets
in-memory fakes, infrastructure is integration-tested.
