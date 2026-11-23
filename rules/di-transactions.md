# Dependency injection, lifecycle & transactions

**Hybrid: stateless singletons plus a per-request container.**

## Container & lifecycle

- **Modules are built once, at process scope.** `composition/` builds the kernel, then calls
  each module's `createXModule(kernel, config, deps)` in dependency order, passing a module the
  public APIs of the modules it uses. Wiring a module is one call; its adapters are its own
  business.
- `composition/` exposes a **per-request `createContainer(ctx)`** factory rather than a bare
  process-level `container`. It is called at the driving-adapter entry point (a route handler,
  an action, a page render), hands out the built modules' public APIs, and carries only
  request-scoped state: current user, active transaction.
- **All infrastructure adapters are stateless process singletons**: the DB client (which owns
  the driver's connection pool), repositories, `EmailSender`, `SmsSender`, configured SDK
  clients, config, clock. Shared clients live in `kernel/infrastructure/`, built once by
  composition; a module's own adapters are built once in its `module.ts` from those clients.
- **Hard rule:** never store request-scoped state on an adapter instance. Singleton adapters
  hold configuration and shared clients or pools, nothing else.
- **Caveat:** per-request batching or buffering, such as DataLoader or a transactional-outbox
  accumulator, is request-scoped by nature. If ever introduced it must not be a singleton.

## Transactions

- **Requires a database deployment with multi-record transactions.** Where the database offers
  them only in some topologies, target one that has them.
- The **DB client is a process singleton** and owns the driver's internal connection pool, so
  connections are never hand-managed. A unit of work opens a **client session**, and the
  session is the request-scoped handle.
- Port `TransactionManager` lives in the kernel, because every module that writes consumes it,
  implemented by a singleton adapter in `kernel/infrastructure/` holding the singleton client. **The port contract is
  technology-agnostic and unchanged**; only the adapter is database-specific.
- **Shape is a scope function, not a raw getter:**

  ```ts
  interface TransactionManager {
    run<T>(work: (tx: Tx) => Promise<T>): Promise<T>;
  }
  ```

  The adapter implements `run()` via the driver's managed-transaction helper where it has one:
  it opens the session, the helper handles begin, commit on success and abort on throw,
  **including whatever retry the driver mandates for transient failures and unknown commit
  results**, and
  ends the session in `finally`. `Tx` wraps the session. Never expose a `getSession()` that
  hands a live session to callers: one missed `endSession()` leaks a session.
- **Isolation and durability** for transactional work are set once, on the transaction options
  in the adapter, never per call site.
- **Transaction threading is explicit:** repo methods take the `tx` as an argument, as in
  `userRepo.save(user, tx)`, and pass the session to every driver operation. **No
  AsyncLocalStorage.** The session travels as a parameter and the singleton repo never stores
  it.
- **Across modules, the caller owns the unit of work.** It opens the transaction and passes the
  same `tx` to each module's public use case; a module never opens a transaction inside another's.
- **Dispatch side effects after commit.** Emails, webhooks and queue publishes go after the
  unit of work commits, never inside it: a rollback must not un-send mail.
