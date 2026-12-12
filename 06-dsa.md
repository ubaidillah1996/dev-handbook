# 06 DSA


1. Big-O (Ukuran Kepantasan)
Big-O ni bukan pasal berapa saat kod tu jalan, tapi pasal macam mana kerja komputer tu membesar bila data bertambah.

O(1) - Constant (Sekelip Mata): Sama laju tak kisah data tu 10 atau 1 juta. Contoh: Ambil barang dari kotak yang kau dah label "Kotak A". Terus ambil, takyah cari.

O(n) - Linear (Satu-Satu): Kena tengok satu-satu. Kalau ada 10 barang, semak 10 kali. Kalau 1,000 barang, semak 1,000 kali. Makin banyak data, makin lambat.

O(n²) - Quadratic (Perangkap Maut): Loop dalam loop. Kalau ada 10 barang, kau buat 100 kerja. Kalau ada 1,000 barang, kau buat 1,000,000 kerja. Ni punca sistem hang.

O(log n) - Logarithmic (Belah Dua): Macam cari perkataan dalam kamus. Kau buka tengah-tengah, tengok perkataan tu kat depan ke belakang. Lepas tu belah dua lagi. Cepat gila.

2. Hash Map (JavaScript Map atau Object)
Bayangkan Hash Map ni macam Buku Telefon. Kau nak cari nombor telefon "Ali", kau takyah baca dari muka surat 1 sampai habis. Kau terus pergi ke huruf 'A', cari 'Ali', dan jumpa nombornya.

Kegunaan: Simpan data dalam bentuk Key (Nama) dan Value (Nombor).

Kepantasan: Cari, masukkan, atau padam data adalah O(1) (Sangat laju!).

Kekurangan: Dia makan memori (RAM) lebih sikit sebab dia simpan "jadual" untuk lajukan carian. Ni dipanggil Trade-off (tukar memori untuk kepantasan).

🚀 3 Soalan Latihan (Cara Manusia Faham)
1. Contains Duplicate (Ada Data Kembar ke?)
Masalah: Diberi satu array, cek kalau ada nombor yang sama berulang.

Cara Lambat (Brute Force): Bandingkan nombor pertama dengan nombor kedua, ketiga... pastu nombor kedua dengan nombor ketiga. Ni O(n²), sangat lambat untuk data besar.

Cara Laju (Guna Set): Masukkan nombor satu-satu dalam beg (Set). Sebelum masukkan, tanya "Eh, nombor ni dah ada dalam beg ke?" Kalau dah ada, terus return true (Kembar!). Kalau takde, masukkan. Ni O(n), laju.

2. Two Sum (Cari Dua Nombor Yang Jumlahnya Target)
Masalah: Ada array dan satu target (contoh: 9). Cari dua nombor yang kalau ditambah jadi 9. Return index dorang.

Cara Lambat: Campur semua nombor dengan semua nombor (O(n²)).

Cara Laju (Guna Map): Bayangkan kau ada target 9. Nombor pertama kau jumpa ialah 2. Maknanya, kau tengah cari nombor 7 (sebab 2 + 7 = 9).

Simpan 2 dalam Map (bersama index dia).

Nombor seterusnya 7. Kau tanya Map: "Kau ada simpan nombor 7 tak?" (sebab 9 - 7 = 2). Ada! So, jawapannya 2 dan 7. Ni O(n), laju gila.

3. Valid Anagram (Dua Perkataan Guna Huruf Yang Sama Ke?)
Masalah: Perkataan "listen" dan "silent" guna huruf yang sama, cuma susunan lain. "Hello" dan "world" bukan anagram.

Cara Laju (Guna Map):

Kira setiap huruf dalam "listen" guna Map. L = 1, i = 1, s = 1, t = 1, e = 1, n = 1.
Untuk perkataan kedua "silent", tolak (-1) bagi setiap huruf yang dijumpai dalam Map.
Lepas habis, tengok Map. Kalau semua nilai jadi 0, maknanya sama (Valid Anagram). Kalau ada yang tinggal (macam -1), maknanya tak sama. Ni O(n).
