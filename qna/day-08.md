Recall Q&A
Kenapa p95 lebih bermakna daripada purata? Purata disorokkan oleh majoriti yang laju. p95 tunjuk apa yang dialami 1 daripada 20 pengguna.
Kenapa mesti lapor kadar ralat bersama latency? Server yang gagal dengan cepat nampak laju tapi tak berguna.
Kenapa jalankan ujian 3 kali dan ubah satu perkara sahaja? Satu larian terkena gangguan, dan dua perubahan serentak tak dapat dipisahkan kesannya.
Kenapa indeks mungkin tak digunakan pada 407 baris? Seq Scan lebih murah pada jadual kecil, jadi perancang pilih itu.
Kenapa EXPLAIN ANALYZE pada DELETE berbahaya? Ia benar-benar melaksanakan, jadi bungkus dalam transaksi dan rollback.
Apa itu N+1, dan satu penyelesaian? Satu query tambahan setiap baris. Gunakan JOIN atau selectinload.
Kenapa OFFSET besar perlahan? Pangkalan data membaca dan membuang semua baris sebelum offset. Keyset mengelakkannya.
async def dengan query SQLAlchemy sinkron di dalamnya, apa masalahnya? Ia menyekat event loop dan semua permintaan lain menunggu. Guna def atau pilihan async sebenar.
Berapa maksimum sambungan pool lalai SQLAlchemy? 15 (pool_size 5 + max_overflow 10), dengan pool_timeout 30 saat.
Kenapa indeks GIN pada JSONB tak membantu penapisan dalam Python? Python memuatkan semua baris dahulu. Indeks hanya dipakai bila penapis ditulis dalam SQL dengan operator yang disokongnya.
Top-K dengan heap, apa kompleksitinya berbanding isih penuh? O(n log k) berbanding O(n log n).
Senario: p95 endpoint naik daripada 80 ms kepada 900 ms bila VU naik daripada 10 kepada 50, tapi CPU server tak penuh. Apa awak semak? Tunggu sambungan pool atau benang, kerja menyekat dalam async def, dan query yang makin lambat (log pangkalan data).