# 09 Testing

0. Kenapa Blok Ni Penting
Kau dah ada 22+ tests. Blok ni terangkan kenapa test kau nampak macam tu, supaya kau boleh tulis dan nilai test sendiri—bukan sekadar ikut orang lain.

1. Testing Pyramid (Piramid Testing)
Ada 3 lapisan test, dari bawah (banyak & laju) ke atas (sikit & lambat):

a) Unit Tests (Lapisan Bawah)
Apa dia: Uji satu benda kecil secara isolated—contoh: satu function, satu validator.

Ciri: Laju dan banyak.

Analogi: Macam uji setiap brick Lego satu-satu—cukup ke tak, kuat ke tak.

b) Integration Tests (Lapisan Tengah)
Apa dia: Uji beberapa komponen bersama—contoh: HTTP request masuk melalui route → service → repository → database sebenar.

Ciri: Lebih lambat, tapi tangkap wiring mistakes (kesilapan sambungan antara komponen).

Nota: Supertest tests kau adalah jenis ni.

c) End-to-End (E2E) Tests (Lapisan Atas)
Apa dia: Real browser klik through the app (guna Playwright).

Ciri: Paling lambat, paling sedikit, dan hanya untuk key journeys (aliran utama yang kritikal).

Analogi: Macam uji kereta penuh dengan pemandu sebenar—bukan uji enjin je.

2. Arrange, Act, Assert (AAA)
Setiap test ikut bentuk yang sama:

Arrange: Set up data (cipta user, login).

Act: Buat benda yang nak diuji (upload fail).

Assert: Check result (status 201, body takde storageKey).

Rule penting: Kalau satu test susah nak baca dalam bentuk AAA ni, kemungkinan besar test tu uji terlalu banyak benda (patut pecahkan).

3. Good Habits (Tabiat Baik)
a) Isolation
Setiap test mesti mula dari state yang diketahui.

truncateAll() dalam beforeEach kau buat benda ni.

Kenapa? Tests yang bergantung pada leftover test lain akan fail randomly (flaky).

b) Test Sad Paths Sama Banyak Macam Happy Path
Sad paths: tiada session, input salah, data orang lain, input terlalu besar.

Kebanyakan security bugs tinggal kat sini. Jangan uji happy path je.

c) Satu Sebab Gagal Per Test
Bagi nama yang says what broke—contoh: "returns 404 when the file belongs to another user".

Jangan satu test check 5 benda; nanti bila gagal kau tak tahu yang mana satu rosak.

d) Assert on Behavior, Not Internals
Check status dan body.

Jangan check private function mana yang dipanggil. Test behavior, bukan implementation details.

e) Jangan Biar Test Lulus Secara Tidak Sengaja
Test yang tak pernah gagal mungkin sebenarnya tak uji apa-apa.

Cuba pecahkan kod dengan sengaja dan tengok sama ada test tu jadi merah (red). Kalau masih hijau, test tu tak bermakna.

4. The Most Important Test in Your Project (Test Paling Penting)
Ini test keselamatan utama kau—IDOR check:

Sign up dan log in user A, upload fail.

Sign up dan log in user B.

User B request fail user A.

Expect 404, dan pastikan response takde langsung data A.

Tip Supertest: Guna request.agent(app)
request.agent(app) untuk setiap user.

Agent simpan cookies antara requests—macam browser.

Jadi kau tak payah copy cookies manual.

Buat Benda Sama Untuk:
Delete: B tak boleh delete fail A, dan fail tu masih wujud selepas cubaan tu.

List: List B tak pernah mengandungi fail A.

5. Mocking, Briefly
Mock = ganti dependency sebenar dengan fake satu—untuk uji kod in isolation atau elak servis yang lambat atau berbayar.

Guna mock untuk: payment provider, email service (servis luaran).

Untuk database kau sendiri: Prefer real test database—sebab mocking database akan sembunyikan real query bugs. Kau nak tahu query kau betul-betul jalan atau tak.

6. Coverage
Test coverage tunjuk baris mana yang ran masa test.

Ia useful hint, bukan goal.

100% coverage dengan weak assertions lebih teruk daripada 70% dengan meaningful assertions.

Analogi: Baca semua buku dalam perpustakaan tapi tak faham apa-apa—cover 100% tapi tak guna.

Blok 1: Mengukur prestasi

Kenapa purata menipu. Bayangkan 90 permintaan siap dalam 20 ms dan 10 permintaan dalam 2000 ms. Purata ialah 218 ms, tapi 1 daripada 10 pengguna menunggu 2 saat. Sebab itu kita lapor percentile:

p50 (median): pengalaman biasa.
p95 / p99: pengalaman paling teruk dalam kumpulan biasa (tail latency).
Lapor sentiasa p50, p95, p99 + throughput (req/s) + kadar ralat. Latency tanpa kadar ralat boleh menipu, kerana server yang menolak semua permintaan dengan cepat nampak sangat laju.

Jenis ujian beban: smoke (pastikan skrip jalan), load (beban biasa), stress (naik sampai pecah), spike (lonjakan mendadak), soak (lama, cari kebocoran memori).

Peraturan benchmark yang jujur (ini yang membezakan "saya rasa lebih laju" dengan bukti):

Ubah satu perkara pada satu masa.
Jalankan 3 kali, ambil median. Satu larian boleh terkena gangguan Windows.
Larian pemanas (warm-up) dahulu: cache pangkalan data dan JIT belum panas pada permintaan pertama.
Data seed yang sama sebelum dan selepas, dan bilangan baris dicatat.
Catat persekitaran: CPU, RAM, versi Python dan Postgres, --reload mati.
Tutup aplikasi berat, dan cas laptop. Penjana beban (k6) dan server berkongsi CPU yang sama, jadi nombor mutlak bukan prestasi produksi. Yang bernilai ialah perbandingan sebelum dan selepas. Sebut ini dalam README.

Model beban: VU tertutup (k6 default) menunggu respons sebelum hantar yang seterusnya, jadi server yang perlahan menerima permintaan lebih sedikit dan masalah tersorok. Untuk melihat beratur dengan jujur, k6 ada constant-arrival-rate. Cukup kenal konsep ini buat masa ini.

Skrip k6 minimum (belum dipasang lagi, kita pasang petang nanti):

js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '30s', target: 10 },
    { duration: '1m', target: 10 },
    { duration: '10s', target: 0 },
  ],
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<500'],
  },
};

export default function () {
  const res = http.get('http://127.0.0.1:8000/scholarships?limit=50');
  check(res, { 'status 200': (r) => r.status === 200 });
  sleep(1);
}

thresholds menjadikan ujian lulus atau gagal secara automatik, dan ini berguna untuk CI nanti.

# Block 1: Load Testing, Profiling, dan Membaca Bukti

---

## 1. Closed vs Open Load Models

### Closed Model (Default k6)

k6 default guna `vus + stages` — **closed model**. Setiap virtual user (VU) **tunggu response** sebelum hantar request seterusnya.

**Contoh mudah:** Awak ada 10 VU. Setiap VU hantar 1 request, tunggu response, baru hantar lagi.

- Kalau server **laju** (50ms) → 10 VU boleh hantar ~200 req/s
- Kalau server **lambat** (500ms) → 10 VU cuma boleh hantar ~20 req/s

**Masalah:** Bila server lambat, **request yang sampai pun berkurang**. Jadi server nampak "okay" — padahal sebenarnya **lebih teruk**. Effect ni dipanggil **coordinated omission** — awak **terlepas** mengukur betapa teruknya server sebenarnya.

**Analogi:** Bayangkan awak ukur kesesakan jalan raya dengan **kira berapa kereta sampai** dalam 1 jam. Kalau jalan jam total (0 kereta sampai), awak fikir "jalan okay" — padahal jalan **tersangkut teruk**. Closed model ada masalah sama — bila server tersangkut, VU tunggu, request berkurang, nampak macam tak ada masalah.

### Open Model (Constant-Arrival-Rate)

Open model (`constant-arrival-rate` executor) hantar request pada **kadar tetap** — **tak kira** berapa lama response ambil masa.

**Contoh mudah:** Awak set 100 req/s. Setiap 10ms, satu request dihantar — **tak kira** server lambat atau laju. Kalau server tak mampu handle, **queue build up** — sama macam traffic sebenar.

**Kenapa lebih realistik:** Traffic sebenar **tak tunggu** server awak. User tetap buka app, refresh, klik — walaupun server lambat. Open model **simulate** ini.

### Bila Guna Apa

| Model | Bila guna |
|-------|-----------|
| **Closed** (`vus + stages`) | **Quick comparison** — banding before/after, perubahan kecil |
| **Open** (`constant-arrival-rate`) | **Cari titik server mula tumbang** — bila queue build up, di mana limit sebenar |

**Nasihat:** Untuk **cari bottleneck sebenar** — guna open model. Untuk **banding performance before/after** — closed model cukup.

---

## 2. Reading k6 Output

### Metrik Utama

| Metrik | Maksud |
|--------|--------|
| **`http_req_duration`** | Masa request — tunjuk **avg, min, med, max, p(90), p(95)** |
| **`http_req_failed`** | **Error rate** — peratus request gagal |
| **`http_reqs`** | **Throughput** — berapa request per saat |

### Tambah p(99)

Default k6 tak tunjuk p(99). Tambah dengan `summaryTrendStats`:

```javascript
export const options = {
  summaryTrendStats: ["avg", "min", "med", "max", "p(90)", "p(95)", "p(99)"]
};
```

**Kenapa p(99) penting:** p(95) tunjuk 95% request laju. p(99) tunjuk **tail** — 1% request paling lambat. Untuk user experience, **tail matters** — 1% user yang lambat boleh jadi **majority complaint**.

### Error Rate — Jangan Abaikan

> **A fast run with failures is not a good run.**

Kalau run **laju** tapi **banyak 500 error** — itu **bukan** run yang bagus. Server "laju" sebab **tak buat kerja** (fail cepat).

**Nasihat:** Check `http_req_failed` **dulu** sebelum tengok duration. Kalau error rate tinggi → results **tak bermakna**.

### Simpan Results ke File

```bash
k6 run --summary-export=perf/results/run1.json script.js
```

**Kenapa:** Before/after tables **mesti datang dari file**, bukan dari **ingatan**. Kalau awak cuma "ingat" result sebelum — awak boleh **salah ingat** atau **bias**. File bagi **evidence** yang boleh verify.

### Thresholds — Pass/Fail Automatik

```javascript
export const options = {
  thresholds: {
    http_req_duration: ["p(95)<500"],   // p(95) mesti bawah 500ms
    http_req_failed: ["rate<0.01"]      // error rate bawah 1%
  }
};
```

**Kegunaan:** k6 **auto-fail** run kalau threshold dilanggar. Ini **plug into CI** — PR yang lambatkan endpoint akan **fail CI** automatik.

---

## 3. A Disciplined Test

### Langkah

1. **Smoke test** (1 user, 10 saat) — **script betul ke tak?**
   - Pastikan script boleh run, request berjaya, tiada syntax error
   - Jangan terus load test — kalau script salah, results tak bermakna

2. **Warm-up run** — **discard** (buang)
   - Server cold start — JIT compile, cache kosong, connection pool belum warm
   - Run pertama **bukan** representative — buang

3. **Tiga measured runs** — ambil **median**
   - Satu run boleh ada noise (background process, network blip)
   - Tiga run → median → **lebih stabil**

4. **Same seed data, same settings, one change between runs**
   - **Satu perubahan sahaja** antara before dan after
   - Kalau ubah dua benda serentak → tak tahu mana yang bagi kesan
   - Seed data sama → data size sama → comparison fair

5. **Record:**
   - **Row counts** — berapa rows dalam table
   - **Python dan Postgres versions** — version boleh affect performance
   - **`--reload` off?** — uvicorn `--reload` **perlahan** (watch files). Pastikan off untuk test
   - **Number of uvicorn workers** — 1 worker vs 4 workers = 4x throughput

### Peringatan Penting — Laptop Limits

> k6, uvicorn, dan Postgres **semua run atas laptop awak** — **share CPU yang sama**.

**Maksudnya:**
- **Absolute numbers bukan production numbers** — laptop awak lain dari server production
- **Before/after comparison** yang **carries value** — bukan absolute number
- **Sebut dalam README** — supaya orang faham limit test

**Contoh:** Laptop awak bagi p(95) = 200ms. Production server bagi p(95) = 50ms. **Tak bermakna** laptop awak lambat — cuma **hardware berbeza**. Tapi kalau laptop awak bagi 200ms **sebelum** dan 100ms **selepas** — itu **improvement 2x** — **bermakna**.

---

## 4. Seed Data Yang Tunjuk Masalah

### Masalah: Data Terlalu Kecil

> Dengan **407 rows**, Python filtering dan sequential scans adalah **laju** — **tiada apa nampak rosak**.

**Kenapa:** Sequential scan 407 rows = ~few ms. Index scan 407 rows = ~few ms. **Beza tak nampak**. Masalah **hanya muncul bila data besar** — 10,000+ rows.

**Nasihat:** **Scale data** ke **tens of thousands** rows untuk test.

### Cara Scale — `generate_series`

```sql
INSERT INTO orders (customer_id, amount, created_at)
SELECT 
  (random() * 1000)::int,           -- random customer
  (random() * 1000)::numeric,       -- random amount
  NOW() - (random() * interval '365 days')  -- random date
FROM generate_series(1, 100000);
```

**Atau copy existing rows dengan id baru:**

```sql
INSERT INTO orders (id, customer_id, amount, created_at)
SELECT 
  id + 1000000,        -- new id (elak collision)
  customer_id,
  amount,
  created_at
FROM orders
WHERE id <= 407;
-- Repeat beberapa kali untuk scale up
```

**Adapt to real columns** — guna column names yang betul untuk schema awak.

**Nota dalam README:** Data adalah **synthetic** — bukan production data. Ini penting untuk transparency.

---

## 5. `pg_stat_statements` — Aggregate Evidence dari Database

### Apa Ia Rekod

Per **normalized query** (query dengan parameter di-normalize — `WHERE id = ?` bukan `WHERE id = 42`):

| Field | Maksud |
|-------|--------|
| **`calls`** | Berapa kali query dijalankan |
| **`total_exec_time`** | Total masa (ms) untuk semua calls |
| **`mean_exec_time`** | Purata masa per call |
| **`rows`** | Total rows returned |

### Setup — Perlu Library + Extension

**1. Load library at startup** (docker-compose):

```yaml
postgres:
  image: postgres:16-alpine
  command: [
    "postgres",
    "-c", "shared_preload_libraries=pg_stat_statements",
    "-c", "pg_stat_statements.track=all"
  ]
```

**2. Create extension** (dalam DB):

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

**3. Reset sebelum test** (buang data lama):

```sql
SELECT pg_stat_statements_reset();
```

**4. Query top 10 slow queries:**

```sql
SELECT 
  calls,
  round(mean_exec_time::numeric, 2) AS mean_ms,
  rows,
  left(query, 80) AS query_preview
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

### Query Count Per Request

> **Query count per request = calls after the run ÷ number of requests**

**Contoh:**
- Run 1000 requests
- `pg_stat_statements` tunjuk `calls = 2000` untuk query `SELECT * FROM orders WHERE id = ?`
- Query count per request = 2000 ÷ 1000 = **2 queries/request**

**Kegunaan:** Ini **"DB q/req" column** dalam before/after table. Kalau before = 2 q/req, after = 1 q/req — **N+1 fix berjaya**.

**Nasihat:** Reset `pg_stat_statements` **sebelum** setiap run — supaya calls adalah **untuk run tu sahaja**, bukan accumulated dari run sebelum.

---

## 6. Reading `EXPLAIN (ANALYZE, BUFFERS)`

### Apa Ia Tunjuk

```sql
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM orders WHERE customer_id = 42;
```

Output bagi **execution plan** + **actual timing** + **buffer usage**.

### Komponen Penting

| Komponen | Maksud |
|----------|--------|
| **`Seq Scan`** | Baca **seluruh table** — row by row |
| **`Index Scan`** | Jump **terus** ke matching rows — guna index |
| **`Estimated vs Actual rows`** | Planner estimate vs sebenar |
| **`Rows Removed by Filter`** | Database baca rows tapi **buang** — signal index/perbaikan predicate |
| **`Sort Method: external merge Disk`** | Sort **tak fit dalam memory** — spill ke disk (lambat) |
| **`Buffers: shared hit / read`** | **Cache hit** vs **disk read** |
| **`Planning Time`** | Masa untuk plan query |
| **`Execution Time`** | Masa untuk jalankan query |

### Cara Baca — Satu Per Satu

#### 1. Seq Scan vs Index Scan

> **On small tables the planner prefers Seq Scan, even with an index.**

**Kenapa:** Untuk table kecil (contoh: 100 rows), sequential scan **lebih murah** dari index scan (index scan perlu jump ke index, kemudian ke heap). Planner **betul-betul bijak** pilih seq scan.

**Jadi:** Kalau table kecil dan EXPLAIN tunjuk Seq Scan — **bukan masalah**. Masalah hanya bila table **besar** dan masih Seq Scan.

#### 2. Estimated vs Actual Rows — Big Mismatch

> **A big mismatch means stale statistics (try ANALYZE) or a skewed distribution.**

**Contoh:**
```
Seq Scan on orders  (cost=0.00..25000.00 rows=10 width=100) 
                    (actual time=4800.123..5000.456 rows=10 loops=1)
```

- **Estimated: rows=10** — planner fikir 10 rows akan match
- **Actual: rows=10** — betul, 10 rows match
- **Match ✅**

**Kalau mismatch:**
```
Seq Scan on orders  (cost=0.00..25000.00 rows=1000 width=100) 
                    (actual time=0.123..50.456 rows=50000 loops=1)
```

- **Estimated: 1000**
- **Actual: 50000**
- **Mismatch 50x** → **stale statistics** (statistik tak update) atau **skewed distribution** (data tak sekata)

**Fix:** `ANALYZE orders;` — update statistics. Planner akan pilih plan lebih betul.

#### 3. Rows Removed by Filter — Signal Index Perlu

```
Seq Scan on orders  (actual time=4800.123..5000.456 rows=10 loops=1)
  Filter: (customer_id = 42)
  Rows Removed by Filter: 999990
```

**Maksud:** Database **baca 1,000,000 rows**, **buang 999,990**, **return 10**.

**Signal:** **99.999% rows dibaca tapi dibuang**. Kalau ada index pada `customer_id`, database boleh **terus jump** ke 10 rows — **tak perlu baca 1,000,000**.

**Fix:** `CREATE INDEX idx_orders_customer ON orders (customer_id);`

#### 4. Sort Method: external merge Disk

```
Sort Method: external merge  Disk: 8192kB
```

**Maksud:** Sort **tak fit dalam memory** (work_mem) — spill ke disk. **Lambat** (disk I/O).

**Fix:**
- **Tambah `work_mem`** — beri lebih memory untuk sort
- **Index pada column yang di-sort** — sort guna index, tak perlu sort separately
- **Kurangkan rows** — `LIMIT` atau filter lebih selective

#### 5. Buffers: shared hit / read

```
Buffers: shared hit=100 read=5000
```

- **`shared hit=100`** — 100 pages dari **cache** (memory) — **laju**
- **`shared read=5000`** — 5000 pages dari **disk** — **lambat**

> **Run a query twice, because the first run warms the cache.**

**Kenapa:** Run pertama — cache kosong → banyak disk read. Run kedua — cache dah warm → banyak cache hit. **Run kedua lebih representative** untuk steady-state performance.

**Nasihat:** Run `EXPLAIN ANALYZE` **dua kali** — tengok run kedua untuk **cache-warm** performance.

#### 6. Planning Time vs Execution Time

```
Planning Time: 0.1 ms
Execution Time: 5000 ms
```

- **Planning Time: 0.1ms** — planner ambil masa 0.1ms untuk fikir plan
- **Execution Time: 5000ms** — query ambil 5 saat untuk run

**Fokus pada Execution Time** — planning time biasanya kecil. Kalau planning time besar (contoh: 500ms), mungkin terlalu banyak table join atau complex query.

#### 7. Node Taking Most of the Time

EXPLAIN output adalah **tree** — setiap node ada **actual time**. Cari node dengan **time paling besar** — itu **bottleneck**.

**Contoh:**
```
Limit  (cost=... rows=20) (actual time=0.023..0.045 rows=20 loops=1)
  ->  Index Scan using idx_orders_customer on orders  
      (cost=... rows=10) (actual time=0.021..0.040 rows=20 loops=1)
        Index Cond: (customer_id = 42)
```

- **Limit node**: 0.045ms
- **Index Scan node**: 0.040ms
- **Total**: 0.045ms — **Index Scan** adalah bulk of work (0.040ms dari 0.045ms)

**Nasihat:** Fokus pada **node paling dalam/lebar** — itu yang makan masa.

---

## 7. Finding the Slow Part in Python

### 1. Middleware untuk Per-Endpoint Timing

```python
import time
import uuid
from fastapi import Request

@app.middleware("http")
async def log_duration(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id
    start = time.time()
    
    response = await call_next(request)
    
    duration = time.time() - start
    logger.info(
        f"req_id={request_id} path={request.url.path} "
        f"duration={duration:.3f}s"
    )
    return response
```

**Kegunaan:** Tunjuk **per-endpoint timing** — endpoint mana lambat. Request ID untuk **korek log** untuk request tertentu.

### 2. Count SQL Statements Per Request

```python
from sqlalchemy import event

counter = {"n": 0}

@event.listens_for(engine, "before_cursor_execute")
def count_queries(conn, cursor, statement, params, context, executemany):
    counter["n"] += 1
```

**Kegunaan:** **Proves N+1 fix** — count **stop growing** dengan result size.

> **Reset the counter per request (a contextvar is safer than a global when requests overlap).**

**Kenapa contextvar:** Global `counter` **shared** antara requests. Kalau dua request overlap (async), counter bercampur. `contextvar` adalah **per-request** — selamat untuk async.

**Contoh dengan contextvar:**

```python
from contextvars import ContextVar

query_count = ContextVar("query_count", default=0)

@event.listens_for(engine, "before_cursor_execute")
def count_queries(conn, cursor, statement, params, context, executemany):
    query_count.set(query_count.get() + 1)

# Middleware
@app.middleware("http")
async def count_queries_middleware(request, call_next):
    query_count.set(0)
    response = await call_next(request)
    n = query_count.get()
    logger.info(f"queries={n} path={request.url.path}")
    return response
```

**Kegunaan:** Log **queries per request** — detect N+1 automatik.

### 3. `cProfile` — CPU Time Per Function

```python
import cProfile

cProfile.run("my_function()")
```

**Kegunaan:** Tunjuk **function mana yang burn CPU time**. Untuk **CPU-bound** code (bukan I/O-bound — SQL, network).

### 4. `py-spy` — Sampling Profiler

> `py-spy` adalah **sampling profiler** yang boleh **attach to running process**.

**Kegunaan:** Attach ke proses yang **sedang running** — tak perlu restart. Bagus untuk debug **production** (atau staging).

**Nota:** Check docs untuk **Windows support** — py-spy ada limit pada Windows.

### 5. Rule: Profile First, Then Change

> **Guessing the bottleneck is how people spend a day optimizing code that was 2% of the time.**

**Maksud:** Kalau awak **teka** bottleneck — awak mungkin optimize **benda yang salah**. Contoh: awak fikir "query lambat sebab database", tapi sebenarnya **Python serialization** yang lambat.

**Nasihat:** **Profile dulu** — cari **evidence** — baru **optimize**. Jangan optimize based on **intuition**.

---

## 8. Correctness Before Speed — Characterization Tests

### Apa Itu

> **Before refactoring `/scholarships` atau `/matching`, save the current JSON responses untuk fixed set of requests. After the change, the same requests must return the same results (or a documented, intended difference).**

**Cara:**
1. **Sebelum** refactor — hantar **fixed set** request ke endpoint → **save JSON responses** (contoh: dalam file atau test)
2. **Refactor** code
3. **Selepas** — hantar **request sama** → **banding** response
4. **Mesti sama** — atau kalau beza, **documented intended difference**

### Kenapa Penting

> **A performance gain that quietly changes behavior is a regression.**

**Maksud:** Kalau awak **optimize** endpoint dan **result berubah** (tanpa niat) — itu **regression**, bukan improvement. Awak **pecahkan** contract dengan client.

**Contoh:**
- Sebelum: `/scholarships` return `[{"id": 1, "name": "A"}, {"id": 2, "name": "B"}]`
- Selepas optimize: `/scholarships` return `[{"id": 2, "name": "B"}, {"id": 1, "name": "A"}]` (sort berubah!)
- **Client yang bergantung pada order** → **break** — walaupun "performance lebih laju"

### Cara Implement

```python
# test_characterization.py
import json
import pytest

def test_scholarships_response_unchanged(client):
    # Fixed requests
    requests = [
        {"q": "", "limit": 10, "offset": 0},
        {"q": "abc", "limit": 5, "offset": 0},
        {"q": "abc", "limit": 5, "offset": 5},
    ]
    
    responses = []
    for req in requests:
        response = client.get("/scholarships", params=req)
        responses.append(response.json())
    
    # Compare dengan saved snapshot
    with open("tests/snapshots/scholarships.json") as f:
        expected = json.load(f)
    
    assert responses == expected
```

**Kegunaan:** Test **fail** kalau response berubah — **catch regression** sebelum deploy.

**Nota:** Kalau ada **intended difference** (contoh: tambah field baru), update snapshot dan **document** dalam PR — supaya reviewer tahu perubahan adalah **intentional**.

---

## Ringkasan Pantas

| Topik | Inti Pati |
|-------|-----------|
| **Closed model** | k6 default (`vus + stages`). VU tunggu response → server lambat = request kurang → **coordinated omission** (nampak okay padahal tak) |
| **Open model** | `constant-arrival-rate` — hantar fixed rate tak kira response. Queue build up → **realistic** — cari titik server tumbang |
| **Bila guna** | Closed: quick comparison. Open: find breaking point |
| **k6 output** | `http_req_duration` (add p(99) via `summaryTrendStats`), `http_req_failed` (error rate), `http_reqs` (throughput) |
| **Fast + failures** | **Bukan run bagus** — server "laju" sebab fail cepat |
| **Save results** | `--summary-export=perf/results/run1.json` — evidence dari file, bukan ingatan |
| **Thresholds** | `p(95)<500` — auto pass/fail — plug into CI |
| **Disciplined test** | Smoke (1 user, 10s) → warm-up (discard) → 3 measured runs (median) → same seed, same settings, **one change** |
| **Record** | Row counts, Python + Postgres versions, `--reload` off?, uvicorn workers |
| **Laptop limits** | k6 + uvicorn + Postgres share CPU — absolute numbers ≠ production. Before/after comparison yang carries value. Say in README |
| **Seed data** | 407 rows = terlalu kecil (seq scan laju). Scale ke 10k+ rows via `generate_series` atau copy rows. Note synthetic dalam README |
| **pg_stat_statements** | Per normalized query: calls, total_exec_time, mean_exec_time, rows. Need `shared_preload_libraries` + `CREATE EXTENSION` |
| **Query count per request** | calls ÷ number of requests — "DB q/req" column. Reset sebelum run |
| **EXPLAIN ANALYZE** | Seq Scan vs Index Scan (small table → seq scan okay). Estimated vs actual rows → mismatch = stale stats (ANALYZE) atau skew |
| **Rows Removed by Filter** | Tinggi = signal index diperlukan — baca banyak, buang banyak |
| **Sort Method: external merge Disk** | Sort spill ke disk — lambat. Fix: work_mem, index, filter |
| **Buffers: shared hit / read** | hit = cache (laju), read = disk (lambat). Run query **dua kali** — cache warm |
| **Planning vs Execution** | Fokus Execution Time. Planning besar = query complex/terlalu banyak join |
| **Node paling lambat** | Cari node dengan actual time paling besar dalam tree |
| **Python middleware** | Log duration + request id — per-endpoint timing |
| **SQL counter** | `event.listens_for(engine, "before_cursor_execute")` — proves N+1 fix. Guna **contextvar** (bukan global) untuk async safety |
| **cProfile** | CPU time per function — untuk CPU-bound code |
| **py-spy** | Sampling profiler — attach to running process. Check Windows support |
| **Profile first** | Jangan teka bottleneck — optimize 2% code = bazir |
| **Characterization test** | Save current JSON responses sebelum refactor. Selepas → mesti sama (atau documented intended difference). Performance gain yang ubah behavior = **regression** |