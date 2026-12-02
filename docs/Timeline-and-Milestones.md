# Timeline & Milestones

> **Total Duration:** 48 months (4 years)  
> **Start Date:** January 2027  
> **End Date:** December 2030  
> **Team Size:** 8 engineers (ramping up from Month 4)

---

## Overview

```
Phase 0: Research & Prototyping          [Month 1-3]   ███
Phase 1: Core Framework                  [Month 4-8]   █████
Phase 2: Entity & Field System           [Month 9-14]  ██████
Phase 3: Render Pipeline & Theme         [Month 15-20] ██████
Phase 4: Config & Form API               [Month 21-26] ██████
Phase 5: Contrib Compatibility           [Month 27-32] ██████
Phase 6: Migration & Testing             [Month 33-38] ██████
Phase 7: Performance Optimization        [Month 39-42] ████
Phase 8: Community Release & Ecosystem   [Month 43-48] ██████
```

---

## Phase 0: Research & Prototyping (Months 1-3)

**Goal:** Validate key technical assumptions with throwaway prototypes.

### Team
- Core architect (1)
- Infrastructure engineer (1)
- Part-time subsystem leads (3, at 50%)

### Workstreams

#### 0.1 Routing Prototype (Weeks 1-4)
- Axum router with Drupal-style route definitions
- Route loading from TOML manifests
- Reverse routing (name → URL)
- Access checking as Tower middleware
- **Deliverable:** Working HTTP server serving static routes with parameter extraction
- **Validation:** Can define `/node/{node}` and route to a handler

#### 0.2 Hook System Prototype (Weeks 3-6)
- Trait-based hook registry
- Module registration via `inventory` crate (compile-time) and `libloading` (runtime)
- Measure dispatch overhead vs PHP `call_user_func_array`
- **Deliverable:** Two "modules" registering hooks, registry invoking them in weight order
- **Validation:** Hook dispatch < 100ns per call (vs ~2-5μs in PHP)

#### 0.3 Entity/Field Prototype (Weeks 5-8)
- Define `Entity` trait, `EntityType`, `Bundle`
- SQL storage using sqlx against a real MySQL database
- Load/save a `node` entity from Drupal's actual `node` and `node_field_data` tables
- **Deliverable:** CRUD operations on a real Drupal database schema
- **Validation:** Can `SELECT * FROM node` and deserialize into Rust struct

#### 0.4 Render Tree Prototype (Weeks 7-10)
- Typed `RenderNode` enum
- Cache metadata struct with bubbling
- Tera template rendering of a simple node
- **Deliverable:** Render an article node using a Tera template
- **Validation:** Cache metadata bubbles correctly from child to parent

#### 0.5 Database Compatibility Test (Weeks 9-12)
- Point sqlx at a real Drupal 11 database
- Read nodes, users, taxonomy terms, config
- Verify schema compatibility
- **Deliverable:** Read-only compatibility report
- **Validation:** Can read all core entity types from a Drupal 11 DB

### Phase 0 Milestone: **Prototype Validation** (End of Month 3)
- [ ] Axum routing works with Drupal route patterns
- [ ] Hook registry dispatches in < 100ns
- [ ] Entity CRUD works against real Drupal schema
- [ ] Render tree produces HTML with correct cache metadata
- [ ] No blocking technical issues identified
- [ ] Go/No-Go decision for Phase 1

### Phase 0 Risks
| Risk | Mitigation |
|------|------------|
| Hook system can't express Drupal's dynamic patterns | Fallback to event bus / pub-sub model |
| Entity field dynamism (runtime-added fields) incompatible with Rust types | Use `HashMap<String, FieldValue>` with runtime schema registry |
| sqlx can't handle Drupal's complex JOINs | Prototype with real queries early, fall back to raw SQL |

---

## Phase 1: Core Framework — Routing, DI, Middleware (Months 4-8)

**Goal:** Production-quality core framework that can bootstrap, load modules, route requests, and return responses.

### Team
- Core architect (1) — full time
- Infrastructure engineer (1) — full time
- Subsystem lead: Core (1) — full time from Month 4

### Workstreams

#### 1.1 Service Container (Months 4-5)
- Service definition parsing (TOML format)
- Singleton and factory service registration
- Service tags and tagged iterator support
- Service alias support
- Parameter injection
- Container compilation (dependency graph validation)
- **Deliverable:** `drupal-core` crate with working DI container

#### 1.2 Module System (Months 4-6)
- Module discovery (scan directory, parse `module.toml`)
- Module dependency resolution
- Dynamic library loading (`libloading`)
- Hook registration from modules
- Module enable/disable/install/uninstall lifecycle
- Module weight management
- **Deliverable:** `drupal-module` crate, can load and unload modules at runtime

#### 1.3 Router Implementation (Months 5-7)
- Full route registry with named routes
- Route parameter extraction and validation
- Reverse routing (route name → URL)
- Access checking middleware pipeline
- Content negotiation (HTML/JSON/XML)
- Route grouping (admin, API)
- **Deliverable:** `drupal-router` crate, passes all route tests

#### 1.4 Middleware Stack (Months 6-7)
- Session middleware (cookie-based)
- Authentication middleware (cookie, basic auth)
- CSRF middleware
- Maintenance mode middleware
- Locale negotiation middleware
- Page cache middleware (anonymous)
- Security headers middleware
- **Deliverable:** `tower-http` extensions, full middleware stack

#### 1.5 Database Layer (Months 6-8)
- Connection pooling (sqlx)
- Query builder (fluent API matching Drupal's query patterns)
- Table prefix support
- Read/write splitting
- Transaction support
- Schema manager (create/alter/drop tables)
- **Deliverable:** `drupal-db` crate, passes query builder tests

#### 1.6 Bootstrap Pipeline (Months 7-8)
- Configuration loading (TOML)
- Service container initialization
- Module discovery and loading
- Route table compilation
- Middleware stack assembly
- Request → Response cycle end-to-end
- **Deliverable:** Binary that boots, loads modules, serves HTTP

### Phase 1 Milestone: **Working HTTP Server** (End of Month 8)
- [ ] Binary boots in < 50ms
- [ ] Loads 10+ modules with hook registration
- [ ] Routes HTTP requests to module controllers
- [ ] Returns HTML and JSON responses
- [ ] Database queries work with real Drupal schema
- [ ] Middleware stack processes requests correctly
- [ ] Integration test: `curl http://localhost:8080/node/1` returns node HTML

### Phase 1 Dependencies
- Phase 0.1 (routing prototype) → 1.3
- Phase 0.2 (hook prototype) → 1.2
- Phase 0.3 (entity prototype) → 1.5
- Phase 0.5 (DB compat) → 1.5

---

## Phase 2: Entity & Field System (Months 9-14)

**Goal:** Full entity/field system that can read and write Drupal content entities against the existing schema.

### Team
- Subsystem lead: Entity/Field (1) — full time
- Core architect — 50% consultation
- Infrastructure engineer — DB schema work
- Test engineer (1) — joins from Month 10

### Workstreams

#### 2.1 Entity Type System (Months 9-11)
- `EntityType` definition parsing from config
- `Bundle` management
- Entity type registry (runtime registration)
- Entity type build hooks (modules can define types)
- Entity view modes and form modes
- Entity list builder infrastructure
- **Deliverable:** `drupal-entity` crate, core entity types defined

#### 2.2 SQL Entity Storage (Months 9-12)
- Base table, revision table, data table mapping
- Field table storage (`node__field_*`, `node_revision__field_*`)
- Entity load with field data (multi-table JOIN)
- Entity save (insert/update across multiple tables)
- Entity delete (with revision cleanup)
- Entity query builder (conditions, sorting, paging)
- **Deliverable:** Full CRUD on `node`, `user`, `taxonomy_term` entities

#### 2.3 Field Type System (Months 10-13)
- `FieldType` trait and registry
- Core field types: string, text_long, integer, boolean, entity_reference, link, datetime, list
- Field storage configuration (shared vs dedicated tables)
- Field instance configuration (per bundle)
- Multi-value field support (cardinality)
- **Deliverable:** 10+ core field types with storage, load, save

#### 2.4 Field Widgets & Formatters (Months 12-14)
- `FieldWidget` trait and registry
- Core widgets: textfield, textarea, select, checkbox, entity_autocomplete, datetime
- `FieldFormatter` trait and registry
- Core formatters: plain text, trimmed, label, image, link, default
- **Deliverable:** Field widgets render form elements, formatters render display

#### 2.5 Revision & Translation (Months 13-14)
- Entity revision support (load by revision ID, create new revision)
- Entity translation support (load translation, save translation)
- Revision diff infrastructure
- **Deliverable:** Revisionable and translatable entities work correctly

### Phase 2 Milestone: **Content CRUD** (End of Month 14)
- [ ] Can create, read, update, delete nodes via API
- [ ] Field types: string, text, integer, boolean, entity_reference, link, datetime, image, list
- [ ] Entity revisions work (create, load, revert)
- [ ] Entity translations work (load, save per-language)
- [ ] Entity query supports conditions, sorting, paging
- [ ] Performance: Load 100 nodes in < 50ms
- [ ] Drupal DB compatibility: Read/write against real Drupal 11 database

### Phase 2 Dependencies
- Phase 1.5 (DB layer) → 2.2
- Phase 1.2 (module system) → 2.1
- Phase 1.1 (service container) → all

---

## Phase 3: Render Pipeline & Theme System (Months 15-20)

**Goal:** Full render pipeline that produces themed HTML output with cache metadata.

### Team
- Subsystem lead: Render/Theme (1) — full time
- Core architect — 25% consultation
- Test engineer — integration tests

### Workstreams

#### 3.1 Render Tree (Months 15-17)
- `RenderNode` typed tree
- `RenderElement` with properties, children, weight
- Render element types: container, html_tag, link, image, table, more
- #access checking during render
- #weight sorting
- **Deliverable:** `drupal-render` crate, render tree produces HTML

#### 3.2 Cache Metadata System (Months 15-17)
- `CacheMetadata` struct (tags, contexts, max-age)
- Cache metadata bubbling (post-order tree traversal)
- Cache tag checksums (database-backed)
- Render cache (cache rendered elements by cache ID)
- **Deliverable:** Cache metadata bubbles correctly, render cache hits/misses work

#### 3.3 Theme Engine Integration (Months 16-18)
- Tera template engine integration
- Theme hook registry
- Theme hook suggestions (node → node--article → node--article--teaser)
- Theme negotiation (admin theme vs default)
- Theme settings
- Template functions and filters (module-extensible)
- **Deliverable:** `drupal-theme` crate, Tera renders templates with suggestions

#### 3.4 Asset Management (Months 17-19)
- Library definitions (CSS/JS bundles)
- Asset aggregation (combine/minify)
- Asset rendering in templates
- Library dependency resolution
- External vs internal assets
- **Deliverable:** Assets load correctly in rendered pages

#### 3.5 BigPipe / Placeholders (Months 18-20)
- Placeholder system (mark uncacheable content)
- Lazy builder callbacks
- Streaming response with placeholder replacement
- JavaScript-side placeholder replacement (for non-streaming)
- **Deliverable:** Pages stream with placeholdered content replaced

#### 3.6 Field Rendering (Months 19-20)
- Field formatter → render tree conversion
- Field display modes (full, teaser, custom)
- Field label visibility
- Field weight in entity display
- **Deliverable:** Fields render with formatters in view modes

### Phase 3 Milestone: **Themed Page Output** (End of Month 20)
- [ ] Render a full node page (node + fields + theme template)
- [ ] Cache metadata bubbles to response headers
- [ ] Page cache serves anonymous requests
- [ ] BigPipe streams personalized content
- [ ] Theme hook suggestions resolve correctly
- [ ] Assets (CSS/JS) load in rendered HTML
- [ ] Integration test: Full page render of `/node/1` matches expected HTML structure

### Phase 3 Dependencies
- Phase 2 (entity/field) → 3.6
- Phase 1.4 (middleware) → 3.5 (BigPipe needs response middleware)
- Phase 1.3 (router) → 3.3 (theme negotiation needs route)

---

## Phase 4: Config Management & Form API (Months 21-26)

**Goal:** Config system with import/export and schema validation, plus a working Form API.

### Team
- Subsystem lead: Config/Form (1) — full time
- Core architect — 25% consultation
- Test engineer — integration tests

### Workstreams

#### 4.1 Config Factory (Months 21-23)
- Config object loading (TOML files)
- Config schema definition and validation
- Config storage (file-based, DB-backed)
- Config overrides (settings, language, module)
- Config caching
- **Deliverable:** `drupal-config` crate, config get/set/validate works

#### 4.2 Config Sync (Months 22-24)
- Config export (dump all config to directory)
- Config import (load directory, diff, apply)
- Config diff (compare active vs sync directory)
- Config delete (remove config not in sync directory)
- **Deliverable:** `drush-rs config:import/export/diff` works

#### 4.3 Config Entities (Months 23-24)
- Entity types as config (views, menus, image styles, content types)
- Config entity storage
- Config entity import/export
- **Deliverable:** Content types, views, image styles stored as config

#### 4.4 Form API Core (Months 21-24)
- `FormBuilder` with element tree
- Form state management
- Form validation pipeline
- Form submission handlers
- Form alteration (module hook)
- CSRF token generation and validation
- **Deliverable:** `drupal-form` crate, forms render and process

#### 4.4 Element Types (Months 24-26)
- All core form element types (textfield, textarea, select, checkbox, radios, file, etc.)
- Element properties (#required, #description, #attributes, #weight, #access)
- Element validation callbacks
- Entity autocomplete element
- **Deliverable:** 20+ element types available in forms

#### 4.5 AJAX Forms (Months 25-26)
- AJAX form submission
- AJAX form rebuild (replace form elements without page reload)
- AJAX commands (replace, insert, remove, redirect)
- **Deliverable:** Forms can submit and update via AJAX

### Phase 4 Milestone: **Config & Forms** (End of Month 26)
- [ ] Config system reads/writes TOML with schema validation
- [ ] Config import/export syncs with directory
- [ ] Form API renders forms, validates, processes submissions
- [ ] Entity forms (node edit form) work end-to-end
- [ ] AJAX form updates work
- [ ] Integration test: Create a node via the edit form

### Phase 4 Dependencies
- Phase 2 (entity) → 4.3 (config entities)
- Phase 3 (render) → 4.4 (form rendering)
- Phase 1.5 (DB) → 4.1 (config storage)

---

## Phase 5: Contrib Module Compatibility Layer (Months 27-32)

**Goal:** Strategy and tooling for running PHP contrib modules inside Drupal Rust.

### Team
- Module compatibility engineer (1) — full time
- Core architect — 50%
- Subsystem leads — consultation

### Workstreams

#### 5.1 WASM PHP Runtime (Months 27-30)
- Embed `php-wasm` (or similar) as a WASM module
- Provide Drupal core API shims (Entity API, Config API, Render API)
- Bridge between Rust service container and PHP module code
- **Deliverable:** A PHP module can run inside a WASM sandbox with limited API access

#### 5.2 FFI Bridge (Months 27-29)
- Alternative approach: embed `php-embed` (libphp) via FFI
- Map Drupal PHP API calls to Rust equivalents
- Shared memory for entity data exchange
- **Deliverable:** PHP module can call `node_load()` and get data from Rust entity storage

#### 5.3 Top 20 Module Rewrites (Months 28-32)
- Native Rust rewrites of highest-priority contrib modules (see [Module Dependency Map](Module-Dependency-Map.md))
- Priority order: Views, Pathauto, Token, Metatag, Redirect, Webform, etc.
- **Deliverable:** 20 contrib modules available as native Rust crates

#### 5.4 Compatibility Shim Generation (Months 30-32)
- Tool that reads a PHP `.module` file and generates Rust hook stubs
- Developer manually implements the logic
- **Deliverable:** `drush-rs module:convert` generates Rust skeleton from PHP module

### Phase 5 Milestone: **Contrib Story** (End of Month 32)
- [ ] At least one PHP contrib module runs in WASM sandbox
- [ ] 20 native Rust contrib module rewrites available
- [ ] Module conversion tool generates usable Rust stubs
- [ ] Documentation: "How to port your contrib module to Rust"

### Phase 5 Dependencies
- Phase 4 (config/form) → 5.3 (modules need config + forms)
- Phase 3 (render/theme) → 5.3 (modules need render API)
- Phase 2 (entity/field) → 5.3 (modules need entity API)

---

## Phase 6: Migration Tooling & Testing (Months 33-38)

**Goal:** Tools for migrating Drupal PHP sites to Drupal Rust, plus comprehensive test coverage.

### Team
- Migration tooling engineer (1) — full time
- Test engineer — full time
- All subsystem leads — bug fixing from test results

### Workstreams

#### 6.1 Database Schema Compatibility (Months 33-35)
- Verify all Drupal 11 core tables work with Rust entity system
- Schema migration tool (add any Rust-specific columns/indexes)
- Schema validation (check existing DB is compatible)
- **Deliverable:** `drush-rs migrate:check-schema` and `migrate:schema`

#### 6.2 Config Migration (Months 33-35)
- Convert Drupal YAML config to Rust TOML config
- Handle schema differences
- **Deliverable:** `drush-rs migrate:config --from=/drupal/config/sync`

#### 6.3 Content Migration (Months 34-36)
- Read entities from Drupal PHP database
- Write to Drupal Rust database (may be same DB if compatible)
- Field data conversion for edge cases
- **Deliverable:** `drush-rs migrate:content --from=drupal --to=rust`

#### 6.4 Module Mapping (Months 35-36)
- Map Drupal PHP modules to Rust equivalents
- Warn about modules without Rust equivalents
- Suggest alternatives
- **Deliverable:** Migration report listing module compatibility

#### 6.5 Integration Test Suite (Months 33-38)
- Port Drupal core test suite to Rust
- Functional tests: full page loads, form submissions, API responses
- Performance regression tests
- Drupal compatibility tests (does output match Drupal PHP?)
- **Deliverable**: 1000+ integration tests, CI pipeline

#### 6.6 Site Migrator CLI (Months 36-38)
- End-to-end migration command
- Pre-flight checks
- Dry-run mode
- Rollback capability
- **Deliverable:** `drush-rs site:migrate --source=/path/to/drupal`

### Phase 6 Milestone: **Migration Ready** (End of Month 38)
- [ ] Can migrate a simple Drupal 11 site to Drupal Rust
- [ ] Config converts from YAML to TOML correctly
- [ ] Content migrates with no data loss
- [ ] Module mapping report identifies all contrib modules
- [ ] 1000+ tests pass in CI
- [ ] At least 5 real Drupal sites migrated successfully in testing

### Phase 6 Dependencies
- Phase 5 (contrib compatibility) → 6.4
- All prior phases → 6.5

---

## Phase 7: Performance Optimization & Benchmarking (Months 39-42)

**Goal:** Hit performance targets, optimize hot paths, establish benchmarks.

### Team
- Infrastructure engineer — full time
- Core architect — full time
- All subsystem leads — targeted optimization

### Workstreams

#### 7.1 Profiling & Hot Path Identification (Months 39-40)
- Instrument all request paths with tracing
- Identify top 20 hot functions
- Memory allocation profiling
- **Deliverable:** Profiling report with optimization targets

#### 7.2 Render Pipeline Optimization (Months 39-41)
- Avoid string allocations in render tree
- Zero-copy where possible
- Template compilation caching
- Pre-compute cache metadata for common routes
- **Deliverable:** Render pipeline 10x faster than baseline

#### 7.3 Database Query Optimization (Months 40-41)
- Query plan analysis for all core queries
- N+1 query elimination for entity loading
- Prepared statement caching
- Connection pool tuning
- **Deliverable:** Entity load 5x faster than baseline

#### 7.4 Memory Optimization (Months 40-42)
- Reduce per-request allocations
- Object pooling for common types
- Arena allocation for render tree (bump-allocator, freed after render)
- **Deliverable:** Memory per request < 8MB

#### 7.5 Benchmark Suite (Months 41-42)
- Automated benchmarks vs Drupal PHP
- Regression detection in CI
- Published benchmark results
- **Deliverable:** Benchmark dashboard, CI integration

### Phase 7 Milestone: **Performance Targets Met** (End of Month 42)
- [ ] Anonymous cached: 50,000+ req/s (vs Drupal ~2,000)
- [ ] Authenticated uncached: 5,000+ req/s (vs Drupal ~200)
- [ ] Cold start: < 5ms (vs Drupal 150-400ms)
- [ ] Memory per worker: < 8MB (vs Drupal 50-150MB)
- [ ] All benchmarks in CI, no regressions

### Phase 7 Dependencies
- Phase 6 (testing) → 7.1 (profiling needs stable codebase)

---

## Phase 8: Community Release & Ecosystem (Months 43-48)

**Goal:** 1.0 release, documentation, community onboarding.

### Team
- All hands on deck

### Workstreams

#### 8.1 Documentation (Months 43-45)
- Architecture documentation (complete)
- Module developer guide
- Site builder guide
- Migration guide
- API reference (rustdoc)
- **Deliverable:** Complete documentation set on wiki + rustdoc

#### 8.2 Packaging & Distribution (Months 43-44)
- Docker images (official)
- Binary releases (Linux, macOS, Windows)
- Package manager integration (apt, brew, cargo)
- **Deliverable:** `docker run drupal-rust` and `cargo install drupal-rust` work

#### 8.3 Example Site (Months 44-45)
- Reference site built with Drupal Rust
- Documentation site (dogfooding)
- **Deliverable:** Live site running Drupal Rust

#### 8.4 Community Onboarding (Months 45-48)
- Contributing guidelines
- Code review process
- Issue templates
- Module marketplace infrastructure
- **Deliverable:** 5+ external contributors with merged PRs

#### 8.5 1.0 Release (Months 47-48)
- Security review
- Final bug bash
- Release notes
- Blog post / announcement
- Conference talk submissions
- **Deliverable:** Drupal Rust 1.0.0 released

### Phase 8 Milestone: **1.0 Release** (End of Month 48)
- [ ] Documentation complete and accurate
- [ ] Docker/binary/cargo distribution works
- [ ] 10+ modules available (core + contrib rewrites)
- [ ] 5+ external contributors
- [ ] Security review passed
- [ ] 1.0.0 tagged and released
- [ ] At least 3 production sites running Drupal Rust

---

## Dependency Graph

```
Phase 0 ──→ Phase 1 ──→ Phase 2 ──→ Phase 3 ──→ Phase 5
              │            │            │            │
              │            │            │            ↓
              └──→ Phase 4 ←┘            │       Phase 6
                    │                    │            │
                    └────────────────────┴──→ Phase 7
                                                   │
                                                   ↓
                                              Phase 8
```

## Critical Path

The critical path is: Phase 0 → Phase 1 → Phase 2 → Phase 3 → Phase 5 → Phase 6 → Phase 7 → Phase 8

Phase 4 (Config/Form) can run in parallel with Phase 3 (Render/Theme) from Month 21 onward, as they have different dependencies.

## Resource Allocation Over Time

```
Months 1-3:   2.5 FTE  (Phase 0)
Months 4-8:   3 FTE    (Phase 1)
Months 9-14:  4 FTE    (Phase 2)
Months 15-20: 3.5 FTE  (Phase 3)
Months 21-26: 3.5 FTE  (Phase 4, parallel with Phase 3 tail end)
Months 27-32: 4 FTE    (Phase 5)
Months 33-38: 8 FTE    (Phase 6, all hands)
Months 39-42: 8 FTE    (Phase 7, all hands)
Months 43-48: 8 FTE    (Phase 8, all hands)
```

## Budget Estimate ( rough)

| Role | Months | Rate | Cost |
|------|--------|------|------|
| Core architect | 48 | $15K/mo | $720K |
| Subsystem lead × 3 | 42 each | $12K/mo | $1.51M |
| Infrastructure engineer | 48 | $12K/mo | $576K |
| Module compat engineer | 24 | $11K/mo | $264K |
| Migration engineer | 12 | $11K/mo | $132K |
| Test engineer | 36 | $10K/mo | $360K |
| **Total (salaries)** | | | **~$3.56M** |
| Infrastructure (CI, hosting, tools) | | | $200K |
| **Grand total** | | | **~$3.76M** |

---

*Last updated: December 2026*
