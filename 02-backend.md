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

