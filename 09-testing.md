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