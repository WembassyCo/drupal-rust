# Migration Path

> **Last Updated:** December 2026  
> **Goal:** Enable existing Drupal 11 sites to migrate to Drupal Rust with minimal data loss and downtime.

---

## Overview

Migration from Drupal PHP to Drupal Rust follows a four-track approach:

1. **Database compatibility** — Drupal Rust reads/writes the same database schema
2. **Config migration** — YAML config converts to TOML format
3. **Module mapping** — Contrib modules mapped to Rust equivalents or WASM compat
4. **Content migration** — Entities migrate via direct DB access (same schema = no migration needed)

```
Drupal PHP Site
    │
    ├── Database ────────→ Same schema (compatible)
    ├── Config (YAML) ───→ Convert to TOML
    ├── Contrib modules ─→ Rust equivalents OR WASM sandbox
    └── Custom modules ──→ Manual rewrite (or WASM sandbox)
    │
    ↓
Drupal Rust Site
```

---

## Track 1: Database Compatibility

### The Good News

Drupal Rust is designed to use the **same database schema** as Drupal 11. This means:

- `node`, `node_field_data`, `node_revision`, `node_field_revision` tables — same structure
- `users`, `users_field_data` — same structure
- `taxonomy_term_data`, `taxonomy_term_field_data` — same structure
- `node__field_*` (field data tables) — same structure
- `config` table (config storage) — same structure
- `cache_*` tables — same structure (but different cache content)
- `url_alias` / `path_alias` table — same structure
- `watchdog` / `dblog` table — same structure

**In most cases, you do not need to migrate content.** Point Drupal Rust at the existing database.

### Schema Validation

Before switching, run a compatibility check:

```bash
$ drush-rs migrate:check-schema --db-url=mysql://user:pass@host/drupal_db

✓ node table: Compatible
✓ node_field_data: Compatible
✓ users: Compatible
✓ users_field_data: Compatible
✓ taxonomy_term_data: Compatible
✓ node__field_body: Compatible
✓ node__field_image: Compatible
⚠ node__field_custom: Table exists but field type 'custom_php_field' has no Rust implementation
✗ queue: Schema differs (Rust uses different queue table structure)
```

### Schema Differences

A few tables differ between Drupal PHP and Drupal Rust:

| Table | Drupal PHP | Drupal Rust | Migration |
|-------|-----------|-------------|-----------|
| `cache_*` | Serialized PHP objects | Bincode-serialized Rust structs | Truncate caches, let Drupal Rust rebuild |
| `queue` | Drupal Queue API | Rust async job queue | Drain queue before migration |
| `semaphore` | Variable-based locks | In-memory locks | Drop table, recreated automatically |
| `flood` | IP flood control | Rate limiter (in-memory + Redis) | Drop table |
| `key_value_*` | Key-value store | TOML files or Redis | Export and convert |
| `router` | Compiled route table | In-memory route table | Rebuild at startup |
| `container*` | Compiled DI container | In-memory service container | Rebuild at startup |

### Migration Steps

```bash
# 1. Put site in maintenance mode
drush php:eval '\Drupal::state()->set("system.maintenance_mode", TRUE);'

# 2. Export config (from Drupal PHP)
drush config:export --directory=/tmp/config-export

# 3. Drain queues
drush queue:run --all

# 4. Stop Drupal PHP
systemctl stop nginx  # or apache

# 5. Run schema compatibility check
drush-rs migrate:check-schema --db-url=mysql://user:pass@host/drupal_db

# 6. Apply schema patches (if any)
drush-rs migrate:schema --db-url=mysql://user:pass@host/drupal_db

# 7. Convert config YAML → TOML
drush-rs migrate:config --from=/tmp/config-export --to=config/sync

# 8. Import config into Drupal Rust
drush-rs config:import --directory=config/sync

# 9. Clear caches
drush-rs cache:rebuild

# 10. Start Drupal Rust
./drupal-rust --db-url=mysql://user:pass@host/drupal_db &

# 11. Test the site
curl http://localhost:8080/

# 12. Take out of maintenance mode
drush-rs state:set system.maintenance_mode false
```

---

## Track 2: Config Migration

### YAML → TOML Conversion

Drupal PHP config (YAML):
```yaml
# system.site.yml
name: 'My Site'
slogan: ''
mail: admin@example.com
page:
  403: ''
  404: ''
  front: /node
module:
  node: 0
  system: 0
theme:
  bartik: 0
```

Drupal Rust config (TOML):
```toml
# system.site.toml
name = "My Site"
slogan = ""
mail = "admin@example.com"
[page]
403 = ""
404 = ""
front = "/node"
[module]
node = 0
system = 0
[theme]
bartik = 0
```

### Conversion Tool

```bash
$ drush-rs migrate:config --from=/tmp/config-export --to=config/sync

Converting config files: YAML → TOML
✓ system.site.yml → system.site.toml
✓ node.type.article.yml → node.type.article.toml
✓ field.field.node.article.body.yml → field.field.node.article.body.toml
✓ views.view.frontpage.yml → views.view.frontpage.toml
⚠ core.extension.yml: Module 'php_filter' has no Rust equivalent — will be disabled
✓ user.role.authenticated.yml → user.role.authenticated.toml
...
Converted 342 config files. 1 warning.
```

### Config Schema Migration

Drupal PHP config schemas (in `config/schema/*.yml`) define the expected structure and types. Drupal Rust uses TOML schemas:

```bash
$ drush-rs migrate:schema --from=/drupal/config/schema --to=config/schema

Converting config schemas: YAML → TOML
✓ core.data_types.yml → core.data_types.toml
✓ system.site.yml → system.site.toml
...
Converted 128 schema files.
```

### Key Differences

| Feature | Drupal PHP (YAML) | Drupal Rust (TOML) |
|---------|-------------------|---------------------|
| Booleans | `true`/`false` or `yes`/`no` | `true`/`false` only |
| Null values | `null` or `~` | Not supported (use empty string or omit key) |
| Nested arrays | `key: [a, b, c]` | `key = ["a", "b", "c"]` |
| Multi-line strings | `\|` or `>` block scalars | Triple-quoted strings `"""..."""` |
| Anchors/refs | `&anchor` / `*ref` | Not supported (use config includes or duplication) |

---

## Track 3: Module Mapping

### The Mapping Process

```bash
$ drush-rs migrate:module-map --source=/drupal

Analyzing installed modules...

┌─────────────────────────┬──────────────────────────┬───────────────────┐
│ PHP Module              │ Rust Equivalent           │ Status            │
├─────────────────────────┼──────────────────────────┼───────────────────┤
│ views                   │ drupal-views (core)       │ ✅ Native         │
│ pathauto                │ drupal-pathauto           │ ✅ Native         │
│ token                   │ drupal-token              │ ✅ Native         │
│ metatag                 │ drupal-metatag            │ ✅ Native         │
│ redirect                │ drupal-redirect           │ ✅ Native         │
│ webform                 │ drupal-webform            │ ✅ Native         │
│ paragraphs              │ drupal-paragraphs         │ ✅ Native         │
│ ckeditor5               │ drupal-ckeditor           │ ✅ Native         │
│ field_group             │ drupal-field-group        │ ✅ Native         │
│ simple_sitemap          │ drupal-sitemap            │ ✅ Native         │
│ admin_toolbar           │ drupal-admin-toolbar      │ ✅ Native         │
│ search_api              │ drupal-search-api         │ ⚠️ Partial        │
│ devel                   │ drupal-devel              │ ✅ Native         │
│ custom_module_x         │ (no equivalent)           │ ❌ Needs rewrite  │
│ custom_module_y         │ (no equivalent)           │ 🔶 WASM compat    │
└─────────────────────────┴──────────────────────────┴───────────────────┘

Summary: 12 native, 1 partial, 1 needs rewrite, 1 WASM compatible
```

### Module Categories

#### Native Rust Equivalents (No Action Needed)

These modules have been rewritten in Rust. Install the Rust version:

```bash
drush-rs module:install pathauto token metatag redirect webform
```

#### Partial Equivalents (Some Features Missing)

The Rust version covers core functionality but may lack edge-case features:

| Module | What's Missing |
|--------|---------------|
| search_api | Solr backend (database backend only in v1.0) |
| paragraphs | Drag-and-drop UI (backend works, UI is basic) |
| views | Some style plugins (REST export, attachments) |

#### Needs Manual Rewrite

Custom modules written in PHP need to be rewritten in Rust. The conversion tool generates a skeleton:

```bash
$ drush-rs module:convert --from=/drupal/modules/custom/my_module

Generating Rust module skeleton...
✓ Created modules/my_module/module.toml
✓ Created modules/my_module/src/lib.rs
✓ Created modules/my_module/Cargo.toml
✓ Generated hook stubs:
  - my_module_entity_insert → impl EntityInsertHook
  - my_module_form_alter → impl FormAlterHook
  - my_module_theme → ThemeHook registration
✓ Generated route definitions from my_module.routing.yml

Next steps:
1. Implement the trait methods in src/lib.rs
2. Build: cargo build -p my_module
3. Install: drush-rs module:install my_module
```

#### WASM Compatibility (No Rewrite Needed)

For modules that can't be rewritten but must run:

```bash
$ drush-rs module:install --wasm legacy_module

Module 'legacy_module' will run in WASM PHP sandbox.
Performance warning: WASM modules have ~5-10× overhead.
```

---

## Track 4: Content Migration

### Direct Database Compatibility

Since Drupal Rust uses the same database schema, content migration is typically **not needed**. The same `node`, `user`, `taxonomy_term`, and field tables are read and written by both systems.

### What Needs Migration

| Data Type | Migration Required? | Notes |
|-----------|---------------------|-------|
| Nodes | ❌ No | Same schema |
| Users | ❌ No | Same schema (password hashes compatible) |
| Taxonomy terms | ❌ No | Same schema |
| Files | ❌ No | Same schema + same filesystem paths |
| Custom entities | ❌ No | Same schema (if using standard entity storage) |
| Config entities | ✅ Yes | YAML → TOML conversion |
| Cache data | ✅ Yes | Truncate and rebuild (different serialization) |
| Queue data | ✅ Yes | Drain before migration (different queue format) |
| Temporary data | ✅ Yes | `key_value_*` tables need conversion |
| Search index | ✅ Yes | Rebuild (different index format) |

### Content Migration Tool (For Non-Compatible Schemas)

If the database has non-standard tables or custom field types without Rust implementations:

```bash
$ drush-rs migrate:content \
    --from-db=mysql://user:pass@host/drupal_db \
    --to-db=mysql://user:pass@host/drupal_rust_db \
    --entity-types=node,user,taxonomy_term \
    --batch-size=100

Migrating content...
✓ node: 10,000/10,000 (100%)
✓ user: 1,000/1,000 (100%)
✓ taxonomy_term: 50,000/50,000 (100%)
⚠ node__field_custom: 10,000 records skipped (field type 'custom_php_field' not implemented)

Migration complete: 61,000 entities migrated. 10,000 records skipped.
```

---

## Migration Scenarios

### Scenario 1: Simple Site (Standard Drupal, Top 20 Contrib Modules)

**Effort:** 1-2 hours  
**Downtime:** 30 minutes

```bash
# 1. Export config
drush config:export --directory=/tmp/config

# 2. Convert config
drush-rs migrate:config --from=/tmp/config --to=config/sync

# 3. Check module compatibility
drush-rs migrate:module-map --source=/drupal

# 4. Point Drupal Rust at existing database
# 5. Import config
drush-rs config:import

# 6. Clear caches
drush-rs cache:rebuild

# 7. Done
```

### Scenario 2: Medium Site (Custom Modules, Some Custom Fields)

**Effort:** 2-4 weeks (custom module rewrites)  
**Downtime:** 1 hour (cutover)

```bash
# 1. Audit modules
drush-rs migrate:module-map --source=/drupal

# 2. Convert custom modules (manual)
drush-rs module:convert --from=/drupal/modules/custom/*
# ... implement trait methods in Rust ...

# 3. Test locally against database copy
cpdump drupal_db | mysql drupal_rust_test
./drupal-rust --db-url=mysql://user:pass@host/drupal_rust_test

# 4. Cutover:
#    - Maintenance mode
#    - Export/convert config
#    - Stop PHP, start Rust
#    - Import config
#    - Rebuild caches
```

### Scenario 3: Complex Site (Custom Entities, External Integrations, Custom Theme)

**Effort:** 1-3 months  
**Downtime:** 2 hours (with parallel running)

```bash
# 1. Full audit
drush-rs migrate:audit --source=/drupal

# 2. Rewrite custom modules (parallel development)
# 3. Rewrite custom theme (Twig → Tera)
drush-rs migrate:theme --from=/drupal/themes/custom/mytheme

# 4. Run both sites in parallel (read-only PHP, read-write Rust)
# 5. Gradual cutover:
#    - Route specific paths to Rust (nginx split)
#    - Monitor for issues
#    - Switch fully when confident
```

---

## Theme Migration

### Twig → Tera Conversion

Most Twig templates convert to Tera with minimal changes:

| Twig Feature | Tera Equivalent | Manual Changes Needed? |
|--------------|-----------------|------------------------|
| `{{ variable }}` | `{{ variable }}` | No |
| `{% if %}` | `{% if %}` | No |
| `{% for %}` | `{% for %}` | No |
| `{% extends %}` | `{% extends %}` | No |
| `{% block %}` | {% block %}` | No |
| `{{ x\|raw }}` | `{{ x\|safe }}` | Yes (filter name) |
| `{{ x\|date('Y') }}` | `{{ x\|date("%Y") }}` | Yes (format string) |
| `{% trans %}` | `{{ _("text") }}` | Yes (syntax) |
| `{{ path() }}` | `{{ url() }}` | Yes (function name) |
| `drupal_*()` functions | Custom Tera functions | Yes (register in theme engine) |

### Conversion Tool

```bash
$ drush-rs migrate:theme --from=/drupal/themes/custom/mytheme

Converting Twig → Tera templates...
✓ html.html.twig → html.tera (0 manual changes)
✓ page.html.twig → page.tera (0 manual changes)
✓ node--article--teaser.html.twig → node--article--teaser.tera (2 manual changes)
⚠ field--field_image.html.twig → field--field_image.tera (1 manual change needed: |raw → |safe)

Converted 45 templates. 3 need manual review.
```

---

## Pre-Migration Checklist

- [ ] Database schema compatibility check passed
- [ ] All contrib modules have Rust equivalents or WASM compat
- [ ] Custom modules rewritten or marked for WASM compat
- [ ] Config exported and converted to TOML
- [ ] Theme templates converted to Tera
- [ ] Files directory accessible at same path
- [ ] Database backup taken
- [ ] Maintenance page ready
- [ ] DNS / reverse proxy configured for Drupal Rust port
- [ ] Cron jobs updated (drush → drush-rs)
- [ ] Monitoring / alerting updated
- [ ] Rollback plan documented

## Rollback Plan

If Drupal Rust has critical issues after migration:

```bash
# 1. Stop Drupal Rust
kill $(pidof drupal-rust)

# 2. Restore any schema changes
mysql drupal_db < /tmp/schema-rollback.sql

# 3. Start Drupal PHP
systemctl start nginx  # or apache
drush cr

# 4. Take out of maintenance mode
drush php:eval '\Drupal::state()->set("system.maintenance_mode", FALSE);'
```

**Note:** Since content stays in the same database, rollback is straightforward. Only config and cache need to be restored. Config in YAML format can be re-imported to Drupal PHP.

---

## Testing Migration

### Dry Run

```bash
$ drush-rs migrate:dry-run --source=/drupal --target=/tmp/test-rust

Dry run migration:
✓ Schema: Compatible (0 issues)
✓ Config: 342 files convertible (0 issues)
⚠ Modules: 1 module needs rewrite (custom_module_x)
⚠ Modules: 1 module will use WASM compat (legacy_module_y)
✓ Content: 61,000 entities readable (0 issues)
✓ Theme: 45 templates convertible (3 need manual review)

Estimated migration time: 2-4 weeks (custom module rewrite)
Estimated downtime: 1 hour
```

### Staging Migration

Always test migration on a staging copy:

```bash
# 1. Copy database
mysqldump drupal_db | mysql drupal_staging

# 2. Copy files
cp -r /drupal/files /staging/files

# 3. Run migration on staging
drush-rs migrate:run --source=/drupal --db-url=mysql://user:pass@host/drupal_staging

# 4. Test thoroughly
curl http://staging:8080/
drush-rs status
drush-rs watchdog:show --count=100

# 5. If successful, proceed to production migration
```

---

*Last updated: December 2026*
