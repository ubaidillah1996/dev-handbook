Recall Q&A (jawab dahulu, baru semak)
Image vs container? Image ialah templat baca-sahaja, container ialah instance yang berjalan. Banyak container boleh datang daripada satu image.
Kenapa COPY package*.json sebelum COPY .? Supaya layer npm ci guna cache bila hanya kod berubah, jadi build lebih laju.
Kenapa multi-stage build? Image akhir tak bawa tool build dan devDependencies, jadi lebih kecil dan lebih selamat.
Kenapa jangan letak .env atau ENV rahsia dalam image? Layer boleh diperiksa. Hantar konfigurasi semasa runtime.
Kenapa node dist/server.js, bukan npm start? npm mungkin tak teruskan SIGTERM, jadi shutdown tak graceful.
Kenapa USER node? Kalau aplikasi dikompromi, penyerang tak dapat hak root dalam container.
Kenapa data hilang bila container dipadam, dan apa penyelesaiannya? Sistem fail container sementara. Guna volume atau simpanan luaran (S3 untuk fail).
Dalam Compose, kenapa backend guna db:5432 dan bukan localhost:5433? Dalam rangkaian Compose, perkhidmatan dicapai dengan nama. localhost dalam container merujuk kepada container itu sendiri.
Beza migrate dev dan migrate deploy? dev untuk pembangunan (boleh cipta migrasi, boleh reset). deploy untuk produksi (hanya terap migrasi sedia ada).
Apa itu CI, dan kenapa Postgres service container? Ujian automatik pada setiap push. Ujian kita guna pangkalan data sebenar, jadi runner perlukan satu.
Kenapa rahsia dalam GitHub Secrets, bukan repo? Repo boleh dibaca, dan sejarahnya kekal walaupun fail dipadam.
DFS vs BFS pada grid, bila guna yang mana? DFS untuk meneroka kawasan bersambung. BFS bila perlukan jarak terpendek atau peringkat masa.
Kenapa perlu tanda sel dilawati? Tanpa itu, DFS atau BFS akan melawat sel yang sama berulang kali, dan mungkin berpusing selama-lamanya.
Soalan senario: aplikasi berfungsi dengan npm run dev tetapi tak boleh sambung ke pangkalan data bila dijalankan dalam Docker. Apa yang awak semak? (Jawapan: DATABASE_URL guna localhost dan bukan nama perkhidmatan, pangkalan data belum sedia, dan pembolehubah persekitaran tak dihantar.)
Soalan senario: aplikasi berfungsi dengan npm run dev tetapi tak boleh sambung ke pangkalan data bila dijalankan dalam Docker. Apa yang awak semak? (Jawapan: DATABASE_URL guna localhost dan bukan nama perkhidmatan, pangkalan data belum sedia, dan pembolehubah persekitaran tak dihantar.)