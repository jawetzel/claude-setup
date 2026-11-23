---
name: project-completion-checklist
description: Check a project against the definition of done, topic by topic, and report what is met, unmet or not applicable. Use when the user says "project completion checklist", asks whether a project is done or ready to ship, or wants to know what is left before calling it finished.
---

# Project completion checklist

What a finished project looks like. Each topic lives in its own file beside this one; read every
file listed below and check the project against it.

## Topics

| Topic | File | Covers |
| --- | --- | --- |
| Search engines and SEO | [seo.md](seo.md) | Sitemap, Google and Bing submission, IndexNow, per-page title, description, canonical, Open Graph, JSON-LD, visible dates, internal linking, favicon and app icons |
| Usability | [usability.md](usability.md) | Heuristic audit pass bar, the states and features every page and flow has |
| Keyboard navigation | [keyboard.md](keyboard.md) | Tab order, focus visibility and management, composite widget keys |
| WCAG 2.1 AA: Perceivable | [wcag-1-perceivable.md](wcag-1-perceivable.md) | Text alternatives, media, structure, contrast, reflow, text spacing |
| WCAG 2.1 AA: Operable | [wcag-2-operable.md](wcag-2-operable.md) | Keyboard, timing, flashing, navigation, pointer and motion input |
| WCAG 2.1 AA: Understandable | [wcag-3-understandable.md](wcag-3-understandable.md) | Language, predictable behaviour, error identification and prevention |
| WCAG 2.1 AA: Robust | [wcag-4-robust.md](wcag-4-robust.md) | Name, role, value, status messages, and how to test all of WCAG |
| Documentation: user stories | [documentation.md](documentation.md) | A story for every user operation, unhappy paths included, each audited with `check-for-problems` |
| Acceptance: when we are done | [acceptance.md](acceptance.md) | Written scope and owner, acceptance criteria per story, evidence, and the owner's acceptance of each |
| Key stories: integration tests | [integration-tests.md](integration-tests.md) | Key stories marked in scope, each happy path tested through the real stack, vendors faked |
| Telemetry and admin visibility | [telemetry.md](telemetry.md) | Flow events and statuses, who is stuck and why, admin actions to unstick them, KPI dashboard and alerts |
| Admin documentation | [admin-documentation.md](admin-documentation.md) | Every service: where it lives, access, ownership, wiring, billing, key rotation; self-service tasks and emergencies |
| Security | [security.md](security.md) | Authentication, authorization, abuse limits, injection and XSS, headers, secrets, dependency audit |
| Backups, deploys and recovery | [operations.md](operations.md) | Backups restored once, staging, one-command deploy and rollback, migrations, indexes in code, uptime alerts |
| Performance | [performance.md](performance.md) | Core Web Vitals on key pages, images, fonts, scripts, caching, server response time |
| Production setup | [setup.md](setup.md) | Ownership and keys per service, domain and DNS, email authentication, hosting, database, Google sign-in, email sending, payments |
| Legal and privacy | [legal.md](legal.md) | Privacy policy, terms and contact pages, email unsubscribe, account deletion |

## Running it

1. Read `CLAUDE.md` for the project's commands, layout and any topic it declares out of scope.
2. Work through each topic file in the table, in order.
3. Mark each item **met**, **unmet** or **not applicable**, with the evidence: a command's output,
   a file and line, or what was seen in the running app.
4. Report by topic, unmet items first.
