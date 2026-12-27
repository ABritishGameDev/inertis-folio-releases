# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem.

1. Use [GitHub's private report form](https://github.com/ABritishGameDev/inertis-folio-releases/security/advisories/new). Only the maintainers can see it.
2. If that form is not available to you, use the [Inertis Studios contact page](https://inertisstudios.co.uk/contact/) and say that it is a security report. Leave the technical details out until we reply with a private way to send them.

Helpful details: the version, your Windows version, what an attacker could do, and the steps to reproduce it. Please remove personal data and credentials from anything you attach.

## Which versions get fixes

Only the newest release is supported. Folio is in public preview, and fixes ship in a new version rather than as patches to old ones.

## What to know about the current release

- The installer is **not code-signed**. Check its SHA-256 as described in [INSTALLATION.md](INSTALLATION.md).
- Every update offered inside the app is checked against its published SHA-256 before it runs.
- Previews are made in a separate process with limits on size and time, but it is not a full security sandbox. Be careful with files from sources you do not trust.
