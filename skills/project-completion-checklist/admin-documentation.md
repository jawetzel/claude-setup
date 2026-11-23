# Admin documentation

The admin can run the site without the developer: they know every service it depends on, where it
lives, how to get in, how it connects to the application, and how to do the common jobs
themselves.

## Every service is inventoried

- [ ] **Every external service the site depends on is listed**: hosting, database, domain
      registrar, DNS, email sending, payments, file storage, SMS, AI providers, analytics, error
      logging, search consoles, and anything else holding an account or a key.
- [ ] **The list is checked against the code**: every credential in the example environment file,
      every vendor SDK, every webhook and every DNS record maps to a listed service.

## For each service

- [ ] **What it does for the site**, in plain words, and **what breaks if it is down**.
- [ ] **Where it lives**: the console or dashboard URL, and which account or project within it.
- [ ] **Who owns the account.** The site owner's organisation owns it, never only the developer's
      personal account.
- [ ] **How to get in**: who has access, how to add or remove a person, and that sign-in uses
      MFA. Credentials live in the owner's password manager and are named, never written in the
      documentation.
- [ ] **How it is wired into the site**: which environment variables hold its keys, which
      webhook or callback URLs it calls, which DNS records it needs, and which part of the site
      uses it.
- [ ] **Billing**: plan, what drives the cost, the renewal date, and the card or account it bills.
- [ ] **How to rotate its keys**, step by step, including where the new value goes and how to
      confirm the site picked it up.

### Example entry

The shape a service entry takes in `docs/admin/`, filled in for an email provider:

> **Brevo: transactional email**
>
> - **Does:** sends every email the site sends: sign-up verification, password reset, receipts,
>   contact-form replies. **If down:** nobody can verify an account or reset a password; the rest
>   of the site works.
> - **Lives at:** app.brevo.com, account *Acme Ltd*.
> - **Owner:** Acme Ltd, billing contact ops@acme.example.
> - **Access:** the owner and the developer. Add people under the account's user settings. MFA on.
>   Login in the Acme password manager as "Brevo".
> - **Wired in by:**
>   - `BREVO_API_KEY`: the API key the site sends with.
>   - `EMAIL_FROM`: the sender address every email comes from; its domain must be authenticated
>     in Brevo.
>   - `SUPPORT_EMAIL`: the reply-to and the address shown in email footers.
>   - `EMAIL_INTERCEPT`: on a test deployment, sends every email here instead of to the real
>     recipient. Empty in production.
>   - DNS: Brevo's DKIM and verification records, plus SPF and DMARC, on the sending domain.
> - **Billing:** free tier up to its daily limit; cost grows with emails per month.
> - **Rotate the key:** create a new API key in Brevo, set it as `BREVO_API_KEY` on the host,
>   redeploy, send a password reset to yourself to confirm, then delete the old key in Brevo.

## Self-service tasks

- [ ] **Each common admin job has step-by-step directions**, written for someone who is not a
      developer. At least, where they apply:
  - add or remove an admin, and reset an admin's access
  - deploy, and roll back to the previous version
  - read the logs and find a user's recent errors
  - change prices, plans or other business settings
  - rotate a key, and respond to a key that has leaked
  - restore from a backup
  - renew the domain and certificates
  - check that search engines are indexing the site
- [ ] **Each task says how to tell it worked.**
- [ ] **Emergencies are covered**: the site is down, payments are failing, email is not arriving.
      For each, what to check first and who to contact at the vendor.

## The documentation itself

- [ ] **It lives in `docs/admin/`**, which the admin is told about and the README links to.
- [ ] **Plain language, no code.** Screenshots where a console is hard to navigate.
- [ ] **Someone other than the author has followed it**, done at least one task from it, and the
      gaps they hit were fixed.

## How to check

Build the service list from the code and compare it with `docs/admin/`. For each service,
confirm every field above is filled in. Pick three self-service tasks and follow them as written.
