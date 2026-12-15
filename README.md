# SpeedTest

Free, mobile-first browser internet diagnostics project.

## Features
- Download and upload estimates using Cloudflare's public speed-test endpoints.
- Browser-observed HTTP round-trip time and jitter (not ICMP ping).
- Local-only test history in browser storage.
- Explanatory content, FAQs, privacy, terms, contact and troubleshooting guides.
- Static hosting; no application backend, account system, API key or build step.

## Run locally
Serve the repository root over localhost or HTTPS and open `index.html`. Direct `file://` use may fail due to browser security/CORS restrictions.

## Privacy
The application does not run analytics or persist test results on a server. History is stored in localStorage. Test requests go to Cloudflare, which receives the visitor's IP address and request/network information to serve the measurement endpoints. See `privacy.html`.

## Limitations
Measurements vary with device, browser, Wi-Fi, network congestion and route. Ping is HTTP round-trip timing, not ICMP. Results are not an ISP certification. A successful test transfers approximately 20 MB.

## Cloudflare Pages
- Framework: None
- Build command: blank
- Output directory: .
- Root directory: /
- Production branch: main

## CI
GitHub Actions validates required pages, JavaScript syntax and sitemap XML. Changes should be reviewed in a pull request before merge.

## Monetization
See [MONETIZATION-PLAN.md](MONETIZATION-PLAN.md). Ads, analytics, tracking, publisher accounts and ads.txt are intentionally not active. Never add a placeholder publisher ID. Ad activation and production release require explicit owner approval.
