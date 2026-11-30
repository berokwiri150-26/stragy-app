# Stragy — What Changed & Why

A careful record of what was different after the **admin portal groundwork**
session (frontend only, 2026-09-23). This document explains each change, why it
was made, and how the pieces fit together — not just a list of files.

---

## 1. The big picture: before vs after

**Before** — the whole app lived in one component. `src/main.jsx` rendered a
single `App` (vehicles, routes, notes, an inline login box) on one page. There
was no routing, no dedicated login page, and no way to split screens.

**After** — the app is a small set of pages mounted by a router:

| Route       | What renders                                     | Access |
|-------------|--------------------------------------------------|--------|
| `/`         | Redirects to `/login`                            | public |
| `/login`    | **Welcome/sign-in page** (black & red)           | public |
| `/signup`   | Placeholder page (real flow later)              | public |
| `/home`     | Your original single-page app — kept intact     | public |
| `/admin`    | Admin **Overview** (stats)                      | 🔒     |
| `/admin/users` | Admin **Users** (superuser + ban toggles)     | 🔒     |
| `/admin/clans` | Admin **Clans** (list + delete)               | 🔒     |
| `/admin/moderation` | Admin **Moderation** (reported content)   | 🔒     |
| `/admin/settings` | Admin **Settings** (system toggles)        | 🔒     |

`🔒` = protected: no session → bounced to `/login`.

---

## 2. What changed and why

### 2.1 Routing — `src/main.jsx` (rewritten)
The entry file no longer renders one component. It now mounts
`BrowserRouter` + `Routes` and maps every URL above to a page. This is what
makes “data on separate pages with a login first” possible. `App.jsx` was **not**
rewritten — it is simply served at `/home` so nothing you built is lost.
Nested routes under `/admin` render inside the admin shell via `Outlet`.

### 2.2 Login page — `src/Pages/Auth/login.jsx` (rebuilt)
The old `login.jsx` was already broken (imports to `..context/AuthContext` with
wrong capitalization, a missing `components/Button`, and a `status = 401`
assignment bug). It was rebuilt as a proper welcome page: hero panel with the
StrAgy wordmark + tagline, a sign-in card, inline error messages, and a busy
state. On submit it calls the new HTTP client
(`api.post('/api/auth/login', …)`), saves `token` + `user` to localStorage,
and navigates to `/admin`. Already signed in? It sends you straight to `/admin`.

### 2.3 Session guard — `src/Routes/ProtectedRoute.jsx` (new)
A tiny wrapper that reads `stragy_token` + `stragy_user` from localStorage. No
valid session → render `<Navigate to="/login" replace />`. It wraps the whole
`/admin` section in `main.jsx`, so every admin URL is protected in one place.

### 2.4 Admin shell — `src/Pages/AdminPortal/aportal.jsx` (rebuilt)
The admin portal is now a **shell**: dark sidebar (brand, section nav, “View
site” link) + a top bar (page title, user avatar/name, sign out). The actual
section content is rendered by `<Outlet />`, so the shell is defined once and
pages slot into it per route. Its styles live in `aportal.css` (black & red).

### 2.5 Admin pages — `src/Pages/AdminPortal/pages/` (new)
Five small pages, each with its own job. `common.jsx` holds the shared bits
(search input, loader, error banner, empty state, stat card, toast) so pages
stay small and consistent:
- `Overview.jsx` — stats cards from `getAdminStats()`.
- `Users.jsx` — table with search + superuser/ban toggles.
- `Clans.jsx` — table with search + delete.
- `Moderation.jsx` — reported-content queue + remove.
- `Settings.jsx` — system toggles (maintenance, signups, email verification).

### 2.6 HTTP client — `src/Services/api.jsx` (filled in; was empty)
One place for every screen’s `fetch` needs: exports `TOKEN_KEY` / `USER_KEY`
(`stragy_token` / `stragy_user` — the same keys the old app already used),
defines `API_BASE` from `VITE_API_BASE`, and exposes an axios-shaped surface
(`get / post / patch / put / delete`) that returns `{ data, status }`. It also
has a lightweight interceptor registry (`interceptors.request.use`, …
`interceptors.response.use`, `interceptors.response.error`) and turns fetch
failures into a `NetworkError` with `isNetworkError = true` so callers can tell
“server unreachable” apart from “server rejected the request”.

### 2.7 Admin service — `src/Services/Admin.jsx` (one-line fix)
Your service was already rewritten to call real endpoints. The only change was
the import: `'./api.js'` → `'./api.jsx'` so it resolves to the file that
exists. Its fallback ladder is unchanged: admin endpoint → public endpoint →
simulated data.

### 2.8 Signup — `src/Pages/Auth/SignupPlaceholder.jsx` (new)
The login page links to `/signup`. Rather than import the old (broken)
`signup.jsx`, a tiny placeholder page stands in until the real flow is built.
The old `signup.jsx` still exists on disk but is **no longer imported**, so it
can’t break the build.

---

## 3. Files created vs changed (summary)

| Status | File |
|--------|------|
| 🔹 New  | `src/Routes/ProtectedRoute.jsx` |
| 🔹 New  | `src/Pages/AdminPortal/pages/common.jsx` |
| 🔹 New  | `src/Pages/AdminPortal/pages/{Overview,Users,Clans,Moderation,Settings}.jsx` |
| 🔹 New  | `src/Pages/Auth/SignupPlaceholder.jsx` |
| 🔹 New  | `CHANGES.md` |
| ✏️ Edit | `src/main.jsx` — router added |
| ✏️ Edit | `src/Pages/Auth/login.jsx` — rebuilt as welcome page |
| ✏️ Edit | `src/Pages/AdminPortal/aportal.jsx` — rebuilt as shell |
| ✏️ Edit | `src/Pages/AdminPortal/aportal.css` — filled with black & red theme |
| ✏️ Edit | `src/Styles/global.css` — filled with login styles |
| ✏️ Edit | `src/Services/api.jsx` — filled with HTTP client |
| ✏️ Edit | `src/Services/Admin.jsx` — one-line import fix |
| ✏️ Edit | `package.json` / lockfile — added `react-router-dom` |

## 4. intentionally NOT touched

- `App.jsx` and all `components/*` (still served at `/home`)
- `Clans/Posts/Records/Discover/Profile` pages (still stubs or in-progress)
- `Context/AuthContext.jsx` and the old `signup.jsx` (broken, now unreferenced)
- All `Services/*` stubs other than `Admin.jsx` / `api.jsx`
- **Everything backend** — this session was frontend only

## 5. Validation performed

- `npm run build` → Vite build passes (47 modules)
- `npx eslint` → clean on all new/changed files
- `npm run dev` → serves HTTP 200

## 6. Known limitations / next steps

1. **Backend admin endpoints don’t exist yet.** `Admin.jsx` tries `/api/admin/*`,
   falls back to public endpoints, then simulated data. Some pages (e.g. Clans)
   may show error/empty states until those routes exist. Building them is a
   backend-day task.
2. **Role-based gating is future work.** The guard checks “signed in or not”.
   Restricting `/admin` to `role === 'admin'` is a one-liner once the backend
   returns a `role` field.
3. **Sign-up is a placeholder**; the real flow is a follow-up.

## 7. Run it

```bash
# terminal 1 — backend (needed for a live sign-in)
cd stragy/app && pipenv run flask run

# terminal 2 — frontend
cd client/stragyfront && npm run dev
```

Open http://localhost:5173 → land on `/login` → sign in → get redirected to
`/admin`. Sign out returns you to `/login`.
