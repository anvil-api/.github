<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Anvil API — a Rust foundation for building fast, reliable APIs" src="./assets/banner-dark.svg" width="100%">
</picture>

<p>
  <img alt="Language: Rust" src="https://img.shields.io/badge/language-Rust-FF7A1A?style=flat-square&logo=rust&logoColor=white&labelColor=151A24">
  <img alt="Edition 2024" src="https://img.shields.io/badge/edition-2024-FFB347?style=flat-square&labelColor=151A24">
  <img alt="Status: pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-9AA3B5?style=flat-square&labelColor=151A24">
  <img alt="unsafe forbidden" src="https://img.shields.io/badge/unsafe-forbidden-2EA043?style=flat-square&labelColor=151A24">
</p>

**Modular building blocks for production-grade APIs in Rust.**<br>
Typed. Observable. Predictable. Composable from day one.

[Repositories](#repositories) · [Architecture](#architecture) · [Principles](#principles) · [Roadmap](#roadmap) · [Contribute](#contributing) · [RU](#по-русски)

</div>

---

## What is Anvil

Anvil is a set of small, focused crates that together form a solid base for
building HTTP/API services: a core of shared types and errors, a routing layer,
a runtime that owns the service lifecycle, and process management.
Each crate is usable on its own; together they give you a consistent,
batteries-included foundation.

> [!NOTE]
> Anvil is in **pre-alpha**. APIs are unstable until `0.1`. Follow the repositories
> below for progress.

## Principles

- **Safe by default** — `#![forbid(unsafe_code)]` across the workspace.
- **Typed end to end** — errors, config and routes are types, not strings.
- **Observable** — structured logging, tracing and metrics are first-class.
- **Small crates, sharp edges removed** — minimal dependency trees, audited with `cargo-deny`.
- **Boring releases** — SemVer, conventional commits, reproducible CI, signed tags.

## Contributing

Issues and pull requests are welcome. Start with
[CONTRIBUTING](https://github.com/anvil-api/.github/blob/main/CONTRIBUTING.md),
read the [Code of Conduct](https://github.com/anvil-api/.github/blob/main/CODE_OF_CONDUCT.md),
and report vulnerabilities privately via the
[Security Policy](https://github.com/anvil-api/.github/blob/main/SECURITY.md).

## По-русски

<details>
<summary>Кратко о проекте</summary>

**Anvil API** — набор небольших Rust-крейтов для построения production-API:
ядро (типы, ошибки, конфигурация), маршрутизация, рантайм (жизненный цикл сервиса)
и управление процессами. Каждый крейт можно использовать отдельно, вместе они
образуют цельную платформу. Проект на стадии **pre-alpha**; вопросы и идеи —
через Issues и Discussions.

</details>

<div align="center"><sub>Forged in Rust · MIT OR Apache-2.0</sub></div>
