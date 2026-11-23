# Production setup

Every service the site depends on is configured for production, owned by the site owner, and
locked down. [admin-documentation.md](admin-documentation.md) checks each service is written up;
this file checks each one is set up correctly.

## Every service

- [ ] **The account belongs to the owner's organisation**, with MFA on every login that can
      reach it.
- [ ] **Production has its own keys**, separate from development and staging, and only
      production holds them.
- [ ] **It is on a plan fit for production**: no trial or sandbox limits, no free tier that sleeps
      or caps below expected use.
- [ ] **Billing is set up** with the owner's payment method, and a spending alert where usage is
      metered.

## Domain and DNS

- [ ] **The domain is registered to the owner**, set to auto-renew, with registrar lock and MFA on.
- [ ] **The apex and `www` both resolve**, and one redirects to the other so there is one
      canonical host.
- [ ] **HTTPS works on every hostname** the site answers on, with certificates renewing
      automatically.
- [ ] **No dangling records**: every CNAME and A record points at something that still exists,
      so no subdomain can be taken over.
- [ ] **Email authentication records exist** for every domain that sends mail:
  - one SPF record listing every sender, ending `~all` or `-all`;
  - DKIM for each sending service;
  - DMARC, at least `p=none` with a reporting address, moving to `quarantine` or `reject` once
    reports are clean.
- [ ] **Domains that send no mail say so**: SPF `v=spf1 -all` and DMARC `p=reject`, so they
      cannot be spoofed.
- [ ] **MX records** exist where the domain receives mail, and the inboxes the site advertises
      (support, contact) are monitored.

## Hosting

- [ ] **Production runs from the main branch** on the host's production plan, in a region near
      its users and its database.
- [ ] **The custom domain is attached**, HTTPS is enforced, and the host's default URL redirects
      to it or is not linked anywhere.
- [ ] **Every environment value the site needs is set** in the host's settings and matches the
      example environment file.
- [ ] **A health check** is configured so the host restarts a failed instance.
- [ ] **Logs are retained** long enough to investigate an incident reported a week later.

## Database and storage

- [ ] **The production database** is on a production tier with automatic backups on.
- [ ] **Network access is restricted** to the host, never open to every address.
- [ ] **The site connects as a dedicated user** with only the permissions it needs, over TLS.
- [ ] **Object storage buckets are private** unless serving public assets by design, with CORS
      limited to the site's origins.

## Google sign-in

- [ ] **The OAuth client lives in a Google Cloud project owned by the owner.**
- [ ] **Authorised JavaScript origins and redirect URIs** list exactly the production URLs (and
      staging, in its own client), with no leftover `localhost`.
- [ ] **The consent screen is published to production**, not left in testing, where only listed
      test users can sign in.
- [ ] **The consent screen is complete**: app name, logo, support email, privacy policy and terms
      links, and the site's domain verified as an authorised domain.
- [ ] **Scopes are the minimum** (`openid`, `email`, `profile` for sign-in alone). Any sensitive
      or restricted scope has passed Google's verification.

## Email sending

- [ ] **The sending domain is authenticated** in the provider (SPF and DKIM aligned with the
      `From` domain, so DMARC passes).
- [ ] **The `From` address is on the site's own domain**, never a free mailbox.
- [ ] **The account is out of any sandbox or trial limit.**
- [ ] **Bounces and complaints are handled**: the provider suppresses them and the site stops
      sending to those addresses.
- [ ] **Bulk sending meets Gmail and Yahoo's sender requirements** where volume applies:
      authentication, a one-click unsubscribe header, and a low spam-complaint rate.
- [ ] **A test email from production lands in the inbox**, not spam, at Gmail and Outlook.
      mail-tester.com scores it.
- [ ] **Test deployments cannot email real people**: they intercept or redirect outbound mail.

## Payments, where the site takes them

- [ ] **Live mode keys** in production, test keys everywhere else.
- [ ] **The webhook endpoint points at the production URL**, with the live signing secret, and
      subscribes only to the events the site handles.
- [ ] **Business details are complete**: legal name, statement descriptor, support contact, payout
      bank account, and any identity verification the provider requires.

## Search and monitoring

- [ ] **Google Search Console and Bing Webmaster Tools** are verified for the production domain,
      per [seo.md](seo.md).
- [ ] **Uptime monitoring and alerts** point at production, per [operations.md](operations.md).

## How to check

For each service in `docs/admin/`, sign in to its console and confirm each item above. Look up the
domain's DNS with `dig` or an online DNS checker. Sign in with Google from a fresh account that is
not a test user. Send a production email to mail-tester.com and to a Gmail and an Outlook inbox.

## Sources

- Google OAuth consent screen and publishing status: support.google.com/cloud/answer/10311615
- Gmail email sender guidelines: support.google.com/a/answer/81126
- DMARC: dmarc.org/overview/
