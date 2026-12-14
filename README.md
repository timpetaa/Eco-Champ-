# Eco Champ!
**Petualangan Menjadi Duta Lingkungan Sekolah!**

Game petualangan 2D tentang pengelolaan sampah untuk siswa Kelas VI. Game ini bisa dimainkan di browser HP atau laptop, dan bisa dipasang di HP seperti aplikasi (PWA). Setelah dibuka sekali, game tetap bisa dimainkan tanpa internet.

## Isi folder (semua file ditaruh langsung di halaman utama repo, tanpa folder)
| File | Fungsi |
|---|---|
| index.html | Seluruh game (cerita, peta, soal, materi, game log) |
| manifest.webmanifest | Data aplikasi: nama, ikon, mode layar penuh dan landscape |
| sw.js | Menyimpan game di HP supaya bisa dimainkan offline |
| icon-192.png, icon-512.png | Ikon aplikasi di layar HP |
| README.md | Panduan ini |

## Cara upload ke GitHub
1. Buka github.com, login, klik tombol **+** di kanan atas, pilih **New repository**.
2. Isi **Repository name**: `Eco-Champ`. Pilih **Public**. Klik **Create repository**.
3. Di halaman repo baru, klik link **uploading an existing file**.
4. Seret SEMUA file dari folder ini (6 file) ke kotak upload. Jangan seret foldernya, seret file-filenya.
5. Klik **Commit changes**.
6. Klik **Settings**, lalu **Pages** di menu kiri.
7. Di **Branch**, pilih `main` dan folder `/ (root)`, klik **Save**.
8. Tunggu 1–3 menit, lalu buka `https://NAMA-AKUN.github.io/Eco-Champ/`.

## Cara pasang di HP
- **Android (Chrome):** buka link game, ketuk menu ⋮, pilih **Tambahkan ke layar utama** atau **Instal aplikasi**.
- **iPhone (Safari):** buka link game, ketuk tombol Bagikan, pilih **Tambahkan ke Layar Utama**.

Game dimainkan dalam posisi **landscape (miring)**.

## Mengubah game
- Pengaturan waktu ada di `index.html`, cari `CFG.waktu` (materi 15 detik, info awal 5 detik, soal 15 detik, jeda 5 detik).
- Kode guru ada di `index.html`, cari `pinGuru` (saat ini `2205`).
- Setiap kali `index.html` diubah, buka `sw.js` dan naikkan angka versi, misalnya `eco-champ-v7` jadi `eco-champ-v8`, supaya HP mengambil versi terbaru.

## Game log guru (otomatis)
- Saat anak bermain **offline**, game log tersimpan di HP itu.
- Begitu HP **tersambung internet**, game otomatis mengunggah game log ke database online (Firebase, proyek `eco-champ-gamelog`). Kalau gagal, game mencoba lagi setiap 30 detik dan setiap kali game dibuka. Data baru dianggap terkirim setelah database membalas "berhasil", jadi tidak ada yang hilang.
- Guru membuka **Halaman Guru** (tombol di layar judul atau link game + `#guru`), masukkan kode guru `2205`. Semua game log siswa dari semua HP tampil di sana.
- Guru bisa **Lihat** detail tiap siswa, **Hapus** satu siswa, **Hapus semua**, dan **Salin CSV semua**.
- Halaman Guru juga memberi tahu kalau ada permainan di HP itu yang belum terunggah.
- Tombol Ekspor/Impor file tetap ada sebagai cadangan, tapi tidak wajib dipakai.
- Database bisa dilihat juga di console.firebase.google.com → proyek eco-champ-gamelog → Realtime Database.
- Penting: Google meminta verifikasi 2 langkah (2SV) di akun Google pemilik Firebase sebelum 18 Desember 2026 agar console Firebase tetap bisa dibuka.

## Mengubah jadi aplikasi Android (.apk) nanti
Setelah game online di GitHub Pages, buka **pwabuilder.com**, tempel link game, lalu pilih **Package for stores → Android**. Hasilnya file aplikasi yang bisa dipasang di HP atau diunggah ke Play Store.
