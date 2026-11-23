# Error strategy

**Hybrid:** `Result<T, E>` for *expected* failures (control flow); `throw` for *exceptional*
faults (bugs, infra down).

## `AppError`

The base error, in the kernel, carries:

- `code`: stable, machine-readable
- `category`: `validation | domain-invariant | business-rule | unexpected`
- `message`
- `context`: a small structured bag of *relevant* operands, never a state dump
- `cause`: native `Error.cause`

It is the `E` in `Result<T, E>` for expected failures and the throw type for exceptional ones.

Expected `Result` errors carry no stack, since capture has a cost and this is control flow.
Exceptional throws capture stack and the full cause chain.

## Three failure categories

- **structural**: rejected by the schema at the driving-adapter boundary, before the use case
  runs.
- **domain-invariant**: value-object or entity construction rejects it inside the use case.
- **business-rule**: the use case returns `Result.err(AppError)`.

## Rules

- **Enrich by cause-chain.** A layer that catches and rethrows wraps with
  `new XError(msg, { cause })` and adds its operands to `context`. Original stack and cause
  survive.
- **Log and report exactly once, at the driving-adapter boundary.** That boundary is the only
  place holding both the full cause chain and the full request context. A failure handled
  before it reaches one, by a fallback, is recorded where it is handled instead, per *Upstream
  failures are recorded* below.
- **Every record goes through the error-log port.** The console is one of its adapters, beside
  whatever store or vendor the deployment adds, and composition fans one record out to all of
  them. Two writes skip the port: a sink reporting its own failure, and anything before the port
  exists.
- **Ambient context via AsyncLocalStorage, for observability only.** A `RequestContext`
  (`requestId`, adopted from the edge per *Request ids* below, `userId`, `userAgent` or device,
  `ip`, `route`, `startedAt`) is created at the entry point and held in an ALS store; a
  request-scoped child logger resolves it and attaches it at log time. Error objects carry only *operation-specific* context.
  - This is a deliberate, narrow carve-out from the ALS ban in `di-transactions.md`, permitted
    for **read-only observability and telemetry only**. Still banned for transactions and any
    mutable business state.
- **Redaction is mandatory.** `context` and any captured input pass a secret-key allowlist or
  denylist at serialization time (`password`, `token`, `authorization`, `card*`, …), defined
  once at the logging boundary. Raw secrets in errors or logs are a breach.

## Refusals are recorded

A request the server refuses is a user having a bad time, and usually a client that failed to
guide them: a client checking what the server checks never sends input the schema rejects.
**Every refusal answered to an authenticated caller is recorded**, validation through
business-rule, at `warn`. Faults stay at `error`.

Each record carries four things, captured at the driving-adapter boundary alongside the log line:

- **Who:** the principal from the request context. The user id where there are users; the
  deployment's own identity where one credential serves one customer. Never a payload field.
- **What they were trying to do:** the action, as the route and method or the action's
  name.
- **What they sent:** the input as received, which for a schema failure is the raw body rather
  than the accepted echo. It passes the redaction denylist and the echo's concealment, and a
  field past a size cap is truncated and marked so.
- **Why they were told no:** the problem as sent: `code`, `title`, `detail`, and each field
  error's pointer and detail.

The input lives on the log record, never on the `AppError`, so error objects stay free of state.
It is the user's data, so a record that leaves the server goes only to a store the operators
alone can read.

- **Unauthenticated refusals are not recorded.** They identify no one, and recording them lets
  any visitor write to the log.
- **A body the parser cannot read is a refusal like any other**, recorded once the caller is
  known: the project's own client never sends one, so each is a defect of ours.
- **A recurring refusal is fixed in the client**, by checking and guiding before submit. Quieting
  the record is never the fix.

## Upstream failures are recorded

A call to something the project does not control (a vendor API, a CLI, git, a store) that does
not succeed is recorded where it is handled, whether or not the user sees a failure. A fallback
that hides the failure from the user also hides it from the boundary, so the handler is the
only place left that knows.

Each record carries the vendor and operation; how it failed (a status, a timeout, unreachable, or
a reply that could not be parsed); the vendor's own reason, cut to its first line, since a
transport error can echo the request and the request carries the key; the fallback taken; and
the request id where there is one.

- **`error`** when the user saw a failure, or when a protection ran weaker for it.
- **`warn`** when the fallback covered it completely.
- **A capability deliberately left unconfigured is not a failure.** It is decided once, at
  boot, and recorded there rather than on every call that skips it.

## HTTP responses

Every JSON response is one of two shapes, and both carry the request id and the request as the
server read it.

- **Success is an envelope:** `{ status, requestId, request, data }`. `request` is the input the
  schema accepted, with unknown keys dropped, so the caller sees what was understood. `data` is
  the use case's output DTO.
- **Failure is RFC 9457 problem details**, served as `application/problem+json`: `type`, `title`,
  `status`, `detail`, `instance`, plus `code`, `category`, `requestId`, `request`, and `errors`
  for a validation failure the schema pinned to fields, each `{ pointer, detail }` with a JSON
  Pointer into the body.
- **Each code is registered once, in the module that raises it**, with its category, its status
  and a fixed `title`, in tables typed as total over that module's code union, so a new code
  compiles only once it is placed. The kernel registers the codes every module shares. The HTTP
  boundary composes the tables into one registry, and a code defined by two modules fails there.
  The category decides how a client reads it; the status follows from the category:

  | Category | Status |
  | --- | --- |
  | validation | 400, or 413 for an oversized body |
  | unauthenticated / forbidden | 401 / 403 |
  | not-found | 404 |
  | business-rule | 409 for a state conflict, 422 for content refused |
  | domain-invariant | 422 |
  | upstream (a dependency the server called failed) | 502 |
  | unexpected | 500 |

- **`detail` is shown to the user except on `unexpected`,** where it repeats the title and the
  real message goes to the log only. Clients branch on `code`, never on `detail`.
- **One builder writes each shape.** A route handler, the middleware layer, a parse failure and an
  unknown path all answer through it, including a body the parser rejects and an unmatched route
  under the API prefix, which otherwise answer with a framework HTML page.
- **The echo conceals credentials and whole files:** tokens, one-time codes, passwords and
  environment-file contents read `[concealed]`, on top of the redaction denylist.
- **Non-JSON answers are exempt and say so:** a stream, binary bytes, the API's own spec document.
  Their failures before the first byte still answer as problem details.

## Request ids

- **The middleware layer assigns it**, once, at the first code the request reaches. Adopt an
  incoming `X-Request-Id` when it fits a safe pattern (letters, digits, `._:-`, up to 128
  characters); otherwise mint a UUID.
- **The middleware covers every route but build assets.** Middleware scoped to the gated
  prefixes leaves every other request, and every action on those pages, without an id. Auth
  gating checks the prefix inside the function instead.
- **It goes on the forwarded request and on the response.** Set on the request the app receives,
  each entry-point boundary seeds the request context from it; set on the response alone, it
  reaches only the browser. Redirects carry it too.
- **Every hop after it forwards rather than re-mints**, so the edge's line, the app's lines and
  any downstream service's lines share one id.
- **It lives in the request's `AsyncLocalStorage` context,** so every log line and fault record
  written on the request's behalf carries it, including work that outlives the response, such as
  a background job the request started.

## The realistic "capture everything"

Structured `AppError`, cause chain, ALS-bound request-scoped logger, `requestId` correlation,
structured JSON logs, redaction. Incidents are reconstructed via the correlation id, so keep
full state out of error objects.
