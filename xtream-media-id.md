<a id="xtream-movies-and-series"></a>

# Film dan serial Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Peningkatan](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-id)

Konfigurasikan penyedia Xtream dan muat katalog siaran langsungnya, lalu buka Pustaka Media. **Movies** dan **Series** adalah akar terpisah yang dimuat sesuai kebutuhan: membuka pustaka tidak mengunduh kedua katalog. Membuka sebuah serial memuat rincian episodenya. Parser Xtream yang sudah ada di inti bersama membuat identitas dan URL aliran; adaptor klasik hanya mengelola tampilan dan masa hidup permintaan.

Setiap pilihan menyelesaikan ulang permintaan stabilnya terhadap akun saat ini. Item tersimpan tidak menyertakan URL aliran terautentikasi. Item yang telah dihapus tidak dapat dipulihkan dari baris yang pernah diselesaikan adaptor. Mengganti kredensial/penyedia atau menutup konteks pemilik membatalkan pekerjaan yang masih berlangsung; respons usang tidak dapat mengisi layar akun berikutnya. Nama dan gambar dari penyedia tetap merupakan data penyedia.

```mermaid
sequenceDiagram
  actor Viewer as Penonton
  participant Library as Pustaka
  participant Adapter as Adaptor
  participant API as API Xtream
  Viewer->>Library: Film / Serial
  Library->>Adapter: Muat akar yang dipilih
  Adapter->>API: Autentikasi + katalog terpilih
  API-->>Library: Metadata item yang stabil
  Viewer->>Library: Putar item / episode
  Library->>Adapter: Selesaikan referensi item saat ini
  Adapter->>API: Katalog saat ini / rincian serial
  API-->>Adapter: Item yang kini dapat diputar
  Adapter-->>Library: URL di memori, milik akun saat ini
```

Penyedia harus mengizinkan permintaan klien (CORS atau transportasi native yang dikonfigurasi), dan perangkat harus mendukung media yang dikembalikan. Ini bukan katalog luring, migrasi antar-akun, pengelakan DRM, atau transcoder baru. Menjaga katalog tetap mutakhir memerlukan permintaan saat pemilihan. Kesalahan dilaporkan melalui pesan kesalahan pustaka terlokalisasi yang sudah ada; hasil yang tidak tersedia tidak memulai pemutaran.

Jalankan `node tests/test_xtream_media.cjs` untuk akar sesuai kebutuhan, kredensial terenkode, permintaan tersimpan tanpa rahasia, item yang dihapus, dan pembatalan sumber, serta `node tests/test_provider_drivers.cjs` untuk siklus hidup penyedia yang sebenarnya.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
