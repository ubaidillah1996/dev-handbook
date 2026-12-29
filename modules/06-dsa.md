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

1. Binary Tree Basics
Setiap node ada nilai dan sehingga dua anak (left, right).

js
class TreeNode {
  constructor(val, left = null, right = null) {
    this.val = val;
    this.left = left;
    this.right = right;
  }
}
Vocabulary:

root — node paling atas.

leaf — node yang takde anak.

depth / height — bilangan level.

subtree — satu node dan semua yang di bawahnya.

Analogi: Macam folder structure — folder utama (root), subfolder (children), file (leaf). Ni sebab tree memang natural untuk benda berhierarki.

2. Recursion dalam Satu Idea
Function rekursif handle satu node, dan percaya pada diri sendiri untuk handle rest.

Setiap recursion perlukan base case (bila nak stop). Untuk tree, base case biasanya "node is null".

Analogi: Kau bagi arahan "hitung semua node". Kau kira node ni (1), then suruh diri kau sendiri kira left dan right. Bila node null, kau stop — tu base case.

3. DFS (Depth-First Search)
Pergi dalam sedalam mungkin dulu, baru bergerak ke sebelah.

Natural untuk tulis dengan recursion — call stack berfungsi sebagai stack.

Tiga order (beza pada bila kau process node):

Order	Urutan	Nota
Preorder	node, left, right	Process node dulu
Inorder	left, node, right	Bagi sorted order untuk Binary Search Tree
Postorder	left, right, node	Process node last
Kaitan: Kalau kau ada BST (Binary Search Tree), inorder traversal akan bagi nilai dalam sorted order. Ni property penting BST.

4. BFS (Breadth-First Search)
Visit tree level by level, guna queue (first in, first out).

Algorithm:

Letak root dalam queue.

While queue tak kosong:

Take one out.

Process it.

Add its children.

JavaScript detail penting:

array.shift() buang element pertama, tapi O(n) — sebab rest kena shift left.

Untuk interview problem saiz normal, ni okay.

Tapi mention it, dan tahu bahawa proper queue (index pointer atau linked list) elak cost ni.

Contoh index pointer queue:

js
const queue = [root];
let head = 0;
while (head < queue.length) {
  const node = queue[head++];
  // process node, push children
}
5. Complexity
Time: O(n) — setiap node dilawati sekali.

Space:

DFS: O(h) — recursion depth sama dengan tree height.

Balanced tree: O(log n).

Chain (degenerate tree): O(n).

BFS: O(w) — w adalah widest level.

Analogi: DFS macam masuk lubang arnab satu branch dulu; BFS macam sapu level satu-satu.

6. Tiga Soalan Latihan
1. Maximum Depth of Binary Tree
Masalah: Return bilangan level.

Approach:

Kalau node null → return 0.

Otherwise → 1 + max(depth(left), depth(right)).

Complexity: O(n) time, O(h) space.

2. Invert Binary Tree
Masalah: Swap left dan right children pada setiap node.

Approach:

Kalau node null → return null.

Swap dua children (atau recursively invert dulu, then swap).

Return node.

Complexity: O(n) time, O(h) space.

Tip: Draw tree 3–7 node atas kertas dulu, dan trace satu swap dengan tangan. Ni bantu kau nampak apa yang berlaku.

3. Binary Tree Level Order Traversal
Masalah: Return values level by level. Contoh: [[3],[9,20],[15,7]].

Approach:

BFS dengan queue.

Setiap round:

Record queue.length (saiz current level).
Process tepat sebanyak itu node ke dalam array.
Push children dorang.
Complexity: O(n) time, O(w) space.

Penting: Step "record the level size first" adalah bahagian yang kebanyakan beginner terlepas. Kalau kau tak record size awal, kau tak tahu level boundary — children yang kau push akan mix dengan current level.

1. Apa itu graf?

Graf ialah nod (titik) yang disambung oleh edge (garisan). Contohnya peta jalan: bandar ialah nod, jalan ialah edge.

Satu cara menyimpannya ialah adjacency list, iaitu senarai jiran bagi setiap nod:

js
const graph = {
  A: ['B', 'C'],
  B: ['A', 'D'],
  C: ['A'],
  D: ['B'],
};
2. Grid ialah graf yang tersembunyi

Dalam soalan grid, awak tak diberi senarai jiran. Awak kira sendiri. Setiap sel (r, c) ialah satu nod, dan jirannya ialah empat sel di sekelilingnya:

           (r-1, c)
              ↑
(r, c-1) ← (r, c) → (r, c+1)
              ↓
           (r+1, c)

Cara kemas untuk menulisnya ialah tatasusunan arah:

js
const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]]; // bawah, atas, kanan, kiri

for (const [dr, dc] of dirs) {
  const nr = r + dr;
  const nc = c + dc;
  // nr, nc ialah jiran
}
3. Tiga peraturan yang sama dalam semua soalan grid
Semak sempadan dahulu, sebelum akses grid[nr][nc]. Kalau tidak, awak akan dapat undefined atau ralat.
Tanda sel yang sudah dilawati, supaya tak berpusing selama-lamanya.
Semak sama ada sel itu sah (contohnya hanya '1', atau bukan dinding).
4. DFS: pergi sedalam mungkin

DFS meneroka satu laluan sampai ke hujung, kemudian berundur dan cuba laluan lain. Ia mudah ditulis dengan rekursi. Setiap panggilan mengendalikan satu sel, kemudian memanggil dirinya untuk empat jiran.

Contoh penuh: Number of Islands. Kira berapa kumpulan sel '1' yang bersambung.

js
function numIslands(grid) {
  if (grid.length === 0) return 0;
  const rows = grid.length;
  const cols = grid[0].length;
  let count = 0;

  function dfs(r, c) {
    // kes asas: di luar sempadan, atau bukan tanah
    if (r < 0 || r >= rows || c < 0 || c >= cols) return;
    if (grid[r][c] !== '1') return;

    grid[r][c] = '0'; // tanda sudah dilawati (tukar jadi air)

    dfs(r + 1, c);
    dfs(r - 1, c);
    dfs(r, c + 1);
    dfs(r, c - 1);
  }

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === '1') {
        count++;   // jumpa pulau baharu
        dfs(r, c); // "tenggelamkan" seluruh pulau itu
      }
    }
  }
  return count;
}

Cara ia berfungsi, dengan grid kecil:

1 1 0
0 1 0
0 0 1
Imbas dari kiri atas. (0,0) ialah '1', jadi count = 1, dan DFS bermula.
DFS dari (0,0) menandakan (0,0), kemudian (0,1), kemudian (1,1). Semua jiran lain ialah air atau di luar sempadan, jadi ia berhenti.
Imbasan diteruskan. Sel yang tinggal '1' hanyalah (2,2), jadi count = 2, dan DFS menandakannya.
Jawapan: 2.

Idea utamanya: setiap kali imbasan jumpa '1', itu pasti pulau baharu, kerana pulau lama sudah ditenggelamkan.

Kompleksiti: O(baris × lajur), kerana setiap sel dilawati paling banyak sekali. Ruang O(baris × lajur) dalam kes terburuk, kerana timbunan rekursi.

Amaran: untuk grid yang sangat besar, rekursi boleh melebihi had timbunan JavaScript. Dalam temu duga, sebut bahawa untuk grid besar awak akan guna BFS atau DFS iteratif.

5. BFS: lapis demi lapis

BFS guna queue dan meneroka semua jiran terdekat dahulu, kemudian jiran mereka, dan seterusnya. Kerana itu BFS memberi laluan terpendek pada graf tanpa berat. Ia juga sesuai untuk soalan yang berkaitan "masa" atau "langkah".

Contoh: laluan terpendek dari kiri atas ke kanan bawah. 0 ialah laluan terbuka dan 1 ialah dinding.

js
function shortestPath(grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  if (grid[0][0] === 1 || grid[rows - 1][cols - 1] === 1) return -1;

  const dirs = [[1, 0], [-1, 0], [0, 1], [0, -1]];
  const visited = Array.from({ length: rows }, () => Array(cols).fill(false));
  const queue = [[0, 0, 0]]; // [baris, lajur, langkah]
  visited[0][0] = true;
  let head = 0; // penunjuk depan queue

  while (head < queue.length) {
    const [r, c, steps] = queue[head++];

    if (r === rows - 1 && c === cols - 1) return steps;

    for (const [dr, dc] of dirs) {
      const nr = r + dr;
      const nc = c + dc;
      if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
      if (grid[nr][nc] === 1 || visited[nr][nc]) continue;

      visited[nr][nc] = true; // tanda semasa masuk queue
      queue.push([nr, nc, steps + 1]);
    }
  }
  return -1; // tiada laluan
}

Tiga perkara halus yang sering ditanya:

Tanda visited semasa memasukkan ke queue, bukan semasa mengeluarkan. Kalau tidak, sel yang sama boleh masuk queue beberapa kali.
queue.shift() adalah O(n), kerana semua elemen lain beralih. Penunjuk head mengelakkannya. Untuk soalan temu duga biasa shift() diterima, tetapi sebut bahawa awak tahu perbezaannya.
Kenapa BFS memberi laluan terpendek? Ia melawati sel mengikut urutan jarak: semua sel berjarak 1, kemudian berjarak 2, dan seterusnya. Kali pertama ia sampai ke sasaran, itulah jarak minimum.
6. DFS atau BFS?
Soalan	Pilihan
Kira kawasan bersambung, tukar warna, tandakan kawasan	DFS (atau BFS, kedua-duanya boleh)
Laluan terpendek, bilangan langkah minimum	BFS
Berapa minit sehingga sesuatu merebak	BFS (setiap lapisan ialah satu minit)
7. Tiga soalan latihan, dengan petunjuk

Saya dah tunjukkan satu contoh DFS dan satu contoh BFS. Awak yang tulis ketiga-tiga ini sendiri:

Flood Fill: tukar warna kawasan bersambung bermula dari satu sel.

Struktur sama dengan DFS di atas, tetapi kes asas ialah "warna sel bukan warna asal".
Perangkap: kalau warna baharu sama dengan warna asal, DFS akan berpusing selama-lamanya. Semak itu di awal fungsi dan terus pulangkan grid.

Number of Islands: awak dah ada penyelesaian di atas. Tutup kod itu, dan cuba tulis semula dari ingatan selepas satu jam.

Rotting Oranges: berapa minit sehingga semua oren busuk?

Ini BFS dengan banyak titik mula. Masukkan semua oren busuk ke dalam queue dahulu.
Proses lapis demi lapis. Rakam queue.length di awal setiap pusingan, supaya awak tahu berapa sel dalam lapisan semasa. Satu lapisan ialah satu minit.
Kira oren segar di awal. Bila oren segar jadi busuk, kurangkan bilangan itu. Kalau ada yang tinggal di akhir, jawapannya -1.
8. Kesilapan yang paling kerap
Akses grid[r][c] sebelum semak sempadan.
Lupa tanda visited, jadi aturcara berpusing selama-lamanya.
Dalam BFS, tanda visited semasa keluar queue, jadi sel masuk beberapa kali.
Keliru antara rows dan cols, terutamanya pada grid yang tak persegi.
Tukar nilai grid asal tanpa sedar, padahal soalan tak membenarkannya. Dalam temu duga, tanya: "Boleh saya ubah grid input?" Kalau tak boleh, guna tatasusunan visited berasingan.
Cara belajar yang berkesan
Lukis grid kecil di atas kertas (3×3) dan jalankan algoritma dengan tangan.
Tulis penyelesaian sendiri tanpa melihat kod di atas.
Selepas jalan, jelaskan dengan kuat dalam satu minit: "Saya imbas grid. Bila jumpa tanah, saya tambah kiraan dan DFS untuk tenggelamkan seluruh pulau."
Simpan dalam 06-dsa.md, bersama kompleksiti.

DSA: sorting, heap, Top-K
Isih (sort) ialah O(n log n). Kalau kau hanya perlukan K item teratas daripada n, isih semua membazir.
Heap (priority queue) menyimpan item paling kecil (atau paling besar) di atas. Masukkan dan keluarkan O(log n).
Top-K dengan min-heap bersaiz K: untuk setiap item, masukkan ke heap. Kalau heap lebih daripada K, buang yang paling kecil. Selepas habis, heap mengandungi K terbesar. Masa O(n log k), ruang O(k).
Kaitan dengan capstone: /matching menilai setiap scholarship dan mengisih semuanya, padahal pengguna hanya melihat 20 teratas.

Python sudah ada heapq:

python
import heapq

nums = [5, 1, 9, 3, 7, 8]
print(heapq.nlargest(3, nums))   # [9, 8, 7]
print(heapq.nsmallest(2, nums))  # [1, 3]

DSA: Dynamic Programming (1D) — semua point masuk, guna Bahasa Manusia.

1. Bila DP Boleh Digunakan
DP sesuai bila ada dua ciri:

Overlapping subproblems — soalan kecil yang sama muncul berulang kali. Contoh: bila kira fib(5), kau terpaksa kira fib(3) banyak kali. Kira semula kerja yang sama = buang masa.

Optimal substructure — jawapan terbaik untuk masalah besar boleh dibina daripada jawapan terbaik masalah kecil. Contoh: cara terbaik naik tangga ke tingkat 5 datang dari cara terbaik ke tingkat 4 atau 3.

Kalau dua ciri ni ada — DP boleh jimat masa yang banyak.

2. Dua Cara Fikir DP
Top-down (recursion + memoization)

Tulis fungsi rekursif biasa.

Cache hasil setiap subproblem dalam Map/objek — supaya bila soalan sama datang lagi, terus ambil dari cache, tak kira semula.

Analogi: Kau kira satu soalan, tulis jawapan dalam buku nota. Bila soalan sama datang lagi, baca nota — tak kira balik.

Bottom-up (fill table dari kes terkecil)

Mulakan dari kes terkecil (base case).

Isi table / pemboleh ubah satu per satu hingga sampai kes yang kau nak.

Analogi: Bina rumah dari batu bata pertama — setiap baris bergantung pada baris sebelumnya.

3. Resipi DP (Recipe)
Lima langkah:

Define state — "dp[i] maksudnya apa?" Contoh: dp[i] = bilangan cara naik ke tingkat i.

Tulis recurrence — hubungan antara dp[i] dengan nilai lebih kecil. Contoh: dp[i] = dp[i-1] + dp[i-2].

Set base case — nilai awal yang jelas. Contoh: dp[0] = 1, dp[1] = 1.

Pilih fill order — dari kecil ke besar (bottom-up), atau ikut recursion (top-down).

Baca jawapan — biasanya dp[n], atau pemboleh ubah terakhir.

4. Contoh 1: Fibonacci (Top-Down + Memoization)
js
const memo = new Map();
function fib(n) {
  if (n <= 1) return n;
  if (memo.has(n)) return memo.get(n);
  const v = fib(n - 1) + fib(n - 2);
  memo.set(n, v);
  return v;
}
Tanpa memoization: fib(n) memanggil fib(n-1) dan fib(n-2), yang masing-masing panggil lagi dua — pokok panggilan membesar secara eksponen. Complexity: O(2^n). Untuk n besar, ini sangat lambat.

Dengan memoization: setiap n dikira sekali sahaja, lepas tu di-cache. Complexity turun jadi O(n).

Kunci: memo.has(n) semak cache dulu sebelum kira.

5. Contoh 2: Climbing Stairs
Masalah: berapa cara naik ke tingkat n jika setiap langkah boleh 1 atau 2 anak tangga?

js
function climbStairs(n) {
  if (n <= 2) return n;
  let a = 1, b = 2;           // ways for step 1 and step 2
  for (let i = 3; i <= n; i++) {
    [a, b] = [b, a + b];      // ways(i) = ways(i-1) + ways(i-2)
  }
  return b;
}
Recurrence: ways(i) = ways(i-1) + ways(i-2) — sama macam Fibonacci.

Base case: ways(1) = 1, ways(2) = 2.

Optimization: hanya dua nilai terakhir diperlukan (a dan b), jadi space turun dari O(n) ke O(1).

Analogi: Untuk kira ways(i), kau tak perlu simpan semua nilai sebelumnya — cuma dua yang terakhir.

6. Contoh 3: House Robber
Masalah: diberi senarai wang setiap rumah, cari jumlah maksimum yang boleh dirompak tanpa merompak dua rumah bersebelahan.

js
function rob(nums) {
  let prev = 0, curr = 0;     // best up to two houses ago, up to the previous house
  for (const x of nums) {
    [prev, curr] = [curr, Math.max(curr, prev + x)]; // skip this house, or take it
  }
  return curr;
}
State:

prev = jumlah terbaik untuk rumah dua langkah ke belakang.

curr = jumlah terbaik untuk rumah sebelum ni.

Pilihan setiap rumah:

Skip rumah ni → kekalkan curr.

Ambil rumah ni → prev + x (sebab rumah sebelumnya tak boleh diambil).

Pilih yang lebih besar antara dua pilihan tu.

Trace manual [2, 7, 9, 3, 1]
Rumah	Nilai x	prev (sebelum)	curr (sebelum)	prev + x	max(curr, prev+x)	prev baru	curr baru
1	2	0	0	2	2	0	2
2	7	0	2	7	7	2	7
3	9	2	7	11	11	7	11
4	3	7	11	10	11	11	11
5	1	11	11	12	12	11	12
Jawapan akhir: 12 — dari rumah 2 (7) + rumah 5 (1) = 8? Tak, tunggu — mari semak: rumah 1+3+5 = 2+9+1 = 12. Ya betul, rumah 1, 3, dan 5 (2 + 9 + 1 = 12). Trace ikut curr akhir = 12.

Complexity: O(n) masa, O(1) space — sebab hanya dua pemboleh ubah disimpan.

Ringkasan:

DP guna bila subproblem berulang + optimal substructure.

Top-down = recursion + cache; bottom-up = isi jadual dari kecil ke besar.

Resipi: state → recurrence → base case → fill order → baca jawapan.

Fibonacci: tanpa memo O(2^n), dengan memo O(n).

Climbing Stairs: recurrence Fibonacci, optimize space ke O(1) dengan dua pemboleh ubah.

House Robber: setiap rumah pilih skip atau ambil; trace [2,7,9,3,1] bagi 12 (rumah 1,3,5).

# DSA: Backtracking — Penjelasan Penuh

## 📖 Apa Itu Backtracking?

Backtracking ialah teknik bina **penyelesaian langkah demi langkah**. Bila satu laluan **tak boleh berjaya** — kita **tinggalkan** laluan tu **awal**, dan **undo pilihan terakhir** untuk **cuba pilihan seterusnya**.

**Cara mudah faham:** Ia **DFS (Depth-First Search)** atas **pokok pilihan** (tree of choices).

Bayangkan awak sedang **susun atur** sesuatu:
- Pilih satu benda
- Teruskan ke depan (explore)
- Kalau jalan buntu — **undur** (undo), cuba benda lain

**Contoh real-life:** Menyelesaikan **Sudoku** atau **maze**. Awak isi satu kotak, teruskan. Kalau tersekat — padam kotak tu, cuba nombor lain.

---

## 🧩 Template: Choose, Explore, Unchoose

**Tiga langkah asas** dalam setiap backtracking:

1. **Choose** — buat pilihan (tambah ke path)
2. **Explore** — teruskan rekursi (cuba selesaikan dengan pilihan tu)
3. **Unchoose** — undo pilihan (buang dari path, supaya boleh cuba pilihan lain)

```javascript
function backtrack(state) {
    // Base case: sampai penyelesaian lengkap
    if (isComplete(state)) {
        result.push([...state]);  // simpan salinan
        return;
    }
    
    for (const choice of choices) {
        state.push(choice);        // CHOOSE
        backtrack(state);          // EXPLORE
        state.pop();               // UNCHOOSE
    }
}
```

**Kenapa perlu unchoose?** Sebab `state` (biasanya array `path`) **dikongsi** sepanjang rekursi. Kalau awak tak `pop()` selepas explore, pilihan tu **kekal** dalam path — dan pilihan seterusnya akan **bercampur** dengan yang lama. **Unchoose** pulihkan state ke keadaan **sebelum** pilihan tu.

---

## 🔍 Contoh: Subsets (Semua Subset)

**Masalah:** Diberi array `nums`, pulangkan **semua subset** (termasuk empty set).

Contoh: `nums = [1, 2, 3]`
Output: `[[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]` — **8 subsets** (2³)

### Kod

```javascript
function subsets(nums) {
  const result = [];
  const path = [];

  function backtrack(start) {
    result.push([...path]);          // copy, don't store the live array
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);            // choose
      backtrack(i + 1);              // explore
      path.pop();                    // unchoose
    }
  }

  backtrack(0);
  return result;
}
```

### Cara Ia Berfungsi

**Parameter `start`** — ini **kunci**. Ia bagi tahu fungsi **dari indeks mana** boleh pilih seterusnya. Sebab kita nak **subset** (bukan permutation), kita **tak boleh pilih elemen sebelum `start`** — itu akan bagi **duplikat** (contoh: `[2,1]` dan `[1,2]` adalah subset sama).

**Setiap panggilan `backtrack`**:
1. **Simpan `path` semasa** ke `result` — ini satu subset lengkap
2. **Loop dari `start`** — cuba setiap elemen sebagai pilihan seterusnya
3. **Choose** — `path.push(nums[i])`
4. **Explore** — `backtrack(i + 1)` — rekursi dengan `start = i + 1` (elemen selepas `i`)
5. **Unchoose** — `path.pop()` — buang elemen, cuba elemen seterusnya

### 🔍 Trace untuk `nums = [1, 2, 3]`

```
backtrack(0)  path=[]
  ├─ result: []
  ├─ i=0: push 1 → path=[1]
  │   └─ backtrack(1)  path=[1]
  │       ├─ result: [1]
  │       ├─ i=1: push 2 → path=[1,2]
  │       │   └─ backtrack(2)  path=[1,2]
  │       │       ├─ result: [1,2]
  │       │       ├─ i=2: push 3 → path=[1,2,3]
  │       │       │   └─ backtrack(3)  path=[1,2,3]
  │       │       │       └─ result: [1,2,3]
  │       │       └─ pop 3 → path=[1,2]
  │       │   └─ pop 2 → path=[1]
  │       ├─ i=2: push 3 → path=[1,3]
  │       │   └─ backtrack(3)  path=[1,3]
  │       │       └─ result: [1,3]
  │       │   └─ pop 3 → path=[1]
  │   └─ pop 1 → path=[]
  ├─ i=1: push 2 → path=[2]
  │   └─ backtrack(2)  path=[2]
  │       ├─ result: [2]
  │       ├─ i=2: push 3 → path=[2,3]
  │       │   └─ backtrack(3)  path=[2,3]
  │       │       └─ result: [2,3]
  │       │   └─ pop 3 → path=[2]
  │   └─ pop 2 → path=[]
  ├─ i=2: push 3 → path=[3]
  │   └─ backtrack(3)  path=[3]
  │       └─ result: [3]
  │   └─ pop 3 → path=[]
```

Hasil: `[]`, `[1]`, `[1,2]`, `[1,2,3]`, `[1,3]`, `[2]`, `[2,3]`, `[3]` — **8 subsets** ✅

---

## ⚠️ Bug Paling Common: `result.push(path)` Tanpa Copy

```javascript
// SALAH
result.push(path);  // ❌
```

**Kenapa salah:** `path` adalah **array yang sama** yang kita `push`/`pop` sepanjang rekursi. Bila awak `result.push(path)`, awak **simpan rujukan (reference)** ke array tu — **bukan salinan**.

**Akibatnya:**
- Semua entry dalam `result` **point ke array yang sama**
- Selepas rekursi tamat, `path` dah **kosong** (sebab semua `pop`)
- Jadi `result` jadi `[[], [], [], [], [], [], [], []]` — **semua empty**

**Betulkan:**

```javascript
result.push([...path]);  // ✅ spread operator — buat salinan cetek
```

**Atau:**

```javascript
result.push(path.slice());  // ✅ slice() — juga buat salinan
```

**Konsep penting:** Bila awak simpan **state yang berubah-ubah** (macam `path` dalam backtracking), **sentiasa simpan salinan** — bukan rujukan. Ini prinsip umum dalam JavaScript (dan banyak bahasa lain).

---

## ⚡ Kompleksiti

**Subsets: `O(n · 2^n)`**

**Kenapa:**
- Ada **`2^n` subsets** (setiap elemen: ada atau tiada — 2 pilihan)
- Setiap subset **copy** ke `result` — copy kos **sehingga `n`** (saiz subset maksimum)
- Jadi total: **`2^n × n`** = **`O(n · 2^n)`**

**Ruang:** `O(n)` untuk `path` dan recursion stack (kedalaman maksimum `n`), tambah `O(n · 2^n)` untuk `result` (semua subsets).

**Nota:** Kalau awak tak copy (bug tadi), complexity nampak "lebih baik" — tapi **jawapan salah**. **Jangan trade correctness untuk "prestasi"**.

---

## ✂️ Pruning — Apa Yang Buat Backtracking Praktikal

**Pruning** = **hentikan awal** bila **path semasa tak boleh membawa kepada jawapan**.

Tanpa pruning, backtracking **explore semua cabang** — termasuk yang **jelas tak boleh berjaya**. Ini **membazir**.

**Contoh:** Cari subset yang jumlahnya = `target`.

```javascript
function subsetSum(nums, target) {
    const result = [];
    const path = [];
    
    function backtrack(start, sum) {
        if (sum === target) {
            result.push([...path]);
            return;
        }
        if (sum > target) return;  // ← PRUNING: dah exceed, tak boleh kurang balik
        
        for (let i = start; i < nums.length; i++) {
            path.push(nums[i]);
            backtrack(i + 1, sum + nums[i]);
            path.pop();
        }
    }
    
    backtrack(0, 0);
    return result;
}
```

**`if (sum > target) return;`** — ini **pruning**. Kalau jumlah dah **melebihi target** (dan semua nombor positif), **tiada cara** untuk kurangkan balik. Jadi **berhenti** — jangan explore cabang tu.

**Tanpa pruning:** Backtracking akan cuba **semua** kombinasi — termasuk yang jelas mustahil. **Dengan pruning:** Ia **potong** cabang yang tak berguna — **jauh lebih laju**.

**Pruning adalah kunci** yang buat backtracking **praktikal** untuk masalah besar. Tanpa ia, backtracking biasanya **terlalu lambat** (exponential tanpa kawalan).

---

## 🔁 Duplicates — Cara Handle

**Masalah:** Kalau `nums` ada **duplikat** (contoh: `[1, 1, 2]`), subsets akan ada **duplikat** (contoh: `[1, 2]` muncul dua kali — dari `1` pertama dan `1` kedua).

**Penyelesaian: Sort dulu, kemudian skip nilai yang sama pada depth yang sama.**

```javascript
function subsetsWithDup(nums) {
    nums.sort((a, b) => a - b);  // 1. SORT DULU
    const result = [];
    const path = [];
    
    function backtrack(start) {
        result.push([...path]);
        for (let i = start; i < nums.length; i++) {
            // 2. SKIP duplikat pada depth yang sama
            if (i > start && nums[i] === nums[i - 1]) continue;
            
            path.push(nums[i]);
            backtrack(i + 1);
            path.pop();
        }
    }
    
    backtrack(0);
    return result;
}
```

**Kenapa perlu sort dulu?** Supaya **duplikat bersebelahan**. Kalau `[1, 1, 2]` tak disort, `1` boleh berada di mana-mana — susah nak detect duplikat.

**Kenapa `i > start && nums[i] === nums[i - 1]`?**

- **`i > start`** — jangan skip elemen **pertama** dalam loop (kalau `i === start`, tiada `i - 1` yang sah dalam loop ni — `nums[i - 1]` mungkin elemen dari level atas)
- **`nums[i] === nums[i - 1]`** — kalau elemen semasa **sama** dengan elemen sebelumnya dalam loop yang sama — **skip**

**Kenapa skip?** Sebab kalau awak pilih `nums[i]` yang sama dengan `nums[i - 1]` **pada level yang sama**, awak akan dapat **subset yang sama** yang dah dihasilkan oleh `nums[i - 1]`. Jadi skip untuk elak duplikat.

**Trace untuk `[1, 1, 2]`:**

```
backtrack(0)  path=[]
  ├─ result: []
  ├─ i=0: push 1 → path=[1]
  │   └─ backtrack(1)  path=[1]
  │       ├─ result: [1]
  │       ├─ i=1: push 1 → path=[1,1]
  │       │   └─ backtrack(2)  path=[1,1]
  │       │       ├─ result: [1,1]
  │       │       ├─ i=2: push 2 → path=[1,1,2]
  │       │       │   └─ backtrack(3)  path=[1,1,2]
  │       │       │       └─ result: [1,1,2]
  │       │       └─ pop 2 → path=[1,1]
  │       │   └─ pop 1 → path=[1]
  │       ├─ i=2: push 2 → path=[1,2]
  │       │   └─ backtrack(3)  path=[1,2]
  │       │       └─ result: [1,2]
  │       │   └─ pop 2 → path=[1]
  │   └─ pop 1 → path=[]
  ├─ i=1: nums[1]=1 === nums[0]=1, i>start (1>0) → SKIP! (elak duplikat)
  ├─ i=2: push 2 → path=[2]
  │   └─ backtrack(3)  path=[2]
  │       └─ result: [2]
  │   └─ pop 2 → path=[]
```

Hasil: `[]`, `[1]`, `[1,1]`, `[1,1,2]`, `[1,2]`, `[2]` — **6 subsets** (tiada duplikat) ✅

---

## 🎯 Bila Guna Backtracking?

Backtracking sesuai bila:
- Awak perlu **cari semua penyelesaian** (bukan satu)
- Ada **banyak pilihan** di setiap langkah
- Ada **kekangan** yang boleh **prune** cabang
- **Penyelesaian** dibina **langkah demi langkah**

**Contoh masalah klasik:**
- **Subsets / Permutations / Combinations**
- **N-Queens** — letak N ratu atas papan catur tanpa serang
- **Sudoku solver**
- **Word search** — cari perkataan dalam grid
- **Palindrome partitioning** — pecahkan string kepada palindrom
- **Combination sum** — cari kombinasi yang jumlahnya = target

**Bila TAK guna:**
- Kalau awak cuma perlu **satu** penyelesaian (dan boleh guna greedy/DP)
- Kalau masalah ada **overlapping subproblems** (DP lebih efisien)
- Kalau **state space** terlalu besar tanpa pruning yang berkesan

---

## 💡 Perkara Penting untuk Diingat

1. **Template: choose → explore → unchoose** — tiga langkah asas. Jangan lupa unchoose!

2. **`result.push([...path])`** — sentiasa **copy** state. Jangan simpan rujukan ke array yang berubah.

3. **`start` parameter** — kawal dari mana boleh pilih. Untuk subsets/combinations: `i + 1`. Untuk permutations: guna `used` array.

4. **Pruning** — `if (sum > target) return;` — potong cabang yang tak boleh berjaya. Ini **kunci** yang buat backtracking praktikal.

5. **Duplicates** — **sort dulu**, kemudian skip `nums[i] === nums[i - 1]` bila `i > start`.

6. **Complexity** — biasanya **exponential** (`O(n · 2^n)` untuk subsets, `O(n!)` untuk permutations). Pruning kurangkan, tapi tak ubah worst case.

7. **Backtracking = DFS + undo** — fikir sebagai **pokok pilihan**. Setiap node = satu state. Setiap edge = satu pilihan.

8. **Konsep "state"** — `path` adalah state semasa. `start` adalah constraint. `result` adalah output. Fahami peranan setiap satu.

# DSA: Topological Sort dan Union-Find — Penjelasan Penuh

## 📖 Topological Sort — Apa Itu?

**Topological sort** menyusun **node-node** dalam **directed graph** supaya **setiap edge** pergi dari **node lebih awal** ke **node lebih lewat**.

**Syarat:** Ia **hanya wujud** kalau **tiada cycle**. Kalau ada cycle (contoh: A → B → C → A), **tiada** susunan sah — sebab A kena datang sebelum B, B sebelum C, C sebelum A — **mustahil**.

**Contoh real-world:** **Alembic migrations** awak adalah topological sort:
- Setiap revision **point** ke `down_revision` dia
- Ini bentuk **chain** (rantai)
- Kalau ada **dua "heads"** — bermakna ada **branch** yang **kena merge**

**Analogi lain:** Susun **course** untuk **semester** — prerequisite mesti **sebelum** course yang perlukan dia.

---

## 🧩 Kahn's Algorithm (BFS Style)

**Cara Kahn berfungsi:** Guna **BFS** — mula dari node yang **tiada incoming edge** (indegree 0), kemudian **remove** satu per satu.

### Langkah

1. **Kira indegree** setiap node — berapa banyak **incoming edge**
2. **Masukkan semua node dengan indegree 0** ke dalam **queue**
3. **Remove satu** dari queue, **tambah ke order**, dan **kurangkan indegree** semua **neighbors** dia. Yang **reach 0** — **join queue**
4. **Kalau awak process fewer nodes than exist** — bermakna **ada cycle** (node dalam cycle **tak pernah** reach indegree 0)

### Kod

```javascript
function canFinish(numCourses, prerequisites) {
  const graph = Array.from({ length: numCourses }, () => []);
  const indegree = Array(numCourses).fill(0);
  for (const [course, pre] of prerequisites) {
    graph[pre].push(course);   // pre must come before course
    indegree[course]++;
  }
  const queue = [];
  for (let i = 0; i < numCourses; i++) if (indegree[i] === 0) queue.push(i);

  let head = 0, taken = 0;
  while (head < queue.length) {
    const x = queue[head++];
    taken++;
    for (const next of graph[x]) {
      if (--indegree[next] === 0) queue.push(next);
    }
  }
  return taken === numCourses;   // false means a cycle
}
```

### Cara Kod Berfungsi

**`graph[pre].push(course)`** — `pre` mesti **sebelum** `course`. Jadi edge `pre → course`. `indegree[course]++` — `course` ada **satu lagi** prerequisite.

**Queue initialization:** Semua node dengan **indegree 0** — tiada prerequisite — boleh **mula dulu**.

**Loop:**
- **`head`** — pointer ke queue (elak `shift()` yang O(n))
- **`taken`** — kira berapa node dah diproses
- **`x = queue[head++]`** — ambil node seterusnya
- **`taken++`** — kira dia dah diproses
- **`for (const next of graph[x])`** — untuk setiap **neighbor** (course yang perlukan `x` sebagai prerequisite)
- **`if (--indegree[next] === 0)`** — kurangkan indegree; kalau **reach 0** — semua prerequisite dah siap — **masukkan ke queue**

**`return taken === numCourses`** — kalau **semua** node diproses → **tiada cycle** → boleh finish. Kalau **kurang** → **ada cycle** → tak boleh finish.

### 🔍 Trace Contoh: `numCourses = 2, prerequisites = [[1,0],[0,1]]`

**Graph:**
- `[1, 0]`: `0` mesti sebelum `1` → edge `0 → 1`, `indegree[1] = 1`
- `[0, 1]`: `1` mesti sebelum `0` → edge `1 → 0`, `indegree[0] = 1`

**Queue initialization:**
- `indegree[0] = 1` — bukan 0
- `indegree[1] = 1` — bukan 0
- **Queue kosong!**

**Loop:** `queue.length = 0` — loop **tak jalan**. `taken = 0`.

**Return:** `taken === numCourses` → `0 === 2` → **false** → **ada cycle** ✅

**Kenapa cycle:** `0 → 1 → 0` — course 0 perlukan course 1, course 1 perlukan course 0 — **mustahil**. Queue **mula kosong** — tiada node boleh mula — **cycle**.

### ⚡ Kompleksiti

**`O(V + E)`** — V = bilangan node, E = bilangan edge.
- Setiap node **diproses sekali**
- Setiap edge **dilihat sekali** (bila source node diproses)

---

## 🔗 Union-Find (Disjoint Set) — Apa Itu?

**Union-Find** (atau **Disjoint Set Union, DSU**) **track** item mana yang **berada dalam group sama**, dan **merge** group **cepat**.

**Kegunaan:** Bila soalan adalah *"adakah ini connected?"* atau *"berapa banyak group?"* — dan **edges datang satu per satu**.

**Contoh:** **Network connectivity** — adakah komputer A dan B dalam **network sama**? **Kruskal's algorithm** — untuk **minimum spanning tree**.

### Dua Operasi Asas

**`find(x)`** — pulangkan **representative** (ketua) group `x` berada.

**`union(a, b)`** — **merge** dua group (group `a` dan group `b`).

### Dua Optimizations — Nearly Constant Time

**1. Union by size** — bila merge dua group, **group kecil** masuk ke **group besar**. Ini **elak tree jadi tinggi** (chain panjang).

**2. Path compression** — bila `find(x)` jalan, ia **compress** path — semua node **terus point** ke **root**. Ini **elak** traversal panjang **berulang**.

**Hasil:** **Nearly constant time per operation** — `O(α(n))` — **alpha function** — **amost O(1)** untuk semua practical purposes.

### Kod

```javascript
class DSU {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.size = Array(n).fill(1);
  }
  find(x) {
    while (this.parent[x] !== x) {
      this.parent[x] = this.parent[this.parent[x]];  // path halving
      x = this.parent[x];
    }
    return x;
  }
  union(a, b) {
    let ra = this.find(a), rb = this.find(b);
    if (ra === rb) return false;                    // already connected
    if (this.size[ra] < this.size[rb]) [ra, rb] = [rb, ra];
    this.parent[rb] = ra;
    this.size[ra] += this.size[rb];
    return true;
  }
}
```

### Cara Kod Berfungsi

**`constructor(n)`** — `parent[i] = i` (setiap node **root** sendiri mula-mula), `size[i] = 1` (saiz group **1**).

**`find(x)`** — **path halving**:
- **`while (this.parent[x] !== x)`** — selagi `x` bukan **root**
- **`this.parent[x] = this.parent[this.parent[x]]`** — **lompat** dua level — `x` **point** ke **grandparent**
- **`x = this.parent[x]`** — maju ke parent

**Path halving** adalah **versi lebih simple** dari **full path compression** — **sama-sama** efficient, tapi **kurang recursion**.

**`union(a, b)`**:
- **`ra = find(a)`** — root group `a`
- **`rb = find(b)`** — root group `b`
- **`if (ra === rb) return false`** — **dah connected** — tiada merge perlu
- **`if (this.size[ra] < this.size[rb]) [ra, rb] = [rb, ra]`** — **union by size** — `ra` jadi **group besar** (swap kalau perlu)
- **`this.parent[rb] = ra`** — `rb` jadi **child** `ra` (merge)
- **`this.size[ra] += this.size[rb]`** — update **saiz**
- **`return true`** — **merge berjaya**

### Bila Guna Union-Find?

**Guna bila:**
- Soalan *"adakah ini connected?"*
- Soalan *"berapa banyak group/components?"*
- **Edges datang satu per satu** (online)
- **Undirected graph** — cycle detection

### Cycle Detection dalam Undirected Graph

**`union` yang return `false`** — bermakna **new edge closes a cycle**.

**Kenapa:** Kalau `a` dan `b` **dah** dalam **group sama** — bermakna **dah ada path** antara diaorang. Tambah edge `a-b` baru → **cipta cycle** (path lama + edge baru = cycle).

**Contoh:** Graph `0-1`, `1-2`, `2-0`:
- `union(0, 1)` → `true` (0 dan 1 tak connected)
- `union(1, 2)` → `true` (1 dan 2 tak connected)
- `union(2, 0)` → `find(2)` = root, `find(0)` = root — **sama** → `false` → **cycle**!

### ⚡ Kompleksiti

**Dengan union by size + path compression:** **`O(α(n))`** per operation — **amost O(1)**.

**Tanpa optimizations:** Boleh jadi **`O(n)`** per operation (worst case — chain panjang).

**Ruang:** **`O(n)`** — untuk `parent` dan `size` array.

---

## 🔍 Perbandingan: Topological Sort vs Union-Find

| Aspek | Topological Sort | Union-Find |
|-------|-----------------|------------|
| **Graph** | **Directed** | **Undirected** |
| **Tujuan** | **Susunan** node (order) | **Connectivity** (group) |
| **Cycle detection** | **Ya** — kalau tak semua node diproses | **Ya** — `union` return `false` |
| **Algorithm** | **Kahn's** (BFS) atau **DFS** | **DSU** dengan path compression + union by size |
| **Complexity** | `O(V + E)` | `O(α(n))` per op — amost `O(1)` |
| **Bila guna** | Prerequisites, dependencies, migrations | Connectivity, components, MST (Kruskal) |

---

## 💡 Perkara Penting untuk Diingat

**Topological Sort:**

1. **Hanya wujud kalau tiada cycle** — directed graph.

2. **Kahn's algorithm** — **indegree-based BFS**. Mula dari **indegree 0**.

3. **Cycle detection** — kalau `taken < numNodes` → **ada cycle**.

4. **Complexity `O(V + E)`** — setiap node dan edge **sekali**.

5. **Alembic migrations** — **contoh real** topological sort. Dua **heads** = **branch** yang perlu **merge**.

**Union-Find:**

6. **Dua operasi:** `find` (cari root) dan `union` (merge group).

7. **Dua optimizations:** **union by size** (elak tree tinggi) + **path compression** (elak traversal panjang).

8. **`union` return `false`** = **cycle** dalam **undirected graph** (dah connected).

9. **Guna bila:** *"connected?"*, *"berapa group?"*, edges **online**.

10. **Complexity `O(α(n))`** — **amost constant** — **sangat laju**.

**Amalan:**

11. **Trace on paper** — macam speaker cakap: trace `[[1,0],[0,1]]` — queue **mula kosong** → **cycle**. Trace adalah **cara terbaik** faham.

12. **`head` pointer** dalam queue — **elak `shift()`** yang `O(n)`. Guna `queue[head++]` — **O(1)**.

# Median of Two Sorted Arrays — Penjelasan Penuh

File tu bagi **dua versi jawapan**: satu versi mudah faham (Answer A), satu versi formal untuk submission (Answer B). Aku gabungkan dan explain balik dengan bahasa manusia.

---

# 🟢 Bahagian 1: Idea Mudah Faham

## Apa Itu Median?

Median = **nilai tengah** bila semua nombor disusun.

- **Bilangan ganjil** → nilai tengah tepat. Contoh: `[1,2,3]` → `2`
- **Bilangan genap** → purata dua nilai tengah. Contoh: `[1,2,3,4]` → `(2+3)/2 = 2.5`

## Kenapa Tak Merge Terus?

Cara paling mudah: **gabung** dua array, susun, ambil tengah. Kos **O(m+n)** — tapi soalan minta **O(log(m+n))**.

**Analogi file tu:** Bayangkan **dua barisan orang** (satu barisan per array), masing-masing dah tersusun ikut tinggi. Cara lambat = gabung dua barisan jadi satu, kemudian cari orang tengah. Cara laju = **jangan gabung** — cari **satu potongan (cut)** melalui setiap barisan.

## Idea Utama: Cari Potongan (Cut)

Cari satu potongan melalui setiap barisan supaya:

1. **Bahagian kiri** (kedua-dua potongan digabung) mengandungi **tepat separuh** semua orang.
2. **Semua orang di kiri ≤ semua orang di kanan.**

Bila potongan betul — **median datang dari orang yang berdiri betul-betul di sebelah potongan**.

## Contoh Mudah: `A = [1,3,5]`, `B = [2,4,6]`

Kalau digabung: `[1,2,3,4,5,6]` → median = `(3+4)/2 = 3.5`.

**Enam orang → bahagian kiri mesti ada tiga orang.**

Cuba potongan ini:

```
A: 1 3 | 5      (ambil 2 dari A)
B: 2   | 4 6    (ambil 1 dari B)
```

- **Kiri:** `{1, 3, 2}` → max = **3**
- **Kanan:** `{5, 4, 6}` → min = **4**

**Semak potongan:** Hanya perlu check **dua pasangan silang** (crossing pairs):

- `A's last left` vs `B's first right` → `3 ≤ 4` ✅
- `B's last left` vs `A's first right` → `2 ≤ 5` ✅

Kedua-dua benar → **potongan sah**. Median = `(max kiri + min kanan) / 2 = (3+4)/2 = 3.5` ✅

## Macam Mana Cari Potongan Tanpa Cuba Semua?

**Binary search pada bilangan orang yang diambil dari array yang lebih pendek.**

Katakan awak ambil `i` orang dari A. Maka awak **mesti** ambil `half - i` orang dari B — sebab bahagian kiri perlu **separuh** jumlah orang.

Selepas pilih `i`, check dua pasangan silang:

- **`A's last left > B's first right`** → awak ambil **terlalu banyak** dari A → gerak **kiri** (ambil kurang)
- **`B's last left > A's first right`** → awak ambil **terlalu sedikit** dari A → gerak **kanan** (ambil lebih)
- **Kedua-dua okay** → jumpa potongan ✅

## Edge Case: Potongan Ambil Kosong atau Semua

Kalau potongan **ambil nobody** dari satu array (atau **semua**), tiada neighbor di satu side.

**Penyelesaian:** Anggap ada orang dengan tinggi **minus infinity** di far left, dan **plus infinity** di far right. Jadi perbandingan masih works.

- `i = 0` → `aLeft = -∞` (tiada elemen kiri dari A)
- `i = m` → `aRight = +∞` (tiada elemen kanan dari A)

## Kenapa Laju?

Setiap langkah **buang separuh** kemungkinan potongan → ambil masa **~log(saiz array lebih pendek)** langkah.

---

# 🔵 Bahagian 2: Jawapan Formal

## Pendekatan

**Binary search pada partition array yang lebih pendek.**

## Definisi

- `nums1` = array **lebih pendek** (swap kalau perlu)
- `m = |nums1|`, `n = |nums2|`, dengan **`m ≤ n`**
- `half = ⌊(m + n + 1) / 2⌋` — saiz bahagian kiri
- Partition: `i ∈ [0, m]` (elemen dari nums1), `j = half - i` (elemen dari nums2)

## Empat Nilai Sempadan

| Nilai | Maksud | Kalau sempadan |
|-------|--------|----------------|
| **`aLeft`** | `nums1[i-1]` | `i = 0` → `-∞` |
| **`aRight`** | `nums1[i]` | `i = m` → `+∞` |
| **`bLeft`** | `nums2[j-1]` | `j = 0` → `-∞` |
| **`bRight`** | `nums2[j]` | `j = n` → `+∞` |

## Syarat Potongan Sah

**`aLeft ≤ bRight` DAN `bLeft ≤ aRight`**

Sebab setiap array dah tersusun, **dua check ni sahaja cukup** untuk guarantee semua elemen kiri ≤ semua elemen kanan.

## Hasil

- **`m + n` ganjil** → median = `max(aLeft, bLeft)`
- **`m + n` genap** → median = `(max(aLeft, bLeft) + min(aRight, bRight)) / 2`

## Peraturan Search

- **`aLeft > bRight`** → `hi = i - 1` (ambil kurang dari nums1)
- **`bLeft > aRight`** → `lo = i + 1` (ambil lebih dari nums1)

## Kenapa `j` Sentiasa Dalam Range?

Sebab **`m ≤ n`**:
- `half - m ≥ 0` → `j ≥ 0`
- `half ≤ n` → `j ≤ n`

Jadi `j ∈ [0, n]` untuk **setiap** `i ∈ [0, m]`. **Inilah sebabnya kita search array lebih pendek** — kalau search array panjang, `j` boleh jadi negatif atau melebihi `n`.

---

# 💻 Kod

```javascript
function findMedianSortedArrays(nums1, nums2) {
  if (nums1.length > nums2.length) return findMedianSortedArrays(nums2, nums1);

  const m = nums1.length;
  const n = nums2.length;
  const half = Math.floor((m + n + 1) / 2);
  let lo = 0;
  let hi = m;

  while (lo <= hi) {
    const i = Math.floor((lo + hi) / 2);
    const j = half - i;

    const aLeft  = i === 0 ? -Infinity : nums1[i - 1];
    const aRight = i === m ? Infinity  : nums1[i];
    const bLeft  = j === 0 ? -Infinity : nums2[j - 1];
    const bRight = j === n ? Infinity  : nums2[j];

    if (aLeft <= bRight && bLeft <= aRight) {
      if ((m + n) % 2 === 1) return Math.max(aLeft, bLeft);
      return (Math.max(aLeft, bLeft) + Math.min(aRight, bRight)) / 2;
    }
    if (aLeft > bRight) hi = i - 1;
    else lo = i + 1;
  }
  throw new Error("Input arrays must be sorted");
}
```

---

# 🔍 Trace Contoh 1: `[1,3]` dan `[2]`

**Swap** supaya nums1 lebih pendek: `nums1 = [2]`, `nums2 = [1,3]`. `m = 1`, `n = 2`.

`half = ⌊(1+2+1)/2⌋ = ⌊4/2⌋ = 2`. `lo = 0`, `hi = 1`.

**Iterasi 1:** `i = ⌊(0+1)/2⌋ = 0`, `j = 2 - 0 = 2`.

- `aLeft = -∞` (i=0)
- `aRight = nums1[0] = 2`
- `bLeft = nums2[1] = 3`
- `bRight = +∞` (j=n=2)

Check: `aLeft ≤ bRight` → `-∞ ≤ +∞` ✅. `bLeft ≤ aRight` → `3 ≤ 2` ❌.

**`bLeft > aRight`** → `lo = i + 1 = 1`.

**Iterasi 2:** `i = ⌊(1+1)/2⌋ = 1`, `j = 2 - 1 = 1`.

- `aLeft = nums1[0] = 2`
- `aRight = +∞` (i=m=1)
- `bLeft = nums2[0] = 1`
- `bRight = nums2[1] = 3`

Check: `2 ≤ 3` ✅ dan `1 ≤ +∞` ✅ → **valid!**

Total = 3 → **ganjil** → median = `max(2, 1) = 2` ✅

---

# 🔍 Trace Contoh 2: `[1,2]` dan `[3,4]`

`m = 2`, `n = 2`. `half = ⌊(2+2+1)/2⌋ = ⌊5/2⌋ = 2`. `lo = 0`, `hi = 2`.

**Iterasi 1:** `i = 1`, `j = 1`.

- `aLeft = 1`, `aRight = 2`
- `bLeft = 3`, `bRight = 4`

Check: `1 ≤ 4` ✅, `3 ≤ 2` ❌ → **`bLeft > aRight`** → `lo = 2`.

**Iterasi 2:** `i = ⌊(2+2)/2⌋ = 2`, `j = 0`.

- `aLeft = nums1[1] = 2`, `aRight = +∞`
- `bLeft = -∞`, `bRight = nums2[0] = 3`

Check: `2 ≤ 3` ✅, `-∞ ≤ +∞` ✅ → **valid!**

Total = 4 → **genap** → median = `(max(2, -∞) + min(+∞, 3)) / 2 = (2 + 3) / 2 = 2.5` ✅

---

# 🔍 Edge Case: `nums1 = []`, `nums2 = [5]`

`m = 0`, `n = 1`, `half = ⌊(0+1+1)/2⌋ = 1`. `lo = 0`, `hi = 0`.

`i = 0`, `j = 1`.

- `aLeft = -∞`, `aRight = +∞` (kedua-dua sentinel sebab m=0)
- `bLeft = nums2[0] = 5`, `bRight = +∞` (j=n=1)

Check: `-∞ ≤ +∞` ✅, `5 ≤ +∞` ✅ → **valid!**

Total = 1 → **ganjil** → median = `max(-∞, 5) = 5` ✅

---

# ⚡ Kompleksiti

| Metrik | Nilai |
|--------|-------|
| **Masa** | **O(log min(m, n))** — dalam requirement O(log(m+n)) |
| **Ruang** | **O(1)** — tiada array tambahan |

---

# 🔀 Alternatif: Merge dengan Two Pointers

**O(m+n)** — lebih simple, tapi **tak meet requirement**.

```javascript
function findMedianSortedArrays(nums1, nums2) {
    const merged = [];
    let i = 0, j = 0;
    while (i < nums1.length && j < nums2.length) {
        if (nums1[i] <= nums2[j]) merged.push(nums1[i++]);
        else merged.push(nums2[j++]);
    }
    while (i < nums1.length) merged.push(nums1[i++]);
    while (j < nums2.length) merged.push(nums2[j++]);
    
    const mid = Math.floor(merged.length / 2);
    if (merged.length % 2 === 1) return merged[mid];
    return (merged[mid - 1] + merged[mid]) / 2;
}
```

**Bila guna:** Kalau interviewer tak strict tentang complexity, atau untuk **verify** jawapan binary search.

---

# ⚠️ Kesilapan Biasa

| Kesilapan | Kenapa Salah |
|-----------|--------------|
| **Binary search array lebih panjang** | `j` boleh jadi **negatif** atau **melebihi n** → out of bounds |
| **Lupa infinity sentinels** | `i = 0` → `nums1[-1]` → `undefined` → comparison salah |
| **Guna `half = ⌊(m+n)/2⌋`** | Untuk **ganjil**, bahagian kiri jadi **terlalu kecil** → median salah. Betul: `⌊(m+n+1)/2⌋` |
| **Tak swap supaya m ≤ n** | Kalau search array panjang, `j` out of range |
| **Check `aLeft ≤ bRight` sahaja** | Perlu **dua** check — `aLeft ≤ bRight` **dan** `bLeft ≤ aRight` |
| **Return `max(aLeft, bLeft)` untuk genap** | Untuk genap, perlu **purata** max kiri dan min kanan |
| **Lupa `Math.floor` untuk `i`** | JavaScript `/` bagi float → `nums1[i]` undefined |

---

# 🧠 Ringkasan Pantas

| Bahagian | Inti Pati |
|----------|-----------|
| **Idea** | Jangan merge — cari potongan (cut) yang bahagi kiri/kanan betul |
| **Syarat potongan** | `aLeft ≤ bRight` DAN `bLeft ≤ aRight` |
| **Search** | Binary search `i` (bilangan dari nums1) — `j = half - i` automatik |
| **Search array pendek** | Sebab `j` sentiasa dalam range `[0, n]` |
| **`half`** | `⌊(m+n+1)/2⌋` — `+1` penting untuk kes ganjil |
| **Sentinel** | `-∞` untuk sempadan kiri, `+∞` untuk sempadan kanan |
| **Median ganjil** | `max(aLeft, bLeft)` |
| **Median genap** | `(max(aLeft, bLeft) + min(aRight, bRight)) / 2` |
| **Arah search** | `aLeft > bRight` → gerak kiri (`hi = i-1`); `bLeft > aRight` → gerak kanan (`lo = i+1`) |
| **Complexity** | O(log min(m,n)) masa, O(1) ruang |
| **Alternatif** | Merge two pointers O(m+n) — simple tapi tak meet requirement |