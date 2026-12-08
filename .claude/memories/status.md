# Status

- Moved from Laravel 11 to **Laravel 13.44** (PHP ^8.4.1, Pest 4) on 2026-11-27 (PR #19).
- PR #20 (merged, `ed78348`) fixed:
  - SQL injection in `/api/search`: `f[]` is now bound in `JSON_CONTAINS(services, ?, '$.services')`, inputs are
    validated, and only verified centres are returned;
  - access control: a new `admin` middleware alias (`App\Http\Middleware\EnsureAdmin`, registered in
    `bootstrap/app.php`), plus ownership checks on centres, reviews and profiles;
  - XSS in `map.blade.php` (an `esc()` helper on every innerHTML field);
  - services are stored with `json_encode`, values limited to `RecyclingCenter::SERVICES`; the radius comes from
    `config('services.search_radius')`.
- Tests need a `.env` (without one they only show warnings): 60 passed, 2 skipped with a temporary one. The sqlite
  test DB has a `JSON_CONTAINS` stand-in.
- **Still open (left on purpose):** `GoogleController` redirects to a route named `home` that doesn't exist (it is
  `welcome`), so Google login ends on the login page; some views call `env()`, which breaks after `config:cache`.
- **Rules:** keep every new filter bound, never `whereRaw` with pasted values; new admin pages go under
  `Route::middleware('admin')`.
- Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
