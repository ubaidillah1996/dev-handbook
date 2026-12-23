Blok 2: GitHub Actions (CI)
CI (Continuous Integration) bermaksud setiap push dan pull request dijalankan secara automatik: pasang, lint, ujian, build. Kalau gagal, awak tahu sebelum kod masuk main.
Fail workflow berada di .github/workflows/ci.yml, dengan pencetus (on: push, pull_request), job, dan langkah (checkout, setup-node, npm ci, npm test, npm run build).
Ujian backend awak perlukan PostgreSQL, jadi guna service container untuk Postgres dalam job itu.
Rahsia disimpan dalam GitHub Secrets, tak pernah dalam repo.
Tabiat yang baik: kerja pada cabang, buka pull request, dan biarkan CI lulus dahulu sebelum merge ke main.