<a id="measured-javascript-cost"></a>

# Gemessener JavaScript-Aufwand

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Funktionsleitfaden](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-de) · [Rohdaten](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json)

![Vergleich des gesamten Player-JavaScripts mit derselben Werkzeugkette](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/roadmap-size.svg)

Diese Seite bewahrt die JavaScript-Messungen der unten genannten Quellcode-Stände. Sie messen weder die aktuelle Revision noch Installationspakete oder Netzwerkverkehr.

Im ersten Vergleich wuchsen der Haupteinstieg und alle optionalen Anbieterfamilien zusammen um **31 128 unkomprimierte Bytes / 9 759 gzip-Bytes**: etwa **3.23% / 3.20%**. Das ist zusätzlicher Funktionsaufwand, keine behauptete Verbesserung der Größe oder Ausführungsgeschwindigkeit. Xtream wird weiterhin bei Bedarf geladen; das Auslagern aus dem Einstieg entfernt es nicht aus der Gesamtsumme.

Verglichen werden die sauberen Quellarchive `bbf9ca7b` und `cae971da`, beide Version 1.1.55, mit Node 26.8.2, TypeScript 5.9.3, Terser 5.51.2 und zlib 1.2.12. Verwendet werden der produktive ES5-Assembler, Optimierer, die Namensregeln und die korrekte Identität des sauberen Quellstands. Gzip-Stufe 9 wird auf jede ausgegebene Datei einzeln angewandt.

- Web-Einstieg: 848 092 / 262 392 → 874 926 / 270 321 unkomprimierte/gzip-Bytes.
- Web-Einstieg + alle Anbieter: 964 459 / 305 344 → 995 587 / 315 103.
- Nativer Einstieg: 848 050 / 262 460 → 874 884 / 270 372.
- Nativer Einstieg + alle Anbieter: 964 417 / 305 412 → 995 545 / 315 154.
- Optionales M3U wächst um 184 unkomprimierte / 82 gzip-Bytes; das neue Xtream umfasst 4 110 / 1 748. Die anderen sechs optionalen Familien sind bytegleich.

Bevor der Clip zu here.now wechselte, fügte die Änderung seiner URL in einen lokalen Pfad ab der Wurzel in dieser historischen Folge ein unkomprimiertes JavaScript-Byte hinzu. Das misst nicht die spätere gehostete URL. Die Korrektur für begrenzte Wiederholungen beim HLS-Parsen ergänzt im isolierten Vergleich desselben Quellstands 37 unkomprimierte / 36 gzip-Bytes ([Nachweis](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/parse-recovery-size-20261015.json)). Die Korrektur der Zuständigkeit bei der nativen Auto-Übergabe ergänzt weitere 101 unkomprimierte / 39 gzip-Bytes ([Nachweis](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/auto-recovery-size-20261015.json)). Vor den Korrekturen der Barrierefreiheitsregressionen ergibt das insgesamt 995 726 unkomprimierte Bytes; Build-Identität und gzip-Größe können sich im endgültigen Commit ändern. Maßgeblich für die exakt ausgelieferte Revision bleiben das endgültige `build/reports/classic-bundle.json` und `npm run check:size`. Der anschließende saubere Build `652726f8` einschließlich der Zeiger-/Dialogfokus-Korrekturen misst **995 858 unkomprimierte / 315 207 gzip-Bytes** für den vollständigen Web-Player ([Nachweis des finalen Artefakts](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json)). Sein Einstieg umfasst 875 197 / 270 425; die nativen Summen betragen 995 816 / 315 259. Die Grenzen dieses Stands behielten den bisherigen Spielraum für nativ/Node/Release-Suffix bei: 875 300 unkomprimiert / 271 600 gzip für den Einstieg; 996 100 / 316 400 für Einstieg + Anbieter.

<a id="post-beta-integration"></a>

## Integration nach der Beta

![Vollständiges JavaScript nach der Integration von beta.4](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

Der spätere Vergleich reproduziert den beta.4-Quellstand `39287792` gegenüber der Laufzeit `9663b681`, einschließlich Plex-Integration und Wiederherstellung beschädigter Einstellungen, mit denselben Versionen Node 26.8.2, Rollup 4.64.5 und Terser 5.51.2:

- Web-Einstieg: 848 315 / 262 443 → 879 533 / 271 761 unkomprimierte/gzip-Bytes.
- Web-Einstieg + alle Anbieter: 964 876 / 305 452 → 1 000 388 / 316 600.
- Nativer Einstieg + alle Anbieter: 964 834 / 305 520 → 1 000 346 / 316 654.
- Zunahme des gesamten Web-Payloads: **35 512 / 11 148 Bytes (3.68% / 3.65%)**.

Die Basis umfasst sieben Anbieterfamilien, die Integration acht einschließlich des bedarfsgeladenen Xtream. Die Einstiegsgrenzen dieses Stands lagen bei 879 900 / 273 000, die Gesamtgrenzen bei 1 000 800 / 317 800; Spielraum für nativ, Node und Release-Identität blieb erhalten. Beide lokalen Produktionsbuilds erzeugen fünf versionierte Laufzeitdateien neu und verzichten auf die Kennzeichnung als sauberer Quellstand. Es sind lokal reproduzierte Artefakte, nicht die veröffentlichten Beta-Binärdateien. Werkzeugversionen, Hashes und diese Einschränkung stehen im [Basisnachweis](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) und [Integrationsnachweis](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json). Der [Implementierungsbericht](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-de#post-beta-integration-and-review) erläutert Korrekturen und Validierung.

**Umfang:** Diese JavaScript-Summen enthalten keine externen Medien-Engines, Sprachwörterbücher, CSS, Bilder oder Videos. Historische Player-Pakete enthielten außerdem einen **464 652 Byte großen A/V-Clip**, der nicht zu den obigen Summen gehört. Seine heutige Auslieferung ist davon getrennt:

- **Repository:** `diagnostics/av-v1.mp4` bleibt mit Generator und Prüfer zur Reproduzierbarkeit erhalten. Eine Quelldatei aufzubewahren bedeutet nicht, sie in ein Paket aufzunehmen.
- **Pakete:** Web/OTTPlay Server, Tauri, Capacitor und Docker schließen den Clip aus. Das entfernt 464 652 unkomprimierte Medien-Bytes, ist aber keine gemessene Reduktion eines komprimierten Installers um 464 652 Bytes. Archivformat und andere Build-Änderungen beeinflussen dessen Größe.
- **Netzwerk:** Der Player lädt den Clip erst von here.now, wenn der Benutzer den [A/V-Test](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-de) startet. Der Test erfordert Internetzugang; für die Wiedergabe beim Start wird der Clip nicht geladen.

Die obigen historischen JavaScript-Messungen bleiben unverändert. Um den Einfluss der gehosteten URL auf JavaScript oder einen aktuellen Installer zu messen, ist ein neuer Vergleich nötig. Die 88 lokalisierten README-Dateien sind Repository-Dokumentation, kein Player-Payload. Dieser Byte-Vergleich erlaubt keine Aussage über Startzeit, Bildrate, Speicherbedarf oder Leistung bei großen Katalogen. Dafür sind separate Messungen auf Zielgeräten erforderlich.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
