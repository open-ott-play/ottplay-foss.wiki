# Zlepšení spolehlivosti a přehrávání médií

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Wiki](https://github.com/open-ott-play/ottplay-foss/wiki/Home-cs) · [Architektura](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/architecture.md)

Tento průvodce popisuje implementaci v revizi zdrojů této stránky, nikoli možnosti starší nainstalované verze. Přehrávač, řídicí služba/CLI a nativní aplikace Android jsou samostatné artefakty. Aktualizace jednoho neaktualizuje ostatní.

![Odpovědnosti a hranice důvěry](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/roadmap-components.svg)

Viz [naměřená velikost v bajtech a srovnávací graf](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-cs); rychlost běhu a přehrávání na zařízeních jsou samostatné přejímací kontroly.

<a id="what-is-implemented"></a>

## Co je implementováno

1. **Známá zvuková a obrazová ukázka.** [Informace → Zvuk](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-cs) přehrává osm sekund dlouhý klip z here.now (vyžaduje internet) s levými/pravými tóny a odpovídajícími záblesky. Stahuje se pouze po volbě **Přehrát**, nikdy při spuštění; mediální soubor není součástí balíčků přehrávače. Hlavní dekodér HTML5 si dočasně vypůjčuje jen v nečinnosti nebo při živé televizi. Nezapisuje historii sledování. [Specifikace ukázky](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/README.md).
2. **Obnovitelné nastavení Local/Home.** Řídicí CLI dokáže předvolbu naplánovat, použít, obnovit a ověřit. Před opakováním zápisu s nejistým výsledkem porovná uložená nastavení. [Postup řízení](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.md).
3. **Omezená obnova přehrávání.** Přechodné chyby HLS/Shaka sdílejí konečná pravidla obnovy. Selhání autentizace a nepodporované DRM jsou konečné. Stop, změna kanálu a výměna zdroje ruší zastaralé operace.
4. **Uložené limity kvality.** Maximální výška a datový tok omezují adaptivní výběr; přechod na nativní přehrávání nesmí potichu obejít aktivní limit.
5. **Předvolby stop v nativním Androidu.** Samostatná aplikace Android si pamatuje záměr podle jazyka/role/popisku, včetně Auto a vypnutých titulků, místo přenášení indexu stopy z jiného streamu.
6. **Operátoři příkazů s omezeným oprávněním.** Řadič může povolit přihlašovacím údajům konkrétní zařízení/akce bez předání administrátorských údajů.
7. **Výslovné vazby XMLTV.** Kanál v rámci seznamu lze svázat s konkrétním zdrojem a ID XMLTV. [Vazby programu a přístupnost](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-cs).
8. **Filmy a seriály Xtream.** Mediální knihovna načte vybraný katalog až na vyžádání a poté epizody seriálu. [Kontrakt knihovny](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs).
9. **Přístupné klasické ovládání.** Seznamy kanálů zpřístupňují význam výběru; modální dialogy udržují a obnovují fokus klávesnice; oznámení mají živou oblast.
10. **Trvalé výsledky příkazů.** Volitelný omezený žurnál řadiče uchovává metadata deduplikace a výsledků. Restart nikdy slepě neopakuje příkazy.
11. **Výslovné předání zařízení.** Odkazy na živé vysílání/archiv se předávají přehrávači se stejným nakonfigurovaným zdrojem. Cíl si vyřeší vlastní URL. [Kontrakt](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs).
12. **Výslovné záložní streamy.** Živé kanály mohou používat nakonfigurované alternativy v rámci stejných konečných pravidel obnovy. [Limity, obnova a zálohy](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-cs).
13. **Obnovitelné dávky nastavení.** Nativní localStorage používá žurnál vrácení změn pro podporované zápisy více klíčů. [Záruky úložiště](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs).

<a id="language-and-compatibility-coverage"></a>

## Jazykové pokrytí a kompatibilita

Přehrávač obsahuje 88 překladových katalogů. Sedm nových popisků kvality/médií je přeloženo v každém katalogu; ostatní nová menu používají existující překlady. Kontroly katalogů ověřují shodu klíčů, zástupné parametry a posouzené výjimky. Párové technické průvodce vysvětlují stejné limity implementace ve [24 jazycích dokumentace](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md). [Lokalizované vstupní stránky](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/readme/README.md) jsou stručné příručky pro začátek, nikoli tvrzení, že každý historický technický dokument má 88 úplných překladů.

Klasický výstup zachovává syntaxi ES5. To neznamená, že každé zařízení podporuje všechny kodeky, webová API, záruky úložiště nebo nativní integrace. Ukázka A/V je omezena na hlavní spravovanou cestu HTML5; nahrazující zařízeníové enginy jako PC2/Video.js a nativní enginy jsou vyloučeny. Výslovné vazby programu používají hostovanou nebo nativní implementaci XMLTV; volitelné externí protokoly companion je nemusí podporovat. Přejímka pro konkrétní zařízení nadále vyžaduje skutečné zařízení.

<a id="reproduce-the-checks"></a>

## Zopakování kontrol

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

Mediální ověřovač vyžaduje FFmpeg/FFprobe. Dekóduje oba zvukové kanály a kontroluje jejich energii, oddělení a ticho; samotná existence stopy AAC nedokazuje slyšitelný obsah. Běžné testy JavaScriptu ověřují rušení, neúspěšné zápisy, obnovu po restartu, změny zdroje a neplatné vstupy. Závěrečné kontroly balíčku zahrnují volitelné rodiny poskytovatelů, nejen hlavní vstupní soubor.

V řadiči spusťte `go test -race ./...`, `go vet ./...` a `python3 -m unittest discover -s tests`. V nativním Androidu spusťte jednotkové testy předvoleb stop a záloh nastavení a sestavte ladicí APK. CI každého repozitáře platí pro příslušný commit, nikoli pro později změněný strom.

<a id="physical-acceptance-before-promotion"></a>

## Fyzická přejímka před povýšením verze

- Na cílovém televizoru spusťte kontrolu A/V a potvrďte levý/pravý zvuk, viditelné záblesky, Stop a návrat k živému vysílání. Testy dekodéru nedokazují zvuk HDMI ani plynulost.
- Vyzkoušejte povolené/odmítnuté streamy, nefunkční zálohu a změnu kanálu během čekajícího opakování. Potvrďte zvolený limit kvality na skutečném backendu.
- Otestujte fokus seznamů/dialogů klávesnicí, dálkovým ovladačem a dostupnou čtečkou obrazovky.
- Přiřaďte dva podobné názvy kanálů k různým ID XMLTV a ověřte programová data.
- Přerušte použití testovací předvolby, restartujte řadič, pokračujte a ověřte výsledek. Předejte přehrávání shodně i odlišně nakonfigurovanému zdroji.
- V nativním Androidu přepněte mezi streamy s jiným pořadím stop, restartujte aplikaci a potvrďte výslovné Auto/Off a preferovaný jazyk.

Úspěšné odeslání, uložená nastavení, dekódované ukázky a úspěšné jednotkové testy jsou různé důkazy. Povýšení vydání musí toto rozlišení zachovat; viz [strategie vydávání](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md).

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
