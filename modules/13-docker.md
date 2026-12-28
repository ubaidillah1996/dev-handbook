Blok 1: Docker

Asasnya

Image ialah templat baca-sahaja. Container ialah satu instance yang sedang berjalan daripada image itu. Macam resipi dengan kek yang dibakar daripadanya.
Image dibina berlapis (layer). Docker simpan setiap layer dalam cache, jadi kalau satu layer tak berubah, ia tak dibina semula.

Dockerfile backend, dan kenapa susunannya penting

COPY package*.json dahulu, kemudian npm ci, baru COPY kod. Kod berubah setiap hari, dependency jarang. Dengan susunan ini, build semasa kod berubah laju, kerana layer npm ci guna cache.
npm ci lebih baik daripada npm install untuk build: ia ikut package-lock.json tepat-tepat (12-Factor #2, dependency dikunci).
Multi-stage build: peringkat pertama ada tool build (tsc, devDependencies) dan menghasilkan dist/. Peringkat akhir hanya ada dependency produksi dan dist/. Hasilnya image lebih kecil dan permukaan serangan lebih sedikit.
.dockerignore: node_modules, .git, .env, uploads/. Tanpa .env di sini, rahsia awak tak masuk image secara tak sengaja.
Jalankan sebagai user bukan-root (USER node). Kalau ada celah dalam aplikasi, penyerang tak dapat hak root dalam container.
CMD ["node", "dist/server.js"], bukan npm start. npm mungkin tak meneruskan isyarat SIGTERM kepada proses Node, jadi graceful shutdown (12-Factor #9) tak berfungsi. Ini soalan temu duga yang bagus.
Pilih base image: node:XX-slim biasanya lebih selamat untuk pemula berbanding alpine. Awak guna argon2 (modul native), dan ia kadang-kadang bermasalah pada alpine.

Rahsia dan konfigurasi

Jangan COPY .env atau letak ENV DATABASE_URL=... dalam Dockerfile. Layer image boleh diperiksa oleh sesiapa yang ada image itu.
Hantar konfigurasi semasa dijalankan: docker run --env-file .env atau env_file dalam Compose. Ini 12-Factor #3.

Data dan volume

Sistem fail container bersifat sementara. Bila container dipadam, datanya hilang.
Volume menyimpan data di luar container. Itu sebab data PostgreSQL awak kekal selepas docker compose down, dan hilang bila awak guna down -v.
Ini juga sebab uploads/ pada cakera tempatan tak sesuai untuk produksi. Kalau container diganti atau ada dua instance, fail hilang atau tak dikongsi. Jawapannya S3 (Phase 7).

Compose dan rangkaian

Dalam Compose, setiap perkhidmatan boleh dicapai dengan nama perkhidmatannya. Backend dalam container guna db:5432, bukan localhost:5433.
5433:5432 bermaksud port 5433 di komputer awak dipetakan ke port 5432 dalam container. localhost:5433 hanya betul dari luar container (contoh: backend yang awak jalankan dengan npm run dev).
Tambah healthcheck pada pangkalan data, dan depends_on dengan condition: service_healthy, supaya backend tak bermula sebelum pangkalan data sedia. Ralat "Can't reach database server" yang awak jumpa tadi ialah versi kecil masalah ini.

Migrasi Prisma dalam produksi

prisma migrate dev untuk pembangunan sahaja. Untuk produksi guna prisma migrate deploy.
Jalankan migrasi sebagai proses sekali jalan yang berasingan (12-Factor #12), bukan di dalam CMD aplikasi.

Frontend: npm run build menghasilkan fail statik dalam dist/. Hos dengan Nginx atau hos statik. Ingat SPA fallback (laluan tak jumpa dihantar ke index.html), kalau tidak F5 di /files beri 404.