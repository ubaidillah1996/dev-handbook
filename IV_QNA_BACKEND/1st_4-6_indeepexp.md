# Soalan 4-6: Masalah → Kenapa → Solusi → Sebelum vs Selepas

---

# Soalan 4: Status Code — 400, 409, 422, 429 atau 503?

## 🔴 Masalah

**Client dapat error tapi tak tahu apa yang salah.** Server pulangkan **500 untuk semua** kesalahan — atau **400 untuk semua** — client tak boleh buat keputusan berdasarkan response.

**Contoh senario:**

```
POST /users {"email": "ali@a.com"}
→ Server: 500 Internal Server Error
```

Client nampak 500 → fikir *"server rosak, aku patut retry"* → **retry 10 kali** → semua dapat 500 → **customer confuse**, **log penuh dengan noise**, **support ticket**.

Sebenarnya: email dah wujud — server patut pulangkan **409** (conflict), bukan 500.

## ❓ Kenapa Masalah Berlaku?

**Status code adalah contract antara server dan client.** Client **percaya** code tu dan **buat keputusan**:

- **4xx** → client punya salah → **jangan retry** (atau fix request dulu)
- **5xx** → server punya salah → **boleh retry** (dengan backoff)
- **429** → rate limit → **retry selepas `Retry-After`**
- **409** → conflict → **client kena faham state semasa dulu**
- **422** → validation → **client kena betulkan request**

Kalau server pulangkan code **salah**, client **buat keputusan salah**.

### 📋 Timeline — Code Salah Buat Client Retry

```
T=0   Client: POST /users {"email": "ali@a.com"}
T=1   Server: email dah wujud → return 500 (SALAH! patut 409)
T=2   Client: "500 = server error, aku retry!"
T=3   Client: POST /users {"email": "ali@a.com"}
T=4   Server: return 500 lagi
T=5   Client: retry lagi (backoff)
T=6   ... 10 kali retry ...
T=20  Client: "Server down! Eskalasi ke oncall"
T=21  Oncall: "Eh, ni conflict biasa je — customer cuba daftar email yang dah wujud"
      
Hasil: 
- 10 retry membazir
- Alert palsu ke oncall
- Customer nampak "Server Error" — bukan "Email dah wujud"
```

## ✅ Solusi: Guna Status Code dengan Semantik Betul

### Jadual Keputusan

| Code | Maksud | Contoh | Client patut buat apa? |
|------|--------|--------|------------------------|
| **400 Bad Request** | Request **malformed** — tak boleh parse | Invalid JSON, missing required field | **Jangan retry** — fix request |
| **422 Unprocessable Content** | Syntax OK, tapi **content fails validation** | End date sebelum start date, email format salah | **Jangan retry** — fix content |
| **409 Conflict** | **Conflict dengan state semasa** resource | Email dah wujud, version mismatch | **Re-read** state, mungkin retry dengan parameter baru |
| **429 Too Many Requests** | **Rate limit** | Client hantar 100 req/min, limit 60 | **Retry selepas `Retry-After`** |
| **503 Service Unavailable** | Server **overloaded / maintenance** | Deploy sedang berjalan | **Retry dengan backoff** |

### Banding 400 vs 422 vs 409 — Yang Selalu Confuse

| | Maksud | Contoh |
|--|--------|--------|
| **400** | **Sintaks** request rosak | `{name: }` — invalid JSON |
| **422** | Sintaks OK, **nilai** salah | `{birth_date: "2099-01-01"}` — valid JSON, tapi tarikh depan |
| **409** | **Conflict dengan state** | `{email: "ali@a.com"}` — valid, tapi email dah wujud |

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — 500 untuk Semua

```javascript
app.post("/users", async (req, res) => {
  try {
    const { email, birth_date } = req.body;
    // (tiada validation)
    const user = await db.one(
      "INSERT INTO users (email, birth_date) VALUES ($1, $2) RETURNING *",
      [email, birth_date]
    );
    res.status(201).json(user);
  } catch (err) {
    // Semua error → 500
    res.status(500).send("error");
  }
});

// Masalah:
// - Invalid JSON → 500 (patut 400)
// - Email dah wujud (unique violation) → 500 (patut 409)
// - Birth date masa depan → 500 (patut 422)
// Client tak boleh bezakan mana satu boleh retry
```

### ✅ SELEPAS — Code dengan Semantik Betul

```javascript
app.post("/users", async (req, res) => {
  // 1. Parse JSON — FastAPI/Express handle ini, tapi let's be explicit
  let body;
  try {
    body = JSON.parse(req.body);
  } catch (err) {
    return res.status(400).json({
      type: "https://api.example.com/errors/malformed-json",
      title: "Malformed JSON",
      status: 400,
      detail: "Request body is not valid JSON"
    });
  }
  
  // 2. Validate content
  const { email, birth_date } = body;
  
  // Email format
  if (!email || !/^[^@]+@[^@]+\.[^@]+$/.test(email)) {
    return res.status(422).json({
      type: "https://api.example.com/errors/invalid-email",
      title: "Invalid Email",
      status: 422,
      detail: "Email must be a valid email address",
      errors: [{ field: "email", message: "Invalid format" }]
    });
  }
  
  // Birth date not in future
  if (birth_date && new Date(birth_date) > new Date()) {
    return res.status(422).json({
      type: "https://api.example.com/errors/future-birth-date",
      title: "Birth Date Cannot Be In Future",
      status: 422,
      detail: "birth_date must be today or earlier",
      errors: [{ field: "birth_date", message: "Cannot be in future" }]
    });
  }
  
  // 3. Insert — handle unique violation
  try {
    const user = await db.one(
      "INSERT INTO users (email, birth_date) VALUES ($1, $2) RETURNING id, email, birth_date",
      [email, birth_date]
    );
    res.status(201).json(user);
  } catch (err) {
    if (err.code === "23505") {  // unique violation
      return res.status(409).json({
        type: "https://api.example.com/errors/email-exists",
        title: "Email Already Exists",
        status: 409,
        detail: "A user with this email already exists"
      });
    }
    throw err;  // 500 untuk error lain — biar error handler handle
  }
});
```

### Rate Limit — 429 dengan Retry-After

```javascript
app.use(rateLimit({
  windowMs: 60 * 1000,  // 1 minit
  max: 60,
  handler: (req, res) => {
    res.status(429).json({
      type: "https://api.example.com/errors/rate-limited",
      title: "Rate Limit Exceeded",
      status: 429,
      detail: "You have exceeded 60 requests per minute"
    });
    res.set("Retry-After", "60");  // client retry selepas 60s
  }
}));
```

### Maintenance / Overload — 503 dengan Retry-After

```javascript
app.use((req, res, next) => {
  if (isMaintenanceMode()) {
    res.set("Retry-After", "3600");  // retry selepas 1 jam
    return res.status(503).json({
      type: "https://api.example.com/errors/maintenance",
      title: "Service Unavailable",
      status: 503,
      detail: "Scheduled maintenance. Please retry after the indicated time."
    });
  }
  next();
});
```

## ❓ Kenapa Solusi Ini Berkesan?

**Tiga sebab:**

1. **Client buat keputusan berdasarkan code**
   - 429 → sleep, retry selepas `Retry-After` ✅
   - 409 → re-read state, tambah logic ✅
   - 422 → tunjuk error ke user, minta betulkan ✅
   - 500 → retry dengan backoff ✅

2. **Alerting jadi accurate**
   - 5xx = server punya masalah → alert oncall
   - 4xx = client punya masalah → no alert (normal traffic)
   - **Tanpa perbezaan ni, oncall dibanjiri alert palsu**

3. **Log jadi meaningful**
   - Monitor **rate of 5xx** → measure server health
   - Monitor **rate of 4xx** → measure client behavior / API misuse
   - **Boleh detect attack** (banyak 400/422 = someone probing)

## 📝 Body Matters — RFC 9457 Problem Details

**Status code saja tak cukup.** Body **mesti bagi detail** yang client boleh parse **programmatically**.

**RFC 9457 Problem Details** — standard JSON shape:

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 422,
  "detail": "Account balance is 50, transfer amount is 100"
}
```

**Field:**
- **`type`** — URI stable (boleh jadi docs link) — client **branch on this** (bukan parse message!)
- **`title`** — short human summary
- **`status`** — HTTP status (redundant tapi berguna)
- **`detail`** — specific human message
- **Extension fields** — `errors` array untuk validation details, `instance` untuk request ID

### ❌ SEBELUM — Message-Only Body

```javascript
res.status(422).json({ error: "End date must be after start date" });

// Masalah:
// - Client kena parse string untuk tahu error type ❌
// - Message berubah bila translator update → client break ❌
// - Tak boleh handle multiple errors ❌
```

### ✅ SELEPAS — Problem Details

```javascript
res.status(422).json({
  type: "https://api.example.com/errors/invalid-date-range",
  title: "Invalid Date Range",
  status: 422,
  detail: "end_date must be after start_date",
  errors: [
    { field: "end_date", message: "must be after start_date" }
  ]
});

// Client:
// if (err.type === "https://api.example.com/errors/invalid-date-range") {
//   highlight end_date field
// }
// Stable. Machine-readable. Tidak bergantung pada message string.
```

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **500 untuk semua error** | Client tak boleh buat keputusan. Alert palsu |
| **400 untuk validation error** | Patut 422. 400 = syntax rosak, 422 = content salah |
| **409 untuk rate limit** | Patut 429. 409 = conflict dengan state, 429 = rate limit |
| **Tak hantar `Retry-After` untuk 429/503** | Client tak tahu berapa lama nak tunggu — retry immediately → lagi kena rate limit |
| **Body cuma `{error: "something"}`** | Client kena parse string. Message berubah = client break |
| **400 untuk invalid JSON, 422 untuk missing field** | Kedua-dua patut 400 (malformed) atau 422 (validation) — ikut strictness |

---

# Soalan 5: REST, gRPC, atau GraphQL?

## 🔴 Masalah

**Team pilih API style randomly** — atau **ikut hype**. Kemudian **regret**:

- **REST** untuk **internal service-to-service** yang perlukan **streaming** dan **performance** → **slow, verbose**, JSON parsing mahal
- **gRPC** untuk **public API** → **browser tak support** tanpa proxy, **debugging susah** (binary Protobuf), **tooling kurang**
- **GraphQL** untuk **simple CRUD** → **overkill**, **query cost control** jadi nightmare, **N+1** dalam resolver
- **GraphQL** untuk **mobile app dengan banyak screens** → actually **good fit**, tapi team tak utilize

## ❓ Kenapa Masalah Berlaku?

**Setiap API style ada trade-off different.** Pilih berdasarkan:

1. **Siapa client?** — browser, mobile, internal service, partner
2. **Macam mana client guna?** — CRUD simple, complex query, streaming, real-time
3. **Apa constraint?** — bandwidth, latency, tooling, security

**Salah pilih** → **technical debt** yang susah nak undo (client dah integrate).

## ✅ Solusi: Pilih Berdasarkan Client + Use Case

### Perbandingan

| | REST | gRPC | GraphQL |
|--|------|------|---------|
| **Protocol** | HTTP/1.1 (JSON) | HTTP/2 (Protobuf binary) | HTTP (JSON) |
| **Client** | Semua (browser, mobile, curl) | Browser perlu proxy/gRPC-Web, native support | Browser support |
| **Typed contract** | OpenAPI (optional) | `.proto` (required) | Schema (required) |
| **Streaming** | SSE / WebSocket (separate) | Native (bi-directional) | Subscription (extra setup) |
| **Caching** | HTTP caching works | No HTTP caching (different layer) | No HTTP caching (client-managed) |
| **Payload** | Verbose JSON | Compact Protobuf | Client-controlled (pilih field) |
| **Tooling** | Mature (Postman, Swagger) | Good (grpcurl, BloomRPC) | Good (GraphiQL, Apollo) |
| **Debugging** | Easy (curl, browser) | Harder (binary) | Medium (GraphiQL) |
| **Query cost control** | Server-side (fixed per endpoint) | Server-side (fixed per method) | **Client-controlled** — perlu limits |

### Bila Guna Apa

**REST over JSON** → **public & partner APIs**
- Semua client boleh call
- HTTP caching works (ETag, Cache-Control)
- Tooling mature (OpenAPI, Swagger)
- **Contoh:** Stripe API, GitHub API

**gRPC** → **internal service-to-service**
- Typed contract (`.proto`)
- Streaming (bi-directional)
- Compact Protobuf (smaller payload, faster parsing)
- **Browser perlu proxy atau gRPC-Web**
- **Contoh:** Google internal services, microservices dalam Kubernetes

**GraphQL** → **banyak client screens perlukan different shapes of same data**
- Client **pilih field** yang dia perlukan
- **Satu endpoint** untuk banyak query
- **Tapi** query cost control pindah ke server — perlu **depth limits**, **cost analysis**, **persisted queries**
- **Contoh:** Shopify Storefront API, GitHub GraphQL API

### 🎯 Yang Best Practice: Guna Dua

**Banyak sistem guna dua:**
- **gRPC inside** — service-to-service (fast, typed, streaming)
- **REST atau GraphQL at edge** — client-facing

**Contoh architecture:**
```
Mobile App → REST API → [gRPC] → User Service
                     → [gRPC] → Order Service
                     → [gRPC] → Payment Service
```

**Kenapa:**
- **Inside:** Services communicate via gRPC — fast, typed, streaming
- **At edge:** Client guna REST — simple, cacheable, universal
- **GraphQL** untuk **specific use case** — contoh: mobile app yang perlukan banyak data shapes

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — gRPC untuk Public API

```protobuf
// user.proto — internal gRPC service
service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
}
```

```javascript
// Client — browser
// ❌ Browser tak support gRPC natively
// ❌ Perlu gRPC-Web proxy (extra infra)
// ❌ Debugging susah — binary Protobuf tak boleh curl
```

**Masalah:**
- Partner/client perlu **Protobuf tooling** untuk integrate
- Browser **tak boleh call** tanpa proxy
- **Cache** tak boleh guna HTTP caching
- **Documentation** kurang accessible (`.proto` tak macam OpenAPI)

### ✅ SELEPAS — REST untuk Public, gRPC untuk Internal

```javascript
// REST untuk public — simple, universal
app.get("/api/users/:id", async (req, res) => {
  // Call internal gRPC
  const user = await userServiceClient.getUser({ id: req.params.id });
  res.set("ETag", `"v${user.version}"`);
  res.json({ id: user.id, name: user.name, email: user.email });
});
```

```protobuf
// gRPC untuk internal — fast, typed
service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
}
```

**Faedah:**
- **Public:** REST — semua client boleh call, HTTP caching, docs mudah
- **Internal:** gRPC — fast, typed, streaming
- **Each layer guna tool yang sesuai**

### ❌ SEBELUM — GraphQL tanpa Query Cost Control

```javascript
// GraphQL schema — no limits
const typeDefs = `
  type Query {
    users: [User]
    orders: [Order]
  }
  type User {
    id: ID
    name: String
    orders: [Order]  // nested
    posts: [Post]    // nested
  }
`;

// Client boleh query:
// query {
//   users {
//     orders { 
//       items { 
//         product { 
//           reviews { 
//             author { orders { ... } }  // infinite depth!
//           }
//         }
//       }
//     }
//   }
// }
```

**Masalah:**
- **Infinite depth** — query boleh jadi **sangat mahal**
- **N+1 dalam resolver** — setiap user → query orders → query items → ...
- **DoS vector** — client boleh bawa server down dengan satu query
- **No caching** — HTTP caching tak works

### ✅ SELEPAS — GraphQL dengan Cost Control

```javascript
import { createComplexityLimitRule } from "graphql-validation-complexity";
import depthLimit from "graphql-depth-limit";
import { persistedQueryMiddleware } from "./persisted-queries";

// 1. Depth limit — max 5 levels
const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [
    depthLimit(5),
    createComplexityLimitRule(1000, {
      onCost: (cost) => {
        if (cost > 500) {
          logger.warn(`High-cost GraphQL query: ${cost}`);
        }
      }
    })
  ],
  // 2. Query timeout
  plugins: [
    {
      requestDidStart() {
        return {
          didStart({ request }) {
            return {
              willSendResponse() {
                // Enforce timeout
              }
            };
          }
        };
      }
    }
  ]
});

// 3. Persisted queries — client hantar hash, server lookup query
app.use("/graphql", persistedQueryMiddleware({
  allowUnpersisted: false,  // production: only whitelisted queries
  ttl: 24 * 60 * 60 * 1000  // 24h
}));

// 4. DataLoader untuk elak N+1
const userLoader = new DataLoader(async (userIds) => {
  const users = await db.many(
    "SELECT * FROM users WHERE id = ANY($1)",
    [userIds]
  );
  const byId = new Map(users.map(u => [u.id, u]));
  return userIds.map(id => byId.get(id));
});

const resolvers = {
  Order: {
    user: (order) => userLoader.load(order.user_id)  // batched
  }
};
```

**Faedah:**
- **Depth limit** → query tak boleh bersarang terlalu dalam
- **Cost analysis** → query mahal dapat flag / reject
- **Persisted queries** → whitelist query yang sah, elak arbitrary query
- **DataLoader** → N+1 jadi N+1 batched → 2 queries instead of N+1

## ❓ Kenapa Solusi Ini Berkesan?

**Pilih berdasarkan client + use case:**

| Siapa client | Use case | Pilih |
|--------------|----------|-------|
| **Public/partner** | Simple CRUD, cacheable | **REST** |
| **Internal service** | Fast, typed, streaming | **gRPC** |
| **Mobile app** | Banyak screens, different shapes | **GraphQL** + cost control |
| **Browser** | Universal access | **REST** (atau GraphQL) |

**Banyak sistem guna dua:**
- **gRPC inside** — fast, typed
- **REST at edge** — simple, cacheable

**Trade-off:**
- **REST** → mature, cacheable, universal — tapi verbose
- **gRPC** → fast, typed, streaming — tapi browser support kurang
- **GraphQL** → flexible query — tapi perlu cost control ketat

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **gRPC untuk public API** | Browser tak support. Partner perlu Protobuf tooling |
| **GraphQL tanpa depth limit** | Client boleh DoS server dengan nested query |
| **GraphQL tanpa DataLoader** | N+1 dalam resolver — setiap parent → query children |
| **GraphQL tanpa persisted queries** | Client boleh send arbitrary query → cost unpredictable |
| **REST untuk internal streaming** | Perlukan WebSocket/SSE separate — lebih complex |
| **Pilih GraphQL untuk simple CRUD** | Overkill. REST lebih simple, cacheable |
| **Tak document API** | Client tak tahu contract — OpenAPI/`.proto`/GraphQL schema wajib |

---

# Soalan 6: Endpoint untuk Kerja Yang Ambil Masa (Large Export)

## 🔴 Masalah

**Request yang ambil masa lama (contoh: 5 minit untuk export 1 juta rows)**:

- **HTTP request timeout** — client timeout 30s, LB timeout 60s → **request mati sebelum siap**
- **Connection pool habis** — request pegang thread selama 5 minit → **request lain tak dapat thread**
- **Client tak tahu status** — timeout = client fikir gagal, padahal server masih proses
- **Retry** — client retry → **dua export berjalan serentak** → **double work**
- **Deploy semasa request** — Kubernetes drain connections → **request terputus separuh jalan**

### 📋 Timeline — Synchronous Export 5 Minit

```
T=0    Client: POST /exports {format: "csv", rows: 1000000}
T=1    Server: mula process — pegang thread, pegang DB connection
T=30   Client: timeout 30s (default) → fikir gagal
T=31   Client: retry → POST /exports {format: "csv", rows: 1000000}
T=32   Server: request KEDUA datang → mula process lagi (thread baru)
T=60   Load Balancer: idle timeout 60s → tutup connection request 1
T=61   Server: request 1 masih process, tapi connection dah tutup
T=62   Server: request 2 masih process
T=120  Request 1 siap — cuba tulis response → connection dah tutup → LOST
T=180  Request 2 siap — tulis response → client dah tak tunggu → LOST
T=181  Deploy → Kubernetes drain connections → request 3 (kalau ada) terputus

Hasil:
- Client: "Export gagal" (padahal dua-dua berjaya dalam server!)
- Server: 2 export berjalan, 2x load, results lost
- Client cuba lagi → 3rd export → again
```

## ❓ Kenapa Masalah Berlaku?

**Synchronous request** = server **pegang request terbuka** sampai siap:

1. **Load balancer idle timeout** — AWS ALB default 60s, nginx 60s → request mati
2. **Client timeout** — browser 30s, fetch API 30s → client berhenti tunggu
3. **Connection pool** — thread dan DB connection **dipegang** sepanjang 5 minit → request lain tersekat
4. **Deploy** — Kubernetes drain connections → in-flight request terputus
5. **Retry** — client timeout → retry → **duplicate work**

**Ini semua risiko yang tak berkaitan dengan kod awak** — infrastruktur yang akan fail.

## ✅ Solusi: Async Pattern — 202 Accepted + Status URL

**Jangan hold request open.** Accept job, return **202 Accepted** dengan **Location header** ke status resource, run dalam **background worker**.

### 📋 Timeline — Async Export

```
T=0    Client: POST /exports {format: "csv", rows: 1000000}
T=1    Server: INSERT INTO jobs (status='pending', ...) RETURNING id=881
T=2    Server: enqueue job ke background worker (Redis, SQS, BullMQ)
T=3    Server: return 202 Accepted
       Location: /exports/881
       Body: {status: "pending", status_url: "/exports/881"}

T=4    Client: GET /exports/881
       → 200 OK {status: "running", progress: 0.4}

T=5    Background worker: proses 1 juta rows → CSV file → upload S3
T=6    Worker: UPDATE jobs SET status='done', download_url='...' WHERE id=881

T=7    Client: GET /exports/881
       → 200 OK {status: "done", download_url: "https://s3.../export-881.csv"}

T=8    Client: GET download_url → download CSV ✅

Alternatif: Server hantar webhook bila siap
```

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — Synchronous Export

```javascript
app.post("/exports", async (req, res) => {
  const { format, rows } = req.body;
  
  // 1. Query 1 juta rows (ambil masa)
  const data = await db.many("SELECT * FROM orders LIMIT $1", [rows]);
  
  // 2. Convert to CSV (ambil masa)
  let csv = "id,customer_id,amount,created_at\n";
  for (const row of data) {
    csv += `${row.id},${row.customer_id},${row.amount},${row.created_at}\n`;
  }
  
  // 3. Return — tapi client dah timeout!
  res.set("Content-Type", "text/csv");
  res.set("Content-Disposition", "attachment; filename=export.csv");
  res.send(csv);
});

// Masalah:
// - 5 minit → client timeout 30s
// - Thread + DB connection dipegang 5 minit
// - Request lain tersekat
// - Deploy semasa request → terputus
// - Retry → 2 export berjalan
```

### ✅ SELEPAS — Async Export Pattern

**Schema DB:**

```sql
CREATE TABLE export_jobs (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL,
  format TEXT NOT NULL,  -- 'csv' | 'json'
  filters JSONB,         -- filter params
  status TEXT NOT NULL DEFAULT 'pending',  -- 'pending' | 'running' | 'done' | 'failed'
  progress FLOAT DEFAULT 0,
  download_url TEXT,
  error_message TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  idempotency_key TEXT UNIQUE
);

-- Index untuk cepat lookup
CREATE INDEX idx_export_jobs_status ON export_jobs (status) WHERE status IN ('pending', 'running');
```

**Endpoint — Return 202 immediately:**

```javascript
app.post("/exports", async (req, res) => {
  const { format, filters } = req.body;
  const idempotencyKey = req.headers["idempotency-key"];
  
  // Check idempotency key (Soalan 2)
  if (idempotencyKey) {
    const existing = await db.oneOrNone(
      "SELECT * FROM export_jobs WHERE idempotency_key = $1",
      [idempotencyKey]
    );
    if (existing) {
      return res.status(202).json({
        job_id: existing.id,
        status: existing.status,
        status_url: `/exports/${existing.id}`
      });
    }
  }
  
  // Create job record — tak process apa-apa lagi
  const job = await db.one(
    `INSERT INTO export_jobs (user_id, format, filters, idempotency_key)
     VALUES ($1, $2, $3, $4)
     RETURNING id`,
    [req.user.id, format, filters, idempotencyKey]
  );
  
  // Enqueue ke background worker (contoh: BullMQ dengan Redis)
  await exportQueue.add("export", { jobId: job.id }, {
    jobId: String(job.id),     // prevent duplicate
    attempts: 3,
    backoff: { type: "exponential", delay: 5000 },
    removeOnComplete: false
  });
  
  // Return 202 Accepted + Location header
  res.status(202).set("Location", `/exports/${job.id}`).json({
    job_id: job.id,
    status: "pending",
    status_url: `/exports/${job.id}`
  });
});

// GET — status endpoint
app.get("/exports/:id", async (req, res) => {
  const job = await db.oneOrNone(
    "SELECT id, status, progress, download_url, error_message FROM export_jobs WHERE id = $1 AND user_id = $2",
    [req.params.id, req.user.id]
  );
  
  if (!job) {
    return res.status(404).json({
      type: "https://api.example.com/errors/job-not-found",
      title: "Export Job Not Found",
      status: 404
    });
  }
  
  if (job.status === "pending" || job.status === "running") {
    return res.status(200).json({
      job_id: job.id,
      status: job.status,
      progress: job.progress
    });
  }
  
  if (job.status === "done") {
    return res.status(200).json({
      job_id: job.id,
      status: "done",
      download_url: job.download_url
    });
  }
  
  // failed
  return res.status(200).json({
    job_id: job.id,
    status: "failed",
    error_message: job.error_message
  });
});
```

**Background worker:**

```javascript
// BullMQ worker
exportQueue.process("export", async (job) => {
  const { jobId } = job.data;
  
  await db.none(
    "UPDATE export_jobs SET status = 'running', started_at = NOW() WHERE id = $1",
    [jobId]
  );
  
  try {
    // 1. Query data dalam batches (bukan 1 juta sekaligus)
    //    Cursor/pagination untuk resumable
    const jobRecord = await db.one("SELECT * FROM export_jobs WHERE id = $1", [jobId]);
    
    const csvStream = new PassThrough();
    const s3Upload = s3.upload({
      Bucket: "exports",
      Key: `export-${jobId}.csv`,
      Body: csvStream,
      ContentType: "text/csv"
    });
    
    csvStream.write("id,customer_id,amount,created_at\n");
    
    let cursor = 0;
    let totalProcessed = 0;
    
    while (true) {
      const batch = await db.many(
        "SELECT * FROM orders WHERE id > $1 ORDER BY id LIMIT 1000",
        [cursor]
      );
      if (batch.length === 0) break;
      
      for (const row of batch) {
        csvStream.write(`${row.id},${row.customer_id},${row.amount},${row.created_at}\n`);
      }
      
      cursor = batch[batch.length - 1].id;
      totalProcessed += batch.length;
      
      // Update progress (kalau tahu total)
      const total = await db.one("SELECT COUNT(*) FROM orders");
      const progress = totalProcessed / parseInt(total.count);
      
      await db.none(
        "UPDATE export_jobs SET progress = $1 WHERE id = $2",
        [progress, jobId]
      );
      
      // Checkpoint — kalau crash, resume dari cursor
      await job.updateData({ ...job.data, cursor });
    }
    
    csvStream.end();
    const uploadResult = await s3Upload.done();
    
    // 2. Update job — done
    await db.none(
      `UPDATE export_jobs 
       SET status = 'done', progress = 1, download_url = $1, completed_at = NOW()
       WHERE id = $2`,
      [uploadResult.Location, jobId]
    );
    
    // 3. Optional — hantar webhook atau email
    // await sendWebhook(jobRecord.user_id, { job_id: jobId, download_url: uploadResult.Location });
    
  } catch (err) {
    await db.none(
      "UPDATE export_jobs SET status = 'failed', error_message = $1 WHERE id = $2",
      [err.message, jobId]
    );
    throw err;  // BullMQ akan retry
  }
});
```

## ❓ Kenapa Solusi Ini Berkesan?

**Enam sebab:**

1. **Request pendek** — 202 return dalam **milliseconds** → client tak timeout, LB tak timeout
2. **Thread + connection pool bebas** — request selesai cepat → request lain boleh jalan
3. **Client poll status URL** — tahu exact status, boleh tunjuk progress bar
4. **Background worker** — process dalam thread berasingan, tak affect request path
5. **Idempotent job** — `jobId` dalam queue prevent duplicate; `idempotency_key` di DB prevent duplicate dari client retry
6. **Resumable** — cursor checkpoint dalam job data → kalau worker crash, restart dari cursor (bukan dari awal)

**Plus:**
- **Webhook option** — kalau client tak nak poll, server hantar webhook bila siap
- **Deploy safe** — worker handle SIGTERM, finish current job, exit
- **Scalable** — tambah worker = tambah throughput

## 🎯 Job Mesti Idempotent & Resumable

**Kenapa:** Worker boleh **crash** atau **restart** (deploy, OOM, node failure).

**Job kena:**
- **Idempotent** — kalau retry, tak duplicate side effect
- **Resumable** — kalau crash separuh jalan, restart dari **checkpoint** (bukan dari awal)

**Implementasi resumable:**
```javascript
// Job data simpan cursor
{
  jobId: 881,
  cursor: 50000,        // dah process 50,000 rows
  totalProcessed: 50000
}

// Worker restart — read cursor dari job data
const cursor = job.data.cursor || 0;
// Continue dari cursor, bukan dari 0
```

**Implementasi idempotent:**
- **Job ID** = `export-${jobId}` — BullMQ drop duplicate
- **Output file** = `export-${jobId}.csv` — overwrite, bukan append
- **DB update** — `WHERE id = $1`, idempotent

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Hold request open 5 minit** | LB timeout 60s, client timeout 30s → request mati |
| **Return 200 instead of 202** | 202 = accepted but not processed. 200 = done |
| **Tak hantar Location header** | Client tak tahu mana nak poll status |
| **Tak ada status endpoint** | Client tak boleh tahu bila siap |
| **Job tak idempotent** | Worker retry → duplicate export (2x cost) |
| **Job tak resumable** | Worker crash → restart dari awal (bazir) |
| **Process semua rows sekali gus** | Memory habis. Guna streaming / pagination |
| **No progress tracking** | Client tak tahu kalau stuck atau masih process |
| **No error handling** | Job gagal diam-diam, client tunggu forever |
| **Synchronous DB query di request handler** | Thread pegang connection selama 5 minit |

## 📝 Webhook Alternatif

**Client tak nak poll?** Server **hantar webhook** bila siap:

```javascript
// Client provide webhook URL bila create export
POST /exports
{
  "format": "csv",
  "webhook_url": "https://client.example.com/webhooks/export"
}

// Server hantar webhook bila siap
// POST https://client.example.com/webhooks/export
// {
//   "job_id": 881,
//   "status": "done",
//   "download_url": "https://s3.../export-881.csv"
// }
```

**Trade-off:**
- **Polling** — simple, client control, tapi bazir (banyak request empty)
- **Webhook** — efficient, tapi client perlu expose endpoint, **need signing** (Soalan 28) untuk trust

**Best practice:** Support both — client pilih.

---

# Ringkasan Cepat (Q4-6)

| Soalan | Masalah | Solusi | Kunci |
|--------|---------|--------|-------|
| **4. Status Code** | 500 untuk semua → client tak tahu nak buat apa | Code dengan semantik betul + Problem Details body | 400 syntax, 422 validation, 409 conflict, 429 rate limit, 503 maintenance; `Retry-After` untuk 429/503 |
| **5. REST/gRPC/GraphQL** | Pilih random → regret | Pilih berdasarkan client + use case | REST = public/partner; gRPC = internal; GraphQL = many screens + cost control; guna dua: gRPC inside, REST at edge |
| **6. Long-running work** | Hold request open → timeout, connection habis, deploy drop | 202 Accepted + Location header + background worker | Job idempotent + resumable; client poll status atau webhook |

**Benang merah Q4-6:**
- **Q4** — **Contract dengan client** — code + body adalah **interface** yang client bergantung pada
- **Q5** — **Pilih tool yang sesuai** — bukan hype, tapi **client + use case**
- **Q6** — **Async untuk kerja panjang** — jangan hold request, **decouple** dengan queue + status endpoint

**Kaitan dengan Q1-3:**
- **Q4** (status code) dan **Q2** (idempotency key) — kedua-dua tentang **bagaimana client tahu apa berlaku** dan **apa nak buat seterusnya**
- **Q6** (async export) guna **Q2** (idempotency key untuk create job) dan **Q4** (202 Accepted, 409 conflict untuk duplicate)

Nak aku sambung Q7-9 (Databases — B-tree index, N+1, isolation levels)?