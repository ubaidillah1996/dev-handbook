## SAVE VS IDOMPETENT

1. SAFE (SELAMAT)

Maksud : request tu tak mengubah data atau keadaan state di server. hanya baca data sahaja.
contoh : GET (dan HEAD, OPTIONS). panggil banyak mana pun, database tetap sama

2. IDEMPOTENT

Maksud : panggil request sama sekali atau 100 kali, kesan akhir pada server tetap sama, walaupun kod status mungkin  berbeza.
contoh : 
    GET : baca data sama berulang kali.
    PUT : kemaskini keseluruhan data. buat 10 kali, hasil sama. umur change to 25, bukan 10 kali, umur tetap 25
    DELETE : pada rekod id 01. kali pertama padam dapat code 200ok. kali kedua dah takde dalam rekod, dapat code 404 not found. tapi kesan akhir pada database teap sama, rekod id 01 dah takde.

3. KENAPA POST & PATCH TAK IDEMPOTENT?

Post : Biasanya cipta data baru. kalau hantar 3 kali, tercipta 3 rekod baru (atau 3 kali transaction)

Patch : Ubah suai sebahagian data. kalau action tu bersifat relatif atau berkaitan. contoh, like 1, klik 3 kali, jadi 3 like, tak kekal sama. tapi boleh jadi idempotent kalau maklumat yang diupdate tu adalah sama.
