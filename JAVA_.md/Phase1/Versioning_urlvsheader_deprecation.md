## VERSIONING - URL VS HEADER, DEPRECATION

Kebanyakan API, ada banyak version adalah melalui URL itu sendiri (kita panggil URL PATH VERSIONING) parktikal yang bagus sebab lebih jelas, mudah di cache, dan senang untuk didibugg. 
kepelbagaian version melalui header lebih sesuai untuk penggunaan API berasaskan SDK (SOFTWARE DEVELOPMENT KEY) yang sentiasa berubah.
Apapun strategi, cara handle deprecation (shutdown) yang sesuai bergantung pada header HTTP standart. (Deprecation, Sunset, dan Link)

# PERBANDINGAN PERUBAHAN API PADA URL VS HEADER

Senang nak cam : URL better, HEADER tak berapa jelas
caching dan routing : URL senang (NATIVE), HEADER lebih kompleks
rest purity: URL in debate, HEADER lebih kuat
maintenance :URL banyak cabang, berubah2. HEADER satu je, senang nak urus
kegunaan sesuai : URL API umum, platform B2B, dan update yang jarang berlaku. HEADER, internal service, backend app mudah alih, dan API berasaskan SDK.

# BEST PRACTICE FOR DEPRECATION API

1. elakkan perubahan besar terlebih dahulu : kembangkan api secara additive. daripada reconstructure semula, atau padam field, tambah field baru supaya user sedia ada boleh pakai mcm biasa.
2. gunakan HTTP HEADER standard : lepas dah ready satu versi ready untuk deprecation (shutdown), sediakan tiga header standard ni pada setiap response versi tersebut:
    - Deprecation (RFC 9745): inform that version tak akan diguna pakai lagi
    - sunset (RFC 8594): nyatakan tarikh dan masa tepat (pakai format http) bila endpoint itu akan berhenti berfungsi
    - Link : redirect ke link baharu yang dah ready untuk dipakai
3. Jalankan versi secara serentak : old version dan new version, jalan sekali sepanjang tempoh pertukaran.
4. Pantau trafik dan tutup secara keseluruhan : trace api keys yang masih gunakan versi lama dan contact user sebelum tarikh tamat. selepas sunset, tukar status kepada 410 GONE serta mesej jelas tentang perubahan berlaku, bukan 404.
