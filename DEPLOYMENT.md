# Deployment Runbook

Last verified: **2026-12-17**. Items marked **(unverified)** could not be confirmed from the
command line (no Cloudflare dashboard/API access) — check them in the dashboard.

## 1. Overview

| Item | Value |
|---|---|
| Live URL | https://johnlopena.dev (and `www.`) |
| Hosting | Cloudflare (static site, served via Cloudflare edge) |
| Cloudflare product | Pages or Workers static assets **(unverified)** |
| DNS | Cloudflare — nameservers `rodrigo.ns.cloudflare.com`, `nucum.ns.cloudflare.com` |
| DNS records | `@` and `www` → proxied Cloudflare IPs (`104.21.16.1`, `104.21.32.1`, IPv6 `2606:4700:3030::…`) |
| Source repo | https://github.com/j0hnw0rk3r/my-portfolio (public) |
| Deploy branch | `main` (auto-deploys on push — confirmed: the push of `cac3be6` went live) |
| Build | `npm run build` → `dist/` (fully static Astro, no server runtime) |
| Registrar | not recorded here; the domain is listed in the GoDaddy account but DNS is on Cloudflare |

The site is **not** on the GoDaddy/pabsync VPS (`johndoe@pabsync.com`, Caddy). That was checked on
2026-12-17: no Caddy block, no `/srv` directory, no matching content. Do not look for it there.

## 2. Normal deploy

```bash
cd portfolio
npm run check                 # type-check; the only correctness gate
npm run dev                   # optional: review at http://localhost:4321
git add src                   # stage only what you changed
git commit -m "Describe change"
git checkout main && git merge dev
git push origin main          # Cloudflare builds and publishes automatically
```

Content changes live in two places only (see `CLAUDE.md`):
- `src/content/projects/<slug>.md` — one file per project; the slug is the URL `/projects/<slug>`.
  Set `draft: true` to hide a project without deleting it.
- `src/data/site.ts` — profile, skills, experience.

### Pushing from this Mac

`origin` is an SSH remote, but this Mac's SSH key authenticates as GitHub user `JohnLopen`, which
has **no write access** to `j0hnw0rk3r/my-portfolio`; a plain `git push` fails with
`Permission denied to JohnLopen`. `gh` is logged in as `j0hnw0rk3r` over HTTPS. Either push once with:

```bash
git -c credential.helper= -c "credential.helper=!gh auth git-credential" \
  push https://github.com/j0hnw0rk3r/my-portfolio.git main
```

or fix it permanently: `git remote set-url origin https://github.com/j0hnw0rk3r/my-portfolio.git`.

## 3. Cloudflare build settings

Set in the Cloudflare dashboard → Workers & Pages → the portfolio project → Settings **(unverified; expected values)**:

| Setting | Value |
|---|---|
| Production branch | `main` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Node version | 22 (matches `Dockerfile`; set `NODE_VERSION=22` if the default is older) |
| Env var `SITE_URL` | `https://johnlopena.dev` |

### Known issue: `SITE_URL` not set (as of 2026-12-17)

`astro.config.mjs` falls back to `https://example.com` when `SITE_URL` is missing, and the live site
is currently built that way:

- `<link rel="canonical" href="https://example.com">`
- `og:url` uses example.com
- `https://johnlopena.dev/sitemap-index.xml` points to `https://example.com/sitemap-0.xml`

Fix (either):
1. Add `SITE_URL=https://johnlopena.dev` as a **production** build variable in Cloudflare, then retry
   the deployment (variables apply only to new builds), **or**
2. Change the fallback in `astro.config.mjs` to `https://johnlopena.dev` and push.

Verify afterwards (section 5). Then resubmit the sitemap in Google Search Console.

## 4. Rollback

- Cloudflare dashboard → the project → Deployments → pick a previous good deployment → roll back / promote.
- Or revert in git: `git revert <sha>` on `main` and push.

The previous good commit before the 2026-12 project update is `6308057` ("First build").

## 5. Verify a deployment

```bash
curl -sIL https://johnlopena.dev | head -5                        # 200, server: cloudflare
curl -sL https://johnlopena.dev | grep -o 'rel="canonical"[^>]*'  # should be johnlopena.dev
curl -sL https://johnlopena.dev/sitemap-index.xml                 # <loc> should be johnlopena.dev
curl -sIL https://johnlopena.dev/projects/voipme | grep -i -E "^HTTP|^location"
```

Note: Cloudflare redirects `/projects/<slug>` to `/projects/<slug>/` with a 307, then returns 200.
Check each live page: `/projects/pabs`, `/projects/pabsync`, `/projects/upstimate`, `/projects/voipme`.
If a change does not show up, hard-refresh and check the Deployments tab for a failed build.

## 6. Local preview and Docker

```bash
npm run dev                                   # http://localhost:4321
SITE_URL=https://johnlopena.dev npm run build && npm run preview
docker build --build-arg SITE_URL=https://johnlopena.dev -t portfolio .
docker run --rm -p 8080:8080 portfolio        # nginx, http://localhost:8080
```

The Docker image (`Dockerfile` + `nginx.conf`) is **not** used for the Cloudflare deployment. It is a
fallback for hosting on any container platform or a VPS.

## 7. DNS and domain

- DNS is managed in the Cloudflare dashboard, not GoDaddy. Editing GoDaddy DNS for `johnlopena.dev`
  has no effect.
- The Upstimate migration runbook (`pabsoft/upstimate/deploy/SERVER_MIGRATION_RUNBOOK.md` §3b) lists
  `johnlopena.dev` as "Cloudflare (no traffic reaches this server)".
- To inspect: `dig +short NS johnlopena.dev`, `dig +short A johnlopena.dev`.

## 8. Alternative: self-hosting on the GoDaddy pabsync VPS (not used)

Evaluated on 2026-12-17 and **not done**. If ever needed:
- Host `johndoe@pabsync.com` (`68.178.163.196`, Debian 13, key-based SSH, passwordless sudo). It runs
  host **Caddy** (`/etc/caddy/Caddyfile`), not nginx; static sites are served from `/srv/<name>/www`.
- Build with `SITE_URL=https://johnlopena.dev npm run build`, `rsync` `dist/` to `/srv/johnlopena/www`,
  add a `johnlopena.dev, www.johnlopena.dev` block (`root * /srv/johnlopena/www`, `file_server`, `encode gzip`)
  to the Caddyfile after backing it up, run `caddy validate`, then `systemctl reload caddy`.
- Then change the Cloudflare `@`/`www` records to the server IP. That Caddyfile serves other live sites
  (pabsync, pabs, voipme), so back up and validate before every reload.

## 9. Change log

| Date | Change |
|---|---|
| 2026-12-16/17 | Updated projects: rewrote Pabs and PabSync, added Upstimate and VoIPMe, removed VCCA. Commit `cac3be6` pushed to `main`; Cloudflare deployed it automatically. |
