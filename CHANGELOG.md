# Changelog

All notable changes to this plugin are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

<!-- new releases inserted below this line -->

## [1.6.1] - 2026-12-16

### Changed
- **guest-checkout:** share one request sanitizer, type force_manual_renewal, log rejected saved-token attempts (WWID-3059)

### Fixed
- **guest-checkout:** set the paid order's subscriptions to manual renewal and tighten the saved-token check (WWID-3059)
- **guest-checkout:** stop guest payer cards being saved or used for renewals (WWID-3059)

### Maintenance
- sync PR template stub with agent-first spec (#19)


## [1.6.0] - 2026-11-12

### Added
- **admin:** warn on missing guest payment encryption key (WWID-1553) #minor (#18)


## [1.5.1] - 2026-11-10

### Fixed
- **auth:** reset stale guest session cache before cart prep (WWID-1553) (#17)

### Documentation
- adopt the stack PR template format #norelease
- point AGENTS.md at the atlas knowledge base rule
- streamline AGENTS.md and move detail to atlas

### Maintenance
- **docs:** move engineering docs to atlas (A0012)


## [1.5.0] - 2026-10-07

### Fixed
- **security:** resolve encryption-gate review round (WWID-2665)
- **security:** never log token payloads on encryption errors (WWID-2665)
- **bootstrap:** make the encryption fail-closed gate reachable (WWID-2665)


## [1.4.1] - 2026-10-02

### Fixed
- **security:** REMOTE_ADDR-only rate limits and fail closed on missing key (WWID-2665)

### Maintenance
- **ci:** fail closed when main moves before release push


## [1.4.0] - 2026-09-24

### Added
- **receipt:** add per-site receipt display options (email/print)
- **receipt:** replace email receipt flow with print receipt page

### Fixed
- **receipt:** render deleted-product lines and block double submit
- **receipt:** expire email capture hash after 6 months
- **receipt:** harden token handling after peer review

### Documentation
- add PR description template #norelease


## [1.3.33] - 2026-08-17

### Fixed
- **guest-payment:** add defensive logging around cart sync
- **guest-payment:** sync guest-added cart items into reused order


## [1.3.32] - 2026-08-14

### Fixed
- preserve manual line-item discounts in guest checkout cart rebuild


## [1.3.31] - 2026-08-13

### Fixed
- **security:** close admin-pay session escalation (F-04)


## [1.3.30] - 2026-08-11

### Fixed
- **guest-payment:** keep payment link alive for offline methods
- **guest-payment:** fail closed when guest cart diverges from order


## [1.3.29] - 2026-08-05

### Fixed
- **guest-payment:** restore cart_item_data init (root cause of fatal)
- **guest-payment:** catch Throwable in cart prep, clear partial cart

### Documentation
- add automated release process to AGENTS.md #norelease
- self-contained release automation reference #norelease
- add release automation reference #norelease


## [1.3.28] - 2026-07-09

### Added
- **ci:** auto version bump, tag, and changelog on merge to main

