# Zigzag Conversion — Dua Jawapan

---

# 🟢 Jawapan 1: Versi Mudah Faham

## Apa Itu Zigzag Pattern?

Bayangkan awak **tulis huruf** pada kertas, tapi **bergerak** macam ular:
- **Turun** baris demi baris (0 → 1 → 2 → ... → numRows-1)
- Bila sampai **bawah**, **naik balik** (numRows-1 → ... → 2 → 1 → 0)
- Bila sampai **atas**, **turun balik** (berulang)

Kemudian awak **baca ikut baris** (baris 0 dulu, kemudian baris 1, ...) — **dari kiri ke kanan** — dan gabungkan.

## Contoh `"PAYPALISHIRING"` dengan `numRows = 3`

Tulis huruf satu per satu, ikut gerakan ulang-alik:

| Huruf | Baris | Kenapa |
|-------|-------|--------|
| P | 0 | Mula di atas |
| A | 1 | Turun |
| Y | 2 | Turun — sampai bawah, **tukar arah** |
| P | 1 | Naik |
| A | 0 | Naik — sampai atas, **tukar arah** |
| L | 1 | Turun |
| I | 2 | Turun — tukar arah |
| S | 1 | Naik |
| H | 0 | Naik — tukar arah |
| I | 1 | Turun |
| R | 2 | Turun — tukar arah |
| I | 1 | Naik |
| N | 0 | Naik — tukar arah |
| G | 1 | Turun |

**Susun dalam grid:**

```
Baris 0:  P   _   A   _   H   _   N
Baris 1:  A   P   L   S   I   I   G
Baris 2:  Y   _   I   _   R   _
```

**Baca ikut baris (dari kiri ke kanan):**
- Baris 0: `P A H N` → `"PAHN"`
- Baris 1: `A P L S I I G` → `"APLSIIG"`
- Baris 2: `Y I R` → `"YIR"`

**Gabung:** `"PAHNAPLSIIGYIR"` ✅

## Idea Utama: Simulate

**Jangan cuba kira formula** — **simulate** terus apa yang mata awak nampak:

1. **Buat `numRows` bekas (array of strings)** — satu untuk setiap baris
2. **Mula di baris 0**, arah = **turun (+1)**
3. Untuk **setiap huruf** dalam `s`:
   - **Tambah huruf tu** ke bekas baris semasa
   - **Gerak** ke baris seterusnya ikut arah
   - Kalau **sampai atas (baris 0)** → tukar arah jadi **turun**
   - Kalau **sampai bawah (baris numRows-1)** → tukar arah jadi **naik**
4. **Gabungkan** semua bekas dari baris 0 hingga numRows-1

## Kes Khas Penting

- **`numRows == 1`** → setiap huruf di baris 0 → output = input. **Return `s` terus**.
- **`numRows >= s.length`** → setiap huruf dapat baris sendiri (tiada "naik" — sebab dah habis huruf sebelum sampai bawah). Output = input. **Return `s`**.

Kenapa `numRows >= s.length` boleh return `s`? Sebab:
- Baris 0 → 1 huruf pertama
- Baris 1 → 1 huruf kedua
- ... seterusnya turun, tapi huruf habis sebelum sampai bawah
- Kemudian baca ikut baris = sama dengan input

---

# 🔵 Jawapan 2: Jawapan Formal (Untuk Submission)

## Pendekatan

**Simulate** dengan array `rows` saiz `numRows`. Untuk setiap aksara, append ke `rows[currentRow]`, kemudian gerak `currentRow` ikut `direction` (+1 turun, -1 naik). Tukar `direction` bila `currentRow` sampai 0 atau `numRows-1`. Akhir sekali, join semua rows.

## Kod (JavaScript)

```javascript
function convert(s, numRows) {
    // Edge case: 1 row atau lebih rows daripada huruf → output = input
    if (numRows === 1 || numRows >= s.length) return s;

    const rows = Array.from({ length: numRows }, () => []);
    let currentRow = 0;
    let direction = 1;  // +1 turun, -1 naik

    for (const ch of s) {
        rows[currentRow].push(ch);

        // Gerak ke baris seterusnya
        if (currentRow === 0) {
            direction = 1;       // di atas → kena turun
        } else if (currentRow === numRows - 1) {
            direction = -1;      // di bawah → kena naik
        }
        currentRow += direction;
    }

    // Gabung semua rows dari baris 0 hingga numRows-1
    return rows.map(row => row.join("")).join("");
}
```

## Trace untuk `s = "PAYPALISHIRING"`, `numRows = 3`

| Iterasi | `ch` | `currentRow` (sebelum) | `direction` (sebelum) | Append | `currentRow` (selepas) | `direction` (selepas) |
|---------|------|------------------------|------------------------|--------|------------------------|------------------------|
| 0 | P | 0 | +1 | rows[0] = [P] | 1 | +1 |
| 1 | A | 1 | +1 | rows[1] = [A] | 2 | +1 |
| 2 | Y | 2 (bawah) | +1 | rows[2] = [Y] | 1 | **-1** |
| 3 | P | 1 | -1 | rows[1] = [A,P] | 0 | -1 |
| 4 | A | 0 (atas) | -1 | rows[0] = [P,A] | 1 | **+1** |
| 5 | L | 1 | +1 | rows[1] = [A,P,L] | 2 | +1 |
| 6 | I | 2 (bawah) | +1 | rows[2] = [Y,I] | 1 | **-1** |
| 7 | S | 1 | -1 | rows[1] = [A,P,L,S] | 0 | -1 |
| 8 | H | 0 (atas) | -1 | rows[0] = [P,A,H] | 1 | **+1** |
| 9 | I | 1 | +1 | rows[1] = [A,P,L,S,I] | 2 | +1 |
| 10 | R | 2 (bawah) | +1 | rows[2] = [Y,I,R] | 1 | **-1** |
| 11 | I | 1 | -1 | rows[1] = [A,P,L,S,I,I] | 0 | -1 |
| 12 | N | 0 (atas) | -1 | rows[0] = [P,A,H,N] | 1 | **+1** |
| 13 | G | 1 | +1 | rows[1] = [A,P,L,S,I,I,G] | 2 | +1 |

**Rows akhir:**
- `rows[0]` = `P A H N` → `"PAHN"`
- `rows[1]` = `A P L S I I G` → `"APLSIIG"`
- `rows[2]` = `Y I R` → `"YIR"`

**Gabung:** `"PAHN" + "APLSIIG" + "YIR"` = `"PAHNAPLSIIGYIR"` ✅

## ⚡ Kompleksiti

| Metrik | Nilai |
|--------|-------|
| **Masa** | **O(n)** — satu laluan, setiap aksara diproses sekali. Join rows = O(n) (jumlah semua panjang = n) |
| **Ruang** | **O(n)** — `rows` simpan semua aksara (jumlah = n) |

**Nota:** `rows` menggunakan array of arrays (bukan string concatenation) untuk elak **O(n²)** dari string concat. Setiap `push` adalah **O(1)** amortized, dan `join` akhir adalah **O(n)** total.

---

## ⚠️ Perkara Penting

1. **`numRows === 1` atau `numRows >= s.length`** → **return `s` terus**. Tanpa check ini:
   - `numRows = 1` → `currentRow` akan sentiasa 0, tapi check `currentRow === numRows - 1` (0 === 0) → tukar direction jadi -1 → `currentRow` jadi -1 → **out of bounds**!
   - `numRows >= s.length` → masih works dengan code di atas (tiada out of bounds), tapi **bazir** buat rows array besar dan loop. Return terus lebih clean.

2. **Check `currentRow === 0` dulu, baru `currentRow === numRows - 1`** — kenapa? Untuk `numRows = 2`, `numRows - 1 = 1`. Bila `currentRow = 0`, check pertama jadi **direction = +1** (turun). Bila `currentRow = 1`, check kedua jadi **direction = -1** (naik). **Urutan check penting** — kalau terbalik, bila `currentRow = 0` dan `numRows - 1 = 0` (numRows = 1, tapi dah handle awal), boleh overlap. Untuk `numRows >= 2`, dua check ini **mutually exclusive** (0 ≠ numRows-1), jadi tak matters, tapi check 0 dulu lebih **natural** (mula dari atas).

3. **Update `direction` SEBELUM `currentRow += direction`** — kalau tak, untuk `numRows = 3`, huruf ke-4 (`P`, selepas `Y` di baris 2) akan append ke baris **2** lagi (sebab direction belum tukar). Check `currentRow === numRows - 1` **selepas** append tapi **sebelum** gerak — ini betul.

4. **Guna `array of arrays` bukan string concat** — `rows[currentRow] += ch` akan **O(n)** setiap kali (string immutable). Untuk n=1000, O(n²) worst case. `push` ke array adalah **O(1)** amortized.

5. **`Array.from({ length: numRows }, () => [])`** — jangan guna `Array(numRows).fill([])` — itu akan **share reference yang sama** untuk semua rows! Semua push akan pergi ke array yang sama → **bug**. `Array.from` dengan factory function cipta **array baru** untuk setiap row.

6. **`for (const ch of s)`** — iterate **aksara** (bukan indeks), lebih clean. Untuk string ASCII, ini sama dengan `s[i]`. Untuk Unicode (emoji), `for...of` handle **codepoints** dengan betul (bukan surrogate pairs).

7. **Alternative: math-based approach** — untuk setiap baris `r`, huruf datang dari indeks `r`, `2*(numRows-1) - r`, `2*(numRows-1) + r`, ... (cycle length = `2 * (numRows - 1)`). **O(n)** juga, tapi **lebih complex** dan **susah nak explain**. Untuk interview, **simulate approach** adalah **pilihan lebih baik** — lebih mudah faham, less bug-prone, dan sama complexity.

8. **Constraint check** — `1 <= s.length <= 1000` dan `1 <= numRows <= 1000`. Kod di atas handle semua constraint — output maksimum 1000 aksara → memory **O(1)** practically (few KB).