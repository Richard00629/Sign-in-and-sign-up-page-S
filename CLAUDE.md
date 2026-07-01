# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A small teaching example of session-based authentication in Node.js using Express, Passport (local strategy), bcrypt, and SQLite. It is intentionally minimal (no test suite, no linter, no build step) and is meant to be extended by students learning the sign-up/sign-in flow.

## Commands

```sh
npm install        # install dependencies
npm start           # node app.js — run the server
npm run dev         # nodemon app.js — run with auto-restart on file changes
```

The app listens on `PORT` env var, defaulting to 5000: http://localhost:5000

There are no tests, lint configs, or CI in this repo — do not assume `npm test`/`npm run lint` exist unless you add them yourself.

## Architecture

- **`app.js`** — entry point. Wires up Express, `express-ejs-layouts` (view engine `ejs`), `express-session`, Passport (`initialize`/`session`), and `connect-flash`. A global middleware copies `success_msg`/`error_msg`/`error` flash messages into `res.locals` so any view can read them without passing them explicitly. Mounts `routes/index.js` at `/` and `routes/users.js` at `/users`.
- **`config/passport.js`** — configures the Passport `LocalStrategy` to authenticate against the `email` field (not `username`). It opens `./account.db` directly via `sqlite3` (no ORM) and queries the `User` table. `serializeUser`/`deserializeUser` use the user's **email** as the session key, re-querying the DB on every request to rehydrate `req.user`.
- **`config/auth.js`** — two route guards used across `routes/`: `ensureAuthenticated` (redirects to `/users/login` if not logged in) and `forwardAuthenticated` (redirects logged-in users away from login/register/welcome pages to `/dashboard`).
- **`routes/index.js`** — public welcome page (`/`, gated by `forwardAuthenticated`) and `/dashboard` (gated by `ensureAuthenticated`, renders the logged-in user's name).
- **`routes/users.js`** — `POST /users/register`, `POST /users/login` (delegates to `passport.authenticate('local', ...)`), `GET /users/logout`, plus the login/register page renders. **The register handler's body is intentionally left as scaffolding** — field-validation checks and the SQLite `INSERT`/duplicate-email lookup are stubbed out as Chinese-language comments (e.g. `新增判斷：'欄位不可為空'` = "add check: fields must not be empty", `新增判斷：如果 email 存在` = "add check: if email already exists"). When asked to "finish"/"implement" registration, this is the file to fill in — follow the existing comment order (empty-field check → special-character check → password length > 6 → password confirmation match → create `User` table if needed → check for existing email → hash password with bcrypt and insert).
- **`views/`** — EJS templates rendered through the single `views/layout.ejs` (Bootstrap 4 + Font Awesome via CDN, no local static assets). `<%- body %>` is the injection point for `express-ejs-layouts`. `views/partials/messages.ejs` renders both Passport/express-validator-style `errors` arrays and the three flash-message locals; it's included in `login.ejs` and `register.ejs` via `<% include ./partials/messages %>`.

### Data storage

- Persistence is raw `sqlite3` against a single file, `./account.db` (created at runtime, gitignored — do not commit it). There is no migration system; the `User` table is expected to be created by the registration flow itself (see stub above), not by a separate setup script.
- `mongoose` is listed in `package.json` dependencies but is not imported anywhere in the codebase — it's a leftover and not part of the actual data path. Don't assume MongoDB is in use.

### Auth flow at a glance

1. `POST /users/register` → validate + bcrypt-hash password + insert into `User` table (currently unimplemented, see above).
2. `POST /users/login` → `passport-local` strategy looks up the user by `email`, compares bcrypt hash, and either logs in (session stores email) or fails with a flash message.
3. Protected routes (`/dashboard`) use `ensureAuthenticated`; auth pages (`/`, `/users/login`, `/users/register`) use `forwardAuthenticated` to bounce already-logged-in users to `/dashboard`.
