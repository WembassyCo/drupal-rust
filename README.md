# Drupal Rust

### Drupal 11 reimagined in Rust — a high-performance, type-safe CMS framework

> **Status:** Planning / Pre-alpha
> **License:** AGPL-3.0-or-later (matching Drupal core)
> **Inspired by:** [Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) (Dec 2026) — which proved an 18× performance gain is achievable

---

## Why?

Drupal is one of the most powerful CMS platforms in the world, powering everything from government sites to enterprise family offices. But it's written in PHP, and PHP has fundamental limitations:

- **Performance:** PHP's request-per-process model limits concurrency and throughput
- **Type safety:** PHP's dynamic typing leads to runtime errors that Rust catches at compile time
- **Memory:** PHP's memory model is wasteful for long-running processes
- **Concurrency:** PHP has no native async story — Drupal can't handle thousands of concurrent connections efficiently

Laravel proved on December 1, 2026 that a full PHP framework can be rewritten in Rust with 18× performance improvement. Drupal is harder — far harder — but the payoff is correspondingly larger.

## What This Is

A from-scratch rewrite of Drupal 11's core architecture in idiomatic Rust, built on:

| Layer | Technology |
|-------|-----------|
| Web framework | [Axum](https://docs.rs/axum) |
| Async runtime | [Tokio](https://tokio.rs) |
| Database | [sqlx](https://docs.rs/sqlx) (PostgreSQL, MySQL, SQLite) |
| Templating | [Tera](https://docs.rs/tera) + [Askama](https://docs.rs/askama) |
| Serialization | [serde](https://docs.rs/serde) |
| Configuration | TOML (replacing YAML) |
| CLI | [clap](https://docs.rs/clap) (Drush replacement) |
| Module loading | Dynamic libraries (libloading) + WASM sandbox |
| Caching | [moka](https://docs.rs/moka) + custom cache metadata system |

## What This Isn't

- **Not a port.** This is Drupal reimagined in idiomatic Rust, not a line-by-line translation.
- **Not backwards compatible.** Contrib modules need rewriting (see our [module repos](https://github.com/orgs/WembassyCo/repositories?q=drupal-rust)).
- **Not a one-person project.** This is a 4-year, multi-team effort.

## Documentation

All planning documents live in [`docs/`](./docs):

| Document | Description |
|----------|-------------|
| [Home](./docs/Home.md) | Overview, vision, and architecture summary |
| [PRD: Core Architecture](./docs/PRD-Core-Architecture.md) | Detailed PRD for all 15 core subsystems |
| [Timeline & Milestones](./docs/Timeline-and-Milestones.md) | 48-month phased implementation plan |
| [Architecture Decisions](./docs/Architecture-Decisions.md) | 10 ADRs with rationale for key technology choices |
| [Module Dependency Map](./docs/Module-Dependency-Map.md) | Core + contrib module mapping and rewrite priorities |
| [Performance Targets](./docs/Performance-Targets.md) | Benchmark goals vs Drupal PHP |
| [Migration Path](./docs/Migration-Path.md) | How existing Drupal sites migrate to Drupal Rust |

## Contrib Module Rewrites

We're tracking 20 top contrib module rewrites in separate repos:

| Module | Repo | Priority |
|--------|------|----------|
| Pathauto | [drupal-rust-pathauto](https://github.com/WembassyCo/drupal-rust-pathauto) | P0 |
| Token | [drupal-rust-token](https://github.com/WembassyCo/drupal-rust-token) | P0 |
| Metatag | [drupal-rust-metatag](https://github.com/WembassyCo/drupal-rust-metatag) | P1 |
| Redirect | [drupal-rust-redirect](https://github.com/WembassyCo/drupal-rust-redirect) | P1 |
| Webform | [drupal-rust-webform](https://github.com/WembassyCo/drupal-rust-webform) | P1 |
| Admin Toolbar | [drupal-rust-admin-toolbar](https://github.com/WembassyCo/drupal-rust-admin-toolbar) | P2 |
| Field Group | [drupal-rust-field-group](https://github.com/WembassyCo/drupal-rust-field-group) | P1 |
| Paragraphs | [drupal-rust-paragraphs](https://github.com/WembassyCo/drupal-rust-paragraphs) | P1 |
| Entity Reference Revisions | [drupal-rust-entity-reference-revisions](https://github.com/WembassyCo/drupal-rust-entity-reference-revisions) | P0 |
| Search API | [drupal-rust-search-api](https://github.com/WembassyCo/drupal-rust-search-api) | P2 |
| Facets | [drupal-rust-facets](https://github.com/WembassyCo/drupal-rust-facets) | P2 |
| Rules | [drupal-rust-rules](https://github.com/WembassyCo/drupal-rust-rules) | P2 |
| Flag | [drupal-rust-flag](https://github.com/WembassyCo/drupal-rust-flag) | P2 |
| Honeypot | [drupal-rust-honeypot](https://github.com/WembassyCo/drupal-rust-honeypot) | P3 |
| SMTP | [drupal-rust-smtp](https://github.com/WembassyCo/drupal-rust-smtp) | P2 |
| Simple Sitemap | [drupal-rust-simple-sitemap](https://github.com/WembassyCo/drupal-rust-simple-sitemap) | P2 |
| Google Tag | [drupal-rust-google-tag](https://github.com/WembassyCo/drupal-rust-google-tag) | P3 |
| Better Exposed Filters | [drupal-rust-better-exposed-filters](https://github.com/WembassyCo/drupal-rust-better-exposed-filters) | P3 |
| Devel | [drupal-rust-devel](https://github.com/WembassyCo/drupal-rust-devel) | P3 |
| Address | [drupal-rust-address](https://github.com/WembassyCo/drupal-rust-address) | P2 |

## Project Structure (Planned)

```
drupal-rust/
├── crates/
│   ├── drupal-core/          # Core framework (routing, DI, middleware)
│   ├── drupal-entity/        # Entity & field system
│   ├── drupal-render/        # Render pipeline & theme system
│   ├── drupal-config/        # Configuration management
│   ├── drupal-form/          # Form API
│   ├── drupal-cache/         # Cache system with metadata bubbling
│   ├── drupal-module/        # Module discovery & loading
│   ├── drupal-cli/           # CLI (Drush replacement)
│   └── drupal-migrate/       # Migration tooling
├── modules/                  # Core modules (node, user, system, etc.)
├── themes/                   # Core themes
├── docs/                     # Planning documents
└── Cargo.toml                # Workspace manifest
```

## Performance Targets

| Scenario | Drupal PHP | Drupal Rust (target) | Improvement |
|----------|-----------|---------------------|-------------|
| Anonymous cached page | ~2,000 req/s | ~50,000 req/s | 25× |
| Authenticated uncached | ~200 req/s | ~5,000 req/s | 25× |
| Cold start | ~3-5s | ~50-100ms | 30-80× |
| Memory per request | ~50-100MB | ~2-5MB | 10-20× |
| Concurrent connections | ~500 | ~10,000+ | 20× |

See [Performance Targets](./docs/Performance-Targets.md) for full benchmarks.

## Timeline Summary

| Phase | Months | Focus |
|-------|--------|-------|
| 0 | 1-3 | Research & prototyping |
| 1 | 4-8 | Core framework (routing, DI, middleware) |
| 2 | 9-14 | Entity & field system |
| 3 | 15-20 | Render pipeline & theme system |
| 4 | 21-26 | Config management & form API |
| 5 | 27-32 | Contrib module compatibility layer |
| 6 | 33-38 | Migration tooling & testing |
| 7 | 39-42 | Performance optimization & benchmarking |
| 8 | 43-48 | Community release & ecosystem |

See [Timeline & Milestones](./docs/Timeline-and-Milestones.md) for the full plan.

## Contributing

This project is in the planning phase. We're not accepting code contributions yet, but we welcome:
- Feedback on the [architecture decisions](./docs/Architecture-Decisions.md)
- Input on the [migration path](./docs/Migration-Path.md)
- Contrib module maintainers interested in Rust rewrites

## License

AGPL-3.0-or-later — matching Drupal core's license.

---

<p align="center">Built by <a href="https://wembassy.com">Wembassy</a></p>
