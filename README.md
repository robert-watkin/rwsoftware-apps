# RWSoftware Shared Cross-Promotion Manifest ("More Apps by RWSoftware")

Shared remote JSON manifest for all RWSoftware Android apps.

- Proposed live URL (pending Robert's approval to publish `robert-watkin/rwsoftware-apps` on GitHub Pages):
  `https://robert-watkin.github.io/rwsoftware-apps/apps.json`
- Rules for all RWSoftware app clients:
  1. Ship a bundled copy of `apps.json` inside the app (e.g. `assets/rwsoftware-apps.json`).
  2. Apps that already have `INTERNET` permission fetch the remote `apps.json` at most once per 24h (cache locally; fail silently to cache/bundled fallback when offline).
  3. Strictly offline apps (no `INTERNET` permission) read the bundled `apps.json` and open `playUrl` / `developerUrl` via Android `ACTION_VIEW` intent (requires zero permissions).
  4. Always filter out `app.id == BuildConfig.APPLICATION_ID` so an app never lists itself.
  5. Only publicly live Google Play Production apps belong in `apps[]`. Add each new app here the day it goes live in Production.
