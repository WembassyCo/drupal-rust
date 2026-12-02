# Architecture Decisions

> **Format:** ADR (Architecture Decision Record)  
> **Last Updated:** December 2026  

---

## Table of Contents

1. [ADR-001: Axum/Tokio as Web Framework](#adr-001-axumtokio-as-web-framework)
2. [ADR-002: Hook System → Trait Registry](#adr-002-hook-system--trait-registry)
3. [ADR-003: Tera as Primary Template Engine](#adr-003-tera-as-primary-template-engine)
4. [ADR-004: PHP Contrib Module Compatibility via WASM](#adr-004-php-contrib-module-compatibility-via-wasm)
5. [ADR-005: sqlx as Database Abstraction Layer](#adr-005-sqlx-as-database-abstraction-layer)
6. [ADR-006: TOML for Config System](#adr-006-toml-for-config-system)
7. [ADR-007: Dynamic Library Loading for Modules](#adr-007-dynamic-library-loading-for-modules)
8. [ADR-008: Cache Metadata Bubbling via Post-Order Traversal](#adr-008-cache-metadata-bubbling-via-post-order-traversal)
9. [ADR-009: BigPipe via Streaming Response](#adr-009-bigpipe-via-streaming-response)
10. [ADR-010: Render Array → Typed Render Tree](#adr-010-render-array--typed-render-tree)

---

## ADR-001: Axum/Tokio as Web Framework

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal 11 depends deeply on Symfony HTTP Kernel, which provides:
- Request/response abstraction
- Controller dispatch
- Event subscriber middleware
- Route matching

We need a Rust web framework that provides equivalent functionality with async I/O.

### Options Considered

| Framework | Pros | Cons |
|-----------|------|------|
| **Axum** (Tokio) | Tower middleware ecosystem, async-first, minimal, type-safe extractors, widely adopted, Laravel Rust uses it | Less batteries-included than Actix |
| **Actix-Web** | Mature, fast, actor model, lots of features | Actor model adds complexity, non-standard middleware pattern, macro-heavy |
| **Warp** | Composable filters, very fast | Smaller community, filter composition can be confusing, less ergonomic |
| **Rocket** | Ergonomic, macros, good docs | Not async-first historically, smaller ecosystem, opinionated |
| **Tide** | Simple, async | Smallest community, less production-ready |

### Decision

**Axum on Tokio.**

### Rationale

1. **Tower ecosystem.** Drupal's middleware needs (auth, session, cache, CSRF) map perfectly to Tower's `Layer` and `Service` traits. This is a 1:1 conceptual match with Symfony's event subscribers.

2. **Proven at scale.** Axum powers production systems at Cloudflare, AWS, and others. Laravel Rust (announced Dec 2026) chose Axum and achieved 18× performance improvement.

3. **Type-safe extractors.** Axum's `FromRequest` and `FromRequestParts` traits let us define Drupal-specific extractors:
   ```rust
   // Route parameter extraction (like Drupal's upcasting)
   async fn view_node(Path(nid): Path<i64>, account: Account) -> impl IntoResponse { ... }
   
   // Custom extractors
   async fn view_node(node: NodeExtractor, account: CurrentAccount) -> impl IntoResponse { ... }
   ```

4. **Tokio integration.** Tokio is the de facto async runtime. Using it gives us access to `tokio::net`, `tokio::fs`, `tokio::process`, and the entire async Rust ecosystem.

5. **Minimal magic.** Axum is straightforward Rust with minimal macros. Debugging stack traces are clean. This matters for a 48-month project where maintainability is critical.

### Consequences

- We depend on the Tokio ecosystem (stable but large).
- We must build our own request/response abstractions on top of Axum (it's minimal by design).
- Tower's `Service` trait has a learning curve for PHP developers joining the project.

---

## ADR-002: Hook System → Trait Registry

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal's hook system is its most defining and most PHP-specific feature:

```php
// In node.module
function node_entity_insert(EntityInterface $entity) { ... }

// Invoked anywhere
\Drupal::moduleHandler()->invokeAll('entity_insert', [$entity]);
```

Properties of the hook system:
- Functions named `{module}_{hook}` discovered at runtime via `get_defined_functions()`
- Procedural `.module` files, not classes
- Invoked by string name with `call_user_func_array()`
- Ordered by module weight (stored in DB)
- `hook_alter()` variants pass data by reference for modification
- `hook_module_implements_alter()` can remove/add implementations at runtime

**There is no Rust equivalent.** Rust has no runtime function discovery, no procedural file inclusion, no `call_user_func_array()`.

### Options Considered

| Approach | Pros | Cons |
|----------|------|------|
| **Trait registry** (compile-time + runtime) | Type-safe, fast dispatch, idiomatic Rust | Requires explicit registration, no string-based invocation |
| **Event bus / pub-sub** | Decoupled, modules subscribe to events | Slower (each event creates a message), harder to express alter pattern |
| **Function pointer registry** | Closest to PHP hooks (store `fn` pointers in a HashMap) | Not type-safe, loses Rust's type checking benefits |
| **WASM-based hook execution** | Can run PHP hooks directly | Very slow (~100μs per call), complex setup |

### Decision

**Trait registry with explicit registration.**

Each Drupal hook becomes a trait. Modules implement traits and register implementations with the `HookRegistry`. The registry invokes implementations in weight order.

```rust
#[async_trait]
pub trait EntityInsertHook: Send + Sync {
    async fn on_insert(&self, entity: &mut dyn Entity, ctx: &HookContext) -> Result<(), HookError>;
}

pub struct HookRegistry {
    entity_insert: Vec<HookRegistration<dyn EntityInsertHook>>,
    // ...
}
```

Registration via `inventory` (compile-time) or `libloading` symbol lookup (runtime):

```rust
// Compile-time
inventory::submit! {
    HookRegistration::new("node", 0, NodeHooks)
}

// Runtime (dynamic module)
#[no_mangle]
pub extern "C" fn drupal_register_hooks(reg: &mut HookRegistry) {
    reg.register_entity_insert("node", 0, NodeHooks);
}
```

### Rationale

1. **Type safety.** The compiler catches missing hooks, wrong signatures, type mismatches. This is impossible with PHP's string-based hook system.

2. **Performance.** Trait dispatch is a vtable lookup (~1-5ns) vs PHP's `call_user_func_array()` (~2-5μs). For a page with 200 hook invocations: 0.001ms vs 0.4ms.

3. **Alter pattern preserved.** `hook_form_alter()` becomes `FormAlterHook::alter(&mut form, &ctx)`. The mutable reference replaces PHP's pass-by-reference.

4. **Module weight preserved.** Registrations include weight, registry sorts before invoking.

5. **What we lose:** `hook_module_implements_alter()` (runtime removal of hook implementations). This is rarely used in practice and can be handled by conditional registration.

### Consequences

- All hooks must be explicitly registered (no magic discovery).
- Adding a new hook type requires modifying the `HookRegistry` struct (centralized enum of hooks).
- PHP contrib modules cannot use hooks directly — they go through the WASM compatibility layer.
- The `HookRegistry` becomes a large struct with one field per hook type. This is acceptable (it's just pointers).

---

## ADR-003: Tera as Primary Template Engine

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal uses Twig as its template engine. Themes and modules ship `.html.twig` files. Twig provides:
- Template inheritance (`{% extends "base.html" %}`)
- Blocks (`{% block content %}`)
- Filters (`{{ text|raw }}`, `{{ date|date('Y-m-d') }}`)
- Functions (`{{ path('entity.node.canonical', {node: node.id}) }}`)
- Control structures (`{% for %}`, `{% if %}`)
- Auto-escaping

We need a Rust template engine that can handle Drupal's theming needs.

### Options Considered

| Engine | Pros | Cons |
|--------|------|------|
| **Tera** | Jinja2/Twig syntax, runtime loading, inheritance, filters, macros | Slower than compiled templates |
| **Askama** | Compile-time templates, type-safe, very fast | No runtime loading (templates compiled into binary) |
| **Handlebars** | Logic-less, widely used | Different syntax from Twig, less expressive |
| **MiniJinja** | Jinja2-compatible, lightweight | Smaller ecosystem, fewer features |
| **Maud** | HTML macro, type-safe, very fast | Not a template engine — HTML DSL, very different from Twig |

### Decision

**Tera as primary engine, Askama for admin UI.**

### Rationale

1. **Syntax similarity to Twig.** Tera's syntax is close to Twig/Jinja2:
   ```twig
   {# Twig #}
   {{ content.field_image }}
   {% if node.isPublished() %}{{ label }}{% endif %}
   ```
   ```html
   {# Tera #}
   {{ content.field_image }}
   {% if node.is_published %}{{ label }}{% endif %}
   ```
   This minimizes migration effort for theme developers.

2. **Runtime template loading.** Drupal themes can be added without recompiling. Tera reads templates from disk at startup (and can watch for changes). Askama requires templates at compile time.

3. **Template inheritance.** Tera supports `{% extends %}` and `{% block %}`, matching Drupal's base template → page template → node template hierarchy.

4. **Extensible filters and functions.** Modules can register custom Tera filters and functions, matching Drupal's `hook_theme()` and Twig extensions.

5. **Askama for admin UI.** Admin templates ship with the binary and don't need runtime loading. Askama's compile-time checking catches template errors at build time. Admin UI gets maximum performance.

### Consequences

- Theme templates: Tera (runtime, slightly slower, flexible)
- Admin templates: Askama (compiled, fast, type-safe)
- Two template systems in one project. Acceptable: they serve different use cases.
- Twig → Tera migration requires syntax changes (minor but non-zero).
- No `{% trans %}` tag in Tera. We implement translation as a custom filter: `{{ "Hello"|t }}`.

---

## ADR-004: PHP Contrib Module Compatibility via WASM

**Date:** December 2026  
**Status:** Proposed (needs Phase 0 validation)  

### Context

Drupal has ~50,000 contrib modules. Even rewriting the top 20 covers only ~80% of sites. For long-tail modules, we need a compatibility story that lets PHP code run inside Drupal Rust.

### Options Considered

| Approach | Pros | Cons |
|----------|------|------|
| **WASM PHP runtime** (php-wasm) | Sandboxed, portable, safe | Slow (~5-10× overhead), limited extension support |
| **FFI with libphp** (embedded PHP) | Full PHP compatibility, native speed | Requires PHP installed, not sandboxed, FFI safety concerns |
| **PHP-FPM proxy** | Simple, proven approach | Separate process, serialization overhead, no shared memory |
| **No compatibility** | Simplest, cleanest break | Alienates 50,000 modules, massive adoption barrier |
| **Transpile PHP → Rust** | Native performance | Extremely complex, not feasible for arbitrary PHP |

### Decision

**WASM PHP runtime for sandboxed execution, FFI bridge as fallback.**

### Rationale

1. **WASM sandbox.** Running PHP inside a WASM sandbox provides:
   - Memory safety (module can't crash the host)
   - Security (module can't access filesystem without permission)
   - Portability (same WASM module runs on any platform)
   - We use `php-wasm` or similar project (needs Phase 0 validation)

2. **FFI bridge for performance-critical modules.** Some modules need native speed. For these, we embed `libphp` via Rust FFI:
   - Full PHP interpreter
   - Direct memory sharing with Rust
   - Not sandboxed (but contrib modules are typically trusted)

3. **API shims.** Both approaches require implementing Drupal's PHP API as Rust-backed shims:
   ```rust
   // When PHP calls \Drupal::entityTypeManager()->getStorage('node')->load(1)
   // The WASM/FFI bridge calls:
   let entity = rust_container.entity_storage("node").load(1).await?;
   // And converts the result back to a PHP-compatible structure
   ```

4. **The bridge is the hard part.** Each Drupal API function (`node_load`, `field_view_field`, `drupal_render`, etc.) needs a Rust implementation that the PHP runtime can call. This is a large but finite set.

### Consequences

- WASM approach is slow (~5-10× overhead vs native PHP). Only acceptable for non-critical paths.
- FFI approach requires PHP to be installed on the server. Undermines some Rust benefits.
- The API shim layer is a significant engineering effort (Phase 5, 6 months).
- We recommend most modules be rewritten in Rust. The compatibility layer is a fallback, not the primary story.
- **Risk:** If `php-wasm` can't handle Drupal's PHP patterns (autoloading, class aliases, etc.), this approach may not work. Phase 0 must validate.

---

## ADR-005: sqlx as Database Abstraction Layer

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal's database layer provides:
- Multi-database support (MySQL, PostgreSQL, SQLite)
- Query builder (fluent API)
- Schema management
- Transactions
- Replication (read/write splitting)
- Table prefixing
- Entity query

We need a Rust database library that provides these capabilities.

### Options Considered

| Library | Pros | Cons |
|---------|------|------|
| **sqlx** | Async, compile-time SQL checking, raw SQL + query builder, broad driver support, no ORM lock-in | Query builder is basic, no schema management |
| **Diesel** | Type-safe ORM, schema migrations, mature | Sync only (no async), PostgreSQL-first, heavy macro usage |
| **SeaORM** | Full ORM, async, dynamic queries, migrations | Slower than sqlx, more abstraction layers, smaller community |
| **raw SQL + tokio-postgres** | Maximum control, no abstractions | No query builder, manual everything |

### Decision

**sqlx as the database layer, with custom query builder and schema manager on top.**

### Rationale

1. **Async-first.** Drupal Rust is async (Tokio). Diesel is synchronous. Using Diesel would require wrapping all queries in `spawn_blocking`, adding overhead and complexity.

2. **Compile-time SQL checking.** sqlx's `query!` macro checks SQL against the database at compile time:
   ```rust
   let nodes = sqlx::query_as!(Node, "SELECT nid, title, type FROM node WHERE type = ?", "article")
       .fetch_all(&pool)
       .await?;
   ```
   This catches SQL errors before runtime.

3. **No ORM lock-in.** Drupal's queries are often complex (multi-table JOINs, subqueries, UNIONs). An ORM would fight us. sqlx lets us drop to raw SQL when needed.

4. **Broad driver support.** sqlx supports MySQL, PostgreSQL, and SQLite — matching Drupal's supported databases.

5. **Custom query builder.** sqlx's built-in query builder is basic. We build a Drupal-compatible query builder on top:
   ```rust
   db.select("node", "n")
     .fields(&["n.nid", "n.title"])
     .condition("n.type", "article")
     .order_by("n.created", Order::Desc)
     .range(0, 10)
     .execute()
     .await?;
   ```

6. **Schema management.** We build our own schema manager for CREATE TABLE, ALTER TABLE, etc. This is necessary regardless of which library we choose — none provide Drupal's schema abstraction.

### Consequences

- No ORM. We write more SQL than with Diesel/SeaORM. This is fine — Drupal's queries are hand-written anyway.
- We maintain our own query builder. This is ~2000 lines of code.
- Compile-time checking only works with `query!` macros, not with the dynamic query builder. Acceptable trade-off.

---

## ADR-006: TOML for Config System

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal uses YAML for all configuration:
```yaml
# system.site.yml
name: 'My Drupal Site'
slogan: ''
mail: admin@example.com
page:
  403: ''
  404: ''
  front: /node
```

We need to choose a config format for Drupal Rust.

### Options Considered

| Format | Pros | Cons |
|--------|------|------|
| **YAML** | Drupal-compatible, familiar to Drupal devs | Implicit typing (yes/no → booleans, 1.0 → float), indentation-sensitive, complex spec |
| **TOML** | Type-safe, Rust-native, clear syntax, no ambiguity | Can be verbose for deeply nested structures |
| **JSON** | Universal, no parser needed | No comments, verbose, trailing commas |
| **RON** | Rust-native, readable, supports comments | Small ecosystem, unfamiliar to Drupal devs |

### Decision

**TOML for config files, with YAML import/export for Drupal compatibility.**

### Rationale

1. **Type safety.** YAML's implicit typing has caused bugs in Drupal (e.g., `yes`/`no`/`on`/`off` becoming booleans, `1.0` becoming a float, unquoted `null` becoming null). TOML has explicit types.

2. **Rust-native.** The `toml` crate is well-maintained, fast, and integrates with `serde`. Config files deserialize directly into typed structs.

3. **Clear syntax.** TOML's key-value syntax is unambiguous:
   ```toml
   name = "My Drupal Site"
   slogan = ""
   mail = "admin@example.com"
   [page]
   front = "/node"
   ```

4. **Comments.** TOML supports comments (`#`), which YAML also supports but JSON does not. Config files need documentation.

5. **YAML compatibility.** For migration, we provide a YAML → TOML converter. For JSON:API and config sync with Drupal PHP sites, we support YAML import/export.

### Consequences

- Config format differs from Drupal PHP (YAML). Migration tool needed.
- Some Drupal config structures are deeply nested (Views, image styles). TOML handles this but can be verbose.
- We maintain a YAML parser for import compatibility (`serde_yaml`).

---

## ADR-007: Dynamic Library Loading for Modules

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal modules can be enabled and disabled at runtime (via UI or CLI). Modules are PHP files that get included via `include_once`. Rust compiles to native code, so we can't simply include source files at runtime.

### Options Considered

| Approach | Pros | Cons |
|----------|------|------|
| **Dynamic libraries (cdylib)** | True runtime loading, modules can be added without recompiling core | ABI stability concerns, platform-specific (.so/.dylib/.dll) |
| **Compile-time modules (inventory)** | Type-safe, no ABI issues, fast | Requires recompiling the entire binary to add/remove modules |
| **WASM modules** | Sandbox-safe, portable, platform-independent | Overhead (~5-10×), limited host API |
| **Scripting layer (Lua/Rhai)** | Runtime loading, safe, no ABI issues | Not Rust, performance overhead, different language for module authors |

### Decision

**Dynamic libraries (cdylib) as primary, compile-time (inventory) for core modules, WASM for PHP compatibility.**

### Rationale

1. **Core modules compiled in.** `node`, `user`, `system`, `field`, `text`, `file`, `image` — these are always present. Compile them in with `inventory` for zero overhead and full type safety.

2. **Contrib modules as dynamic libraries.** Each module compiles to a `.so` (Linux), `.dylib` (macOS), or `.dll` (Windows) and is loaded via `libloading`:
   ```rust
   let lib = unsafe { libloading::Library::new("modules/views/libviews.so")? };
   let register: libloading::Symbol<extern "C" fn(&mut HookRegistry)> = 
       unsafe { lib.get(b"drupal_register_hooks")? };
   register(&mut registry);
   ```

3. **ABI stability.** We define a stable C ABI for the registration function. All hooks are registered through a single `extern "C"` entry point. The `HookRegistry` uses trait objects (`Arc<dyn Hook>`), so module code doesn't need to know the internal layout.

4. **WASM for PHP modules.** PHP contrib modules that haven't been rewritten run in a WASM sandbox (see ADR-004).

5. **What about `dlopen` safety?** Loading untrusted `.so` files is unsafe — they can crash the process. We mitigate:
   - Only load modules from the modules directory (admin-controlled)
   - Document that Rust modules are trusted code (same as PHP modules)
   - Long-term: WASM sandbox for untrusted modules

### Consequences

- Module authors need to compile their Rust modules for the target platform.
- Cross-compilation support needed in CI (Linux x86_64, ARM64; macOS ARM64).
- ABI stability between core and modules is maintained through the `HookRegistry` interface.
- Module hot-reloading is possible but not promised for v1.0.

---

## ADR-008: Cache Metadata Bubbling via Post-Order Traversal

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal's render system attaches cache metadata (tags, contexts, max-age) to every render element. When a child element is rendered, its cache metadata "bubbles up" to the parent. The final response carries the union of all cache metadata in the tree.

Example:
```
<div>                          [tags: [], contexts: [], max-age: perm]
  <h2>{{ label }}</h2>         [tags: [node:5], contexts: [user.permissions], max-age: 3600]
  {{ content.field_image }}    [tags: [file:12], contexts: [], max-age: -1]
</div>
Result:                        [tags: [node:5, file:12], contexts: [user.permissions], max-age: 3600]
```

### Decision

**Post-order tree traversal with merge-on-visit.**

```rust
fn render_and_bubble(node: &mut RenderNode) -> (String, CacheMetadata) {
    let mut cache = CacheMetadata::new();
    
    match node {
        RenderNode::Element(el) => {
            // Render children first (post-order)
            let mut child_html = Vec::new();
            for (_, child) in &mut el.children {
                let (html, child_cache) = render_and_bubble(child);
                child_html.push(html);
                cache.merge(&child_cache);
            }
            // Then merge this element's own metadata
            cache.merge(&el.cache);
            // Render this element
            (render_element(el, &child_html), cache)
        }
        RenderNode::Text(s) => (s.clone(), CacheMetadata::permanent()),
        RenderNode::Placeholder(p) => {
            // Placeholders have their own metadata
            (format!("<!--PLACEHOLDER:{}-->", p.id), p.cache.clone())
        }
        RenderNode::Empty => (String::new(), CacheMetadata::permanent()),
    }
}
```

### Rationale

1. **Matches Drupal's behavior.** This is exactly what Drupal PHP does in `Renderer::doRender()`, just with types instead of array key conventions.

2. **Cache metadata is on the tree, not the output.** The HTML string and cache metadata are separate return values. The HTTP response middleware reads cache metadata from the root and sets headers.

3. **Placeholder special case.** Placeholders have uncacheable metadata (max-age: 0). They bubble up as max-age: 0, forcing the parent to be dynamic. BigPipe then replaces placeholders after sending the cached parts.

4. **Merge is commutative.** `CacheMetadata::merge` is a union for tags/contexts and min for max-age. Order doesn't matter, but post-order traversal ensures we process children before parents.

### Consequences

- Single-pass rendering: we get HTML and cache metadata in one tree walk.
- The tree is consumed during rendering (mutable references). Callers must clone if they need the tree after rendering.
- For render caching, we check the cache before rendering and store after. The cache key includes the element type, view mode, and entity ID.

---

## ADR-009: BigPipe via Streaming Response

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal's BigPipe sends the cached page shell immediately, then streams personalized content as placeholders are resolved. This gives the perceived performance of a fully cached page even for authenticated users.

### Decision

**Axum streaming response with placeholder replacement.**

```rust
use axum::response::Stream;
use futures::stream;

async fn big_pipe_response(
    html_shell: String,
    placeholders: HashMap<String, Placeholder>,
) -> Stream<impl Stream<Item = Result<Bytes, std::io::Error>>> {
    // Split HTML at placeholder markers
    let segments = split_at_placeholders(&html_shell);
    
    // Stream: shell chunks + placeholder content as it resolves
    let stream = stream::iter(segments).flat_map(move |segment| {
        match segment {
            Segment::Html(html) => stream::once(async { Ok(Bytes::from(html)) }),
            Segment::Placeholder(id) => {
                let p = placeholders.get(&id).unwrap().clone();
                stream::once(async move {
                    let content = p.callback.render().await;
                    Ok(Bytes::from(content))
                })
            }
        }
    });
    
    Stream::new(stream)
}
```

### Rationale

1. **Axum supports streaming responses natively.** Any type implementing `IntoResponse` + `Stream` can be returned from a handler. This maps perfectly to BigPipe.

2. **No JavaScript required for basic case.** The server streams HTML chunks. The browser renders them as they arrive. For cases where placeholders need JS (e.g., replacing a specific DOM element), we send a `<script>` tag that injects the content.

3. **Concurrent placeholder resolution.** Multiple placeholders can be resolved concurrently using `tokio::join!` or `FuturesUnordered`:
   ```rust
   let results = futures::future::join_all(
       placeholders.values().map(|p| async move { (p.id.clone(), p.callback.render().await) })
   ).await;
   ```

4. **Cacheability preserved.** The page shell is cached. Placeholders are not. Cache metadata on the shell excludes placeholder metadata.

### Consequences

- Response must be chunked transfer encoding (HTTP/1.1) or HTTP/2 streaming.
- No buffering middleware after BigPipe (compression must be per-chunk or disabled).
- Placeholder callbacks must be async and fast (they block the stream).

---

## ADR-010: Render Array → Typed Render Tree

**Date:** December 2026  
**Status:** Accepted  

### Context

Drupal's render arrays are PHP arrays with special string keys:
```php
[
  '#type' => 'container',
  '#attributes' => ['class' => ['node']],
  'title' => [
    '#type' => 'html_tag',
    '#tag' => 'h2',
    '#value' => $node->label(),
    '#cache' => ['tags' => ['node:' . $node->id()]],
  ],
  'content' => [...],
  '#weight' => 0,
]
```

This is:
- Stringly-typed (no compiler checks on key names)
- Heterogeneous (mix of render properties and child elements)
- Error-prone (typos in `#type` fail at runtime)

### Decision

**Replace render arrays with a typed `RenderNode` enum and `RenderElement` struct.**

```rust
pub enum RenderNode {
    Element(RenderElement),
    Text(String),
    Html(String),
    Placeholder(Placeholder),
    Empty,
}

pub struct RenderElement {
    pub element_type: String,
    pub theme: Option<String>,
    pub properties: HashMap<String, RenderValue>,
    pub children: Vec<RenderChild>,
    pub weight: i32,
    pub cache: CacheMetadata,
    pub assets: Vec<AttachedAsset>,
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

### Rationale

1. **Compiler checks.** You can't typo `#type` as `#ttype`. The struct field is `element_type: String`.

2. **Clear separation.** Children are in `children: Vec<RenderChild>`, properties in `properties: HashMap`. No more "is `title` a child or a property?" confusion.

3. **Pattern matching.** Rust's `match` exhaustiveness checking ensures all render node types are handled:
   ```rust
   match node {
       RenderNode::Element(el) => { ... }
       RenderNode::Text(s) => { ... }
       RenderNode::Html(s) => { ... }
       RenderNode::Placeholder(p) => { ... }
       RenderNode::Empty => { ... }
   }
   ```

4. **Builder pattern.** Constructing render trees is ergonomic:
   ```rust
   let node = RenderElement::new("container")
       .attribute("class", "node")
       .child("title", RenderElement::new("html_tag")
           .tag("h2")
           .value(entity.label())
           .cache_tags(vec!["node:5"]))
       .child("content", field_formatter.render(...))
       .build();
   ```

5. **Serialization.** Render trees can be serialized (serde) for debugging, caching, or API responses. Render arrays in PHP require custom serialization.

### Consequences

- Module developers must learn the typed API instead of using array keys.
- Some dynamic patterns (arbitrary `#property` names) require the `properties: HashMap<String, RenderValue>` escape hatch.
- Render tree is more verbose than PHP arrays but far more maintainable.
- Migration of PHP render arrays to Rust render trees is mechanical but manual.

---

*Last updated: December 2026*
