<a id="xtream-movies-and-series"></a>

# Xtream-Filme und -Serien

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Verbesserungen](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-de)

Konfigurieren Sie den Xtream-Anbieter und laden Sie seinen Live-Katalog. Öffnen Sie anschließend die Medienbibliothek. **Movies** und **Series** sind getrennte, erst bei Bedarf geladene Wurzelansichten: Beim Öffnen der Bibliothek werden nicht beide Kataloge heruntergeladen. Beim Öffnen einer Serie werden deren Episodendetails geladen. Der bestehende Xtream-Parser im gemeinsamen Kern erzeugt Identitäten und Stream-URLs; der klassische Adapter übernimmt nur Darstellung und Anfragelaufzeit.

Bei jeder Auswahl wird die stabile Anfrage erneut gegen das aktuelle Konto aufgelöst. Gespeicherte Einträge enthalten keine authentifizierte Stream-URL. Ein entfernter Eintrag lässt sich nicht aus einer zuvor aufgelösten Adapterzeile wiederherstellen. Das Ersetzen von Zugangsdaten/Anbieter oder das Schließen des zuständigen Kontexts bricht ausstehende Arbeit ab; veraltete Antworten können den Bildschirm des nächsten Kontos nicht füllen. Vom Anbieter gelieferte Namen und Bilder bleiben Anbieterdaten.

```mermaid
sequenceDiagram
  actor Viewer as Zuschauer
  participant Library as Bibliothek
  participant Adapter as Adapter
  participant API as Xtream API
  Viewer->>Library: Filme / Serien
  Library->>Adapter: Gewählte Wurzelansicht laden
  Adapter->>API: Authentifizieren + gewählten Katalog laden
  API-->>Library: Stabile Elementmetadaten
  Viewer->>Library: Element / Episode abspielen
  Library->>Adapter: Aktuelle Elementreferenz auflösen
  Adapter->>API: Aktueller Katalog / Episodendetails
  API-->>Adapter: Aktuell abspielbares Element
  Adapter-->>Library: URL im Speicher, dem aktuellen Konto zugeordnet
```

Der Anbieter muss Clientanfragen zulassen (CORS oder der konfigurierte native Transport), und das Gerät muss die zurückgegebenen Medien unterstützen. Dies ist weder ein Offline-Katalog noch eine kontenübergreifende Migration, DRM-Umgehung oder ein neuer Transcoder. Für einen aktuellen Katalog ist bei jeder Auswahl eine Anfrage nötig. Fehler werden über die vorhandene lokalisierte Bibliotheksfehlermeldung gemeldet; nicht verfügbare Ergebnisse starten keine Wiedergabe.

Führen Sie `node tests/test_xtream_media.cjs` aus, um bedarfsgeladene Wurzelansichten, kodierte Zugangsdaten, gespeicherte Anfragen ohne Geheimnisse, entfernte Einträge und den Abbruch bei Quellenwechsel zu prüfen, sowie `node tests/test_provider_drivers.cjs` für den tatsächlichen Anbieterlebenszyklus.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
