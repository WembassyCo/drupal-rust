# Module Dependency Map

> **Last Updated:** December 2026  
> **Scope:** Top 20 contrib modules + core modules critical for compatibility

---

## Overview

Drupal has ~50,000 contrib modules. We cannot rewrite all of them. This document maps the top 20 contrib modules (by install base) to the Drupal Rust core system, defines their rewrite priority, and identifies dependencies.

### Priority Levels

| Priority | Definition | Target |
|----------|-----------|--------|
| **P0** | Required for basic site functionality | Phase 2-3 (native Rust) |
| **P1** | Required for most production sites | Phase 5 (native Rust) |
| **P2** | Important but not blocking | Phase 5-6 (native Rust) |
| **P3** | Long-tail, WASM compat acceptable | Phase 5+ (WASM or deferred) |

---

## Core Modules (Built into Drupal Rust)

These are not "modules" in the traditional sense — they're core crates that ship with the binary.

| Drupal Module | Rust Crate | Priority | Notes |
|---------------|-----------|----------|-------|
| system | `drupal-core` | P0 | Bootstrap, config, module management |
| user | `drupal-auth` | P0 | Users, sessions, roles, permissions |
| node | `drupal-entity` (node impl) | P0 | Content entity type |
| field | `drupal-entity` (field impl) | P0 | Field API |
| text | `drupal-entity` (text field) | P0 | Text field types |
| filter | `drupal-render` (filter impl) | P0 | Text processing filters |
| config | `drupal-config` | P0 | Config management |
| dblog | `drupal-core` (logging) | P0 | Database logging |
| block | `drupal-render` (block impl) | P1 | Block placement system |
| menu_link_content | `drupal-entity` (menu impl) | P1 | Custom menu links |
| menu_ui | `drupal-entity` (menu impl) | P1 | Menu management UI |
| taxonomy | `drupal-entity` (taxonomy impl) | P1 | Taxonomy vocabularies/terms |
| file | `drupal-entity` (file impl) | P1 | File entity type |
| image | `drupal-entity` (image impl) | P1 | Image field type + styles |
| datetime | `drupal-entity` (datetime impl) | P1 | Date/time field type |
| link | `drupal-entity` (link impl) | P1 | Link field type |
| entity_reference | `drupal-entity` (ref impl) | P1 | Entity reference field |
| views | `drupal-views` | P1 | Query builder + display system |
| search | `drupal-search` | P2 | Search indexing |
| comment | `drupal-entity` (comment impl) | P2 | Comment entity type |
| content_translation | `drupal-entity` (translation) | P2 | Content translation UI |
| language | `drupal-i18n` | P2 | Language management |
| locale | `drupal-i18n` | P2 | Interface translation |
| path | `drupal-path` | P1 | Path aliases |
| path_alias | `drupal-path` | P1 | Path alias storage |
| shortcut | `drupal-core` | P3 | Shortcut links |
| history | `drupal-core` | P3 | Node read history |
| statistics | `drupal-core` | P3 | Node view statistics |
| syslog | `drupal-core` | P3 | Syslog logging |
| tour | `drupal-core` | P3 | Guided tours |
| help | `drupal-core` | P3 | Help system |
| toolbar | `drupal-admin` | P2 | Admin toolbar |
| rdf | — | P3 | Dropped (RDFa support, low adoption) |
| aggregator | — | P3 | Dropped (RSS aggregation, niche) |
| book | — | P3 | Deferred (book outline, complex) |
| forum | — | P3 | Deferred (forum module, niche) |
| contact | `drupal-core` | P3 | Contact forms |
| quickedit | — | P3 | Dropped (in-place editing, complex) |

---

## Top 20 Contrib Modules — Rewrite Plan

### 1. Views (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~95% of Drupal sites |
| **Drupal dependency** | Core (shipped with Drupal 11) |
| **Rust crate** | `drupal-views` |
| **Phase** | Phase 2-3 (core functionality) |
| **Effort** | Large (3-4 months) |

**What it does:** Query builder for entities, display as pages/blocks/feeds, exposed filters, sorting, pagination, relationships.

**Rust implementation:**
```rust
pub struct View {
    pub id: String,
    pub display: Vec<Display>,
    pub query: ViewQuery,
    pub filters: Vec<Filter>,
    pub sorts: Vec<Sort>,
    pub pager: Option<Pager>,
}

pub struct ViewQuery {
    pub base_table: String,       // "node_field_data"
    pub fields: Vec<ViewField>,
    pub relationships: Vec<Relationship>,
    pub conditions: Vec<Condition>,
    pub group_by: bool,
}
```

**Dependencies:** Entity system, Field system, Render pipeline, Theme system

**Key challenge:** Views' plugin system (display plugins, style plugins, row plugins, query plugins, filter plugins) needs to map to Rust traits with runtime registration.

---

### 2. Pathauto (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~85% |
| **Rust crate** | `drupal-pathauto` |
| **Phase** | Phase 5 |
| **Effort** | Small (2-3 weeks) |

**What it does:** Automatically generates URL aliases for content based on patterns.

**Rust implementation:**
```rust
pub struct PathautoGenerator {
    pub patterns: Vec<AliasPattern>,
}

pub struct AliasPattern {
    pub entity_type: String,
    pub bundle: Option<String>,
    pub pattern: String,          // "/[node:title]/[node:field_category]"
    pub conditions: Vec<Condition>,
}
```

**Dependencies:** Path alias system (core), Token system, Entity system

---

### 3. Token (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~80% |
| **Rust crate** | `drupal-token` |
| **Phase** | Phase 5 |
| **Effort** | Medium (1-2 months) |

**What it does:** Provides token replacement system (`[node:title]`, `[user:mail]`, `[site:name]`).

**Rust implementation:**
```rust
pub struct TokenRegistry {
    pub tokens: HashMap<String, Box<dyn TokenProvider>>,
}

#[async_trait]
pub trait TokenProvider: Send + Sync {
    fn token_type(&self) -> &str;        // "node"
    fn tokens(&self) -> Vec<TokenDef>;
    async fn replace(&self, token: &str, entity: &dyn Entity) -> Option<String>;
}
```

**Dependencies:** Entity system. Many other modules depend on Token.

---

### 4. Metatag (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~70% |
| **Rust crate** | `drupal-metatag` |
| **Phase** | Phase 5 |
| **Effort** | Medium (1 month) |

**What it does:** Manages meta tags (Open Graph, Twitter Cards, Schema.org) on entities.

**Rust implementation:** Field formatter that outputs `<meta>` tags in page header. Uses Token for pattern replacement.

**Dependencies:** Token, Entity system, Render pipeline

---

### 5. Redirect (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~65% |
| **Rust crate** | `drupal-redirect` |
| **Phase** | Phase 5 |
| **Effort** | Small (2-3 weeks) |

**What it does:** Manages HTTP redirects (301, 302) with conditions.

**Rust implementation:** Middleware layer that checks redirect table before routing.

**Dependencies:** Router, Database

---

### 6. Webform (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~60% |
| **Rust crate** | `drupal-webform` |
| **Phase** | Phase 5 |
| **Effort** | Large (2-3 months) |

**What it does:** Form builder, submissions, email notifications, export.

**Rust implementation:** Built on top of Form API. Webform is essentially a dynamic form builder + submission storage. The form builder is the core effort.

**Dependencies:** Form API, Entity system (submissions), Email sending, Token

---

### 7. Admin Toolbar (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~55% |
| **Rust crate** | `drupal-admin-toolbar` |
| **Phase** | Phase 5 |
| **Effort** | Small (1-2 weeks) |

**What it does:** Enhances admin toolbar with dropdown menus.

**Rust implementation:** Theme/CSS enhancement. Minimal backend logic.

**Dependencies:** Toolbar (core), Theme system

---

### 8. CTools (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~50% |
| **Rust crate** | Various (split functionality) |
| **Phase** | Phase 5 |
| **Effort** | Medium (1-2 months) |

**What it does:** "Chaos Tools" — a grab bag of utilities used by Views, Panels, and other modules. Includes: modal dialogs, AJAX commands, object caching, exportables, plugins.

**Rust implementation:** Most CTools functionality is either in core (AJAX, modals) or unnecessary (exportables are config entities in Drupal 11). We split remaining utilities into core crates.

**Dependencies:** Various

---

### 9. Libraries API (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~45% |
| **Rust crate** | `drupal-asset` |
| **Phase** | Phase 5 |
| **Effort** | Small (1 week) |

**What it does:** Manages third-party JS/CSS libraries (jQuery plugins, etc.).

**Rust implementation:** Asset library system in core already handles this. Libraries API becomes a thin compatibility layer.

**Dependencies:** Asset system (core)

---

### 10. Paragraphs (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~45% |
| **Rust crate** | `drupal-paragraphs` |
| **Phase** | Phase 5 |
| **Effort** | Large (2-3 months) |

**What it does:** Entity reference field that allows creating "paragraph" entities inline (nested content blocks).

**Rust implementation:** Complex because it requires inline entity form rendering, nested entity references, and drag-and-drop ordering. Built on Entity Reference field + Form API.

**Dependencies:** Entity system, Field system, Form API, Entity Reference

---

### 11. Field Group (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~40% |
| **Rust crate** | `drupal-field-group` |
| **Phase** | Phase 5 |
| **Effort** | Small (2-3 weeks) |

**What it does:** Groups fields into tabs, accordions, fieldsets on entity forms and displays.

**Rust implementation:** Form element wrapper. Uses Form API's container/fieldset elements.

**Dependencies:** Field system, Form API, Render pipeline

---

### 12. IMCE (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~35% |
| **Rust crate** | `drupal-imce` |
| **Phase** | Phase 5-6 |
| **Effort** | Medium (1 month) |

**What it does:** File/image browser for WYSIWYG editors.

**Rust implementation:** File entity management + HTTP endpoints for browse/upload. Frontend is JavaScript (can reuse existing JS).

**Dependencies:** File entity (core), Image styles (core)

---

### 13. WYSIWYG / CKEditor (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~90% (via core CKEditor 5) |
| **Rust crate** | `drupal-ckeditor` |
| **Phase** | Phase 5 |
| **Effort** | Medium (1-2 months) |

**What it does:** Rich text editor integration. CKEditor 5 is in Drupal core.

**Rust implementation:** CKEditor 5 is JavaScript — it runs in the browser. The Rust backend just needs to:
1. Store formatted text (text field type, already in core)
2. Provide the editor configuration to the frontend
3. Handle file uploads from the editor
4. Apply text format filters on output

**Dependencies:** Text field (core), Filter (core), File (core)

---

### 14. Search API (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~35% |
| **Rust crate** | `drupal-search-api` |
| **Phase** | Phase 5-6 |
| **Effort** | Large (2-3 months) |

**What it does:** Abstract search backend (Solr, Elasticsearch, database) with indexing pipeline.

**Rust implementation:**
```rust
pub struct SearchIndex {
    pub datasource: Box<dyn Datasource>,
    pub processor: Vec<Arc<dyn ItemProcessor>>,
    pub backend: Arc<dyn SearchBackend>,
}
```

**Dependencies:** Entity system, Field system, Queue system

---

### 15. Rules (P3)

| Property | Value |
|----------|-------|
| **Install base** | ~30% |
| **Rust crate** | `drupal-rules` |
| **Phase** | Phase 6+ (deferred) |
| **Effort** | Large (3+ months) |

**What it does:** Event-condition-action rules engine.

**Rust implementation:** Event system + condition evaluation + action execution. Maps well to the hook/trait registry system.

**Dependencies:** Hook system, Entity system, Config system

---

### 16. Display Suite (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~25% |
| **Rust crate** | `drupal-display-suite` |
| **Phase** | Phase 5-6 |
| **Effort** | Medium (1-2 months) |

**What it does:** Custom layout builder for entity displays.

**Rust implementation:** Layout plugins + field display management. Built on Render pipeline.

**Dependencies:** Render pipeline, Field system, Entity system

---

### 17. Devel (P2)

| Property | Value |
|----------|-------|
| **Install base** | ~60% (dev environments) |
| **Rust crate** | `drupal-devel` |
| **Phase** | Phase 6 |
| **Effort** | Small (2-3 weeks) |

**What it does:** Developer tools (query log, cache inspection, entity info, etc.).

**Rust implementation:** Tracing-based query logging, cache metadata display, service container inspector. Mostly CLI + debug middleware.

**Dependencies:** Database, Cache system, Service container

---

### 18. Migrate (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~40% (migration projects) |
| **Rust crate** | `drupal-migrate` |
| **Phase** | Phase 6 |
| **Effort** | Large (2-3 months) |

**What it does:** Framework for migrating data from Drupal 6/7/10 to 11.

**Rust implementation:** Source → Process → Pipeline → Destination. Built on async streams.

**Dependencies:** Entity system, Config system, Database

---

### 19. GraphQL (P3)

| Property | Value |
|----------|-------|
| **Install base** | ~20% |
| **Rust crate** | `drupal-graphql` |
| **Phase** | Phase 6+ (deferred) |
| **Effort** | Large (3+ months) |

**What it does:** GraphQL API for Drupal entities.

**Rust implementation:** Use `async-graphql` crate. Schema generation from entity types.

**Dependencies:** Entity system, Field system, Router

---

### 20. Simple XML Sitemap (P1)

| Property | Value |
|----------|-------|
| **Install base** | ~40% |
| **Rust crate** | `drupal-sitemap` |
| **Phase** | Phase 5 |
| **Effort** | Small (2-3 weeks) |

**What it does:** Generates XML sitemaps for SEO.

**Rust implementation:** Cron job that queries entities, generates XML, caches output. Straightforward.

**Dependencies:** Entity system, Cron, Cache system

---

## Module Dependency Graph

```
                    Token ──→ Pathauto
                      │         │
                      ├─→ Metatag
                      │
Entity ──→ Field ──→ Views ──→ Search API
  │         │
  │         ├─→ Paragraphs ──→ Field Group
  │         │
  │         ├─→ Webform
  │         │
  └─→ Path Alias ──→ Redirect
  
CKEditor ──→ Text Field ──→ Filter
     │
     └─→ File ──→ Image ──→ IMCE

Migrate ──→ Entity ──→ Config
```

---

## Rewrite Schedule

| Phase | Modules | Count |
|-------|---------|-------|
| Phase 2-3 (core) | node, user, field, text, file, image, link, datetime, entity_reference, taxonomy, path | 11 |
| Phase 3 (render) | block, views (basic), filter | 3 |
| Phase 4 (config/form) | menu_ui, content_translation, language | 3 |
| Phase 5 (contrib) | Pathauto, Token, Metatag, Redirect, Webform, Admin Toolbar, Paragraphs, CKEditor, Simple XML Sitemap, Field Group | 10 |
| Phase 5-6 | Search API, Display Suite, IMCE, Libraries API, Devel, Migrate | 6 |
| Phase 6+ (deferred) | Rules, GraphQL, CTools (remaining) | 3 |

---

*Last updated: December 2026*
