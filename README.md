# Buku Tani — pembukuan usaha tani (Android, offline)

Aplikasi pembukuan untuk petani anggota kelompok tani: biaya per musim tanam, panen, penjualan, utang kios,
untung rugi, R/C ratio, BEP, Kartu Tawar, berbagi data kelompok lewat QR, dan Meteran Susut.
Tanpa akun, tanpa iklan, dan bisa dipakai tanpa internet.

- Unduh APK terbaru: https://github.com/rokhmanpermadi-jpg/bukutani/releases/latest/download/BukuTani.apk
- Versi web (PWA): folder `docs/` (bisa disajikan lewat GitHub Pages: Settings > Pages > Branch `main`, folder `/docs`).
- Aplikasi web ada di `app/src/main/assets/www/` (APK) dan `docs/` (PWA); `index.html` di keduanya harus sama.

## Membagikan tanpa server

Berkas `BukuTani.apk` bisa dikirim lewat WhatsApp, Bluetooth, atau kabel, lalu dipasang langsung di HP Android
(izinkan "pasang dari sumber tidak dikenal" bila diminta). Setelah terpasang, aplikasi tidak membutuhkan internet.

## Kunci tanda tangan tetap (wajib sebelum APK dibagikan ke banyak orang)

Android hanya mau memperbarui aplikasi bila APK baru ditandatangani dengan kunci yang sama dengan APK lama.
Tanpa pengaturan di bawah ini, setiap build memakai kunci acak yang baru, sehingga APK baru tidak bisa dipasang
di atas yang lama: pengguna harus mencopot aplikasi dulu dan catatannya hilang.

Atur sekali saja di Settings > Secrets and variables > Actions > New repository secret:

| Nama secret     | Isi                                              |
|-----------------|--------------------------------------------------|
| `KEYSTORE_B64`  | isi berkas keystore (`.jks`) dalam bentuk base64 |
| `KEYSTORE_PASS` | kata sandi keystore                              |
| `KEY_ALIAS`     | nama alias kunci                                 |
| `KEY_PASS`      | kata sandi kunci                                 |

Simpan berkas keystore dan kata sandinya di tempat aman. Bila hilang, pembaruan berikutnya tidak bisa dipasang
di atas versi lama.

## Pindah versi

Data tersimpan di dalam aplikasi di HP. Sebelum mencopot aplikasi atau pindah dari versi web ke APK:
Keuangan > Cadangkan (JSON), lalu setelah memasang yang baru: Keuangan > Pulihkan dari berkas cadangan.
