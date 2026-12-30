# GlitchStation ID PS5 🇮🇩

**GlitchStation 05e · Terjemahan Indonesia by amarig · Versi uji**

[**Unduh GlitchStation_05e_ID.elf**](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/main/GlitchStation_05e_ID.elf)

Terjemahan sudah ada di ELF. Tidak perlu APK, DLL Homestead, atau VIModLoader. Ada 167 teks menu dan petunjuk yang diterjemahkan. Sebagian label masih berbahasa Inggris. Bahasa PS5, dialog, dan subtitle GTA VI tetap seperti semula.

> **Urutan setiap kali PS5 dinyalakan dari kondisi mati**
> HEN → tunggu autoload → cek Kstuff → pastikan PS5Debug-NG aktif → jalankan GlitchStation Indonesia → buka GTA VI → masuk Story Mode.

**PS5Debug-NG wajib aktif untuk konfigurasi yang dipakai dalam panduan ini.** Kebutuhan pada konfigurasi lain belum terverifikasi. Jika sudah aktif lewat autoload, cukup cek statusnya.

## 1. Periksa PS5 dan bahan

- **HEN dan firmware.** Lihat versi sistem di **Settings → System → System Software → Console Information**. Panduan ini dimulai dari PS5 yang sudah disiapkan untuk menjalankan homebrew dan file ELF. Jika belum pernah memasang HEN, berhenti di sini. ELF terjemahan ini tidak memasang HEN.
- **Firmware 14.40.** Dukungan GlitchStation 05e pada versi ini belum terverifikasi. Jika sudah memakai Kstuff yang sesuai dengan konsol, pertahankan versi yang berfungsi. Jangan mengganti firmware atau Kstuff hanya untuk mencoba terjemahan ini.
- **GTA VI.** Pastikan Story Mode dapat dibuka tanpa GlitchStation. Di beranda PS5, sorot game lalu tekan **Options → Information** untuk mencatat versi game. Cadangkan data simpanan sebelum mencoba dan tutup game sepenuhnya lewat **Options → Close Game**.
- **[Unduh PS5Debug-NG dari halaman resmi Pharaoh2k](https://github.com/Pharaoh2k/ps5debug-NG/releases)**. Baca catatan versi lalu pilih file `.elf` di bagian **Assets** yang sesuai dengan sistemmu. Jika sudah punya versi yang berfungsi, gunakan yang ada.
- **[Payload Manager](https://github.com/itsPLK/ps5-payload-manager/releases)** untuk memilih dan menjalankan ELF. Jika sudah bisa dibuka, gunakan yang ada. Nama menu di bawah mengacu pada [v0.6.7](https://github.com/itsPLK/ps5-payload-manager/releases/tag/v0.6.7).
- **[GlitchStation_05e_ID.elf](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/main/GlitchStation_05e_ID.elf)** adalah satu-satunya file terjemahan yang perlu diunduh. Di Samsung, buka **File Saya → Unduhan**. Simpan juga salinan versi lama di luar folder aktif jika ingin kembali nanti.

Versi ini sudah diperiksa secara lokal, tetapi belum diuji langsung di PS5. Gunakan secara manual untuk percobaan pertama.

## 2. Setelah PS5 menyala

1. **Cek HEN.** Jika memakai HEN yang perlu diaktifkan kembali setelah konsol mati atau restart, gunakan cara yang sudah terpasang di konsol. Tunggu pemberitahuan berhasil. Jika sudah aktif, lewati langkah ini.
2. **Tunggu autoload selesai.** Autoload menjalankan daftar aplikasi secara otomatis. Jika Kstuff atau Payload Manager sudah berhasil dimuat, jangan menjalankan salinan kedua. Kalau GlitchStation lama ikut dimuat, nonaktifkan entri GlitchStation lama saja sebelum memulai sesi baru.
3. **Cek Kstuff.** Pastikan Kstuff yang biasa dipakai di konsol sudah selesai dimuat. Jika sudah aktif lewat autoload, lanjutkan tanpa memuatnya lagi.
4. **Buka Payload Manager.** Pastikan daftar aplikasi bisa dimuat. Bila ikon ada tetapi halaman menampilkan **Offline**, periksa apakah layanan Payload Manager sudah berjalan di sesi ini. Ikon saja belum menunjukkan bahwa layanan aktif.
5. **Cek PS5Debug-NG saat GTA VI masih tertutup.** Jika belum aktif, pilih PS5Debug-NG di **Launch** dan tunggu pemberitahuan berhasil. Jika file belum ada, gunakan cara USB atau HP di bagian 3 untuk memasukkannya terlebih dahulu.
6. **Jalankan GlitchStation Indonesia.** Setelah PS5Debug-NG aktif, pilih ELF Indonesia di **Launch** dan lanjut ke bagian 4. Jika file belum ada, ikuti bagian 3.

## 3. Masukkan ELF ke Payload Manager

### A. Flashdisk

1. Sambungkan flashdisk yang terbaca PS5 ke komputer atau ke HP dengan adaptor OTG.
2. Di bagian paling luar flashdisk, buat folder bernama `pldmgr`. Salin file hingga susunannya menjadi `pldmgr/GlitchStation_05e_ID.elf`.
3. Keluarkan flashdisk dengan aman dan pasang di PS5. Buka **Payload Manager → Settings → Scan USB Payloads** dan aktifkan pemindaian jika perlu.
4. Cari file di daftar USB. Jika ingin menyimpannya di PS5, gunakan **Import to Internal** dan pilih opsi salin agar file di USB tetap ada. Mengimpor hanya menyimpan file.
5. Kembali ke **Launch**, pilih **GlitchStation_05e_ID.elf** sekali. Saat muncul **Waiting**, langsung lanjut ke bagian 4.

### B. HP lewat Wi-Fi, tanpa flashdisk

1. Sambungkan HP dan PS5 ke router yang sama. PS5 boleh memakai kabel LAN. Buka Payload Manager di PS5.
2. Di Chrome HP, buka alamat yang ditampilkan Payload Manager. Jika perlu, lihat IP PS5 di **Settings → Network → Connection Status → View Connection Status**. Misalnya, untuk IP `192.168.1.25` dan port bawaan 8084, ketik `http://192.168.1.25:8084`. Ganti IP contoh dengan IP konsol. Gunakan jaringan rumah dan jangan membuka port ke internet.
3. Buka **Storage Hub → Upload ELF Payload**. Pilih **GlitchStation_05e_ID.elf** dari Unduhan. Tunggu pemberitahuan **uploaded**.
4. Buka **Launch** dan pilih ELF Indonesia sekali. Jika sudah muncul **Waiting** di TV, langsung buka game tanpa mengirim ulang.

## 4. Buka game dan menu Indonesia

1. Saat muncul **Waiting**, segera buka GTA VI. Jika tertulis dua menit, itu batas waktu untuk membuka game. Tidak perlu menunggu dua menit.
2. Masuk **Story Mode**. Tunggu sampai karakter bisa dikendalikan. Pesan **Menu di mode cerita. 🇮🇩 by amarig** menandakan game terdeteksi. Bendera mungkin tidak tampil di sebagian perangkat.
3. Ikuti petunjuk tombol yang tampil di layar. Jika tidak terlihat, coba **tahan R3 lalu tekan arah kanan pada D-pad**. R3 berarti menekan stik kanan sampai klik. D-pad adalah tombol arah di sisi kiri stik kontrol.
4. Kombinasi tersebut berasal dari [panduan OpenLeonida](https://github.com/jamesst20/OpenLeonidaMenu#readme). Kombinasi bawaan pada GlitchStation 05e belum dikonfirmasi langsung. Jika pernah mengubah tombol, gunakan pengaturan yang tersimpan.
5. Cari **Pengaturan**, **Senjata**, atau **Kendaraan**. Jika label itu terlihat, terjemahan aktif. Setelah game ditutup, jika muncul permintaan mengirim ulang menu, jalankan lagi ELF dari daftar **Launch**. Tidak perlu mengunduh ulang.

## 5. Mengatasi kendala

- **HP tidak bisa membuka halaman** — cek IP dan port yang tampil sekarang, pastikan Payload Manager aktif dan HP memakai Wi-Fi rumah yang sama.
- **This copy of the game needs kstuff** atau **no answer from kstuff** — cek status Kstuff dan tunggu pemuatan selesai. Jika sudah aktif, jangan menumpuk salinan kedua. Jika pesan berulang, catat versi game dan Kstuff sebelum mencoba lagi.
- **Game version … is not supported** — hentikan percobaan dan catat versi GTA VI. Memasang PS5Debug belum terbukti mengatasi ketidakcocokan versi.
- **Could not gain debugger rights** — periksa apakah HEN dan PS5Debug-NG sudah aktif pada sesi ini. Jangan memuat dua salinan. Jika pesan tetap muncul, catat pesan lengkap dan versi yang digunakan.
- **Menu tidak muncul** — pastikan sudah masuk Story Mode, cek petunjuk tombol di layar dan periksa apakah ada menu lama yang ikut berjalan. Jika tersedia lewat pengelola file konsol, baca `/data/glitchstation/loader.log` untuk melihat pesan terakhir.
- **File tidak muncul saat Scan USB** — cek apakah flashdisk terbaca dan file berada di lokasi yang sama dengan ELF lain yang terdeteksi.
- **Already running** — GlitchStation sudah berjalan. Jangan kirim lagi. Jika versi lama masih aktif, periksa autoload dan mulai ulang PS5 sebelum mencoba lagi.
- **Waktu habis atau Mode cerita belum aktif** — tutup game, jalankan kembali ELF Indonesia satu kali, lalu langsung masuk Story Mode.
- **Seluruh menu masih Inggris** — cek akhiran `_ID.elf` pada file yang dijalankan dan pastikan versi lama tidak dimuat otomatis. Jika hanya beberapa teks masih Inggris, terjemahan memang belum mencakup semuanya.
- **Game tertutup sendiri** — hentikan pengujian. Untuk kembali ke versi asli, tutup game, mulai ulang PS5 jika versi Indonesia masih aktif, lalu gunakan cadangan versi lama jika ada. Tidak perlu menghapus data simpanan game.

## Verifikasi file dan kredit

[SHA-256 untuk memeriksa hasil unduhan](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/37af890ce04a9b3f725b29f1401a194e170ac511/SHA256SUMS.txt)

GlitchStation adalah karya pengembang aslinya. Terjemahan Indonesia **🇮🇩 by amarig**. Proyek independen ini tidak menyertakan file game.

### Referensi Payload Manager

- [Lokasi folder USB](https://github.com/itsPLK/ps5-payload-manager/blob/v0.6.7/src/payload_mgr.c)
- [Nama tombol dan menu](https://github.com/itsPLK/ps5-payload-manager/blob/v0.6.7/frontend/src/locales/en-US.json)
- [Port bawaan](https://github.com/itsPLK/ps5-payload-manager/blob/v0.6.7/include/pldmgr.h)
