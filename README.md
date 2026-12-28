# The Hydration Engine v1.0

A single-user, offline-first hydration tracker designed for iPhone. It is a static Progressive Web App (PWA); it does not require an account, server-side database, subscription, ads, or cloud sync.

## Features
- Log water and other beverages in ounces, with quick-add buttons and custom beverage names.
- Daily total, adjustable 32–200 oz target, progress gauge, milestone messages, and character expressions.
- Today's entry list with delete controls.
- 7-day and 30-day history summaries and charts.
- Export and restore a personal JSON backup.
- Local browser storage and service-worker caching for offline use after the first successful online load.

## Install on iPhone 17
1. Publish the contents of this folder to a static HTTPS host (for example, GitHub Pages, Cloudflare Pages, or Netlify).
2. On the iPhone, open the HTTPS site in Safari while online.
3. Tap Share → Add to Home Screen → Add.
4. Launch it from the Home Screen. After the first load and service-worker cache installation, normal use can work offline.

The hosting service only serves the static app files. Hydration entries and settings are stored in the browser's local storage on that device. They are not uploaded or synchronized. Clearing Safari website data, removing site data, or changing browsers may erase local records; export backups regularly. Each device has its own separate data.

## Local preview
Serve this folder from a local static web server. Service workers require HTTPS or localhost; opening `index.html` directly still allows basic logging, but offline caching and installability will not work.

## Notes
- The initial 100 oz goal is only a configurable placeholder, not a medical recommendation.
- The tracker currently counts each logged beverage ounce equally. Individual hydration needs and beverage effects vary.
- v1.0 stores data in localStorage. Back up important records using Export My Data.
