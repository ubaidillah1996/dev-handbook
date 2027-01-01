
untuk sistem API yang berskala besar atau data yang kerap berubah, 'Keyset Pagination (cursor-based) dengan stable sort dan cap limit' adalah pilihan paling bagus, sebab ia kekalkan prestasi (0(1) menggunakan indeks)  dan mengelakkan data bertindih atau tercicir.

## PERBANDINGAN : OFFSET VS KEYSET PAGINATION

# OFFSET PAGINATION (LIMIT / OFFSET)

- CARA KERJA : skip baris pertama (offset 100000 limit 20)
- BIG DATA : agak perlahan. server data tetap baca dan kira baris yang diskip.
- REAL TIME : tak konsisten. kalau data baru masuk, data lama akan beralih dan muncul di page seterusnya.
- JUMP TO PAGE : boleh terus jump ke page yang dicari.

# KEYSET / CURSOR PAGINATION (WHERE + LIMIT)

- CARA KERJA : ambil rekod based on tanda terakhir (WHERE id < 500 LIMIT 20) , mcm sql 
- BIG DATA : sangat laju. terus lompat ke rekod menggunakan B-TREE index.
- REAL TIME : konsisten. cursor kekal ditempat sama kalau ada tambahan data baru
- JUMP TO PAGE : tak boleh. hanya boleh "next" navigation sahaja.

# CAP LIMIT (HAD MAKSIMUM)

always set cap limit untuk parameter atau "pageSize" di bahagian backend untuk elak DOS atau kehabisan memory apabila user hantar ?limit=10000000

jika user minta 500, paksa pergi ke had limit 100

const DEFAULT_LIMIT = 20;
const MAX_LIMIT = 100;

// Mengehadkan nilai input pengguna
const requestedLimit = parseInt(req.query.limit, 10) || DEFAULT_LIMIT;
const safeLimit = Math.min(Math.max(requestedLimit, 1), MAX_LIMIT);


# STABLE SORT DENGAN TIEBREAKER

susunan sorting yang tidak mempunyai "nilai unik" akan menyebabkan rekod hilang atau berulang kali pada halaman. kerana beberapa timestamp mungkin sama. berulang.

untuk jadikan sorting itu stable, gabungkan dengan "tiebreaker" / nilai unik untuk sorting seperti id (primary key atau UUID v7)

CONTOH SQL (KEY + STABLE SORT)

SELECT id, amount, created_at
FROM orders
WHERE (created_at, id) < ('2027-01-01 08:00:00', 450)
ORDER BY created_at DESC, id DESC // unik id (primary key)
LIMIT 20;

# FORMAT BAGI RESPONS API YANG DIGALAKKAN

gabungkan cursor dalam format Base64 supaya server data tak expose kepada user.

{
  "data": [
    { "id": 450, "amount": 120.50, "created_at": "2027-01-01T08:00:00Z" }
  ],
  "pagination": {
    "limit": 20,
    "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNy0wMS0wMVQwODowMDowMFoiLCJpZCI6NDUwfQ==", // cursor yang masukkan sekali
    "has_more": true
  }
}

- SERVER DATA : Postgresql, Mysql, mongoDB
- FRAMEWORK BACKEND : Laravel, Node.js, Spring Boot, Go