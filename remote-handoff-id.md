<a id="explicit-playback-handoff"></a>

# Serah terima pemutaran secara eksplisit

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Peningkatan](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-id)

Dengan pemutar dan CLI kontrol yang telah diperbarui, jalankan `ott handoff SOURCE TARGET`. Sumber tetap memutar. Tujuan memerlukan sumber/akun terkonfigurasi yang sama dan ID kanal yang unik serta stabil. Referensi kanal adalah sidik jari lokal berversi, bukan ID mentah item penyedia. Baris M3U klasik menggunakan URL aliran yang persis sama hanya sebagai masukan hash lokal. Karena itu, URL yang ditandatangani atau ditulis ulang secara terpisah tidak dicocokkan demi keamanan. Tidak ada pencocokan nama secara perkiraan, dan kredensial maupun URL yang dapat diputar tidak dikirimkan. Versi 1 mendukung siaran langsung/arsip untuk M3U, Xtream, dan Stalker; VOD/serial dan sinkronisasi riwayat tontonan berkelanjutan tidak didukung.

`playback_handoff_export` menerima parameter kosong dan mengembalikan `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Referensi arsip menggunakan `kind: "archive"` dan bilangan bulat `archive_start` (posisi pemutaran saat ini dalam detik Unix). `playback_handoff_import` hanya menerima `{"handoff": ...}`. Sebelum mengirim perintah, tujuan memeriksa identitas katalog, ketersediaan arsip, kebijakan orang tua/kios, dan kepemilikan kendali saat ini. Tujuan memperoleh aliran melalui penyedianya sendiri. Impor yang diterima mengembalikan `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. Pengiriman tidak memastikan video berhasil didekode atau suara HDMI terdengar.

Penolakan hanya menampilkan kode kesalahan: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Referensi memiliki batas; penerima menolak kolom tambahan. Gunakan izin operator dengan cakupan terbatas untuk ekspor/impor dan lindungi koneksi pengontrol. Identitas sumber adalah kunci pencocokan opak, bukan kredensial akses yang dapat dipindahkan.

Jalankan `node tests/test_remote_handoff.cjs`. Lihat [panduan kontrol](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) untuk autentikasi, hasil, dan perilaku TTL perintah.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
