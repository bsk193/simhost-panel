# SimHost patches to upstream Pelican

This file is the registry of every change SimHost has made to the
upstream Pelican source. **Re-check each entry after every upstream
merge** — that's the whole point of having this list.

Search the repo for `// SIMHOST` (PHP/JS) or `/* SIMHOST */` (CSS) to
find inline edits.

---

## Inline source edits (re-check on every upstream merge)

These touch upstream files directly. Each one carries a `// SIMHOST`
marker comment so you can grep for them.

- `lang/en/admin/dashboard.php` — replaced 4 "Pelican" brand strings
  with "SimHost" wording. Re-check this file when upstream changes the
  admin dashboard copy. Easiest update: re-pull upstream, then re-apply
  the same find-and-replace.

- `app/Providers/Filament/PanelProvider.php` — two SimHost-specific
  additions at the bottom of `panel()`:
  1. **`->colors([...])`** — sets `primary` and `danger` to SimVendor
     red (`#ED2C2C` ≈ HSL 0 84% 55%), `warning` to brand gold
     (`#EEB32B` ≈ HSL 42 85% 55%), `gray` to Zinc. **Filament v5
     compiles palettes from these at build time** — this is the only
     way to brand Filament's existing utility classes. The earlier
     CSS-only approach didn't work because the classes are already
     compiled. Re-add these if upstream refactors `PanelProvider`.
  2. **`->renderHook(PanelsRenderHook::HEAD_END, ...)`** — injects
     `resources/css/simhost-overlay.css` into all three panels (admin,
     app, server). Used for the gold-glow utility and any future
     custom-styled elements; the main palette comes from `->colors()`
     above, not this file.

---

## Override / new files (no merge conflict risk)

These files have no upstream counterpart that we modify — they're
either net-new or use Laravel/Filament's standard override mechanism
(`resources/views/vendor/...`, `lang/<locale>/...`). Merge conflicts
should never happen on these.

- `resources/css/simhost-overlay.css` — **trimmed-down** overlay that
  now only carries: the brand HSL token aliases (for reference) and
  the `.simhost-glow` utility (matches the storefront's card-glow
  effect). Loaded by the Filament render hook in `PanelProvider.php`.
  Vite auto-discovers it via `globSync('resources/css/**/*.css')`. The
  main palette is set in `PanelProvider->colors([])` because Filament
  v5's compiled utility classes don't respect runtime CSS variable
  overrides.

- `docker-compose.yml` + `.env.compose.example` — **production config.**
  Panel + MariaDB + Redis bound to `127.0.0.1:8181`, designed to run
  on the user's existing HestiaCP VPS behind HestiaCP's nginx proxy.
  Env vars set `SKIP_CADDY=true` + `BEHIND_PROXY=true` so the panel
  image's built-in Caddy stays out of HestiaCP's way on ports 80/443.
  See `docs/pelican-deploy.md` in the storefront repo for the full
  install walkthrough.

- `railway.toml` — alternative path: Railway service config that builds
  from `Dockerfile.dev` and health-checks `/up`. Not the production
  path — kept for failover or future migration. If you ever switch to
  Railway, add MySQL + Redis services and a `/pelican-data` volume in
  the dashboard, then set the env vars listed in `docs/pelican-deploy.md`
  §8.

---

## Brand assets (drop-in replacements in `public/`)

The actual SimHost favicon, logos, and OG image still need to be
authored. Until they exist, Pelican's defaults render. Replacements go
at:

```
public/favicon.ico
public/pelican.svg               (or rename to public/simhost.svg + update refs)
public/assets/logo.svg
public/assets/logo-light.svg
public/assets/logo-mark.svg
public/assets/og-image.png       1200×630
```

When you drop these in, **also** update `APP_LOGO` / `APP_FAVICON` in
`.env` if you renamed any paths. The Filament `PanelProvider` reads
`config('app.logo')` and `config('app.favicon')`.

---

## Brand config in `.env`

Already set in `.env.example`:

```env
APP_NAME=SimHost
APP_URL=https://panel.simhost.com
MAIL_FROM_NAME="SimHost"
MAIL_FROM_ADDRESS=no-reply@simhost.com
```

`APP_NAME` flows automatically into the default Laravel email layout
("© Year SimHost"), the panel `<title>`, and most copy that uses
`config('app.name')`.

---

## Future work (not blocking, log here so it doesn't get lost)

- **Branded email templates.** Run `php artisan vendor:publish --tag=laravel-mail`
  + `--tag=laravel-notifications` to materialize editable copies under
  `resources/views/vendor/mail/` and `resources/views/vendor/notifications/`,
  then drop the SimHost logo into `header.blade.php` and re-color the
  button styles. Default templates already render `APP_NAME`, so this
  is purely cosmetic.

- **Real brand assets.** See "Brand assets" section above.

- **More inline string edits.** Walk the panel UI hunting for the word
  "Pelican" and add overrides as needed. Each hit either has a lang
  key (override in the matching `lang/en/*.php` file with a `// SIMHOST`
  marker) or is hardcoded in a Blade — for hardcoded strings, prefer
  filing an upstream issue to make the string translatable, falling
  back to a `resources/views/vendor/<package>/...` override only if
  upstream rejects the change.
