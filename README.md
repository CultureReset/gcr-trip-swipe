# gcr-trip-swipe

Gulf Coast Radar's swipe app from May 2026: swipe through local businesses like cards, save the ones you like, and plan a trip with a group.

React + Vite, deployed on Vercel as a single-page app. The swipe picks and group trips now live in [`gcr-unified`](https://github.com/CultureReset/gcr-unified). Nothing runs from this repo.

## How it works

- `SwipeCard` (built on `react-tinder-card` and `react-spring`) shows one business at a time; swiping saves or skips it.
- Pages: Home, BusinessDetail, Building, Groups and Group, and Auth. `BottomNav` and `ViewSwitcher` move between swipe and directory views, and `LocationPicker` sets the area.
- `src/config.js` points at the API; `src/data/mockBusinesses.js` holds sample data for working offline.
- `InstallBanner` offers to install it as a home-screen app.

## Run it

```bash
npm install
npm run dev
npm test          # Playwright tests (test:ui, test:debug also available)
```

[`gcr-tripswipe`](https://github.com/CultureReset/gcr-tripswipe) is a near-identical copy pointed at a different API.
