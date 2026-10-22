# Güvenilirlik ve medya iyileştirmeleri

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Wiki](https://github.com/open-ott-play/ottplay-foss/wiki/Home-tr) · [Mimari](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/architecture.md)

Bu kılavuz eski bir kurulu sürümün yeteneklerini değil, bu sayfanın kaynak revizyonundaki uygulamayı açıklar. Oynatıcı, denetim hizmeti/CLI ve yerel Android uygulaması ayrı çıktılardır. Birini güncellemek diğerlerini güncellemez.

![Sorumluluklar ve güven sınırları](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/roadmap-components.svg)

[Ölçülen bayt maliyeti ve karşılaştırma grafiğine](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-tr) bakın; çalışma hızı ve cihazda oynatma ayrı kabul kontrolleridir.

<a id="what-is-implemented"></a>

## Uygulanan özellikler

1. **Bilinen bir ses/video örneği.** [Bilgi → Ses](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-tr), here.now üzerinden sol/sağ tonları ve eşleşen yanıp sönmeleri olan sekiz saniyelik bir klip oynatır (internet gerekir). Yalnızca **Oynat** sonrasında alınır, başlangıçta asla alınmaz; medya dosyası oynatıcı paketlerinde bulunmaz. Ana HTML5 kod çözücüyü yalnızca boşta veya canlı TV izlenirken geçici olarak kullanır. İzleme geçmişi yazmaz. [Örnek tanımı](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/README.md).
2. **Sürdürülebilir Local/Home kurulumu.** Denetim CLI'si bir ön ayarı planlayabilir, uygulayabilir, sürdürebilir ve doğrulayabilir. Sonucu belirsiz bir yazmayı yeniden denemeden önce kaydedilen ayarları karşılaştırır. [Denetim iş akışı](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.md).
3. **Sınırlı oynatma kurtarma.** HLS/Shaka geçici hataları sonlu bir kurtarma politikasını paylaşır. Kimlik doğrulama hataları ve desteklenmeyen DRM sonlandırıcıdır. Stop, kanal değişikliği ve kaynak değiştirme eski işlemleri iptal eder.
4. **Kaydedilen kalite sınırları.** En yüksek yükseklik ve bit hızı uyarlanabilir seçimi sınırlar; yerel oynatmaya geçiş etkin bir üst sınırı sessizce aşmamalıdır.
5. **Yerel Android iz tercihleri.** Bağımsız Android uygulaması başka akışın iz indeksini taşımak yerine Auto ve altyazıların kapalı olması dahil dil/rol/etiket niyetini hatırlar.
6. **Kapsamı sınırlı komut operatörleri.** Denetleyici yönetici kimlik bilgisini vermeden bir kimlik bilgisine belirli cihazlar/eylemler için izin verebilir.
7. **Açık XMLTV bağlamaları.** Oynatma listesi kapsamındaki bir kanal belirli bir besleme ve XMLTV kimliğine bağlanabilir. [Rehber bağlamaları ve erişilebilirlik](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-tr).
8. **Xtream filmleri ve dizileri.** Medya kitaplığı seçilen kataloğu, ardından dizinin bölümlerini ihtiyaç halinde getirir. [Kitaplık sözleşmesi](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr).
9. **Erişilebilir klasik kontroller.** Kanal listeleri seçim anlamını sunar; modal iletişim kutuları klavye odağını korur ve geri yükler; bildirimler canlı bölgeye sahiptir.
10. **Kalıcı komut sonuçları.** İsteğe bağlı, sınırlı bir denetleyici günlüğü yinelenenleri ayıklama ve sonuç meta verilerini saklar. Yeniden başlatma komutları asla körlemesine tekrarlamaz.
11. **Açık cihaz devri.** Canlı/arşiv başvuruları aynı kaynak yapılandırmasına sahip oynatıcıya geçer. Hedef kendi URL'sini çözer. [Sözleşme](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr).
12. **Açık yedek akışlar.** Canlı kanallar aynı sonlu kurtarma politikası içinde yapılandırılan alternatifleri kullanabilir. [Sınırlar, kurtarma ve yedekler](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-tr).
13. **Kurtarılabilir ayar grupları.** Yerel localStorage, desteklenen çok anahtarlı yazmalar için geri alma günlüğü kullanır. [Depolama güvenceleri](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr).

<a id="language-and-compatibility-coverage"></a>

## Dil ve uyumluluk kapsamı

Oynatıcı 88 çeviri kataloğuyla gelir. Yedi yeni kalite/medya etiketi her katalogda çevrilmiştir; diğer yeni menüler mevcut çevrilmiş etiketleri kullanır. Katalog kontrolleri anahtar eşitliğini, yer tutucuları ve gözden geçirilmiş istisnaları kapsar. Eşleştirilmiş mühendislik kılavuzları aynı uygulama sınırlarını [24 dokümantasyon dilinde](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md) açıklar. [Yerelleştirilmiş giriş sayfaları](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/readme/README.md) hızlı başlangıç kılavuzlarıdır; geçmişteki her mühendislik belgesinin 88 tam çevirisi olduğu iddiası değildir.

Klasik çıktı ES5 sözdizimini korur. Bu, her cihazın her codec'i, Web API'sini, depolama güvencesini veya yerel entegrasyonu desteklediği anlamına gelmez. A/V önizlemesi ana yönetilen HTML5 yoluyla sınırlıdır; PC2/Video.js ve yerel motorlar gibi bunun yerine geçen cihaz motorları hariçtir. Açık rehber bağlamaları barındırılan veya yerel XMLTV uygulamasını kullanır; isteğe bağlı harici companion protokolleri bunları desteklemeyebilir. Cihaza özgü kabul hâlâ gerçek cihaz gerektirir.

<a id="reproduce-the-checks"></a>

## Kontrolleri yeniden üretme

```sh
npm ci
npm run typecheck
npm run test:localization
npm test
npm run build:server
npm run check:es5
npm run check:size
python3 scripts/check-av-diagnostic.py diagnostics/av-v1.mp4
```

Medya doğrulayıcı FFmpeg/FFprobe gerektirir. İki ses kanalını da çözer; enerjilerini, ayrımını ve sessizliğini kontrol eder. Yalnızca bir AAC izinin varlığı duyulabilir içerik kanıtı değildir. Olağan JavaScript testleri iptal, başarısız yazma, yeniden başlatma sonrası kurtarma, kaynak değişimi ve geçersiz girdileri sınar. Son paket kontrolleri yalnızca ana giriş noktasını değil, isteğe bağlı sağlayıcı ailelerini de içerir.

Denetleyicide `go test -race ./...`, `go vet ./...` ve `python3 -m unittest discover -s tests` çalıştırın. Yerel Android'de iz tercihleri ve ayar yedeği birim testlerini çalıştırıp hata ayıklama APK'sını derleyin. Her deponun CI'si daha sonra değiştirilmiş ağacı değil, ilgili commit'i doğrular.

<a id="physical-acceptance-before-promotion"></a>

## Terfi öncesi fiziksel kabul

- Hedef TV'de A/V kontrolünü çalıştırın; sol/sağ sesi, görünür yanıp sönmeleri, Stop'u ve canlı TV'ye dönüşü doğrulayın. Kod çözücü testleri HDMI sesi veya akıcılığı kanıtlamaz.
- İzin verilen/reddedilen akışları, başarısız bir yedeği ve bekleyen yeniden deneme sırasında kanal değişimini sınayın. Seçilen kalite sınırını gerçek arka uçta doğrulayın.
- Liste/iletişim kutusu odağını klavye, kumanda ve mevcut ekran okuyucuyla test edin.
- İki benzer kanal adını farklı XMLTV kimliklerine bağlayıp program verilerini doğrulayın.
- Test ön ayarının uygulanmasını kesin, denetleyiciyi yeniden başlatın, sürdürün ve doğrulayın. Hem eşleşen hem eşleşmeyen yapılandırılmış kaynağa devir yapın.
- Yerel Android'de iz sıraları farklı akışlar arasında geçiş yapın, uygulamayı yeniden başlatın ve açık Auto/Off ile tercih edilen dil davranışını doğrulayın.

Başarılı gönderim, kaydedilmiş ayarlar, çözülmüş örnekler ve geçen birim testleri farklı kanıtlardır. Sürüm terfisi bu ayrımı korumalıdır; [sürüm stratejisine](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md) bakın.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
