kerja yang ambil tugas lama (panjang a.k.a Long Running Work) mcm big report, processing video atau hantar email secara bulk, gunakan cara 'ASYNCHRONOUS REQUEST-REPLY WITH HTTP 202 ACCEPTED", return URL status "Polling endpoint", dan return to background worker melalui "message queue".

FLOW :

Pakai Async with http status -> return URL -> return to background through "message queue".

tujuan : elak http connecting dari timeout, elak di hack, dan sistem kekal responsif.

1. Architecture Flow

- First Request = "Post/api/v1/reports". client hantar request, api sahkan input, cipta data rekod baru dengan status "pending" dalam server dan hantar tugasa ke queue contoh background workder REDIS/BULLMQ, RABBITMQ, SQS.

- Fast Response = "202 accepted". Api balas status kod tersebut bersama header "location" , untuk semak url status dan "retry-after".

- Background Worker = worker ambik tugasan kat queue, tukar status kepada PROCESSING, jalankan kerja berat, dan kemas kini hasil sama ada "COMPLETED" atau "FAILED". (sama ada tugasan complete atau fail)

- Semak status "Get/api/v1/reports/{jobId}".

2. STANDARD RESPONSE HTTP

A. Response request yang pertama (202 accepted) 
sertakan header location untuk bagitau client kat mana status boleh semak dan retry-after untuk kawal polling.

HTTP/1.1 202 Accepted
Content-Type: application/json
Location: /api/v1/jobs/job_8f92a1b4
Retry-After: 5

{
  "jobId": "job_8f92a1b4",
  "status": "PENDING",
  "statusUrl": "/api/v1/jobs/job_8f92a1b4"
}


B. Response time kerja masih sedang dijalankan (200 ok)

HTTP/1.1 200 OK
Content-Type: application/json
Retry-After: 5

{
  "jobId": "job_8f92a1b4",
  "status": "PROCESSING",
  "progress": 65,
  "updatedAt": "2027-01-01T09:50:12Z"
}

C. RESPON BILA KERJA SELESAI (200 ATAU 303 SEE OTHER)
returnkan sekali 200 serta 'resultURL' atau 303 see other's header untuk redirect ke source yang dah siap.

{
  "jobId": "job_8f92a1b4",
  "status": "COMPLETED",
  "resultUrl": "/api/v1/reports/download/rep_9912.pdf",
  "completedAt": "2027-01-01T09:50:45Z"
}


3. CONTOH KOD (NODE.JS / EXPRESS + BULLMQ)

Bahagian 1 : API Endpoint (POST & GET STATUS)

import express from 'express';
import { Queue } from 'bullmq';
import crypto from 'crypto';

const app = express();
app.use(express.json());

const reportQueue = new Queue('report-generation', { connection: { host: 'localhost', port: 6379 } });

// 1. Terima tugasan & pulangkan 202 Accepted
app.post('/api/v1/reports', async (req, res) => {
  const jobId = `job_${crypto.randomUUID()}`;
  const statusUrl = `/api/v1/jobs/${jobId}`;

  // Simpan rekod awal dalam DB (Status: PENDING)
  await db.jobs.create({ id: jobId, status: 'PENDING', progress: 0 });

  // Masukkan tugasan ke dalam queue untuk diproses oleh worker
  await reportQueue.add('generate-pdf', { jobId, userId: req.body.userId }, {
    jobId, // Mengelakkan duplikasi tugasan (Idempotency)
    attempts: 3, // Cuba semula jika gagal
    backoff: { type: 'exponential', delay: 2000 }
  });

  res
    .status(202)
    .setHeader('Location', statusUrl)
    .setHeader('Retry-After', '5')
    .json({ jobId, status: 'PENDING', statusUrl });
});

// 2. Endpoint untuk client menyemak status (Polling)
app.get('/api/v1/jobs/:jobId', async (req, res) => {
  const job = await db.jobs.findById(req.params.jobId);

  if (!job) {
    // Gunakan format RFC 9457 Problem Details jika tidak dijumpai
    return res.status(404).setHeader('Content-Type', 'application/problem+json').json({
      type: 'https://example.com',
      title: 'Job Not Found',
      status: 404,
      detail: 'ID tugasan tidak wujud atau telah tamat tempoh.'
    });
  }

  if (job.status === 'PENDING' || job.status === 'PROCESSING') {
    res.setHeader('Retry-After', '5');
  }

  return res.status(200).json(job);
});


Bahagian 2: Background Worker (proses berasingan)

perlu diasingkan supaya beban CPU/ memori tidak menganggu server API utama.

import { Worker } from 'bullmq';

const worker = new Worker('report-generation', async (job) => {
  const { jobId, userId } = job.data;

  try {
    // Kemas kini status kepada PROCESSING
    await db.jobs.update(jobId, { status: 'PROCESSING', progress: 10 });

    // Simulasi kerja berat (cth: kueri data besar & jana PDF)
    const fileUrl = await generateHeavyPdfReport(userId, async (pct) => {
      await db.jobs.update(jobId, { progress: pct });
    });

    // Tandakan selesai
    await db.jobs.update(jobId, {
      status: 'COMPLETED',
      progress: 100,
      resultUrl: fileUrl
    });

  } catch (error) {
    // Log ralat penuh secara dalaman, simpan mesej selamat sahaja dalam DB
    console.error(`[Job ${jobId}] Gagal:`, error);
    await db.jobs.update(jobId, {
      status: 'FAILED',
      errorDetail: 'Gagal menjana laporan. Sila cuba sebentar lagi.'
    });
    throw error; // Supaya BullMQ boleh mencuba semula (retry) jika perlu
  }
}, { connection: { host: 'localhost', port: 6379 } });

