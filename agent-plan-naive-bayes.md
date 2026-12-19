# Rencana Pengerjaan Bertahap: Sistem Pakar Naive Bayes

> Dokumen ini adalah instruksi untuk agen AI. Kerjakan **satu langkah saja per giliran**, lalu berhenti dan tunggu perintah "lanjut" dari saya.

## Aturan kerja untuk agen (WAJIB)

1. Kerjakan **hanya satu langkah** per giliran. Jangan melompat ke langkah berikutnya.
2. Setelah selesai satu langkah, tulis ringkasan singkat: file apa yang dibuat/diubah dan cara mengeceknya.
3. Setelah itu **berhenti** dan tanya: "Lanjut ke langkah berikutnya?"
4. Jangan menambah fitur di luar yang tertulis di langkah.
5. Jangan menyimpan hasil diagnosis user publik ke database (lihat bagian Konteks).
6. Kalau ada yang ambigu, tanya dulu, jangan menebak.
7. Gunakan bahasa Indonesia untuk semua teks antarmuka (label, pertanyaan, pesan).

## Konteks aplikasi

Aplikasi web sistem pakar dengan metode **Naive Bayes** untuk satu kasus: **diagnosis masalah kualitas foto**.

Stack: **Laravel, Livewire, Filament, MySQL**.

Dua sisi aplikasi:

- **Admin** (login, role `admin`, lewat panel Filament): mengelola data pakar, yaitu hipotesis beserta prior dan solusi, gejala (pertanyaan), dan nilai likelihood.
- **Public** (tanpa login, lewat Livewire): menjawab pertanyaan Ya/Tidak, lalu melihat hasil diagnosis.

Aturan penting:

- Hanya **satu kasus**, jadi tidak perlu tabel kasus/tema.
- Hasil perhitungan user publik **tidak disimpan** (tidak ada riwayat). Jawaban dan hasil hanya hidup di state komponen Livewire dan hilang saat halaman di-refresh atau ditutup.
- Jawaban **Tidak** memakai **cara sederhana**: gejala yang dijawab Tidak **dilewati** (tidak dikalikan).

## Rumus (cara sederhana)

Untuk tiap hipotesis Hi, dengan gejala yang dijawab **Ya** saja:

```
Skor(Hi) = P(Hi) × P(E1|Hi) × P(E2|Hi) × ... (hanya gejala "Ya")
Peluang(Hi) = Skor(Hi) / jumlah Skor semua hipotesis
```

Diagnosis = hipotesis dengan peluang terbesar.

## Data contoh (untuk seeder)

Hipotesis dan prior:

- H1 Blur, prior 0,30. Solusi: naikkan shutter speed, pakai tripod, fokus ulang.
- H2 Noise, prior 0,25. Solusi: turunkan ISO, tambah cahaya, pakai noise reduction.
- H3 Pencahayaan buruk, prior 0,25. Solusi: tambah lampu/flash, naikkan exposure, atur ulang sudut cahaya.
- H4 White balance salah, prior 0,20. Solusi: atur white balance manual (Auto/Daylight/Tungsten), koreksi warna saat edit.

Gejala (pertanyaan):

- E1: Apakah objek di foto terlihat tidak tajam?
- E2: Apakah ada bintik atau grain di foto?
- E3: Apakah foto terlihat terlalu gelap?
- E4: Apakah warna foto kekuningan atau kebiruan?
- E5: Apakah foto diambil di tempat minim cahaya (malam/dalam ruangan)?

Likelihood P(E|H), urutan E1, E2, E3, E4, E5:

- H1 Blur: 0,9 / 0,1 / 0,2 / 0,1 / 0,3
- H2 Noise: 0,3 / 0,9 / 0,6 / 0,1 / 0,8
- H3 Pencahayaan buruk: 0,2 / 0,4 / 0,9 / 0,2 / 0,7
- H4 White balance: 0,1 / 0,1 / 0,2 / 0,9 / 0,2

Contoh uji: user menjawab Ya untuk E2, E3, E5 → skor H1 = 0,0018, H2 = 0,1080, H3 = 0,0630, H4 = 0,0008, total = 0,1736 → Noise 62,2%, Pencahayaan buruk 36,3%, Blur 1,0%, White balance 0,5%.

---

## Langkah 0: Setup proyek

- Buat proyek Laravel baru (versi stabil terbaru).
- Install Livewire dan Filament, lalu konfigurasi koneksi MySQL di `.env`.
- Pastikan halaman default Laravel jalan dan panel Filament terbuka di `/admin`.

Selesai jika: `php artisan serve` jalan tanpa error dan `/admin` menampilkan halaman login Filament.

## Langkah 1: Database dan model

- Tambah kolom `role` (default `user`) di tabel `users`.
- Buat tabel dan model:
  - `hypotheses`: `code`, `name`, `prior` (decimal), `solution` (text)
  - `symptoms`: `code`, `question`
  - `likelihoods`: `hypothesis_id`, `symptom_id`, `value` (decimal 0 sampai 1), unik per pasangan hipotesis-gejala
- Buat relasi Eloquent antar model.
- **Jangan** membuat tabel riwayat/hasil diagnosis.

Selesai jika: `php artisan migrate` sukses dan relasi bisa dites lewat tinker.

## Langkah 2: Seeder

- Buat seeder untuk data contoh di atas (4 hipotesis, 5 gejala, 20 likelihood).
- Buat seeder satu akun admin (email dan password dikirim lewat `.env` atau dicantumkan di ringkasan, bukan hardcode rahasia di repo publik).

Selesai jika: `php artisan migrate:fresh --seed` sukses dan data muncul di database.

## Langkah 3: Akses admin Filament

- Batasi akses panel Filament hanya untuk user dengan `role = admin` (lewat `canAccessPanel`).
- User non-admin tidak boleh masuk panel.

Selesai jika: admin bisa login ke `/admin`, user non-admin ditolak.

## Langkah 4: Resource Filament untuk data pakar

- Resource **Hipotesis**: kode, nama, prior, solusi. Beri validasi prior antara 0 dan 1.
- Resource **Gejala**: kode dan pertanyaan.
- Kelola **likelihood** per hipotesis (misalnya lewat relation manager di Hipotesis), dengan validasi nilai antara 0 dan 1.
- Tampilkan peringatan di halaman Hipotesis jika total prior tidak sama dengan 1.

Selesai jika: admin bisa menambah, mengubah, dan menghapus semua data pakar dari panel.

## Langkah 5: Service perhitungan Naive Bayes

- Buat class service (misalnya `NaiveBayesService`) yang menerima daftar ID gejala yang dijawab **Ya**.
- Mengembalikan array hasil terurut dari peluang terbesar: hipotesis, skor, peluang (persen), dan solusi.
- Aturan: gejala Tidak **dilewati**. Jika tidak ada gejala dipilih atau total skor 0, kembalikan hasil kosong yang bisa ditangani UI.
- Tulis unit test memakai contoh uji di atas (Noise 62,2%).

Selesai jika: unit test lulus.

## Langkah 6: Halaman publik (Livewire, tanpa login)

- Buat komponen Livewire pada route publik (tanpa middleware auth).
- Tampilkan semua pertanyaan dari tabel `symptoms` dengan pilihan Ya/Tidak (default Tidak).
- Tombol "Diagnosa" memanggil service dari Langkah 5.
- Belum perlu mempercantik tampilan hasil.

Selesai jika: user tanpa login bisa menjawab dan tombol Diagnosa memanggil service tanpa error.

## Langkah 7: Tampilan hasil

- Tampilkan diagnosis utama (peluang terbesar) beserta solusinya.
- Tampilkan 3 hasil teratas dengan persentase.
- Jika tidak ada gejala dipilih, tampilkan pesan agar user memilih minimal satu gejala.
- Tombol "Ulangi" mereset jawaban dan hasil.
- Pastikan **tidak ada** penulisan ke database saat diagnosa.

Selesai jika: hasil tampil benar, Ulangi berfungsi, dan tabel database tidak berubah setelah diagnosa.

## Langkah 8: Pengujian dan perapian

- Tes manual dengan contoh uji (E2, E3, E5 → Noise 62,2%).
- Tes edge case: tanpa gejala, semua Tidak, semua Ya.
- Tes bahwa admin mengubah prior atau likelihood dan hasil publik ikut berubah.
- Rapikan tampilan dengan Tailwind (responsif untuk HP).
- Tulis README singkat: cara install, seed, dan login admin.

Selesai jika: semua tes lulus dan aplikasi siap didemokan.
