# Contributing

Thanks for helping make HTTP Audit better.

## Ways to help

- **Report a wrong result.** If httpaudit grades a site wrongly or a fix doesn't work, open an issue with the domain and what you expected.
- **Suggest a check.** Explain what it catches and link to the spec or a write-up.
- **Send a pull request.** For anything bigger than a small fix, open an issue first so we can agree on the approach.

## Pull requests

1. Fork the repo and create a branch from `main`.
2. Install and run the tests:
   ```bash
   npm install
   npm test
   npm run typecheck
   ```
3. Add a test for any change in behaviour.
4. Keep each pull request to one change, with a short, clear title.

## Ground rules

- **No new runtime dependencies** in the `httpaudit` package without discussing it first.
- **Scans stay safe.** Checks may only make ordinary requests. No probing for vulnerabilities and no attack payloads.
- Be kind and assume good intent.

By contributing, you agree your work is released under the MIT license.
