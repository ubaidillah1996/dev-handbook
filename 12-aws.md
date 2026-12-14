# 12 AWS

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
