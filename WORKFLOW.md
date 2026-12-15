# SpeedTest project operating workflow

This repository follows the user's Paperclip-style multi-agent operating model. GitHub is the source of truth; tasks, changes, checks and approvals must be traceable.

## Roles
- CEO / Product owner: prioritizes the goal, user value, and acceptance criteria; escalates material decisions.
- CTO / Engineering: owns architecture, implementation, performance, accessibility and maintainability.
- Security & Privacy reviewer: checks data flows, third-party requests, permissions, secrets, security headers and policy disclosures.
- QA reviewer: tests mobile and desktop behavior, failure cases, accessibility, syntax, links, sitemap and deployment readiness.
- Growth / Monetization: validates search intent, creates genuinely useful content, assesses monetization policy and tracks revenue only after approved analytics.

## Standard delivery loop
1. Research: inspect the live repository, official provider documentation, competitors, user intent and current policy requirements.
2. Plan: write scope, risks, acceptance criteria, cost impact and explicit approval gates.
3. Build: work on a dedicated feature branch; never make unreviewed production changes.
4. Review: engineering self-check plus independent security/privacy and QA review.
5. Test: GitHub Actions must pass; perform real Android and desktop browser checks before declaring release-ready.
6. Prepare release: open a pull request with summary, test evidence, limitations and rollback notes.
7. Human decision: owner reviews and approves merge, public production deployment, advertising, analytics, spending, credentials, or destructive changes.
8. Verify: after approved release, check the deployed URL, smoke-test core flows, inspect logs and report only verified outcomes.

## Autonomy and boundaries
Agents may research, plan, write code, add tests, open branches and pull requests, improve documentation and run non-production checks. Do not merge to main, deploy publicly, enable ad scripts/analytics/cookies, create paid accounts, spend money, change billing, expose credentials, or permanently delete data without explicit owner approval.

## Definition of done
- Core test works on current Android Chrome and desktop browsers.
- Test failure, timeout, offline state and local-storage failure are handled.
- Results are clearly described as approximate browser-to-test-endpoint measurements.
- Privacy disclosure accurately names third-party test requests and browser-local history.
- No ad blocks interfere with the test; no unapproved tracking is present.
- Legal/trust pages, navigation, sitemap and robots.txt are valid.
- GitHub Actions checks pass.
- Pull request reviewed; release only after owner approval.
- Production smoke test completed after an approved release.

## Tooling
- GitHub: source control, issues, pull requests and Actions.
- Cloudflare Pages: static hosting and deployment, after approval.
- Codex / engineering agent: implementation.
- Gemini / independent reviewer: second-pass code and policy review when available.
- Paperclip: intended orchestration layer for role assignment, task hierarchy, approvals, budgets and recurring routines. If Paperclip is not connected to the current execution environment, do not claim that an actual Paperclip agent run occurred; follow this document and report that limitation.
