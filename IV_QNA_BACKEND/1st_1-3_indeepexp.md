# Soalan 1-3: Masalah → Kenapa → Solusi → Kenapa → Sebelum vs Selepas

---

# Soalan 1: Safe vs Idempotent HTTP Methods

## 🔴 Masalah

Dalam sistem distributed, **network blip berlaku**. Client hantar request, server **dah proses**, tapi **response hilang** dalam perjalanan. Client tak tahu request tu berjaya atau tidak. Client **retry**.

Kalau request tu **POST** (contoh: bayar RM100), server **proses dua kali** → **customer dicaj RM200**.

## ❓ Kenapa Masalah Berlaku?

**Timeout ≠ Failure.** Client cuma tahu "tak dapat response dalam masa X" — tapi **tak tahu** sama ada:
- Server tak terima request (safe to retry)
- Server terima tapi belum proses (safe to retry)
- Server dah proses, tapi response hilang (retry = **duplicate**!)

Client **tak ada cara nak tahu** beza antara tiga ni. Jadi client retry — dan kalau request tu **tak idempotent**, retry = **side effect berganda**.

### 📋 Timeline Sebenar — POST Payment

```
T=0s   Client → POST /payments {amount: 100} [Idempotency: xyz]
T=1s   Server terima, charge RM100 ke Stripe ✅
T=2s   Server commit DB, tulis response ke buffer
T=3s   Response dalam perjalanan — NETWORK DROP! ⚡
T=4s   Client: "Timeout! Tak dapat response dalam 5s"
T=5s   Client retry → POST /payments {amount: 100}
T=6s   Server terima, charge RM100 LAGI ❌
       Total: Customer dicaj RM200 untuk satu order
```

## ❓ Kenapa Perlu Tahu Safe vs Idempotent?

Sebab **client, proxy, load balancer** guna peraturan ni untuk **auto-retry** dan **caching**.

RFC 9110 §9.2.2: **client boleh auto-retry** idempotent request bila connection drop — **tanpa tanya user**.

Kalau method **dilabel salah** (contoh: GET yang padam sesuatu) → proxy boleh **retry GET** (sebab GET idempotent) → **padam dua kali**.

## ✅ Solusi: Guna Method dengan Semantik Betul

### Perbandingan

| Method | Safe? | Idempotent? | Maksud |
|--------|-------|-------------|--------|
| **GET** | ✅ | ✅ | Baca sahaja |
| **HEAD** | ✅ | ✅ | Same as GET tapi no body |
| **PUT** | ❌ | ✅ | Replace seluruh resource |
| **DELETE** | ❌ | ✅ | Padam resource |
| **POST** | ❌ | ❌ | Cipta / trigger side effect |
| **PATCH** | ❌ | ❌ | Partial update (boleh idempotent kalau guna absolute value) |

## 🔄 Sebelum vs Selepas

### ❌ SEBELUM — Salah Guna Method

```javascript
// SALAH — GET yang padam resource
app.get("/delete-user/:id", async (req, res) => {
  await db.query("DELETE FROM users WHERE id = $1", [req.params.id]);
  res.send("deleted");
});

// Masalah:
// 1. GET sepatutnya safe (tak ubah state)
// 2. Proxy/LB boleh cache GET response → user lain dapat "deleted" tanpa padam
// 3. Browser prefetch, crawler, atau link scanner boleh trigger DELETE tanpa niat
// 4. Retry automatic (RFC 9110) boleh trigger DELETE berkali-kali
```

```javascript
// SALAH — PUT yang increment counter
app.put("/users/:id/login-count", async (req, res) => {
  await db.query(
    "UPDATE users SET login_count = login_count + 1 WHERE id = $1",
    [req.params.id]
  );
  res.send("ok");
});

// Masalah:
// PUT sepatutnya idempotent (hantar 10x = hasil sama)
// Tapi ini: hantar 10x = login_count naik 10
// Kalau client retry (network blip) → login_count naik 2x untuk 1 login
```

```javascript
// SALAH — DELETE yang tak idempotent (return error bila dah padam)
app.delete("/orders/:id", async (req, res) => {
  const order = await db.one("SELECT * FROM orders WHERE id = $1", [req.params.id]);
  if (!order) return res.status(404).send("not found");
  await db.query("DELETE FROM orders WHERE id = $1", [req.params.id]);
  res.send("deleted");
});

// Masalah:
// DELETE sepatutnya idempotent — hantar 10x = hasil sama (order padam)
// Tapi ini: kali pertama 200, kali kedua 404
// Client yang retry selepas network blip → nampak 404 → fikir "order tak wujud" 
// → confused, mungkin retry lagi, mungkin log error palsu
```

### ✅ SELEPAS — Semantik Betul

```javascript
// BETUL — DELETE untuk padam resource
app.delete("/orders/:id", async (req, res) => {
  // Idempotent: hantar 10x = hasil sama (order padam)
  // Kali pertama: padam, return 204
  // Kali kedua: dah padam, return 204 juga (bukan 404)
  await db.query("DELETE FROM orders WHERE id = $1", [req.params.id]);
  res.status(204).send();
});

// Kenapa 204 bukan 404?
// - 404 membawa maksud "resource tak wujud" — client fikir ada masalah
// - 204 membawa maksud "operation berjaya, tiada content" — client fikir "ok, dah done"
// - Idempotent contract: hantar 10x = hasil sama = "order dah padam"
```

```javascript
// BETUL — POST untuk increment (bukan idempotent, memang patut POST)
app.post("/users/:id/login-events", async (req, res) => {
  // POST = cipta event baru (side effect = new row)
  // Kalau retry = cipta event kedua — itu memang nature POST
  // Untuk elak duplicate, client guna idempotency key (Soalan 2)
  await db.query(
    "INSERT INTO login_events (user_id, at) VALUES ($1, NOW())",
    [req.params.id]
  );
  res.status(201).send();
});

// Atau kalau nak idempotent increment — guna PUT dengan value absolute
app.put("/users/:id/login-count", async (req, res) => {
  // Client hantar nilai final, bukan increment
  // PUT /users/1/login-count {count: 42}
  // Hantar 10x = count tetap 42 ✅ idempotent
  await db.query(
    "UPDATE users SET login_count = $1 WHERE id = $2",
    [req.body.count, req.params.id]
  );
  res.send("ok");
});

// Tapi guna PUT untuk increment adalah anti-pattern
// Sebab client perlu tahu current count — race condition
// Untuk increment, guna POST dengan idempotency key (Soalan 2)
```

### ❌ SEBELUM — GET dengan Side Effect

```javascript
// SALAH — GET yang trigger email
app.get("/send-verification-email/:userId", async (req, res) => {
  await sendEmail(req.params.userId);
  res.send("sent");
});

// Masalah:
// 1. Email client (Outlook, Gmail) sering prefetch link → trigger GET → email dihantar
// 2. Link scanner (Slack, WhatsApp) prefetch URL → email dihantar tanpa niat
// 3. Browser back button → GET dijalankan lagi → email dihantar lagi
// 4. Caching proxy → response cached, email tak dihantar untuk request lain
```

### ✅ SELEPAS — POST untuk Side Effect

```javascript
// BETUL — POST untuk trigger email
app.post("/verification-emails", async (req, res) => {
  // POST = side effect jelas. Bukan safe, bukan idempotent.
  // Client tahu: "aku nak trigger email, ini action"
  // Browser tak prefetch POST
  // Link scanner tak trigger POST
  await sendEmail(req.body.userId);
  res.status(202).send({ status: "queued" });
});
```

## ⚠️ Kesan Jika Salah

| Kesilapan | Kesan |
|-----------|-------|
| GET yang padam | Crawler/prefetch padam data. Proxy cache GET → user lain nampak "deleted" |
| PUT yang increment | Retry → counter naik berganda. Race condition |
| DELETE yang return 404 | Client confuse, log error palsu, mungkin retry tak perlu |
| POST untuk idempotent op | Client tak boleh retry dengan selamat |

---

# Soalan 2: Idempotency Key untuk POST

## 🔴 Masalah

POST **memang tak idempotent by design** — ia cipta sesuatu atau trigger side effect. Tapi kadang kita **perlukan** POST yang **selamat untuk retry**:

- **Payment** — jangan cas customer dua kali
- **Order creation** — jangan cipta order berganda
- **Email send** — jangan hantar email sama dua kali
- **Transfer** — jangan pindah duit dua kali

## ❓ Kenapa Masalah Berlaku?

Sebab **client tak boleh bezakan** antara:
- "Request tak sampai server" → **safe to retry**
- "Request sampai, server proses, response hilang" → **retry = duplicate**

Dalam **payment flow**, ini **bencana** — customer dicaj dua kali, atau duit dipindah dua kali.

### 📋 Timeline — POST Payment Tanpa Idempotency Key

```
T=0  Client: POST /payments {amount: 100}
     (Tiada idempotency key)

T=1  Server: charge Stripe ✅
T=2  Server: INSERT INTO payments ...
T=3  Server: COMMIT
T=4  Response 201 {payment_id: "pay_123"} — NETWORK DROP ⚡
T=5  Client: timeout 5s → retry
T=6  Client: POST /payments {amount: 100}
T=7  Server: charge Stripe LAGI ❌ → customer dicaj RM200
```

## ✅ Solusi: Idempotency Key

**Client generate unique key per logical operation**, hantar dalam header. Server **simpan result** under key. Retry dengan key sama → return **stored result** tanpa jalankan operasi lagi.

### 📋 Timeline — Dengan Idempotency Key

```
T=0  Client: POST /payments {amount: 100}
     Idempotency-Key: "abc-123-def"

T=1  Server: check DB — key "abc-123-def" tak wujud
T=2  Server: INSERT INTO idempotency_keys (key, status='in_progress')
     (unique constraint pada key → concurrent duplicate fail di sini)
T=3  Server: charge Stripe ✅
T=4  Server: INSERT INTO payments ...
T=5  Server: UPDATE idempotency_keys SET status='completed', response='{...}'
     (dalam transaction SAMA dengan payment — atomic)
T=6  Response 201 {payment_id: "pay_123"} — NETWORK DROP ⚡
T=7  Client: timeout → retry dengan key SAMA "abc-123-def"
T=8  Server: check DB — key "abc-123-def" DAH ADA, status='completed'
T=9  Server: return stored response {payment_id: "pay_123"} tanpa charge lagi ✅
```

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — POST Tanpa Idempotency Key

```javascript
app.post("/payments", async (req, res) => {
  const { amount, customer_id } = req.body;
  
  // 1. Charge Stripe
  const charge = await stripe.charges.create({
    amount: amount,
    customer: customer_id
  });
  
  // 2. Simpan payment record
  const payment = await db.one(
    "INSERT INTO payments (customer_id, amount, stripe_id) VALUES ($1, $2, $3) RETURNING *",
    [customer_id, amount, charge.id]
  );
  
  res.status(201).json(payment);
});

// Masalah:
// - Client timeout → retry → charge kedua ❌
// - Customer dicaj dua kali
// - Dua payment record untuk satu order
```

### ✅ SELEPAS — Dengan Idempotency Key

```javascript
app.post("/payments", async (req, res) => {
  const { amount, customer_id } = req.body;
  const idempotencyKey = req.headers["idempotency-key"];
  
  // Validasi key mesti ada
  if (!idempotencyKey) {
    return res.status(400).json({
      type: "https://api.example.com/errors/missing-idempotency-key",
      title: "Missing Idempotency-Key",
      status: 400
    });
  }
  
  // 1. Check kalau key dah ada
  const existing = await db.oneOrNone(
    "SELECT * FROM idempotency_keys WHERE key = $1",
    [idempotencyKey]
  );
  
  if (existing) {
    // Key dah wujud — check status
    if (existing.status === "completed") {
      // Return stored response — TANPA jalankan operasi lagi
      return res.status(existing.response_status).json(existing.response_body);
    }
    
    // Status "in_progress" — ada request lain tengah proses
    // Ini concurrent duplicate — return 409
    if (existing.status === "in_progress") {
      return res.status(409).json({
        type: "https://api.example.com/errors/request-in-progress",
        title: "Request In Progress",
        status: 409,
        detail: "A request with this Idempotency-Key is already being processed"
      });
    }
  }
  
  // 2. Key baru — record sebagai in_progress
  // Unique constraint pada key → kalau dua request concurrent sampai sini,
  // satu akan fail dengan unique violation
  try {
    await db.none(
      "INSERT INTO idempotency_keys (key, status) VALUES ($1, 'in_progress')",
      [idempotencyKey]
    );
  } catch (err) {
    if (err.code === "23505") { // unique violation
      // Concurrent request dah insert — return 409
      return res.status(409).json({
        type: "https://api.example.com/errors/request-in-progress",
        title: "Request In Progress",
        status: 409
      });
    }
    throw err;
  }
  
  // 3. Jalankan operasi + simpan response dalam transaction SAMA
  try {
    const result = await db.tx(async (t) => {
      const charge = await stripe.charges.create({
        amount: amount,
        customer: customer_id,
        idempotencyKey: idempotencyKey  // Stripe pun support ini
      });
      
      const payment = await t.one(
        "INSERT INTO payments (customer_id, amount, stripe_id) VALUES ($1, $2, $3) RETURNING *",
        [customer_id, amount, charge.id]
      );
      
      // Update idempotency key dengan response
      await t.none(
        `UPDATE idempotency_keys 
         SET status = 'completed', response_status = 201, response_body = $1
         WHERE key = $2`,
        [JSON.stringify(payment), idempotencyKey]
      );
      
      return payment;
    });
    
    res.status(201).json(result);
  } catch (err) {
    // Operasi gagal — update key jadi failed (atau delete)
    // Client boleh retry dengan key sama
    await db.none(
      "UPDATE idempotency_keys SET status = 'failed' WHERE key = $1",
      [idempotencyKey]
    );
    throw err;
  }
});
```

### Skema DB

```sql
CREATE TABLE idempotency_keys (
  key TEXT PRIMARY KEY,           -- unique constraint
  status TEXT NOT NULL,           -- 'in_progress' | 'completed' | 'failed'
  response_status INT,
  response_body JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  expires_at TIMESTAMPTZ DEFAULT NOW() + INTERVAL '24 hours'
);

-- Cleanup job — delete expired keys
-- DELETE FROM idempotency_keys WHERE expires_at < NOW();
```

## ❓ Kenapa Solusi Ini Berkesan?

**Tiga mekanisme:**

1. **Unique constraint pada key** → concurrent duplicate **fail di DB level**
   - Dua request sampai serentak dengan key sama → satu INSERT berjaya, satu dapat `23505` (unique violation) → return 409
   - **Tak perlu application-level lock** — database yang jaga

2. **Simpan response dalam transaction sama dengan side effect**
   - Payment INSERT + idempotency key UPDATE = satu atomic unit
   - Kalau crash antara → rollback semua → key masih `in_progress` → client retry → **tak double charge**

3. **Status tracking** (`in_progress` / `completed` / `failed`)
   - `in_progress` → request lain tengah proses → 409 (client retry later)
   - `completed` → return stored response
   - `failed` → client boleh retry (operasi tak berjaya, tiada side effect)

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Store result tapi tak dalam transaction sama** | Crash antara charge dan store → retry → double charge |
| **Tak unique constraint pada key** | Dua concurrent request dua-dua pass check → double charge |
| **Tak reject key reuse dengan parameter berbeza** | Client guna key sama untuk payment lain → dapat response lama (salah!) |
| **Tak set expiry** | Table membesar forever |
| **Tak consider partial failure** | Charge berjaya tapi DB insert gagal → key tak update → retry → double charge |

### Tambahan: Reject Key Reuse dengan Parameter Berbeza

```javascript
// Simpan hash parameter asal
await db.none(
  "INSERT INTO idempotency_keys (key, status, request_hash) VALUES ($1, 'in_progress', $2)",
  [idempotencyKey, hash(req.body)]
);

// Bila key wujud, check hash
if (existing.request_hash !== hash(req.body)) {
  return res.status(422).json({
    type: "https://api.example.com/errors/idempotency-key-reuse",
    title: "Idempotency Key Reused With Different Parameters",
    status: 422,
    detail: "This Idempotency-Key was used with different request parameters"
  });
}
```

## 📝 Nota Standard

IETF draft untuk `Idempotency-Key` header **wujud tapi belum jadi RFC**. Header name adalah **convention**, bukan standard rasmi.

Stripe reference: key up to **255 characters**, compared against original parameters, eligible for removal selepas **≥24 jam**.

---

# Soalan 3: Optimistic Concurrency dengan ETag / If-Match

## 🔴 Masalah

**Dua user edit resource sama serentak.** User A save, kemudian User B save — **User B punya save overwrite User A punya changes**. User A tak tahu changes dia **hilang**.

**Contoh klasik:** Dua tab buka profile yang sama. Tab A ubah nama, Tab B ubah email. Tab A save dulu, Tab B save kemudian — **nama yang Tab A ubah hilang**, hanya email Tab B yang tersimpan.

## ❓ Kenapa Masalah Berlaku?

**Last-write-wins** — server tak tahu ada conflict. Setiap write **blindly overwrite** state semasa.

Tanpa version tracking, server **tak boleh detect** yang client A dan client B baca version lama yang sama, kemudian dua-dua tulis.

### 📋 Timeline — Lost Update

```
T=0  Tab A: GET /profiles/1 → {name: "Ali", email: "ali@a.com", version: 7}
T=0  Tab B: GET /profiles/1 → {name: "Ali", email: "ali@a.com", version: 7}
     (Dua-dua nampak version sama)

T=1  Tab A: ubah name → "Abu"
T=2  Tab B: ubah email → "abu@b.com"

T=3  Tab A: PUT /profiles/1 {name: "Abu", email: "ali@a.com"}
     → Server: UPDATE ... SET name = "Abu"
     → version jadi 8

T=4  Tab B: PUT /profiles/1 {name: "Ali", email: "abu@b.com"}
     → Server: UPDATE ... SET name = "Ali", email = "abu@b.com"
     → OVERWRITE Tab A punya name! ❌
     → version jadi 9

Hasil: name = "Ali" (Tab A punya changes HILANG), email = "abu@b.com"
```

## ✅ Solusi: Optimistic Concurrency dengan ETag

**ETag** = version identifier untuk resource. Client hantar balik dalam **`If-Match`** header. Server apply change **hanya kalau version masih match**. Kalau tak — **412 Precondition Failed**.

### 📋 Timeline — Dengan ETag

```
T=0  Tab A: GET /profiles/1
     → 200 OK
       ETag: "v7"
       {name: "Ali", email: "ali@a.com"}

T=0  Tab B: GET /profiles/1
     → 200 OK
       ETag: "v7"
       {name: "Ali", email: "ali@a.com"}

T=1  Tab A: PATCH /profiles/1
     If-Match: "v7"
     {name: "Abu"}
     → Server: version match? v7 == v7 ✅
     → UPDATE ... SET name = "Abu", version = 8
     → 200 OK
       ETag: "v8"

T=2  Tab B: PATCH /profiles/1
     If-Match: "v7"
     {email: "abu@b.com"}
     → Server: version match? v7 == v8? ❌
     → 412 Precondition Failed
       {title: "Precondition Failed", detail: "Resource changed since v7"}

T=3  Tab B: GET /profiles/1 (re-read)
     → 200 OK
       ETag: "v8"
       {name: "Abu", email: "ali@a.com"}

T=4  Tab B: user nampak name dah berubah. Kalau masih nak ubah email:
     PATCH /profiles/1
     If-Match: "v8"
     {email: "abu@b.com"}
     → Server: version match ✅
     → UPDATE ... SET email = "abu@b.com", version = 9
     → 200 OK
```

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — Last Write Wins (Lost Update)

```javascript
app.patch("/profiles/:id", async (req, res) => {
  const { name, email } = req.body;
  
  // Blindly overwrite — tiada version check
  const profile = await db.one(
    `UPDATE profiles 
     SET name = COALESCE($1, name), email = COALESCE($2, email)
     WHERE id = $3
     RETURNING *`,
    [name, email, req.params.id]
  );
  
  res.json(profile);
});

// Masalah:
// - Tab A save name="Abu", Tab B save email="abu@b.com"
// - Tab B punya UPDATE overwrite name="Abu" dengan name="Ali"
// - Tab A punya changes HILANG tanpa notis
```

### ✅ SELEPAS — Dengan ETag + If-Match

```javascript
// Helper: convert version to ETag
function toETag(version) {
  return `"v${version}"`;
}

// GET — return ETag dengan resource
app.get("/profiles/:id", async (req, res) => {
  const profile = await db.oneOrNone(
    "SELECT * FROM profiles WHERE id = $1",
    [req.params.id]
  );
  
  if (!profile) {
    return res.status(404).json({
      type: "https://api.example.com/errors/not-found",
      title: "Profile Not Found",
      status: 404
    });
  }
  
  res.set("ETag", toETag(profile.version));
  res.json({
    id: profile.id,
    name: profile.name,
    email: profile.email
  });
});

// PATCH — check If-Match header
app.patch("/profiles/:id", async (req, res) => {
  const ifMatch = req.headers["if-match"];
  
  if (!ifMatch) {
    return res.status(428).json({
      type: "https://api.example.com/errors/precondition-required",
      title: "Precondition Required",
      status: 428,
      detail: "If-Match header is required for updates"
    });
  }
  
  // Parse version dari ETag
  const expectedVersion = parseInt(ifMatch.replace(/^"v|"$/g, ""));
  
  const { name, email } = req.body;
  
  // Conditional UPDATE — hanya apply kalau version match
  const profile = await db.oneOrNone(
    `UPDATE profiles 
     SET name = COALESCE($1, name),
         email = COALESCE($2, email),
         version = version + 1
     WHERE id = $3 AND version = $4
     RETURNING *`,
    [name, email, req.params.id, expectedVersion]
  );
  
  if (!profile) {
    // Tak match — sama ada:
    // (a) profile tak wujud, atau
    // (b) version mismatch (orang lain dah ubah)
    
    // Check kalau profile wujud
    const exists = await db.oneOrNone(
      "SELECT id FROM profiles WHERE id = $1",
      [req.params.id]
    );
    
    if (!exists) {
      return res.status(404).json({
        type: "https://api.example.com/errors/not-found",
        title: "Profile Not Found",
        status: 404
      });
    }
    
    // Profile wujud tapi version mismatch → 412
    return res.status(412).json({
      type: "https://api.example.com/errors/precondition-failed",
      title: "Precondition Failed",
      status: 412,
      detail: "Resource has been modified since your version. Please re-read and retry."
    });
  }
  
  res.set("ETag", toETag(profile.version));
  res.json({
    id: profile.id,
    name: profile.name,
    email: profile.email
  });
});
```

### Alternatif: PATCH dengan JSON Merge Patch

```javascript
app.patch("/orders/42", async (req, res) => {
  const ifMatch = req.headers["if-match"];
  const expectedVersion = parseInt(ifMatch.replace(/^"v|"$/g, ""));
  
  const order = await db.oneOrNone(
    `UPDATE orders 
     SET shipping_address = $1, version = version + 1
     WHERE id = $2 AND version = $3
     RETURNING *`,
    [req.body.shipping_address, 42, expectedVersion]
  );
  
  if (!order) {
    return res.status(412).json({
      type: "https://api.example.com/errors/precondition-failed",
      title: "Precondition Failed",
      status: 412
    });
  }
  
  res.set("ETag", `"v${order.version}"`);
  res.json(order);
});
```

**Request client:**
```
PATCH /orders/42 HTTP/1.1
If-Match: "v7"
Content-Type: application/merge-patch+json

{"shipping_address": "Jalan Baru"}
```

## ❓ Kenapa Solusi Ini Berkesan?

**Tiga mekanisme:**

1. **`WHERE id = 42 AND version = 7`** — atomic conditional update
   - Database **buat check dan update dalam satu step**
   - Kalau version dah 8 → **0 rows updated** → detect conflict
   - **Tak perlu lock** — tiada blocking

2. **`RETURNING *`** — dapat version baru untuk response ETag
   - Client update ETag untuk request seterusnya
   - Chain of updates semua version-tracked

3. **412 Precondition Failed** — standard HTTP semantics
   - Client **tahu** conflict berlaku (bukan 500 error)
   - Client **tahu** perlu re-read (bukan retry blind)

## 🔍 Bezakan: PUT vs PATCH

**Penting untuk interview** — interviewer selalu tanya beza.

| | PUT | PATCH |
|--|-----|-------|
| **Maksud** | Replace **seluruh** representation | Apply **described change** |
| **Body** | Full resource | Partial / instruction |
| **Content-Type** | `application/json` | `application/merge-patch+json` atau `application/json-patch+json` |
| **Field tak ada dalam body** | **Direset / hilang** | **Kekal** |

### Contoh

Profile semasa: `{name: "Ali", email: "ali@a.com", bio: "Hello"}`

**PUT** `{name: "Abu", email: "abu@b.com"}`
→ Hasil: `{name: "Abu", email: "abu@b.com"}` — **`bio` HILANG** (replace seluruh)

**PATCH** `{name: "Abu"}`
→ Hasil: `{name: "Abu", email: "ali@a.com", bio: "Hello"}` — **field lain kekal**

**Bila guna apa:**
- **PUT** — client ada **full resource** dan nak replace semua
- **PATCH** — client nak ubah **sebahagian** sahaja

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Tak return ETag dalam GET** | Client tak ada version untuk hantar If-Match |
| **Tak increment version** | Version kekal sama → conflict tak detect |
| **Check version dalam code (bukan SQL WHERE)** | Race condition — dua request dua-dua pass check |
| **Return 200 instead of 412** | Client fikir update berjaya, padahal tak |
| **Tak check resource wujud bila UPDATE return 0 rows** | Confuse 404 vs 412 |
| **Guna ETag tapi tak hantar dalam response** | Client tak dapat version baru |
| **PUT untuk partial update** | Field lain hilang tanpa niat |

## 🔄 Banding dengan Pessimistic Locking

| | Optimistic (ETag) | Pessimistic (`FOR UPDATE`) |
|--|------------------|---------------------------|
| **Cara** | Version check dalam UPDATE | Lock row sebelum read |
| **Writer lain** | Teruskan, retry bila conflict | **Tunggu** lock |
| **Sesuai** | Conflict **jarang**, edit boleh retry | Conflict **kerap**, retry **mahal** |
| **Contoh** | Edit profile | Decrement stock hot product |
| **Trade-off** | Boleh retry berkali-kali | Blocking, deadlock risk |

---

# Ringkasan Cepat (Q1-3)

| Soalan | Masalah | Solusi | Kunci |
|--------|---------|--------|-------|
| **1. Safe vs Idempotent** | Network blip → retry → side effect berganda | Guna method dengan semantik betul | GET/DELETE/PUT idempotent; POST tak |
| **2. Idempotency Key** | POST payment → retry → double charge | Client hantar unique key; server store result | Unique constraint + transaction sama + status tracking |
| **3. ETag/If-Match** | Dua user edit → lost update | Version check dalam UPDATE | `WHERE version = ?` → 412 kalau mismatch |

**Benang merah ketiga-tiga:**
- **Semua tentang "apa jadi bila retry"** — distributed systems **sentiasa** ada retry
- **Semua guna database sebagai source of truth** — unique constraint, version column, transaction
- **Semua bagi client cara untuk recover** — 412 re-read, idempotency key return stored result, method semantics jelas

Nak aku sambung Q4-6 dengan format sama?