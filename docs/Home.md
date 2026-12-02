# Drupal Rust — Rewriting Drupal 11 in Rust

> **Status:** Planning / Pre-prototype  
> **Started:** December 2026  
> **Repo:** [WembassyCo/drupal-rust](https://github.com/WembassyCo/drupal-rust)  
> **License:** GPL-2.0-or-later (matching Drupal core)

---

## Vision

Drupal has powered ambitious web experiences for 25 years. Its flexibility — arbitrary content types, runtime field addition, pluggable everything — made it the CMS of choice for governments, universities, and enterprises. But that flexibility came at a cost: PHP's dynamic dispatch, a procedural hook system from the PHP 4 era, and ~460,000 lines of code with deep Symfony dependencies create performance ceilings that no amount of OPCache or PHP-JIT can break.

**Drupal Rust** is a ground-up rewrite of Drupal's core subsystems in Rust, preserving the conceptual model — entities, fields, render pipelines, config management, modules — while replacing the runtime with a type-safe, zero-cost-abstraction engine on Axum/Tokio.

This is not a port. This is not "Drupal but compiled." This is a reimplementation that keeps Drupal's mental model and data model, discards its PHP legacy, and builds something that is recognizably Drupal to a site builder but unrecognizably fast to an SRE.

---

## Why Rust

### The Performance Case

| Metric | Drupal 11 (PHP 8.3, JIT) | Target (Rust) | Improvement |
|--------|--------------------------|---------------|-------------|
| Cold startup | 150–400ms | <5ms | 30–80× |
| Requests/sec (anon, cached) | ~2,000 | ~50,000+ | 25× |
| Requests/sec (auth, uncached) | ~200 | ~5,000+ | 25× |
| Memory per worker | 50–150MB | 2–8MB | 10–20× |
| Max concurrent connections | ~500 (PHP-FPM) | 10,000+ (async) | 20× |

Laravel Rust (announced December 1, 2026) demonstrated 18× improvement rewriting a comparable PHP framework. Drupal has more dynamic runtime behavior than Laravel, making the gap potentially wider because PHP's overhead compounds with each hook invocation and render array nested level.

### The Safety Case

Drupal's CTools, Views, and Field API are littered with "if this is an array but sometimes it's a string" logic. Rust's type system eliminates entire categories of bugs:
- No null reference exceptions (Option<T>)
- No array-to-string notices (explicit type conversion)
- No silent type coercion bugs (strict typing)
- No memory leaks from circular references (ownership model)

### The Concurrency Case

Drupal's cron, queue workers, and batch API are single-threaded workarounds for PHP's request-response lifecycle. Rust's async runtime (Tokio) enables:
- True concurrent queue processing
- Long-lived websocket connections for live content updates
- Server-sent events without polluting Apache children
- Background cache warming during request handling

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Drupal Rust Runtime                   │
├─────────────┬─────────────┬─────────────┬───────────────┤
│   Axum      │  Module     │  Entity     │   Render      │
│   Router    │  Registry   │  System     │   Pipeline    │
│  (HTTP I/O) │  (Trait     │  (Types +   │   (Typed      │
│             │   Registry) │   Fields)   │   Tree)       │
├─────────────┼─────────────┼─────────────┼───────────────┤
│   Config    │  Cache      │  Form       │   Theme       │
│   System    │  System     │  API        │   Engine      │
│  (TOML +    │  (Metadata  │  (Builder + │   (Tera +     │
│   Schema)   │   Bubbling) │   Validate) │   Compiled)   │
├─────────────┼─────────────┼─────────────┼───────────────┤
│   Database  │  Session/   │  CLI        │   Module      │
│   Layer     │  Auth       │  (drush-rs) │   Loader      │
│  (sqlx +    │  (Tower     │  (clap +    │   (Dynamic   │
│   multi-DB) │   middleware)│   tokio)   │   dispatch)   │
├─────────────┴─────────────┴─────────────┴───────────────┤
│              Tokio Async Runtime (core)                  │
├─────────────────────────────────────────────────────────┤
│              OS Layer (Linux / macOS / Win)              │
└─────────────────────────────────────────────────────────┘
```

### Core Crates

| Crate | Responsibility | Replaces |
|-------|---------------|----------|
| `drupal-core` | Bootstrapping, service container, module loading | `core/lib/Drupal.php`, `core/includes/bootstrap.inc` |
| `drupal-router` | URL routing, route parameters, access checking | Symfony Routing Component |
| `drupal-entity` | Entity types, bundles, fields, storage | `core/lib/Drupal/Core/Entity/` |
| `drupal-render` | Render tree, cache metadata, placeholdering | `core/lib/Drupal/Core/Render/` |
| `drupal-config` | Config objects, schema validation, import/export | `core/lib/Drupal/Core/Config/` |
| `drupal-form` | Form builder, validation, submission | `core/lib/Drupal/Core/Form/` |
| `drupal-cache` | Cache bins, metadata bubbling, invalidation | `core/lib/Drupal/Core/Cache/` |
| `drupal-theme` | Theme negotiation, template rendering, assets | Twig + `core/lib/Drupal/Core/Theme/` |
| `drupal-db` | Database abstraction, query builder, migrations | `core/lib/Drupal/Core/Database/` |
| `drupal-auth` | Session, auth plugins, permissions | `core/lib/Drupal/Core/Session/` |
| `drupal-cli` | CLI commands (Drush replacement) | Drush + Symfony Console |
| `drupal-module` | Module discovery, hook registry, info parsing | `core/lib/Drupal/Core/Extension/` |

### Key Dependencies

```toml
[dependencies]
# Web framework
axum = "0.8"
tower = "0.5"
tower-http = { version = "0.6", features = ["fs", "trace", "compression"] }
tokio = { version = "1", features = ["full"] }

# Database
sqlx = { version = "0.8", features = ["mysql", "postgres", "sqlite", "json", "macros"] }

# Templating
tera = "1"          # Primary template engine (Twig-like)
askama = "0.12"     # Compiled templates for admin UI

# Serialization
serde = { version = "1", features = ["derive"] }
serde_json = "1"
toml = "0.8"

# CLI
clap = { version = "4", features = ["derive"] }

# Dynamic dispatch for module system
typemap = "0.3"
inventory = "0.3"    # Compile-time module registration

# Async utilities
futures = "0.3"
async-trait = "0.1"
```

---

## Design Principles

1. **Conceptual fidelity, not API fidelity.** A Drupal site builder should feel at home. A PHP module developer should understand the architecture but must rewrite their code.

2. **Type safety where possible, dynamic dispatch where necessary.** Drupal's runtime flexibility (fields added via UI, modules enabled at runtime) means we can't make everything compile-time. We use a hybrid: compile-time types for core, runtime types for user-defined entities and fields.

3. **Async-first.** No blocking I/O in the request path. Database queries, cache reads, template rendering all use async.

4. **Module isolation.** Modules are Rust crates (or WASM modules for compatibility). They cannot mutate global state. All interaction goes through the service container.

5. **Zero-copy where measurable.** Render pipeline avoids cloning strings. Cache metadata is borrowed where possible. Profiling drives optimization, not premature zero-copy.

6. **Drupal data model preserved.** `node`, `user`, `taxonomy_term`, `file` entities. `field_image`, `field_body` field storage. `node--article` bundles. If you export a Drupal database and point Drupal Rust at it, it should work.

---

## What This Is Not

- **Not a PHP-to-Rust transpiler.** We're not converting PHP files to Rust. We're reimplementing the system.
- **Not a drop-in binary replacement.** You can't swap `index.php` for a Rust binary and expect contrib modules to work. There's a migration path.
- **Not an attempt to support all 50,000 contrib modules.** We target the top 20 modules (which cover ~80% of Drupal sites) with native Rust rewrites. The rest get a compatibility layer.
- **Not a solo project.** This is a 48-month effort requiring multiple engineers. This PRD is the recruiting document as much as the technical spec.

---

## Project Organization

- **Wiki (this repo):** Planning documents, PRDs, architecture decisions, timeline
- **Main repo:** `WembassyCo/drupal-rust` — Rust source code
- **Wiki repo:** `WembassyCo/drupal-rust.wiki` — These documents
- **Issue tracking:** GitHub Issues on main repo
- **CI:** GitHub Actions (test, lint, benchmark, cross-compile)

### Team (Needed)

| Role | Count | Focus |
|------|-------|-------|
| Core architect | 1 | Overall design, trait definitions, module system |
| Subsystem leads | 3 | Entity/Field, Render/Theme, Config/Form |
| Infrastructure engineer | 1 | CI, benchmarking, DB layer, deployment |
| Module compatibility | 1 | Contrib module mapping, WASM sandbox, FFI |
| Migration tooling | 1 | DB schema compat, config import, site migrator |
| Test engineer | 1 | Integration tests, Drupal compat suite, perf regression |
| **Total** | **8** | |

---

## Documentation Index

| Document | Description |
|----------|-------------|
| [PRD: Core Architecture](PRD-Core-Architecture.md) | Detailed requirements for each subsystem |
| [Timeline & Milestones](Timeline-and-Milestones.md) | 48-month phased delivery plan |
| [Architecture Decisions](Architecture-Decisions.md) | ADR-style rationale for key choices |
| [Module Dependency Map](Module-Dependency-Map.md) | Contrib module rewrite priorities |
| [Performance Targets](Performance-Targets.md) | Benchmark goals vs Drupal PHP |
| [Migration Path](Migration-Path.md) | How sites move from Drupal PHP to Drupal Rust |

---

## FAQ

**Is this officially sanctioned by the Drupal Association?**  
No. This is an independent project by Wembassy. We'd welcome collaboration with the DA.

**Will it be called "Drupal"?**  
The project is `drupal-rust`. The product name may change to avoid trademark issues. Internally we refer to it as "Drupal Rust."

**What PHP version does this target for compatibility?**  
Drupal 11 (PHP 8.3+). We track Drupal 11's database schema and config format.

**Can I run my existing Drupal site on this?**  
Not yet. The migration path (see [Migration-Path.md](Migration-Path.md)) requires: (1) database schema is compatible, (2) config export is compatible, (3) contrib modules have Rust equivalents or use the compatibility layer.

**How can I help?**  
Review the PRDs. Pick a subsystem. Write a prototype. Open issues with questions.

---

*Last updated: December 2026*
