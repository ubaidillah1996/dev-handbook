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

1. Apa Itu Vite
Browser tak boleh run TypeScript, JSX, atau Tailwind terus. Sebab tu perlu build tool untuk tukar source code jadi fail biasa (HTML, JS, CSS).

Vite buat dua kerja:

Dev server

Serve kod kau dengan pantas.

Update page bila kau save (hot module replacement).

Production build

npm run build akan bundle, minify, dan output fail statik ke dalam dist/.

Fail dalam dist/ boleh host kat mana-mana: Cloudflare Pages, S3 + CloudFront, Nginx.

Ni sama macam 12-Factor stage separation:

Development guna dev server.

Production serve build artifact.

2. Dua App, Dua Origin
Backend kau run kat localhost:3000.

Vite dev server run kat localhost:5173.

Browser define origin sebagai scheme + host + port. Jadi dua ni origin berbeza, dan same-origin policy berlaku (rujuk nota Day 2).

Tengok app.ts kau:

Ada express.json() dan routes.

Tapi tiada CORS middleware.

Maksudnya: frontend kat port 5173 yang call backend port 3000 akan blocked oleh browser. Ada dua penyelesaian:

Option A: Vite dev proxy (recommended untuk development)
Browser call /api/files kat port 5173.

Vite forward ke port 3000.

Dari sudut browser, semuanya satu origin.

Jadi tiada masalah CORS dan tiada masalah cookie.

Contoh dalam vite.config.ts:

ts
server: {
  proxy: {
    "/api": {
      target: "http://localhost:3000",
      rewrite: (p) => p.replace(/^\/api/, "")
    }
  }
}
Nota penting: Minta DeepSeek adapt ini ikut route kau, sebab backend kau serve /auth/... dan /files tanpa prefix /api.

Option B: Enable CORS pada backend
Tambah package cors.

Set exact origin (http://localhost:5173) dan credentials: true.

Frontend kena guna credentials: "include" pada setiap request.

Wildcard * origin tak boleh guna dengan credentials.

Untuk production
Design paling bersih: satu origin.

Domain yang sama serve frontend dan proxy /api ke backend.

Ini elak CORS sepenuhnya.

Kalau split across domains, configure CORS dengan exact origins.

3. Cookies, Same-Site, dan CSRF
Session kau guna HttpOnly cookie.

JavaScript tak boleh baca cookie ni.

Sebab tu ia lebih selamat daripada simpan token dalam localStorage, yang mana mana-mana bug XSS boleh curi.

Penting: "Same-site" bukan sama dengan "same-origin".

localhost:5173 dan localhost:3000 adalah origin berbeza, tapi same site (port diabaikan untuk site).

Jadi cookie SameSite=Lax masih dihantar, tapi CORS masih berlaku kecuali kau guna proxy.

Kalau frontend dan API berada di site berbeza:

Contoh: app.example.com dan api.other.com.

SameSite=Lax cookie takkan dihantar pada cross-site fetch.

Kau perlukan SameSite=None; Secure.

Ini buat CSRF protection lebih penting.

CSRF:

Site jahat buat browser kau hantar request dengan cookie kau.

SameSite=Lax block kebanyakan kes.

Untuk extra protection pada state-changing routes: guna CSRF token atau check Origin header.

Jangan lupa bila deploy.

4. Environment Variables dalam Frontend
Vite hanya expose variable yang start dengan VITE_ (contoh: VITE_API_URL) kepada browser.

Nilai tu baked into built JavaScript.

Rule: Tiada apa-apa dalam frontend environment variable yang secret.

Sesiapa boleh buka DevTools dan baca.

API key yang mesti private belongs on the backend.

Ni adalah frontend side of 12-Factor "config in the environment", dengan tambahan rule: browser adalah public place.

5. Suggested Frontend Structure
Letak dalam folder frontend/ dalam repo yang sama.

Ada package.json sendiri.

Backend kau sekarang kat repo root — okay untuk portfolio project.

Pindah ke backend/ kemudian adalah optional.

Real company mungkin guna separate repos atau monorepo tool.

Mention trade-off ni kalau ditanya.

Struktur cadangan:

text
frontend/
  src/
    api/          # fetch wrappers: client.ts, auth.ts, files.ts
    components/   # small reusable pieces (Button, FileRow, Spinner)
    pages/        # one per route (LoginPage, SignupPage, FilesPage)
    features/     # optional: auth/ (AuthContext, hooks), files/
    hooks/        # custom hooks (useFiles, useAuth)
    routes/       # router setup, ProtectedRoute
    types/        # shared TypeScript types
    main.tsx
    App.tsx
  index.html
  vite.config.ts
  tailwind config / index.css
Dua idea untuk diingat:

Central API client (api/client.ts)

Tambah credentials: "include".

Parse JSON.

Tukar error responses jadi typed errors.

Pages tak call fetch terus.

Jadi cookie handling dan error handling duduk kat satu tempat.

Types mirror the API

Define FileItem, User, ApiError yang match dengan backend responses:

id, originalName, mimeType, sizeBytes, createdAt.

6. Tailwind dalam Satu Perenggan
Tailwind bagi utility classes kecil:

flex, p-4, text-sm, rounded, hover:bg-gray-100.

Kau combine dalam JSX, bukan tulis fail CSS.

Build step scan fail kau dan simpan hanya class yang digunakan.

Habits berguna:

Extract repeated patterns into components.

Jangan buat long copy-pasted class strings.

Guna responsive prefixes (md:) untuk layout yang berubah pada skrin besar.

7. Frontend Security Habits
React escapes text by default — ni prevent kebanyakan XSS.

Bahaya utama: dangerouslySetInnerHTML.

Jangan sekali-kali guna dengan user content.

Filename adalah user content.

Jangan percaya frontend untuk authorization.

Sembunyi butang tak protect apa-apa (rujuk nota Day 4).

Jangan log atau display raw error objects yang mungkin ada internal details.

Downloads:

Link ke /files/:id.

Bergantung pada server punya Content-Disposition: attachment header.

1. Typed API Client
Satu function kecil yang semua API call kena lalu:

ts
async function apiFetch<T>(path: string, options: RequestInit = {}): Promise<T> {
  const res = await fetch(path, { credentials: "include", ...options });
  if (!res.ok) {
    const body = await res.json().catch(() => null);
    throw new ApiError(res.status, body?.error?.code, body?.error?.message);
  }
  return res.status === 204 ? (undefined as T) : res.json();
}
Key ideas:

Satu tempat untuk credentials: "include" — tak payah ulang kat setiap fetch.

Satu tempat untuk error parsing — semua error jadi ApiError yang konsisten.

204 (no body) — res.json() akan crash kalau body kosong, jadi handle kes ni khas.

Backend kau ada bentuk error konsisten: { error: { code, message } }. Inilah yang buat parsing senang.

Kaitan kau: Backend kau dah ada error shape tu (Kilo dah setup). Jadi apiFetch ni boleh terus guna body?.error?.code dan body?.error?.message.

2. Auth State dengan Context
App kena tahu "siapa yang login" di semua tempat. Jadi guna AuthContext yang pegang:

user

loading

functions: login, signup, logout

On page load:

Call GET /auth/me.

Kalau 200 → simpan user.

Kalau 401 → user tak login.

Kenapa refresh page masih kekal login?

Sebab cookie adalah memori, bukan React state.

React state hilang bila refresh, tapi cookie kekal.

Bila page load, GET /auth/me baca cookie dan restore user.

Tiga states yang kena model:

loading — tengah check session.

authenticated — dah login.

anonymous — tak login.

Penting: Jangan render login page masa masih loading — nanti nampak flicker (login page sekejap, lepas tu terus ke dashboard). Tunjuk spinner dulu.

Kaitan kau: Backend kau dah ada GET /auth/me dan cookie vault_session. So ni terus match.

3. Protected Routes
tsx
function ProtectedRoute({ children }) {
  const { user, loading } = useAuth();
  if (loading) return <Spinner />;
  if (!user) return <Navigate to="/login" replace />;
  return children;
}
Reminder penting: Ni user experience sahaja. Real protection tetap server yang pulangkan 401 dan 404.

Kaitan kau: Kau dah ada authenticate middleware yang pulangkan 401. Jadi ProtectedRoute ni cuma untuk UX — elak user nampak page yang dia tak boleh akses.

4. Handling 401 Anywhere
Session boleh expire masa user tengah guna page.

Cara handle: Centralize dalam API client — kalau apiFetch nampak 401 dari protected call, clear user state. Lepas tu ProtectedRoute akan redirect ke login.

Jangan tabur handling 401 merata-rata dalam setiap page. Satu tempat je — dalam apiFetch.

Kaitan kau: Session kau ada expiry 7 hari. Kalau expire, GET /auth/me atau call lain akan pulangkan 401. apiFetch boleh catch dan clear state.

5. Forms
Controlled inputs — nilai dalam state (value={...}, onChange={...}).

onSubmit dengan e.preventDefault() — elak page reload.

Disable submit button sementara request tengah running — elak double submission.

Show server validation errors dekat sebelah field.

Backend kau pulangkan details: [{ path, message }].

Map path ke input yang betul.

Client-side validation = convenience sahaja. Server validation adalah yang real.

Login error message: tunjuk server's generic message. Jangan reka mesej yang lebih spesifik (contoh: jangan cakap "email tak wujud" — tu bocor info).

Guna input types dan attributes yang betul:

type="email"

autoComplete="current-password"

Ni bantu password managers dan accessibility.

Kaitan kau: Backend kau guna Zod dan pulangkan details dengan path + message. Frontend boleh map terus.

6. Files Page Flows
List
Fetch on mount dengan useEffect.

Render loading, error, empty, success states.

Empty state penting — contoh: "No files yet, upload one". Sebab new user mula dari kosong.

Upload
ts
const form = new FormData();
form.append("file", file);   // field name must be exactly "file"
await apiFetch("/files", { method: "POST", body: form });
Jangan set Content-Type sendiri.

Browser akan tambah multipart boundary.

Kalau kau taip header sendiri, request rosak — macam yang kau nampak dalam Thunder Client.

Check file size di client (5 MB) — bagi mesej pantas.

Server tetap enforce had tu.

Show progress / "uploading..." state.

Refresh list bila siap.

Kaitan kau: Backend kau guna multer dan field name "file". So form.append("file", file) ni match.

Download
<a href="/files/ID"> works.

Sebab cookie dihantar automatik pada same-origin navigation.

Server punya Content-Disposition: attachment trigger download.

Melalui Vite proxy: pastikan link path match dengan proxied path.

Kaitan kau: Backend kau set Content-Disposition: attachment dengan sanitized filename. Jadi link biasa dah cukup.

Delete
Ask for confirmation — in-page confirm (bukan window.confirm) kalau nak design lebih baik.

Call DELETE.

Remove item dari state atau refetch.

Handle failure — tunjuk error dan kekalkan item.

7. Handling Stale or Racing Requests
Masalah: Kalau component unmount atau new request start sebelum old request habis, old response boleh overwrite newer state.

Fix:

AbortController dalam useEffect cleanup.

Atau guna data library macam TanStack Query (caching, retries, loading/error states).

Nota: TanStack Query bagus untuk belajar selepas kau faham basics. Tapi build first version dengan plain useEffect dulu — supaya kau nampak problem yang library tu solve.

Kaitan kau: Ni relevan bila kau ada list files dan user click cepat-cepat. Race condition boleh buat list tunjuk stale data.

8. Accessibility Basics
Murah dan impressive:

Setiap input ada <label>.

Buttons guna <button>, links guna <a>.

Jangan buat clickable <div>.

Error messages adalah visible text, bukan hanya red border.

Page works dengan keyboard (Tab dan Enter).