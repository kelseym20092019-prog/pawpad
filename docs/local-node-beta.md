# Local Node beta decisions

- Users choose a unique username and sign in with it and a password. Email verification controls access to owner invitations. Verified accounts can reset their password by email.
- Build and verify locally with fictional records before connecting Cloudways. Cloudways is the intended deployment target. A live host and email provider are release configuration.
- The runnable beta uses Node 24 HTTP and SQLite as an implementation choice for a zero-dependency local build. It carries forward the approved Today and Review & Share flows. Confirm the production database strategy and persistent host configuration before using real records.
- The [app PR](https://github.com/kelseym20092019-prog/paw-pad-app/pull/1) contains the functional beta under `beta/`. Follow the [beta runbook](https://github.com/kelseym20092019-prog/paw-pad-app/blob/build/first-boarding-workflow/beta/README.md) for the local test and deployment inputs.
- Remaining product work includes inviting additional staff with delegated roles and more detailed schedule and assignment history. Production deployment remains a separate step.
