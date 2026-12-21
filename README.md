# STC HOST — free-tier starter

This is a starter implementation for Cloudflare Pages + Pages Functions + D1 + R2. It is **not deployed** and is not a production-audited hosting service.

## What it includes
- Registration/login with PBKDF2 password hashing and HttpOnly session cookie.
- First registered account becomes admin. Register your own account first and do not share the site until that is done.
- HTML and ZIP upload; ZIP entries are checked against path traversal.
- Static project URLs: `/p/username/project/` (not `username.stc.je`).
- Admin user list, plan labels and suspend/reactivate controls.
- Free starter limits: 3 projects, 5 MB per uploaded archive, 25 MB total stored files per account.

## Create Cloudflare resources
1. Create a Cloudflare account.
2. Create a D1 database named `stc-host-db`; run `schema.sql` in its SQL console.
3. Create an R2 bucket named `stc-host-sites`.
4. Edit `wrangler.toml`: replace `REPLACE_WITH_D1_DATABASE_ID` with your D1 database ID.
5. Create a GitHub repository and upload this whole folder (keep `functions/`, `public/`, `schema.sql`, `package.json`, `wrangler.toml`).
6. In Cloudflare Pages, create a project from that GitHub repository. Build command: `npm install`; output directory: `public`.
7. Add Pages bindings in Settings → Functions: D1 binding `DB` → `stc-host-db`; R2 binding `SITES` → `stc-host-sites`.
8. Deploy. Your Pages project should be available at `https://YOUR-PROJECT.pages.dev`.

## Important notes before public launch
- The first account automatically receives admin role. Create it before sharing the URL.
- `pro` and `business` are admin-assigned labels only. No payment processor or automatic billing is included.
- A Cloudflare Pages project cannot provide arbitrary `username.stc.je` hostnames without owning/configuring a domain and wildcard routing. This starter uses path-based URLs.
- Add abuse reporting, malware scanning, stronger rate limits, quotas enforced across concurrent uploads, logging, backup, and security review before hosting untrusted public uploads at scale.
- Static HTML is served with a restrictive CSP and `nosniff`; users may need to adjust the policy for third-party scripts/fonts/media. Never store admin credentials in frontend code.
- ZIP uploads containing an `index.html` in a nested folder are accepted by the current basic implementation only if a root `index.html` exists; place `index.html` at ZIP root.
