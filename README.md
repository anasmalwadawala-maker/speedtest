# SpeedTest

Standalone, mobile-first browser internet speed test.

## Run locally
Open `index.html` in a modern browser. For best results, serve the folder over localhost or HTTPS because browser security and CORS rules may block requests from `file://`.

## Measurements
- Download: timed download from Cloudflare's public speed-test endpoint.
- Upload: timed POST to Cloudflare's public speed-test endpoint.
- Ping: median timing of small requests (browser-observed HTTP round-trip, not ICMP).
- Jitter: mean absolute change between consecutive browser-observed round-trip samples.

## Important limitations
Results are approximate and depend on the device, browser, Wi-Fi/mobile signal, other network activity, and route to Cloudflare. Ping is HTTP request latency, not ICMP ping. The app does not identify or store your IP address. Test history is stored only in this browser's local storage.

## Cloudflare Pages deployment settings
This is a plain static HTML site. In Cloudflare Pages, connect this GitHub repository and use:

- Project name: `speedtest` (or another available name)
- Production branch: `main`
- Framework preset: `None` / no framework
- Build command: leave blank (no build is required)
- Build output directory: `.` (repository root containing `index.html`)
- Root directory: `/` (repository root)
- Environment variables: none

No package install, build tool, API key, paid service, or backend is required. The `_headers` file supplies baseline browser security headers.

**Deployment remains gated:** do not start the first production deployment until the owner explicitly approves. Git-connected Pages projects can automatically deploy after future pushes, so confirm production/preview branch controls before enabling automatic production deploys.

## CI
GitHub Actions workflow at `.github/workflows/static-checks.yml` checks required page elements and JavaScript syntax on pushes and pull requests.

## Deployment approval
Do not deploy publicly until the owner explicitly approves.


## Deployment status
Cloudflare Pages project `speedtest` is connected to this repository. Production deployments use the `main` branch.
