# Fawz legal (GitHub Pages)

Public privacy policy, terms, and marketing page for **[Fawz](https://github.com/M-Albasti/Fawz)** — Islamic companion app (iOS, Android, watch, car, desktop). Fawz works as a guest; the optional account only syncs the data you choose and can be deleted in-app.

## Live site

| Page | URL |
|------|-----|
| Home / marketing | https://m-albasti.github.io/fawz-legal/ |
| Privacy policy | https://m-albasti.github.io/fawz-legal/privacy-policy.html |
| Terms & Conditions (sign-up) | https://m-albasti.github.io/fawz-legal/terms.html |
| Delete account (no app required) | https://m-albasti.github.io/fawz-legal/delete-account.html |
| Support (App Store / Play) | https://m-albasti.github.io/fawz-legal/privacy-policy.html#contact |

## Store listings

Both apps are live. The marketing page and the privacy-policy contact section link to them.

| Store | URL |
|-------|-----|
| App Store (Apple ID `6822364335`) | https://apps.apple.com/app/id6822364335 |
| Google Play (`com.albasti.fawz`) | https://play.google.com/store/apps/details?id=com.albasti.fawz |

Referenced from the app via `src/constants/appLegal.ts`: `FAWZ_PRIVACY_POLICY_URL`, `FAWZ_TERMS_URL` (required by the optional-account sign-up) and `FAWZ_TERMS_VERSION`. **Settings → Privacy policy** opens the policy; **Settings → Contact us** uses the same channels listed under `#contact` on this page.

## Contents

- **`privacy-policy.html`** — English and Arabic policy (optional account, sync, Fajr wake-ups, diagnostics, providers, deletion); light/dark styling via `prefers-color-scheme`
- **`terms.html`** — English and Arabic Terms & Conditions accepted at sign-up
- **`delete-account.html`** — public account-deletion instructions (in-app + email); the URL for Play Data safety
- **`index.html`** — marketing page with the current feature list and store links
- **`fawz-brand.png`** — logo used by the marketing page

## Deployment

GitHub Pages is enabled on this repository:

- **Source:** branch `main`, folder `/` (root)
- **URL:** https://m-albasti.github.io/fawz-legal/

Push to `main` to update the live site (allow a few minutes for propagation).

## Editing

Legal pages are edited in the main app repo under `legal/` (privacy policy, terms, marketing page, README) and copied here before pushing to `main`. Keep both copies aligned. Bump `FAWZ_TERMS_VERSION` and the policy date when the text changes.

See also:

- [Fawz — docs/STORE_PUBLISHING.md](https://github.com/M-Albasti/Fawz/blob/develop/docs/STORE_PUBLISHING.md) (mobile stores)
- [Fawz — docs/DESKTOP_PUBLISHING.md](https://github.com/M-Albasti/Fawz/blob/develop/docs/DESKTOP_PUBLISHING.md) (desktop)

## Operator

Mahmoud Al-Basti · Fawz app · `com.albasti.fawz` (mobile) · `com.fawz.desktop` (desktop)
