# Backups, deploys and recovery

Data can be recovered, a release can be undone, and someone finds out the site is down before a
customer tells them.

## Backups

- [ ] **Every store of user data is backed up**: the database, uploaded files, and anything else a
      user would lose. The list is checked against the services in `docs/admin/`.
- [ ] **Backups run automatically**, on a written schedule, with a written retention period.
- [ ] **Backups live outside the thing they back up**: another account, region or provider, so one
      failure or one compromised credential cannot take both.
- [ ] **A restore has been performed** into a scratch environment, and the restored site worked.
      A backup never restored is unverified.
- [ ] **How much data can be lost and how long recovery takes** are written down and match the
      schedule and the restore that was timed.
- [ ] **A failed backup alerts someone.**

## Environments and deploys

- [ ] **A staging or preview environment** runs the same build as production against its own data
      and test keys, and is not indexed.
- [ ] **Deploying is one documented command or one automatic trigger**, never a sequence of manual
      steps from memory.
- [ ] **A deploy runs the build's checks first** and stops on a failure.
- [ ] **Rolling back to the previous version is documented and has been done once.**
- [ ] **Database changes deploy safely**: migrations run as part of the release, are tested on
      staging first, and the previous version keeps working against the migrated data until the
      rollback window closes.
- [ ] **Database and search indexes are declared in code** and created by the app at startup or by
      the deploy, so a fresh environment or a restored backup gets every index without a manual
      step. A changed definition updates the existing index.
- [ ] **Configuration lives in the host's environment settings**, with every value the site needs
      present in production and listed in the example environment file.

## Monitoring

- [ ] **Uptime is monitored from outside** the host, checking a page and a health endpoint that
      touches the database.
- [ ] **Downtime, an error spike, a failed backup or a certificate near expiry alerts a named
      person**, by a channel they will see.
- [ ] **Certificates and the domain renew automatically**, and their expiry dates are recorded.
- [ ] **Logs are kept long enough** to investigate an incident reported a week later.

## How to check

Find the latest backup of each store and its age. Restore one into a scratch environment and time
it. Deploy to staging, roll back, and confirm the previous version is serving. Stop the health
endpoint on staging and confirm the alert arrives.
