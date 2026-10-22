<a id="manual-xmltv-binding-and-keyboard-accessibility"></a>

# Pengikatan XMLTV manual dan aksesibilitas keyboard

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Arsitektur panduan](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/guide-architecture.md)

<a id="fix-a-channels-guide-without-editing-the-playlist"></a>

## Memperbaiki panduan kanal tanpa mengedit daftar putar

Putar kanal M3U yang bermasalah, buka **Information → EPG**, lalu edit URL sumber EPG dan **XMLTV ID**. Masukkan ID persis dari `<channel id="…">` pada berkas XMLTV, bukan nama tampilannya. Pilih **Set** untuk menyimpan pengikatan dan memuat ulang daftar putar. **Automatic** menghapus penggantian khusus kanal ini dan memuat ulang pemetaan asli daftar putar. Bergerak dengan tombol panah saja tidak pernah menyimpan atau mereset pengikatan. Kembali membiarkan pengikatan tersimpan tetap sama.

Editor ini tersedia pada penerapan browser yang di-host dan pembungkus XMLTV native (Tauri dan Capacitor). Editor tidak menggantikan panduan milik penyedia, endpoint JSON eksplisit `=source`, atau server pendamping eksternal. Browser lama biasa yang memakai pendamping jarak jauh mempertahankan protokol pencocokannya. Versi pertama menerima ID persis; tidak mengunduh atau menampilkan daftar seluruh kanal XMLTV yang dapat dicari.

![Pengikatan manual menghubungkan sumber daftar putar dan kanal stabil dengan satu feed XMLTV dan ID persis; selain itu pencocokan normal tetap aktif.](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/guide-binding.svg)

Pengikatan menyimpan sidik jari sumber daftar putar, kunci kanal stabil, URL feed eksplisit, dan ID XMLTV. Mengganti label tampilan atau urutan baris tidak mengubah pengikatan selama identitas kanal sama. Mengganti URL/akun daftar putar mengubah ruang nama sumber. Untuk entri M3U lama tanpa `itemId`, digunakan ID kanal turunan URL yang sudah ada; mengubah URL itu mengubah identitasnya.

Kanal terpilih mempertahankan nama tampilan dan URL pemutaran. Pencarian panduan memakai satu feed eksplisit tanpa fallback nama, sehingga ID yang tidak ada tidak diam-diam meminjam program kanal lain. Pergeseran waktu regional otomatis dari nama kanal tidak berlaku pada pengikatan persis ini; `tvg-shift` eksplisit pada daftar putar tetap berlaku. Tetapkan ID XMLTV regional yang benar. Jika feed HTTPS khusus tidak dapat dibaca karena CORS atau aturan konten campuran, diagnostik EPG biasa melaporkan kegagalan itu.

Catatan lokal dibatasi hingga 500 pengikatan dan 512 KiB per sumber; diparsing sekali setiap pemuatan daftar putar, bukan sekali per kanal. Penulisan membandingkan nilai sebelumnya dan membaca kembali hasil tersimpan sebelum memuat ulang. Callback editor yang terlambat tidak dapat menyimpan ke sumber pengganti. Ini preferensi lokal, bukan sinkronisasi lintas perangkat. URL feed dapat mengandung kredensial; hindari membagikan ekspor penyimpanan secara publik.

<a id="accessible-classic-controls"></a>

## Kontrol klasik yang dapat diakses

- Daftar utama tervirtualisasi menyediakan listbox bernama, opsi terpilih, jumlah total item, dan posisi item absolut. Hanya baris terlihat yang terpilih menjadi perhentian Tab. Navigasi panah memperbarui pilihan visual dan status semantik; fokus mengikuti daftar yang sudah memiliki fokus saat halaman diganti.
- Dialog informasi/konfirmasi standar, editor, dan panel About menyediakan peran modal dan nama terlokalisasi. Tab dan Shift+Tab berputar di dalam modal terdepan. Menutup modal bersarang memulihkan kontrol induk yang masih terlihat; pembukaan terjadwal yang sudah usang tidak dapat mencuri fokus setelah ditutup.
- Pesan informasi dan konfirmasi mendeskripsikan dialognya. Pemberitahuan sementara memakai wilayah status dengan pengumuman yang tidak mengganggu.
- Katalog terjemahan yang sudah ada menyediakan semua label tambahan. XMLTV dan ID adalah pengenal protokol; nama kanal dan nama host feed tetap merupakan metadata sumber.

Aplikasi mempertahankan jalur remote control dan sintaks ES5. Pemeriksaan DOM semantik bukan sertifikasi WCAG lengkap: fokus khusus perangkat, ucapan VoiceOver/TalkBack, dan perilaku browser TV tetap memerlukan pengujian fisik.

<a id="verification"></a>

## Verifikasi

Jalankan:

```sh
node tests/test_classic_accessibility.cjs
node tests/test_guide_bindings.cjs
node tests/test_screen_ownership.cjs
node tests/test_guide_integration.cjs
node tests/test_m3u_provider_driver.cjs
node tests/test_localization_catalog.cjs
npm run typecheck
```

Jalankan juga pemeriksaan build/ES5/ukuran bundle biasa pada cabang terintegrasi. Pemeriksaan browser perlu mencakup daftar panjang lintas batas halaman, konfirmasi bersarang, penggantian sumber saat mengedit, pengikatan benar, tidak ada dan dihapus, serta kegagalan unduhan EPG. Preferensi trek semantik aplikasi Android native diimplementasikan dalam repositorinya sendiri dan tidak bergantung pada kontrol klasik ini.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
