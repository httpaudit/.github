# Security policy

This policy covers every repository in the [httpaudit](https://github.com/httpaudit) organization, including the website at [httpaudit.vercel.app](https://httpaudit.vercel.app).

## Reporting a vulnerability

Please don't open a public issue for security problems.

- **Preferred:** use **Report a vulnerability** on the repository's **Security** tab. This opens a private advisory that only the maintainers can see.
- **Or email** ckgdev@gmail.com with "httpaudit security" in the subject.

Include what you found, how to reproduce it, and what an attacker could do with it. You'll get a reply within 3 working days, and a fix or a plan within 14 days for confirmed issues. Reporters are credited in the release notes unless they'd rather not be.

## In scope

- The `httpaudit` npm package, CLI and GitHub Action
- The website, especially anything that lets a scan reach internal networks (SSRF), bypasses rate limits, or leaks data from the alerts system

## Out of scope

- Findings that httpaudit itself reports about a site you scanned: those are the site owner's to fix
- Missing security headers on third-party services we link to
- Volume-based denial of service

## Supported versions

Only the latest release of the npm package and the live website get security fixes.
