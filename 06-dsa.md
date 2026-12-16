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


1. Two Pointers (Dua Penunjuk)
Konsep: Bayangkan kau ada dua orang kat atas jambatan. Sorang mula dari hujung kiri, sorang lagi mula dari hujung kanan. Dorang berjalan menuju ke tengah.

Kegunaan: Selalunya untuk array atau string. Kau guna dua index (pointer) yang bergerak serentak.

Kenapa Power: Ia tukar loop bersarang (O(n²) - lambat) jadi satu loop je (O(n) - laju). Dan kau tak perlu buat array baru (O(1) space).

2. Stack (Timbunan)
Konsep: LIFO (Last In, First Out). Macam timbunan pinggan kat restoran. Pinggan yang paling last kau letak, tu yang paling first kau ambil. Atau macam butang "Undo" (Ctrl+Z) dalam Microsoft Word.

Kegunaan: Untuk benda yang ada struktur "berlapis" atau "padanan" (contoh: kurungan matematik, sejarah undo, atau fungsi recursive).

Dalam JavaScript: Kau cuma guna array biasa. push() untuk masuk, pop() untuk keluar.

🚀 3 Soalan Latihan (Cara Manusia Faham)
1. Valid Palindrome
Masalah: Perkataan yang sama kalau dibaca depan atau belakang (contoh: "racecar"). Tapi kau kena abaikan simbol dan huruf besar/kecil.

Guna Two Pointers:

Letak pointer kiri kat huruf depan, pointer kanan kat huruf belakang.

Bandingkan. Kalau sama, gerak pointer kiri ke kanan (+1), dan pointer kanan ke kiri (-1).

Kalau jumpa yang tak sama (contoh: 'r' vs 'x'), terus return false. Kalau dorang bertemu kat tengah, maknanya true.

Big-O: O(n) sebab cuma baca string sekali je.

2. Valid Parentheses (Kurungan)
Masalah: Pastikan kurungan (), [], {} tutup dengan betul dan tertib. Contoh: {[()]} (Betul), {[(])} (Salah).

Guna Stack:

Bila jumpa kurungan buka ({, [, (), kau push masuk dalam stack.

Bila jumpa kurungan tutup (}, ], )), kau pop keluar dari stack dan tengok sama ada pasangan dia betul. Kalau salah, return false.

Di hujung loop, kalau stack masih ada barang, maknanya tak tutup habis. Kalau stack kosong, maknanya true.

Big-O: O(n) masa, O(n) space (sebab stack boleh jadi sebesar string tu).

3. Best Time to Buy and Sell Stock
Masalah: Kau ada senarai harga saham ikut hari. Kau kena beli satu hari, dan jual kat hari lain selepas tu. Cari profit maksimum.

Cara Laju (Greedy / Two Pointers):

Kau tak payah bandingkan semua hari.

Kau cuma perlu jejak "Harga Paling Murah Setakat Ini" (lowest price so far).

Bila kau sampai kat hari seterusnya, kira potensi untung: Harga Hari Ni - Harga Paling Murah.

Kalau untung tu lebih besar dari rekod untung sebelum ni, update rekod untung.

Big-O: O(n) masa, O(1) space (sebab kau cuma simpan 2 nombor: lowest price & max profit).

1. Binary Search (Carian Binari)
Konsep: Bayangkan kau nak cari perkataan "Mango" dalam kamus tebal 1000 muka surat. Kau takkan baca dari muka surat 1. Kau buka tengah-tengah (muka surat 500). Tengok huruf apa. Kalau huruf tu 'M' (depan), kau buang separuh belakang. Ulang sampai jumpa.

Syarat Wajib: Senarai/Array tu MESTI dah tersusun (sorted).

Kelajuan: O(log n). Kalau array 1,000,000, kau cuma perlu teka 20 kali je.

Common Bug: Tersalah letak < vs <= dalam while loop, atau terlupa +1 / -1 (menyebabkan infinite loop).

let left = 0, right = nums.length - 1;
while (left <= right) {
  const mid = Math.floor((left + right) / 2);
  if (nums[mid] === target) return mid;
  if (nums[mid] < target) left = mid + 1;
  else right = mid - 1;
}
return -1;

2. Sliding Window (Tingkap Gelongsor)
Konsep: Bayangkan kau tengah duduk dalam tren, tengok pemandangan luar. Kau tak perlu pandang seluruh landskap dari mula. Kau cuma "tambah" pokok baru yang masuk dalam tingkap, dan "buang" pokok lama yang dah berlalu.

Kegunaan: Untuk masalah yang melibatkan subarray atau substring (benda yang bersebelahan).

Kelajuan: Tukar O(n²) jadi O(n) (jimat masa gila-gila).

Fixed Window: Saiz tingkap tetap (contoh: kena cari purata 5 nombor). Masuk nombor baru, buang nombor paling lama.

Variable Window: Saiz tingkap berubah. Kembangkan kanan, kalau jumpa masalah, kecutkan kiri.

## Linked List

1. Apa Itu Linked List?
Konsep: Rantaian nodes. Setiap node pegang satu nilai dan satu pointer ke node seterusnya.

Node terakhir: Pointer dia tunjuk ke null.

Kod asas (JS):

js
class ListNode {
  constructor(val, next = null) {
    this.val = val;
    this.next = next;
  }
}
Analogi: Macam orang dalam relay race—setiap orang ada nombor (nilai) dan tunjuk ke orang seterusnya. Orang terakhir pegang bendera null (habis).

2. Array vs Linked List
Ciri	Array	Linked List
Access by index	O(1)	O(n) — kena jalan dari head
Insert/delete at front	O(n) — item lain kena shift	O(1)
Insert/delete after known node	O(n)	O(1)
Memory	Contiguous (bersebelahan)	Scattered (bertaburan) + pointer overhead
Kenapa Linked List selalu keluar dalam interview?

Sebab dia uji careful pointer handling (berhati-hati urus pointer).

Bug paling biasa: Terlupa simpan reference sebelum overwrite dia—lepas tu hilang seluruh bahagian list.

3. Dua Teknik Wajib Belajar
a) Dummy (Sentinel) Node
Cipta fake node sebelum head.

Kenapa? Supaya kau tak perlu special case untuk node pertama. Semua node jadi sama rata—senang nak handle.

b) Fast and Slow Pointers
Satu pointer bergerak 1 langkah, satu lagi 2 langkah.

Kalau ada cycle: Mereka akhirnya akan bertemu.

Kalau tiada cycle: Yang laju akan sampai ke end (null).

Bonus: Bila fast sampai ke end, slow akan berada di tengah list.

4. Tiga Soalan Latihan
1. Reverse Linked List
Masalah: Terbalikkan list, return head baru.

Approach:

Simpan prev (mula sebagai null) dan curr (mula sebagai head).

Setiap langkah:

Simpan curr.next dulu.
Tunjuk curr.next ke prev.
Gerak prev ke curr.
Gerak curr ke next yang dah disimpan tadi.
Bila curr jadi null, prev adalah head baru.

Complexity: O(n) time, O(1) space.

Common bug: Terlupa simpan next sebelum overwrite—terus hilang seluruh list yang tinggal.

2. Linked List Cycle
Masalah: Ada cycle ke tak?

Approach: Fast and slow pointers.

Kalau mereka pernah tunjuk ke node yang sama → ada cycle.

Kalau fast atau fast.next jadi null → tiada cycle.

Complexity: O(n) time, O(1) space.

Alternatif: Guna Set untuk simpan node yang dah dilawati—tapi O(n) space.

3. Merge Two Sorted Lists
Masalah: Gabungkan dua sorted list jadi satu sorted list.

Approach: Guna dummy node dan tail pointer.

Bandingkan head kedua-dua list.

Sambung yang lebih kecil ke tail, dan gerak ke depan.

Bila satu list habis, sambung seluruh baki list yang satu lagi.

Complexity: O(n + m) time, O(1) extra space.

