# SARF | صَرْف — Offline-first PWA

A mobile-first Arabic RTL personal spending manager. It runs as a static Progressive Web App and stores records locally in the browser. Monetary values are stored as integer halalas in the domain layer.

## Included
- Arabic-first RTL interface, English language toggle, light/dark themes.
- Monthly overall budget and category allocations.
- Custom categories, edit/archive/restore, preserved category snapshots on transactions.
- Expense creation, editing, deletion, search, filtering and sorting.
- Monthly summaries and category reports based on stored transactions.
- Wishlist and savings goals.
- JSON backup export/import.
- Free-plan five active-category limit and local Pro feature preview.
- Service worker, web app manifest and installable PWA shell.
- Automated financial-domain tests.

## Run locally or host from an iPhone
This is a static site; no build step is needed.

1. Upload the complete `sarf-pwa` folder to a static HTTPS host (for example, a GitHub repository and GitHub Pages, or a static hosting provider with browser-based deployment).
2. Open the HTTPS site in Safari on iPhone.
3. Use Share → Add to Home Screen to install the PWA.
4. Keep a backup from Account → Export backup before clearing Safari website data or changing devices.

For local development on a computer, serve this folder over HTTP (service workers do not work from `file://`).

## Tests
Requires Node.js 18 or later. Run from this directory:

```bash
node --test tests/core.test.js
```

## Data and architecture
- `core.js`: framework-independent financial domain and integer-halalas calculations.
- `app.js`: UI, navigation, forms, local persistence and backup flows.
- `index.html`, `styles.css`: responsive mobile application shell and visual system.
- `sw.js`, `manifest.webmanifest`, `icon.svg`: offline caching and install metadata.
- `tests/core.test.js`: domain tests.
- Data is stored in `localStorage` under `sarf-data-v1`. It remains on the current browser/device and is not cloud synchronized.

## Important scope and limitations
- This is a working PWA implementation, not a native React Native/Expo application. PWA is the practical route for browser-only iPhone development and installation without a Mac.
- No backend, user accounts, cloud sync, remote encryption, Apple StoreKit purchases, or server push notifications are configured.
- Budget carry-forward is implemented for the overall monthly budget. Category-level carry-forward is stored as a category preference but is not yet applied as a separate per-category monthly ledger.
- Local browser notifications are not automatically scheduled; notification preference is currently stored for future integration.
- Wishlist items support price, saved amount, priority, target date, editing and purchase marking. Product photos and automatic conversion of wishlist items into expense transactions are not implemented.
- Charts are lightweight CSS visualizations, not an external charting dependency.
- Pro activation is explicitly a local preview only; it does not charge users or unlock an App Store subscription.
- The Google Fonts import is an optional online enhancement; the app falls back to system fonts offline.
- Financial data is stored locally, not encrypted at rest by this app. Device passcode and browser security remain important.

## Production path
Before public financial-data use: add a reviewed cloud backend with row-level security, authentication, encrypted transport and backup; move storage to IndexedDB or a secure native store; implement per-category monthly ledger/carry-forward; add permission-based notification scheduling; complete accessibility and device testing; and integrate StoreKit through an approved native purchase flow. Do not publish subscription pricing as purchasable until StoreKit products and server-side entitlement validation are configured.
