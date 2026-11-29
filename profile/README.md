<p align="center">
  <a href="https://httpaudit.vercel.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/httpaudit/.github/main/profile/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/httpaudit/.github/main/profile/logo.svg" alt="HTTP Audit" width="300">
    </picture>
  </a>
</p>

<p align="center"><b>How secure is your website?</b><br>One scan checks HTTPS, security headers, CSP, cookies, CORS, TLS and DNS, grades the site A+ to F, and gives you the exact config that fixes it.</p>

<p align="center">
  <a href="https://httpaudit.vercel.app"><b>Scan a site</b></a> ·
  <a href="https://github.com/httpaudit/httpaudit#readme">CLI docs</a> ·
  <a href="https://github.com/httpaudit/httpaudit#github-action">GitHub Action</a> ·
  <a href="https://www.npmjs.com/package/httpaudit">npm</a>
</p>

## Use it anywhere

**In the browser:** [httpaudit.vercel.app](https://httpaudit.vercel.app). No sign-up, shareable reports, README badges and grade-drop alerts.

**In your terminal:**

```bash
npx httpaudit yoursite.com --fix nextjs
```

**In CI:**

```yaml
- uses: httpaudit/httpaudit@v1
  with:
    url: https://yoursite.com
    fail-under: B
```

Paste-ready fixes for Next.js, Vercel, Netlify, Nginx, Apache and Express.

## Repositories

| Repo | What it is |
|---|---|
| [httpaudit](https://github.com/httpaudit/httpaudit) | The checks, CLI and GitHub Action (the `httpaudit` npm package) |
| [httpaudit.com](https://github.com/httpaudit/httpaudit.com) | The website: scans, history, badges, embeds and alerts |

## Get involved

Found a bug or want a new check? [Open an issue](https://github.com/httpaudit/httpaudit/issues/new/choose). Found a security problem? See the [security policy](https://github.com/httpaudit/.github/blob/main/SECURITY.md).

<sub>Open source, MIT licensed. Built by <a href="https://github.com/ckgiri">CK Giri</a>.</sub>
