# SERVE — Production Deployment Debug Report

**Date:** 1 December 2026
**Scope:** Student App, Staff Dashboard and Admin Portal on Vercel; backend API on Render; production PostgreSQL.
**Method:** read-only probes of the live deployments (HTTP requests, bundle inspection, a headless-Chromium reproduction), comparison of the two GitHub repositories, and the full local test suite. No production data, credentials, sessions or settings were changed.

| Deployment | URL |
| --- | --- |
| Admin Portal (Vercel) | https://serve-admin-one.vercel.app |
| Staff Dashboard (Vercel) | https://serve-staff.vercel.app |
| Student App (Vercel) | https://serve-final-student.vercel.app |
| Backend API (Render) | https://serve-final.onrender.com |

---

## 1. Summary

| # | Problem seen | Root cause | Type | Fixed by |
| --- | --- | --- | --- | --- |
| 1 | **Nobody stays signed in** — staff and admins with correct passwords, and students after Google | The frontends (`*.vercel.app`) and the API (`serve-final.onrender.com`) are on **different sites**. Better Auth's cookies are `SameSite=Lax` (designed for one domain), so browsers refuse to store or send them on the apps' cross-site requests. Reproduced in Chromium: cookie blocked with reason `SchemefulSameSiteLax` | Deployment architecture | **Custom domain** (decision taken): API and apps as subdomains of one domain — configuration only, section 10 |
| 2 | Student Google sign-in: `Error 400: redirect_uri_mismatch` | The backend asks Google to return to `https://serve-final.onrender.com/api/auth/callback/google`; that URI is not registered on the OAuth client | Google Cloud configuration | Register the redirect URI of the final API domain (section 10) |
| 3 | Staff Dashboard opens as a blank white page | The staff build always used the `/staff/` base path; on Vercel the files are at `/assets/…`, so every script and stylesheet returned 404 | Frontend code + Vercel env | `apps/staff/vite.config.ts` now honours `VITE_BASE_PATH` (this PR) + set `VITE_BASE_PATH=/` on Vercel |
| 4 | Refreshing a page or opening a link such as `/orders` gives a Vercel 404 (all three apps) | No single-page-app rewrite on Vercel | Frontend deployment config | `vercel.json` rewrites for all three apps (this PR) |
| 5 | Admin / staff "credentials don't work" may also mean the account is missing | The production database is separate from local databases; accounts created locally do not exist there. **Not verified** (no database access) | Database / provisioning | Read-only checks for Kruthika (section 5) |
| 6 | Two repositories have diverged | Vercel builds Pranathi's fork; Kruthika's repository has three newer deployment commits and uses a different variable name (`VITE_BASE` vs `VITE_BASE_PATH`) | Repository sync | Sync the repositories (section 7) |

Issue 1 blocks every login on its own: fixing 2–5 without it will still leave users signed out.

---

## 2. Root causes in detail

### 2.1 Cross-site cookies (all three portals)

The backend configures Better Auth with
`advanced.defaultCookieAttributes: { sameSite: 'lax', httpOnly: true }` and secure
`__Secure-serve.*` cookies (`backend/src/lib/auth.ts`). The code comment states the
design assumption: the three apps reach the API **same-site** (one domain in
production, see `docs/deployment.md`).

On the current deployment each app runs on its own `*.vercel.app` host and the API on
`serve-final.onrender.com`. Both `vercel.app` and `onrender.com` are public suffixes,
so every one of those hosts is a separate *site*. A `SameSite=Lax` cookie set by a
cross-site `fetch` response is not stored, and an existing one is not sent with a
cross-site `fetch`.

**Reproduced (headless Chromium, 1 Dec 2026):**

| Page making the request | `POST /api/auth/sign-in/social` | Cookie stored for the API? | Chrome's reason |
| --- | --- | --- | --- |
| `https://serve-final-student.vercel.app` (deployed setup) | 200 | **No** | `__Secure-serve.state: SchemefulSameSiteLax` |
| A page on `https://serve-final.onrender.com` (same-site control) | 200 | Yes (`SameSite=Lax`) | — |

What this does to each flow:

- **Staff / Admin:** `POST /api/auth/sign-in/email` with a correct password returns 200, but the session cookie is blocked. The app then calls `GET /api/auth/me`, gets 401 `AUTH_REQUIRED` and returns to the sign-in page, so it looks as if the credentials were wrong.
- **Student:** the OAuth `state` cookie is blocked when the app starts sign-in, so Google's callback would fail with `state_mismatch` (Better Auth 1.7.25 requires the state cookie: `dist/state.mjs`). Even then, the session cookie set at `onrender.com` would not be sent by the student app's cross-site requests.
- **Live updates:** Socket.IO authenticates with the same cookie (`withCredentials: true`), so realtime would also fail.

The backend itself is configured correctly for cross-origin calls: CORS preflights from all three Vercel origins return 204 with `Access-Control-Allow-Origin` set to the calling origin and `Access-Control-Allow-Credentials: true`.

### 2.2 Google `redirect_uri_mismatch`

The backend's sign-in start (`POST /api/auth/sign-in/social`) produces a Google URL
with:

- `redirect_uri = https://serve-final.onrender.com/api/auth/callback/google` (from `BETTER_AUTH_URL`)
- `hd = srmap.edu.in`, `scope = email profile openid`, `prompt = select_account`
- `client_id = 811655…apps.googleusercontent.com` (masked)

Google returned `Error 400: redirect_uri_mismatch`, so that exact URI is not in the
client's **Authorised redirect URIs**. Once the custom domain is set up, the redirect
URI becomes `https://<api-domain>/api/auth/callback/google` and must be registered
instead.

Also note: the sign-in attempt in the screenshot used a personal Gmail account.
Student sign-in accepts only Google-verified `@srmap.edu.in` accounts (and asks Google
for the `srmap.edu.in` hosted domain), so testing needs an SRM account.

### 2.3 Staff blank page

`https://serve-staff.vercel.app` serves an `index.html` that loads
`/staff/assets/index-DbyZrNa8.js` and four other files; all five return **404**,
while the same files exist at `/assets/…`. The fork's `apps/staff/vite.config.ts`
hard-coded `base: '/staff/'` for builds (only the Admin portal had been fixed, in
PR #2). A local build of the fork reproduces the deployed bundle byte-for-byte
(`index-DbyZrNa8.js`).

### 2.4 Refresh / deep links

`/canteens` and `/staff` on Admin, `/orders` and `/create-account` on Staff and
`/orders` on the Student App all return a plain-text 404. React Router and Flutter
handle these paths in the browser, so Vercel must serve `index.html` for them. The
fork has no `vercel.json`; Kruthika's repository already has one per app.

---

## 3. Frontend investigation (Vercel)

| Check | Admin | Staff | Student |
| --- | --- | --- | --- |
| Home page | 200 | 200 | 200 |
| Scripts and styles load | ✅ all 200 (base `/`) | ❌ all 404 (base `/staff/`) | ✅ `main.dart.js`, `flutter_bootstrap.js` 200 (`<base href="/">`) |
| Backend URL in the bundle | `https://serve-final.onrender.com` | `https://serve-final.onrender.com` | `https://serve-final.onrender.com` |
| Other URLs in the bundle | — | — | Staff `https://serve-staff.vercel.app`, Admin `https://serve-admin-one.vercel.app` |
| Deep link / refresh | ❌ 404 | ❌ 404 | ❌ 404 |
| Code the deployment was built from | Fork `main` after PR #2, with `VITE_BASE_PATH=/` (local build reproduces `index-BflP-gXU.js` exactly) | Fork `main` with the `/staff/` base (reproduces `index-DbyZrNa8.js` exactly) | Not determined |

Per-deployment preview URLs (`serve-staff-<hash>-<team>.vercel.app`) are behind
Vercel Authentication and redirect to a Vercel login; test the production domains.

Runtime console and network behaviour inside a full browser session with real
accounts was not observed (no credentials were used); the cookie failure in
section 2.1 was reproduced directly in Chromium instead.

---

## 4. Backend investigation (Render)

| Check | Result |
| --- | --- |
| `GET /api/health` | 200 `{"status":"ok"}` (uptime 778 s when probed) |
| `GET /api/health/db` | 200, PostgreSQL reachable (≈11 ms) |
| CORS preflight from the three Vercel origins | 204, origin echoed, credentials allowed — `CORS_ORIGINS` is set correctly |
| `POST /api/auth/sign-in/email` with a non-existent account (from Staff and Admin origins) | 401 `INVALID_EMAIL_OR_PASSWORD` — origin accepted, credential check runs |
| `GET /api/auth/get-session` without a cookie | 200 `null` |
| `GET /api/auth/me` without a session | 401 `AUTH_REQUIRED` |
| `POST /api/auth/staff/sign-up` with an empty body | 422 field errors — the role-based auth routes are deployed |
| `POST /api/auth/sign-in/social` (Google) | 200, Google URL as in 2.2; state cookie `__Secure-serve.state; Secure; HttpOnly; SameSite=Lax` (production cookie settings are active) |
| Better Auth base URL | `https://serve-final.onrender.com` (from the redirect URI) |

Not accessible from outside: Render logs, the deployed commit, and the exact
environment variables. **Kruthika to check:** Render → service → *Events* shows the
deployed commit; *Logs* show start-up errors. The API behaviour above matches the
current backend code in both repositories.

---

## 5. Database investigation

Direct access to the production database was **not available**, so these points are
**not verified**:

- whether all 11 migrations are applied;
- whether the admin account exists in production and has a password;
- the approval status of staff accounts.

Indirect evidence: the database answers health checks, Better Auth can write its
sign-in state, and the credential check runs.

Read-only checks Kruthika can run against the production database (they print no
passwords or hashes):

```bash
# From backend/, with the production DATABASE_URL in the environment:
npx prisma migrate status
```

```sql
-- Applied migrations (expected: 11, the last 20261124090000_role_sign_in_methods)
SELECT migration_name, finished_at IS NOT NULL AS applied
FROM "_prisma_migrations" ORDER BY started_at;

-- Admins, and whether each has a password sign-in record
SELECT a.email, a."isActive", (acc.id IS NOT NULL) AS has_password
FROM "Admin" a
LEFT JOIN "AuthAccount" acc ON acc."userId" = a."authUserId" AND acc."providerId" = 'credential';

-- Staff, approval status, canteen and password record
SELECT s.email, s.status, (s."canteenId" IS NOT NULL) AS has_canteen, (acc.id IS NOT NULL) AS has_password
FROM "Staff" s
LEFT JOIN "AuthAccount" acc ON acc."userId" = s."authUserId" AND acc."providerId" = 'credential';
```

If no admin exists, one is created with the existing script (this writes to
production and, for an existing admin, replaces the password — run only with both
founders' agreement):

```bash
npm run admin:create --workspace backend -- --email <admin email> --name "<name>" --confirm-production
```

---

## 6. Better Auth and Google OAuth

| Item | Finding |
| --- | --- |
| Base URL (`BETTER_AUTH_URL`) | `https://serve-final.onrender.com` |
| Secret (`BETTER_AUTH_SECRET`) | Set (the server would refuse to start in production without it); value not inspected |
| Google client ID / secret | Set (Google sign-in URL is produced); values not exposed |
| Authorised redirect URI | **Missing** for `https://serve-final.onrender.com/api/auth/callback/google` |
| Trusted origins | Include the three Vercel origins (`CORS_ORIGINS` + app URLs) |
| Cookies | `__Secure-` prefix, `Secure`, `HttpOnly`, `SameSite=Lax` — correct for a same-site deployment, blocked in the current cross-site one |
| Role rules | Unchanged: students Google (`@srmap.edu.in`), staff and admins email + password, method checked on every request |

**Discrepancy to confirm:** the brief says admin provisioning is restricted to
`@srmap.edu.in`. The code deliberately allows any valid address for admins
(`backend/scripts/create-admin.ts`, `modules/auth/admin-bootstrap.ts`). Not changed.

---

## 7. Repository and deployment mismatches

- `pranathigit11/Serve-final` is a **fork** of `krutthiikaaa/Serve-final`.
- Kruthika's `main` (`b17ed78`) has three commits the fork lacks:
  - `vercel.json` rewrites for all three apps;
  - `VITE_BASE` support in the Admin and Staff Vite configs;
  - root `build:backend` / `start` scripts and explicit Express types in `web-apps.ts`.
- The fork's `main` (`b9d34d1`) has PR #2 (Admin `VITE_BASE_PATH`), which Kruthika's repository lacks.
- **Variable names differ:** `VITE_BASE` (Kruthika) and `VITE_BASE_PATH` (fork). A Vercel variable named for one repository does nothing in the other.
- **Vercel** Admin and Staff projects build the **fork** (bundle hashes match fork builds). The Student project's source was not determined.
- **Render's** commit was not visible from outside. Its behaviour matches the backend code, which is identical in both repositories apart from type annotations.
- **Recommendation:** after this PR, open a PR from the fork to Kruthika's repository (or the reverse) so both carry the same code, and agree on one variable name.

---

## 8. Files changed in this PR and why

| File | Change | Reason |
| --- | --- | --- |
| `apps/staff/vite.config.ts` | `base: command === 'build' ? env.VITE_BASE_PATH \|\| '/staff/' : '/'` | Fixes the blank Staff page on Vercel (same pattern as the Admin fix in PR #2). Default `/staff/` unchanged for the single-domain deployment |
| `apps/admin/vercel.json` | SPA rewrite to `/index.html` | Fixes refresh and deep links (identical to Kruthika's file) |
| `apps/staff/vercel.json` | Same | Same |
| `apps/student/web/vercel.json` | Same; Flutter copies it into `build/web` | Same |
| `docs/PRODUCTION_DEPLOYMENT_DEBUG_REPORT.md` | This report | — |

No authentication logic, roles, UI or backend code changed. The cookie problem is
solved by configuration (custom domain), not code.

---

## 9. Environment variables to change (names only)

**Render (backend):**

| Variable | New value |
| --- | --- |
| `BETTER_AUTH_URL` | `https://<api-domain>` |
| `CORS_ORIGINS` | The three new app origins, comma-separated |
| `STUDENT_APP_URL` | The new Student origin |
| `STAFF_DASHBOARD_URL` | The new Staff origin |
| `ADMIN_PORTAL_URL` | The new Admin origin |

Keep `TRUST_PROXY=1`. The Google client variables are unchanged.

**Vercel — Admin and Staff:**

| Variable | New value |
| --- | --- |
| `VITE_API_URL` | `https://<api-domain>` |
| `VITE_BASE_PATH` | `/` |

**Vercel — Student (Flutter build defines):**

| Define | New value |
| --- | --- |
| `API_URL` | `https://<api-domain>` |
| `STAFF_DASHBOARD_URL` | The new Staff origin |
| `ADMIN_PORTAL_URL` | The new Admin origin |

**Google Cloud OAuth client:**

- **Authorised redirect URI:** `https://<api-domain>/api/auth/callback/google`
- **Authorised JavaScript origin:** the new Student origin

---

## 10. Manual deployment steps (custom domain)

Example layout. Any subdomain names work, as long as all four share one registered domain:

| Service | Address |
| --- | --- |
| API | `api.<domain>` → Render |
| Student App | `<domain>` or `app.<domain>` → Vercel Student project |
| Staff Dashboard | `staff.<domain>` → Vercel Staff project |
| Admin Portal | `admin.<domain>` → Vercel Admin project |

1. **Get a domain** (both founders decide who owns it).
2. **Render:** service → *Settings* → *Custom Domains* → add `api.<domain>`; create the DNS record Render shows; wait for the certificate.
3. **Vercel:** in each project → *Settings* → *Domains* → add its subdomain; create the DNS records Vercel shows.
4. **Render environment:** update the variables in section 9 → save → redeploy. The server validates them at start-up (https, no localhost).
5. **Google Cloud Console** → *APIs & Services* → *Credentials* → the OAuth client → add the redirect URI and JavaScript origin from section 9 → save. Changes can take a few minutes.
6. **Vercel environment:** update `VITE_API_URL` and `VITE_BASE_PATH=/` (Admin, Staff) and the Student build defines → **redeploy** each project (Vite and Flutter bake these in at build time).
7. **Merge this PR** first, or point the Vercel projects at a branch containing it, so the Staff base-path fix and the rewrites are deployed.
8. **Database:** run the read-only checks in section 5; provision the admin only if missing, with both founders' agreement.
9. **Verify** with the checklist in section 13.

Until the custom domain is live, password and Google sign-in cannot work on the
current `*.vercel.app` / `onrender.com` addresses.

---

## 11. Tests executed (fix branch, 1 Dec 2026)

| Check | Result |
| --- | --- |
| Prisma schema validation | ✅ valid |
| Backend production build (`prisma generate` + `tsc`) | ✅ |
| Backend unit + integration tests (real PostgreSQL; includes auth, role sign-in, security, CORS/CSRF, realtime) | ✅ 613 / 613 (37 files) |
| Typecheck (all workspaces) | ✅ |
| ESLint (all workspaces) | ✅ |
| Prettier `format:check` | ✅ |
| Web unit tests: web-shared / staff / admin | ✅ 68 / 57 / 63 |
| Admin production build — default / `VITE_BASE_PATH=/` | ✅ assets at `/admin/assets/…` / `/assets/…` |
| Staff production build — default / `VITE_BASE_PATH=/` | ✅ assets at `/staff/assets/…` / `/assets/…` |
| Student Flutter web release build | ✅ `vercel.json` included in `build/web` |
| Playwright end-to-end: `auth`, `access-control`, `session` (real backend, Better Auth, browsers) | ✅ 24 / 24 |
| Production probes (sections 3–4) and Chromium cookie reproduction (2.1) | Done — read-only |

**Not verified:** sign-in on production with real accounts (it cannot work until
section 10 is done), the production database contents, Render logs, Socket.IO in
production (the session's network proxy does not carry WebSockets).

---

## 12. Remaining blockers

1. Custom domain purchase and DNS (founders).
2. Google OAuth redirect URI and origin (Google Cloud project owner).
3. Render environment variables and redeploy (Kruthika).
4. Vercel environment variables and redeploys (Pranathi).
5. Production database checks and, if needed, admin provisioning (Kruthika, with approval).
6. Repository sync between the fork and Kruthika's repository (both).
7. Confirm the admin email-domain rule (any address vs `@srmap.edu.in`).

---

## 13. Final deployment verification checklist

- [ ] `https://<api-domain>/api/health` and `/api/health/db` return 200.
- [ ] Each app's home page loads with no 404s in the browser's Network tab.
- [ ] Refreshing `/orders` (Staff), `/canteens` (Admin) and `/orders` (Student) loads the app, not a 404.
- [ ] Each bundle calls `https://<api-domain>` (Network tab).
- [ ] Admin: sign in with the provisioned account → dashboard loads; a reload keeps you signed in.
- [ ] Staff: request access → "awaiting approval"; admin approves → staff sign-in shows the dashboard; protected pages refused before approval.
- [ ] Staff page has no Google sign-in.
- [ ] Student: Google sign-in with an `@srmap.edu.in` account → registration/home; a personal Gmail account is refused.
- [ ] Wrong role is refused (a student cannot open staff or admin pages; staff cannot use admin APIs).
- [ ] Live update: confirm a DEMO payment as cashier → the order appears on the kitchen board and the student's screen updates without refresh.
- [ ] Password change works for a staff account.
- [ ] Browser DevTools → *Application* → *Cookies* for the API domain shows `__Secure-serve.session_token` after sign-in (no "blocked" warning in the Network tab).
