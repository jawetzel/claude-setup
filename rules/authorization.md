# Authorization (server-side)

A session identifies the caller. Every operation on a user-owned record must also confirm
the caller owns that record.

This describes a shape. Translate it into whatever the project uses.

## Fetch scoped

Look records up by identifier **and** owner together, in one step. A caller without
ownership receives nothing.

Fetching by identifier and comparing the owner afterwards works until someone adds a path
and writes only the fetch. The record returns normally, so the gap stays invisible. Scoped
lookup removes the option.

Put the owner in the lookup itself, wherever data access is defined. An identifier-only
lookup sitting beside it will get used.

## Rules

- **Cover writes as carefully as reads.** Reads tend to be checked already. Update, delete,
  and creates that attach to another record are where the check goes missing.
- **Take the owner from the session.** Role, status and verified flags too. A payload field
  the caller controls lets the caller claim anyone.
- **Check where the work happens.** Entry points multiply: a second route, a scheduled job,
  a webhook. Only the shared layer covers all of them.
- **Answer "not yours" and "doesn't exist" identically.** Distinct answers confirm the
  record exists.
- **Treat a hard-to-guess identifier as delay.** The collection stays walkable.
- **Assume every control reaches the server.** The interface chooses what to offer; a form
  submission, background request or optimistic update arrives the same either way.
  Authenticated callers still need authorising.
- **Scope system work explicitly.** Scheduled jobs, webhooks, importers and reconcilers run
  without a caller. State which records each may touch and keep it on its own lookups.
