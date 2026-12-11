# Black Background

A static black background page. The published files are in `static/` and need no build or server-side runtime.

## Preview locally

Run `python3 -m http.server 8000 --directory static` and open http://localhost:8000/.

## Deploy

Vercel serves `static/` directly, using `vercel.json`. No Node.js build or serverless functions are needed. The old Next.js sample route `/api/hello` is intentionally no longer served.

`package.json` selects a supported Node.js series for the Vercel build environment even if an older version is selected in the dashboard. It defines no dependencies, and the deployed page itself does not use Node.js.
