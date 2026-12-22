# Product Price List — Offline Web App

A mobile-first, offline-capable wholesale product catalogue.

## Features
- 203 products loaded from the supplied list, grouped into 12 categories.
- Product search, category filters, sorting, add/edit/delete.
- USD prices; blank prices are intentionally left unset (not guessed).
- IndexedDB persistence on the current device/browser.
- CSV import/export and JSON backup/restore.
- No product photos, external fonts, or runtime CDN dependencies.

## Run
Download and extract the companion offline package, then open index.html. For the most reliable service-worker/PWA behaviour, run a local server in this folder with Python:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Important
This is local-first storage: data is stored in the browser on one device, not synced across devices. Back up regularly using the app's JSON backup button. Clearing browser/site data can erase the local catalogue.

The deployable source package is provided in the ChatGPT conversation as `product-price-list-offline.zip`.