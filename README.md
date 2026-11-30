# J-BoardLive

Fork pribadi dari [HeliBoard](https://github.com/HeliBorg/HeliBoard), keyboard Android open source, dengan tambahan **background animasi**. File GIF atau WebP animasi bisa dipakai sebagai background keyboard.

> Proyek eksperimental untuk pemakaian pribadi. Bukan rilis resmi HeliBoard.

## Yang berbeda dari HeliBoard

- Background keyboard mendukung **GIF / WebP animasi** (Android 9 ke atas).
- Animasi berjalan saat keyboard tampil dan berhenti saat keyboard disembunyikan, supaya hemat baterai.
- Android 8 ke bawah: background tetap berupa gambar statis.
- Gambar biasa (JPG/PNG) tetap berfungsi seperti di HeliBoard.

File yang diubah: `Settings.java`, `LatinIME.java`, dan `Colors.kt`. Selebihnya sama dengan HeliBoard.

## Cara pakai

1. Unduh APK dari tab **Actions**: buka run **Build APK** yang berhasil, lalu unduh artifact `heliboard-apk` dan ekstrak.
2. Pasang APK-nya (izinkan instalasi dari sumber ini jika diminta). Aplikasinya berakhiran `.debug`, jadi bisa dipasang berdampingan dengan HeliBoard asli.
3. Aktifkan keyboard di Pengaturan HP, bagian bahasa & input, lalu pilih sebagai keyboard aktif.
4. Buka pengaturan keyboard, masuk ke **Appearance**, lalu **Set background image** dan pilih file GIF/WebP.

Tips: pakai file kecil (di bawah beberapa MB, resolusi sekitar 720p). Animasi besar bisa menguras baterai dan membuat keyboard terasa berat.

## Build

APK dibangun otomatis oleh GitHub Actions (workflow **Build APK**, varian `assembleDebugNoMinify`). Workflow bisa dijalankan manual lewat tombol **Run workflow** di tab Actions.

## Lisensi dan kredit

J-BoardLive adalah turunan dari [HeliBoard](https://github.com/HeliBorg/HeliBoard) oleh Helium314 dan kontributor, yang berbasis OpenBoard dan AOSP Keyboard. Proyek ini dilisensikan di bawah **GNU GPL v3.0**, sama seperti HeliBoard. Lihat file [LICENSE](LICENSE) beserta `LICENSE-Apache-2.0` dan `LICENSE-CC-BY-SA-4.0`.

Dokumentasi lengkap fitur HeliBoard: [wiki HeliBoard](https://github.com/HeliBorg/HeliBoard/wiki).
