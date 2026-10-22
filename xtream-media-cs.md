<a id="xtream-movies-and-series"></a>

# Filmy a seriály Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Vylepšení](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-cs)

Nastavte poskytovatele Xtream, načtěte jeho katalog živého vysílání a otevřete knihovnu médií. **Movies** a **Series** jsou samostatné kořenové kategorie načítané až na vyžádání: otevřením knihovny se nestáhnou oba katalogy. Otevření seriálu načte podrobnosti epizod. Stávající parser Xtream ve sdíleném jádře vytváří identity a URL streamů; klasický adaptér řeší pouze zobrazení a životnost požadavků.

Každý výběr znovu vyhodnotí svůj stabilní požadavek vůči aktuálnímu účtu. Uložené položky neobsahují autentizovanou URL streamu. Odstraněnou položku nelze obnovit z dříve vyhodnoceného řádku adaptéru. Změna přihlašovacích údajů/poskytovatele nebo zavření vlastnícího kontextu zruší probíhající práci; zastaralé odpovědi nemohou naplnit obrazovku dalšího účtu. Názvy a obrázky dodané poskytovatelem zůstávají jeho daty.

```mermaid
sequenceDiagram
  actor Viewer as Divák
  participant Library as Knihovna
  participant Adapter as Adaptér
  participant API as API Xtream
  Viewer->>Library: Filmy / Seriály
  Library->>Adapter: Načíst vybranou kořenovou kategorii
  Adapter->>API: Ověření + vybraný katalog
  API-->>Library: Stabilní metadata položky
  Viewer->>Library: Přehrát položku / epizodu
  Library->>Adapter: Vyhodnotit aktuální odkaz na položku
  Adapter->>API: Aktuální katalog / podrobnosti seriálu
  API-->>Adapter: Aktuálně přehratelná položka
  Adapter-->>Library: URL v paměti, patří aktuálnímu účtu
```

Poskytovatel musí povolit požadavky klienta (CORS nebo nastavený nativní přenos) a zařízení musí podporovat vrácená média. Nejde o offline katalog, migraci mezi účty, obcházení DRM ani nový překódovač. Aktuálnost katalogu vyžaduje při výběru požadavek. Chyby se hlásí existující lokalizovanou chybou knihovny; nedostupné výsledky nespustí přehrávání.

Spusťte `node tests/test_xtream_media.cjs` pro kořenové kategorie načítané na vyžádání, kódované přihlašovací údaje, uložené požadavky bez tajných údajů, odstraněné položky a zrušení zdroje; `node tests/test_provider_drivers.cjs` ověřuje skutečný životní cyklus poskytovatele.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
