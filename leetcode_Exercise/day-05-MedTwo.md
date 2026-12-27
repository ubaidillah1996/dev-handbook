# Median of Two Sorted Arrays — Dua Jawapan

---

# 🟢 Jawapan 1: Versi Mudah Faham (Contoh Simple)

## Apa Itu Median?

Median = **nilai tengah** bila semua nombor disusun.

- **Bilangan ganjil** → nilai tengah tepat. Contoh: `[1, 2, 3]` → median = `2`
- **Bilangan genap** → purata dua nilai tengah. Contoh: `[1, 2, 3, 4]` → median = `(2+3)/2 = 2.5`

## Kenapa Tak Merge Terus?

Cara paling mudah: **gabungkan** dua array, susun, ambil tengah.

```
nums1 = [1, 2]
nums2 = [3, 4]
Gabung = [1, 2, 3, 4]  →  median = (2+3)/2 = 2.5
```

Tapi ini **O(m+n)** — kita baca **semua** elemen. Soalan minta **O(log(m+n))** — jauh lebih laju. Jadi kita tak boleh baca semua.

## Idea Utama: Potong (Partition)

Bayangkan kita **potong** kedua-dua array jadi dua bahagian: **kiri** dan **kanan**.

**Syarat potongan betul:**
- **Semua** elemen dalam "kiri" (dari kedua-dua array) **≤ semua** elemen dalam "kanan"
- Saiz "kiri" = **separuh** dari total (atau separuh + 1 untuk ganjil)

Kalau potongan betul — **median ada di sempadan** antara kiri dan kanan. Kita tak perlu susun semua!

### Contoh 1: Genap — `nums1 = [1, 2]`, `nums2 = [3, 4]`

Total = **4 elemen** → "kiri" mesti ada **2 elemen**.

**Cuba potong:**

```
nums1:  1 | 2          kiri nums1 = [1],    kanan nums1 = [2]
nums2:  3 | 4          kiri nums2 = [3],    kanan nums2 = [4]
```

**Semak:**
- Kiri semua: `[1, 3]` → **max = 3**
- Kanan semua: `[2, 4]` → **min = 2**
- **3 > 2** → ❌ **SALAH** — ada elemen kiri lebih besar dari elemen kanan

**Gerakkan potongan nums1 ke kanan** (ambil lebih banyak dari nums1):

```
nums1:  1, 2 |         kiri nums1 = [1, 2],  kanan nums1 = []
nums2:  | 3, 4         kiri nums2 = [],      kanan nums2 = [3, 4]
```

**Semak:**
- Kiri semua: `[1, 2]` → **max = 2**
- Kanan semua: `[3, 4]` → **min = 3**
- **2 ≤ 3** → ✅ **BETUL!**

**Median** = purata **max(kiri)** dan **min(kanan)** = `(2 + 3) / 2` = **2.5** ✅

### Contoh 2: Ganjil — `nums1 = [1, 3]`, `nums2 = [2]`

Total = **3 elemen** → "kiri" mesti ada **2 elemen** (separuh + 1).

**Cuba potong:**

```
nums1:  1 | 3          kiri nums1 = [1],     kanan nums1 = [3]
nums2:  2 |            kiri nums2 = [2],     kanan nums2 = []
```

**Semak:**
- Kiri semua: `[1, 2]` → **max = 2**
- Kanan semua: `[3]` → **min = 3**
- **2 ≤ 3** → ✅ **BETUL!**

**Median** (ganjil) = **max(kiri)** = **2** ✅

## Kenapa Boleh Guna Binary Search?

Perhatikan: bila potongan **terlalu ke kanan** dalam nums1 → max(kiri) jadi **terlalu besar** → kena gerak **ke kiri**.

Bila potongan **terlalu ke kiri** → min(kanan) jadi **terlalu kecil** → kena gerak **ke kanan**.

Ini **monotonic** — jadi kita boleh **binary search** untuk cari potongan yang betul. **Tak perlu cuba semua potongan** — cuma **log(m)** cubaan.

**Kunci:** Kita binary search **potongan dalam nums1 sahaja**. Sebaik potongan nums1 ditentukan (`i`), potongan nums2 (`j`) **automatik** ditentukan:

```
j = totalLeft - i
```

Sebab total elemen "kiri" mesti sama — kalau nums1 ambil `i` elemen, nums2 mesti ambil `j` elemen supaya `i + j = totalLeft`.

---

# 🔵 Jawapan 2: Jawapan Formal (Untuk Submission)

## Pendekatan

**Binary search pada partition array yang lebih kecil.**

1. Pastikan `nums1` adalah array **lebih kecil** (swap kalau perlu) — supaya binary search pada `m` (bukan `n`).
2. Total elemen "kiri" = `(m + n + 1) / 2` (floor).
3. Binary search `i` = bilangan elemen dari `nums1` dalam "kiri". `j = totalLeft - i` = bilangan dari `nums2`.
4. Potongan **valid** bila:
   - `nums1[i-1] ≤ nums2[j]` (max kiri nums1 ≤ min kanan nums2)
   - `nums2[j-1] ≤ nums1[i]` (max kiri nums2 ≤ min kanan nums1)
5. Kalau valid:
   - **Ganjil** → median = `max(nums1[i-1], nums2[j-1])`
   - **Genap** → median = `(max(kiri) + min(kanan)) / 2`
6. Kalau `nums1[i-1] > nums2[j]` → potongan terlalu ke kanan → `right = i - 1`
7. Kalau `nums2[j-1] > nums1[i]` → potongan terlalu ke kiri → `left = i + 1`

**Sentinel:** Guna `-Infinity` bila `i == 0` atau `j == 0` (tiada elemen kiri), dan `Infinity` bila `i == m` atau `j == n` (tiada elemen kanan) — supaya perbandingan sentiasa sah.

## Kod (JavaScript)

```javascript
function findMedianSortedArrays(nums1, nums2) {
    // Pastikan nums1 adalah array lebih kecil
    if (nums1.length > nums2.length) {
        [nums1, nums2] = [nums2, nums1];
    }
    
    const m = nums1.length;
    const n = nums2.length;
    const totalLeft = Math.floor((m + n + 1) / 2);
    
    let left = 0;
    let right = m;
    
    while (left <= right) {
        const i = Math.floor((left + right) / 2); // potongan nums1
        const j = totalLeft - i;                   // potongan nums2
        
        // Sentinel untuk sempadan
        const nums1Left  = i === 0 ? -Infinity : nums1[i - 1];
        const nums1Right = i === m ?  Infinity : nums1[i];
        const nums2Left  = j === 0 ? -Infinity : nums2[j - 1];
        const nums2Right = j === n ?  Infinity : nums2[j];
        
        if (nums1Left <= nums2Right && nums2Left <= nums1Right) {
            // Potongan betul
            if ((m + n) % 2 === 1) {
                // Ganjil — median adalah max kiri
                return Math.max(nums1Left, nums2Left);
            } else {
                // Genap — purata max kiri dan min kanan
                return (Math.max(nums1Left, nums2Left) + Math.min(nums1Right, nums2Right)) / 2;
            }
        } else if (nums1Left > nums2Right) {
            // Terlalu ke kanan dalam nums1
            right = i - 1;
        } else {
            // Terlalu ke kiri dalam nums1
            left = i + 1;
        }
    }
    
    return 0; // tak akan sampai sini untuk input sah
}
```

## Kompleksiti

| Metrik | Nilai |
|--------|-------|
| **Masa** | **O(log(min(m, n)))** — binary search pada array lebih kecil |
| **Ruang** | **O(1)** — tiada array tambahan |

**Nota:** Constraint kata `m + n ≤ 2000` — jadi O(m+n) pun sebenarnya lulus. Tapi soalan **explicitly** minta O(log(m+n)), jadi kita bagi yang optimal. Ini yang interviewer nak nampak.

## Perkara Penting

1. **Binary search pada array lebih kecil** — `O(log(min(m,n)))`, bukan `O(log(max(m,n)))`. Swap dulu kalau perlu.
2. **`totalLeft = (m + n + 1) / 2`** — `+1` penting untuk kes ganjil. Contoh: total 3 → `(3+1)/2 = 2` (kiri ada 2, kanan ada 1).
3. **Sentinel `±Infinity`** — elak `undefined` access bila `i == 0` atau `i == m`. Kod jadi bersih tanpa banyak `if`.
4. **Semak dua syarat** — `nums1Left ≤ nums2Right` **dan** `nums2Left ≤ nums1Right`. Kedua-dua mesti benar.
5. **Arah binary search** — `nums1Left > nums2Right` bermakna **terlalu banyak** dari nums1 dalam kiri → gerak `right` ke kiri. Sebaliknya → gerak `left` ke kanan.