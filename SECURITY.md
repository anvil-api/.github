# Security Policy

## Supported versions

Anvil is pre-1.0. Only the latest released minor version of each crate receives
security fixes.

## Reporting a vulnerability

**Please do not open a public issue.**

1. Use GitHub's **Report a vulnerability** button (*Security → Advisories*) on the
   affected repository, or
2. e-mail **<CONTACT_EMAIL>** with a description, affected versions and steps to reproduce.

You can expect:

- acknowledgement within **72 hours**,
- an initial assessment within **7 days**,
- coordinated disclosure: fix, advisory (GHSA / RustSec) and credit — unless you prefer anonymity.

## Scope

In scope: code in `anvil-api/*` repositories and their published crates.
Out of scope: vulnerabilities in third-party dependencies (report upstream; tell us too),
social engineering, denial of service through unrealistic resource exhaustion.

## Our practices

`cargo-deny` / `cargo-audit` in CI, Dependabot, secret scanning with push protection,
`forbid(unsafe_code)` by default, reviewed releases.
