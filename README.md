# School Closures Tracker

A mobile-friendly Progressive Web App starter for school announcements in Phelps, Crawford, Franklin, Gasconade, and Washington Counties, Missouri.

## Important status limitation
This starter is **not live yet**. The included district list is an initial editable draft, not a verified complete directory. Each district's `officialUrl` in `data/districts.json` must be filled with its official announcement/news page or feed. Until configured and deployed, districts remain **UNCONFIRMED**. The keyword checker is intentionally conservative but is not a substitute for validating the announcement; inspect results and improve source-specific parsing before relying on it.

## Run locally
Requires Node.js 20+.
1. `npm run check`
2. Serve the `public` directory with any static web server, for example `npx http-server public`.
3. Open the displayed local URL.

## Enable checks every 30 minutes
1. Create a GitHub repository and upload this project.
2. Fill in each district's official announcement URL in `data/districts.json`.
3. Enable GitHub Actions for the repository.
4. Enable GitHub Pages (deploy the `public` folder using your preferred Pages workflow or hosting provider).
5. The included GitHub Actions workflow runs on a 30-minute cron schedule. GitHub scheduled workflows can be delayed and are not guaranteed to run at the exact minute.
6. Review the generated `public/data/status.json` after the first run.

## Add to iPhone/iPad Home Screen
Once hosted on an HTTPS domain:
1. Open the site in Safari.
2. Tap Share.
3. Tap **Add to Home Screen**.
4. Open it from the new Home Screen icon.

## Data safety
The app labels missing or unclear reports UNCONFIRMED and displays source links when available. Never treat an unconfirmed status as open or closed. Verify important decisions with the district.
