# Longest Palindromic Substring — Dua Jawapan

---

# 🟢 Jawapan 1: Versi Mudah Faham

## Apa Itu Palindrome?

**Palindrome** = string yang **sama bila dibaca depan atau belakang**.

- `"madam"` → depan: m-a-d-a-m, belakang: m-a-d-a-m ✅ sama
- `"racecar"` → ✅
- `"aba"` → ✅
- `"bb"` → ✅
- `"abc"` → ❌ (belakang: "cba", lain)

## Idea Utama: Kembang dari Tengah

Setiap palindrome ada **tengah (center)**. Dari tengah, kita **kembang ke kiri dan kanan** — selagi aksara kiri == aksara kanan.

**Dua jenis tengah:**

1. **Tengah di aksara** → palindrome **ganjil** (contoh: `"aba"` — tengah di `'b'`)
2. **Tengah di celah antara dua aksara** → palindrome **genap** (contoh: `"abba"` — tengah antara `'b'` dan `'b'`)

**Kenapa dua jenis?** Sebab palindrome boleh ganjil (`"aba"` = 3 aksara) atau genap (`"abba"` = 4 aksara). Kalau kita cuma check tengah di aksara, kita akan **terlepas** semua palindrome genap.

**Jumlah tengah:** Untuk string panjang `n`:
- `n` tengah di aksara (indeks 0, 1, ..., n-1)
- `n-1` tengah di celah (antara 0-1, 1-2, ..., (n-2)-(n-1))
- Total = **2n-1 tengah**

Untuk setiap tengah, kembang dan track yang paling panjang.

---

## Contoh 1: `"abba"` (Genap — Paling Jelas)

String: `a b b a` (indeks 0,1,2,3)

**Cuba setiap tengah:**

| Tengah | Kembang | Hasil |
|--------|---------|-------|
| indeks 0 (`a`) | kiri: tiada | `"a"` (len 1) |
| indeks 1 (`b`) | kiri `a`, kanan `b` → tak sama | `"b"` (len 1) |
| indeks 2 (`b`) | kiri `b`, kanan `a` → tak sama | `"b"` (len 1) |
| indeks 3 (`a`) | kanan: tiada | `"a"` (len 1) |
| **celah 0-1** | `a` vs `b` → tak sama | tiada |
| **celah 1-2** | `b` vs `b` → **sama** ✅ → kembang: `a` vs `a` → **sama** ✅ → kiri habis | **`"abba"` (len 4)** |
| **celah 2-3** | `b` vs `a` → tak sama | tiada |

**Terpanjang:** `"abba"` (len 4) ✅

Perhatikan: **celah 1-2** adalah kunci — `'b'` dan `'b'` sama, kemudian kembang ke `'a'` dan `'a'` sama, dapat `"abba"`.

---

## Contoh 2: `"babad"` (Ganjil — Campuran)

String: `b a b a d` (indeks 0,1,2,3,4)

**Cuba tengah yang menarik:**

| Tengah | Kembang | Hasil |
|--------|---------|-------|
| indeks 1 (`a`) | kiri `b`, kanan `b` → sama ✅ → kiri habis | **`"bab"` (len 3)** |
| indeks 2 (`b`) | kiri `a`, kanan `a` → sama ✅ → kiri `b`, kanan `d` → tak sama | **`"aba"` (len 3)** |
| celah 1-2 | `a` vs `b` → tak sama | tiada |
| celah 2-3 | `b` vs `a` → tak sama | tiada |

**Terpanjang:** `"bab"` (atau `"aba"`) — len 3 ✅

---

## Kenapa Expand Around Center Berkesan?

**Setiap palindrome mesti ada tengah.** Kalau kita cuba **semua kemungkinan tengah** (2n-1 tengah), kita **tak akan terlepas** mana-mana palindrome.

**Kembang:** Dari tengah, banding kiri dan kanan. Kalau sama → kembang lagi. Kalau tak sama → stop. Ini **O(1) per kembang step** — dan setiap tengah boleh kembang sehingga O(n) steps worst case.

**Total:** 2n-1 tengah × O(n) kembang = **O(n²)**. Untuk n ≤ 1000 → ~1,000,000 operations → **cepat** (few ms).

**Kenapa bukan brute force?** Brute force check **semua substring** (n² substring) × check setiap substring O(n) = **O(n³)**. Untuk n=1000 → 1,000,000,000 operations → **terlalu lambat**. Expand around center = O(n²) — **1000x lebih laju**.

---

# 🔵 Jawapan 2: Jawapan Formal (Untuk Submission)

## Pendekatan

**Expand Around Center** — untuk setiap tengah (2n-1 kemungkinan: n di aksara untuk ganjil + n-1 di celah untuk genap), kembang ke kiri dan kanan selagi aksara sama. Track yang paling panjang.

**Kenapa berkesan:** Setiap palindrome ada tengah. Cuba semua tengah → tak terlepas mana-mana palindrome.

## Kod (JavaScript)

```javascript
function longestPalindrome(s) {
    let start = 0;
    let maxLen = 1;

    function expand(left, right) {
        // Kembang selagi aksara kiri == kanan dan dalam bounds
        while (left >= 0 && right < s.length && s[left] === s[right]) {
            left--;
            right++;
        }
        // Selepas loop: [left+1, right-1] adalah palindrome
        const len = right - left - 1;
        if (len > maxLen) {
            maxLen = len;
            start = left + 1;
        }
    }

    for (let i = 0; i < s.length; i++) {
        expand(i, i);      // palindrome ganjil — tengah di aksara i
        expand(i, i + 1);  // palindrome genap — tengah di celah i, i+1
    }

    return s.slice(start, start + maxLen);
}
```

## Trace untuk `s = "babad"`

| `i` | `expand(i, i)` | `expand(i, i+1)` | `maxLen` | `start` |
|-----|---------------|------------------|----------|---------|
| 0 | `left=-1, right=1` → len 1 | `b` vs `a` → len 0 | 1 | 0 |
| 1 | `a` → kembang `b`/`b` → `left=-1, right=3` → len 3 | `a` vs `b` → len 0 | **3** | **0** |
| 2 | `b` → kembang `a`/`a` → `b`/`d` stop → `left=0, right=4` → len 3 | `b` vs `a` → len 0 | 3 | 0 |
| 3 | `a` → kembang `b`/`d` → len 1 | `a` vs `d` → len 0 | 3 | 0 |
| 4 | `d` → len 1 | — | 3 | 0 |

**Hasil:** `s.slice(0, 0+3)` = `"bab"` ✅

## Trace untuk `s = "cbbd"`

| `i` | `expand(i, i)` | `expand(i, i+1)` | `maxLen` | `start` |
|-----|---------------|------------------|----------|---------|
| 0 | `c` → len 1 | `c` vs `b` → len 0 | 1 | 0 |
| 1 | `b` → kembang `c`/`d` → len 1 | `b` vs `b` → kembang `c`/`d` → `left=0, right=3` → len 2 | **2** | **1** |
| 2 | `b` → kembang `b`/`d` → len 1 | `b` vs `d` → len 0 | 2 | 1 |
| 3 | `d` → len 1 | — | 2 | 1 |

**Hasil:** `s.slice(1, 1+2)` = `"bb"` ✅

## ⚡ Kompleksiti

| Metrik | Nilai |
|--------|-------|
| **Masa** | **O(n²)** — 2n-1 tengah, setiap kembang max O(n) |
| **Ruang** | **O(1)** — tiada struktur data tambahan (cuma pointer dan string result) |

**Nota:** Constraint `n ≤ 1000` → O(n²) adalah ~1,000,000 operations → cepat (few ms). Kalau `n` lebih besar (contoh: 100,000), perlu **Manacher's algorithm** — O(n), tapi lebih kompleks.

---

## ⚠️ Perkara Penting

1. **Dua jenis tengah** — `expand(i, i)` untuk **ganjil**, `expand(i, i+1)` untuk **genap**. Kalau lupa genap → **terlepas** `"bb"` dalam `"cbbd"` — gagal.

2. **`len = right - left - 1`** — selepas loop, `left` dan `right` **dah terlebih** keluar (loop stop sebab tak match atau out of bounds). Palindrome sebenar adalah **`[left+1, right-1]`** — panjang = `(right-1) - (left+1) + 1` = `right - left - 1`. **Jangan lupa `-1`**.

3. **`start = left + 1`** — sama sebabnya. Selepas loop, `left` adalah **sebelum** sempadan kiri palindrome.

4. **`maxLen = 1` dan `start = 0`** — initialize untuk kes `s.length == 1` (constraint `1 <= s.length`). Kalau `s` adalah `"a"` → loop tak jalan (n=1, i=0 → expand(0,0) len 1, expand(0,1) out of bounds → len 0) → return `s.slice(0, 1)` = `"a"` ✅.

5. **`s.length == 0`** — constraint tak benarkan (minimum 1), tapi kalau perlu handle: `if (s.length === 0) return "";` sebelum loop.

6. **Tie-breaking** — kalau ada beberapa palindrome dengan panjang sama (contoh: `"bab"` vs `"aba"` dalam `"babad"`), **mana-mana satu okay**. Kod di atas pilih yang **muncul dulu** (sebab `len > maxLen` — bukan `>=`). Kalau nak pilih yang terakhir → tukar ke `>=`.

7. **`slice(start, start + maxLen)`** — JavaScript `slice` tidak termasuk `end` index. Jadi `start + maxLen` betul — pulangkan `maxLen` aksara dari `start`.

8. **Manacher's algorithm** — O(n) — **bukan perlu** untuk constraint ni, tapi **bonus point** kalau interview tanya "boleh improve?" — sebut nama dan idea (transform string dengan `#` untuk handle ganjil + genap seragam, kemudian linear-time DP dengan palindrome radius).