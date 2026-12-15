# Comprehensive Diagnosis Report: 500 Errors Analysis

**Date:** December 15, 2026
**Window analyzed:** last 15 minutes (≈11:28–11:43 local time)
**Service:** alumnus_app_66b8 (started 11:35:13)
**Endpoint:** `GET /students/db-leaky-connections`

---

## 1. Metrics Analysis (Prometheus)

**Metric:** `http_server_duration_milliseconds` (OpenTelemetry HTTP instrumentation, scraped from the collector)

**Request counts:**

| Status | Total (counter) | Last 15m (`increase`) |
|--------|-----------------|-----------------------|
| 200 | 1 | 0 (counted before the first scrape) |
| **500** | **237** | **≈238** |

**Response Time for failures (500):**
- Mean: **1001 ms** (`sum / count`)
- Histogram: 1 request in the 750–1000 ms bucket, all others in the 1000–2500 ms bucket
- `histogram_quantile` estimates p50 / p95 / p99 = 1747 / 2425 / 2484 ms. These are inflated because Prometheus interpolates inside the wide 1000–2500 ms bucket. Tempo shows the real durations are **1000–1008 ms**.

**Error Rate over time (500s per minute):**

| 11:35 | 11:36 | 11:37 | 11:38 | 11:39 | 11:40 | 11:41 | 11:42 | 11:43 |
|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| 4 | 30 | 30 | 30 | 30 | 30 | 30 | 30 | 22.6 (partial) |

- Steady load of ~1 request every 2 s, and effectively **100% of requests fail** after the first one.

---

## 2. Logs Analysis (Loki)

**Query:** `{service_name="alumnus_app_66b8"} | detected_level!="info"`

**Volume:** 234 error-level logs, all with message `"Error processing request"`. That's about the same as the 500 count in this window.

**Error fields (structured, from pino instrumentation):**
- `err_type`: `Error`
- `err_message`: `timeout exceeded when trying to connect`
- `severity_text`: `error` (severity_number 17)
- Each log carries `trace_id` and `span_id`

**Stack Trace** (233 of 234 logs; the other one's stack starts in Node internals at `runNextTicks`):
```
Error: timeout exceeded when trying to connect
    at node_modules/pg-pool/index.js:45:11
    at async DbLeakyConnectionsScenario.createConnection (src/scenarios/db-leaky-connections/main.ts:52:20)
    at async Object.<anonymous> (src/scenarios/db-leaky-connections/main.ts:84:24)
```

**Error logs per minute:**

| 11:35 | 11:36 | 11:37 | 11:38 | 11:39 | 11:40 | 11:41 | 11:42 | 11:43 |
|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| 20 | 30 | 30 | 30 | 30 | 30 | 30 | 30 | 4 (partial) |

**Startup timeline:**

| Time | Event |
|------|-------|
| 11:35:13 | Scenario `db-leaky-connections` initialized and routes registered |
| 11:35:17 | The only successful request |
| 11:35:19 | First error; failures continue from here |

---

## 3. Traces Analysis (Tempo)

**Query:** `{resource.service.name="alumnus_app_66b8" && span.http.route="/students/db-leaky-connections" && status=error}`

**Trace Statistics:**
- **234 error traces** in the window
- Duration: min **1000 ms**, median **1002 ms**, max **1008 ms**
- 4 spans per trace, 3 of them in error
- The only successful trace: `815f3c7b18b7e7650689fb3e09c3062f` at 11:35:17, **16 ms**

**Trace ID Example:** `479323a163e80e0f88b6c55917dab5f9`

**Span Hierarchy:**
```
GET  [@opentelemetry/instrumentation-undici]              1002.7 ms  ERROR
└─ GET /students/db-leaky-connections  [instrumentation-http]  1001.0 ms  ERROR  http.status_code=500
   └─ request  [@fastify/otel]                             1000.5 ms
      └─ handler - fastify -> @fastify/otel                1000.7 ms  ERROR
           event: exception
             exception.type:    Error
             exception.message: timeout exceeded when trying to connect
             exception.stacktrace: pg-pool/index.js:45 → main.ts:52 → main.ts:84
```

**No database span:** the failing traces have **no `pg` query span**. The request spends its whole second waiting for a pool connection and never runs a query.

---

## 4. Root Cause Analysis

### **Primary Issue: Database Connection Leak → Pool Exhaustion**

**File:** `src/scenarios/db-leaky-connections/main.ts`

| Line | What happens |
|------|--------------|
| 25–31 | Pool created with `max: 2` and `connectionTimeoutMillis: 1000` |
| 84 | Handler calls `this.createConnection(...)` (caller frame in the stack trace) |
| 52 | `await this.pool.connect()` throws after 1 s because the pool is full (where the error is thrown) |
| 55 | Client is pushed to `leakedConnections`, so idle cleanup can't free it |
| **87** | `client.query(...)` runs, but **no `client.release()` follows**, and there's no `finally` block (**the actual bug**) |
| 98–112 | The `catch` returns 500 and doesn't release the connection either |

**Mechanism:**
1. The first request(s) take a connection from the pool and never return it.
2. Once the pool's 2 slots are used, every later `pool.connect()` waits 1 s and then fails with `timeout exceeded when trying to connect`.
3. The handler catches the error, records it on the span, logs it, and returns 500.

---

## 5. Correlation Summary

| Signal | Prometheus | Loki | Tempo | Code |
|--------|-----------|------|-------|------|
| Failure count (15m) | ≈238 × 500 | 234 error logs | 234 error traces | – |
| Successes | 1 × 200 | – | 1 trace, 16 ms, 11:35:17 | pool `max: 2` |
| Latency | mean 1001 ms (1000–2500 ms bucket) | – | 1000–1008 ms | `connectionTimeoutMillis: 1000` (L29) |
| Rate / onset | ~30 per min from 11:35 | 20 → 30 per min from 11:35:19 | first error 11:35:19 | – |
| Error | `http_status_code=500` | `timeout exceeded when trying to connect` | `exception` event on the handler span | thrown by `pool.connect()` (L52) |
| Link between sources | `http_route` label | `trace_id` / `span_id` | the same trace and span IDs | stack trace L84 → L52 |
| Root cause | – | – | no `pg` query span | **missing `client.release()` after L87** |

**Example correlation:** Loki log `trace_id=479323a163e80e0f88b6c55917dab5f9`, `span_id=52931b6c68118c6c` matches the Tempo handler span with the same IDs, which threw the exception after 1000.7 ms and returned 500. That request is part of the Prometheus 500 count in the 1000–2500 ms bucket.

**Note:** The success count is 1 in both Prometheus and Tempo, not the 2 the pool size allows. That doesn't change the diagnosis.

---

## 6. Diagnosis Table

| Category | Finding | Evidence |
|----------|---------|----------|
| **Endpoint** | `GET /students/db-leaky-connections` | All data sources |
| **HTTP Status** | 500 Internal Server Error | Metrics + Traces |
| **Volume** | ≈238 failures vs 1 success | Metrics + Logs + Traces |
| **Response Time** | 1000–1008 ms (pool acquire timeout) | Traces + metric mean |
| **Error Type** | `timeout exceeded when trying to connect` (pg-pool) | Logs + Traces |
| **Root Cause** | Connection never released (leak) | Code + missing `pg` span |
| **File** | `src/scenarios/db-leaky-connections/main.ts` | Stack trace |
| **Error thrown at** | Line 52 (`pool.connect()`) | Stack trace |
| **Caller** | Line 84 (handler) | Stack trace |
| **Bug location** | After line 87: no `client.release()` / `finally` | Source code |
| **Service** | `alumnus_app_66b8` (Node.js 22.23.2) | Resource attributes |

---

## 7. Recommended Fix

```typescript
app.get('/students/db-leaky-connections', async (_request, reply) => {
  let client: pg.PoolClient | undefined
  try {
    client = await this.pool!.connect()
    const { rows } = await client.query('SELECT * FROM students LIMIT 1')
    return reply.send({ students: rows, message: 'Students retrieved successfully' })
  } catch (error) {
    // record exception + return 500 (unchanged)
  } finally {
    client?.release() // always return the connection to the pool
  }
})
```

- Remove `this.leakedConnections.push(client)` (line 55), or use `pool.query()` directly so the pool handles acquire and release itself.
- **Temporary workaround:** `POST /students/db-leaky-connections/reset` frees the leaked connections, but they fill up again within 2 requests.
- **Long-term:** add pool metrics (total / idle / waiting) and alert on them, and size `max` and the timeout from load testing.

---

## Conclusion

Metrics, logs and traces all point to the same failure. `/students/db-leaky-connections` takes a connection from a 2-connection `pg` pool for each request and never releases it. After the first request, every request waits 1 s at `main.ts:52` (called from `main.ts:84`), then times out and returns 500. The bug is the missing `client.release()` in a `finally` block after the query at `main.ts:87`.

---

**Report Generated:** December 15, 2026
**Investigation Method:** Multi-signal observability correlation (Metrics + Logs + Traces + source code)
**Tools Used:** Prometheus (`:9090`), Loki (`:3100`), Tempo (`:3200`) HTTP APIs
