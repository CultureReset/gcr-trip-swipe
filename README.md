# gcr-trip-swipe

**What it is.** The Trip Swipe web app for Gulf Coast Radar (GCR), the public visitor guide for the Alabama Gulf Coast (Gulf Shores and Orange Beach). It is a React 19 + Vite single-page app built as an installable PWA and meant for Vercel. **What it does.** A visitor swipes through local businesses as cards (like or skip, super-like), saves them, builds an AI-made itinerary from the saves, and can plan with a group. **Status: partial / front-end only.** The code is complete enough to build, but all data comes from a separate API (`cybercheck-api-database` on Vercel by default). It has no tests, despite the old README saying there are some. Two files are dead code (see Gaps).

## Where it fits

It is a GCR visitor surface in the A NEXT GENT product line. It reads the same business "entities" as the rest of GCR (the public guide) and writes visitor data (saves, swipes, groups, photos, SMS opt-in) to the CyberCheck-hosted API. It does not touch the box, approvals or Jarvis. A near-identical copy exists in `gcr-tripswipe`, and the swipe flows may have moved to `gcr-unified`; this repo does not prove either.

## How it works

1. `src/main.jsx` wraps `App` in `AppProvider` (`src/context/AppContext.jsx`). `src/App.jsx` sets up React Router. `RequireAuth` redirects to `/auth` unless a `gcr_access_token` is in localStorage. A global `gcr:unauthorized` event (fired on any HTTP 401) logs the user out. Every route change posts a page-view to `/api/gcr/track` with a session id, device type and any `utm_*` values (source `tripswipe`).
2. Sign-in (`pages/Auth.jsx`) calls `/api/tourist-auth/*`: signup, signin, verify (email code), resend, phone and phone-verify (SMS code), forgot-password; `pages/Reset.jsx` finishes a reset. Tokens go in localStorage (`gcr_access_token`, `gcr_refresh_token`, `gcr_user_id` and others). `AppContext` also accepts a token posted by a parent page through `postMessage` (`gcr-auth`), so the app can run inside an iframe of the GCR site.
3. First-run questions (`pages/Setup.jsx`) come from `/api/tourist/setup-questions`; answers are saved to `/api/tourist/profile`.
4. `services/gcrApi.js` `fetchBusinesses()` loads `/api/gcr/entities`, drops test entities and `-1` duplicates, and `toCard()` maps each entity to a swipe card with a category (`stay`, `food`, `nightlife`, `shopping`, `activities`, chosen by keyword in `mapCategory`). It also reads the admin Trip Swipe settings, promo cards and sponsored entries (`/api/admin/tripswipe/*`), the "live now" feed, and the tourist's learned preferences to re-rank cards (`scoreCard`, `personalizeAndSort`).
5. `pages/Swipe.jsx` (the largest page) shows cards with `components/SwipeCard.jsx` (`react-tinder-card`). Swipes are queued and flushed in batches to `/api/tourist/swipes`; seen slugs go to `/api/tourist/seen`; saves and super-likes go to `/api/tourist/saves`. It can show a text-message opt-in popup (config from `/api/admin/sms-config`, submit to `/api/tourist/sms-optin`).
6. `pages/BusinessDetail.jsx` shows a full business page (entity, community photos, rental children, a swipe-item action). `pages/MyList.jsx` lists saves.
7. `pages/Building.jsx` calls `POST /api/tourist/build-itinerary` (server-side AI) and shows progress steps; if signed out it builds a trivial local plan instead. `pages/Itinerary.jsx` shows the days and can email it (`/api/tourist/itinerary/email`).
8. Groups: `pages/Groups.jsx` (list, create, join), `Group.jsx` (one group, create invite link) and `Invite.jsx` (`/join?token`, accept) use `/api/tourist/groups*`. `Profile.jsx` shows groups and photos; `ReviewUpload.jsx` (`/review/:slug`) uploads a photo to `/api/tourist/photos`.
9. `services/locationService.js` can send the visitor's GPS to `/api/tourist/location` every 30 seconds and read geofence triggers (SMS "will be handled in the next phase"), if the visitor turns on location sharing.

## What's inside

| Path | Contents |
|---|---|
| `index.html`, `vite.config.js` | Page shell and Vite config with `vite-plugin-pwa` (name "Gulf Coast Radar - Trip Swipe", standalone, portrait). |
| `vercel.json` | One rewrite: every path goes to `/index.html` (SPA). |
| `package.json`, `package-lock.json` | Scripts `dev`, `build`, `lint`, `preview`, plus `test` scripts that call Playwright. An `overrides` block makes `react-tinder-card` use the app's React and react-spring (added 2026-11-28). |
| `public/` | PWA icons (192, 512, apple-touch) and SVG favicon and icon sprites (6 files). |
| `src/config.js` | `API_BASE` (env `VITE_API_BASE`, default the CyberCheck API on Vercel), `SUPABASE_URL`, `SUPABASE_KEY`. |
| `src/context/AppContext.jsx` | App state: tourist profile, saves, super-likes, itinerary, seen list, location; API helpers `apiGet`, `apiSend`, `authFetch`. |
| `src/services/` | `gcrApi.js` (entities and card mapping), `locationService.js` (GPS tracking), `supabaseAuth.js` (unused). |
| `src/pages/` | 17 route pages (JSX with matching CSS): Landing, Auth, Reset, Invite, Setup, Home, Swipe, BusinessDetail, MyList, Building, Itinerary, Profile, Groups, Group, ReviewUpload, Privacy, Terms. Also `DirectoryHome.html` and `DirectoryProfile.html`, which are static restaurant-directory pages. |
| `src/components/` | `BottomNav`, `InstallBanner` (add-to-home-screen prompt), `LocationPicker` (uses `/api/gcr/locations/autocomplete`), `SwipeCard`, `ViewSwitcher`. |
| `src/data/mockBusinesses.js` | Category list (used by Home and Swipe) and sample businesses. |
| `src/styles/`, `src/*.css`, `src/assets/` | Styles and Vite starter images. |

## Run / deploy

- `npm install`, `npm run dev` (Vite dev server), `npm run build`, `npm run preview`, `npm run lint`.
- Deploy: Vercel (the canonical URL in `index.html` is `gcr-trip-swipe.vercel.app`). The latest commit exists to make `npm install` resolve on Vercel.
- Env vars: `VITE_API_BASE`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_KEY`.
- `npm test` runs `playwright test`, but there is no Playwright config or test folder in the repo, so it has nothing to run. Not built or run here.

## Last month

- 2026-11-11: "docs: add a clear README of what this repo is and how it works".
- 2026-11-28: "fix: let react-tinder-card use the app's React 19 and react-spring 10 so npm install resolves (#1)". Changes only `package.json` (an `overrides` block) and the lock file. A separate branch `fix/vercel-install-peer-conflict` has the same change.
- Other branch: `claude/repo-code-analysis-y4n1k7` (last commit 2026-10-02, adds an `.npmrc` and a README). Not merged.

## Gaps and risks

- `src/services/supabaseAuth.js` imports `@supabase/supabase-js`, which is not in `package.json`, and nothing imports the file. It would fail if used; the app actually signs in through the `/api/tourist-auth` endpoints.
- `DirectoryHome.html` and `DirectoryProfile.html` (about 80 KB) are not referenced by any code; they link to `css/` and `logo/` files that are not in this repo.
- No tests, despite the Playwright scripts.
- The default API URL is hard-coded in `src/config.js` and again in `src/App.jsx`.
- Access and refresh tokens are kept in localStorage. Visitor GPS can be sent every 30 seconds when sharing is on.
- `Swipe.jsx` and `BusinessDetail.jsx` are very large single files (788 and 1,043 lines).
- Duplicated by `gcr-tripswipe` (per the previous README).
- No secrets found in the committed files; Supabase keys are read from env.
