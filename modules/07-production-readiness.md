# 07 Production Readiness

Factor 7: Port Binding

Maksud "Port Binding" (Pintu Aplikasi)
Peraturannya: Aplikasi kau kena buka "pintu" dia sendiri (dipanggil Port) supaya orang luar boleh masuk bercakap dengan dia.

Analogi Mudah: Hotel vs Rumah Sendiri
Bayangkan aplikasi kau ni macam sebuah Bilik Hotel.

Cara Lama (Bukan 12-Factor): Kau kena ada "Pengurus Bangunan" (External Web Server macam Apache atau Nginx) yang duduk kat luar. Bila ada orang nak jumpa kau, dorang kena jumpa Pengurus tu dulu, baru Pengurus tu hantar dorang masuk ke bilik kau.

Cara 12-Factor (Port Binding): Aplikasi kau ni Self-Contained (berdiri sendiri). Kau buka pintu bilik kau sendiri (contoh: Pintu Nombor 3000). Orang luar boleh terus ketuk pintu nombor 3000 tu tanpa perlu lalui Pengurus Bangunan.

Contoh port biasa:

Flask (Python): Guna port 5000.

Express (Node.js): Guna port 3000 (atau apa-apa nombor).

Redis: Guna port 6379.

Kenapa Benda Ni Penting?
1. Senang Nak Scale (Tambah Server)
Bayangkan satu server kau boleh tahan 1,000 user. Bila user naik 5,000, kau nak buka 4 server lagi dalam mesin yang sama. Macam mana nak buat?
Kau buka port lain: 3001, 3002, 3003, 3004.
Lepas tu, kau letak Load Balancer kat depan. Bila user datang, Load Balancer cakap: "Kau pergi pintu 3001, kau pergi pintu 3002...". Senang gila.

2. Senang Nak Masuk Docker / Cloud
Bila kau masukkan aplikasi kau dalam Docker (Container), aplikasi kau tu ada pintu sendiri kat dalam (contoh: port 3000). Docker akan petakan pintu tu ke pintu laptop/server kau (contoh: port 8080).

3. Jangan Hardcode Nombor Port
Ni benda paling penting untuk projek kau:
Jangan tulis kod macam ni: app.listen(3000).
Sebab bila kau deploy ke platform macam Railway, Vercel, atau AWS, platform tu akan bagi nombor port yang random ikut kesesuaian dorang.

Factor 8: Concurrency

Maksud "Concurrency" (Uruskan Ramai Orang Serentak)
Peraturannya: Aplikasi kau kena scale out (tambah bilangan) menggunakan model proses.

Dalam bahasa mudahnya: Bila sistem makin laju dan ramai user, macam mana kau nak tambah kapasiti?

Analogi: Restoran (2 Cara Nak Tambah Kapasiti)
Bayangkan kedai makan kau makin popular.

Cara 1: Vertical Scaling (Scale Up / Beli Server Lagi Besar)

Kau beli dapur yang lagi besar, dan upah seorang Chef gergasi yang boleh masak 10 kuali serentak.

Kelemahan: Kau kena tutup kedai sekejap untuk renovate dapur (Downtime). Lepas tu, dapur tu ada had fizikal. Kalau order dah terlalu banyak, Chef tu tetap akan pancit.

Cara 2: Horizontal Scaling (Scale Out / Tambah Ramai Pekerja)

Kau upah 5 orang Chef biasa.

Kau letak sorang Waiter (Load Balancer) di depan. Bila order masuk, Waiter agihkan order tu ke Chef 1, Chef 2, Chef 3, dan seterusnya.

Kelebihan: Kalau Chef 3 demam (server mati), 4 Chef lain boleh continue masak. Kau pun takyah tutup kedai nak renovate.

12-Factor App sangat suka Cara 2 (Horizontal Scaling).

Bahagian Paling Power: Pisahkan Kerja (Workload Separation)
Cara ni bukan setakat tambah server, tapi kau boleh tambah proses mengikut keperluan.

Dalam satu aplikasi backend kau ada:

Web Processes: Untuk handle request API user (contoh: Login, Checkout).

Worker Processes: Untuk handle kerja background (contoh: Hantar email, generate invoice).

Kalau hari tu trafik user melambung naik (contoh: flash sale), kau cuma tambah 4 Web Processes.
Kalau hari tu trafik email melambung naik (contoh: hantar newsletter), kau cuma tambah 2 Worker Processes.

Kau tak perlu tambah semua. Kau tambah yang perlu je. Jimat kos!

yarat Wajib: Kena STATELESS (Factor 6)
Ni sangat penting. Kalau kau nak guna cara Horizontal Scaling ni, aplikasi kau MESTI STATELESS (tiada memori).

Kembali ke analogi Restoran:

Salah (Stateful): Waiter hantar order ke Chef 1. Chef 1 hafal order tu dalam kepala. Bila customer nak tambah nasi, dia panggil Waiter, dan Waiter hantar ke Chef 2. Chef 2 tak tahu apa-apa sebab order tu ada dalam kepala Chef 1.

Betul (Stateless): Semua order ditulis pada kertas order (Database / Redis). Chef mana pun yang terima kertas tu, dia boleh sambung masak.

Kalau aplikasi kau simpan session login dalam memori dia sendiri, dah confirm scale out ni takkan jalan.

Factor 9: Disposability

Maksud "Disposability" (Start Laju, Mati dengan Sopan)
Peraturannya: Aplikasi kau kena macam tukang ganti bola sepak. Boleh masuk gelanggang dengan laju, dan bila nak diganti, boleh keluar dengan sopan tanpa rosakkan permainan.

Dalam cloud (Docker/Kubernetes), server kau akan di-restart, dimatikan, atau ditambah secara tiba-tiba. Kalau aplikasi kau tak boleh handle benda ni, habis rosak sistem kau.

1. Fast Startup (Start Laju Gila)
Server kau kena boleh boot up dalam beberapa saat je.

Kenapa? Bayangkan trafik melonjak naik tiba-tiba. Auto-scaler akan tambah 5 server baru. Kalau satu server ambil masa 5 minit nak start (sebab terlalu banyak library atau loading benda berat masa mula), pengguna kau dah tercungap-cungap tunggu.

Aplikasi kau kena ringan. Start je, terus boleh terima request.

2. Graceful Shutdown (Mati Dengan Sopan)
Ni bahagian paling penting. Bila server kau nak dimatikan (contoh: kau taip docker stop atau cloud provider nak turunkan server), macam mana kau mati?

Ada 2 jenis "kematian":

SIGTERM (Polite Request): Docker cakap: "Weh, aku nak tutup kau sekejap lagi. Tolong kemas meja, habiskan kerja yang ada, lepas tu bolehlah mati."

SIGKILL (Force Kill): Kalau kau degil tak nak dengar arahan SIGTERM (contoh: kau tunggu 30 saat), Docker cakap: "Ok, kau ni degil." Terus dia cabut plag (Force Kill). Server mati serta-merta.

Apa jadi kalau kena SIGKILL (Mati Terus)?

Ada user tengah upload gambar 50%. Terus fail.

Ada transaction bank tengah potong duit. Duit dah keluar, tapi database tak sempat save (Data Corruption).

Pengguna nampak Error 500.

Cara Buat Graceful Shutdown (Contoh Node.js):
Kau kena ada event listener untuk SIGTERM. Bila dapat arahan tu, buat 3 benda:

Tutup pintu: Jangan terima request baru dari user.

Habiskan kerja: Biar request yang tengah running (macam upload fail) tu siap dulu.

Tutup suis: Tutup connection ke Database dan Redis elok-elok.

Baru process.exit(0).

Factor 10: Dev/prod parity

Maksud "Dev/prod parity" (Jarak Masa, Orang, dan Alatan)
Peraturannya: Pastikan environment (persekitaran) masa kau coding (Development), masa nak test (Staging), dan masa sistem live (Production) tu sama sebijik.

Kenapa? Sebab masalah paling menyampah dalam dunia software ialah "It works on my machine" (Kat laptop aku jalan, tapi kat server tak jalan).

Ada 3 "Jurang" (Gaps) yang selalu rosakkan sistem:

1. Time Gap (Jurang Masa)
Masalah: Developer tulis kod hari ni. Tapi baru nak deploy ke server 3 minggu akan datang. Bila deploy, tiba-tiba banyak error sebab kod lain dah berubah.

Penyelesaian: Guna CI/CD. Deploy hari-hari. Kecil-kecil commit, terus deploy. Jangan simpan kod lama sampai berzaman.

2. People Gap (Jurang Orang)
Masalah: Developer tulis kod, tapi Team Ops (orang server) yang deploy ke server. Bila rosak, Developer cakap "Server kau salah setting". Ops cakap "Kod kau yang rosak". Bertekak.

Penyelesaian: Developer yang tulis kod tu kena bertanggungjawab deploy dan pantau sistem tu (DevOps culture). Kalau rosak, dia yang betulkan.

3. Tools Gap (Jurang Alatan) - Ini yang paling selalu jadi!
Masalah: Masa coding kat laptop, kau guna SQLite (database ringan, satu fail je). Bila masuk Production, kau guna PostgreSQL (database besar). Walaupun dua-dua SQL, cara dorang handle data berbeza. Kod kau jalan kat SQLite, tapi crash kat PostgreSQL.

Penyelesaian: Guna alatan yang SAMA untuk semua environment. Kalau Production guna PostgreSQL, laptop kau pun kena guna PostgreSQL.

Kenapa Docker Sangat Penting Kat Sini?
Dulu, nak pastikan laptop dan server sama, kau kena install satu-satu software dengan versi yang sama. Susah gila.

Dengan Docker, kau bungkus persekitaran tu (macam OS, Node.js, PostgreSQL) dalam satu kotak. Kau guna kotak yang SAMA kat laptop, kat Staging, dan kat Production. Confirm takde masalah "jalan kat laptop je".

Sebab tu Task 2 kau haritu guna PostgreSQL dalam Docker. Kita tak nak guna SQLite yang senang tu, sebab kita nak simulate macam mana Production sebenar berfungsi.

Factor 11: Logs

Maksud "Treat Logs as Event Streams" (Anggap Log Tu Macam Siaran Radio)
Peraturannya: Aplikasi kau jangan simpan log (rekod aktiviti/error) dalam fail sendiri. Sebaliknya, aplikasi kau kena "siarkan" log tu keluar (contohnya ke terminal/konsol), dan biar sistem luar yang uruskan.

Log ni penting gila. Dia macam diari yang cerita apa aplikasi kau buat—siapa login, error apa yang jadi, bila server start.

Ada 2 tabiat buruk yang selalu developer buat:

1. Tabiat Buruk Pertama: Simpan Dalam Fail (Local Log File)
Apa dia: Developer tulis kod macam fs.writeFile('app.log', ...).

Kenapa salah: Dalam dunia Docker/Cloud, server kau boleh mati (dimatikan) bila-bila masa. Bila server mati, fail log tu hilang sekali. Bila ada masalah, kau nak tengok log, tapi fail dah hilang. Macam kau tulis diari, lepas tu kau bakar diari tu.

2. Tabiat Buruk Kedua: Kod Terus Hantar ke Servis Log (Hardcode)
Apa dia: Dalam kod kau, kau tulis terus API call ke Datadog atau Splunk (contoh: Datadog.sendLog('Error!')).

Kenapa salah: Aplikasi kau dah "terikat" dengan servis tu. Kalau satu hari nanti company nak tukar guna AWS CloudWatch, kau terpaksa ubah seluruh kod aplikasi kau. Menyusahkan.

Factor 12: Admin processes

Maksud "Run admin tasks as one-off processes" (Jalankan Kerja Admin Sebagai Proses Sekali Sahaja)
Peraturannya: Kerja-kerja sampingan (bukan kerja harian user) kena dijalankan secara berasingan, sementara, dan menggunakan script yang sama macam Production. Jangan campur dengan aplikasi utama.

Analogi: Restoran
Bayangkan aplikasi kau ni Restoran.

Main App (Aplikasi Utama): Waiter ambil order, Chef masak, customer makan. Ni kerja hakiki setiap hari.

Sekarang, ada kerja-kerja Admin (bukan jualan):

Tukar papan tanda menu.

Cuci lantai dapur secara mendalam.

Baiki sistem cash register (mesin duit).

Masukkan data supplier baru dalam sistem.

Macam mana kau nak buat kerja-kerja ni?

Cara Salah 1 (Masuk dalam Main App):
Kau suruh Waiter tu, bila ada masa lapang, berhenti layan customer dan pergi baiki mesin duit.

Masalah: Customer tak dapat makan, servis jadi lambat (performance drop).

Cara Salah 2 (Buat Manual Kat Random Machine):
Kau suruh kawan kau datang guna laptop dia sendiri, sambung wayar kat cash register restoran kau tanpa kau tahu apa dia buat.

Masalah: Bila rosak, kau tak tahu apa dia ubah. Tak repeatable.

Cara 12-Factor App (The One-Off Process):
Kau upah seorang Juruteknik Luar (Proses Sementara). Dia bawa blueprint (kod) dan tool yang SAMA macam restoran kau guna. Dia masuk, buat kerja 10 minit, lepas tu keluar. Restoran tetap jalan macam biasa.

Dalam Dunia Software (Contoh Kau)
Kau ada kerja-kerja macam ni:

Database Migration: Tambah column baru dalam table database.

Seeding Data: Masukkan data dummy (contoh: senarai negara) masa mula-mula setup.

Fix Data: Ada bug semalam yang buat nama user terpotong. Kau nak update semua nama tu.

Jangan buat dalam kod aplikasi utama. Kalau tak, setiap kali server start, dia akan cuba migrate database (bahaya gila, nanti crash).

Cara Betul (One-Off Process):
Guna Docker Container sementara.
Kau ada satu container khas yang cuma ada kod npx prisma migrate deploy. Kau jalankan dia sekejap (contoh: 5 saat), dia ubah database, lepas tu container tu mati. Aplikasi utama kau langsung tak terganggu.

Dan yang paling penting: Container ni guna Environment Variable (config) yang SAMA dengan server Production kau. Jadi takde isu "Eh, aku migrate kat laptop, rupanya database lain".

# Block 2: Backend Testing, Docker, dan CI — Penjelasan Penuh

---

## 1. Test the Right Layer — Uji Lapisan Yang Betul

**Prinsip:** Setiap jenis test ada **tujuan** dan **kos** berbeza. Jangan guna satu jenis test untuk semua benda.

### Tiga Lapisan Test

| Lapisan | Untuk apa | Contoh |
|---------|-----------|--------|
| **Unit test** | **Pure logic** — fungsi yang tak bergantung pada DB/network | Scoring function, date calculation, validation logic |
| **Integration test** | **Through TestClient terhadap PostgreSQL sebenar** | Endpoint + DB transaction, constraint, SQL query |
| **End-to-end (E2E)** | **Critical paths** — flow penuh | Register → login → create scholarship → apply |

### Kenapa Unit Test Untuk Pure Logic?

**Pure logic** = fungsi yang **input → output** sahaja, **tiada side effect** (tiada DB, tiada network, tiada file).

**Contoh:**
```python
# Pure logic — unit test sesuai
def calculate_score(gpa: float, experience_years: int) -> float:
    return gpa * 10 + experience_years * 2

# Unit test
def test_calculate_score():
    assert calculate_score(3.5, 2) == 39.0
    assert calculate_score(4.0, 0) == 40.0
```

**Kenapa:** Laju (milliseconds), tak perlu DB, tak perlu setup. Boleh run **ratusan** test dalam saat.

### Kenapa Integration Test Perlu Real PostgreSQL?

> **Mocked sessions can't catch transaction, constraint, atau SQL mistakes.**

**Masalah dengan mock session:**
- **Transaction** — mock tak simulate commit/rollback betul. Bug macam "commit dua kali" atau "rollback tak jalan" **tak akan tertangkap**.
- **Constraint** — unique constraint, foreign key, check constraint — mock **tak enforce**. Bug macam "duplicate email" **tak akan tertangkap**.
- **SQL mistakes** — typo dalam query, wrong column name, wrong join — mock **tak detect**. Real DB akan **raise error**.

**Contoh bug yang mock tak tangkap:**

```python
# Kod yang ada bug — commit dalam loop
def create_users(users):
    for user in users:
        session.add(User(**user))
        session.commit()  # SALAH — commit per row, bukan sekali
```

**Dengan mock session:**
- Test pass ✅ (mock tak tahu beza commit sekali vs banyak kali)
- Production: **lambat** (disk flush per row) — **bug tak tertangkap**

**Dengan real PostgreSQL:**
- Integration test boleh **count commit** atau **measure time**
- Kalau commit per row → test **fail** atau **slow** → **bug tertangkap**

**Contoh constraint bug:**

```python
# Kod yang ada bug — tiada check duplicate
def create_account(email):
    account = Account(email=email)
    session.add(account)
    session.commit()  # Kalau email dah wujud → IntegrityError
```

**Dengan mock session:**
- Test pass ✅ (mock tak enforce unique constraint)

**Dengan real PostgreSQL:**
- Test **fail** dengan `IntegrityError` → **bug tertangkap** — developer tahu perlu handle duplicate

### Audit Awak: Beberapa Test Mock Session

> **Your audit noted that several tests mock the session.**

**Maksud:** Test awak **mock** `session` — tak guna real PostgreSQL. Jadi test **tak catch** transaction, constraint, atau SQL mistakes.

**Nasihat:** **Tukar** test yang mock session ke **integration test** dengan **real PostgreSQL**. Untuk pure logic (scoring, date) — unit test **cukup**. Untuk endpoint + DB — **integration test** perlu.

### E2E — Untuk Critical Paths Sahaja

**Critical paths** = flow yang **penting** untuk business:
- User registration → email verification → login
- Scholarship application → review → approval
- Payment → confirmation → receipt

**Kenapa "a few sahaja":** E2E test **lambat** (perlu start server, DB, browser/HTTP client). Terlalu banyak E2E = CI **lambat** = developer **tak suka run test**.

**Nasihat:** 3-5 E2E test untuk **critical flows** sahaja. Yang lain — unit + integration.

---

## 2. Separate Test Database

> **Never run tests against your dev database.**

**Kenapa:**
- Test **ubah data** (insert, update, delete) — boleh **rosakkan** dev database awak
- Test **rollback** — kalau bug, data dev **corrupt**
- Test **seed data** — boleh **campur** dengan data dev

**Solusi:** **Database berasingan** untuk test.

```
Dev database:  scholarlah_v2
Test database: scholarlah_v2_test
```

**Set URL melalui environment variable:**

```python
# config.py
import os

DATABASE_URL = os.environ.get("DATABASE_URL", "postgresql+psycopg://localhost/scholarlah_v2")

# Untuk test — override via env
# TEST_DATABASE_URL=postgresql+psycopg://localhost/scholarlah_v2_test
```

**Contoh .env.test:**
```bash
DATABASE_URL=postgresql+psycopg://localhost/scholarlah_v2_test
```

**Nasihat:** Test **mesti** guna `_test` database. Kalau test run terhadap dev database — **bahaya** (data dev hilang).

---

## 3. Rollback-Per-Test Pattern (SQLAlchemy 2.0)

### Masalah

Test boleh **leak data** antara satu sama lain. Test A insert user, Test B nampak user tu — **test jadi bergantung** pada order. Test yang gagal → **data leftover** → test lain pun gagal.

**Solusi tradisional:** `TRUNCATE` atau `DELETE` semua table sebelum setiap test. **Tapi:**
- **Lambat** — truncate 10 table = 10 queries per test
- **Complex** — perlu tahu order (foreign key)
- **Tak lengkap** — sequence/auto-increment tak reset

### Solusi: Rollback-Per-Test

Setiap test run dalam **transaction** yang **di-rollback** di akhir. Data **tak pernah commit** — jadi **tiada leak**.

```python
import pytest
from sqlalchemy.orm import Session

@pytest.fixture
def db_session(engine):
    conn = engine.connect()
    trans = conn.begin()
    session = Session(bind=conn, join_transaction_mode="create_savepoint")
    yield session
    session.close()
    trans.rollback()
    conn.close()
```

### Cara Ia Berfungsi — Satu Per Satu

**1. `conn = engine.connect()`** — buka connection ke DB.

**2. `trans = conn.begin()`** — mula **outer transaction**.

**3. `session = Session(bind=conn, join_transaction_mode="create_savepoint")`** — cipta session yang **join** outer transaction, tapi guna **savepoint** untuk inner transaction.

**Apa itu savepoint?** Dalam PostgreSQL, savepoint adalah **checkpoint** dalam transaction. Awak boleh **rollback ke savepoint** tanpa rollback seluruh transaction.

**4. `yield session`** — bagi session ke test. Test jalankan kod.

**5. Selepas test:**
- `session.close()` — tutup session
- `trans.rollback()` — **rollback outer transaction** — semua data **hilang**
- `conn.close()` — tutup connection

### Kenapa `join_transaction_mode="create_savepoint"`?

**Masalah:** Kalau app code **commit** dalam test (contoh: `session.commit()`), ia akan commit **outer transaction** — dan `trans.rollback()` tak boleh undo.

**Solusi:** `create_savepoint` — app commit **hanya commit savepoint**, bukan outer transaction. Outer transaction **masih boleh rollback**.

**Contoh:**
```python
# Test
def test_create_user(db_session):
    user = User(email="a@b.com")
    db_session.add(user)
    db_session.commit()  # Commit savepoint — bukan outer transaction
    
    # Verify
    assert db_session.query(User).count() == 1

# Selepas test — trans.rollback() → user hilang
# Test seterusnya — DB kosong
```

**Tanpa `create_savepoint`:**
```python
# Test
def test_create_user(db_session):
    user = User(email="a@b.com")
    db_session.add(user)
    db_session.commit()  # Commit OUTER transaction!
    
# trans.rollback() → gagal (transaction dah commit)
# User kekal dalam DB → leak ke test seterusnya
```

### Combine dengan FastAPI `dependency_overrides`

```python
from fastapi.testclient import TestClient

@pytest.fixture
def client(db_session):
    app.dependency_overrides[get_session] = lambda: db_session
    yield TestClient(app)
    app.dependency_overrides.clear()
```

**Cara ia berfungsi:**
- FastAPI app guna `get_session` untuk bagi session ke endpoint
- `dependency_overrides` **tukar** `get_session` → bagi `db_session` (fixture test)
- Test client guna **session yang sama** dengan test
- Selepas test — rollback → data hilang

**Contoh test:**
```python
def test_create_user_endpoint(client, db_session):
    response = client.post("/users", json={"email": "a@b.com"})
    assert response.status_code == 201
    
    # Verify dalam DB
    users = db_session.query(User).all()
    assert len(users) == 1
    assert users[0].email == "a@b.com"
```

### Nota Penting

> **Code which commits inside the app is contained by the savepoint mode, but check it against your own get_session.**

**Maksud:**
- `create_savepoint` **contain** commit dalam app — commit hanya savepoint
- **Tapi** — check `get_session` awak. Kalau `get_session` awak guna pattern lain (contoh: `with SessionLocal() as session:`), **mungkin tak compatible** dengan savepoint mode
- **Nasihat:** Test dulu — pastikan rollback betul-betul jalan. Kalau data leak — debug.

**Contoh `get_session` yang compatible:**
```python
def get_session():
    with SessionLocal() as session:
        yield session
        # session.close() dipanggil oleh context manager
```

**Contoh test:**
```python
def test_rollback_works(client, db_session):
    client.post("/users", json={"email": "a@b.com"})
    # Data dalam DB
    assert db_session.query(User).count() == 1

def test_data_leaked(client, db_session):
    # Test ni run selepas test_rollback_works
    # Kalau rollback betul — DB kosong
    assert db_session.query(User).count() == 0  # Mesti 0
```

**Kalau test kedua fail** (`count() == 1`) — bermakna rollback **tak jalan** — ada masalah dengan `get_session` atau `db_session` fixture.

---

## 4. Good Test Habits

### 1. One Behavior Per Test

**Satu test = satu behavior.** Jangan test banyak benda dalam satu test.

**❌ Salah:**
```python
def test_user_endpoint():
    # Test create user
    response = client.post("/users", json={"email": "a@b.com"})
    assert response.status_code == 201
    
    # Test get user
    response = client.get("/users/1")
    assert response.status_code == 200
    
    # Test update user
    response = client.put("/users/1", json={"email": "c@d.com"})
    assert response.status_code == 200
    
    # Test delete user
    response = client.delete("/users/1")
    assert response.status_code == 204
```

**Kenapa salah:**
- Kalau **satu** assertion fail — **tak tahu** mana satu
- Test **lambat** — buat banyak benda
- Susah **debug** — apa sebenarnya rosak?

**✅ Betul:**
```python
def test_create_user_returns_201():
    response = client.post("/users", json={"email": "a@b.com"})
    assert response.status_code == 201

def test_get_user_returns_200():
    # Setup: create user
    client.post("/users", json={"email": "a@b.com"})
    response = client.get("/users/1")
    assert response.status_code == 200

def test_update_user_returns_200():
    client.post("/users", json={"email": "a@b.com"})
    response = client.put("/users/1", json={"email": "c@d.com"})
    assert response.status_code == 200

def test_delete_user_returns_204():
    client.post("/users", json={"email": "a@b.com"})
    response = client.delete("/users/1")
    assert response.status_code == 204
```

### 2. Nama Yang States Behavior

**Nama test = apa yang test.** Boleh baca nama sahaja — tahu apa yang test.

**❌ Salah:**
```python
def test_user():
    ...
def test_endpoint():
    ...
def test_1():
    ...
```

**✅ Betul:**
```python
def test_create_user_returns_201_with_id():
    ...
def test_create_user_duplicate_email_returns_409():
    ...
def test_create_user_invalid_email_returns_422():
    ...
def test_get_user_without_auth_returns_401():
    ...
```

**Pattern nama:**
- `test_{action}_{condition}_{expected_result}`
- Contoh: `test_create_user_duplicate_email_returns_409`

### 3. Arrange, Act, Assert (AAA)

**Tiga bahagian dalam setiap test:**

```python
def test_create_user_duplicate_email_returns_409():
    # ARRANGE — setup
    client.post("/users", json={"email": "a@b.com"})
    
    # ACT — jalankan action
    response = client.post("/users", json={"email": "a@b.com"})
    
    # ASSERT — verify
    assert response.status_code == 409
    assert response.json()["type"] == "https://api.example.com/errors/email-exists"
```

**Kenapa AAA:**
- **Jelas** — apa setup, apa action, apa expected
- **Mudah debug** — kalau fail, tahu mana yang rosak
- **Konsisten** — semua test ikut pattern sama

### 4. Test Failure Paths

> **Test the failure paths: bad input, missing auth, the wrong owner, a conflict on If-Match.**

**Jangan test happy path sahaja.** Test juga **failure**:

| Failure path | Contoh test |
|--------------|-------------|
| **Bad input** | `POST /users` dengan `{}` → 400/422 |
| **Missing auth** | `GET /profile` tanpa token → 401 |
| **Wrong owner** | User A cuba edit profile User B → 403/404 |
| **Conflict on If-Match** | Update dengan version lama → 412 |
| **Duplicate** | Create user dengan email sama → 409 |
| **Not found** | `GET /users/999` → 404 |

**Kenapa penting:** **Happy path** cuma satu kes. **Failure paths** banyak — dan **sering** ada bug.

**Contoh:**
```python
def test_create_user_invalid_email_returns_422():
    response = client.post("/users", json={"email": "not-an-email"})
    assert response.status_code == 422
    assert response.json()["type"] == "https://api.example.com/errors/invalid-email"

def test_get_profile_without_auth_returns_401():
    response = client.get("/profile")
    assert response.status_code == 401

def test_update_profile_wrong_owner_returns_404():
    # Setup: User A dan User B
    client.post("/users", json={"email": "a@b.com"})  # User A
    client.post("/users", json={"email": "b@b.com"})  # User B
    
    # Login sebagai User A
    auth_a = {"Authorization": "Bearer token-a"}
    
    # Cubax edit profile User B
    response = client.put("/profiles/2", json={"name": "Hacked"}, headers=auth_a)
    
    # Verify: 404 (bukan 403 — elak leak info)
    assert response.status_code == 404
```

### 5. Mock atau Skip Gemini Tests

> **Tests that depend on Gemini must be mocked or skipped. CI must never need a real API key.**

**Masalah:** Gemini adalah **external API** (berbayar, perlu API key, boleh fail).

**Kalau test guna real Gemini:**
- **CI perlu API key** — tak boleh (keselamatan, kos)
- **Test lambat** — network call ke Gemini
- **Test flaky** — Gemini boleh down, rate limit, dll.
- **Test mahal** — setiap CI run guna quota

**Solusi:**

**Option 1: Mock Gemini**
```python
from unittest.mock import patch

def test_generate_summary_mocks_gemini(client):
    with patch("app.services.gemini.generate") as mock_generate:
        mock_generate.return_value = "Mocked summary"
        
        response = client.post("/summaries", json={"text": "hello"})
        
        assert response.status_code == 200
        assert response.json()["summary"] == "Mocked summary"
        mock_generate.assert_called_once()
```

**Option 2: Skip**
```python
import pytest

@pytest.mark.skip(reason="Requires real Gemini API — manual test only")
def test_real_gemini_integration(client):
    response = client.post("/summaries", json={"text": "hello"})
    assert response.status_code == 200
```

**Nasihat:** Untuk **unit/integration test** — **mock** Gemini. Untuk **manual test** — boleh guna real Gemini (tapi jangan dalam CI).

### 6. Run a Test, Break Code, Watch It Fail

> **A test that can't fail proves nothing.**

**Maksud:** Test yang **tak pernah fail** — mungkin **tak test apa-apa**.

**Cara verify:** 
1. **Run test** → pass ✅
2. **Break code** (contoh: comment out validation) → run test
3. **Test mesti fail** ❌ — kalau still pass → **test tak test apa-apa**

**Contoh:**
```python
# Kod asal
def create_user(email):
    if "@" not in email:
        raise ValueError("Invalid email")
    return User(email=email)

# Test
def test_create_user_invalid_email_raises():
    with pytest.raises(ValueError, match="Invalid email"):
        create_user("not-an-email")
```

**Verify test:**
1. Run test → pass ✅
2. **Comment out** validation:
   ```python
   def create_user(email):
       # if "@" not in email:
       #     raise ValueError("Invalid email")
       return User(email=email)
   ```
3. Run test → **mesti fail** ❌ (ValueError tak raise)
4. **Uncomment** → test pass lagi

**Kalau test still pass** bila code di-break → **test tak test apa-apa** — **fix test**.

---

## 5. Dockerfile untuk FastAPI Backend

### Kod

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY backend/requirements.txt .
RUN pip install -r requirements.txt
COPY backend/ .
RUN useradd -m app && chown -R app /app
USER app
EXPOSE 8000
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--no-proxy-headers"]
```

### Satu Per Satu

**1. `FROM python:3.12-slim`**
- Base image — Python 3.12 **slim** (kecil, tak ada tools yang tak perlu)
- **Slim** vs **alpine**: alpine lebih kecil tapi **musl libc** — sesetengah Python packages tak compatible (perlu compile). Slim guna **glibc** — lebih compatible.

**2. `ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1`**
- **`PYTHONUNBUFFERED=1`** — output Python **unbuffered** — log muncul **real-time** dalam `docker logs`. Tanpa ini, log **delay** (buffered) — susah debug.
- **`PIP_NO_CACHE_DIR=1`** — pip **tak cache** downloads — image lebih **kecil**.

**3. `WORKDIR /app`**
- Set working directory dalam container — semua command run dari `/app`.

**4. `COPY backend/requirements.txt .`**
- Copy **requirements.txt** dulu — **sebelum** copy code.
- **Kenapa:** Docker **cache** layer. Kalau requirements.txt **tak berubah** → `pip install` layer **cached** → build **cepat**. Kalau copy code dulu → setiap code change → `pip install` run lagi → **slow**.

**5. `RUN pip install -r requirements.txt`**
- Install dependencies.

**6. `COPY backend/ .`**
- Copy **semua** code dari `backend/` ke `/app`.

**7. `RUN useradd -m app && chown -R app /app`**
- Cipta user `app` (non-root).
- **`chown -R app /app`** — bagi ownership `/app` ke user `app`.

**8. `USER app`**
- Run container sebagai user `app` — **bukan root**.
- **Kenapa:** **Security** — kalau container compromised, attacker **tak dapat** root access ke host. **Best practice** untuk production.

**9. `EXPOSE 8000`**
- Dokumentasi — port 8000 **dibuka**. Tapi **tak actually expose** — perlu `-p 8000:8000` bila run.

**10. `CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--no-proxy-headers"]`**

**Exec-form CMD** (bukan shell-form):
```dockerfile
# Exec-form (betul) — uvicorn terima SIGTERM
CMD ["python", "-m", "uvicorn", ...]

# Shell-form (salah) — shell terima SIGTERM, uvicorn tak
CMD python -m uvicorn ...
```

> **Exec-form CMD lets uvicorn receive SIGTERM directly and shut down gracefully.**

**Kenapa penting:** Docker stop hantar **SIGTERM** → container **graceful shutdown**. Shell-form: shell terima SIGTERM, **tak forward** ke uvicorn → uvicorn **dibunuh** (SIGKILL) → **in-flight requests terputus**.

**`--host 0.0.0.0`**:
> **Is needed inside a container, otherwise the port isn't reachable from outside.**

**Kenapa:** Dalam container, `localhost` (127.0.0.1) **hanya dalam container**. Untuk reachable dari host → bind ke **`0.0.0.0`** (semua interfaces).

**`--no-proxy-headers`**:
> **Keep unless you deliberately sit behind a trusted proxy.**

**Kenapa:** `--no-proxy-headers` — uvicorn **tak percaya** `X-Forwarded-For` header. Kalau tak guna proxy → **selamat** (client tak boleh spoof IP). Kalau guna proxy (nginx, ALB) → **remove** flag ni — supaya uvicorn baca `X-Forwarded-For` dari proxy.

### .dockerignore

> **A .dockerignore must exclude .env, .venv*, __pycache__, and import-report.json.**

**Kenapa:** `.dockerignore` **exclude** files dari Docker build context. Tanpa ini:
- `.env` — **secrets** masuk image — **bahaya**
- `.venv` — **besar** (ratusan MB) — image besar
- `__pycache__` — **tak perlu** — Python akan generate baru
- `import-report.json` — **tak perlu** — file local

**Contoh .dockerignore:**
```
.env
.venv
.venv*
__pycache__
*.pyc
.pytest_cache
.git
import-report.json
```

### Run Migrations — Separate Command

> **Run migrations as a separate one-off command, not inside the app's startup.**

**Kenapa:**
- **App startup** — uvicorn start. Kalau migration dalam startup:
  - Multiple workers (uvicorn `--workers 4`) → **4 migration** run **serentak** → **conflict**
  - Migration **lambat** → app **lambat** start
  - Migration **fail** → app **tak start** — **susah debug**
- **Separate command** — migration run **sekali** sebelum app start:
  ```bash
  # Dalam deployment script / Kubernetes Job
  python -m alembic upgrade head
  # Kemudian start app
  python -m uvicorn main:app ...
  ```

**Contoh dalam docker-compose:**
```yaml
services:
  migrate:
    build: .
    command: python -m alembic upgrade head
    depends_on:
      postgres:
        condition: service_healthy
  
  app:
    build: .
    command: python -m uvicorn main:app --host 0.0.0.0 --port 8000
    depends_on:
      migrate:
        condition: service_completed_successfully
```

**Aliran:**
1. `migrate` service run `alembic upgrade head` → **siap** → exit
2. `app` service start → **selepas** migration siap

---

## 6. GitHub Actions CI

### Kod

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10
    env:
      DATABASE_URL: postgresql+psycopg://test:test@localhost:5432/test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r backend/requirements.txt -r backend/requirements-dev.txt
      - run: python -m alembic upgrade head
        working-directory: backend
      - run: python -m pytest
        working-directory: backend
```

### Satu Per Satu

**1. `name: ci`** — nama workflow.

**2. `on: [push, pull_request]`** — trigger:
- **Push** ke mana-mana branch → run CI
- **Pull request** → run CI

**3. `jobs.test.runs-on: ubuntu-latest`** — runner — Ubuntu latest.

**4. `services.postgres`** — **service container** — PostgreSQL **running** alongside job.

```yaml
image: postgres:16-alpine
```
- PostgreSQL 16, alpine variant (kecil)

```yaml
env:
  POSTGRES_USER: test
  POSTGRES_PASSWORD: test
  POSTGRES_DB: test
```
- Credentials untuk Postgres — **throwaway test value**

```yaml
ports: ["5432:5432"]
```
- Map port 5432 dalam container ke 5432 dalam runner — supaya test boleh connect.

```yaml
options: >-
  --health-cmd "pg_isready -U test"
  --health-interval 5s
  --health-timeout 3s
  --health-retries 10
```
- **Health check** — pastikan Postgres **ready** sebelum test run.
- **`pg_isready -U test`** — check Postgres ready untuk user `test`
- **Interval 5s** — check setiap 5 saat
- **Timeout 3s** — setiap check max 3 saat
- **Retries 10** — cuba 10 kali (50s total)

**Kenapa health check:** Tanpa ini — test boleh start **sebelum** Postgres ready → **connection refused** → test fail.

**5. `env.DATABASE_URL`**
```yaml
DATABASE_URL: postgresql+psycopg://test:test@localhost:5432/test
```
- **Connection string** — test guna ini untuk connect ke Postgres service.
- **`test:test`** — user:password
- **`localhost:5432`** — host:port (Postgres service dalam runner)
- **`/test`** — database name

**6. Steps:**

**Step 1: `actions/checkout@v4`**
- Checkout code dari repo.

**Step 2: `actions/setup-python@v5`**
```yaml
with:
  python-version: "3.12"
  cache: pip
```
- Setup Python 3.12
- **`cache: pip`** — cache pip downloads — build **cepat**

**Step 3: Install dependencies**
```yaml
- run: pip install -r backend/requirements.txt -r backend/requirements-dev.txt
```
- Install **production** + **dev** dependencies (pytest, dll.)

**Step 4: Run migrations**
```yaml
- run: python -m alembic upgrade head
  working-directory: backend
```
- **`working-directory: backend`** — run dari folder `backend/`
- `alembic upgrade head` — apply semua migration — **setup schema** untuk test.

**Step 5: Run tests**
```yaml
- run: python -m pytest
  working-directory: backend
```
- Run pytest — **semua test**.

### Nota Penting

> **Check the current action versions before using it.**

**Maksud:** `actions/checkout@v4`, `actions/setup-python@v5` — version boleh berubah. Check **marketplace** untuk version terkini sebelum copy.

> **The Postgres password here is a throwaway test value, and the workflow needs no real secrets.**

**Maksud:**
- `POSTGRES_PASSWORD: test` — **bukan secret** — cuma test value
- Workflow **tak perlu** `secrets.GEMINI_API_KEY` atau dll.
- **CI tak perlu** real API key — sebab test **mock** Gemini (macam kita cakap tadi)

---

## Ringkasan Pantas

| Topik | Inti Pati |
|-------|-----------|
| **Test layer** | Unit (pure logic) · Integration (TestClient + real Postgres) · E2E (critical paths) |
| **Mock session** | Tak catch transaction, constraint, SQL mistakes — audit noted several tests mock session |
| **Separate test DB** | Jangan test terhadap dev DB — guna `scholarlah_v2_test` — URL via env var |
| **Rollback-per-test** | `conn.begin()` + `create_savepoint` + `trans.rollback()` — data tak leak |
| **create_savepoint** | App commit hanya commit savepoint — outer transaction boleh rollback |
| **dependency_overrides** | `app.dependency_overrides[get_session] = lambda: db_session` — app guna test session |
| **Check get_session** | `create_savepoint` contain commit dalam app — tapi check compatibility dengan `get_session` awak |
| **One behavior per test** | Satu test = satu behavior — tak test banyak benda |
| **Nama descriptive** | `test_create_user_duplicate_email_returns_409` — baca nama, tahu apa test |
| **AAA** | Arrange → Act → Assert — jelas, mudah debug |
| **Test failure paths** | Bad input, missing auth, wrong owner, conflict on If-Match |
| **Mock/skip Gemini** | CI tak perlu real API key — mock atau skip |
| **Break code, watch fail** | Test yang tak boleh fail = tak test apa-apa |
| **Dockerfile** | `python:3.12-slim` → `ENV PYTHONUNBUFFERED=1` → copy requirements dulu (cache) → install → copy code → non-root user → `EXPOSE` → exec-form `CMD` |
| **requirements dulu** | Copy requirements sebelum code — Docker cache layer — build cepat |
| **`--host 0.0.0.0`** | Perlu dalam container — jika tidak, port tak reachable dari luar |
| **Exec-form CMD** | uvicorn terima SIGTERM — graceful shutdown |
| **`.dockerignore`** | Exclude `.env`, `.venv*`, `__pycache__`, `import-report.json` |
| **Migrations separate** | Run `alembic upgrade head` sebagai command berasingan — bukan dalam app startup |
| **`--no-proxy-headers`** | Keep kecuali behind trusted proxy |
| **GitHub Actions** | `services.postgres` — service container · health check `pg_isready` · `DATABASE_URL` env · checkout → setup-python → pip install → alembic → pytest |
| **Health check** | `pg_isready` — pastikan Postgres ready sebelum test — elak connection refused |
| **Throwaway password** | `test:test` — bukan secret — CI tak perlu real secrets |