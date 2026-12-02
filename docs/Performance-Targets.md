# Performance Targets

> **Last Updated:** December 2026  
> **Methodology:** Benchmarks against Drupal 11 on PHP 8.3 with OPCache + JIT

---

## Benchmark Environment

### Drupal PHP (Baseline)

| Component | Value |
|-----------|-------|
| Drupal version | 11.x (latest) |
| PHP version | 8.3 with OPCache + JIT |
| Web server | Nginx 1.25 + PHP-FPM |
| Database | MySQL 8.0 |
| Workers | 8 PHP-FPM processes |
| Hardware | 8 vCPU, 16GB RAM |
| OPcache | Enabled, file_cache_only=false |
| JIT | tracing mode, buffer_size=64MB |

### Drupal Rust (Target)

| Component | Value |
|-----------|-------|
| Runtime | Tokio (multi-thread, 8 workers) |
| Database | MySQL 8.0 (same instance) |
| Hardware | Same machine (8 vCPU, 16GB RAM) |
| Connection pool | 16 connections |
| Template cache | Enabled |

### Load Testing

| Tool | Purpose |
|------|---------|
| `wrk` | HTTP throughput benchmarking |
| `hey` | Latency distribution |
| `k6` | Realistic scenario simulation |
| `apachebench` | Quick comparative tests |

---

## Target Benchmarks

### 1. Anonymous Page Cache (Cached HTML)

**Scenario:** GET `/node/1`, page is in cache, no DB queries.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Requests/sec | ~2,000 | **50,000+** | **25×** |
| Latency p50 | ~5ms | ~0.2ms | 25× |
| Latency p99 | ~15ms | ~1ms | 15× |
| Memory/worker | ~50MB | ~2MB | 25× |
| CPU utilization | 80% (8 cores) | 60% (8 cores) | — |

**Why:** PHP-FPM spawns worker processes, each loads the full Drupal bootstrap (autoloader, service container, module list). Rust serves from an in-memory page cache via a Tower middleware layer — no bootstrap, no PHP interpreter, no OPCache lookup.

---

### 2. Authenticated Uncached Page

**Scenario:** GET `/node/1`, logged-in user (uid 2), full bootstrap + entity load + render.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Requests/sec | ~200 | **5,000+** | **25×** |
| Latency p50 | ~50ms | ~2ms | 25× |
| Latency p99 | ~120ms | ~8ms | 15× |
| Memory/request | ~150MB | ~8MB | 19× |
| DB queries | ~45 | ~15 | 3× fewer |

**Why:** 
- No PHP interpreter overhead (~30ms saved)
- No autoloader/class resolution (~10ms saved)
- Entity load via sqlx with prepared statements (~5ms vs ~15ms)
- Render tree traversal without array key lookups (~2ms vs ~10ms)
- Hook dispatch via trait vtable (~0.1ms vs ~2ms for 200 hooks)
- Template rendering via Tera with compiled template cache (~3ms vs ~8ms)

---

### 3. Cold Start (Binary/Process Launch)

**Scenario:** Start the application, first request returns 200.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Cold start time | 150-400ms | **<5ms** | **30-80×** |
| First request latency | 500-800ms | <10ms | 50-80× |

**Why:** PHP must bootstrap on every request (or every new FPM worker). Rust loads the binary, reads config, initializes the service container — once. The first request after startup is nearly as fast as subsequent requests.

---

### 4. Entity Load (Database)

**Scenario:** Load 100 nodes with all field data, no cache.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Time | ~200ms | ~30ms | **6-7×** |
| DB queries | ~201 (N+1 for fields) | ~3 (batched) | 67× fewer |
| Memory | ~45MB | ~4MB | 11× |

**Why:**
- Rust uses batched queries (single query for all field data with IN clause)
- sqlx deserializes directly into typed structs (no PHP array conversion)
- Entity objects are allocated in a single arena (bump allocator)
- No serialization to/from cache (entities stay in memory as Rust structs)

---

### 5. Entity Save (Write)

**Scenario:** Save a node with 10 fields (insert + update).

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Insert time | ~35ms | ~8ms | **4×** |
| Update time | ~30ms | ~6ms | **5×** |
| Hook invocations | ~200 (20 hooks × 10 fields) | ~200 (same count) | — |
| Hook overhead | ~2ms total | ~0.01ms total | 200× |

**Why:** Database write time is dominated by I/O, so improvement is less dramatic than reads. But hook invocation overhead drops from ~2-5μs per call to ~1-5ns per call. For 200 hook calls: 0.4ms → 0.001ms.

---

### 6. Form Submission (POST + Process + Redirect)

**Scenario:** Submit node edit form, validate, save, redirect.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Total time | ~120ms | ~20ms | **6×** |
| Validation | ~15ms | ~1ms | 15× |
| Entity save | ~35ms | ~8ms | 4× |
| Form rebuild | ~25ms | ~2ms | 12× |
| Redirect response | ~5ms | ~0.1ms | 50× |

---

### 7. Views Query (List Page)

**Scenario:** View of 50 nodes, 5 fields, exposed filter, pager.

| Metric | Drupal PHP | Drupal Rust | Target Improvement |
|--------|-----------|-------------|-------------------|
| Time | ~180ms | ~15ms | **12×** |
| DB queries | ~55 (entity load + field load + count) | ~4 (batched) | 14× |
| Render time | ~80ms (render array processing) | ~5ms (typed tree) | 16× |
| Template rendering | ~40ms (Twig) | ~8ms (Tera) | 5× |

---

### 8. Concurrent Connections

**Scenario:** Sustained connections, mixed cached/uncached.

| Metric | Drupal PHP (PHP-FPM) | Drupal Rust (Tokio) | Target |
|--------|---------------------|---------------------|--------|
| Max concurrent connections | ~500 (FPM workers) | **10,000+** (async) | **20×** |
| Connections/sec | ~2,000 | ~50,000 | 25× |
| Memory at 10K connections | OOM (~4GB for 500 workers × 50MB) | ~2GB (8 workers × 250MB) | — |
| WebSocket connections | ~100 (PHP limitations) | 10,000+ (native async) | 100× |

**Why:** PHP-FPM uses one process per request. 500 workers = 500 concurrent requests. Tokio uses async I/O on 8 threads, handling thousands of connections per thread via epoll/kqueue.

---

### 9. Memory Usage

| Scenario | Drupal PHP | Drupal Rust | Improvement |
|----------|-----------|-------------|-------------|
| Idle process | ~50MB (FPM master + workers) | ~8MB (binary) | 6× |
| Per-worker | ~50-150MB | ~2-8MB | 6-75× |
| Per-request (peak) | ~50MB | ~4MB | 12× |
| 100 nodes in memory | ~45MB | ~2MB | 22× |
| Cache backend (100K items) | ~200MB (APCu) | ~50MB (moka) | 4× |

---

### 10. Startup / Deployment

| Metric | Drupal PHP | Drupal Rust | Improvement |
|--------|-----------|-------------|-------------|
| Binary size | N/A (interpreted) | ~15-25MB | — |
| Startup time | 150-400ms (per request) | <5ms (once) | 30-80× |
| Config load | ~30ms (YAML parse + cache) | ~2ms (TOML parse) | 15× |
| Module discovery | ~20ms (scan filesystem) | ~1ms (scan directory) | 20× |
| Route compilation | ~15ms (Symfony route compiler) | ~1ms (regex compile) | 15× |
| First response | 500-800ms | <10ms | 50-80× |

---

## Benchmark Methodology

### Test Data

- 10,000 nodes (5 content types: article, page, event, news, blog)
- 50,000 taxonomy terms (5 vocabularies)
- 1,000 users (5 roles)
- 100,000 field instances (average 10 fields per node)
- 500 Views configurations

### Test Scenarios

1. **Cold cache:** Clear all caches, first request
2. **Warm cache:** After cache warmup, steady state
3. **Mixed workload:** 70% anonymous cached, 20% authenticated uncached, 10% POST
4. **Stress test:** Ramp to 10x normal load, measure degradation
5. **Long-running:** 1 hour sustained load, measure memory leaks

### CI Integration

```yaml
# .github/workflows/benchmark.yml
name: Performance Regression
on: [push, pull_request]
jobs:
  benchmark:
    runs-on: benchmark-runner
    steps:
      - uses: actions/checkout@v4
      - name: Build Drupal Rust
        run: cargo build --release
      - name: Start Drupal Rust
        run: ./target/release/drupal-rust &
      - name: Run benchmarks
        run: |
          wrk -t8 -c1000 -d30s http://localhost:8080/node/1
          wrk -t8 -c100 -d30s -H "Cookie: SESS=authenticated" http://localhost:8080/node/1
      - name: Compare with baseline
        run: ./scripts/compare-benchmarks.py
      - name: Fail on regression
        run: ./scripts/check-regression.py --threshold 5
```

### Regression Thresholds

| Metric | Warning | Failure |
|--------|---------|---------|
| Requests/sec | -5% | -10% |
| p99 latency | +10% | +25% |
| Memory/worker | +10% | +25% |
| Startup time | +20% | +50% |

---

## Laravel Rust Comparison

Laravel Rust (announced December 1, 2026) achieved 18× improvement over Laravel PHP. Drupal Rust targets higher improvement because:

1. **Drupal's PHP overhead is larger.** Drupal bootstraps more subsystems per request than Laravel (hook system, module loading, render array processing). Eliminating this overhead yields bigger gains.

2. **Drupal's hook system is slower than Laravel's events.** PHP's `call_user_func_array` for hook dispatch is slower than Laravel's event dispatcher. Rust's trait dispatch is O(1) vs PHP's O(n) function lookup.

3. **Drupal's render arrays are more expensive.** PHP array key lookups for render properties (`#type`, `#theme`, `#cache`) are slower than Rust's struct field access. The render array processing in Drupal is ~30-40% of request time.

4. **But Drupal is more dynamic.** Drupal's entity/field system has more runtime dynamism (fields added via UI, entity types defined by modules). This requires more HashMap lookups in Rust, which are fast but not zero-cost.

**Conservative estimate:** 15-25× improvement for typical pages.  
**Optimistic estimate:** 30×+ for anonymous cached pages, 10-15× for authenticated uncached pages.

---

*Last updated: December 2026*
