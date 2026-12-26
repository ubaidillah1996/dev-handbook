# Longest Substring Without Repeating Characters — Penjelasan & Jawapan

## 📖 Penjelasan Masalah

Diberi string `s`, cari **panjang substring paling panjang** yang **tiada aksara berulang**.

**Kunci:** Ia mesti **substring** — aksara **berturut-turut** dalam string asal. Bukan subsequence (yang boleh skip aksara).

**Contoh:**
- `"abcabcbb"` → `"abc"` (atau `"bca"`, `"cab"`) → panjang **3**
- `"bbbbb"` → `"b"` → panjang **1**
- `"pwwkew"` → `"wke"` → panjang **3** (bukan `"pwke"` — itu subsequence, bukan substring)

---

## 💡 Idea Utama: Sliding Window

Bayangkan **tetingkap (window)** yang bergerak dari kiri ke kanan string. Tetingkap ni sentiasa mengandungi **substring tanpa aksara berulang**.

Dua pointer:
- **`left`** — hujung kiri tetingkap
- **`right`** — hujung kanan tetingkap (bergerak setiap iterasi)

Bila `right` jumpa aksara yang **dah ada dalam tetingkap** — kita **gerakkan `left`** ke kanan (buang aksara berulang dari tetingkap) supaya tetingkap jadi sah semula.

**Cara paling efisien:** Simpan **indeks terakhir** setiap aksara dalam **hash map**. Bila jumpa aksara berulang, terus lompat `left` ke `lastIndex + 1` — tak perlu buang satu-satu.

---

## ✅ Jawapan (JavaScript)

```javascript
function lengthOfLongestSubstring(s) {
    const lastSeen = new Map(); // {aksara: indeks terakhir}
    let left = 0;
    let maxLen = 0;
    
    for (let right = 0; right < s.length; right++) {
        const ch = s[right];
        
        // Kalau aksara ni dah dilihat DAN indeks dia dalam tetingkap semasa
        if (lastSeen.has(ch) && lastSeen.get(ch) >= left) {
            left = lastSeen.get(ch) + 1; // lompat left melepasi aksara berulang
        }
        
        lastSeen.set(ch, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

> ⚠️ **Penting:** Check `lastSeen.get(ch) >= left` — sebab kalau aksara tu dah dilihat **sebelum** tetingkap semasa (di luar tetingkap), ia **tak dikira berulang** dalam tetingkap sekarang. Tanpa check ni, `left` boleh bergerak **ke belakang** — salah.

---

## 🔍 Trace Contoh 1: `s = "abcabcbb"`

| right | ch | lastSeen sebelum | left | Tindakan | Tetingkap | maxLen |
|-------|-----|------------------|------|----------|-----------|--------|
| 0 | a | {} | 0 | set a:0 | `"a"` | 1 |
| 1 | b | {a:0} | 0 | set b:1 | `"ab"` | 2 |
| 2 | c | {a:0,b:1} | 0 | set c:2 | `"abc"` | 3 |
| 3 | a | {a:0,b:1,c:2} | 0 | **a dah ada** (0 ≥ 0) → left = 0+1 = **1** | `"bca"` | 3 |
| 4 | b | {a:0,b:1,c:2,a:3} | 1 | **b dah ada** (1 ≥ 1) → left = 1+1 = **2** | `"cab"` | 3 |
| 5 | c | ... | 2 | **c dah ada** (2 ≥ 2) → left = 2+1 = **3** | `"abc"` | 3 |
| 6 | b | ... | 3 | **b dah ada** (4 ≥ 3) → left = 4+1 = **5** | `"cb"` | 3 |
| 7 | b | ... | 5 | **b dah ada** (6 ≥ 5) → left = 6+1 = **7** | `"b"` | 3 |

Hasil: **3** ✅

---

## 🔍 Trace Contoh 3: `s = "pwwkew"`

| right | ch | left | Tetingkap | maxLen |
|-------|-----|------|-----------|--------|
| 0 | p | 0 | `"p"` | 1 |
| 1 | w | 0 | `"pw"` | 2 |
| 2 | w | **2** (w dah ada di 1) | `"w"` | 2 |
| 3 | k | 2 | `"wk"` | 2 |
| 4 | e | 2 | `"wke"` | **3** |
| 5 | w | **3** (w dah ada di 2) | `"kew"` | 3 |

Hasil: **3** ✅

---

## 🐢 Alternatif: Guna `Set` (Window Sliding Klasik)

```javascript
function lengthOfLongestSubstring(s) {
    const seen = new Set();
    let left = 0;
    let maxLen = 0;
    
    for (let right = 0; right < s.length; right++) {
        // Buang aksara dari kiri sampai tiada duplicate
        while (seen.has(s[right])) {
            seen.delete(s[left]);
            left++;
        }
        seen.add(s[right]);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    
    return maxLen;
}
```

Ini lebih mudah difahami — tapi `Map` versi tadi **slightly lebih laju** sebab lompat `left` terus, tak buang satu-satu.

---

## ⚡ Kompleksiti

| Metrik | Nilai |
|--------|-------|
| **Masa** | O(n) — setiap aksara dimasukkan ke map sekali, `right` bergerak sekali |
| **Ruang** | O(min(n, k)) — `k` = saiz set aksara (untuk English letters + digits + symbols, kira-kira 128) |

---

## 💡 Perkara Penting untuk Diingat

1. **Sliding window** — corak penting untuk banyak masalah substring/subarray. Kalau soalan sebut "substring" + "tanpa berulang" / "maksimum" / "minimum" — fikir sliding window.

2. **Check `lastSeen.get(ch) >= left`** — kesilapan paling biasa. Tanpa ia, `left` boleh undur ke belakang dan bagi jawapan salah.

3. **Substring ≠ subsequence** — `"pwke"` dalam `"pwwkew"` adalah subsequence (boleh skip), tapi **bukan substring** (mesti berturut-turut). Soalan ni minta substring.

4. **Hash map simpan indeks terakhir** — lebih efisien dari `Set` + `while` loop sebab lompat terus.

5. **Edge case:** `s = ""` → return `0`. Kod di atas handle ni naturally (loop tak jalan, `maxLen = 0`).