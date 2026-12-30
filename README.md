# GlitchStation ID PS5 🇮🇩

**Terjemahan oleh amarig · APK Android v1.0 · Versi uji**

[Unduh GlitchStation ID v1 untuk Android](https://raw.githubusercontent.com/amarigan/GlitchStation-ID-PS5/main/GlitchStation-ID-v1.apk) · [Checksum APK](./SHA256SUMS.txt)

Aplikasi Android ini membuat salinan lokal GlitchStation **05e** dengan 167 teks menu dan petunjuk berbahasa Indonesia. Sebagian teks masih berbahasa Inggris. Bahasa GTA VI, subtitle, dan pengaturan bahasa PS5 tidak berubah.

## Yang diperlukan

- HP Android 10 atau lebih baru. Aplikasi bekerja offline tanpa Termux.
- File ELF GlitchStation 05e asli milikmu atau hasil terjemahan uji pertama dari amarig. Versi lain akan ditolak.
- Untuk mencoba hasilnya, gunakan PS5 yang sudah bisa menjalankan GlitchStation 05e.

## Cara menerjemahkan lewat HP

1. Unduh dan pasang APK di atas. Simpan cadangan ELF asli.
2. Buka **GlitchStation ID**. Aplikasi langsung menampilkan pemilih file.
3. Pilih file GlitchStation 05e berakhiran `.elf`. Ekstrak dulu jika masih dalam ZIP.
4. Tunggu **GlitchStation ID siap** lalu lihat lokasi hasil di layar. Biasanya ada di `Download/GlitchStation-ID/GlitchStation_05e_ID.elf`. Jika folder sudah berisi hasil lama, aplikasi membuat folder lain.
5. Gunakan salinan hasil terjemahan sebagai pengganti ELF lama untuk pengujian. Jangan jalankan keduanya bersamaan.

## Mencoba hasil di PS5

Tutup GTA VI sepenuhnya sebelum mengganti versi. Gunakan cara yang biasa dipakai untuk memuat ELF GlitchStation. Jika memakai flashdisk, salin hasil ke lokasi yang biasa dipindai Payload Manager, lalu pilih **Scan USB** dan pilih file hasil terjemahan.

Ketika muncul **Waiting**, buka GTA VI dan masuk Story Mode sebelum waktu tunggu habis. Jika waktu habis, tutup game dan ulangi. Cek apakah menu seperti **Pengaturan**, **Senjata**, dan **Kendaraan** sudah muncul dalam bahasa Indonesia.

## Jika ada kendala

- **Versi tidak cocok** — gunakan ELF 05e yang sesuai. Mengganti nama file tidak mengubah versi.
- **Already running** — jangan memuat dua salinan. Tutup game dan pastikan versi sebelumnya sudah berhenti.
- **Menu masih Inggris** — periksa file yang dipilih dan pastikan versi lama tidak dimuat otomatis. Beberapa label memang belum diterjemahkan.
- **Game bermasalah** — hentikan pengujian dan kembali ke ELF asli. Hindari memasukkan versi uji ke autoload.

## Verifikasi dan kredit

SHA-256 ELF asli yang didukung

```text
1004841552f1754de502eccd544a9efff1ea9b4428a4c22ede2072410136b72b
```

Pemrosesan file diuji secara lokal. Belum diuji langsung di HP dan PS5. Dukungan tampilan emoji bergantung pada sistem.

GlitchStation dibuat oleh pengembang aslinya. APK penerjemah dan terjemahan Indonesia oleh **amarig**. Proyek independen ini tidak menyertakan ELF, file game, atau kunci penandatanganan.
