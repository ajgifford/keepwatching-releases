# Admin Server Release Notes

## v1.6.1 — 2026-12-26
- Update to 0.37.1 of keepwatching-common-server to resolve issue with db queries for deep link content, update ordering for error handling (ae2f8c7)

## v1.6.0 — 2026-12-26
- v1.6.0 (d9c20fd)
- Update the CI action to not fail on low or moderate vulnerabilities (31f1954)
- Update dependencies to resolve vulnerabilities (1bf6517)
- Add routes and controllers for managing streaming service content links (a435aa5)

## v1.5.0 — 2026-08-03
- Update the jobs controller to include the new forYouRecommendations job (4a64ce7)

## v1.4.1 — 2026-07-29
- v1.4.1 (bf6696e)
- Correct workflow bugs regarding email counts, job status and archiving daily performance data (037523d)

## v1.4.0 — 2026-07-29
- Add routes and controller to view account and profile activity and for managing deletions (3ed06f1)

## v1.3.0 — 2026-07-28
- Add routes and controller for managing streaming services (cc08e90)

## v1.2.0 — 2026-07-23
- Update package version for release (a27fdca)
- Add routes and controller to allow editing of watch date/time for content by an admin (83c8f55)

## v1.1.0 — 2026-07-16
- Update the package version for release (8809534)
- Update email routes and controller for enhanced support for email templates (c907ab5)
- Resolve a critical security vulnerability with websocket-driver (ee45437)
- Correct formatting (868ebf5)
- Update the deploy and rollback scripts to add release notes and set the deployer; rename the deploy script to match the other repos (81fac56)

## v1.0.0 — 2026-07-15

- REST API backing the admin dashboard for accounts, profiles, shows, movies, and people
- Show/movie/people content management including bulk update-all and duplicate detection (episodes, seasons, credits) with cleanup endpoints
- Notification management with filtering, sorting, and typed/dated notifications
- Enhanced statistics endpoints: profile/account analytics, velocity, activity, monthly performance, profile comparison
- Log aggregation and parsing across nginx/console/app sources with real-time streaming and timezone-correct rotation handling
- DB health, query history, and Redis/job monitoring endpoints
- Site status monitoring and service-restart endpoints, plus a cert-expiry monitoring script
- Profile transfer request handling
- Firebase-authenticated routes with captcha verification middleware
- HTTPS-only in production
- Full unit test suite
- CI/CD via GitHub Actions (Tailscale-tunneled deploys) with versioned, tagged, rollback-capable deploy scripts
