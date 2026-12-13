# Maintenance notes

An archive of 193 posts migrated from Tumblr in September 2026. Astro + AstroPaper,
deployed to Cloudflare Workers. Static only: no backend, no database, no auth, no forms.

Full architecture and history live outside this repo. This file records the things
that are non-obvious and will cost you an hour if you forget them.

## Publishing

Normal posts: app.pagescms.org. It commits to `main`, Cloudflare rebuilds, live in ~90s.

Design or config changes: clone is at `C:\Github-Maaz\thatstheworst.com`.
**Always `git pull` first** — Pages CMS commits without telling you.

```
npm ci
npm run lint
npm run build      # astro check + build + pagefind + copy steps
npm run preview    # serves dist at localhost:4321
```

## Traps

**`_headers` must NOT live in `public/`.** Vite parses extensionless files in `public/`
as JavaScript. `_headers` opens with `/*`, which reads as an unterminated block comment
and fails the build. The source is at the repo root and the `build` script copies it into
`dist/`. Same for the pagefind copy.

> After any AstroPaper upgrade, check the `build` script in `package.json`. An upgrade that
> resets it silently drops both the headers and the pagefind copy, and nothing will error.

**`npm run format:check` fails on ~132 files.** Almost entirely CRLF line-ending noise from
Windows. Running `--write` would rewrite the whole archive. It is deliberately excluded
from CI. Do not "fix" it.

**Local builds accumulate stale search shards.** `dist/pagefind` is copied into
`public/pagefind` (gitignored), then back into `dist` next build. A local build reads ~1,600
files where clean CI reads ~210. Production is unaffected, but `npm run preview` can return
hits for deleted posts. Clear `public/pagefind` when search behaviour matters.

**Dates need an explicit offset with a colon.** `2014-02-09T04:08:00-05:00` is correct.
`-0500` without the colon fails the build — YAML reads it as a string. No offset at all
parses but is treated as UTC, shifting pre-5am posts back a day.

**Editing `.astro` files on this machine:** pasting them through the clipboard has twice
dropped every line beginning with `<a`, producing a cascade of JSX closing-tag errors.
Copy files in rather than pasting. To check: `Select-String -Path <file> -Pattern '<a|</a>'`
and confirm openers and closers pair up.

**PowerShell 5.1 reads files as ANSI.** Editing a UTF-8 file with `Get-Content -Raw` /
`Set-Content` double-encodes it and destroys em dashes, arrows and ellipses. Use
`[System.IO.File]::ReadAllText($p,[Text.Encoding]::UTF8)` and `WriteAllText` with
`UTF8Encoding($false)`.

## Do not touch

**DNS mail records.** Three MX records deliver mail for the domain; removing them stops
inbound mail entirely. SPF, DKIM and DMARC affect authentication and deliverability.
Only the apex Worker record and the `www` AAAA belong to the website.

**Post bodies, slugs, dates and dead links.** The archive is deliberately unedited. Dead
outbound links are expected — most of these posts are from 2004–2014. Do not run a
broken-link cleanup.

## Deploy and recovery

Every push to `main` triggers a build. A failed build leaves the previous deployment live.

If something bad is deployed: roll the Worker back in the Cloudflare dashboard first
(seconds, no Git involved), then pause the build connection, record the commit SHAs and
logs, then revert through normal Git history. Do **not** start with a force push from a
local clone — it can be stale and destroys evidence plus any legitimate CMS commits.

## Modified from stock AstroPaper

`src/pages/index.astro`, `src/components/Header.astro`, `src/components/Footer.astro`,
`src/layouts/Layout.astro`, `package.json`, plus two added icons in `src/assets/icons/`.
Everything else is untouched, which keeps upgrades tractable. Reapply these after an upgrade.