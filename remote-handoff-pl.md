<a id="explicit-playback-handoff"></a>

# Jawne przekazanie odtwarzania

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Ulepszenia](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-pl)

Po zaktualizowaniu odtwarzacza i CLI sterowania uruchom `ott handoff SOURCE TARGET`. Źródło nadal odtwarza. Cel wymaga tak samo skonfigurowanego źródła/konta i unikalnego, stabilnego ID kanału. Odwołania do kanałów są wersjonowanymi lokalnymi odciskami, nigdy surowymi ID elementów dostawcy. Klasyczne wiersze M3U używają dokładnego URL strumienia wyłącznie jako danych wejściowych lokalnego skrótu. Niezależnie podpisane lub przepisane URL nie są zatem dopasowywane, ze względów bezpieczeństwa. Nie stosuje się przybliżonego dopasowania nazw ani nie przesyła danych logowania lub odtwarzalnych URL. Wersja 1 obsługuje transmisję na żywo/archiwum dla M3U, Xtream i Stalker; nie obsługuje VOD/seriali ani ciągłej synchronizacji historii oglądania.

`playback_handoff_export` przyjmuje puste parametry i zwraca `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Odwołania do archiwum używają `kind: "archive"` oraz całkowitego `archive_start` (bieżący punkt odtwarzania w sekundach uniksowych). `playback_handoff_import` przyjmuje tylko `{"handoff": ...}`. Przed wysłaniem polecenia cel sprawdza tożsamość katalogu, dostępność archiwum, zasady kontroli rodzicielskiej/kiosku i bieżącą własność sterowania. Rozwiązuje strumienie przez własnego dostawcę. Przyjęty import zwraca `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. Wysłanie nie potwierdza zdekodowanego obrazu ani słyszalnego dźwięku HDMI.

Odmowy ujawniają tylko kod błędu: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Odwołania mają ograniczenia; odbiorca odrzuca dodatkowe pola. Używaj ograniczonych uprawnień operatora do eksportu/importu i zabezpiecz połączenie ze sterownikiem. Tożsamość źródła jest nieprzezroczystym kluczem dopasowania, a nie przenośnym poświadczeniem dostępu.

Uruchom `node tests/test_remote_handoff.cjs`. Informacje o uwierzytelnianiu, wynikach i zachowaniu TTL poleceń zawiera [przewodnik sterowania](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md).

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
