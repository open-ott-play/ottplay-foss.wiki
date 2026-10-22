<a id="recoverable-multi-key-settings"></a>

# Pengaturan multi-kunci yang dapat dipulihkan

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Peningkatan](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-id)

Batch localStorage yang didukung menggunakan `ottplaySettingsJournalV1`, jurnal pembatalan internal yang dikecualikan dari ekspor, payload cloud, dan enumerasi pengaturan biasa. Sebelum mengubah pengaturan, penulis mencatat string lama/baru setiap kunci (atau null), membaca kembali jurnal, menulis dan memverifikasi batch, lalu menghapus jurnal sebagai titik commit. Perubahan saat berjalan hanya dipublikasikan selama pemilik pengaturan yang direkam masih aktif. Impor tidak menghapus kunci yang tidak terkait.

Migrasi PIN orang tua menyimpan nilai asli yang persis sama di memori untuk memeriksa konflik, tetapi hanya menulis penggantinya yang terlindungi sebagai nilai pemulihan. Impor gagal atau pemulihan terputus tidak boleh mengembalikan PIN lama yang dapat dibaca. Format jurnal tetap versi 1. Lihat [migrasi PIN dan batasannya](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md) sebelum memperbarui atau memulihkan pengaturan lama.

```mermaid
flowchart LR
  A[Rekam nilai lama dan baru] --> B[Tulis dan baca kembali jurnal pembatalan]
  B --> C[Tulis dan verifikasi pengaturan]
  C --> D[Hapus jurnal: commit]
  B -. terputus .-> R[Mulai berikutnya: pembatalan terlindungi]
  C -. terputus .-> R
  R -->|berhasil| H[Muat pengaturan]
  R -->|gagal| Q[Pemulihan: pengaturan diblokir]
  Q -->|Coba lagi| R
  Q -->|Penghapusan dikonfirmasi| X[Hapus pengaturan pemutar dan muat ulang]
  D --> P[Publikasikan nilai runtime saat ini]
```

Proses awal memulihkan sebelum memuat pengaturan. Nilai lama dipulihkan hanya selama nilai tersimpan masih sama dengan nilai baru batch ini, sehingga perubahan berikutnya dari pihak lain tetap terjaga. Jurnal dan kepemilikan divalidasi sepanjang pemulihan. Jurnal yang gagal atau rusak membuka layar pemulihan sebelum pemutar dimulai. Pengaturan akun parsial atau nilai fallback cookie yang usang tidak dimuat, dan penulisan pengaturan biasa tetap diblokir. **Retry** mengulangi pemulihan terlindungi dan memuat ulang hanya setelah berhasil. **Clear settings** memerlukan konfirmasi eksplisit kedua; Cancel/Back membiarkan data utuh. Tindakan ini menghapus localStorage origin dan cookie pemutar yang tercatat pada jalur akarnya. Cookie lain dibiarkan. Penanda reset persisten dan daftar izin fallback kosong mencegah cookie lama yang tidak tercatat menghidupkan kembali pengaturan, termasuk saat localStorage tidak tersedia; penulisan fallback baru masuk ke daftar izin. Penghalang jurnal baru dihapus setelah kebijakan reset dan penghapusan diverifikasi. Kegagalan mempertahankan layar pemulihan dan penghalang. Tab/panah/Enter pada keyboard dan tombol remote perangkat bekerja sebelum inisialisasi UI biasa. Tidak ada reset otomatis, dan layar tidak pernah menampilkan isi jurnal. Bila perlu, simpan penyimpanan asli secara privat untuk diagnosis sebelum memilih Clear settings. Batas jurnal: 16 000 entri dan 2 MiB teks terserialisasi.

![Pemulihan terlindungi saat mulai dan alur reset eksplisit](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Batas jaminan:** satu penulis, satu penyimpanan localStorage native yang didukung. Browser tidak menyediakan compare-and-swap atomik antar-tab. Jangan menjalankan impor serentak di beberapa jendela; ini bukan transaksi multi-tab atau basis data. Ketahanan saat listrik padam dibatasi oleh penyimpanan browser/OS itu sendiri. Adaptor cookie/sesi/perangkat khusus mempertahankan rollback terlindungi dengan upaya terbaik; adaptor tersebut tidak memperoleh jurnal persisten. Tidak ada transaksi terdistribusi dengan pengontrol jarak jauh atau pemutar lain.

Jurnal sementara memuat nilai pengaturan lama/baru, mungkin termasuk kredensial penyedia, di penyimpanan origin yang sama yang sudah menampungnya. Ini bukan telemetri dan tidak boleh disalin ke laporan bug publik. Kegagalan kuota saat menyiapkan jurnal menghentikan proses sebelum penulisan. Jangan menghapus jurnal tertunda hanya untuk menyembunyikan impor gagal; tindakan itu membuang informasi pemulihannya.

Jalankan `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs`, dan `node tests/test_cloud_settings_session.cjs`. Pengujian memulai ulang dari snapshot penulisan yang terputus, menginterupsi pemulihan itu sendiri, mempertahankan nilai pihak lain, dan menguji kegagalan kuota/kerusakan/reentransi. Pengujian pemulihan juga mencakup baca/tulis yang dikarantina, pelindung awal yang sebenarnya, percobaan ulang setelah kegagalan penyimpanan sementara, konfirmasi reset eksplisit, input keyboard/remote, reset terputus, penghapusan cookie yang ditolak, cookie lain yang dibatasi jalur, serta fallback native/cookie setelah reset. Pemuat bahasa HTML awal mengikuti daftar izin reset yang sama.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
