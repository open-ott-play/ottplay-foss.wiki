<a id="explicit-playback-handoff"></a>

# Výslovné předání přehrávání

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Vylepšení](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-cs)

S aktualizovaným přehrávačem a řídicím CLI spusťte `ott handoff SOURCE TARGET`. Zdroj pokračuje v přehrávání. Cíl potřebuje stejně nastavený zdroj/účet a jedinečné stabilní ID kanálu. Odkazy na kanály jsou verzované místní otisky, nikdy nezpracovaná ID položek poskytovatele. Klasické řádky M3U používají přesnou URL streamu pouze jako vstup místního hashe. Nezávisle podepsané nebo přepsané URL se proto z bezpečnostních důvodů nespárují. Nepoužívá se přibližné porovnávání názvů a nepřenášejí se přihlašovací údaje ani přehratelné URL. Verze 1 podporuje živé vysílání/archiv pro M3U, Xtream a Stalker; VOD/seriály a průběžná synchronizace historie sledování podporovány nejsou.

`playback_handoff_export` přijímá prázdné parametry a vrací `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Odkazy na archiv používají `kind: "archive"` a celočíselné `archive_start` (aktuální bod přehrávání v unixových sekundách). `playback_handoff_import` přijímá pouze `{"handoff": ...}`. Cíl před odesláním příkazu ověří identitu katalogu, dostupnost archivu, rodičovská/kiosková pravidla a aktuální vlastnictví řízení. Streamy vyhledá prostřednictvím vlastního poskytovatele. Přijatý import vrací `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. Odeslání nepotvrzuje dekódované video ani slyšitelný zvuk přes HDMI.

Odmítnutí zveřejní pouze chybový kód: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Odkazy mají stanovené meze; příjemce odmítá další pole. Pro export/import používejte omezená oprávnění operátora a chraňte spojení s řadičem. Identita zdroje je neprůhledný párovací klíč, nikoli přenositelný přístupový údaj.

Spusťte `node tests/test_remote_handoff.cjs`. Podrobnosti o ověřování, výsledcích a chování TTL příkazů uvádí [průvodce řízením](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md).

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
