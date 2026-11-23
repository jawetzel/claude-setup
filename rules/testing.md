# Testing (normative)

**The suite must be green before any checkpoint.** Defects are fixed before the checkpoint, never
skipped. Derive every test decision from *this* project's architecture; never justify one with
"mirrors another repo."

**A skipped test is a failed test.** A run reporting green with a block skipped tells you nothing
about the code they cover, and its summary line reads the same as one where they passed. A test
gated on a credential nobody sets never runs on any machine, so it protects nothing while looking
like coverage. **An integration needing a secret has three honest options, in order:**

- **Mock the transport.** The adapter's own request shape, response parsing, error and fallback
  branches then run offline. This usually covers more than a live call, because a real service
  cannot be made to return malformed data or fail on demand.
- **Boot the real dependency yourself**, per the ephemeral-database rule below. Right for anything
  local; wrong for a third-party API.
- **Last resort: do not implement it.** Almost anything reaching a network can be faked at the
  transport, so exhaust that first. Then say so and record the gap: an unwritten test is a known
  hole someone can decide about, a permanent skip is one disguised as coverage.

Verifying against the live service is a separate, deliberate activity, outside the suite.

## What earns a test

The layer table below says where a test goes. This says whether to write it at all.

**A test that can only fail when another gate is already red costs a run forever and reports
nothing.** Types, layer direction, dead code and contrast belong to `typecheck`, `depcruise`,
`lint` and `palette`. Look there first.

**Then ask in order, stopping at the first yes.** The question is who notices when the behaviour
reverses, not who decided it, because most real product rules were never written down anywhere.

| Ask | Tier |
| --- | --- |
| Would a silent reversal break what the product promises, and go unseen from outside? | **Contract** |
| Was it learned from something we do not control: a vendor, a framework, a spec? | **Discovered** |
| Would it break the same way in any project in this language? | **Craft** |
| None of those | **Convention** |

**Anything a second caller depends on the exact shape of is a Contract**, whatever the first three
answered. A format one module writes and another parses is a seam, and the test holds it.

**The tier is the permission the next reader has**, which is the reason for naming it at all:

| Tier | They may | It says |
| --- | --- | --- |
| Contract | Nothing, without a product decision | The constraint, in the present tense |
| Discovered | Check the vendor, then move test and code together | The vendor citation `comments.md` already requires |
| Craft | Restructure freely, holding the property | That it is lifecycle or degradation rather than product |
| Convention | Change it, and the test with it, in one commit | That the value is arbitrary, pinned so a change is deliberate |

State the constraint rather than naming the document holding it, per `comments.md`. Unlabelled,
every failure carries one authority, and a colour threshold stops a refactor as hard as a withheld
credential does.

**Reaching for Convention because nothing was written down is how a product rule becomes a free
choice.** Where the first question answers yes and no record exists, that is a missing decision
record: say so, and let it be written.

**Derive the assertion from the property, never from the shape that currently satisfies it.** A
height at or above the tap target survives the button being rewritten three times; the class that
happens to produce it survives nothing.

## Every parser ships with its writer

Code that turns text or bytes into values comes with the code that turns those values back, and an
encoder comes with its decoder. A CSV parser ships with a CSV writer that emits the same CSV.

The writer earns its place twice. It shows the user what was understood from what they sent, so a
misread is visible before anything acts on it. And it builds the test beds, so fixtures come from
values rather than hand-typed text.

This applies wherever the project implements a format itself; a library pair such as `JSON.parse` and
`JSON.stringify` is already whole, and validating its output against a schema is not a format.

- **Both directions live in one module.** They share the format's knowledge (delimiters, escaping,
  field order), so a change moves both at once, and a dead-code check sees the writer as reachable
  even when only tests call it.
- **The user sees what was read.** Where a user supplies the input (an import, a paste, an upload),
  the app echoes the parsed result back through the writer, so a misplaced column or a split field
  shows up as their data looking wrong rather than as a bad record saved later.
- **Fixtures are written, not typed.** Test beds build valid input by passing values through the
  writer, so every fixture is valid in the current format and a format change regenerates them all.
  Malformed input is the exception: it is hand-written, because the writer cannot produce it.
- **The round trip is the test.** `parse(write(v))` equals `v` for every value the type allows,
  and `write(parse(s))` equals `s` for input already in canonical form. Generate the values where
  the project has a property-testing library; otherwise table the cases that break formats: the
  delimiter inside a field, quotes, newlines, empty, whitespace, non-ASCII.
- **A lenient parser has a canonical writer.** Where the parser accepts several spellings (quoted or
  bare, CRLF or LF), the writer emits one, and the test asserts values survive the trip and canonical
  input survives it byte for byte.
- **A one-way transform is exempt and says so.** A hash, lossy compression, display formatting,
  redaction: a comment at the function states it is one-way and why, so nobody writes the inverse
  or assumes it exists.
- **The round-trip test is Craft**, unless the format crosses a seam to a second caller, where it
  is a Contract like any other shape that caller depends on.

## Shape and mechanics

- **Runner:** the project's configured unit runner. Client tests use the testing library, DOM
  environment and matchers the framework's official guide names, which is authoritative rather
  than memory.
- **Two projects, shape follows architecture:**
  - `server`: `modules/<capability>/tests/<ring>/`, Node env, inside the module it tests. The
    kernel, composition and the rare driving-adapter test stay in top-level `tests/`, beside the
    shared harness in `tests/_support/`.
  - `client`: `features/<slice>/`, a DOM environment, colocated in the slice.
  - Fakes live with their port.
  - **A test that talks to a real dependency carries an `int` marker in its filename**, ahead of
    the test marker. Nothing enforces it; it exists so a reader can tell at a glance which files
    need something running, and so they can be filtered as a group.
- **Layer table:**
  | Layer | Tested how |
  | --- | --- |
  | A module's `domain/` | Pure, directly |
  | `application/` use cases | Injected port **fakes**, never real infrastructure |
  | A module's `ports/`, and the kernel's | **One shared contract test** run against both the fake and the real adapter |
  | `infrastructure/` adapters, a module's or the kernel's | Integration-tested against the real dependency |
  | Client hooks | Without rendering |
  | Client components | Fake hooks / DTOs injected |
- **Adapter integration tests run against an ephemeral real database the test run boots itself**,
  discarded when the run ends, with the harness supplying the variable the tests already gate on.
  Change what *supplies* the gate, never what *reads* it, so an externally-set connection string
  can still point those tests at a disposable hosted database.
- **Every runner worker gets its own database.** Files run in parallel and each contract factory
  resets the collections it is about to use, so files sharing one database delete each other's
  fixtures mid-test. Key the database name on the worker id.
  - **The per-test reset still matters.** It stops a test seeing its predecessor's rows; the
    per-worker database stops two files colliding. Neither covers the other.
  - **Do not fix it by serializing.** File parallelism is project-wide, so it slows every test to
    fix a handful, and removes the concurrency rather than the sharing.
  - **Do not give each test its own database.** That makes the reset redundant, so a file that
    forgets to reset a collection it reads passes forever.
  - **Recognise cross-contamination, because it imitates a real bug.** The tell is a read
    returning *nothing at all* rather than something wrong: the row was deleted by another worker,
    not mis-written by the adapter. Re-running serially settles it.
- **`Result` / `AppError`:** assert on `code` and `category`, never on message prose or stacks. A
  **redaction security test** (no secrets in serialized errors or logs) is mandatory.
- **Where the framework's server-rendered components are not unit-testable**, confidence
  rests on the enforced invariant that **driving adapters are logic-free**. Where E2E is out of
  scope that invariant is the entire safety net, and responsive correctness is verified by build
  plus a manual browser check: an accepted gap, recorded deliberately.
- **E2E scope is decided per project.** Where it is out of scope, "thin driving adapters plus
  fully unit-tested use cases" stops being a preference and becomes a *load-bearing* invariant.
