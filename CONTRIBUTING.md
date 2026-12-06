# Contributing to Anvil

Thanks for your interest! This guide applies to every repository in the organization
unless a repository ships its own `CONTRIBUTING.md`.

## Ground rules

- Be kind — see the [Code of Conduct](./CODE_OF_CONDUCT.md).
- Open an issue or discussion **before** large changes.
- One logical change per pull request; keep PRs small and reviewable.
- Security problems go through the [Security Policy](./SECURITY.md), never public issues.

## Development setup

```bash
rustup toolchain install stable --component rustfmt clippy
cargo install cargo-deny cargo-nextest --locked   # optional but recommended
```

The toolchain is pinned per repository in `rust-toolchain.toml`.

## Before you push

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace --all-features      # or: cargo test --workspace
cargo deny check
cargo doc --workspace --no-deps
```

CI runs exactly these checks.

## Commits and branches

- [Conventional Commits](https://www.conventionalcommits.org/): `feat(routing): add path params`
- Branch names: `feat/…`, `fix/…`, `docs/…`, `chore/…`, `refactor/…`
- Breaking changes: `feat!:` or a `BREAKING CHANGE:` footer
- Sign off commits with `git commit -s` (Developer Certificate of Origin)

## Pull requests

1. Fork and branch from `main`.
2. Add tests and docs for behavior changes; update `CHANGELOG.md` if the repo has one.
3. Fill in the PR template and link the issue.
4. All required checks must pass; maintainers squash-merge.

## Code standards

- `#![forbid(unsafe_code)]` unless an issue approved an exception, documented with a `// SAFETY:` comment.
- Public items are documented; examples compile as doc-tests.
- No `unwrap()`/`expect()` in library code paths that can fail at runtime.
- New dependencies need a justification in the PR and must pass `cargo deny`.

## Licensing

Unless stated otherwise, contributions are licensed under **MIT OR Apache-2.0**,
at the choice of the user, without additional terms.
