# CI/CD Lab — belajar CI/CD beneran di repo ini

Repo ini udah punya `.github/workflows/ci.yml` yang hijau. Doc ini jalur belajarnya:
6 level, tiap level satu konsep, satu praktik, satu hal yang lo harus bisa jelasin.

Aturannya: **jangan cuma baca — jalanin, lihat hasil run-nya, beres-beres lagi.**
Semua perintah dijalankan di WSL (`bash -lic 'cd ~/projects/todo && ...'`).

Cheatsheet yang dipakai sepanjang lab:

```bash
gh run list --limit 5          # daftar run terakhir
gh run view <run-id>           # status job + annotation
gh run view <run-id> --log-failed   # log cuma bagian yang gagal
gh run watch $(gh run list --limit 1 --json databaseId --jq '.[0].databaseId')
gh workflow run ci.yml --ref master  # trigger manual (setelah Level 1)
```

---

## Level 1 — anatomi: file YAML yang jalan di server orang

**Konsep.** CI file punya 4 bagian: *event* (`on:` — kapan jalan), *job* (dikerjain
di "mesin" terpisah, bisa paralel), *step* (perintah di dalam job), *runner*
(VM `ubuntu-latest` yang dibuat baru tiap run lalu dihapus).
Binding-nya: `on: push` → job frontend + job backend **jalan paralel di 2 VM berbeda**
→ tiap step dijalankan berurutan di VM-nya sendiri.

**Praktik sekarang.** Di repo ini kamu sudah punya trigger push + pull_request.
Sekarang buka `.github/workflows/ci.yml`, lalu buka hasil run-nya
(https://github.com/sapta0587/todo/actions), klik salah satu job, klik step `npm ci`.
Perhatiin: 2 job jalan barengan (durasi total = yang paling lama, bukan jumlah keduanya).

**Cek sendiri:** tambahin `workflow_dispatch:` di bawah `on:` (sejajar dengan `pull_request:`),
commit, push, lalu dari UI tab Actions → pilih CI → tombol **Run workflow**.
Sekarang kamu bisa nge-run CI tanpa push kode.

**Harus bisa jawab:** bedanya `on: push` vs `workflow_dispatch`? Kenapa 2 job paralel lebih
cepat dari 1 job gabungan — dan kapan justru 1 job lebih bagus (hint: balapan build, biaya runner)?

---

## Level 2 — merah: CI gunanya justru buat gagal cepat

**Konsep.** Nilai CI bukan "otomatisasi", tapi **memotong feedback loop dari berabad-abad
jadi 1 menit**. Yang penting: cara baca run merah. Yang gagal itu *step* mana, bedakan
"kode kamu rusak" vs "workflow-nya yang salah".

**Praktik.** Sengaja rusakin `frontend/src/main.jsx` (misal hapus 1 tanda kurung), push:
- Berapa lama sampai goal-nya kelihatan? (harusnya <1 menit)
- Job apa yang merah? Job satunya hijau atau ikut merah? Kenapa?
- Baca errornya pakai `gh run view <id> --log-failed`, baru `git revert`/perbaiki, push, lihat ijo lagi.

**Bonus:** rusakin `backend/index.js` → lihat job backend gagal di step *smoke test* (server
nyala, tapi API-nya ga sesuai) vs gagal di `npm ci` (dependency rusak). Dua jenis merah yang beda.

**Harus bisa jawab:** bedanya error build vs error test? Kenapa "hijau di lokal, merah di CI" sering terjadi?

---

## Level 3 — gate: PR yang nggak bisa di-merge kalau merah

**Konsep.** CI tanpa *branch protection* cuma laporan. Gate-nya ada di repo settings:
status check wajib → tombol merge mati kalau merah.

**Praktik.** GitHub UI → Settings → Branches → add rule untuk `master`:
require status checks = `Frontend build (Vite)` + `Backend smoke test (API)`, centang
require PR sebelum merge. Lalu coba praktikkan: bikin branch → rusakin kode → push → buka PR →
lihat PR merah dan merge ke-lock → perbaiki → merge ke-buka.

Lewat CLI alternatif: `gh pr create --fill` lalu `gh pr checks <no>`.

**Harus bisa jawab:** kenapa push langsung ke master (di repo privat yang rame) dianggap haram?
Apa itu "required status check" dan siapa yang bisa mengubahnya?

---

## Level 4 — pipeline: job yang butuh job lain, artifact, cache

**Konsep.** Pipeline = dependency antar job (`needs:`). Artifact = hasil build yang dikirim ke luar
runner (runner dihapus setelah selesai). Cache = `actions/cache`/`cache: npm` untuk percepat `npm ci`.

**Praktik.** Tambah job ke-3 di `ci.yml`:

```yaml
  docker-build:
    name: Docker images build
    runs-on: ubuntu-latest
    needs: [frontend-build, backend-smoke]   # nunggu dua-duanya udah ijo
    steps:
      - uses: actions/checkout@v7
      - run: docker build -t todo-backend:ci ./backend
      - run: docker build -t todo-frontend:ci ./frontend
```

Plus di job frontend tambahin `- uses: actions/upload-artifact@v7` dengan `path: frontend/dist`,
lalu download artifact-nya dari UI tab run. Bandingin waktu run sebelum/sesudah `cache: npm`.

**Harus bisa jawab:** kalau frontend merah, `docker-build` jalan atau nggak? Apa bedanya `needs:`
dengan cuma urutan step? Kapan cache malah bikin masalah (hint: lockfile berubah)?

---

## Level 5 — CD: dari "build hijau" jadi "rilis beneran"

**Konsep.** CD dua rasa: *Delivery* = pipeline nyiapin rilis, tapi deploy tetap manusia yang
tekan tombol. *Deployment* = otomatis sampai production. Multipastiin rilis = **version tag**,
bukan push ke master. Inilah kenapa CI dan CD dipisah: CI tiap push, CD cuma saat rilis.

**Praktik.** Bikin `.github/workflows/release.yml` yang dipicu tag `v*`:

```yaml
name: Release
on:
  push:
    tags: ['v*']

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker build -t ghcr.io/${{ github.repository }}-backend:${GITHUB_REF_NAME} ./backend
          docker build -t ghcr.io/${{ github.repository }}-frontend:${GITHUB_REF_NAME} ./frontend
          docker push ghcr.io/${{ github.repository }}-backend:${GITHUB_REF_NAME}
          docker push ghcr.io/${{ github.repository }}-frontend:${GITHUB_REF_NAME}
```

Pakai `GITHUB_TOKEN` yang disediain GitHub — tidak perlu bikin secret sendiri, dan token
itu otomatis cuma berlaku di repo ini (credentials memang tidak boleh disimpan di repo).
Setelah jalan: paketnya muncul di `github.com/users/sapta0587/packages`. Bikin tag → push tag:
`git tag v0.1.0 && git push origin v0.1.0`.

**Harus bisa jawab:** beda `GITHUB_TOKEN` vs secret yang kamu isi sendiri? Kenapa deploy
sebaiknya dipicu tag, bukan push ke master? Kalau ada perubahan yang bikin jelek tapi CI hijau,
apa yang dilindungi gate? (jawaban: CI melindungi *kerusakan mekanis*, bukan kualitas desain.)

---

## Level 6 — opsional: deploy ke staging, approvals, rollback

Kalau udah nyampe sini dan mau lanjut: bikin job deploy ke Render/Fly.io (free tier) pakai
`environment: staging` + *required reviewers* di settings → berarti bebannya *delivery* (tombol
manual). Catat juga: kalo rilis rusak, rollback = tag versi lama, bukan revert lalu build ulang.

---

## Catatan realistis (jangan dijadiin agama)

- Repo kecil: satu workflow CI (build + smoke) sudah cukup — jangan gede-gedein.
- Yang bikin CI mahal: job duplikat, `npm ci` tanpa cache, dan test yang flaky.
- CI nggak ngecek "apakah fiturnya bener" — itu tugas test / review / lo sendiri.
- Di Dockerfile frontend repo ini masih `npm run dev` (dev server Vite) — layak diganti
  multi-stage build + `nginx` kalau mau produksi. Itu PR terpisah, bukan PR CI.
