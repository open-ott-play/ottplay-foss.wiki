<a id="explicit-playback-handoff"></a>

# Explizite Übergabe der Wiedergabe

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Verbesserungen](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-de)

Führen Sie mit aktualisiertem Player und aktualisierter Steuerungs-CLI `ott handoff SOURCE TARGET` aus. Die Quelle spielt weiter. Das Ziel benötigt dieselbe konfigurierte Quelle bzw. dasselbe Konto und eine eindeutige, stabile Kanal-ID. Kanalreferenzen sind versionierte lokale Fingerabdrücke, niemals rohe Element-IDs des Anbieters. Bei klassischen M3U-Zeilen dient die exakte Stream-URL ausschließlich als lokale Hash-Eingabe. Unabhängig signierte oder umgeschriebene URLs lassen sich daher aus Sicherheitsgründen nicht zuordnen. Es werden weder unscharfe Namensvergleiche verwendet noch Zugangsdaten oder abspielbare URLs übertragen. Version 1 unterstützt Live-TV und Archiv für M3U, Xtream und Stalker; VOD/Serien und eine laufende Synchronisierung des Wiedergabeverlaufs werden nicht unterstützt.

`playback_handoff_export` akzeptiert leere Parameter und gibt `data.handoff` zurück:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Archivreferenzen verwenden `kind: "archive"` und eine ganzzahlige `archive_start` (aktuelle Wiedergabeposition in Unix-Sekunden). `playback_handoff_import` akzeptiert ausschließlich `{"handoff": ...}`. Das Ziel prüft Katalogidentität, Archivverfügbarkeit, Jugendschutz-/Kioskregeln und die aktuelle Zuständigkeit, bevor es den Befehl auslöst. Es ermittelt Streams über seinen eigenen Anbieter. Ein akzeptierter Import gibt `{"status":"ok","data":{"dispatched":true,"kind":"live"}}` zurück. Das Auslösen bestätigt weder dekodiertes Video noch hörbaren HDMI-Ton.

Ablehnungen geben nur einen Fehlercode aus: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Referenzen sind größenbegrenzt; der Empfänger weist zusätzliche Felder zurück. Verwenden Sie eingeschränkte Operatorberechtigungen für Export/Import und schützen Sie die Controllerverbindung. Die Quellidentität ist ein opaker Zuordnungsschlüssel, kein übertragbarer Zugangsnachweis.

Führen Sie `node tests/test_remote_handoff.cjs` aus. Informationen zu Authentifizierung, Ergebnissen und dem TTL-Verhalten von Befehlen finden Sie im [Steuerungsleitfaden](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md).

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
