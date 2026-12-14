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