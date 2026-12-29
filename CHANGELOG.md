# Changelog

## v0.1.2 — 2026-12-29

### Added
- **Property-based verification (`pkg/verify`):** Added 150-trial NATS subject-matching property tests verifying exact reflexivity, `*` single-token wildcard, and `>` multi-token tail laws (8/8 tests).

## v0.1.1 — 2026-12-29

### Security
- Enforced `tls_verify`, excised cancelled undrained requests, rejected `max_msgs` increases, and prechecked `CONNECT` size (`deaa1a1`).

## v0.1.0 — 2026-12-29
- Initial pure-Blood sans-I/O NATS Core and JetStream client release.
