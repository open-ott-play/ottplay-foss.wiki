<a id="xtream-movies-and-series"></a>

# Xtream filmleri ve dizileri

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[İyileştirmeler](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-tr)

Xtream sağlayıcısını yapılandırıp canlı kataloğunu yükleyin, ardından Medya Kitaplığı'nı açın. **Movies** ve **Series**, gerektiğinde yüklenen ayrı köklerdir: kitaplığı açmak iki kataloğu birden indirmez. Bir diziyi açmak bölüm ayrıntılarını yükler. Paylaşılan çekirdekteki mevcut Xtream ayrıştırıcısı kimlikleri ve akış URL'lerini oluşturur; klasik bağdaştırıcı yalnızca sunumu ve istek ömrünü yönetir.

Her seçim, kararlı isteğini mevcut hesaba göre yeniden çözümler. Kaydedilen öğeler kimlik doğrulamalı akış URL'sini içermez. Kaldırılmış bir öğe, bağdaştırıcının daha önce çözümlediği satırdan geri getirilemez. Kimlik bilgilerinin/sağlayıcının değiştirilmesi veya sahip bağlamın kapatılması bekleyen işleri iptal eder; eski yanıtlar sonraki hesabın ekranını dolduramaz. Sağlayıcının verdiği adlar ve görseller sağlayıcı verisi olarak kalır.

```mermaid
sequenceDiagram
  actor Viewer as İzleyici
  participant Library as Kitaplık
  participant Adapter as Bağdaştırıcı
  participant API as Xtream API
  Viewer->>Library: Filmler / Diziler
  Library->>Adapter: Seçilen kökü yükle
  Adapter->>API: Kimlik doğrula + seçilen katalog
  API-->>Library: Kararlı öğe meta verileri
  Viewer->>Library: Öğeyi / bölümü oynat
  Library->>Adapter: Mevcut öğe başvurusunu çözümle
  Adapter->>API: Güncel katalog / dizi ayrıntıları
  API-->>Adapter: Şu an oynatılabilen öğe
  Adapter-->>Library: Bellekteki URL, mevcut hesaba ait
```

Sağlayıcı istemci isteklerine izin vermelidir (CORS veya yapılandırılmış yerel taşıma); cihaz da döndürülen medyayı desteklemelidir. Bu, çevrimdışı katalog, hesaplar arası geçiş, DRM atlatma veya yeni bir kod dönüştürücü değildir. Kataloğun güncel tutulması seçim sırasında bir istek gerektirir. Hatalar mevcut yerelleştirilmiş kitaplık hatasıyla bildirilir; kullanılamayan sonuçlar oynatmayı başlatmaz.

İsteğe bağlı kökler, kodlanmış kimlik bilgileri, sır içermeyen kayıtlı istekler, kaldırılmış öğeler ve kaynak iptali için `node tests/test_xtream_media.cjs`; gerçek sağlayıcı yaşam döngüsü için `node tests/test_provider_drivers.cjs` çalıştırın.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
