# 03 Frontend

## React Basics ##

1. Components & JSX (Blok Lego)
Component: Bayangkan React ni macam Lego. Kau bina UI guna blok-blok kecil (contoh: FileRow, Button, Navbar). Satu komponen ni cuma function JavaScript yang return UI.

JSX: Rupa macam HTML, tapi sebenarnya JavaScript. Contoh: Guna className (bukan class), dan letak expression dalam {}.

2. Props vs State (Barang Parent vs Ingatan Sendiri)
Props: Macam barang yang parent bagi kat anak. Anak cuma boleh tengok dan guna, tak boleh ubah (read-only).

State: Macam ingatan peribadi komponen tu. Boleh berubah (contoh: counter naik, senarai fail bertambah). Bila state berubah, React akan refresh UI (Re-render).

Pantang Larang: Jangan usik state terus (contoh: files.push(x)). Guna setter (contoh: setFiles([...files, x])) supaya React tahu ada perubahan.

3. useEffect (Trigger Lepas Render)
Ni macam hook untuk jalankan kerja selepas UI siap dipaparkan. Selalunya untuk fetch data dari API atau subscribe.

Dependency Array:

[]: Jalan sekali je lepas page load.

[id]: Jalan balik bila nilai id berubah.

4. Lists Need Keys (No. IC untuk List)
Bila kau papar senarai (contoh: list fail) guna .map(), kau WAJIB bagi setiap item satu key yang unik (contoh: file.id).

Kenapa? React guna key ni untuk tahu item mana yang baru ditambah, dibuang, atau dikemas kini. Kalau guna index array je, nanti bila list berubah, React boleh tersalah update UI.

5. Controlled Forms (Input Terikat)
Input jadi controlled bila nilainya disimpan dalam state.

Contoh: <input value={email} onChange={(e) => setEmail(e.target.value)} />

Bila user taip, state email update, dan skrin update ikut state.

Bila submit, guna e.preventDefault() supaya browser tak refresh page.

6. 3 States of Fetching (Jangan Tunjuk Skrin Kosong)
Setiap kali kau fetch data, kau kena handle 3 keadaan:

Loading: Tunjuk spinner atau teks "Loading...".
Error: Tunjuk mesej "Gagal ambil data".
Success: Baru paparkan data.
Jangan jadi beginner yang handle success je.

7. File Input (Upload Fail)
Untuk upload fail, guna FormData.

Penting: Jangan set Content-Type sendiri (macam application/json). Biar browser yang set, sebab dia akan tambah boundary khas untuk multipart/form-data.

8. Cookies & CORS (Frontend)
Sebab session kau guna Cookie, setiap fetch request kena letak credentials: "include".

Kat backend (CORS), kau kena benarkan origin frontend kau yang tepat (tak boleh guna * wildcard kalau guna credentials).

9. React Router & Protected Routes
Router: Map URL ke komponen.

Protected Route: Komponen yang check sama ada user dah login ke belum. Kalau belum, redirect ke /login.

Penting: Ini cuma untuk UI. Keselamatan sebenar tetap kat backend (Server kena pulangkan 401/403 kalau takde akses).

10. Where State Lives (Letak State Kat Mana)
Local State: Guna useState kalau data tu cuma perlu dalam satu komponen je.

Lifted State: Kalau dua komponen adik-beradik perlukan data yang sama, naikkan state ke parent dorang.

Context: Kalau data tu perlu di seluruh aplikasi (contoh: current user).