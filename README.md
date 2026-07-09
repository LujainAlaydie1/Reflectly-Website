# Reflectly website

Four self-contained, bilingual (Arabic/English) static pages. Arabic is the
default language, with an EN/عربي toggle in the nav.

- `index.html` — landing page
- `terms.html` — Terms of Use
- `privacy.html` — Privacy Policy
- `support.html` — Support / FAQ

## Deploy to Vercel via GitHub

1. `git init && git add . && git commit -m "Reflectly website"`, push to a new GitHub repo.
2. In Vercel: **Add New Project** → import that repo. No build command needed.
3. Add a subdomain (e.g. `reflectly.lsquared.sa`) under **Settings → Domains**.
4. `vercel.json` enables clean URLs (`/terms` instead of `/terms.html`).

## Important note

The App Store listing is at apps.apple.com/us/app/reflectlymood/id6761758994
(note: there's also an unrelated, already-published app also named
"Reflectly" from a different company — worth being aware of if you ever
need to disambiguate in App Store search or marketing).

## Content notes

Reflectly is fully on-device (SwiftData, no Firebase, no account, no
network calls at all) — the Privacy Policy reflects that honestly: there is
essentially nothing to collect. Translations were written directly in
Arabic, not machine-translated.
