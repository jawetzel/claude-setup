# Secrets and keys

Every credential reaches the code from the environment: API keys, tokens, connection
strings, signing and webhook secrets, passwords.

This describes a shape. Translate it into whatever the project uses.

- **Keep credentials out of source entirely.** Defaults, fallbacks, local-only values,
  fixtures, comments and example blocks all count. A committed key stays in history, so
  rotation is the only fix.
- **Read the environment once, in the wiring layer, and inject plain values.** The code
  that constructs adapters is the only place that touches environment variables. Business
  logic receives resolved values and stays deterministic under test.
- **Declare each new variable in the committed example environment file, in the same
  change,** with a placeholder and a line describing it. That file is the contract for what
  the app needs to run.
- **Keep the real environment file uncommitted and its values unquoted.** Logs, docs,
  changelog entries and commit messages stay clear of them.
- **Reserve the build's public prefix for values that are public by design.** Any variable
  the build inlines into client code is readable by every visitor. Publishable keys and base
  URLs qualify.
- **Decide and record what happens when a credential is absent.** Boot failure and visible
  degradation both work. Design out the silent case: a capability that appears to work while
  doing nothing, or a cipher falling back to plaintext.
- **Rotate a leaked key.** History and build artifacts keep the old value regardless.

A lint gate that bans environment access outside the wiring layer polices where the
environment is read. A hardcoded literal reads nothing and passes cleanly, so this rule
covers what the gate misses. Redaction in logs and errors sits in `error-strategy.md`.
