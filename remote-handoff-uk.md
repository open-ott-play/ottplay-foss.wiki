<a id="explicit-playback-handoff"></a>

# Явне передавання відтворення

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Поліпшення](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk)

З оновленими плеєром і CLI керування виконайте `ott handoff SOURCE TARGET`. Джерело продовжує відтворення. На цілі мають бути налаштовані те саме джерело/обліковий запис і унікальний стабільний ID каналу. Посилання на канали — це версійовані локальні відбитки, а не сирі ID елементів провайдера. Класичні рядки M3U використовують точну URL-адресу потоку лише як вхід локального хешування. Тому незалежно підписані або переписані URL з міркувань безпеки не зіставляються. Нечітке зіставлення назв не застосовується; облікові дані та придатні для відтворення URL не передаються. Версія 1 підтримує ефір/архів для M3U, Xtream і Stalker; VOD/серіали та постійну синхронізацію історії перегляду не підтримує.

`playback_handoff_export` приймає порожні параметри й повертає `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

Архівні посилання використовують `kind: "archive"` та ціле `archive_start` (поточна точка відтворення в секундах Unix). `playback_handoff_import` приймає лише `{"handoff": ...}`. Перед надсиланням команди ціль перевіряє ідентичність каталогу, доступність архіву, батьківські/кіоскові правила та поточне володіння керуванням. Потоки вона визначає через власного провайдера. Прийнятий імпорт повертає `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. Надсилання не підтверджує декодоване відео чи чутний звук через HDMI.

Відмови показують лише код помилки: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. Посилання мають обмеження; отримувач відхиляє додаткові поля. Для експорту/імпорту використовуйте обмежені дозволи оператора й захищайте з'єднання з контролером. Ідентичність джерела — це непрозорий ключ зіставлення, а не облікові дані, що передають право доступу.

Виконайте `node tests/test_remote_handoff.cjs`. Відомості про автентифікацію, результати та TTL команд наведено в [посібнику з керування](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md).

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
