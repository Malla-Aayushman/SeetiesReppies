# SetReps — System Guide for Developers and AI Assistants

## What this project is

SetReps is a small, server-rendered-by-files (not by a PHP framework) workout
logging and progress-tracking web application. The interface is plain HTML,
CSS, and browser JavaScript. PHP provides JSON endpoints, PHP-session
authentication, and MySQL persistence.

The main workflow is:

1. A user registers or logs in.
2. The browser checks the PHP session and loads that account's profile,
   exercises, and workout sessions.
3. The user logs sets for an exercise, reviews history, and views calculated
   progress and training insights.
4. Changes are cached in browser `localStorage` and synchronized to MySQL.

This guide is intended to give future developers and AI coding assistants
enough context to make safe, consistent changes. Treat the existing code as
the source of truth if behavior and this guide ever disagree, and update this
guide when system behavior or contracts change.

## Technology and runtime

- **Frontend:** HTML, CSS, vanilla JavaScript; no frontend framework or
  bundler.
- **Backend:** PHP with PDO and native PHP sessions.
- **Database:** MySQL/MariaDB using InnoDB and `utf8mb4`.
- **Local development target:** XAMPP on Windows (Apache + MySQL).
- **External asset:** Google Fonts are loaded by the HTML pages; the app does
  not require a JavaScript package install or build step.

There is no Composer manifest, npm manifest, or automated test suite in the
repository at present.

## Run locally with XAMPP

1. Place the project folder under XAMPP's web root, for example
   `C:\xampp\htdocs\SetReps`.
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Open `http://localhost/SetReps/` in a browser. The app's entry page is
   `SetReps.html`; if directory indexing is disabled, open
   `http://localhost/SetReps/login.php` directly.
4. Create an account at `register.php`, then log in and use the app.

`db.php` currently uses `localhost`, MySQL user `root`, an empty password, and
database name `setreps`. On the first API request it creates the database and
the three tables if needed. These are local-development defaults, not
production-ready configuration. `setreps.sql` is an alternative schema file
that can be imported with phpMyAdmin or the MySQL CLI.

## Repository map

| Path | Responsibility |
| --- | --- |
| `SetReps.html` | Main single-page app structure and all dashboard, group, log, progress, insights, and profile views. |
| `app.js` | Main client application: store/cache, API synchronization, rendering, workout interactions, charts, calculations, and app initialization. |
| `styles.css` | Main app layout, theme, and responsive styling. |
| `login.php` | Login page shell; redirects already-authenticated users to the app. |
| `register.php` | Registration page shell; redirects already-authenticated users to the app. |
| `auth.js` | Shared login/registration form validation and JSON requests. |
| `auth.css` | Authentication-page styling. |
| `auth.php` | Shared PHP session, JSON, request-body, user/profile mapping, and login-guard helpers. |
| `db.php` | PDO connection, local DB settings, database creation, and schema bootstrap. |
| `api/session.php` | Reports whether the browser's PHP session is authenticated and returns the current user. |
| `api/login.php` | Authenticates credentials and starts a PHP session. |
| `api/register.php` | Creates an account and starts a PHP session. |
| `api/logout.php` | Destroys the current PHP session. |
| `api/data.php` | Loads or replaces the authenticated user's full profile/exercise/session store. |
| `api/profile.php` | Separate profile read/update endpoint. |
| `api/account.php` | Updates the account username and/or password. |
| `setreps.sql` | Manually importable MySQL schema, matching the schema bootstrapped in `db.php`. |
| `diagram.png` | Existing project diagram asset; consult it as supplementary documentation if useful. |
| `AppValidations.txt` | Existing validation notes; it is not an executable test suite. |

Keep the page IDs/classes used by `app.js` in sync with `SetReps.html` when
changing UI structure. The app script attaches many listeners immediately
during page load and expects those elements to exist.

## User-facing features

- **Home/dashboard:** training streak, lifetime and recent session counts,
  latest personal record, and eight muscle-group shortcuts.
- **Muscle groups:** Chest, Back, Shoulders, Legs, Biceps, Triceps, Core, and
  Glutes. Users can add suggested or custom exercises and remove exercises;
  removing an exercise does not remove its logged session history.
- **Workout log:** choose an exercise and date, enter multiple weight/reps
  sets, use suggested weight/repetition overlays, see the previous workout,
  save a session, and edit an existing session from its history.
- **Progress:** per-exercise first/best estimated one-rep max, change since
  first logged, a chart, and comparison between two dates.
- **Insights:** training-volume chart by muscle group and time range, plus
  generated PR, plateau, volume-trend, training-day, and streak observations.
- **Profile:** bodyweight, height, age, sex, and preferred units.
- **Account menu:** edit account name/password or log out.

## Client store and persistence

The canonical client store shape in `app.js` is:

```json
{
  "profile": {
    "weight": null,
    "height": null,
    "age": null,
    "sex": "m",
    "units": "kg"
  },
  "exercises": [
    { "name": "Bench press", "muscleGroup": "chest", "isCustom": true }
  ],
  "sessions": [
    {
      "id": "client-generated-id",
      "exercise": "Bench press",
      "date": "YYYY-MM-DD",
      "sets": [{ "weight": 80, "reps": 8 }]
    }
  ]
}
```

- The browser cache key is `ironledger_v3`. The client can migrate the older
  `ironledger_v1` and `ironledger_v2` cache formats.
- `save()` writes to `localStorage` immediately, then debounces a full-store
  POST to `api/data.php` by 250 ms after the initial server load.
- On initialization, `app.js` checks `api/session.php`, redirects
  unauthenticated users to `login.php`, then loads `api/data.php`.
- If an account has no exercises or sessions, the app may offer to import the
  browser's cached workouts. The server account profile takes precedence on
  import.
- If the data request fails, the client attempts to use its local cache and
  disables database synchronization for that run.
- The app posts the whole store rather than incremental record changes.
  `api/data.php` deletes and reinserts that user's exercises and sessions
  during synchronization. Preserve account scoping and understand the
  full-replacement behavior before changing this endpoint or its callers.

## Database model

All application data is partitioned by `users.id`.

- **`users`** — unique username, password hash, optional body metrics,
  `sex` (`m`/`f`), `units` (`kg`/`lb`), and creation timestamp.
- **`exercises`** — an exercise name and muscle group owned by a user; unique
  per user/name. Deleting the user cascades to its exercises.
- **`sessions`** — one exercise's sets for a date, owned by a user. The
  `sets_json` field stores an array of `{weight, reps}` objects. A unique key
  enforces one record per user/exercise/date. Deleting the user cascades to
  its sessions.

The session `date` is stored as `YYYY-MM-DD` text (`CHAR(10)`). User-owned
tables have foreign keys with `ON DELETE CASCADE`.

## HTTP/API contracts

All paths below are relative to the project root. JSON request bodies should
be sent with `Content-Type: application/json`. Authenticated endpoints use
the browser's PHP session cookie; the frontend uses same-origin `fetch()`.
Unauthenticated protected endpoints return HTTP 401 with an `error` message.

| Endpoint | Method | Purpose and response |
| --- | --- | --- |
| `api/session.php` | GET | `{ "logged_in": false }`, or `{ "logged_in": true, "user": { "id", "username", "profile" } }`. |
| `api/register.php` | POST | Body `{ "username", "password" }`; creates an account, logs it in, and returns `{ "ok": true, "user": ... }`. |
| `api/login.php` | POST | Body `{ "username", "password" }`; starts a session and returns `{ "ok": true, "user": ... }`. |
| `api/logout.php` | POST | Destroys the session; returns `{ "ok": true }`. |
| `api/data.php` | GET | Returns `{ "ok": true, "store": { "profile", "exercises", "sessions" } }` for the current user. |
| `api/data.php` | POST | Replaces the current user's profile, exercises, and sessions from the submitted store; returns `{ "ok": true }`. |
| `api/profile.php` | GET | Returns `{ "ok": true, "profile": ... }`. |
| `api/profile.php` | POST | Updates profile fields; accepts the fields directly or inside `{ "profile": ... }`. |
| `api/account.php` | POST | Accepts optional `name` and `password`; a blank/omitted password leaves it unchanged. Returns the updated user. |

Password hashes are generated with PHP `password_hash()` and verified with
`password_verify()`. Database queries use PDO prepared statements. Shared
request/response and auth helpers belong in `auth.php`; use `require_login()`
for protected API routes.

## Calculations and conventions

- Estimated one-rep max is the Epley formula: `weight * (1 + reps / 30)`;
  when reps are 1 or fewer, the entered weight is used.
- Session volume is `sum(weight * reps)` across sets.
- Session top weight is the maximum set weight.
- The dashboard's streak counts consecutive dates with at least one session,
  including today or yesterday as the start.
- Weight and profile display units are controlled by `profile.units`.
- Exercise IDs for groups are string keys such as `chest` and `glutes`.
- A session is identified client-side by its ID, but the database uniqueness
  rule is user + exercise + date. Keep these constraints aligned when
  changing session save/edit behavior.

## Guidance for AI-assisted changes

1. Read the relevant current code before editing; this document describes
   intent and architecture, not every implementation detail.
2. Keep changes consistent with the existing no-framework, no-build-step
   stack unless a new stack is explicitly requested.
3. Preserve the store shape and API response contracts, or update every
   affected client, endpoint, schema, and this README together.
4. Every private read or write must be scoped to the authenticated user.
   Do not trust a client-supplied user ID; derive ownership from
   `require_login()`.
5. Keep database SQL parameterized. Validate and normalize inputs at the
   server boundary even when the browser also validates them.
6. Avoid silently swallowing errors in new code. The current debounced
   full-store sync does not surface server errors to the user; account for
   this limitation if working on reliability or persistence.
7. When changing schema, update both `db.php`'s automatic bootstrap and
   `setreps.sql`. Consider existing installations: `CREATE TABLE IF NOT
   EXISTS` does not migrate an already-created table.
8. When changing markup, check the selectors and event handlers in `app.js`.
   When changing storage or calculations, check dashboard, history, progress,
   charts, and insights for consistent behavior.
9. Authentication validation currently differs between client and server.
   `auth.js` restricts registration usernames to 4–20 letters/underscores,
   while `api/register.php` accepts 3–60 letters, digits, underscores,
   periods, or spaces (matching the database's 60-character column).
   Coordinate both sides if changing these rules. The registration form's
   repeated-password check is client-side; the API accepts username/password.
10. The Profile view's save button currently assigns profile values directly
    and calls `save()`. There is also a `saveProfile()` function with range
    checks, but the button does not call it. Do not assume those checks are
    enforced in this UI path; preserve or deliberately fix this behavior when
    working on profile validation.
11. No automated tests are currently defined. For a code change, use the
    narrowest available checks (for example PHP syntax checks for edited PHP,
    JavaScript syntax checks for edited JS, and browser/API smoke checks when
    practical) and state clearly what was or was not verified.

## Maintenance notes

- Do not store credentials or production secrets in source files. The
  database credentials in `db.php` are XAMPP-only defaults; move configuration
  to environment/configuration outside the web root before deploying.
- The current SQL sync endpoint replaces the full exercise/session collection
  and is not wrapped in a transaction. Changes to reliability, concurrency,
  or partial updates should address this deliberately rather than assuming
  per-record writes.
- Avoid introducing dependencies solely for small frontend/backend changes.
- Keep user-visible messages and styles consistent with the existing dark
  gym-themed interface.