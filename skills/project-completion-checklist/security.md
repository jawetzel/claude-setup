# Security

Users reach only what is theirs, secrets stay secret, and the common attacks have been checked
for, not assumed away.

## Authentication

- [ ] **Passwords are hashed** with a slow, salted algorithm (argon2id, bcrypt or scrypt), never
      stored or logged in plain text.
- [ ] **Sessions can be revoked**: signing out, a password change and an admin action end them
      server-side. Session cookies are `HttpOnly`, `Secure` and `SameSite`.
- [ ] **Sign-in, sign-up and reset never reveal** whether an email has an account.
- [ ] **Reset and verification links** are single-use, expire, and are unguessable.
- [ ] **Admin accounts use MFA**, or the admin area sits behind something that does.

## Authorization

- [ ] **Every operation on a user's record checks ownership** on the server, in the lookup itself:
      reads, updates, deletes, and creates that attach to another record.
- [ ] **Not yours and doesn't exist answer the same.**
- [ ] **Roles and ownership come from the session**, never from a field the caller sends.
- [ ] **Every admin route and action checks admin access on the server**, not only in the
      navigation.
- [ ] *Check:* signed in as user A, request user B's records by id on every route that takes one.

## Abuse

- [ ] **Rate limits** on sign-in, sign-up, password reset, verification resend, contact and any
      form that sends email or SMS or calls a paid API.
- [ ] **Public create forms** carry a honeypot or stronger bot protection.
- [ ] **Uploads** are checked for type and size on the server, stored outside the web root or in
      object storage, and never executed.

## Input and output

- [ ] **Every input is validated by a schema** at the server boundary.
- [ ] **No injection**: queries are parameterised or built by the driver; no user input reaches a
      shell, `eval` or a raw query.
- [ ] **No XSS**: user content is escaped on output; stored rich text is sanitised on the server.
- [ ] **Errors shown to users carry no stack, query or internal detail.**
- [ ] **Logs and error records pass redaction**: no passwords, tokens, keys or card data.

## Transport and headers

- [ ] **HTTPS everywhere**, with HTTP redirecting, and `Strict-Transport-Security` set.
- [ ] **`Content-Security-Policy`** restricts scripts, frames and connections to what the site
      uses; `frame-ancestors` (or `X-Frame-Options`) blocks framing.
- [ ] **`X-Content-Type-Options: nosniff`**, a `Referrer-Policy`, and a `Permissions-Policy`
      turning off what the site does not use.
- [ ] **CORS** allows only the origins that need it, never `*` on authenticated routes.
- [ ] **State-changing requests resist CSRF**: `SameSite` cookies plus an origin check or token.
- [ ] **Webhooks verify their signature** before acting.

## Secrets and dependencies

- [ ] **No secret in the repository or its history.** Scan with a secret scanner (gitleaks,
      trufflehog); a leaked key is rotated, not deleted.
- [ ] **Every secret comes from the environment** and is declared in the example environment file.
- [ ] **Production and test use different keys**, and test keys cannot touch production data.
- [ ] **`npm audit` (or the equivalent) shows no high or critical** vulnerability in production
      dependencies, or each is explained.
- [ ] **Nothing public by design is secret**: no key in client code or a public build variable
      unless the vendor says it is publishable.

## How to check

Run the `security-review` skill over the whole codebase, a secret scanner over the history, and
the dependency audit. Then walk the authorization check above with two accounts, and inspect the
response headers of the home page, a signed-in page and an API response (securityheaders.com or
the browser's network panel).

## Sources

- OWASP Top 10: owasp.org/www-project-top-ten/
- OWASP Cheat Sheet Series (authentication, sessions, CSRF, headers): cheatsheetseries.owasp.org
- MDN HTTP security headers: developer.mozilla.org/en-US/docs/Web/HTTP/Headers
