# Administrasi Guru Kelas V A

Aplikasi administrasi guru kelas (perencanaan, pelaksanaan, penilaian, rapor, kokurikuler) untuk SD Negeri Dukuh 2, Kabupaten Serang.
Satu berkas `index.html`, tanpa server, tanpa instalasi. Isian awal: profil sekolah, profil guru, 34 murid Kelas V A, dan daftar mata pelajaran.

## Cara memasang di GitHub Pages
1. Buka github.com, klik **New repository**, beri nama, misalnya `administrasi-guru-5a`.
2. Pilih **Public** dan centang **Add a README file**.
3. Klik **Add file > Upload files**, unggah `index.html` dan `.nojekyll`, lalu **Commit changes**.
4. Buka **Settings > Pages**, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Alamatnya: `https://NAMA-AKUN.github.io/NAMA-REPOSITORI/`

## Penyimpanan data
- Data tersimpan di peramban pada perangkat yang dipakai. Pakai selalu peramban dan perangkat yang sama, jangan membuka mode penyamaran.
- Kelas 5A dan 5B memakai tempat simpan yang terpisah, jadi keduanya aman dibuka di peramban yang sama.
- Buat cadangan rutin: **Pengaturan > Cadangan lewat Berkas > Cadangkan ke Berkas (.json)**.

## Yang perlu dilengkapi di Pengaturan
- Logo sekolah (opsional): **Pengaturan > Ganti logo sekolah**. Tanpa logo, kop rapor tampil tanpa gambar.
- KKM tiap mata pelajaran: **Pengaturan > KKM per mata pelajaran**.
- Tanggal lahir, tempat lahir, agama, dan data orang tua murid: lewat menu Daftar Peserta Didik.

## Cetak rapor
Menu **Rapor** mengunduh berkas HTML. Buka di Chrome, tekan Ctrl+P, ukuran A4 Portrait, matikan Header dan footer.
