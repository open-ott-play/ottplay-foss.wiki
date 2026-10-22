<a id="xtream-movies-and-series"></a>

# Xtream-films en -series

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Verbeteringen](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-nl)

Stel de Xtream-provider in en laad de livecatalogus. Open vervolgens de mediabibliotheek. **Movies** en **Series** zijn aparte hoofdcategorieën die pas op aanvraag laden: bij het openen van de bibliotheek worden niet beide catalogi gedownload. Het openen van een serie laadt de afleveringsdetails. De bestaande Xtream-parser in de gedeelde kern maakt identiteiten en stream-URL's; de klassieke adapter regelt alleen de presentatie en de levensduur van aanvragen.

Elke selectie zoekt haar stabiele aanvraag opnieuw op binnen het huidige account. Opgeslagen items bevatten geen geauthenticeerde stream-URL. Een verwijderd item kan niet worden hersteld uit een eerder opgeloste adapterrij. Het vervangen van inloggegevens/provider of het sluiten van de eigenaarcontext annuleert openstaand werk; verouderde antwoorden kunnen het scherm van het volgende account niet vullen. Namen en afbeeldingen van de provider blijven providergegevens.

```mermaid
sequenceDiagram
  actor Viewer as Kijker
  participant Library as Bibliotheek
  participant Adapter as Adapter
  participant API as Xtream API
  Viewer->>Library: Films / Series
  Library->>Adapter: Gekozen hoofdcategorie laden
  Adapter->>API: Authenticeren + gekozen catalogus
  API-->>Library: Stabiele itemmetadata
  Viewer->>Library: Item / aflevering afspelen
  Library->>Adapter: Huidige itemverwijzing oplossen
  Adapter->>API: Huidige catalogus / seriedetails
  API-->>Adapter: Huidig afspeelbaar item
  Adapter-->>Library: URL in geheugen, eigendom van huidig account
```

De provider moet clientaanvragen toestaan (CORS of het ingestelde native transport), en het apparaat moet de geretourneerde media ondersteunen. Dit is geen offlinecatalogus, migratie tussen accounts, DRM-omzeiling of nieuwe transcoder. Een actuele catalogus kost bij elke selectie een aanvraag. Fouten worden gemeld via de bestaande vertaalde bibliotheekfout; niet-beschikbare resultaten starten geen weergave.

Voer `node tests/test_xtream_media.cjs` uit voor laden op aanvraag, gecodeerde inloggegevens, opgeslagen aanvragen zonder geheimen, verwijderde items en bronannulering, en `node tests/test_provider_drivers.cjs` voor de daadwerkelijke levenscyclus van de provider.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
