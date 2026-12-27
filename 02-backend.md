# 02 Backend

Extraction: HTTP and REST Basics

1. Apa Itu HTTP?
Konsep: HTTP ni macam sembang dua hala. Browser kau hantar Request (soalan), Server hantar Response (jawapan).

Stateless (Pelupa): Setiap request tu ibarat orang baru. Server tak ingat kau siapa lepas satu request tamat. Sebab tu kau perlukan Cookies atau Token (macam IC) untuk bagi tau server "Beb, ni aku yang sama tadi".

2. HTTP Methods & Idempotency
Methods:

GET: Baca data.

POST: Cipta benda baru.

PUT: Ganti semua data (macam format hard disk).

PATCH: Update sebahagian data je (macam tukar nama je).

DELETE: Padam data.

Idempotent: Maksud dia, buat 1 kali ke, buat 10 kali ke, hasilnya tetap sama.

GET, PUT, DELETE = Idempotent (Selamat untuk retry).

POST = Tak Idempotent (Bahaya untuk retry). Kalau kau refresh page bayar duit, jangan sampai dia POST 2 kali, nanti bank kau kena cas 2 kali.

3. Status Codes (Kod Rahsia)
2xx (Berjaya): 200 OK, 201 Created (untuk POST), 204 No Content (Berjaya tapi takde data nak pulangkan).

3xx (Pindah): 301 (Pindah tetap), 302 (Pindah sementara).

4xx (Salah Kau/Client):

400 (Bad Request).

401 (Tak login).

403 (Dah login, tapi takde hak akses).

404 (Tak jumpa).

409 (Konflik/Duplicate).

422 (Data tak valid).

429 (Too Many Requests - Kena Rate Limit).

5xx (Salah Server): 500 (Server crash), 502/503 (Server down).

💡 Tip Interview (Document Vault): Kalau orang cuba akses fail private orang lain, bagilah 404 (Not Found), jangan bagi 403 (Forbidden). Sebab kalau bagi 403, orang tu tahu fail tu wujud. Kalau bagi 404, dia ingat fail tu tak wujud. (Ni tunjuk kau faham Security).

4. Headers (Pesanan Tersirat)
Content-Type: Bagitau format data (contoh: application/json).

Authorization: Bagitau siapa kau (Token).

Cookie: Session ID.

Cache-Control: Berapa lama data ni boleh disimpan sementara.

5. Cookies (Sesi Login)
Bila kau login, server bagi Set-Cookie. Browser akan hantar Cookie ni setiap kali kau request. Tapi ada 3 flag penting untuk keselamatan:

HttpOnly: JavaScript tak boleh baca cookie ni. (Elak hacker curi guna XSS).

Secure: Hantar melalui HTTPS je.

SameSite: Halang cookie dihantar dari website lain. (Elak serangan CSRF).

6. CORS (Cross-Origin Resource Sharing)
Apa dia: Browser ada security guard. Kalau React kau (localhost:5173) cuba panggil API (localhost:3000), browser akan sekat sebab berbeza port (Cross-Origin).

Penyelesaian: Server kena bagi header CORS yang betul untuk benarkan.

Fakta Penting: CORS ni di-enforce oleh Browser, bukan Server. Sebab tu kalau kau test guna Postman (bukan browser), dia jalan elok je. Sebab Postman tak kisah pasal CORS.

7. REST (Gaya Reka Bentuk API)
Guna Kata Nama (Nouns): Guna /files atau /files/42. Jangan guna /getFiles.

Guna HTTP Methods untuk Aksi: Nak baca guna GET /files. Nak upload guna POST /files. Nak padam guna DELETE /files/42.

Stateless: Setiap request kena bawa maklumat sendiri.

Contoh untuk Document Vault: GET /files (list fail), POST /files (upload), GET /files/:id (download - pastikan check hak milik), POST /files/:id/share (cipta link kongsi).

## AUTH ##

1. Authentication vs Authorization (Dua Benda Berbeza)
Bayangkan kau nak masuk satu kelab malam eksklusif.

Authentication (AuthN): Kau tunjuk IC kat bouncer depan pintu. "Ni muka aku, ni IC aku. Aku Ali." (Siapa kau?)

Authorization (AuthZ): Lepas masuk, kau nak masuk ke VIP Room. Bouncer tengok kau: "Ali, kau cuma ahli biasa. Kau tak boleh masuk VIP Room." (Apa yang kau dibenarkan buat?)

Dalam aplikasi Vault kau: User B dah login (AuthN). Tapi dia tak boleh buka fail User A (AuthZ).

2. Password Storage: Hashing vs Encryption
Jangan sekali-kali simpan password dalam bentuk plaintext (teks biasa).

Encryption (Dua hala): Macam hantar barang guna peti besi. Kalau ada kunci, boleh buka dan tengok isi dalam. Ni salah untuk password.

Hashing (Satu hala): Macam mesin pengisar daging. Daging masuk, keluar daging cincang. Kau tak boleh nak buat daging cincang jadi daging asal balik. Bila user login, kau kisar password yang dorang taip, dan bandingkan daging cincang tu dengan daging cincang dalam database. Kalau sama, maknanya password betul.

Salt: Garam. Sebelum kisar, kau letak garam (teks random) yang berbeza untuk setiap user. Jadi, walaupun dua orang guna password "123456", hasil kisar (hash) dorang tetap berbeza. Ni elak hacker guna "Rainbow Table" (senarai teka-teki password).

Slow Hash (Argon2/Bcrypt): Hash ni sengaja direka lambat. Kalau hacker curi database kau dan cuba teka password guna GPU laju, dia akan makan masa berbulan-bulan. Jangan guna SHA-256 untuk password sebab dia terlalu laju (boleh teka berbilion sesaat).

3. Login Security Habits (Tabiat Keselamatan)
Error Generic: Jangan cakap "Email tak wujud" atau "Password salah". Cakap je "Email atau password tidak sah". Kalau tak, hacker tahu email mana yang wujud dalam sistem kau.

Rate Limiting: Hadkan cubaan login (contoh: 5 kali per 15 minit). Ni elak hacker teka password guna script.

Jangan Log Password: Masa debugging, jangan sekali-kali console.log(req.body) untuk route login.

Panjang > Kompleks: Password "aku-suka-makan-nasi-lemak" (panjang) lebih selamat daripada "P@ssw0rd!" (pendek tapi kompleks).

HTTPS: Wajib guna HTTPS masa production supaya password tak boleh diintai di tengah jalan.

4. Sessions vs JWT (Macam Mana Server Kenal Kau?)
HTTP tu pelupa. Lepas satu request, dia lupa kau siapa. Jadi ada 2 cara nak ingat:

Server-side Sessions: (Yang kau baru buat dengan Kilo).

Bila login, server bagi kau kunci (Cookie). Rekod kunci disimpan dalam Database/Redis.

Setiap kali kau request, server cek database: "Kunci ni wujud ke?"

Kelebihan: Senang nak revoke (buang). Kalau kau tekan "Logout all devices", server cuma padam rekod dalam database.

JWT (JSON Web Token):

Macam kau diberi sijil yang ada cop keturunan (tandatangan digital). Server takyah cek database, dia cuma tengok cop tu sah ke tak.

Kelebihan: Server laju, takyah query database.

Kelemahan: Payah nak revoke. Kalau hacker curi sijil tu, dia boleh guna sampai luput.

(Sebab tu nota kau cakap, untuk Vault, Sessions lebih sesuai sebab kau nak ada feature "Logout from all devices").

5. Cookie Flags & CSRF
Cookie tu macam kunci yang kau pegang.

HttpOnly: JavaScript tak boleh baca cookie ni. Elak hacker curi guna serangan XSS.

Secure: Hantar melalui HTTPS sahaja.

SameSite: Browser takkan hantar cookie ni kalau request datang dari website lain. Ni elak serangan CSRF (Cross-Site Request Forgery). Contoh CSRF: Kau tengah login Maybank, tiba-tiba kau buka website jahat, website tu hantar request curi duit guna cookie kau. SameSite sekat benda ni.

6. Authorization: Where most bugs live (IDOR)
Ni bug paling famous dalam OWASP Top 10. Dipanggil IDOR (Insecure Direct Object Reference).

Senario: Kau login sebagai User A. Kau ada link GET /files/42. Kau tukar nombor 42 jadi 43 (GET /files/43). Kalau server terus bagi kau tengok fail tu, maksudnya server tu fail.

Penyelesaian: Server WAJIB semak: "Fail nombor 43 ni hak siapa? Hak User A ke? Kalau bukan, block." Jangan sesekali percaya pada frontend. Guna 404 (Not Found), jangan 403 (Forbidden). Sebab kalau bagi 403, hacker tahu fail tu wujud.

7. OAuth (Sign in with Google)
Ni cara paling selamat untuk login. Kau tak perlu simpan password user langsung. Kau hantar user pergi ke Google, Google yang sahkan identiti dorang, lepas tu Google bagi kau satu "Surat Kebenaran" (Token) untuk bagitahu "Orang ni dah login guna Google, ni detail dia."

Kesimpulan:
Blok nota ni ajar kau macam mana nak jadi engineer yang concern pasal keselamatan. Kau bukan sekadar tulis kod yang boleh jalan, tapi kod yang selamat dari hacker.

## SQL ##

1. Tables, Keys, & Relationships (Kabinet Fail)
Bayangkan database ni macam kabinet fail.

Table (Jadual): Macam satu laci dalam kabinet. Contoh: Laci users, Laci files. Dalam laci ada baris (data) dan kolum (maklumat).

Primary Key (PK): Ni macam Nombor IC atau ID unik. Takde dua orang yang sama IC. Dalam table users, id tu adalah PK.

Foreign Key (FK): Ni macam "Rujukan". Contoh dalam table files, ada kolum owner_id. Nilai dia adalah id dari table users. Ni la yang sambungkan fail tu dengan tuannya.

One-to-Many: Satu User boleh ada banyak Files. Tapi satu File cuma boleh ada satu User.

2. Core Queries (4 Arahan Asas)
SQL ni macam bahasa arahan. Ada 4 benda asas:

SELECT (Baca): SELECT name FROM files WHERE owner_id = $1. Ambil nama fail, cuma untuk user ID tertentu.

INSERT (Cipta): Masukkan data baru.

UPDATE (Kemas Kini): Tukar data.

DELETE (Padam): Buang data.

💡 Perasan tak WHERE id = $1 AND owner_id = $2?
Itu adalah Authorization di peringkat Database. Kau bukan setakat suruh padam fail tu, tapi kau pastikan fail tu padam kalau dia hak user yang tengah login tu. Kalau user lain cuba padam, query tu takkan jumpa apa-apa.

3. Joins (Cantumkan Data)
Kadang-kadang kau nak tengok data dari dua tempat serentak. Contoh: Nak tengok nama fail, dan email tuan punya fail.

INNER JOIN: Ambil data yang ada padanan di kedua-dua table. Kalau fail tu takde tuan (bercerai), dia takkan keluar.

LEFT JOIN: Ambil semua dari table kiri (contoh: semua User), walaupun dia takde fail langsung. Kalau takde fail, bahagian kanan jadi kosong (NULL).

4. Aggregates (Buat Laporan)
Bayangkan bos tanya: "Berapa banyak fail setiap user, dan berapa total saiz fail diorang?"
Kau guna GROUP BY (kumpulkan ikut user) dan COUNT/SUM (kira jumlah).

WHERE: Tapis data sebelum kumpul (contoh: tapis fail yang saiz lebih 1MB je).

HAVING: Tapis data selepas kumpul (contoh: tapis user yang ada lebih dari 10 fail).

5. Indexes (Indeks Buku)
Bayangkan kau nak cari perkataan "Zebra" dalam kamus setebal 1000 muka surat. Kalau takde indeks, kau kena baca dari muka surat 1.

Index: Macam senarai kandungan kat belakang buku. Database boleh terus lompat ke data yang dicari tanpa scan semua baris.

Kos: Index ni makan storage. Bila kau INSERT/UPDATE data, database kena update index sekali (buat write jadi sikit lambat).

Fakta Penting: PostgreSQL auto-buat index untuk Primary Key dan Unique. Tapi Foreign Key (macam owner_id) TAK AUTO-BUAT. Sebab tu nota tu cakap kau kena tulis CREATE INDEX ON files(owner_id); sebab kau selalu cari fail ikut owner.

6. Transactions (Semua atau Tiada)
Bayangkan kau nak pindahkan duit RM100 dari Akaun A ke Akaun B.

Tolak RM100 dari Akaun A.

Tambah RM100 ke Akaun B.

Kalau sistem crash lepas langkah 1, duit A dah hilang tapi B tak dapat. Transaction pastikan benda ni tak jadi. Kalau langkah 2 fail, sistem akan Rollback (batalkan) langkah 1. Konsep ni dipanggil ACID (Atomicity, Consistency, Isolation, Durability).

7. SQL Injection (Serangan Hacker)
Ni keselamatan paling asas.

Salah: Kau tampal string macam ni: "SELECT * FROM users WHERE email = '" + userInput + "'".
Kalau hacker taip ' OR 1=1 --, dia boleh login tanpa password!

Betul: Guna Parameterized Queries ($1, $2). Database akan anggap input user tu sebagai data semata-mata, bukan arahan SQL. Prisma buat benda ni secara automatik, tapi kalau kau tulis raw SQL sendiri, kau WAJIB guna parameter.

## Upload and storage ##

1. Macam Mana Fail Bergerak dari Browser ke Server
Cara Salah (Base64): Kalau kau tukar gambar jadi teks (Base64) dan hantar guna JSON, saiz fail tu akan membengkak 33% dan makan RAM server.

Cara Betul (multipart/form-data): Browser akan pecahkan request tu jadi beberapa bahagian (text fields dan file parts). Kat server, kau guna library macam multer untuk susun balik bahagian-bahagian ni.

2. Memory vs Streaming (Macam Mana Nak Simpan Masa Upload)
Memory (Buffering): Server tunggu sampai semua fail masuk ke RAM. Kalau 10 orang upload fail 100MB serentak, RAM server kau akan crash (1GB).

Streaming: Fail dihantar sikit-sikit (chunk by chunk) terus ke disk atau S3. Guna RAM sikit je, sesuai untuk fail besar.

3. Jangan Percaya Client (Validation)
Hacker boleh tipu nama fail, sambungan (extension), dan saiz.

Size Limit: Hadkan saiz (contoh: max 10MB). Kalau tak, orang boleh upload fail 100GB sampai disk penuh.

Magic Bytes: Jangan tengok extension je (contoh: gambar.png). Hacker boleh rename virus.exe jadi gambar.png. Kena baca magic bytes (kod DNA fail tu) untuk pastikan dia betul-betul gambar.

Path Traversal: Jangan guna nama fail yang user bagi sebagai path. Kalau user bagi nama ../../etc/passwd, dia boleh curi fail sistem kau. Guna nama random (UUID) dan simpan nama asal dalam database je.

4. Pisahkan "Fakta" dan "Barang"
Database (Fakta): Simpan info pasal fail (ID, siapa owner, nama asal, saiz, jenis fail). Database adalah "Buku Katalog".

Storage (Barang): Simpan fail sebenar dalam folder atau S3.

Konsistensi: Kalau fail dah save tapi database fail (Orphan file), kau kena delete balik fail tu. Jangan biar fail tergantung tak bertuan.

5. Local Disk vs S3 (Object Storage)
Local Disk: Senang, murah. Tapi kalau kau ada 3 server (Load Balancer), server A takde fail yang di-upload kat server B. Ini melanggar 12-Factor App (Stateless).

S3: Semua server boleh akses S3 yang sama. Fail kekal selamat walaupun server mati. Ini dipanggil Backing Service.

6. Download Fail Dengan Selamat
Ada 2 cara:

Cara A (Stream melalui server): User request, server check hak milik (Auth), lepas tu server hantar fail ke user. Pros: Simple. Cons: Server kena kerja keras.

Cara B (Pre-signed URL): Server check hak milik, lepas tu server minta S3 bagi "Pas VIP" (URL sementara). User guna URL tu download terus dari S3. Pros: Server tak penat. Cons: URL tu mesti expired (contoh: 5 minit) supaya selamat.

7. Response Headers (Benda Kecil Tapi Penting)
Content-Disposition: attachment: Paksa browser download fail tu, jangan papar dalam browser.

X-Content-Type-Options: nosniff: Larang browser dari "meneka" jenis fail.

Kenapa? Kalau user upload fail HTML yang ada script jahat, dan kau papar dalam browser kau, script tu akan jalan. Ni dipanggil Stored XSS. Paksa download je.

8. Peraturan Vault (Wajib Ingat)
Kena login (Auth) untuk setiap route fail.

Semak hak milik (Ownership). Kalau bukan hak dia, bagi 404 (Not Found), bukan 403.

Guna nama fail random (UUID).

Hadkan saiz dan jenis fail.

Bila delete, padam dalam database DAN padam fail dalam storage.

Uji: "User B tak boleh akses fail User A".

## Authorization and Share link ##

1. Di Mana Authorization Patut Berlaku
Authentication = "Siapa kau?" (login).

Authorization = "Apa yang kau dibenarkan buat?" (permission).

Dalam vault kau, soalan kedua ni wajib dijawab pada setiap request yang menyentuh fail. Ia mesti berlaku dalam service layer—bukan di frontend, dan bukan hanya di route.

Dua Model Authorization Biasas:
Ownership-based: Kau boleh akses resource kalau kau owner dia. Ini yang vault kau guna sekarang: file.ownerId === user.id.

Role-based (RBAC): Permission datang daripada role macam admin, editor, viewer. Ini biasa dalam sistem company. Feature "invited viewers" kau nanti adalah versi kecil RBAC.

Real apps biasanya gabungkan dua-dua: "owner can do everything, a viewer can read, an admin can read anything."

2. Golden Rule: Scope Query Ikut User
Ada dua cara nak check ownership:

Way A: Load record, lepas tu compare
text
file = repository.findById(id)
if (!file || file.ownerId !== user.id) -> 404
Way B: Letak owner dalam query itu sendiri
text
file = repository.findByIdAndOwner(id, user.id)
if (!file) -> 404
Way B lebih selamat. Sebab kalau seseorang lupa if check, data tetap takkan keluar—database takkan pulangkan row user lain. Ini sama macam konsep AND owner_id = ... dalam nota SQL Day 3.

Jangan Percaya Client untuk Identity
Owner mesti datang dari session (req.user.id), bukan dari request body atau URL.

Terima ownerId dari client adalah classic mistake.

Mass assignment: Satu lagi kesilapan berkaitan—pass seluruh request body ke database dan biar user set field macam role atau ownerId. Kau kena pick allowed fields explicitly (pilih field yang dibenarkan sahaja).

3. 404 atau 403 untuk Fail Orang Lain?
Plan kau: Return 404 bila fail wujud tapi milik orang lain.

403 cakap "this exists, but you can't have it"—ini mengesahkan ID tu real.

404 tak cakap apa-apa pasal kewujudan fail tu.

Kosnya: Debugging jadi sikit susah, sebab "not found" sekarang cover dua kes. Ramai app terima trade-off ni untuk private resources.

Bila guna 403? Bila user dah tahu resource tu wujud dan cuma takde permission—contoh: viewer cuba delete fail yang di-share dengan dia.

4. Tiga Endpoint Seterusnya
List: GET /files
Query sentiasa filter WHERE ownerId = session user.

Select hanya field yang client perlu. Jangan sekali-kali hantar storageKey.

Pagination wajib:

Ada limit dengan hard maximum (contoh: 100).

Guna offset atau cursor.

Tanpa pagination, seorang user dengan 50,000 fail boleh slow down server.

Offset pagination (?page=3&limit=20): senang, tapi lambat pada big tables, dan boleh skip atau repeat item bila data berubah.

Cursor pagination (?after=<last id>): lebih laju dan stabil, tapi sikit susah nak bina.

Sort dalam urutan yang stabil dan predictable (contoh: newest first, dengan id sebagai tiebreaker).

Index pada column yang kau filter dan sort (ownerId, dan mungkin createdAt).

Download: GET /files/:id
authenticate jalan dulu; 401 kalau tiada session sah.

Load fail scoped to owner (Way B). Kalau takde apa-apa, return 404.

Minta storage interface bagi stream, dan pipe ke response.

Set safe headers:

Content-Type dari stored validated MIME type, bukan dari user input.

Content-Disposition: attachment; filename="..." dengan nama yang sanitized (strip quotes, newlines, dan path characters).

X-Content-Type-Options: nosniff.

Handle stream error: Contohnya, row database wujud tapi bytes hilang. Return clean error, dan log ia.

Delete: DELETE /files/:id
Scoped lookup yang sama, lepas tu delete.

Ada dua benda nak dibuang: database row dan stored bytes. Dua-dua tak boleh dibuat dalam satu transaction, jadi kau kena pilih order dan terima failure mode dia:

Order	Jika second step fail	Result
Row first, then bytes	A stored file with no row	Orphan file: wasted space, tapi nobody can access it. Cleanup job can find it later
Bytes first, then row	A row with no file	Broken record: user still sees it and can't download
Deleting row first adalah pilihan biasa, sebab database adalah source of truth.

Kalau byte deletion gagal, log supaya orphan boleh dibersihkan nanti.

Return 204 on success.

Deleting something already gone boleh return 404, dan ini konsisten dengan 404 rule kau.

5. Secure Share Links (Preview Phase 4)
Ini akan dibina kemudian, tapi design dia penting faham sekarang sebab ia gabungkan tokens, hashing, dan expiry.

Idea: Share link adalah URL yang mengandungi secret token. Sesiapa yang pegang URL tu boleh akses satu fail tu sahaja, sehingga ia expire atau revoked.

Design Rules (Semua Point):
Generate token guna cryptographically secure random generator (crypto.randomBytes(32), encode as base64url). Jangan sekali-kali guna Math.random(), UUIDs yang dibina dari timestamps, atau sequential IDs.

Store hanya hash of the token, macam yang kau dah buat untuk sessions (tokenHash dengan SHA-256). Kalau database leak, nilai yang leak tu tak boleh digunakan sebagai link. Fast hash boleh diterima di sini sebab token tu panjang dan random, bukan macam human password.

Show full link only once, masa ia dicipta.

Setiap link record ada: fileId, tokenHash, expiresAt, revokedAt (atau deleted row), dan optional maxDownloads dan downloadCount.

On every use, check: token hash wujud, tak expired, tak revoked, dan download limit tak exceeded.

Share link bagi akses kepada tepat satu fail. Ia tidak boleh buka seluruh akaun owner.

Creating atau revoking link memerlukan kau jadi owner. Itu satu lagi ownership check.

Add rate limiting pada public link endpoint untuk perlahan guessing dan scraping. Random 256-bit tokens tak boleh realistically diteka, tapi limits tetap melindungi server kau.

Add Referrer-Policy: no-referrer pada download page, supaya token tak leak melalui Referer header bila seseorang klik keluar ke site lain. Keep tokens out of logs too.

Consider short default expiry (contoh: 24 jam atau 7 hari), dan biar owner pilih.

Kenapa Tak Guna File ID Je dalam URL?
IDs adalah identifiers, bukan secrets.

Authorization tidak sepatutnya bergantung pada ID yang susah diteka.

6. Authorization Checklist (Boleh Guna Semula)
Untuk setiap endpoint, tanya:

Adakah authentication required? (Patut return 401 kalau tiada).

Whose resource is this, dan macam mana aku tahu caller memiliki dia atau ada grant?

Adakah check dibuat di server, dalam service atau query?

Apa jadi untuk someone else's resource? (404, no details).

Apa yang aku return? Ada internal fields (storageKey, passwordHash, tokenHash)?

Ada test di mana user B cuba sentuh resource user A?

Blok 2: Pangkalan data, async vs sync, pool

EXPLAIN ANALYZE

EXPLAIN tunjuk pelan. EXPLAIN ANALYZE menjalankan query dan tunjuk masa sebenar. Untuk UPDATE atau DELETE, bungkus dalam transaksi dan ROLLBACK, kerana ia betul-betul mengubah data.
Seq Scan membaca semua baris. Index Scan melompat terus. Pada jadual kecil, perancang Postgres memilih Seq Scan walaupun ada indeks, kerana ia lebih murah. Itu sebab 407 baris tak akan tunjuk faedah indeks. Kita perlu data yang diskala (contoh puluhan ribu baris) supaya perbezaan kelihatan.
Indeks bukan percuma: ia menambah kos tulis dan ruang. Indeks pada lajur dengan sedikit nilai unik (contoh status dengan 3 nilai) jarang membantu.
Indeks gabungan: susunan lajur penting. Indeks (a, b) membantu WHERE a = ? dan WHERE a = ? AND b = ?, tetapi tidak WHERE b = ? sahaja.
JSONB dan GIN: GIN lalai menyokong operator seperti @> (mengandungi), bukan data->>'field' = 'x'. Untuk yang kedua, guna indeks ungkapan B-tree. Jadual scholarships kau ada indeks GIN pada data, tapi penapisan dibuat dalam Python, jadi indeks itu tak dimanfaatkan sama sekali.

N+1: satu query untuk senarai, kemudian satu query lagi untuk setiap baris. 50 baris jadi 51 query. Penyelesaian: satu query dengan JOIN, atau selectinload (satu query tambahan dengan IN) dalam SQLAlchemy.

Pagination: OFFSET 100000 memaksa pangkalan data membaca dan membuang 100000 baris dahulu. Keyset (WHERE (created_at, id) < (...) ORDER BY ... LIMIT 20) melompat terus dan kekal laju. Kelemahannya: tak boleh lompat ke halaman ke-50 sesuka hati.

def vs async def dalam FastAPI (ini mungkin penemuan terbesar dalam capstone):

Endpoint def biasa dijalankan dalam threadpool (lalai kira-kira 40 benang). Panggilan SQLAlchemy sinkron selamat di sini.
Endpoint async def berjalan terus pada event loop. Kalau di dalamnya ada kerja menyekat (query SQLAlchemy sinkron, kiraan CPU berat), seluruh server membeku untuk semua pengguna sehingga siap.
Peraturan: async def hanya jika semua yang di dalamnya await sesuatu yang benar-benar async. Kalau tidak, guna def.
Kerja CPU berat (skor matching dalam Python) tetap tak laju dengan benang akibat GIL. Penyelesaiannya kurangkan kerja (tapis di SQL) atau pindahkan ke proses lain.

Pool sambungan: SQLAlchemy lalai pool_size=5, max_overflow=10, pool_timeout=30. Jadi maksimum 15 sambungan serentak, sedangkan threadpool boleh ada kira-kira 40 benang. Bila banyak permintaan serentak, benang menunggu sambungan dan latency naik. Jangan ubah nombor ini tanpa mengukur dahulu. Postgres sendiri ada max_connections (lalai 100), jadi pool yang terlalu besar pun merugikan.

pg_stat_statements: sambungan Postgres yang merekod bilangan dan masa setiap query. Ia perlu didayakan melalui shared_preload_libraries. Kontena Postgres kita sekarang belum ada tetapan itu, dan kita tambah petang nanti.


Block 2: Background jobs dan Observability. Semua point masuk, guna Bahasa Manusia.

1. Kenapa Guna Background Jobs
Kerja lambat — contoh OCR, LLM calls, emails, reports — kalau buat di dalam request, ia pegang worker dan connection user sepanjang masa kerja tu.

User terpaksa tunggu — request terbuka lama, worker tersangkut.

Alternatif: endpoint simpan job, return 202 Accepted + job id, dan client poll status endpoint.

202 Accepted = "Aku dah terima, tapi belum siap."

Client tanya "job aku dah siap ke belum?" melalui endpoint status.

2. Bahagian-bahagian Sistem Background Job
Producer — endpoint kau yang terima request dan cipta job.

Queue — tempat job menunggu.

Worker — proses yang ambil job dan buat kerja.

Tempat simpan result — di mana hasil kerja disimpan untuk client ambil kemudian.

3. Delivery Guarantees
Kebanyakan sistem bagi at-least-once delivery — maksudnya job boleh berjalan lebih dari sekali.

Sebab: kalau worker crash atau timeout, job akan dihantar semula.

Kesan: handler mesti idempotent — jalan dua kali pun hasilnya mesti sama macam jalan sekali.

Cara buat idempotent:

Idempotency key — kunci unik untuk setiap job.

"Insert if not exists" — cuba insert, kalau dah ada, skip.

Status checks sebelum bertindak — semak dulu kerja tu dah dibuat ke belum sebelum buat lagi.

4. Retries
Guna exponential backoff dengan jitter — tunggu 1s, 2s, 4s dan campur random amount supaya tak semua retry berlaku serentak.

Ada max attempt count — had bilangan cubaan.

Lepas had, job masuk dead-letter queue — simpan job yang terus gagal supaya poison job tak loop selama-lamanya.

Poison job = job yang sentiasa gagal dan boleh mengganggu worker kalau diretry tanpa henti.

5. Postgres Sebagai Queue
Capstone kau claim verification attempts guna lease — ada claimed_at dan window 30 minit.

Pattern selamat untuk beberapa worker:

sql
SELECT id FROM jobs
WHERE status = 'queued'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
SKIP LOCKED — setiap worker akan skip row yang worker lain dah lock, jadi tak ada dua worker ambil job yang sama.

Ini cara Postgres jadi queue yang selamat tanpa sistem queue berasingan.

6. Kelemahan In-Process Thread Worker
Worker dalam bentuk thread dalam process app ada kelemahan:

Mati sekali dengan server — kalau server restart, worker hilang.
Tak ada retries.
Berkongsi GIL dengan request handling — kerja background boleh ganggu respons request user.
State hilang bila restart.
Lebih baik: worker process berasingan — dan verification_worker.py standalone kau dah tunjuk ke arah tu.

Worker juga perlu graceful shutdown:

Bila dapat SIGTERM — habiskan job semasa, kemudian baru exit.

Jangan mati tiba-tiba di tengah kerja — nanti job tergantung atau data separuh siap.

7. Outbound Calls
Sentiasa set timeout untuk panggilan keluar — jangan biar menunggu tanpa had.

Circuit breaker — hentikan panggilan ke service yang terus gagal, supaya kegagalan tak bertimbun (panggilan yang menunggu pun tak menambah beban).

Bila service tu pulih, baru buka semula.

8. Observability dalam Lima Baris
Logs: structured JSON dengan request id — bukan print().

Metrics: RED set — Rate (berapa banyak), Errors (berapa banyak gagal), Duration (berapa lama).

Traces: ikut satu request merentas semua service.

Request id dalam setiap baris log — supaya kau boleh reconstruct satu request dari hujung ke hujung.

Audit jumpa:

Tiada logging config.

Tiada request ids.

Tiada metrics.

Ini gap yang boleh kau betulkan dan tunjukkan — peluang untuk tingkatkan kualiti projek.

Ringkasan: Kerja lambat pergi background job dengan 202 Accepted + job id + polling status; sistem beri at-least-once jadi handler mesti idempotent; retry guna exponential backoff + jitter + max attempt + dead-letter queue; Postgres boleh jadi queue dengan FOR UPDATE SKIP LOCKED; thread worker dalam app lemah (mati bersama server, tak retry, kongsi GIL, hilang state) — lebih baik worker process berasingan dengan graceful shutdown (SIGTERM → habiskan job → exit); outbound call mesti ada timeout + circuit breaker; observability perlukan structured JSON logs dengan request id, metrics RED, dan traces — audit kau jumpa ketiga-tiganya masih tiada.

Block 1: Caching dan Rate Limiting. Semua point dimasukkan, guna Bahasa Manusia.

1. Kenapa Cache?
Cache bagi dua benda utama: kurangkan latency (respons lebih cepat) dan kurangkan beban database (database tak kena buat kerja sama berulang kali).

Setiap layer cache ada trade-off: kau tukar kesegaran data (freshness) untuk kelajuan (speed). Makin banyak kau cache, makin cepat — tapi makin besar risiko data basi.

2. Di Mana Cache Boleh Duduk
Cache ada di beberapa tempat:

Browser atau CDN — simpan response di sisi client/edge.

Dalam memori aplikasi — contoh dict/Map dalam process app.

Shared store macam Redis — satu cache yang dikongsi semua instance.

Cache dalam database sendiri — database pun ada buffer/page cache dalaman.

3. HTTP Caching
Kau dah nampak ni dalam tab Network browser.

304 response = conditional request.

Server hantar ETag — fingerprint response.

Browser hantar balik ETag dalam header If-None-Match.

Kalau takde perubahan, server jawab 304 — tanpa body (jimat bandwidth, browser guna salinan lama).

Cache-Control: max-age=60 — beritahu client: "Guna semula response ni selama 60 saat tanpa perlu tanya server langsung."

4. Cache-Aside (Pattern Paling Biasa)
Aliran dia:

Look in the cache — tengok cache dulu.

Hit — kalau ada, return terus (laju).

Miss — kalau takde, query database, simpan hasil dengan TTL, lepas tu return.

Ini pattern paling kerap guna sebab simple dan berkesan.

5. Pattern Lain
Write-through — tulis ke cache dan database serentak. Data kekal consistent, tapi setiap write kena sentuh dua tempat (lebih lambat sikit).

Write-behind — tulis ke cache dulu, database kemudian. Laju, tapi risiko data loss kalau cache rosak/hilang sebelum sempat sync ke database.

6. Bahagian Yang Susah (The Hard Parts)
a) Invalidation (Cara pastikan cache tak basi)
TTL = cara simple — data luput sendiri lepas tempoh masa.

Untuk data yang mesti betul cepat, delete key tu bila data berubah.

Prinsip: selalu tentukan — setakat mana data basi masih boleh diterima.

b) Cache Keys Mesti Ada Semua Input
/scholarships?q=x&limit=20 dan ?q=y perlu key berbeza — kalau sama, satu user boleh dapat hasil query user lain.

Data yang bergantung pada user mesti masuk user dalam key — kalau tak, user A boleh nampak data user B.

Ni bukan sekadar bug cache — ini bug authorization.

c) Stampede (Thundering Herd)
Masalah: satu key popular expire serentak, 500 request miss serentak, semua pukul database sekali gus.

Fix:

Lock — hanya satu request dibenarkan rebuild value; yang lain tunggu.
TTL dengan random jitter — supaya key-key tak luput pada masa sama.
Serve stale value sementara satu request refresh di belakang.
d) In-Process Cache dan Scaling
dict dalam memori app adalah per-instance — setiap instance ada cache sendiri.

Dua instance boleh bagi jawapan berbeza.

Restart = cache kosong.

Shared cache macam Redis kekalkan app stateless (rujuk 12-Factor #6 — Processes).

e) Ukur Hit Ratio
Cache dengan hit ratio 10% = tambah kompleksiti tanpa manfaat.

Kalau hit ratio rendah, cache tu tak membantu — patut buang atau baiki.

7. Apa Yang Jangan Di-Cache
Data yang mesti tepat — contoh: balances, permissions (kalau salah, boleh jadi masalah keselamatan/bisnes).

Apa-apa yang kau belum ukur sebagai lambat — jangan cache benda yang belum terbukti lambat. Ukur dulu, baru cache.

8. Untuk Capstone Kau
Senarai scholarship berubah hanya bila ada import atau verification run — jadi sesuai untuk caching.

Tapi baiki masalah sebenar dulu: /scholarships load semua row dan filter dalam Python.

Caching query yang teruk cuma sembunyikan masalah — dan masalah tu akan kembali setiap kali cache miss.

Jadi: betulkan query dulu (biar database yang filter — contoh WHERE + LIMIT + index), baru tambah cache.

9. Algoritma Rate Limiting
Algoritma	Cara kerja	Trade-off
Fixed Window	Kira per minit, reset di sempadan window	Simple, tapi benarkan burst 2x merentas sempadan
Sliding Window	Kira sepanjang N saat terakhir	Lebih smoot, tapi makan lebih banyak memori
Token Bucket	Bucket refill pada kadar tetap; setiap request ambil satu token	Benarkan burst terkawal — paling common
Leaky Bucket	Request drain pada kadar tetap	Output smoot, tolak burst
10. Limiter Untuk Capstone Kau
Limiter kau sekarang live dalam process memory.

Akibatnya:

Reset bila restart.

Setiap worker process ada counter sendiri.

Bila ada banyak worker, had sebenar = had × bilangan worker (contoh: 5/minit × 4 worker = 20/minit sebenar).

Fix: guna shared store (Redis) dengan operasi atomic:

INCR + EXPIRE, atau

Lua script — supaya request serentak tak boleh dua-dua lepas di bawah had.

11. Detail Lain
Return 429 dengan header Retry-After — beritahu client bila boleh cuba lagi.

Key untuk rate limit boleh jadi: IP, user, atau API key.

Di belakang proxy:

Semua request nampak datang dari IP proxy.

Untuk guna IP sebenar, kau kena percaya X-Forwarded-For.

Tapi attacker boleh fake header tu kalau kau percaya blindly.

--no-proxy-headers = default yang selamat — jangan percaya header proxy secara automatik.

Ringkasan: Caching = tukar freshness untuk speed; ada 4 tempat cache; pattern biasa cache-aside; bahagian susah = invalidation, cache key mesti ada semua input, stampede, in-process cache pecahkan scaling; ukur hit ratio; jangan cache data exact atau yang belum diukur. Rate limiting = pilih algoritma ikut trade-off; limiter kau kena pindah ke shared store; sentiasa 429 + Retry-After; jangan percaya X-Forwarded-For secara buta.

# Block 1: API Design Patterns — Penjelasan Penuh

## 1. Pagination (Penomboran Halaman)

Bila API pulangkan senarai panjang (contoh: 10,000 produk), kita tak boleh hantar semua sekali gus. Kita pecahkan kepada "halaman" (pages). Ada dua cara utama:

### a) Offset Pagination — Mudah tapi ada masalah

Cara biasa: `?page=1&limit=20`, atau `?offset=0&limit=20`.

**Cara ia berfungsi:** Server ambil 20 baris, langkau (skip) `offset` baris pertama.

**Masalahnya:**
- `OFFSET 100000` bermaksud database **baca 100,000 baris dan buang** sebelum sampai ke baris yang kita nak. Itu membazir dan jadi makin perlahan bila halaman makin dalam.
- Kalau data berubah antara dua request (contoh: ada item baru ditambah atau dipadam), item boleh **tertinggal** atau **berulang** antara halaman. Sebab offset cuma kira "langkau N baris", bukan "sambung dari mana aku berhenti".

### b) Keyset Pagination — Cepat tapi tak boleh "lompat"

Guna "kunci" (key) dari baris terakhir yang kita nampak:

```sql
WHERE (created_at, id) < (:last_created, :last_id)
ORDER BY created_at DESC, id DESC
LIMIT 20
```

**Cara ia berfungsi:** Instead of "langkau 100,000 baris", kita cakap "beri aku baris selepas baris terakhir yang aku nampak". Database guna index untuk terus lompat ke situ — **tak perlu baca dan buang baris**.

**Kelebihan:** Kekal laju walaupun jadual ada berjuta baris.

**Kelemahan:** Tak boleh lompat ke "page 50" terus — kena ikut urutan. Sebab kunci bergantung pada baris terakhir, jadi awak kena tahu baris terakhir halaman 49 dulu.

### c) Total Count — Mahal, guna bila perlu

Untuk tunjuk "Page 1 of 234", awak perlu tahu jumlah keseluruhan. Itu perlukan query `COUNT(*)` yang **mahal** pada jadual besar (database kena kira semua baris).

**Nasihat:** Hantar `total` hanya kalau client memang perlukan. Kalau tak, jangan buat.

### d) Dua Peraturan Wajib

- **Sentiasa hadkan `limit`** — jangan bagi client minta 1,000,000 baris sekali gus. Cap pada nilai munasabah (contoh: max 100).
- **Sentiasa guna susunan stabil dengan tiebreaker unik** — contoh `ORDER BY created_at DESC, id DESC`. Kenapa perlu `id`? Sebab `created_at` boleh sama (dua rekod dibuat pada milisaat sama). Tanpa tiebreaker, database boleh pulangkan susunan berbeza antara halaman → **halaman bertindih** (item sama muncul dua kali, atau item hilang).

---

## 2. Filtering dan Sorting

### Sorting — Guna Whitelist

Client boleh minta `?sort=created_at&order=desc`. Tapi **jangan sekali-kali** masukkan nilai mentah dari client terus ke `ORDER BY`:

```sql
-- BAHAYA! Jangan buat ni:
ORDER BY {user_input}
```

Sebabnya:
- **SQL injection** — client boleh masukkan kod SQL jahat.
- **Prestasi** — client boleh sort pada kolum yang tak ada index, jadi query jadi perlahan.

**Cara betul:** Ada senarai putih (whitelist) kolum yang dibenarkan. Kalau client minta kolum lain, tolak.

```python
ALLOWED_SORT = {"created_at", "name", "price"}
if sort not in ALLOWED_SORT:
    return 400
```

Whitelist juga secara automatik menghalang sorting pada kolum tanpa index.

### Filtering — Validate dengan Schema

Setiap filter (contoh `?status=active&min_price=100`) kena disahkan dengan **schema** (dalam capstone awak: Pydantic). Kalau ada nilai tak dikenali atau salah format, **tolak dengan 400 atau 422**.

Kenapa? Sebab:
- Elak query pelik yang boleh sebabkan ralat atau perlahan.
- Beri mesej ralat yang jelas kepada client.
- Konsisten — semua endpoint guna peraturan sama.

---

## 3. Idempotency Keys (Untuk POST yang Tak Boleh Berlaku Dua Kali)

**Masalah:** Bayangkan client hantar POST untuk buat pembayaran. Response hilang sebab timeout. Client tak tahu sama ada pembayaran berjaya atau tidak. Jadi client **retry** — dan sekarang pembayaran berlaku **dua kali**. Teruk!

**Penyelesaian:** Client hantar header `Idempotency-Key: <uuid>` bersama request. Kalau response hilang, client retry dengan **key yang sama**.

**Cara server berfungsi:**

1. Server simpan: key, hash body request, dan response.
2. Kalau request datang lagi dengan **key sama + body sama** → server pulangkan **response yang disimpan** tanpa buat kerja lagi. (Pembayaran tak berlaku dua kali.)
3. Kalau request datang dengan **key sama tapi body berbeza** → server pulangkan **409 atau 422** (konflik). Sebab client mungkin tersilap guna key untuk request lain.

**Asal:** Stripe yang popularize pattern ni. Ia penting untuk:
- **Pembayaran** — jangan cas customer dua kali.
- **Pesanan (orders)** — jangan buat order berganda.
- **Apa-apa POST** di mana timeout buat client retry.

---

## 4. Optimistic Concurrency (Capstone Awak Dah Guna Ni)

**Masalah:** Dua tab edit profile yang sama. Tab A simpan dulu. Tab B simpan kemudian — dan **menimpa (overwrite)** perubahan Tab A tanpa sedar. Data hilang senyap-senyap.

**Cara optimistic:** Setiap rekod ada kolum `version`. Client hantar `If-Match: <version>` bersama update.

- Tab A update dengan version `5` → berjaya, version jadi `6`.
- Tab B update dengan version `5` → server nampak version dah `6`, **mismatch** → pulangkan **412 atau 409**.

Tab B tahu ada konflik, dan boleh muat semula data terkini.

**Banding dengan pessimistic locking:** `SELECT ... FOR UPDATE` — kunci baris supaya penulis lain kena tunggu. Ini **block** penulis lain.

**Bila guna yang mana:**
- **Optimistic** — bila konflik **jarang** (kebanyakan aplikasi web). Tiada blocking, lebih laju.
- **Pessimistic** — bila konflik **kerap** (contoh: sistem tempahan tiket). Blocking berbaloi untuk elak retry berulang.

---

## 5. Versioning (Pengurusan Versi API)

**Apa yang selamat:** **Tambah** field baru — biasanya selamat, client lama abaikan field yang tak dikenali.

**Apa yang pecahkan client:**
- **Buang** field
- **Tukar nama** field
- **Tukar jenis** (contoh: string → integer)

**Dua pilihan utama:**

1. **URL versioning** — `/v1/products`, `/v2/products`. Mudah nampak, senang faham.
2. **Header versioning** — `Accept: application/vnd.api.v2+json`. URL lebih bersih, tapi **senang terlepas pandang** (client mungkin tak sedar versi berubah).

**Amalan terbaik:**
- Jalankan **dua versi serentak** untuk tempoh peralihan.
- Beri client **notis deprecation** (contoh: "v1 akan ditutup pada 1 Jan 2027").

---

## 6. Errors (Ralat)

**Satu bentuk konsisten** untuk semua ralat. Contoh yang vault awak dah guna:

```json
{
  "error": {
    "code": "PROFILE_NOT_FOUND",
    "message": "Profile with id 123 does not exist",
    "details": { "id": 123 }
  }
}
```

**Kenapa bentuk konsisten penting:**
- **`code`** — machine-readable, client boleh buat keputusan berdasarkan kod (contoh: retry kalau `RATE_LIMITED`).
- **`message`** — human-readable, untuk pembangun faham apa jadi.
- **`details`** — maklumat tambahan (field mana yang salah, dsb.).

**Peraturan keras:** **Jangan sekali-kali** bocorkan:
- **Stack traces** — dedahkan struktur kod, fail, baris.
- **Teks SQL** — dedahkan schema database, boleh bantu penyerang.

Maklumat tu untuk log dalaman sahaja, bukan untuk client.

---

## 7. Long-Running Work (Kerja Yang Ambil Masa Lama)

Kalau request ambil masa lama (contoh: generate laporan besar, proses video), jangan buat client tunggu.

**Pattern:** Server pulangkan **202 Accepted** serta-merta, bersama **status URL**:

```json
{
  "status": "processing",
  "status_url": "/jobs/abc123/status"
}
```

Client kemudian **poll** status URL tu sampai siap. (Ini topik Day 9 dalam kursus awak.)

**Kenapa 202?** Sebab 200 bermaksud "dah siap, ini hasilnya". 202 bermaksud "aku terima, tapi belum siap — pergi semak status".

---

## 8. Gateway dan BFF (Backend for Frontend)

### API Gateway

Satu "pintu masuk" di depan semua servis. Dia handle **shared concerns** yang sama untuk semua servis:
- **Auth** — sahkan token sekali di gateway, bukan di setiap servis.
- **Rate limiting** — hadkan berapa banyak request client boleh buat.
- **Routing** — hantar request ke servis yang betul (`/users` → user service, `/orders` → order service).

**Faedah:** Servis individu tak perlu ulang logik yang sama. Satu tempat untuk urus auth, rate limit, dsb.

### BFF (Backend for Frontend)

API **nipis** yang dibentuk khas untuk **satu client** (contoh: satu BFF untuk app mobile, satu lagi untuk web).

**Masalah yang dia selesaikan:** Tanpa BFF, frontend mungkin perlu buat **5 panggilan** berasingan untuk bina satu skrin (profil + pesanan + notifikasi + ...). Dengan BFF, frontend buat **satu panggilan**, dan BFF yang gabungkan semua data dari servis belakang.

**Faedah:** Frontend lebih ringkas, kurang round-trip, payload dibentuk tepat untuk keperluan skrin tu.

---

## Ringkasan Pantas

| Topik | Inti Pati |
|-------|-----------|
| **Offset pagination** | Mudah, tapi perlahan bila offset besar & boleh skip/ulang item |
| **Keyset pagination** | Laju walaupun jadual besar, tapi tak boleh lompat halaman |
| **Total count** | Mahal (`COUNT(*)`) — hantar hanya bila perlu |
| **Limit + stable sort** | Wajib: cap limit, guna tiebreaker `id` |
| **Sorting** | Whitelist kolum sahaja — elak SQL injection & sort pada kolum tanpa index |
| **Filtering** | Validate dengan schema, tolak nilai salah dengan 400/422 |
| **Idempotency key** | POST selamat dari retry berganda — simpan key + hash body + response |
| **Optimistic concurrency** | `If-Match` + version column — elak overwrite senyap |
| **Versioning** | Tambah field selamat; buang/tukar nama/tukar jenis pecahkan client |
| **Errors** | Bentuk konsisten `{code, message, details}`; jangan bocor stack trace/SQL |
| **Long-running** | 202 Accepted + status URL |
| **Gateway** | Auth, rate limiting, routing di satu tempat |
| **BFF** | Satu API nipis untuk satu client — frontend buat 1 panggilan, bukan 5 |

Block 2: FastAPI dan SQLAlchemy untuk Prestasi
1. Dependency Injection dan Sessions
python
def get_session():
    with SessionLocal() as session:
        yield session   # rolled back and closed when the request ends

@router.get("/scholarships")
def list_items(session: Session = Depends(get_session)): ...
Satu session per request. Session bukan thread-safe — jadi jangan sekali-kali share satu session antara requests atau threads.

Cara ia berfungsi: Depends(get_session) panggil fungsi get_session untuk setiap request. Fungsi tu yield session, dan bila request tamat (block with selesai), session di-rollback dan close secara automatik. Jadi setiap request dapat session sendiri — tiada sharing, tiada isu thread safety.

Kenapa penting: Kalau dua request guna session sama serentak, state session boleh bercampur — data dari request A boleh terbawa ke request B, atau session boleh rosak. Ini bug yang susah nak debug.

2. Pydantic di Tepi (Edges)
Validate input dengan model, dan guna response_model pada output.

python
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    # password_hash TIDAK ada dalam model ni
Kenapa response_model penting:

Ia filter response — jadi field dalaman macam password_hash tak boleh leak, walaupun database row ada field tu.

Contoh: database row ada password_hash, tapi response_model cuma ada id, name, email → password_hash tak akan dihantar ke client, walaupun awak lupa nak exclude dia secara manual.

Prestasi Pydantic v2:

Pydantic v2 validate dalam compiled code (lebih laju dari v1)

Tapi — serialize huge lists of objects masih kos CPU

Nasihat: Jangan return 20,000 rows semata-mata nak nampak "complete". Ia makan CPU untuk serialize, dan client pun tak perlu semua tu sekali gus. Guna pagination.

3. Push Work ke SQL
Penemuan terbesar audit awak: /scholarships load semua rows dan filter dalam Python. Ini salah — kerja tu patut dibuat dalam SQL.

Cara betul:

python
from sqlalchemy import select, func

stmt = select(ScholarshipRow)
if q:
    stmt = stmt.where(ScholarshipRow.name.ilike(f"%{q}%"))

total = session.scalar(select(func.count()).select_from(stmt.subquery()))
rows = session.scalars(
    stmt.order_by(ScholarshipRow.name, ScholarshipRow.id).limit(limit).offset(offset)
).all()
Apa yang berlaku:

Filter dalam SQL — stmt.where(ScholarshipRow.name.ilike(f"%{q}%")) — database yang filter, bukan Python. Database lebih laju untuk ni sebab ia guna index (kalau ada) dan tak perlu hantar semua rows ke Python.

Count dalam SQL — select(func.count()).select_from(stmt.subquery()) — kira total dalam database, bukan len(rows) dalam Python.

Pagination dalam SQL — .limit(limit).offset(offset) — database hantar hanya rows yang perlu.

Susunan stabil — .order_by(ScholarshipRow.name, ScholarshipRow.id) — name mungkin sama, jadi id sebagai tiebreaker untuk susunan stabil (elak rows bertindih antara halaman).

Dua Detail Penting
Detail 1: ILIKE '%text%' tak boleh guna B-tree index biasa

Sebab ada leading % — database tak boleh guna B-tree index untuk cari "contains" (B-tree sesuai untuk prefix match macam LIKE 'abc%', bukan LIKE '%abc%').

Untuk fast substring search: Awak perlu pg_trgm GIN index (PostgreSQL trigram index). Ia pecahkan string kepada trigram (3-char chunks) dan index tu — jadi ILIKE '%text%' boleh guna index.

sql
CREATE EXTENSION pg_trgm;
CREATE INDEX idx_scholarship_name_trgm ON scholarships USING GIN (name gin_trgm_ops);
Detail 2: Data awak adalah JSONB

GIN index pada JSONB — serve operators macam @> (contains). Contoh: data @> '{"status": "active"}'

Kalau awak filter dengan data->>'field' = 'x' — awak perlu expression index pada expression tu:

sql
CREATE INDEX idx_data_field ON scholarships ((data->>'field'));
Nasihat: Check which one your queries use sebelum tambah index. Jangan tambah index yang tak akan digunakan — ia makan ruang dan perlambat writes.

4. Fixing N+1 untuk Counts (Kes list_runs)
Masalah N+1: Awak ada senarai runs, dan untuk setiap run awak nak kira berapa attempts. Kalau awak buat:

python
for run in runs:
    count = session.query(Attempt).filter(Attempt.run_id == run.id).count()
Itu 1 query untuk runs + N query untuk counts = N+1 queries. Kalau ada 100 runs → 101 queries. Lambat.

Penyelesaian — satu query:

python
counts = dict(
    session.execute(
        select(Attempt.run_id, func.count())
        .where(Attempt.run_id.in_(run_ids))
        .group_by(Attempt.run_id)
    ).all()
)
Cara ia berfungsi:

select(Attempt.run_id, func.count()) — pilih run_id dan kiraan

.where(Attempt.run_id.in_(run_ids)) — hanya untuk runs yang kita perlukan (satu IN query)

.group_by(Attempt.run_id) — kumpulkan ikut run_id

Hasil: [(run_id, count), ...] → tukar jadi dict untuk lookup cepat

Satu query instead of one per run. Untuk 100 runs → 2 queries (1 untuk runs, 1 untuk counts) instead of 101.

Relationship Loading Strategies
Kalau model awak define relationships:

selectinload(Run.attempts) — load children dengan satu extra IN query. Bagus untuk one-to-many (satu run ada banyak attempts).

python
runs = session.scalars(
    select(Run).options(selectinload(Run.attempts))
).all()
joinedload — guna JOIN. Bagus untuk many-to-one (banyak attempts belong to satu run).

python
attempts = session.scalars(
    select(Attempt).options(joinedload(Attempt.run))
).all()
load_only(...) — fetch hanya columns yang awak perlu. Kalau awak cuma perlu id dan name, jangan fetch semua columns (terutama kalau ada column besar macam JSONB atau text panjang).

python
session.scalars(
    select(Run).options(load_only(Run.id, Run.name))
).all()
Bila guna yang mana:

One-to-many → selectinload (2 queries: parent + children)

Many-to-one → joinedload (1 query dengan JOIN)

Perlu subset columns → load_only

5. Transactions dan Bulk Writes
Commit Sekali Per Unit of Work
Jangan commit sekali per row — commit sekali per unit of work (satu logical operation).

Kenapa: Setiap commit() adalah disk flush — ia mahal. Kalau awak commit 1000 rows satu-satu, itu 1000 disk flushes. Kalau commit sekali selepas semua → 1 disk flush.

Tapi — kes create_run awak: Kod awak commit per row by design — komen dalam kod kata partial progress should persist. Maksudnya kalau proses rosak separuh jalan, progress yang dah siap kekal dalam database. Ini design choice yang sah — tapi awak kena faham kosnya: setiap commit adalah disk flush.

Nasihat: Untuk banyak inserts — guna bulk insert (satu statement dengan banyak rows) instead of loop.

python
# Buruk — loop, satu commit per row
for item in items:
    session.add(Item(**item))
    session.commit()

# Baik — bulk insert, satu commit
session.bulk_insert_mappings(Item, items)
session.commit()

# Atau guna Core insert
session.execute(insert(Item), items)
session.commit()
Advisory Lock untuk Ingestion
Ingestion awak guna pg_advisory_xact_lock — ini application-level lock yang released at transaction end.

Cara ia berfungsi:

sql
SELECT pg_advisory_xact_lock(12345);  -- acquire lock
-- ... do ingestion work ...
-- COMMIT or ROLLBACK → lock released automatically
Kenapa guna: Ia stops two imports running at once. Kalau dua proses cuba import serentak, satu akan tunggu sampai yang lain selesai (transaction commit/rollback).

Kenapa xact_lock (transaction-level) dan bukan session-level: pg_advisory_xact_lock automatik release bila transaction tamat — jadi awak tak perlu manually unlock. Kalau proses crash, lock tetap release (sebab transaction rollback). Ini lebih selamat dari session-level lock yang boleh "leak" kalau proses crash.

6. Finding the Slow Part
Time Endpoints dengan Middleware
Middleware kecil yang log duration dan request id untuk setiap request:

python
@app.middleware("http")
async def log_duration(request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start
    logger.info(f"req_id={request.state.req_id} path={request.url.path} duration={duration:.3f}s")
    return response
Kenapa request id: Kalau ada banyak requests serentak, request id bagi awak cara korek log untuk request tertentu. Tanpa ia, log bercampur.

echo=True pada Engine
Set echo=True pada engine dalam test run — awak akan nampak setiap SQL statement yang dihantar:

python
engine = create_engine(DATABASE_URL, echo=True)
Kegunaan: Count SQL statements per request. Kalau satu endpoint hantar 50 queries untuk satu request — awak nampak dan tahu ada masalah N+1.

Amaran: Jangan leave echo=True dalam production — ia banyak log dan perlahan.

pg_stat_statements
Later (bila dah ada traffic) — pg_stat_statements bagi query counts dan times in aggregate.

sql
CREATE EXTENSION pg_stat_statements;

SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
Kegunaan: Tunjuk query mana paling banyak makan masa secara keseluruhan — bukan satu request, tapi aggregate seluruh aplikasi. Bagus untuk cari slow queries yang awak tak perasan.

cProfile untuk CPU-Bound Python
Untuk CPU-bound Python — cProfile tunjuk function mana yang burn masa:

python
import cProfile
cProfile.run('my_function()')
Kegunaan: Kalau endpoint awak lambat bukan sebab SQL, tapi sebab Python code (contoh: loop besar, sorting dalam Python, serialization) — cProfile tunjuk function mana yang makan masa.

Measure Before Changing Code
Prinsip penting: Measure before changing code. Jangan optimize based on intuition — intuition awak tak reliable (macam kita belajar dalam video "Measure, Don't Guess"). Profile dulu, baru optimize.

7. Recap: def vs async def
Blocking calls — sync SQLAlchemy, heavy CPU — belong in plain def endpoints (threadpool) atau dalam run_in_threadpool.

Kenapa?
async def endpoint berjalan dalam event loop — satu thread. Kalau awak buat blocking call (contoh: session.execute() sync SQLAlchemy) dalam async def, awak block seluruh event loop — semua request lain terhenti sampai call tu siap.

def endpoint (biasa) — FastAPI jalankan dalam threadpool (thread berasingan). Jadi blocking call tak block event loop — request lain boleh terus jalan.

run_in_threadpool — kalau awak perlu async def (contoh: sebab ada await lain) tapi juga perlu buat blocking call:

python
from fastapi.concurrency import run_in_threadpool

@router.get("/items")
async def list_items():
    # blocking call — jalankan dalam threadpool
    result = await run_in_threadpool(session.execute, stmt)
    return result
Check Sebelum Optimize
Check how matching.py dan chat.py are declared sebelum optimize apa-apa:

Kalau async def tapi guna sync SQLAlchemy → blocking event loop — ini masalah prestasi besar

Kalau def → FastAPI handle dalam threadpool — okay untuk sync SQLAlchemy

Nasihat: Fix declaration dulu sebelum optimize benda lain. Kalau endpoint async def tapi buat blocking calls, ia lebih lambat dari def endpoint biasa — dan semua optimization lain takkan nampak kesan sebab bottleneck utama adalah event loop yang blocked.

Block 1: PostgreSQL Transactions, Locks, dan Connections
1. MVCC — Cara Postgres Elak Kebanyakan Blocking
MVCC = Multi-Version Concurrency Control.

Prinsip utama:

Readers tak block writers

Writers tak block readers

Cara ia berfungsi: Bila UPDATE dibuat, Postgres cipta versi baru baris tu — bukan ubah baris asal. Versi lama kekal sampai VACUUM buang dia.

Kelebihan: Reader yang sedang baca versi lama tak perlu tunggu writer siap. Writer yang tengah update tak block reader. Kedua-dua boleh jalan serentak.

Masalah: Long-Running Transaction → Table Bloat
Transaksi yang kekal terbuka lama menghalang VACUUM dari buang versi lama. Sebabnya: VACUUM tak boleh buang versi lama kalau masih ada transaksi yang mungkin perlu baca versi tu (snapshot lama).

Akibatnya: Versi lama menimbun → table bloat (jadual membesar tanpa perlu).

Culprit klasik: Connection dalam state idle in transaction — maksudnya: transaction dah mula (BEGIN), tapi tak ada apa-apa happening — connection tu terbuka dan menahan cleanup.

Bahaya tambahan: Connection idle in transaction juga boleh hold locks — sebab lock yang diambil dalam transaction tak release sampai transaction tamat.

Settings Yang Lindungi Awak
Tiga timeout yang penting:

Setting	Fungsi
statement_timeout	Had masa satu statement boleh jalan. Kalau lebih — statement abort. Elak query yang terlalu lama.
lock_timeout	Had masa tunggu lock. Kalau lock tak dapat dalam masa tu — abort. Elak tunggu selamanya.
idle_in_transaction_session_timeout	Had masa connection boleh idle dalam transaction. Kalau lebih — connection diputus. Ini penyelamat dari idle in transaction yang menyebabkan bloat.
Nasihat: Set ketiga-tiga dalam production. Ia pertahanan berlapis terhadap masalah yang biasa berlaku.

2. Isolation Levels
Postgres default: READ COMMITTED.

Jadual Isolation Levels
Level	Apa awak nampak	Nota
READ COMMITTED	Setiap statement nampak data yang committed sebelum statement tu mula	Default. Query sama dua kali dalam satu transaction boleh bagi hasil berbeza
REPEATABLE READ	Satu snapshot untuk seluruh transaction	Dalam Postgres, ini juga cegah phantom reads. Awak mungkin dapat serialization failure (40001) dan kena retry
SERIALIZABLE	Berkelakuan macam transaction jalan satu-satu	Juga raise 40001 bila conflict — jadi kod awak kena retry
Nota penting: Postgres tak pernah benarkan dirty reads — jadi READ UNCOMMITTED berkelakuan sama macam READ COMMITTED.

Maksud Setiap Level
READ COMMITTED:

Setiap statement dapat snapshot baru

Query sama dua kali → boleh dapat hasil berbeza (kalau ada transaction lain commit antara dua query tu)

Contoh: Query 1 nampak 5 rows. Transaction lain insert 1 row dan commit. Query 2 (dalam transaction sama) nampak 6 rows.

Ini default — sesuai untuk kebanyakan aplikasi

REPEATABLE READ:

Satu snapshot untuk seluruh transaction

Query sama dua kali → hasil sama (snapshot sama)

Dalam Postgres, ini juga cegah phantom reads (baris baru yang muncul)

Tapi: Boleh dapat serialization failure (40001) — kalau Postgres detect conflict, ia abort satu transaction. Kod awak kena retry.

Error code 40001 = serialization_failure

SERIALIZABLE:

Berkelakuan macam transaction jalan satu-satu (walaupun sebenarnya concurrent)

Paling ketat — cegah semua anomaly

Juga raise 40001 bila conflict — kena retry

Kos: Lebih banyak retry, lebih banyak abort

Kesimpulan: Kalau awak guna REPEATABLE READ atau SERIALIZABLE, kod awak mesti handle 40001 — retry transaction. Tanpa retry, aplikasi akan fail bila conflict berlaku.

3. Anomalies — Yang Perlu Awak Namakan Dalam Interview
Lost Update
Senario:

Request A baca nilai value = 5

Request B baca nilai value = 5

Request A tambah 1 → tulis value = 6

Request B tambah 1 → tulis value = 6 (overwrite A punya!)

Hasil: Dua increment, tapi nilai akhir 6 (sepatutnya 7). Satu increment hilang — sebab kedua-dua baca nilai lama yang sama.

Kenapa berlaku: Kedua-dua transaction baca dulu, kemudian tulis — dan tiada lock antara baca dan tulis. Transaction B tak nampak yang A dah ubah nilai tu.

Write Skew
Senario:

Transaction A baca data (contoh: doktor A on-call, doktor B on-call)

Transaction B baca data yang sama (doktor A on-call, doktor B on-call)

Transaction A tulis — doktor A off call (sebab dia nampak doktor B masih on-call)

Transaction B tulis — doktor B off call (sebab dia nampak doktor A masih on-call)

Hasil: Kedua-dua doktor off call — peraturan dilanggar (perlu sekurang-kurangnya satu on-call).

Kenapa unik: Setiap transaction secara individu tak langgar peraturan — masing-masing nampak yang lain masih on-call. Tapi bersama-sama, diaorang langgar peraturan.

Perbezaan dengan lost update: Lost update = data hilang (satu tulisan overwrite yang lain). Write skew = peraturan dilanggar (kedua-dua tulisan berjaya, tapi hasilnya melanggar invariant).

Cara fix: Guna SERIALIZABLE isolation, atau materialize conflict (contoh: lock baris yang sama, atau guna constraint).

4. Fixing Lost Update — Tiga Cara
Cara 1: Atomic Update
sql
UPDATE counters SET value = value + 1 WHERE id = 1;
Cara ia berfungsi: Database buat baca dan tulis dalam satu langkah — atomik. Tiada gap antara baca dan tulis. Jadi dua request serentak tak boleh baca nilai lama yang sama.

Kelebihan: Simple, paling laju, tiada retry perlu.

Bila guna: Bila operasi boleh dinyatakan sebagai satu SQL statement (contoh: increment, decrement, set ke nilai baru berdasarkan nilai lama).

Cara 2: Pessimistic Lock
sql
SELECT value FROM counters WHERE id = 1 FOR UPDATE;
Cara ia berfungsi: FOR UPDATE lock baris tu. Writer lain kena tunggu sampai transaction awak tamat (commit/rollback). Jadi tiada dua transaction boleh baca nilai sama serentak.

Kelebihan: Simple untuk faham, cegah conflict sepenuhnya.

Kekurangan: Blocking — writer lain tunggu. Kalau transaction lama, orang lain tersekat. Deadlock possible kalau lock order tak konsisten.

Bila guna: Bila conflict kerap dan blocking acceptable (contoh: sistem tempahan tiket).

Cara 3: Optimistic (Version Column)
sql
UPDATE profiles SET data = :data, version = version + 1
WHERE id = :id AND version = :expected_version;
Cara ia berfungsi:

Baca baris bersama version (contoh: version = 5)

Update dengan syarat version = 5

Kalau 0 rows updated → bermakna orang lain dah ubah (version dah jadi 6) → retry (baca semula, cuba lagi)

Kelebihan: Tiada blocking — writer lain tak tunggu. Bagus bila conflict jarang.

Kekurangan: Kena retry bila conflict. Kalau conflict kerap, banyak retry = membazir.

Bila guna: Bila conflict jarang (kebanyakan aplikasi web).

Capstone awak: Profile update dah guna option 3 melalui If-Match header. Ini pattern optimistic concurrency — client hantar version yang dia nampak, server check sama ada version masih sama. Kalau tak — 412 Precondition Failed atau 409 Conflict.

5. Check-Then-Insert — Race Condition
Kod Yang Racy
python
# racy: two concurrent requests can both pass the check
if not session.scalar(select(Account).where(Account.email == email)):
    session.add(Account(email=email, ...))
    session.commit()
Kenapa racy:

Request A check — email belum wujud → lulus

Request B check — email belum wujud → lulus (sebab A belum commit)

Request A insert — berjaya

Request B insert — juga berjaya (kalau tiada constraint)

Hasil: Dua account dengan email sama — data corrupt.

Masalah: Check dan insert adalah dua operasi berasingan — ada gap antara diaorang. Dua request boleh dua-dua lulus check sebelum mana-mana commit.

Fix: Biar Database Enforce
Pilihan 1: UNIQUE constraint + catch IntegrityError

python
try:
    session.add(Account(email=email, ...))
    session.commit()
except IntegrityError:
    session.rollback()
    # handle duplicate — email dah wujud
Cara ia berfungsi: Database enforce uniqueness secara atomik. Kalau dua request cuba insert email sama serentak — satu berjaya, satu dapat IntegrityError. Tiada race.

Kelebihan: Database yang jaga — tak boleh race. Paling reliable.

Pilihan 2: Upsert

sql
INSERT INTO link_reports (...) VALUES (...)
ON CONFLICT (scholarship_id, reporter) DO UPDATE SET note = EXCLUDED.note;
Cara ia berfungsi: INSERT ... ON CONFLICT — kalau conflict dengan unique constraint, update instead of fail. Atomik — tiada gap.

Kelebihan: Satu statement — handle insert dan update sekali gus. Tiada race.

Audit Awak: Link Reports "Deduped by Reporter"
Audit kata: Link reports "deduped by reporter".

Soalan: Dedupe tu dibuat dengan unique constraint atau dengan read first?

Unique constraint → selamat (database enforce)

Read first (check dulu, kemudian insert) → ada race (macam contoh di atas)

Nasihat: Check kod awak. Kalau dedupe dibuat dengan read first — tukar ke unique constraint. Ini bug yang boleh cause duplicate data dalam production.

6. Deadlocks
Apa Itu Deadlock
Senario:

Transaction A lock row 1, kemudian nak lock row 2

Transaction B lock row 2, kemudian nak lock row 1

Hasil: A tunggu B release row 2. B tunggu A release row 1. Kedua-dua tunggu selamanya — deadlock.

Cara Postgres Handle
Postgres detect deadlock selepas deadlock_timeout (default 1 saat). Ia abort satu transaction (biasanya yang muda) — bagi yang lain teruskan.

Error code: 40P01 (deadlock_detected).

Kod awak kena retry — sebab transaction yang abort tu boleh berjaya kalau cuba lagi.

Prevention
1. Lock dalam urutan konsisten

Selalu lock dalam urutan sama — contoh: sorted by id.

python
# Betul — lock dalam urutan id
rows = session.scalars(
    select(Row).where(Row.id.in_([1, 2])).order_by(Row.id).with_for_update()
).all()

# Salah — lock dalam urutan berbeza antara transaction
# Transaction A: lock row 1, kemudian row 2
# Transaction B: lock row 2, kemudian row 1
# → deadlock!
2. Keep transactions short

Transaction pendek = kurang masa untuk lock dipegang = kurang peluang untuk deadlock.

3. Retry on abort

Bila dapat deadlock error (40P01) — retry transaction. Postgres dah abort satu, jadi retry biasanya berjaya.

7. Job Queue Claim — FOR UPDATE SKIP LOCKED
Cara Ia Berfungsi
FOR UPDATE SKIP LOCKED — lock baris, tapi skip baris yang dah dilock oleh transaction lain.

sql
SELECT * FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;
Cara ia berfungsi:

Worker A lock job 1 (dengan FOR UPDATE)

Worker B cuba lock job 1 → dah dilock → skip → lock job 2

Worker C cuba lock job 1 → skip → job 2 → skip → lock job 3

Hasil: Beberapa worker boleh ambil job berbeza serentak — tiada blocking, tiada duplicate claim.

Kelebihan: Efficient — worker tak tunggu. Scalable — tambah worker = tambah throughput.

Lease Column — Alternatif
Verification worker awak guna lease column (claimed_at) instead of FOR UPDATE SKIP LOCKED.

Cara lease berfungsi:

Worker claim job — set claimed_at = NOW()

Worker proses job

Kalau worker crash — claimed_at expired (contoh: selepas 5 minit)

Worker lain boleh claim job tu (sebab lease dah expired)

Perbandingan: Lease vs Lock
Aspek	FOR UPDATE SKIP LOCKED	Lease (claimed_at)
Bila release	Bila connection mati (transaction tamat)	Bila lease expired (masa tamat)
Worker crash	Lock release — job boleh diambil worker lain segera	Lease expired — job boleh diambil selepas masa
Long-running job	Lock dipegang sepanjang job — worker lain tak boleh ambil	Lease perlu renew — kalau tak, worker lain boleh ambil (duplicate!)
Complexity	Simple — database handle	Perlu renew lease untuk job panjang
Use case	Job pendek (cepat siap)	Job panjang (perlu masa)
Kesimpulan:

Lease survive worker crash — sebab ia expired (masa tamat), bukan bergantung pada connection.

Lock release bila connection mati — segera, tapi kalau worker hang (bukan crash), lock kekal sampai connection timeout.

Nasihat: Untuk job pendek — FOR UPDATE SKIP LOCKED lebih simple. Untuk job panjang — lease lebih sesuai (tapi kena renew).

8. Connections
Postgres: Satu Process Per Connection
Postgres runs one process per connection. Ini mahal — setiap connection = satu process OS = memory + CPU overhead.

max_connections adalah hard ceiling — had maksimum connection. Default biasanya 100.

Masalah: Kalau awak ada banyak workers dan setiap worker ada connection pool — awak boleh habiskan max_connections cepat.

Budget Math
Formula:

text
workers × (pool_size + max_overflow) < max_connections - reserve
Contoh dengan SQLAlchemy defaults:

4 workers

pool_size = 5 (default)

max_overflow = 10 (default)

Total: 4 × (5 + 10) = 60 connections

Dengan max_connections = 100:

60 connections untuk workers

40 untuk admin tools, migrations, monitoring, dll.

Tapi: Kalau awak tambah 2 workers lagi → 6 × 15 = 90 — dekat sangat dengan had. Risiko habiskan connection.

Nasihat: Kira budget sebelum tambah workers. Reserve connection untuk admin tools (contoh: 10–20 connections).

PgBouncer — Connection Pooler
Masalah: Postgres mahal untuk connections. Kalau awak ada banyak app instances (contoh: 10 workers), setiap satu perlu connection — cepat habis max_connections.

Penyelesaian: PgBouncer — connection pooler yang duduk di depan Postgres.

Cara ia berfungsi:

Banyak app connections (contoh: 100) → PgBouncer → few database connections (contoh: 20)

App connect ke PgBouncer (bukan terus ke Postgres)

PgBouncer share few database connections antara many app connections

Kelebihan: Banyak app connections boleh share few database connections — jimat process Postgres.

Transaction Pooling Mode — Trade-off
PgBouncer ada beberapa mode. Transaction pooling adalah paling efficient — tapi ada trade-off:

Dalam transaction pooling mode:

Connection dikongsi antara transactions — bukan antara sessions

Session state tak berfungsi dengan reliable:

SET (session variables) — hilang antara transactions

Advisory locks yang dipegang across transactions — tak reliable

Some prepared statements — tak reliable

Kenapa: Sebab transaction seterusnya mungkin guna connection berbeza — session state dari transaction sebelumnya hilang.

Nasihat: Know the trade-off — tapi awak tak perlu install PgBouncer untuk capstone. Untuk skala kecil, connection pool biasa cukup.

2. Mapping ke Capstone Awak
Nota: Ini soalan untuk verify — bukan verdict (keputusan). Awak kena check kod sendiri.

API5 dan API8: Admin Registration
Penemuan: .env.example mengandungi ADMIN_REGISTRATION_CODE=admin123, dan /auth/admin/register adalah public (terbuka).

Masalah: Sesiapa yang teka atau baca default tu — jadi admin. admin123 adalah weak default yang senang diteka.

Fix: Deployment sebenar mesti reject nilai weak atau example semasa startup. Contoh:

python
if ADMIN_REGISTRATION_CODE in ("admin123", "changeme", "password"):
    raise RuntimeError("Weak admin code — set a real one in production")
Kenapa penting: .env.example selalunya committed ke git — sesiapa boleh baca. Kalau production guna nilai sama — admin terbuka kepada dunia.

API4: Rate Limiter dan Unbounded Endpoints
Penemuan:

Rate limiter cover: login, register, upload, chat, link reports ✅

/matching dan /scholarships — public dan unbounded ❌ (tiada rate limit)

Setiap /chat dan /extract_subject kos duit (Gemini) — flood jadi "denial of wallet"

Masalah "denial of wallet": Bukan server down — tapi dompet awak kering. Penyerang flood endpoint yang panggil API berbayar → awak bayar ribuan ringgit untuk request penyerang.

Fix:

Per-user dan per-IP budgets — hadkan berapa banyak request setiap user/IP boleh buat

Size limits — hadkan saiz payload

Rate limit untuk /matching dan /scholarships juga (walaupun public)

API2: Password Hashing
Penemuan: scrypt awak guna n=16384 (2^14).

Nota: OWASP's password storage cheat sheet recommend higher cost settings, atau Argon2id. Speaker dari ingatan — check current cheat sheet sebelum ubah apa-apa.

Yang betul: Guna compare_digest — ini constant-time comparison — elak timing attack (penyerang boleh teka password berdasarkan berapa lama comparison ambil).

Kenapa timing attack penting: Kalau comparison berhenti awal bila jumpa byte berbeza — penyerang boleh ukur masa untuk teka password byte demi byte. compare_digest sentiasa banding semua byte — masa sama, tak kira betul atau salah.

API3: Response Models
Soalan untuk verify: Confirm yang response dibina dari explicit response models — bukan dari raw database rows.

Kenapa: Kalau awak return raw database row — field macam password_hash, internal_notes, admin_flags boleh leak ke client. Response model filter — hanya field yang awak explicitly include yang dihantar.

python
# SALAH — raw row, semua field leak
return session.scalar(select(User).where(User.id == user_id))

# BETUL — response model filter
class UserResponse(BaseModel):
    id: int
    name: str
    email: str
    # password_hash TIDAK ada — tak akan leak
API1: Object Level Authorization
Penemuan:

Profiles — check ownership ✅ (user hanya boleh akses profile sendiri)

Scholarships — public by design ✅ (memang untuk semua orang)

Ini fine — sebab scholarships memang public data. Tapi pastikan profile endpoints betul-betul check ownership — contoh: /profiles/{id} mesti verify yang id tu milik user yang login.

3. SSRF In Depth — Verification Service Awak Ada Defense
SSRF = Server-Side Request Forgery — penyerang paksa server awak fetch URL yang dia pilih. Contoh: server awak fetch http://169.254.169.254/ (cloud metadata) → penyerang dapat credentials cloud.

Defense awak: Kod awak reject private, loopback, dan reserved addresses ✅ — bagus!

Tapi — penyerang akan test empat benda ni:

1. DNS Rebinding
Cara ia berfungsi:

Masa validate: hostname resolve ke public IP (contoh: 1.2.3.4) → lulus check ✅

Masa fetch: hostname resolve ke internal IP (contoh: 127.0.0.1) → server fetch internal ❌

Kenapa boleh: DNS boleh berubah antara dua resolve. Penyerang control DNS — dia set TTL rendah, tukar IP antara validate dan fetch.

Fix:

Resolve sekali, connect ke IP yang dah check — jangan resolve dua kali

Atau re-check at connection time — validate IP semasa connect, bukan sebelum

python
# SALAH — resolve dua kali, boleh berubah
ip = resolve(hostname)
if is_public(ip):
    response = requests.get(url)  # resolve lagi — boleh jadi internal!

# BETUL — resolve sekali, connect ke IP yang sama
ip = resolve(hostname)
if is_public(ip):
    response = requests.get(f"http://{ip}/", headers={"Host": hostname})
2. Redirects
Cara ia berfungsi:

Penyerang bagi public URL (contoh: https://evil.com/redirect)

URL tu answer 302 ke http://169.254.169.254/ (cloud metadata)

Server awak follow redirect → fetch internal URL ❌

Fix:

Validate setiap hop — check URL selepas setiap redirect

Atau disable redirects — allow_redirects=False

3. Other Address Forms
Penyerang boleh bypass check IP dengan format berbeza:

IPv6 — ::1 (loopback), fe80::1 (link-local)

IPv4-mapped IPv6 — ::ffff:127.0.0.1 (IPv4 dalam IPv6 format)

Decimal IP — 2130706433 = 127.0.0.1

Octal IP — 0177.0.0.1 = 127.0.0.1

Fix: Normalize IP dulu — tukar ke standard form — baru check. Guna library yang handle semua format (contoh: ipaddress dalam Python).

4. Response Limits
Penemuan: Awak ada VERIFICATION_MAX_BYTES dan timeouts ✅

Kenapa penting: Penyerang boleh bagi URL yang pulangkan 10GB — server awak cuba baca semua → memory habis (DoS). Atau URL yang tak respond — server awak tunggu selamanya → thread pool habis.

Fix: Cap size (contoh: 1MB) dan time (contoh: 5 saat).

Test File Awak
Penemuan: Awak ada test file untuk SSRF.

Nasihat: Buka test file tu dan lihat yang mana empat ni ia cover:

DNS rebinding

Redirects

Other address forms (IPv6, decimal, octal)

Response limits

Kalau tak cover — tambah test untuk yang missing. Test yang tak cover kes ni = false sense of security.

4. Authentication Details
Store Only a Hash of the Session Token
Penemuan: Awak buat ni dengan SHA-256 ✅

Kenapa hash acceptable (walaupun SHA-256 adalah fast hash): Token adalah panjang dan random — bukan password yang boleh diteka. Fast hash cukup untuk token random — sebab brute force tak practical (token ada banyak entropy).

Kenapa perlu hash: Kalau database bocor — penyerang dapat hash, bukan token asal. Hash tak boleh digunakan untuk authenticate (sebab token asal yang diperlukan).

Banding dengan password: Password perlu slow hash (bcrypt, scrypt, Argon2) — sebab password boleh diteka (dictionary attack). Token random tak boleh diteka — jadi fast hash okay.

Bearer Tokens dalam Browser
Trade-off:

localStorage:

✅ Simple — JavaScript boleh access

❌ XSS bug boleh steal token — localStorage.getItem('token') → penyerang dapat token → impersonate user

HttpOnly cookies:

✅ XSS tak boleh steal — JavaScript tak boleh baca HttpOnly cookie

❌ Perlu CSRF protection — sebab browser automatik hantar cookie dengan setiap request → penyerang boleh paksa browser hantar request (CSRF)

Kesimpulan: Know both sides — tiada perfect solution. Pilih berdasarkan threat model awak:

Kalau XSS adalah risiko utama → HttpOnly cookie + CSRF protection

Kalau CSRF adalah risiko utama → localStorage + XSS prevention

Enumeration — Login dan Register
Prinsip: Login dan register tak boleh reveal sama ada email wujud — dalam message atau timing.

Kenapa:

Message: "Email not found" vs "Wrong password" — penyerang tahu email mana yang registered → target untuk brute force

Timing: Kalau email tak wujud → server cepat (tak hash password). Kalau email wujud → server lambat (hash password). Penyerang ukur masa → tahu email wujud

Fix:

Message sama: "Invalid credentials" untuk kedua-dua kes

Timing sama: Dummy hash — kalau email tak wujud, tetap hash password (dengan dummy hash) → masa sama

Penemuan: Vault awak guna dummy hash untuk equalize timing ✅ — bagus!

Compare Secrets dengan Constant-Time Function
Guna compare_digest (Python) atau hmac.compare_digest — constant-time comparison.

Kenapa: Comparison biasa (==) berhenti awal bila jumpa byte berbeza. Penyerang boleh ukur masa untuk teka secret byte demi byte. compare_digest sentiasa banding semua byte — masa sama, tak kira betul atau salah.

5. Operational Habits
Never Log Tokens, Passwords, atau Full Request Bodies
Untuk auth routes — jangan log:

Tokens — kalau log bocor, penyerang dapat token

Passwords — obvious

Full request bodies — mungkin mengandungi password, token, data sensitif

Mask personal data — contoh: log user_id tapi bukan email penuh. Atau log email: a***@example.com.

Kenapa: Log sering dihantar ke third-party (Datadog, Splunk, dll.) — banyak orang boleh access. Log bocor = credentials bocor.

Scan Dependencies dan Secrets
Dua tool:

1. pip-audit (Python) — scan dependencies untuk known vulnerabilities:

bash
pip-audit
Kenapa: Library yang awak guna mungkin ada CVE (Common Vulnerabilities and Exposures) — penyerang boleh exploit. pip-audit check dan bagitahu yang perlu update.

2. gitleaks — scan repo history untuk leaked secrets:

bash
gitleaks detect --source .
Kenapa: Secrets (API keys, passwords) mungkin pernah committed ke git — walaupun awak dah padam dalam commit baru, ia masih ada dalam history. gitleaks scan semua history — cari pattern macam sk-..., password=..., dll.

Return Errors Yang Tak Leak Stack Traces, SQL, atau File Paths
Jangan return ke client:

Stack traces — dedahkan struktur kod, fail, baris

SQL text — dedahkan schema database, table names, column names — boleh bantu penyerang craft injection

File paths — dedahkan struktur server — boleh bantu penyerang cari file sensitif

Return: Generic error — "Internal server error" — dengan request ID untuk log lookup. Detail penuh dalam log dalaman sahaja.

CORS — Short Allowlist
CORS = Cross-Origin Resource Sharing — kawal origin mana boleh access API awak.

Peraturan:

Short allowlist — hanya origin yang awak kenal (contoh: https://app.example.com)

Jangan guna * (wildcard) — terlalu terbuka

Jangan guna * bersama credentials — browser akan reject configuration ni (spec CORS), tapi sesetengah server allow → bahaya — mana-mana website boleh buat authenticated request ke API awak

Contoh:

python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com", "https://admin.example.com"],  # short allowlist
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type"],
)
Kenapa * + credentials bahaya: Kalau allow_origins=["*"] dan allow_credentials=True — mana-mana website boleh buat request dengan cookies user → CSRF dari mana-mana origin. Spec CORS tak benarkan ni dalam browser, tapi server boleh configure salah → bug.