# GlitchStation ID PS5 🇮🇩

**Terjemahan oleh amarig · APK Android v1.0 · Versi uji**

## Unduh kedua file di HP

1. [**Unduh APK GlitchStation ID v1**](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/main/GlitchStation-ID-v1.apk)
2. [**Unduh ELF asli GlitchStation 05e manual**](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/main/GlitchStation_05e.elf)

Pasang APK di HP, lalu buka aplikasinya dan pilih file ELF yang baru diunduh. Kedua file bisa langsung digunakan tanpa ekstrak ZIP.

APK ini menerjemahkan 167 teks menu dan petunjuk GlitchStation 05e untuk GTA VI Story Mode. Sebagian teks masih dalam bahasa Inggris. Bahasa PS5, dialog, dan subtitle game tetap seperti semula.

ELF ini adalah salinan dari koleksi amarig yang cocok dengan APK. Sumber rilis resmi 05e belum terverifikasi. [Cek SHA-256 kedua file](./SHA256SUMS.txt).

## 1. Siapkan bahan

- **HP Android 10 atau lebih baru** untuk memasang APK. Setelah kedua file tersimpan di HP, proses terjemahan bisa dilakukan tanpa internet dan tanpa Termux.
- **GlitchStation 05e versi manual** berukuran tepat **3.735.976 byte**. Jika masih dalam ZIP, ekstrak dulu lewat File Saya. Pilih `GlitchStation_05e.elf`. Hindari file berawalan `Auto_` atau versi lain seperti 051d. APK memeriksa isi file secara otomatis.
- **PS5 yang sudah bisa menjalankan GlitchStation 05e**, GTA VI dengan Story Mode, dan pemuat ELF seperti Payload Manager. Gunakan flashdisk yang terbaca di PS5 atau fitur unggah dari HP jika tersedia. Untuk menyalin langsung dari HP ke flashdisk, gunakan konektor USB yang sesuai atau adaptor OTG.
- Simpan cadangan ELF asli di HP. Jika sudah punya `GlitchStation_05e_ID_uji1.elf` dari amarig, APK juga bisa memperbaruinya.

Untuk terjemahan ini kamu tidak perlu Homestead atau VIModLoader. File hasilnya tetap berupa ELF.

## 2. Buat ELF Indonesia di HP

1. Ketuk **Unduh APK GlitchStation ID v1** di atas. Buka **File Saya → Unduhan** lalu ketuk `GlitchStation-ID-v1.apk`.
2. Pilih **Instal**, lalu **Buka**. Jika Android meminta izin memasang aplikasi dari sumber ini, berikan hanya jika kamu memercayai file tersebut. Matikan kembali izinnya setelah instalasi.
3. Aplikasi langsung membuka pemilih file. Masuk ke folder tempat menyimpan ELF dan pilih `GlitchStation_05e.elf`. Proses dimulai otomatis.
4. Tunggu pesan **GlitchStation ID siap**. Catat lokasi hasil sebelum mengetuk **Tutup**. File asli tetap tersimpan.
5. Buka **File Saya → Penyimpanan internal → Download → GlitchStation-ID**. File yang digunakan di PS5 bernama **`GlitchStation_05e_ID.elf`**.

Jika sudah pernah membuat terjemahan, cek juga folder `GlitchStation-ID-` diikuti angka. Gunakan lokasi yang muncul di pesan sukses.

## 3. Pindahkan ke PS5

Tutup GTA VI sepenuhnya. Jika GlitchStation lama ada di autoload, nonaktifkan entri itu sebelum mencoba versi Indonesia. Jalankan satu versi saja secara manual.

### Pilihan A — Flashdisk

1. Sambungkan flashdisk ke HP. Di File Saya, tekan lama `GlitchStation_05e_ID.elf` dan pilih **Salin**.
2. Buka penyimpanan USB. Tempel di folder yang biasa dipindai Payload Manager untuk file ELF. Pastikan nama file berakhir dengan `.elf`.
3. Keluarkan flashdisk dengan aman dari HP dan pasang ke PS5.
4. Buka **Payload Manager → Scan USB**. Pilih **`GlitchStation_05e_ID.elf`** satu kali. Lanjut ke langkah 4.

### Pilihan B — Langsung dari HP

1. Hubungkan HP dan PS5 ke jaringan lokal yang sama. PS5 boleh memakai kabel LAN ke router Wi-Fi HP.
2. Buka fitur unggah di pemuat ELF PS5. Jika tersedia, buka alamat lengkap yang tampil di TV lewat Chrome di HP atau pindai kode QR.
3. Pilih **Unggah / Upload**, lalu pilih `GlitchStation_05e_ID.elf`. Jika sudah muncul pesan **Waiting**, langsung buka game. Jika hanya tersimpan di daftar, pilih file itu dan jalankan satu kali.

Jika pemuat ELF tidak menyediakan halaman unggah, gunakan pilihan A.

## 4. Buka game dan cek hasil

1. Saat muncul **Waiting**, langsung buka GTA VI. Waktu yang tampil adalah batas waktu untuk masuk game. Kamu tidak perlu menunggu hitung mundur selesai.
2. Masuk **Story Mode** dan muat permainan sampai karakter bisa dikendalikan. Perhatikan pesan **Menu di mode cerita. 🇮🇩 by amarig**. Bendera mungkin tidak tampil di sebagian perangkat.
3. Buka menu dengan tombol yang biasa kamu gunakan pada GlitchStation 05e. Jika muncul petunjuk tombol di layar, ikuti petunjuk itu. Terjemahan ini mempertahankan pengaturan tombol aslinya.
4. Cari **Pengaturan**, **Senjata**, atau **Kendaraan**. Jika label tersebut muncul, terjemahan sudah aktif.

## 5. Mengatasi kendala

- **Aplikasi langsung masuk folder** — itu pemilih file Android. Pilih ELF untuk memulai. Jika menekan Kembali, buka aplikasi lagi.
- **File kurang lengkap / Ukuran salah / Versi tidak cocok** — ketuk **Pilih lagi**. Pastikan arsip sudah diekstrak dan file sesuai dengan versi di bawah. Mengganti nama file tidak mengubah isinya.
- **Hasil tidak ditemukan** — cari `GlitchStation_05e_ID.elf` di File Saya dan urutkan berdasarkan waktu terbaru. Jika penyimpanan penuh, kosongkan ruang lalu ulangi.
- **File tidak muncul saat Scan USB** — cek apakah flashdisk terbaca dan file berada di lokasi yang sama dengan ELF lain yang terdeteksi. APK dan ZIP tidak bisa dipilih sebagai ELF.
- **Already running** — GlitchStation sudah berjalan. Jangan kirim lagi. Jika versi lama masih aktif, periksa autoload dan mulai ulang PS5 sebelum mencoba lagi.
- **Waktu habis atau Mode cerita belum aktif** — tutup game, jalankan kembali ELF Indonesia satu kali, lalu langsung masuk Story Mode.
- **Seluruh menu masih Inggris** — cek akhiran `_ID.elf` pada file yang dijalankan dan pastikan versi lama tidak dimuat otomatis. Jika hanya beberapa teks masih Inggris, terjemahan memang belum mencakup semuanya.
- **Game tertutup sendiri** — hentikan pengujian. Untuk kembali ke versi asli, tutup game, mulai ulang PS5 jika versi Indonesia masih aktif, lalu gunakan cadangan `GlitchStation_05e.elf`. Tidak perlu menghapus data simpanan game.

## Verifikasi file dan kredit

APK memeriksa SHA-256 secara otomatis. Jika ingin mencocokkan file secara manual, gunakan nilai berikut.

**ELF 05e asli yang diterima APK**

```text
1004841552f1754de502eccd544a9efff1ea9b4428a4c22ede2072410136b72b
```

**Hasil Indonesia v1**

```text
2895c2b0e62ed6e3c7fea5d47cf7fe07296e2930a44775b7096cf73f4a06720b
```

Pemrosesan file sudah diuji secara lokal. Instalasi di HP dan pengoperasian di PS5 belum diuji langsung oleh pembuat terjemahan.

GlitchStation adalah karya pengembang aslinya. APK penerjemah dan terjemahan Indonesia oleh **amarig**. Proyek ini independen dan tidak menyertakan file game.
