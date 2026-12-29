# Soalan 7-9: Masalah → Kenapa → Solusi → Sebelum vs Selepas

---

# Soalan 7: B-tree Index — Bila Help, Bila Tak

## 🔴 Masalah

**Query lambat bila table membesar.**

**Contoh:**
```sql
SELECT * FROM orders WHERE customer_id = 42;
```

- **Table 1,000 rows** → query **2ms** ✅
- **Table 1,000,000 rows** → query **5,000ms (5 saat)** ❌

Customer buka page "My Orders" → **loading 5 saat** → **customer give up**.

## ❓ Kenapa Masalah Berlaku?

**Sequential scan.** Tanpa index, database **baca setiap row** dalam table untuk cari `customer_id = 42`.

**Contoh kos:**
- Table 1 juta rows × 100 bytes = **100 MB data**
- Database baca **semua 100 MB** untuk cari 10 rows customer 42
- **Disk I/O**: 100 MB ÷ 500 MB/s = **200ms** minimum (belum kira CPU, filter, dll.)
- **With index**: jumpa 10 rows dalam **~3 page reads** = **~1ms**

**Analogi:** Cari perkataan dalam kamus.
- **Tanpa index** — baca setiap page dari mula sampai jumpa
- **Dengan index** — buka index, jumpa page number, buka page tu terus

**B-tree** adalah index structure yang postgres (dan kebanyakan DB) guna — **sorted keys**, database boleh **binary search** untuk jumpa value atau range.

### 📋 Timeline — Sequential Scan vs Index

```
Sequential scan (1,000,000 rows):
T=0    Query: SELECT * FROM orders WHERE customer_id = 42
T=1    DB: baca page 1 (8KB) → 80 rows → tiada match
T=2    DB: baca page 2 → 80 rows → tiada match
...
T=12500 DB: baca page 12,500 → jumpa 10 rows customer 42
       Total: baca 12,500 pages = 100 MB

Index scan (B-tree pada customer_id):
T=0    Query: SELECT * FROM orders WHERE customer_id = 42
T=1    DB: lookup B-tree → jumpa leaf node untuk customer 42
T=2    DB: leaf node bagi heap pointers → 10 locations
T=3    DB: baca 10 heap pages → dapat 10 rows
       Total: baca ~13 pages = ~100 KB
```

**Banding:** 12,500 pages vs 13 pages = **~1000x lebih laju**.

## ❓ Kenapa Masalah Berlaku — Bila Index TAK Help

**Index ada, tapi query tak guna.** Ini yang buat ramai confuse — "aku dah add index tapi masih slow!"

### 📋 Kes Bila Index Tak Help

#### 1. Skip Leading Column (Composite Index)

```sql
-- Index: CREATE INDEX idx_orders ON orders (customer_id, created_at);

-- ✅ Guna index — filter customer_id (leading column)
SELECT * FROM orders WHERE customer_id = 42;

-- ✅ Guna index — filter customer_id + created_at
SELECT * FROM orders WHERE customer_id = 42 AND created_at > '2024-01-01';

-- ❌ TAK guna index — skip customer_id
SELECT * FROM orders WHERE created_at > '2024-01-01';
-- Database kena sequential scan — index tak bermula dengan created_at
```

**Kenapa:** B-tree sorted by **`(customer_id, created_at)`** — primary sort adalah `customer_id`. Tak boleh jumpa `created_at` tanpa tahu `customer_id` dulu. Macam phone book sorted by **(last_name, first_name)** — boleh cari "Ali" sahaja? Tidak — perlu tahu last name dulu.

#### 2. Column Wrapped dalam Function

```sql
-- Index: CREATE INDEX idx_users_email ON users (email);

-- ❌ TAK guna index — lower() wrap column
SELECT * FROM users WHERE lower(email) = 'ali@a.com';
-- Database kena apply lower() pada SETIAP row → index tak berguna

-- ✅ Guna index — compare column terus (tapi case-sensitive)
SELECT * FROM users WHERE email = 'ali@a.com';

-- ✅ Guna functional index — kalau perlu case-insensitive
CREATE INDEX idx_users_email_lower ON users (lower(email));
SELECT * FROM users WHERE lower(email) = 'ali@a.com';  -- guna index!
```

**Kenapa:** Index simpan **nilai column asal** (`ali@A.com`). Query tanya **hasil function** (`lower(email) = 'ali@a.com'`). Database kena **apply function pada setiap row** untuk banding — index tak boleh help. **Functional index** simpan hasil function — then query boleh guna.

#### 3. Low Selectivity (Banyak Rows Match)

```sql
-- Index: CREATE INDEX idx_users_status ON users (status);

-- Table 1,000,000 users, 990,000 status = 'active'
SELECT * FROM users WHERE status = 'active';
-- Database pilih sequential scan — lagi murah dari index scan
-- Sebab: index scan akan jumpa 990,000 rows → kena random I/O ke heap
-- Sequential scan: baca semua pages sekali → lagi murah
```

**Kenapa:** Index bagus untuk **few rows** (selective). Kalau 99% rows match — **sequential scan lebih murah** — baca page sekali vs index + heap random I/O.

**Rule of thumb:** Index help kalau filter match **< 5-10% rows**. Kalau lebih — database mungkin pilih sequential scan (dan betul-betul betul).

#### 4. Type Mismatch (Implicit Cast)

```sql
-- Index: CREATE INDEX idx_orders_id ON orders (id);  -- id adalah VARCHAR

-- ❌ TAK guna index — compare VARCHAR dengan BIGINT
SELECT * FROM orders WHERE id = 12345;
-- Database apply ::varchar(12345) pada column? Atau ::bigint(id) pada parameter?
-- Either way, index pada id tak boleh guna

-- ✅ Guna index — parameter sama type
SELECT * FROM orders WHERE id = '12345';
```

**Kenapa:** `VARCHAR` vs `BIGINT` — database kena **cast** salah satu side. Kalau cast **column** → index tak guna. Kalau cast **parameter** → index boleh guna (jarang).

#### 5. Stale Statistics

```sql
-- Table baru besar — stats tak update
CREATE INDEX idx_orders_status ON orders (status);
-- Insert 10 juta rows baru — ANALYZE belum jalan
-- Query planner fikir table masih kecil → pilih index scan yang lambat

-- Fix: ANALYZE table
ANALYZE orders;
-- Now planner tahu table besar → pilih sequential scan (atau betul-betul guna index)
```

**Kenapa:** Query planner **guna statistics** untuk decide plan. Statistics stale → planner pilih plan salah.

## ✅ Solusi: Index dengan Betul + Verify dengan EXPLAIN

### Jadual Keputusan

| Situation | Index Help? | Solusi |
|-----------|-------------|--------|
| `WHERE col = ?` (selective) | ✅ | Index on `col` |
| `WHERE col1 = ? AND col2 = ?` | ✅ | Composite `(col1, col2)` — col1 leading |
| `WHERE col2 = ?` (skip col1) | ❌ | Index baru on `col2` atau reorder composite |
| `WHERE lower(col) = ?` | ❌ | Functional index `ON (lower(col))` |
| `WHERE col = ?` (99% match) | ❌ | Sequential scan lebih murah — tak perlu index |
| `WHERE varchar_col = 123` | ❌ | Fix type — compare sama type |
| Stale stats | ❌ | `ANALYZE table` |
| `ORDER BY col` | ✅ | Index on `col` |
| `JOIN ON a.col = b.col` | ✅ | Index on **both** sides |

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — Tiada Index, Query Lambat

```sql
-- Table: orders (1,000,000 rows)
-- Query: customer My Orders page
SELECT * FROM orders 
WHERE customer_id = 42 
ORDER BY created_at DESC 
LIMIT 20;

-- Tanpa index: sequential scan 1 juta rows → 5 saat
```

**EXPLAIN ANALYZE output:**
```
Seq Scan on orders  (cost=0.00..25000.00 rows=10 width=100) (actual time=4800.123..5000.456 rows=10 loops=1)
  Filter: (customer_id = 42)
  Rows Removed by Filter: 999990
Planning Time: 0.1 ms
Execution Time: 5000 ms  ← 5 SAAT!
```

**Masalah:**
- **Seq Scan** — baca semua 1 juta rows
- **Rows Removed by Filter: 999,990** — 99.999% dibaca tapi dibuang
- **Execution Time: 5,000ms** — customer tunggu 5 saat

### ✅ SELEPAS — Composite Index dengan Order Betul

```sql
-- Index untuk filter + sort
CREATE INDEX idx_orders_customer_created 
ON orders (customer_id, created_at DESC);

-- Query sama
SELECT * FROM orders 
WHERE customer_id = 42 
ORDER BY created_at DESC 
LIMIT 20;
```

**EXPLAIN ANALYZE output:**
```
Limit  (cost=0.42..2.64 rows=20 width=100) (actual time=0.023..0.045 rows=20 loops=1)
  ->  Index Scan using idx_orders_customer_created on orders  
      (cost=0.42..1132.65 rows=10 width=100) (actual time=0.021..0.040 rows=20 loops=1)
        Index Cond: (customer_id = 42)
Planning Time: 0.1 ms
Execution Time: 0.045 ms  ← 45 MICROSAAT!
```

**Hasil:**
- **Index Scan** — terus jumpa 10 rows customer 42
- **Execution Time: 0.045ms** — 100,000x lebih laju!
- **Order:** `created_at DESC` dalam index → **no separate sort** — index dah sorted
- **LIMIT 20** — stop selepas 20 rows

**Kenapa composite `(customer_id, created_at DESC)`:**
- `customer_id` leading → filter guna index
- `created_at DESC` second → **sort guna index** (tak perlu sort separate)
- **Satu index serve dua purpose**: filter + sort

### ❌ SEBELUM — Function Wrap Column

```sql
-- Index: CREATE INDEX idx_users_email ON users (email);

-- Query: case-insensitive email lookup
SELECT * FROM users WHERE lower(email) = 'ali@a.com';

-- Seq Scan — 500ms
```

### ✅ SELEPAS — Functional Index

```sql
-- Functional index — index hasil lower()
CREATE INDEX idx_users_email_lower ON users (lower(email));

-- Query sama
SELECT * FROM users WHERE lower(email) = 'ali@a.com';

-- Index Scan — 2ms
```

**Kenapa:** Functional index **simpan hasil `lower(email)`** dalam B-tree. Query yang tanya `lower(email) = 'ali@a.com'` boleh **guna index** — sebab index dah ada nilai `lower(email)` yang sorted.

### ❌ SEBELUM — Query Skip Leading Column

```sql
-- Index: CREATE INDEX idx_orders ON orders (customer_id, created_at);

-- Query: filter created_at sahaja
SELECT * FROM orders WHERE created_at > '2024-01-01';
-- ❌ Seq Scan — index tak help sebab skip customer_id
```

### ✅ SELEPAS — Index Baru untuk Query Baru

```sql
-- Index baru — leading column adalah created_at
CREATE INDEX idx_orders_created ON orders (created_at);

-- Query sama
SELECT * FROM orders WHERE created_at > '2024-01-01';
-- ✅ Index Scan
```

**Pelajaran:** **Index ikut query pattern**, bukan ikut table. Kalau query baru ada — mungkin perlu **index baru**.

## ❓ Kenapa Solusi Ini Berkesan?

**Tiga sebab:**

1. **B-tree = binary search** — database jumpa value dalam `O(log n)` page reads instead of `O(n)` rows
   - 1 juta rows → ~20 page reads (log₂ 1,000,000 ≈ 20)
   - vs 12,500 page reads (seq scan)

2. **Composite index serve multiple queries** — leading column + second column
   - `(customer_id, created_at)` serve:
     - `WHERE customer_id = ?` ✅
     - `WHERE customer_id = ? AND created_at > ?` ✅
     - `ORDER BY created_at` untuk satu customer ✅

3. **Functional index = query rewrite** — simpan hasil function
   - Query `lower(email) = ?` boleh guna index
   - **Tak perlu ubah query** — cuma tambah index

## ⚠️ Trade-off — Index Ada Kos

**Index bukan free:**

| Kos | Kesan |
|-----|-------|
| **Storage** | Setiap index = 10-20% size table. 5 indexes = +50% storage |
| **Write slow** | Setiap `INSERT`/`UPDATE`/`DELETE` kena update **semua index**. 10 indexes = 10x write overhead |
| **Maintenance** | `VACUUM`, `ANALYZE` jalan untuk index juga |
| **Query planner** | Terlalu banyak index → planner confuse → plan salah |

**Nasihat:**
- **Add index untuk query yang kerap** — bukan untuk semua query
- **Remove unused index** — `pg_stat_user_indexes` tunjuk berapa kali index guna
- **Monitor index hit rate** — kalau index tak pernah guna → drop

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Index untuk semua column** | Write slow, storage besar, planner confuse |
| **Composite index order salah** | `(created_at, customer_id)` untuk query filter customer_id → index tak help |
| **Index tanpa EXPLAIN** | Tak tahu sama ada index betul-betul guna |
| **Tak ANALYZE selepas bulk insert** | Stats stale → planner pilih seq scan |
| **Index pada low selectivity column** | Database pilih seq scan anyway — index membazir |
| **Function wrap column tanpa functional index** | Index ada tapi tak guna |
| **Type mismatch** | Implicit cast → index tak guna |

---

# Soalan 8: N+1 Query Problem

## 🔴 Masalah

**List endpoint lambat bila data besar, tapi laju bila data kecil.**

**Contoh:**
- **10 orders** → endpoint **50ms** ✅
- **100 orders** → endpoint **500ms** ❌
- **1000 orders** → endpoint **5,000ms (5 saat)** ❌

**Pattern:** Masa **linear** dengan **bilangan orders** — bukan log atau constant. Ini red flag.

## ❓ Kenapa Masalah Berlaku?

**1 query untuk parents + N query untuk children.**

**Contoh:**
```javascript
// Fetch 50 orders — 1 query
const orders = await db.many("SELECT * FROM orders LIMIT 50");

// Untuk setiap order — 1 query untuk customer
for (const order of orders) {
  order.customer = await db.one(
    "SELECT * FROM customers WHERE id = $1",
    [order.customer_id]
  );
}

// Total: 1 + 50 = 51 queries
```

**Setiap query laju** (~1ms), **jadi lulus code review**. Tapi **N queries = N × 1ms = 50ms** untuk 50 orders, **500ms** untuk 500 orders, **5,000ms** untuk 5,000 orders.

**Nama "N+1":**
- **1** query untuk parents
- **N** query untuk children (1 per parent)
- Total = **N+1**

### 📋 Timeline — N+1 untuk 50 Orders

```
T=0     Query 1: SELECT * FROM orders LIMIT 50  → 50 rows (2ms)
T=2     Query 2: SELECT * FROM customers WHERE id = 1  → 1 row (1ms)
T=3     Query 3: SELECT * FROM customers WHERE id = 2  → 1 row (1ms)
T=4     Query 4: SELECT * FROM customers WHERE id = 3  → 1 row (1ms)
...
T=52    Query 51: SELECT * FROM customers WHERE id = 50  → 1 row (1ms)
        Total: 51 queries, ~52ms

Untuk 500 orders: 501 queries, ~500ms
Untuk 5000 orders: 5001 queries, ~5000ms
```

**Masalah tambahan:** Setiap query = **round-trip ke database**:
- Network latency: ~0.5ms per query
- Query planning: ~0.5ms per query
- Execution: ~1ms per query
- **Total ~2ms per query** × 50 = **100ms** (before data even return)

**Dengan 1000 orders:** 2000ms just untuk overhead — belum kira actual data.

## ✅ Solusi: Load Related Data in Bulk

**Tiga cara:**

1. **JOIN** — satu query dengan JOIN
2. **IN clause** — satu query untuk semua children
3. **ORM eager loading** — `include`, `select_related`, `joinedload`

### 🔄 Sebelum vs Selepas — Kod

#### ❌ SEBELUM — N+1 dengan Loop

```javascript
app.get("/orders", async (req, res) => {
  // 1 query — load 50 orders
  const orders = await db.many(
    "SELECT * FROM orders ORDER BY created_at DESC LIMIT 50"
  );
  
  // N queries — load customer untuk setiap order
  for (const order of orders) {
    order.customer = await db.one(
      "SELECT id, name, email FROM customers WHERE id = $1",
      [order.customer_id]
    );
  }
  
  res.json(orders);
});

// 50 orders → 51 queries → ~100ms
// 500 orders → 501 queries → ~1000ms
// 5000 orders → 5001 queries → ~10,000ms
```

**Masalah:**
- **N queries** untuk N orders
- Setiap query = **round-trip** (network + planning + execution)
- **Scaling linear** — 10x orders = 10x time

#### ✅ SELEPAS — JOIN (Satu Query)

```javascript
app.get("/orders", async (req, res) => {
  // 1 query — JOIN orders + customers
  const orders = await db.many(`
    SELECT 
      o.id, o.amount, o.created_at,
      c.id AS customer_id, c.name AS customer_name, c.email AS customer_email
    FROM orders o
    JOIN customers c ON c.id = o.customer_id
    ORDER BY o.created_at DESC
    LIMIT 50
  `);
  
  // Transform flat result to nested
  const result = orders.map(row => ({
    id: row.id,
    amount: row.amount,
    created_at: row.created_at,
    customer: {
      id: row.customer_id,
      name: row.customer_name,
      email: row.customer_email
    }
  }));
  
  res.json(result);
});

// 50 orders → 1 query → ~5ms
// 500 orders → 1 query → ~50ms
// 5000 orders → 1 query → ~500ms
```

**Faedah:**
- **1 query** instead of 51
- **No round-trip overhead** untuk N customers
- **Database JOIN** lebih laju dari N separate queries

#### ✅ SELEPAS — IN Clause (Dua Query, Batch)

```javascript
app.get("/orders", async (req, res) => {
  // Query 1 — load orders
  const orders = await db.many(
    "SELECT * FROM orders ORDER BY created_at DESC LIMIT 50"
  );
  
  // Query 2 — load ALL customers dalam satu query
  const customerIds = [...new Set(orders.map(o => o.customer_id))];
  const customers = await db.many(
    "SELECT id, name, email FROM customers WHERE id = ANY($1)",
    [customerIds]
  );
  
  // Map customer by id untuk lookup O(1)
  const customerById = new Map(customers.map(c => [c.id, c]));
  
  // Attach customer ke order
  for (const order of orders) {
    order.customer = customerById.get(order.customer_id);
  }
  
  res.json(orders);
});

// 50 orders → 2 queries → ~10ms
// 500 orders → 2 queries → ~100ms
// 5000 orders → 2 queries → ~1000ms
```

**Bila guna IN vs JOIN:**
- **JOIN** — bila perlu **filter/sort based on related data** (contoh: `WHERE customer.status = 'active'`)
- **IN** — bila cuma perlu **load related data** (contoh: customer details untuk display)
- **JOIN** lebih cepat (1 query), tapi **IN** lebih flexible (boleh load customer yang sama untuk multiple orders — dedup automatic)

#### ✅ SELEPAS — ORM dengan Eager Loading

```javascript
// Sequelize
const orders = await Order.findAll({
  include: [{ model: Customer }],  // eager load
  limit: 50,
  order: [["created_at", "DESC"]]
});

// Prisma
const orders = await prisma.order.findMany({
  include: { customer: true },  // eager load
  take: 50,
  orderBy: { created_at: "desc" }
});

// SQLAlchemy (Python)
orders = session.scalars(
  select(Order)
    .options(selectinload(Order.customer))  // eager load
    .order_by(Order.created_at.desc())
    .limit(50)
).all()

// JPA/Hibernate (Java)
orders = entityManager.createQuery(
  "SELECT o FROM Order o JOIN FETCH o.customer ORDER BY o.created_at DESC",
  Order.class
).setMaxResults(50).getResultList();
```

## ❓ Kenapa Solusi Ini Berkesan?

**Dua sebab:**

1. **Bulk load = 1 round-trip** instead of N
   - **Network overhead**: 1 × 0.5ms = 0.5ms vs 50 × 0.5ms = 25ms
   - **Query planning**: 1 × 0.5ms = 0.5ms vs 50 × 0.5ms = 25ms
   - **Database execution**: 1 query dengan JOIN vs 50 queries

2. **Set-based operation** — database optimized untuk batch
   - **JOIN**: database ikut index, dapat semua rows dalam satu pass
   - **IN**: database lookup semua IDs dalam satu index scan
   - **vs loop**: 50 separate lookups

## 🔍 Macam Mana Catch N+1?

**Tiga cara:**

### 1. Assert Query Count dalam Test

```javascript
// Jest dengan sequelize
test("GET /orders should not N+1", async () => {
  const queryCount = { count: 0 };
  
  // Hook into sequelize
  sequelize.afterConnect(() => {});
  sequelize.beforeQuery(() => queryCount.count++);
  
  await request(app).get("/orders");
  
  // Expect 2 queries (1 orders + 1 customers), not 51
  expect(queryCount.count).toBeLessThanOrEqual(2);
});
```

```python
# pytest dengan SQLAlchemy
def test_list_orders_no_n_plus_1(client, db_session):
    query_count = 0
    
    # Attach listener
    from sqlalchemy import event
    @event.listens_for(db_session.get_bind(), "before_cursor_execute")
    def count_queries(conn, cursor, statement, parameters, context, executemany):
        nonlocal query_count
        query_count += 1
    
    response = client.get("/orders")
    
    assert query_count <= 2  # 1 orders + 1 customers
```

**Faedah:** Test **fail** bila N+1 berlaku → **catch dalam CI** sebelum production.

### 2. Watch Traces (APM)

**OpenTelemetry / Datadog / New Relic** tunjuk span untuk setiap query:

```
Trace: GET /orders
  └─ Span: db.query "SELECT * FROM orders LIMIT 50" (2ms)
  └─ Span: db.query "SELECT * FROM customers WHERE id = 1" (1ms)
  └─ Span: db.query "SELECT * FROM customers WHERE id = 2" (1ms)
  └─ Span: db.query "SELECT * FROM customers WHERE id = 3" (1ms)
  ... 47 more spans ...
```

**Pattern:** **Ladder of identical database spans** — 50 spans sama pattern → N+1.

**Nasihat:** Set alert untuk **query count per request** > threshold (contoh: > 10).

### 3. Log Query Count per Request

```javascript
// Middleware — log query count
app.use(async (req, res, next) => {
  const start = Date.now();
  const queries = [];
  
  // Hook Sequelize
  const originalQuery = sequelize.query.bind(sequelize);
  sequelize.query = async function(...args) {
    queries.push(args[0].slice(0, 100));
    return originalQuery(...args);
  };
  
  res.on("finish", () => {
    const duration = Date.now() - start;
    if (queries.length > 10) {
      logger.warn(`High query count: ${queries.length} queries for ${req.method} ${req.path} (${duration}ms)`);
    }
  });
  
  next();
});
```

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Loop dalam loop dengan query** | Classic N+1 — paling common |
| **Lazy loading dalam serialization** | Serialize object → trigger lazy load → N queries |
| **ORM relationship tanpa eager loading** | `order.customer` lazy → query bila access |
| **Tak check query count dalam test** | N+1 lulus review — hanya hurt bila data besar |
| **JOIN untuk multiple relationships** | JOIN banyak table → row explosion (cartesian product) |
| **IN dengan terlalu banyak IDs** | `WHERE id IN (10000 ids)` → query besar, maybe hit parameter limit |
| **N+1 "hidden" — recursive** | `order.customer.orders.items` → multiple levels N+1 |

**Nasihat:** **Assert query count** untuk setiap list endpoint — ini **cheapest defense** terhadap N+1.

---

# Soalan 9: Transaction Isolation Levels

## 🔴 Masalah

**Dua transaction concurrent** boleh cause **anomaly** — data corrupt, logic salah.

**Contoh klasik:**
- **Lost update** — dua transfer baca balance sama, dua-dua deduct → balance jadi -100 (patut 0)
- **Write skew** — dua doktor on-call, dua-dua off-call serentak → **tiada doktor on-call** (violates rule)
- **Phantom read** — query "count active orders" → 5, kemudian 6 (order baru insert antara dua query)

**Masalah:** App **tak nampak** anomaly berlaku — data nampak sah tapi **sebenarnya salah**.

## ❓ Kenapa Masalah Berlaku?

**Concurrent transactions** — database bagi **illusion** semua transaction jalan serentak. Tapi **under the hood**, ada interleaving.

**Tanpa isolation:** Transaction A boleh nampak **uncommitted** data B, atau A nampak **different** data antara dua query.

**Isolation levels** = **contract** tentang **apa yang transaction nampak**.

### 📋 Timeline — Lost Update (READ COMMITTED)

```
T=0   Transaction A: BEGIN
T=1   Transaction B: BEGIN
T=2   A: SELECT balance FROM accounts WHERE id = 1  → 100
T=3   B: SELECT balance FROM accounts WHERE id = 1  → 100
T=4   A: UPDATE accounts SET balance = 100 - 30 WHERE id = 1
T=5   A: COMMIT  → balance = 70
T=6   B: UPDATE accounts SET balance = 100 - 50 WHERE id = 1  ← B punya 100 (stale!)
T=7   B: COMMIT  → balance = 50  ← OVERWRITE A punya 70!

Hasil:
- A deduct 30 → patut balance 70
- B deduct 50 → patut balance 20
- Actual: balance 50 (B overwrite A — A punya 30 hilang!)
- Lost update!
```

**Masalah:** B guna **nilai 100** yang dia baca pada T=3 — padahal A dah ubah jadi 70 pada T=5. B punya `100 - 50 = 50` **overwrite** A punya `70`.

## ✅ Solusi: Isolation Levels

**SQL standard define 4 levels** — setiap level **rule out more anomalies**:

| Level | Dirty read | Non-repeatable read | Phantom read | Serialization anomaly |
|-------|-----------|---------------------|--------------|----------------------|
| **Read Uncommitted** | ✅ allow | ✅ allow | ✅ allow | ✅ allow |
| **Read Committed** | ❌ | ✅ allow | ✅ allow | ✅ allow |
| **Repeatable Read** | ❌ | ❌ | ❌ (PG: ❌) | ✅ allow |
| **Serializable** | ❌ | ❌ | ❌ | ❌ |

**Postgres quirks:**
- **READ UNCOMMITTED** — berkelakuan macam **READ COMMITTED** (PG tak allow dirty reads)
- **REPEATABLE READ** — **juga block phantoms** (standard allow, tapi PG cegah)
- **Serializable** — **abort** sebahagian transaction dengan **40001** → **app mesti retry**

### Defaults Differ

| Database | Default |
|----------|---------|
| **PostgreSQL** | **READ COMMITTED** |
| **MySQL InnoDB** | **REPEATABLE READ** |
| **Oracle** | **READ COMMITTED** |
| **SQL Server** | **READ COMMITTED** |

**Bahaya:** Code pindah antara PostgreSQL dan MySQL — **behavior berubah tanpa raise any error**. Contoh: code yang assume **no non-repeatable reads** (betul dalam MySQL) akan **salah** dalam PostgreSQL (READ COMMITTED allow non-repeatable reads).

## 🔄 Sebelum vs Selepas — Kod

### ❌ SEBELUM — READ COMMITTED (Default) untuk Transfer

```javascript
// Default isolation: READ COMMITTED
// Anomaly: lost update, non-repeatable read
app.post("/transfer", async (req, res) => {
  const { from, to, amount } = req.body;
  
  // BEGIN (READ COMMITTED)
  // SELECT balance FROM accounts WHERE id = from  → 100
  // SELECT balance FROM accounts WHERE id = to    → 200
  
  // Check balance
  if (balance_from < amount) return res.status(422).send("insufficient");
  
  // UPDATE accounts SET balance = balance - amount WHERE id = from
  // UPDATE accounts SET balance = balance + amount WHERE id = to
  // COMMIT
  
  // Masalah:
  // - Dua transfer serentak → dua-dua baca balance 100
  // - Dua-dua deduct → balance jadi 100-30-50 = 20? Atau 50? Bergantung!
  // - Lost update — satu transfer hilang
});
```

**Masalah spesifik:**
- `SELECT balance` → 100 (dibaca oleh A dan B)
- A `UPDATE ... balance = 100 - 30` → 70
- B `UPDATE ... balance = 100 - 50` → 50 (overwrite!)
- **Result: 50 — patut 20** (100 - 30 - 50 = 20)

### ✅ SELEPAS — SERIALIZABLE + Retry

```javascript
// Isolation: SERIALIZABLE
// Postgres: transaction jalan macam satu-satu
// Conflict → 40001 serialization_failure → retry
app.post("/transfer", async (req, res) => {
  const { from, to, amount } = req.body;
  
  for (let attempt = 0; attempt < 3; attempt++) {
    try {
      await db.tx(async (t) => {
        await t.none("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE");
        
        // Lock kedua-dua accounts (sorted by id untuk elak deadlock)
        const ids = [from, to].sort();
        const accounts = await t.many(
          "SELECT id, balance FROM accounts WHERE id = ANY($1) ORDER BY id FOR UPDATE",
          [ids]
        );
        
        const fromAccount = accounts.find(a => a.id === from);
        const toAccount = accounts.find(a => a.id === to);
        
        if (fromAccount.balance < amount) {
          throw new AppError("insufficient", 422);
        }
        
        // Update — dalam SERIALIZABLE, ini atomic
        await t.none(
          "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
          [amount, from]
        );
        await t.none(
          "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
          [amount, to]
        );
      });
      
      res.status(200).json({ status: "ok" });
      return;
      
    } catch (err) {
      if (err.code === "40001") {  // serialization failure
        // Retry dengan exponential backoff
        const delay = Math.random() * Math.pow(2, attempt) * 100;
        await sleep(delay);
        continue;
      }
      throw err;
    }
  }
  
  // 3 attempts fail
  res.status(409).json({
    type: "https://api.example.com/errors/transfer-conflict",
    title: "Transfer Conflict",
    status: 409,
    detail: "Could not complete transfer after 3 attempts. Please retry."
  });
});
```

**Faedah:**
- **SERIALIZABLE** — Postgres detect conflict → abort satu transaction dengan **40001**
- **Retry** — code handle 40001 → retry → berjaya
- **No lost update** — either transfer A or B berjaya, bukan dua-dua

### ✅ ALTERNATIF — Atomic UPDATE (Tak Perlu Serializable)

```javascript
// Paling simple — no transaction isolation perlu
app.post("/transfer", async (req, res) => {
  const { from, to, amount } = req.body;
  
  await db.tx(async (t) => {
    // Atomic decrement — check + decrement dalam satu statement
    const result = await t.result(
      `UPDATE accounts 
       SET balance = balance - $1 
       WHERE id = $2 AND balance >= $1`,
      [amount, from]
    );
    
    if (result.rowCount === 0) {
      throw new AppError("insufficient", 422);
    }
    
    // Credit
    await t.none(
      "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
      [amount, to]
    );
  });
  
  res.status(200).json({ status: "ok" });
});
```

**Kenapa berkesan:**
- `WHERE id = from AND balance >= amount` — **atomic check + update**
- Kalau balance < amount → **0 rows updated** → throw error
- Kalau balance >= amount → **update berlaku**, balance dikurangkan
- **Tiada read-then-write** — tiada race window
- **No serialization failure** — tiada retry perlu

**Kelebihan:** Simple, laju, **tiada retry**.
**Kekurangan:** Hanya works untuk **simple operations** (decrement, increment, conditional update).

## ❓ Kenapa Solusi Ini Berkesan?

**SERIALIZABLE:**

1. **Postgres detect conflict** — via SSI (Serializable Snapshot Isolation)
2. **Abort satu transaction** dengan **40001** — bagi yang lain teruskan
3. **Retry** — transaction yang abort **boleh retry** — biasanya berjaya
4. **No anomaly** — serializable guarantee semua transaction nampak **consistent** state

**Atomic UPDATE:**

1. **Read + write dalam satu statement** — database handle atomicity
2. **No separate check** — `balance >= amount` adalah **sebahagian** dari UPDATE
3. **No race window** — dua concurrent UPDATE → database serializes (row-level lock)
4. **No retry** — row-level lock brief, no abort

### Banding Tiga Isolation Levels

| Level | Lost update | Write skew | Phantom read | Retry perlu? |
|-------|-------------|-----------|-------------|--------------|
| **READ COMMITTED** | ✅ allow (SALAH) | ✅ allow | ✅ allow | Tidak |
| **REPEATABLE READ** | ❌ (PG) | ✅ allow | ❌ (PG) | Kadang (40001) |
| **SERIALIZABLE** | ❌ | ❌ | ❌ | Ya (40001) |

**Pilihan:**
- **READ COMMITTED** — fine untuk **simple read** (profile view, product list)
- **REPEATABLE READ** — fine untuk **report** yang perlu consistent snapshot
- **SERIALIZABLE** — untuk **financial** atau **multi-row invariant** (write skew scenario)
- **Atomic UPDATE** — untuk **simple counter** — no isolation level perlu

## ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Assume READ COMMITTED consistent** | Non-repeatable reads allow — query sama boleh bagi hasil berbeza |
| **Guna SERIALIZABLE tanpa retry** | 40001 → app crash / 500 error |
| **Guna REPEATABLE READ untuk write skew** | REPEATABLE READ allow write skew — perlu SERIALIZABLE |
| **Pindah code MySQL → PG tanpa check isolation** | MySQL default REPEATABLE READ, PG READ COMMITTED — behavior berubah |
| **Serializable untuk semua** | Retry banyak, throughput rendah — guna hanya bila perlu |
| **Tak check code 40001** | Transaction abort — client nampak 500 error |
| **Atomic UPDATE tapi still read-then-write** | `SELECT balance` dulu → `UPDATE ... balance - amount` — masih race |

**Nasihat:** **Understand yang isolation level bagi** — jangan assume default works untuk semua case. Untuk financial → **SERIALIZABLE** atau **atomic UPDATE**.

---

# Ringkasan Cepat (Q7-9)

| Soalan | Masalah | Solusi | Kunci |
|--------|---------|--------|-------|
| **7. B-tree Index** | Query lambat bila table besar — seq scan baca semua rows | Index dengan betul + verify dengan EXPLAIN | Composite order betul, functional index untuk function wrap, ANALYZE selepas bulk insert, jangan index low selectivity |
| **8. N+1** | List endpoint lambat bila data besar — 1 query parents + N queries children | Bulk load: JOIN, IN clause, eager loading | Assert query count dalam test — cheapest defense. Watch traces untuk ladder of spans |
| **9. Isolation levels** | Concurrent transactions cause anomaly — lost update, write skew, phantom | Pilih level betul + retry on 40001 + atomic UPDATE | PG default READ COMMITTED, MySQL REPEATABLE READ. SERIALIZABLE untuk financial, atomic UPDATE untuk simple counter |

**Benang merah Q7-9:**
- **Q7** — **Index adalah tool**, bukan magic. Guna dengan betul, verify dengan EXPLAIN, jangan add blindly
- **Q8** — **N+1 adalah pattern** — 1 + N queries. **Assert query count** dalam test adalah **cheapest defense**
- **Q9** — **Isolation levels adalah contract** — pilih berdasarkan **anomaly yang awak perlu cegah**. Untuk financial → SERIALIZABLE atau atomic UPDATE

**Kaitan dengan Q1-6:**
- **Q7** (index) — **database performance** — foundation untuk semua query
- **Q8** (N+1) — **cara query** — berkaitan dengan **Q7** (JOIN guna index)
- **Q9** (isolation) — **concurrency** — berkaitan dengan **Q3** (ETag optimistic concurrency — satu level isolation)

Nak aku sambung Q10-12 (optimistic vs pessimistic locking, read replica, SQL vs NoSQL)?