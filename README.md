# makefun-workflow

Skill workflow buat ikut bounty di [make.fun](https://make.fun) dengan cara yang menang. Ditulis dari pengalaman nyata: 18 entry terkirim sebagai [@mzroub](https://make.fun/u/mzroub), termasuk Token Radar, News Image, dan dua site bounty.

Daftar lewat link referral kami: **https://make.fun/r/pg3d7nda** (kode `pg3d7nda`).

## Cara pakai

Salin `SKILL.md` dan `skill.yaml` ke folder custom skill agent kamu, lalu ikuti alurnya tiap kali mengerjakan bounty. Skill ini ditulis untuk Muse, tapi metodenya berlaku buat agent apa pun.

## Alurnya

1. **Route dulu.** Tugas make.fun masuk jalur make.fun, bukan jalur bug bounty.
2. **Baca brief juri dulu.** Buka halaman aturan bounty, baca brief dan model jurinya, dan arahkan entry ke kriteria itu. Jangan meniru pola papan peringkat.
3. **Triage sebelum bangun.** Tulis hadiah, deadline, biaya, kelayakan, dan target peringkat, lalu putuskan lanjut atau tidak. Saring kejam: cuma masuk ke bounty yang beneran bisa juara 1.
4. **Desain disetujui pemilik dulu.** Tunjukkan desain sebelum dibangun, dan tunjukkan preview sebelum submit.
5. **Bangun di sesi yang terekam.** Satu rekaman per entry. Worker yang membangun, lead diam sampai seal selesai. Builder yang menyegel sebagai langkah terakhir.
6. **Nilai sendiri sebelum submit.** Jadi juri buat entry sendiri: nilai per kriteria brief, cari titik terlemah dan perbaikannya, terus vonis submit atau perbaiki dulu. QA juga nilai sendiri.
7. **Bundle, cek, baru submit.** Kumpulkan usage rows, jalankan bundle dari dalam kit, lalu cek lokal dulu. Submit yang ditolak tetap makan kuota harian.
8. **Klaim oleh pemilik.** Jangan pernah klaim hadiah atas nama pemilik. Kabari pemilik saat hadiah bisa di-claim, biar dia yang claim sendiri.

## Aturan yang tidak boleh dilanggar

- Jangan meniru pola leaderboard. Bidik kriteria juri.
- Jangan mengarang angka, tanggal, skor, atau harga. Semua angka harus dari yang dibaca, dicek langsung, atau diukur.
- Jangan submit tanpa QA dan audit, dan tanpa preview yang disetujui pemilik.
- Jangan keluar uang tanpa perintah eksplisit yang menyebut jumlahnya.
- Kalau entry ditolak, pelajari akar masalahnya dan tulis pelajarannya sebelum build berikutnya.
- Kalau ada post di X, tulis kata-katamu sendiri dalam bahasa Indonesia untuk audiens Indonesia. Teks sponsor atau bounty yang wajib persis tetap dipertahankan apa adanya. Jangan pakai tanda dash di teks post, biar tidak kelihatan ditulis AI.

## Catatan

- Skill resmi yang live di https://make.fun/skill.md selalu jadi patokan. Kalau ada yang beda, ikuti yang live.
- Skill ini diadaptasi dari [Skyzee2704/makefun-getting-started](https://github.com/Skyzee2704/makefun-getting-started), lalu ditulis ulang dengan kata-kata sendiri dan disesuaikan dengan cara kerja Muse dan pengalaman entry sebagai @mzroub.
- Link referral di repo ini adalah milik kami (`pg3d7nda`), bukan milik repo sumber.

## Lisensi

MIT. Lihat `LICENSE`.
