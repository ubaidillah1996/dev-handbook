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

