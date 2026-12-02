# PRD: Core Architecture

> **Document Status:** Draft 1  
> **Last Updated:** December 2026  
> **Owner:** Core Architect  

---

## Table of Contents

1. [Routing (Axum)](#1-routing-axum)
2. [Middleware Pipeline](#2-middleware-pipeline)
3. [Service Container / Dependency Injection](#3-service-container--dependency-injection)
4. [Hook System → Trait Registry](#4-hook-system--trait-registry)
5. [Entity System](#5-entity-system)
6. [Field System](#6-field-system)
7. [Render Pipeline](#7-render-pipeline)
8. [Theme System (Twig Replacement)](#8-theme-system-twig-replacement)
9. [Config Management](#9-config-management)
10. [Database Abstraction](#10-database-abstraction)
11. [Form API](#11-form-api)
12. [Cache System](#12-cache-system)
13. [Session & Authentication](#13-session--authentication)
14. [CLI (Drush Replacement)](#14-cli-drush-replacement)
15. [Module System](#15-module-system)

---

## 1. Routing (Axum)

### Requirements

- URL routing with named parameters (`/node/{node}`, `/user/{user}/edit`)
- HTTP method-specific handlers (GET, POST, PATCH, DELETE)
- Route access checking (permissions, custom access callbacks)
- Route grouping and prefixing (admin routes, API routes)
- Route generation (reverse routing: name → URL)
- Multi-format responses (HTML, JSON, JSON:API, XML)
- Subrequest handling (internal routing within a request)

### Design

Drupal's routing is built on Symfony Routing. We replace it with Axum's router, extended with Drupal-specific features.

```rust
// drupal-router/src/lib.rs

use axum::{Router, routing::{get, post, patch, delete}, extract::Path};
use std::collections::HashMap;

/// A Drupal route definition (from .routing.yml equivalent)
#[derive(Debug, Clone, serde::Deserialize)]
pub struct RouteDefinition {
    pub path: String,
    pub defaults: RouteDefaults,
    pub requirements: RouteRequirements,
    pub methods: Vec<HttpMethod>,
    pub options: RouteOptions,
}

#[derive(Debug, Clone, serde::Deserialize)]
pub struct RouteDefaults {
    pub controller: String,        // "node.controller:view_node"
    pub title: String,             // Static title or title callback
    pub title_callback: Option<String>,
    pub format: Option<String>,    // "html", "json", "jsonapi"
}

#[derive(Debug, Clone, serde::Deserialize)]
pub struct RouteRequirements {
    pub permission: Option<String>,
    pub access: Option<String>,     // Custom access service
    pub method: Option<String>,
    pub node: Option<String>,       // \d+ parameter validation
}

/// The route registry, populated at bootstrap from all enabled modules
pub struct RouteRegistry {
    routes: HashMap<String, RouteDefinition>,  // route name → definition
    compiled: HashMap<String, CompiledRoute>,   // route name → regex
}

/// Axum integration
pub fn build_router(registry: &RouteRegistry, container: &ServiceContainer) -> Router {
    let mut router = Router::new();
    
    for (name, route) in &registry.routes {
        let handler = build_handler(name, route, container.clone());
        let method_router = match route.methods.first() {
            Some(HttpMethod::Get) => get(handler),
            Some(HttpMethod::Post) => post(handler),
            Some(HttpMethod::Patch) => patch(handler),
            Some(HttpMethod::Delete) => delete(handler),
            _ => get(handler),
        };
        router = router.route(&route.path, method_router);
    }
    
    router
}
```

### Route Definition Format

Instead of `.routing.yml`, routes are defined in module manifests:

```toml
# modules/node/module.toml
[[routes]]
name = "node.view"
path = "/node/{node}"
methods = ["GET"]
[routes.defaults]
controller = "node.controller:view_node"
title = "View"
[routes.requirements]
permission = "access content"
node = "\\d+"

[[routes]]
name = "node.add"
path = "/node/add/{node_type}"
methods = ["GET", "POST"]
[routes.defaults]
controller = "node.controller:add_form"
title_callback = "node.controller:add_title"
[routes.requirements]
permission = "create {node_type} content"
```

### Reverse Routing

```rust
pub trait RouteProvider {
    /// Generate a URL from a route name + parameters
    fn route(&self, name: &str, params: &HashMap<String, String>) -> Result<Url, RouteError>;
    
    /// Check if a route exists
    fn has_route(&self, name: &str) -> bool;
}
```

### Access Checking

Access checks are Tower middleware layers, not route callbacks:

```rust
pub struct AccessCheckLayer {
    checker: Arc<dyn AccessChecker>,
}

#[async_trait]
pub trait AccessChecker: Send + Sync {
    async fn check(&self, request: &Request, route: &RouteDefinition, account: &Account) -> AccessResult;
}

pub enum AccessResult {
    Allowed,
    Denied(String),      // Reason
    Neutral,             // Fall through to next checker
}
```

### Milestone

**Target:** Phase 1 (Months 4-8)  
**Deliverable:** Functional router with route loading, access checking, reverse routing  
**Success criteria:** Can define routes in module manifests, serve HTTP responses, pass route parameter validation

---

## 2. Middleware Pipeline

### Requirements

- Request middleware (before handler): auth, locale, maintenance mode
- Response middleware (after handler): cache headers, content negotiation
- Conditional middleware (applied per-route)
- Middleware ordering with explicit priority

### Design

Built on Tower's `Layer` and `Service` traits:

```rust
// Drupal middleware stack (outermost to innermost)
pub fn drupal_middleware_stack(router: Router) -> Router {
    router
        .layer(tower_http::trace::TraceLayer::new_for_http())
        .layer(SecurityHeadersLayer::new())
        .layer(MaintenanceModeLayer::new())
        .layer(LocaleNegotiationLayer::new())
        .layer(SessionLayer::new(session_store))
        .layer(CsrfLayer::new())
        .layer(PageCacheLayer::new())       // Anonymous page cache
        .layer(CorsLayer::new())
}
```

### Key Middleware

| Middleware | Priority | Drupal Equivalent |
|------------|----------|-------------------|
| PageCache | 100 | `page_cache` module |
| Maintenance | 90 | `maintenance` subscriber |
| Session | 80 | `session` subscriber |
| Auth | 75 | `authentication` subscriber |
| CSRF | 70 | `csrf` token |
| Locale | 60 | `language_negotiator` |
| SecurityHeaders | 50 | Various response headers |
| Trace | 10 | Debug logging |

### Per-Route Middleware

Routes can specify required middleware:

```toml
[[routes]]
name = "api.collection"
path = "/api/{entity_type}"
methods = ["GET"]
middleware = ["jsonapi", "cors"]
```

---

## 3. Service Container / Dependency Injection

### Requirements

- Singleton services (database, cache, config factory)
- Factory services (entity storage, form builder)
- Service tags (event subscribers, access checkers)
- Service parameters (config values injected at compile/runtime)
- Service aliases (interface → implementation)

### Design

Drupal uses Symfony DI Container. We replace with a Rust-native container:

```rust
pub struct ServiceContainer {
    services: HashMap<TypeId, Box<dyn Any + Send + Sync>>,
    factories: HashMap<TypeId, Box<dyn Fn(&ServiceContainer) -> Box<dyn Any + Send + Sync> + Send + Sync>>,
    parameters: HashMap<String, ParameterValue>,
    tagged: HashMap<String, Vec<TypeId>>,
}

impl ServiceContainer {
    pub fn get<T: 'static>(&self) -> Option<&T> {
        self.services
            .get(&TypeId::of::<T>())
            .and_then(|s| s.downcast_ref::<T>())
    }
    
    pub fn create<T: 'static>(&self) -> Option<T> where T: Clone {
        self.factories
            .get(&TypeId::of::<T>())
            .and_then(|f| f(self).downcast_ref::<T>())
            .cloned()
    }
    
    pub fn tagged(&self, tag: &str) -> Vec<TypeId> {
        self.tagged.get(tag).cloned().unwrap_or_default()
    }
}
```

### Service Definition

```toml
# services.toml
[services.database]
class = "drupal_db::Database"
factory = "drupal_db::Database::from_config"

[services.cache.default]
class = "drupal_cache::CacheBin"
arguments = ["@database", "default"]

[services.entity_storage.node]
class = "drupal_entity::SqlEntityStorage"
arguments = ["@database", "@config.factory", "node"]
tags = ["entity.storage"]
```

### Bootstrapping

```rust
pub async fn bootstrap(config_dir: &Path) -> Result<ServiceContainer, BootstrapError> {
    let mut container = ServiceContainer::new();
    
    // 1. Load core services
    register_core_services(&mut container);
    
    // 2. Load module services
    for module in discover_modules(config_dir)? {
        if let Some(services) = module.services()? {
            container.register_services(services);
        }
    }
    
    // 3. Compile (resolve aliases, validate dependencies)
    container.compile()?;
    
    // 4. Initialize eager services
    container.initialize_eager().await?;
    
    Ok(container)
}
```

---

## 4. Hook System → Trait Registry

### The Problem

Drupal's hook system is its most PHP-specific feature:

```php
// node.module
function node_ENTITY_TYPE_insert($entity) { ... }

// Called via:
\Drupal::moduleHandler()->invokeAll('entity_insert', [$entity]);
```

This relies on:
- PHP function naming conventions (`{module}_{hook}`)
- Runtime function discovery via `get_defined_functions()`
- Procedural `.module` files loaded via `include_once`

There is no Rust equivalent. There cannot be a direct equivalent.

### Design: Trait Registry

Replace hooks with traits that modules implement. The registry collects all implementations at startup.

```rust
/// Trait for entity insert hook
#[async_trait]
pub trait EntityInsertHook: Send + Sync {
    async fn on_insert(&self, entity: &mut dyn Entity, context: &HookContext) -> Result<(), HookError>;
}

/// Registry collects all implementations
pub struct HookRegistry {
    entity_insert: Vec<Arc<dyn EntityInsertHook>>,
    entity_update: Vec<Arc<dyn EntityUpdateHook>>,
    entity_delete: Vec<Arc<dyn EntityDeleteHook>>,
    // ... one field per Drupal hook
}

impl HookRegistry {
    pub async fn invoke_entity_insert(&self, entity: &mut dyn Entity) -> Result<(), HookError> {
        let ctx = HookContext::new();
        for hook in &self.entity_insert {
            hook.on_insert(entity, &ctx).await?;
        }
        Ok(())
    }
}
```

### Module Registration

Modules register their hook implementations:

```rust
// modules/node/src/lib.rs

use drupal_core::hooks::{EntityInsertHook, EntityUpdateHook, HookContext};
use async_trait::async_trait;

pub struct NodeHooks;

#[async_trait]
impl EntityInsertHook for NodeHooks {
    async fn on_insert(&self, entity: &mut dyn Entity, _ctx: &HookContext) -> Result<(), HookError> {
        // Update node statistics, index for search, etc.
        Ok(())
    }
}

// Register via inventory (compile-time) or via manifest (runtime)
inventory::submit! {
    ModuleHook::new("node", || Arc::new(NodeHooks) as Arc<dyn EntityInsertHook>)
}
```

### Hook Alter Pattern

Drupal's `hook_alter` pattern (modifying data passed by reference) becomes explicit:

```rust
#[async_trait]
pub trait FormAlterHook: Send + Sync {
    async fn alter(&self, form: &mut FormBuilder, context: &FormAlterContext) -> Result<(), HookError>;
}

// In the form builder:
for alter_hook in &registry.form_alter {
    alter_hook.alter(&mut form, &ctx).await?;
}
```

### Module Weight / Ordering

Drupal modules have weights for hook ordering. We preserve this:

```rust
pub struct HookRegistration {
    module: String,
    weight: i32,
    implementation: Arc<dyn SomeHook>,
}

// Registry sorts by weight before invoking
fn sort_by_weight(registrations: &mut Vec<HookRegistration>) {
    registrations.sort_by_key(|r| r.weight);
}
```

### Limitations

- **No `get_defined_functions()` equivalent.** All hooks must be explicitly registered.
- **No `.module` files.** Hooks live in module crate `lib.rs` or dedicated `hooks.rs`.
- **No `hook_module_implements_alter()`.** Module implementation discovery is static.
- **Contrib module compatibility.** PHP modules using hooks need the compatibility layer (see [Architecture Decisions](Architecture-Decisions.md)).

### Performance Impact

Drupal PHP invokes hooks via `call_user_func_array()` with array unpacking — ~2-5μs per invocation. Rust trait dispatch is ~1-5ns. For a page with 200 hook invocations: **0.4ms → 0.001ms**.

---

## 5. Entity System

### Requirements

- Entity types: `node`, `user`, `taxonomy_term`, `file`, `comment`, `menu`, `block_content`, custom
- Bundles (sub-types): `node--article`, `node--page`
- Revisionable entities (node revisions)
- Translatable entities (content translation)
- Entity references (field_entity_reference)
- Entity storage backends: SQL (default), custom
- Entity view modes (full, teaser, RSS, custom)
- Entity form modes (default, custom)
- Programmatic entity CRUD: `Entity::create()`, `Entity::load()`, `Entity::save()`, `Entity::delete()`

### Design

```rust
/// Core entity trait
#[async_trait]
pub trait Entity: Send + Sync {
    fn entity_type(&self) -> &EntityType;
    fn bundle(&self) -> &str;
    fn id(&self) -> Option<i64>;
    fn uuid(&self) -> Option<&str>;
    fn label(&self) -> Option<&str>;
    fn langcode(&self) -> &str;
    
    fn get_field(&self, name: &str) -> Option<&FieldValue>;
    fn get_field_mut(&mut self, name: &str) -> Option<&mut FieldValue>;
    
    fn is_revisionable(&self) -> bool;
    fn is_translatable(&self) -> bool;
}

/// Entity type definition (from config)
#[derive(Debug, Clone, serde::Deserialize)]
pub struct EntityType {
    pub id: String,                    // "node"
    pub label: String,                 // "Content"
    pub class: String,                 // Rust struct name
    pub storage_type: String,          // "sql"
    pub revisionable: bool,
    pub translatable: bool,
    pub entity_keys: EntityKeys,
    pub bundles: HashMap<String, Bundle>,
}

#[derive(Debug, Clone, serde::Deserialize)]
pub struct EntityKeys {
    pub id: String,           // "nid"
    pub revision: String,     // "vid"
    pub bundle: String,       // "type"
    pub label: String,        // "title"
    pub uuid: String,         // "uuid"
    pub langcode: String,     // "langcode"
}

/// Entity storage trait
#[async_trait]
pub trait EntityStorage: Send + Sync {
    async fn load(&self, id: i64) -> Result<Option<Box<dyn Entity>>, StorageError>;
    async fn load_multiple(&self, ids: &[i64]) -> Result<HashMap<i64, Box<dyn Entity>>, StorageError>;
    async fn load_by_properties(&self, props: &HashMap<String, FieldValue>) -> Result<Vec<Box<dyn Entity>>, StorageError>;
    async fn save(&self, entity: &mut dyn Entity) -> Result<SaveResult, StorageError>;
    async fn delete(&self, ids: &[i64]) -> Result<(), StorageError>;
    async fn query(&self) -> EntityQuery;
}
```

### SQL Storage

```rust
pub struct SqlEntityStorage {
    db: Arc<sqlx::MySqlPool>,
    entity_type: EntityType,
    table_mapping: TableMapping,
}

pub struct TableMapping {
    pub base_table: String,         // "node"
    pub revision_table: String,     // "node_revision"
    pub data_table: String,         // "node_field_data"
    pub revision_data_table: String,// "node_field_revision"
}
```

### Entity Query

```rust
let articles = storage.query()
    .condition("type", "article")
    .condition("status", 1)
    .condition("field_category", vec![5, 12], "IN")
    .sort("created", "DESC")
    .range(0, 10)
    .execute()
    .await?;
```

### Runtime Type Registration

Drupal allows modules to define entity types at runtime (via `hook_entity_type_build`). We handle this at bootstrap:

```rust
pub async fn build_entity_types(registry: &HookRegistry) -> HashMap<String, EntityType> {
    let mut types = HashMap::new();
    
    // Core entity types
    types.insert("node".into(), NodeType::definition());
    types.insert("user".into(), UserType::definition());
    // ...
    
    // Module-provided entity types
    for builder in registry.entity_type_builders() {
        builder.build(&mut types);
    }
    
    types
}
```

---

## 6. Field System

### Requirements

- Base fields (id, uuid, langcode, bundle, label, status, created, changed, uid)
- Configurable fields (added via UI, stored in config)
- Field types: string, text, integer, boolean, entity_reference, image, file, link, datetime, list
- Field widgets (form input) and formatters (display)
- Field storage: shared table, dedicated table, per-field table
- Unlimited cardinality (multi-value fields)
- Field settings (max_length, allowed_values, etc.)

### Design

```rust
/// Field type trait
pub trait FieldType: Send + Sync {
    fn id(&self) -> &str;
    fn label(&self) -> &str;
    fn default_widget(&self) -> &str;
    fn default_formatter(&self) -> &str;
    fn schema(&self) -> FieldSchema;
    fn property_definitions(&self) -> HashMap<String, FieldProperty>;
}

/// Field value (dynamic, since fields are runtime-defined)
#[derive(Debug, Clone)]
pub enum FieldValue {
    String(String),
    Integer(i64),
    Boolean(bool),
    Float(f64),
    EntityRef(EntityReference),
    Image(ImageValue),
    File(FileValue),
    Link(LinkValue),
    DateTime(chrono::DateTime<chrono::Utc>),
    List(String),
    Null,
}

/// Field definition
#[derive(Debug, Clone, serde::Deserialize)]
pub struct FieldDefinition {
    pub field_name: String,          // "field_image"
    pub field_type: String,          // "image"
    pub entity_type: String,         // "node"
    pub bundle: Option<String>,      // "article"
    pub label: String,
    pub required: bool,
    pub translatable: bool,
    pub cardinality: i32,            // -1 = unlimited
    pub default_value: Vec<FieldValue>,
    pub settings: FieldSettings,
    pub storage: FieldStorageConfig,
}

/// Field storage (SQL)
pub struct FieldSqlStorage {
    pub table_name: String,          // "node__field_image"
    pub columns: HashMap<String, ColumnSchema>,
}
```

### Runtime Field Type Registry

```rust
pub struct FieldTypeRegistry {
    types: HashMap<String, Arc<dyn FieldType>>,
}

impl FieldTypeRegistry {
    pub fn register(&mut self, field_type: Arc<dyn FieldType>) {
        self.types.insert(field_type.id().to_string(), field_type);
    }
    
    pub fn get(&self, type_id: &str) -> Option<&Arc<dyn FieldType>> {
        self.types.get(type_id)
    }
}
```

### Field Widget (Form Input)

```rust
#[async_trait]
pub trait FieldWidget: Send + Sync {
    fn id(&self) -> &str;
    fn field_types(&self) -> &[&str];
    
    async fn form_element(
        &self,
        field: &FieldDefinition,
        value: &FieldValue,
        form_state: &mut FormState,
    ) -> Result<FormElement, WidgetError>;
}
```

### Field Formatter (Display)

```rust
#[async_trait]
pub trait FieldFormatter: Send + Sync {
    fn id(&self) -> &str;
    fn field_types(&self) -> &[&str];
    
    async fn view(
        &self,
        field: &FieldDefinition,
        values: &[FieldValue],
        display_options: &DisplayOptions,
    ) -> Result<RenderTreeNode, FormatterError>;
}
```

---

## 7. Render Pipeline

### Requirements

- Convert entity/field data into a renderable tree
- Cache metadata bubbling (cache tags, contexts, max-age)
- Lazy rendering / placeholdering (BigPipe equivalent)
- Render array → typed render tree conversion
- Theme hook suggestions
- Attached assets (CSS, JS, libraries)
- #access, #weight, #pre_render, #post_render processing

### Design: Typed Render Tree

Drupal's render arrays are string-keyed arrays with special properties (`#type`, `#theme`, `#cache`, `#weight`). We replace with a typed tree:

```rust
pub enum RenderNode {
    Element(RenderElement),
    Text(String),
    Html(String),
    Placeholder(Placeholder),
    Empty,
}

pub struct RenderElement {
    pub element_type: String,          // "container", "html_tag", "link"
    pub theme: Option<String>,          // "node", "field", "image"
    pub properties: HashMap<String, RenderValue>,
    pub children: Vec<(Option<String>, RenderNode)>,  // (key, child)
    pub weight: i32,
    pub cache: CacheMetadata,
    pub assets: Vec<AttachedAsset>,
    pub pre_render: Vec<Arc<dyn PreRenderProcessor>>,
    pub access: Option<AccessResult>,
}

pub enum RenderValue {
    String(String),
    Integer(i64),
    Boolean(bool),
    Url(Url),
    RenderNode(RenderNode),
    Vec(Vec<RenderValue>),
}
```

### Cache Metadata Bubbling

```rust
pub struct CacheMetadata {
    pub tags: BTreeSet<String>,       // ["node:5", "user:3", "config:system.site"]
    pub contexts: BTreeSet<String>,   // ["user.roles", "languages", "route"]
    pub max_age: i64,                 // seconds, -1 = permanent
}

impl CacheMetadata {
    pub fn merge(&mut self, other: &CacheMetadata) {
        self.tags.extend(other.tags.iter().cloned());
        self.contexts.extend(other.contexts.iter().cloned());
        self.max_age = self.max_age.min(other.max_age);
    }
}
```

Bubbling happens during tree traversal:

```rust
pub fn render_tree(root: &mut RenderNode) -> RenderedOutput {
    let mut cache = CacheMetadata::new();
    
    // Post-order traversal: render children first, bubble metadata up
    match root {
        RenderNode::Element(el) => {
            for (_, child) in &mut el.children {
                let child_cache = render_tree(child);
                cache.merge(&child_cache);
            }
            cache.merge(&el.cache);
            
            RenderedOutput {
                html: render_element(el),
                cache,
            }
        }
        RenderNode::Text(s) => RenderedOutput { html: s.clone(), cache },
        // ...
    }
}
```

### BigPipe Equivalent

```rust
pub struct Placeholder {
    pub id: String,
    pub callback: PlaceholderCallback,
    pub cache: CacheMetadata,
    pub lazy_builder: Option<LazyBuilder>,
}

pub struct LazyBuilder {
    pub service: String,
    pub method: String,
    pub args: Vec<RenderValue>,
}

// During response, placeholders are replaced via streaming
pub async fn render_with_placeholders(
    html: String,
    placeholders: HashMap<String, Placeholder>,
) -> impl Stream<Item = Result<Bytes, Error>> {
    // Split HTML at placeholder markers, stream chunks
    // Replace each placeholder with its rendered content
}
```

---

## 8. Theme System (Twig Replacement)

### Requirements

- Template inheritance (base.html → page.html → node.html)
- Template naming conventions (`node--article--teaser.html.tera`)
- Theme hook suggestions (alterable by modules)
- Theme settings
- Asset library aggregation
- Twig → Tera migration path
- Theme negotiation (admin theme vs default theme)

### Design: Tera as Primary Engine

Tera is chosen over Askama for the primary theme engine because:
- Runtime template loading (themes can be added without recompilation)
- Template inheritance (Jinja2/Twig-compatible syntax)
- Filters and functions (extensible by modules)
- Closest syntax to Twig (minimal migration effort)

```rust
pub struct ThemeEngine {
    tera: Tera,
    theme: Arc<Theme>,
    admin_theme: Option<Arc<Theme>>,
    registry: ThemeHookRegistry,
}

impl ThemeEngine {
    pub async fn render(
        &self,
        hook: &str,
        variables: HashMap<String, RenderValue>,
        mode: &str,  // "full", "teaser", "rss"
    ) -> Result<String, ThemeError> {
        let template = self.resolve_template(hook, mode)?;
        let context = TeraContext::from_serialize(&variables)?;
        self.tera.render(&template, &context)
            .map_err(ThemeError::from)
    }
    
    fn resolve_template(&self, hook: &str, mode: &str) -> Result<String, ThemeError> {
        // Try: node--article--teaser.tera → node--article.tera → node.tera
        let suggestions = self.registry.suggestions(hook, mode);
        for suggestion in suggestions {
            if self.tera.templates.contains_key(&suggestion) {
                return Ok(suggestion);
            }
        }
        Err(ThemeError::TemplateNotFound(hook.into()))
    }
}
```

### Template Syntax Comparison

Twig (Drupal):
```twig
<article{{ attributes.addClass('node', 'node--' ~ node.bundle) }}>
  <h2{{ title_attributes }}>{{ label }}</h2>
  {{ content.field_image }}
  {{ content|without('field_image') }}
</article>
```

Tera (Drupal Rust):
```html
<article class="node node--{{ node.bundle }}">
  <h2>{{ label }}</h2>
  {{ content.field_image }}
  {{ content | without("field_image") }}
</article>
```

### Theme Hook Suggestions

```rust
pub struct ThemeHookRegistry {
    suggestions: HashMap<String, Vec<SuggestionProvider>>,
}

impl ThemeHookRegistry {
    pub fn suggestions(&self, hook: &str, context: &RenderContext) -> Vec<String> {
        let mut suggestions = vec![hook.to_string()];
        
        // Add context-based suggestions
        // node → node--article → node--article--teaser
        if let Some(bundle) = context.bundle() {
            suggestions.push(format!("{}--{}", hook, bundle));
        }
        if let Some(mode) = context.view_mode() {
            suggestions.push(format!("{}--{}--{}", hook, context.bundle().unwrap_or(""), mode));
        }
        
        // Module-altered suggestions
        for provider in self.suggestions.get(hook).unwrap_or(&vec![]) {
            provider.alter(&mut suggestions, context);
        }
        
        suggestions.reverse();  // Most specific first
        suggestions
    }
}
```

### Askama for Admin UI

Admin UI templates use Askama (compiled templates) for maximum performance:
- Admin templates ship with the binary
- No runtime file loading needed
- Type-safe template variables

```rust
// admin/templates/node_edit.html
use askama::Template;

#[derive(Template)]
#[template(path = "node_edit.html")]
pub struct NodeEditTemplate {
    pub node: NodeView,
    pub form: FormView,
    pub errors: Vec<FormError>,
}
```

---

## 9. Config Management

### Requirements

- Config objects (simple key-value with schema)
- Config entities (entity types, fields, views, menus)
- Config import/export (full site config sync)
- Config schema validation
- Config overrides (settings.php, language, modules)
- Config sync directory
- Config install/uninstall for modules

### Design

```rust
pub struct ConfigFactory {
    storage: Arc<dyn ConfigStorage>,
    schema: ConfigSchemaManager,
    overrides: Vec<Box<dyn ConfigOverride>>,
    cache: Cache<ConfigCacheKey, ConfigObject>,
}

pub struct ConfigObject {
    pub name: String,          // "system.site"
    pub data: serde_json::Value,
    pub schema: Option<ConfigSchema>,
}

impl ConfigFactory {
    pub async fn get(&self, name: &str) -> Result<ConfigObject, ConfigError> {
        // 1. Check cache
        // 2. Load from storage
        // 3. Apply schema validation
        // 4. Apply overrides
        // 5. Cache and return
    }
    
    pub async fn save(&self, name: &str, data: &serde_json::Value) -> Result<(), ConfigError> {
        // 1. Validate against schema
        // 2. Write to storage
        // 3. Invalidate cache
        // 4. Fire config save event
    }
}
```

### Config Format: TOML

We use TOML instead of YAML for config files:
- Better type safety (no YAML implicit typing issues)
- Native Rust support (`toml` crate)
- Cleaner syntax for nested config
- No indentation ambiguity

```toml
# config/system.site.toml
name = "My Drupal Site"
slogan = ""
mail = "admin@example.com"
[page]
front = "/node"
[page.403] = "/system/403"
[page.404] = "/system/404"

[config_sync]
directory = "config/sync"
```

### Config Schema

```toml
# config/schema/system.site.toml
[schema]
type = "mapping"
[schema.mapping.name]
type = "string"
label = "Site name"
required = true
[schema.mapping.mail]
type = "email"
label = "Email"
[schema.mapping.page]
type = "mapping"
[schema.mapping.page.mapping.front]
type = "string"
label = "Front page path"
```

### Import/Export

```bash
# Export all config
drush-rs config:export --directory=config/sync

# Import config
drush-rs config:import --directory=config/sync

# Diff config
drush-rs config:diff --directory=config/sync
```

---

## 10. Database Abstraction

### Requirements

- Multi-database support (MySQL/MariaDB, PostgreSQL, SQLite)
- Query builder (fluent API)
- Schema management (table creation, alteration)
- Transactions
- Replication (read/write splitting)
- Migration system (schema versioning)
- Entity query support

### Design: sqlx as Primary

We choose sqlx over Diesel and SeaORM:
- **Async-first** (Diesel is sync, SeaORM is async but slower)
- **Compile-time SQL checking** (with `query!` macros)
- **No ORM lock-in** (raw SQL when needed)
- **Broadest driver support**

```rust
pub struct Database {
    pool: sqlx::MySqlPool,
    read_pool: Option<sqlx::MySqlPool>,
    prefix: String,
}

impl Database {
    pub async fn query(&self) -> QueryBuilder {
        QueryBuilder::new(self.pool.clone(), &self.prefix)
    }
    
    pub async fn transaction<F, T>(&self, f: F) -> Result<T, DbError>
    where
        F: FnOnce(&mut sqlx::Transaction<'_, sqlx::MySql>) -> Pin<Box<dyn Future<Output = Result<T, DbError>> + Send + '_>>,
    {
        let mut tx = self.pool.begin().await?;
        let result = f(&mut tx).await;
        match result {
            Ok(v) => { tx.commit().await?; Ok(v) }
            Err(e) => { tx.rollback().await?; Err(e) }
        }
    }
}
```

### Query Builder

```rust
let nodes = db.query()
    .select("node", "n")
    .fields(&["n.nid", "n.title", "nfd.body"])
    .join("node_field_data", "nfd", "nfd.nid = n.nid", JoinType::Inner)
    .condition("nfd.type", "article")
    .condition("nfd.status", 1)
    .order_by("nfd.created", Order::Desc)
    .range(0, 10)
    .execute()
    .await?;
```

### Schema Management

```rust
pub trait SchemaManager {
    async fn create_table(&self, name: &str, schema: &TableSchema) -> Result<(), DbError>;
    async fn add_column(&self, table: &str, column: &ColumnSchema) -> Result<(), DbError>;
    async fn drop_column(&self, table: &str, column: &str) -> Result<(), DbError>;
    async fn add_index(&self, table: &str, index: &IndexDefinition) -> Result<(), DbError>;
    async fn table_exists(&self, name: &str) -> Result<bool, DbError>;
}
```

---

## 11. Form API

### Requirements

- Form definition (elements, properties, weights)
- Form validation (required, pattern, custom validators)
- Form submission (entity save, custom submit handlers)
- Form alteration (modules can modify forms)
- Multi-step forms
- AJAX form updates
- Form state persistence (across requests)
- Element types: text, select, checkbox, radios, file, entity_autocomplete, datetime, etc.
- CSRF protection

### Design

```rust
pub struct FormBuilder {
    pub form_id: String,
    pub elements: Vec<FormElement>,
    pub state: FormState,
    pub handlers: FormHandlers,
}

pub struct FormElement {
    pub key: String,
    pub element_type: FormElementType,
    pub title: Option<String>,
    pub description: Option<String>,
    pub required: bool,
    pub default_value: Option<FieldValue>,
    pub weight: i32,
    pub attributes: HashMap<String, String>,
    pub children: Vec<FormElement>,
    pub validators: Vec<Arc<dyn FormValidator>>,
    pub access: Option<AccessResult>,
}

pub enum FormElementType {
    Textfield,
    Textarea,
    Select,
    Checkbox,
    Radios,
    File,
    EntityAutocomplete,
    DateTime,
    Hidden,
    Submit,
    Button,
    Container,
    Fieldset,
    Details,
    VerticalTabs,
}

pub struct FormState {
    pub values: HashMap<String, FieldValue>,
    pub storage: HashMap<String, serde_json::Value>,
    pub step: i32,
    pub errors: HashMap<String, String>,
    pub complete: bool,
    pub rebuild: bool,
}
```

### Form Lifecycle

```rust
pub async fn process_form(
    form_id: &str,
    request: &Request,
    registry: &HookRegistry,
    container: &ServiceContainer,
) -> Result<FormResult, FormError> {
    // 1. Build form
    let mut form = build_form(form_id, container).await?;
    
    // 2. Alter form (modules)
    for alter in &registry.form_alter {
        alter.alter(&mut form, &FormAlterContext::new(form_id)).await?;
    }
    
    // 3. If POST: validate + submit
    if request.method() == Method::POST {
        form.state = populate_form_state(&form, request);
        
        // Validate
        for element in &form.elements {
            for validator in &element.validators {
                validator.validate(element, &mut form.state).await?;
            }
        }
        
        if form.state.errors.is_empty() {
            // Submit handlers
            for handler in &form.handlers.submit {
                handler.submit(&mut form, &mut form.state, container).await?;
            }
            
            if form.state.rebuild {
                return process_form(form_id, request, registry, container).await;
            }
            
            return Ok(FormResult::Complete(form.state));
        }
    }
    
    // 4. Render form
    Ok(FormResult::Display(render_form(&form)))
}
```

### Entity Forms

```rust
pub struct EntityFormHandler {
    entity_type: String,
    bundle: String,
}

#[async_trait]
impl FormSubmitHandler for EntityFormHandler {
    async fn submit(&self, form: &mut FormBuilder, state: &mut FormState, container: &ServiceContainer) -> Result<(), FormError> {
        let storage = container.get::<EntityStorageManager>()
            .unwrap()
            .storage(&self.entity_type);
        
        let mut entity = build_entity_from_form(&self.entity_type, &self.bundle, state);
        storage.save(&mut entity).await?;
        
        state.set("entity_id", entity.id());
        Ok(())
    }
}
```

---

## 12. Cache System

### Requirements

- Cache bins (default, bootstrap, config, discovery, render, data, dynamic_page_cache)
- Cache backends (database, memory, Redis, APCu-equivalent)
- Cache metadata: tags, contexts, max-age
- Cache metadata bubbling through render tree
- Cache invalidation by tag
- Render cache (cache rendered output)
- Page cache (full page for anonymous users)
- Dynamic page cache (cached page with placeholdered parts)

### Design

```rust
pub struct CacheManager {
    bins: HashMap<String, Arc<dyn CacheBackend>>,
    tag_checksums: CacheTagChecksumProvider,
}

#[async_trait]
pub trait CacheBackend: Send + Sync {
    async fn get(&self, cid: &str) -> Option<CacheEntry>;
    async fn get_multiple(&self, cids: &[&str]) -> HashMap<String, CacheEntry>;
    async fn set(&self, cid: &str, data: &CacheData, expire: Option<DateTime<Utc>>, tags: &[String]) -> Result<(), CacheError>;
    async fn delete(&self, cid: &str) -> Result<(), CacheError>;
    async fn delete_multiple(&self, cids: &[&str]) -> Result<(), CacheError>;
    async fn invalidate_by_tag(&self, tag: &str) -> Result<(), CacheError>;
}

pub struct CacheEntry {
    pub data: Vec<u8>,           // Serialized
    pub created: DateTime<Utc>,
    pub expire: Option<DateTime<Utc>>,
    pub tags: BTreeSet<String>,
}
```

### Cache Tag Checksums

Drupal uses cache tag checksums to validate cached entries without checking every tag:

```rust
pub trait CacheTagChecksumProvider {
    fn checksum(&self, tags: &[String]) -> i64;
    fn is_valid(&self, tags: &[String], checksum: i64) -> bool;
    fn invalidate(&self, tag: &str);
}

pub struct DatabaseTagChecksum {
    db: Arc<sqlx::MySqlPool>,
    invalidated: HashMap<String, i64>,  // tag → current invalidation count
}

impl CacheTagChecksumProvider for DatabaseTagChecksum {
    fn checksum(&self, tags: &[String]) -> i64 {
        let mut sum = 0i64;
        for tag in tags {
            if let Some(&count) = self.invalidated.get(tag) {
                sum += count;
            }
        }
        sum
    }
    
    fn is_valid(&self, tags: &[String], checksum: i64) -> bool {
        self.checksum(tags) == checksum
    }
}
```

### Render Cache

```rust
pub struct RenderCache {
    cache: Arc<dyn CacheBackend>,
    checksums: Arc<dyn CacheTagChecksumProvider>,
}

impl RenderCache {
    pub async fn get(&self, element: &RenderElement) -> Option<RenderNode> {
        let cid = self.cache_id(element)?;
        let entry = self.cache.get(&cid).await?;
        
        // Validate cache tags
        if !self.checksums.is_valid(&element.cache.tags_vec(), entry.tag_checksum) {
            return None;
        }
        
        Some(bincode::deserialize(&entry.data)?)
    }
    
    pub async fn set(&self, element: &RenderElement, rendered: &RenderNode) -> Result<(), CacheError> {
        let cid = self.cache_id(element)?;
        let data = bincode::serialize(rendered)?;
        self.cache.set(&cid, &CacheData::Binary(data), element.cache.max_age_to_expire(), &element.cache.tags_vec()).await
    }
}
```

---

## 13. Session & Authentication

### Requirements

- Session management (cookie-based, anonymous/authenticated)
- Authentication providers (cookie, basic_auth, oauth)
- Permission system (roles, permissions)
- Account interface (uid, roles, permissions, language)
- Access policies (always, allowed, denied, forbidden, neutral)
- CSRF tokens

### Design

```rust
pub struct SessionManager {
    store: Arc<dyn SessionStore>,
    config: SessionConfig,
}

pub struct SessionConfig {
    pub cookie_name: String,         // "SESS..."
    pub lifetime: Duration,
    pub secure: bool,
    pub http_only: bool,
    pub same_site: SameSite,
}

pub struct Account {
    pub uid: i64,
    pub name: String,
    pub roles: BTreeSet<String>,
    pub permissions: BTreeSet<String>,
    pub langcode: String,
    pub authenticated: bool,
}

impl Account {
    pub fn has_permission(&self, permission: &str) -> bool {
        if self.uid == 1 { return true; }  // User 1 bypass
        self.permissions.contains(permission)
    }
    
    pub fn has_role(&self, role: &str) -> bool {
        self.roles.contains(role)
    }
}
```

### Auth as Tower Layer

```rust
pub struct AuthLayer {
    providers: Vec<Arc<dyn AuthProvider>>,
}

#[async_trait]
pub trait AuthProvider: Send + Sync {
    fn priority(&self) -> i32;
    async fn authenticate(&self, request: &Request) -> Option<Account>;
}

// Cookie auth
pub struct CookieAuthProvider {
    session: Arc<SessionManager>,
}

// Basic auth
pub struct BasicAuthProvider {
    user_storage: Arc<dyn EntityStorage>,
}

// The layer tries providers in priority order
impl<S> Layer<S> for AuthLayer {
    type Service = AuthService<S>;
    // ...
}
```

### Permission System

```rust
pub struct PermissionRegistry {
    permissions: HashMap<String, PermissionDefinition>,
}

pub struct PermissionDefinition {
    pub name: String,          // "administer nodes"
    pub title: String,         // "Administer content"
    pub description: String,
    pub provider: String,      // Module name
    pub restrict_access: bool, // Security flag
}
```

---

## 14. CLI (Drush Replacement)

### Requirements

- Site installation and setup
- Cache clearing
- Config import/export
- Entity CRUD (create, update, delete nodes/users/terms)
- Module enabling/disabling
- Database updates (equivalent to `drush updb`)
- Cron execution
- User management (create users, assign roles)
- Watchdog/log viewing
- SQL queries
- Site status
- Code generation (module scaffolding)

### Design

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "drush-rs")]
#[command(about = "Drupal Rust CLI - Drush replacement")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
    
    #[arg(long, global = true)]
    pub root: Option<PathBuf>,
    
    #[arg(long, global = true)]
    pub uri: Option<String>,
    
    #[arg(long, global = true)]
    pub verbose: bool,
}

#[derive(Subcommand)]
pub enum Commands {
    /// Clear caches
    #[command(alias = "cr")]
    CacheRebuild,
    
    /// Run cron
    Cron,
    
    /// Run database updates
    #[command(alias = "updb")]
    Updatedb,
    
    /// Config operations
    Config {
        #[command(subcommand)]
        action: ConfigCommands,
    },
    
    /// Entity operations
    Entity {
        #[command(subcommand)]
        action: EntityCommands,
    },
    
    /// Module operations
    Module {
        #[command(subcommand)]
        action: ModuleCommands,
    },
    
    /// User operations
    User {
        #[command(subcommand)]
        action: UserCommands,
    },
    
    /// Watchdog / log
    Watchdog {
        #[command(subcommand)]
        action: WatchdogCommands,
    },
    
    /// SQL operations
    Sql {
        #[command(subcommand)]
        action: SqlCommands,
    },
    
    /// Site installation
    #[command(alias = "si")]
    SiteInstall {
        #[arg(long)]
        db_url: String,
        #[arg(long)]
        site_name: Option<String>,
        #[arg(long)]
        admin_password: String,
    },
    
    /// Site status
    Status,
}

#[derive(Subcommand)]
pub enum ConfigCommands {
    Export { #[arg(long)] directory: Option<PathBuf> },
    Import { #[arg(long)] directory: Option<PathBuf> },
    Diff { #[arg(long)] directory: Option<PathBuf> },
    Get { name: String },
    Set { name: String, value: String },
}

#[derive(Subcommand)]
pub enum EntityCommands {
    Create {
        entity_type: String,
        #[arg(long)]
        bundle: Option<String>,
        #[arg(long)]
        fields: Vec<String>,  // field_name=value
    },
    Update {
        entity_type: String,
        id: i64,
        #[arg(long)]
        fields: Vec<String>,
    },
    Delete {
        entity_type: String,
        ids: Vec<i64>,
    },
    List {
        entity_type: String,
        #[arg(long)]
        bundle: Option<String>,
        #[arg(long)]
        limit: Option<u32>,
    },
}
```

### Implementation

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let cli = Cli::parse();
    
    // Bootstrap Drupal Rust
    let container = bootstrap(&cli.root).await?;
    
    match cli.command {
        Commands::CacheRebuild => {
            let cache = container.get::<CacheManager>().unwrap();
            cache.clear_all().await?;
            println!("Cache cleared.");
        }
        Commands::SiteInstall { db_url, site_name, admin_password } => {
            site_install(&container, &db_url, site_name.as_deref(), &admin_password).await?;
            println!("Site installed.");
        }
        Commands::Status => {
            print_status(&container).await?;
        }
        // ...
    }
    
    Ok(())
}
```

---

## 15. Module System

### Requirements

- Module discovery (scan directory for module manifests)
- Module enabling/disabling
- Module dependencies (required, optional, conflict)
- Module installation (schema, config, hooks)
- Module uninstallation (schema drop, config delete)
- Module weight (hook ordering)
- Module info file parsing
- Dynamic loading (modules can be added without recompilation)

### Design

Modules are Rust crates compiled as dynamic libraries (cdylib) and loaded at runtime:

```toml
# modules/node/module.toml
[module]
name = "node"
type = "content"
description = "Allows content to be submitted to the site and displayed on pages."
package = "Core"
version = "1.0.0"
core = "11.x-rust"

[dependencies]
required = ["user", "system", "field", "text"]
optional = ["search", "statistics"]

[install]
schema = "schema.sql"
config = "config/install/"
```

### Module Loading

```rust
pub struct ModuleLoader {
    module_dir: PathBuf,
    loaded: HashMap<String, LoadedModule>,
}

pub struct LoadedModule {
    pub info: ModuleInfo,
    pub library: Option<libloading::Library>,  // dlopen handle
    pub weight: i32,
    pub hooks: Vec<HookRegistration>,
}

impl ModuleLoader {
    pub fn discover(&self) -> Result<Vec<ModuleInfo>, ModuleError> {
        let mut modules = Vec::new();
        for entry in fs::read_dir(&self.module_dir)? {
            let path = entry?.path();
            let manifest_path = path.join("module.toml");
            if manifest_path.exists() {
                let info: ModuleInfo = toml::from_str(&fs::read_to_string(manifest_path)?)?;
                modules.push(info);
            }
        }
        Ok(modules)
    }
    
    pub fn load(&mut self, name: &str) -> Result<(), ModuleError> {
        let info = self.discover()?
            .into_iter()
            .find(|m| m.name == name)
            .ok_or(ModuleError::NotFound(name.into()))?;
        
        // Check dependencies
        for dep in &info.dependencies.required {
            if !self.loaded.contains_key(dep) {
                return Err(ModuleError::MissingDependency(dep.clone()));
            }
        }
        
        // Load dynamic library
        let lib_path = self.module_dir.join(name).join(format!("lib{}.so", name));
        let library = if lib_path.exists() {
            Some(unsafe { libloading::Library::new(&lib_path)? })
        } else {
            None  // Pure config module, no Rust code
        };
        
        // Register hooks
        if let Some(ref lib) = library {
            unsafe {
                let register: libloading::Symbol<unsafe extern "C" fn(&mut HookRegistry)> = 
                    lib.get(b"drupal_register_hooks")?;
                register(&mut self.hook_registry);
            }
        }
        
        self.loaded.insert(name.to_string(), LoadedModule {
            info,
            library,
            weight: 0,
            hooks: vec![],
        });
        
        Ok(())
    }
}
```

### Module C ABI

Each module exports a registration function:

```rust
// modules/node/src/lib.rs
use drupal_core::hooks::HookRegistry;

#[no_mangle]
pub extern "C" fn drupal_register_hooks(registry: &mut HookRegistry) {
    registry.register_entity_insert(Arc::new(NodeHooks));
    registry.register_entity_update(Arc::new(NodeHooks));
    registry.register_form_alter(Arc::new(NodeFormAlter));
    // ...
}
```

### Compile-Time Modules (Alternative)

For maximum performance, modules can be compiled into the main binary:

```rust
// In main crate
inventory::collect!(ModuleRegistration);

inventory::submit! {
    ModuleRegistration {
        name: "node",
        register: |registry| {
            registry.register_entity_insert(Arc::new(NodeHooks));
            // ...
        }
    }
}
```

---

## Cross-Cutting Concerns

### Logging

```rust
use tracing::{info, warn, error, debug, instrument};

pub struct DrupalLogger;

impl DrupalLogger {
    #[instrument(skip(self, request))]
    pub fn log_request(&self, request: &Request, response: &Response, duration: Duration) {
        info!(
            method = %request.method(),
            path = %request.uri().path(),
            status = response.status().as_u16(),
            duration_ms = duration.as_millis(),
            "Request completed"
        );
    }
}
```

### Error Handling

```rust
#[derive(thiserror::Error, Debug)]
pub enum DrupalError {
    #[error("Entity not found: {entity_type}:{id}")]
    EntityNotFound { entity_type: String, id: i64 },
    
    #[error("Access denied: {reason}")]
    AccessDenied { reason: String },
    
    #[error("Config validation failed: {0}")]
    ConfigValidation(String),
    
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),
    
    #[error("Module error: {0}")]
    Module(#[from] ModuleError),
    
    #[error("Render error: {0}")]
    Render(String),
}
```

### Internationalization

```rust
pub trait TranslationManager {
    fn t(&self, string: &str, langcode: &str, args: &[TranslationArg]) -> String;
    fn t_plural(&self, singular: &str, plural: &str, count: i64, langcode: &str) -> String;
}

// Usage
let msg = translation.t("Hello @name", "en", &[TranslationArg::Named("name", "Chris")]);
// "Hello Chris"
```

---

## Non-Goals (For v1.0)

- Workspaces/Multisite (single site per binary)
- Decoupled/headless mode (that's just not returning HTML, which is trivially supported)
- Inline PHP filter (intentionally dropped)
- Backwards-compatible PHP module loading (deferred to Phase 5 compatibility layer)
- Browser-based admin UI rebuild (the admin UI is secondary to the engine)

---

*Last updated: December 2026*
