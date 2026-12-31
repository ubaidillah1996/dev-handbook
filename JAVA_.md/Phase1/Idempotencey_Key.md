## IDEMPOTENCY KEY

satu kaedah pengecaman unik (UUID V4) yang dihantar oleh user dalam header HTTP (idempotency_key) supaya permintaan POST boleh dicuba semula (retry) dengan selamat tanpa melakukan operasi yang sama banyak kali . contoh transaction duit.

# BAGAIMANA CORAK INTI BERFUNGSI (STRIPE WAY)

1. client create atau jana kunci dulu : sebelum hantar request POST. Akan ada unik id, dan akan masuk ke dalam header:

contoh :
http
POST /api/payments HTTP/1.1
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

2. server akan semak key atau unik id tu :  server dapat request, semak kunci dah ada dalam data atau Redis.

- kalau belum: (first request) server lock kunci tu, continue proses dan save keputusan atau output (http sataus code + response boy) ke dalam data dan response ke client (based on client request).
- kalau dah ada : (contoh:retry request). cuma cek, dan response mcm biasa.

# CARA HANDLE EDGE CASES (KES-KES TERTENTU)

Sebab ? nak kena make sure sistem sekuriti itu berfungsi dan kebal.
so make sure ada tiga benda utama :

    1. PERMINTAAN SERENTAK (CONCURRENCY) : client hantar retry sebelum request pertama selesai.
    CARA HANDLE : bagi response status 409 conflict (atau tunggu jap) supaya tak berlaku transaksi bertindih (race condition).

    2. PAYLOAD BERBEZA UNTUK KUNCI YANG SAMA (UUID V4): client pakai kunci sama, tapi jumlah atau request berbeza (contoh: nak tranfser 50, retry nak tranfer 500)
    CARA HANDLE : bandingkan hash request body, kalau tak sama, tolak dengan status 422 unprocessable entity atau 400 bad request.

    3. SERVER ERROR ATAU CLIENT ERROR : transaction fail , tak complete.
    CARA HANDLE : 4XX default, supaya output sama bila user retry. 5XX default untuk server crash, padam kunci unik id supaya client boleh cuba semula.

# CONTOH KOD (PSEUDOCODE / NODE.JS + REDIS)

async function handlePayment(req, res) {
    const idempotencyKey = req.headers['idempotency-key'] ;
    if (!idempotencyKey) {
        return res.status(400).json({error: 'Header Idempotency-Key diperlukan'});
    }

    const requestHash = hashPayload(req.body); //contoh SHA-256 daripada request body
    const cahceKey = `idemp:${idempotencyKey}`;

    // 1. cuba kunci key dalam Redis (SET NX = set if not Exists)
    const isNew = await redis.set(cacheKey, JSON.stringify({
        status : `PROCESSING`,
        requestHash
    }), `NX`, `EX`, 86400): // tamat selepas tempoh 24 jam

    // 2. Jika key sudah wujud
    if (!isNew) {
        const existingRecord = JSON.parse(await redis.get(cacheKey));

        // semak jika payload berbeza
        if(existingRecord.requestHash !== requestHash) {
            return res.status(422).json({error : 'Payload tidak sepadan dengan Idempotency-Key})
        }

        // Jika permintaan masih berjalan
        if(existingRecord.status === 'PROCESSING'){
            return res.status(409).json({error : 'Permintaan sedang diproses. Sila cuba sebentar lagi})
        }

        // Jika sudah selesai, pulangkan respons asal terus dari cache
        return res.status(existingRecord.httpStatus).json(existingRecord.responseBody);
    }

    // 3. Proses transaksi sebenar (jika permintaan baru)
    try {
        const paymentResult = await processPaymentGateway(req.body);
        const responseBody = {success : true, transactionId: PaymentResult.id};

        // simpan result akhir dalam Redis
        await redis.set(cacheKey, JSON.stringify({
            status: 'COMPELTED',
            requestHash,
            httpStatus: 201,
            responseBody

        }), `EX`, 86400);

        return res.status(201).json(responseBody);

    } catch(error){
        // jika server error (500),  padam key supaya client boleh retry semula
        await redis.del(cacheKey);
        return res.status(500).json({error: 'Internal Server Errror});
    }
}

# GOOD PRACTICE

1. TTL (TEMPOH EXPIRED) : jangan simpan key selamanya. stripe padam kunci secara automatik selepas 24 jam untuk jimatkan storage.
2. SKOP KUNCI : gabungkan "user_id" atau "merchant_id" bersama kunci unik UUID V4. supaya dua pengguna berbeza tidak bertembung kalau digeneratekan kunci yang sama.
3. TRANSAKSI PANGKALAN DATA (ACID): kalau taknak pakai redis, boleh pakai idempotency_key dalam POSTGRESQL/MYSQL dan pakai databsase transaction (BEGIN..COMMIT) supaya rekod transaction dan kunci key disimpan serentak.