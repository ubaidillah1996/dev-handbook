# 11 System Design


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


