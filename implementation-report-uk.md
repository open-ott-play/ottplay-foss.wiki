# Від переліку функцій до перевіреної поведінки

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Контракти функцій](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk) · [Дані про розмір](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-uk)

Цей звіт фіксує реалізацію й зміцнення, а не оголошує реліз. Виміряний знімок програвача — `652726f8`; окремо зібраний знімок нативного Android — `be0d800`. CI, злиття та просування релізу залишаються окремими контрольними етапами. Пізніші коміти лише документації чи тестів не перетворюють локальну перевірку на доказ оновлення встановленого пристрою. Наведені нижче стани стосуються цих історичних знімків; це не поточний трекер релізів. Опубліковані збірки доступні в [GitHub Releases](https://github.com/open-ott-play/ottplay-foss/releases).

![Процес реалізації та етапи приймання](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-process.svg)

<a id="how-the-work-was-checked"></a>

## Як перевіряли роботу

Початковий запит розділили на 13 придатних до використання функціональних частин для класичного програвача, служби керування/CLI та незалежного нативного застосунку Android. Відповідальність розподілили за компонентами, щоб паралельні зміни можна було рецензувати й інтегрувати, не замінюючи роботу іншого компонента. Новий інтерфейс повторно використовував наявні перекладені підписи або додавав записи каталогів для всіх 88 мов; повні інженерні посібники спочатку писали англійською та російською. Основний посібник і парні настанови щодо функцій тепер мають повні видання [24 мовами документації](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md).

Після реалізації відбулися незалежне перехресне рецензування та виконувані регресійні тести. Перед зміною коду кожну повідомлену проблему перевіряли на реальному шляху callback, декодера, сховища або фокуса. Падіння тестів розділяли на регресії поведінки та застарілі селектори. Наприклад, зміна класичних рядків із `button` на `option` потребувала оновлення селекторів, але не виправдовувала послаблення очікуваної поведінки клацання.

Чисті виробничі збірки потім перевіряли створені артефакти ES5 і повний обсяг JavaScript, включно з необов'язковими модулями провайдерів. Цільові браузерні тести використовували постачені завантажувач, пакет і адаптери пристроїв. Нативний Android мав окремий запуск тестів Gradle, lint і пакування. Після push перевірки PR та обговорення рецензування перевіряються знову; успішна локальна збірка їх не замінює.

<a id="what-changed-during-review"></a>

## Що змінилося під час рецензування

![П'ять виправлених поведінок і виміряний обсяг JavaScript](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-results.svg)

- **Розбір HLS і повторні спроби:** помилки розбору спочатку належали до загальної мережевої класифікації. Тепер вони допускають щонайбільше одне перепідключення до того самого URL у межах двох спроб для тимчасових помилок; нові декодери й резервні URL не скидають ліміт. Остаточна помилка автентифікації/DRM також скасовує вже заплановану тимчасову спробу.
- **Нативний резервний перехід Auto:** обробка нативної помилки могла завершити запит, коли Auto вже володів резервним переходом. Тепер наявний власник зберігає цей перехід; скасування й далі знецінює його відкладені callback.
- **Enter у модальному вікні:** автоматичний фокус на першій кнопці скасування перетворював Enter у діалозі очікування Plex на скасування. Тепер діалоги починаються з фокусом на самому діалозі. Tab явно переходить до кнопок; звичайні інформаційні діалоги й підтвердження зберігають поведінку Enter та Escape/Назад.
- **Вибір вказівником на PC:** фокус миші змінював виділення до обробника клацання, перетворюючи перше клацання на активацію. Фокус від вказівника більше не виділяє рядок заздалегідь. PC і далі спочатку вибирає, потім активує; LG зберігає дію одним клацанням. Фокус клавіатури й далі слідує за виділенням.
- **Доріжки Android:** вибір без підпису для поточного елемента міг стиратися власним підтвердженням Auto чи оновленням налаштування субтитрів або переходити до іншого елемента з рівним `TrackGroup`. Тепер він переживає відкладені записи лише для свого поточного елемента. Семантичні вподобання використовують мову/роль/підпис; збереженням володіє ViewModel, тому закриття панелі не скасовує запис.

Реалізовані 13 частин: зразок A/V; відновлюване налаштування Local/Home; обмежене відновлення; стелі якості; вподобання доріжок Android; ключі керування з обмеженою областю; прив'язки XMLTV; фільми/серіали Xtream; класична доступність; стійкі результати команд; явна передача; резервні потоки; відновлювані пакети налаштувань. [Посібник із функцій](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk) визначає область і обмеження кожної.

<a id="evidence-and-remaining-gates"></a>

## Докази й решта етапів

Для `652726f8` пройшли п'ять цільових браузерних сценаріїв: навігація вказівником LG webOS, навігація LG NetCast, поведінка двох клацань PC, клавіатурна семантика діалогів та колекція/розв'язання/скасування/повтор Plex. Пройшли TypeScript, модульна fixture доступності, цільовий lint, ES5 і перевірки бюджету пакета. Повний браузерний запуск цієї збірки завершився з **194 успішними тестами та одним пропущеним**: нативний HLS потребує WebKit, а цей запуск використовував Chromium. Хмарний CI та погоджена послідовність злиття залишаються окремими етапами.

Решту ланцюжка `test:port` і `test:unified` завершили відновленими сегментами після виправлення окремих тестових fixtures. Кожну невдалу ціль успішно запустили знову, решта команд теж завершилася успішно; це не твердження про один безперервний запуск `npm test`. Точний крок CI мосту Android із дев'яти команд також пройшов локально.

Для Android `be0d800` локально пройшли **101 тест застосунку та 62 тести спільного ядра**, а також lint debug/release, складання APK Debug/Release/Full, релізного bundle та компіляція APK androidTest. Компіляція APK інструментованих тестів не означає виконання на пристрої. На три підтверджені зауваження відповіли й вирішили їх в [Android PR 68](https://github.com/open-ott-play/ottplay-android/pull/68). PR пройшов перевірки й був злитий як `5b644b94`; CI після злиття відстежується окремо. На діаграмі загальний етап CI/релізу програвача залишається незавершеним.

Повний веб-JavaScript змінився з **964,459 / 305,344** байтів raw/gzip до **995,858 / 315,207**: **+31,399 / +9,863 байтів** (приблизно 3.26% / 3.23%). Функціональний кандидат мав 995,587 / 315,103; подальше зміцнення додало 271 / 104. Остаточний основний вхідний файл знімка — 875,197 / 270,425. Див. [базове вимірювання](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json), [вимірювання фінального артефакту](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json) та [метод вимірювання](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-uk). Коми в цих кількостях байтів відокремлюють тисячі.

Це історичний обсяг JavaScript у байтах, **а не виміряне прискорення**. Підсумки не включають медіарушії, словники, CSS, зображення та відео. Пакети цього знімка окремо містили A/V-ролик на 464,652 байти. Після [зміни хостингу](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-uk) `diagnostics/av-v1.mp4` залишається в репозиторії з генератором і перевіряльником для відтворюваності, але виключений із пакетів Web/OTTPlay Server, Tauri, Capacitor та Docker. Програвач завантажує його з here.now лише для явно запущеної A/V-перевірки, що потребує інтернету; стартове відтворення його не завантажує. Видалення 464,652 нестиснутих байтів медіа не встановлює економію в стиснутих інсталяторах і не змінює історичні вимірювання JavaScript. Час запуску, рівномірність кадрів, пам'ять, робота читача екрана, справжній звук HDMI і поведінка провайдерів потребують власних вимірювань на цільових пристроях. Звіт не заявляє нового результату на фізичному пристрої чи випуску бети. [Перелік фізичного приймання](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk#physical-acceptance-before-promotion) та [стратегія релізів](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md) залишаються критеріями просування.

<a id="post-beta-integration-and-review"></a>

## Інтеграція й рецензування після бети

Після публікації beta.4 у цю гілку інтегрували вихідний стан `39287792`. Ревізія виконання `9663b681` також виправляє повернення до краю живого ефіру під обмеженнями якості HLS і робить пошкоджений журнал налаштувань відновлюваним до звичайного запуску. Екран відновлення блокує часткове завантаження стану акаунта, підтримує повтор і підтверджене скидання, зберігає сторонні cookie та не дозволяє старим налаштуванням із cookie повернутися після скидання. Див. [процес відновлення](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk) та його SVG-діаграму.

![Повне порівняння JavaScript після бети](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

Відтворення обох вихідних версій із Node 26.8.2, Rollup 4.64.5 і Terser 5.51.2 дає **964,876 / 305,452** байти raw/gzip для вихідної beta.4 та **1,000,388 / 316,600** для інтеграції: **+35,512 / +11,148 байтів** (3.68% / 3.65%). Підсумки включають усіх необов'язкових провайдерів: сім у базі та вісім в інтеграції. Новий вхідний файл — 879,533 / 271,761. Це окреме порівняння, відмінне від попередніх зафіксованих графіків.

Обидві локальні виробничі збірки заново генерують п'ять відстежуваних файлів виконання й не заявляють ревізію чистих джерел. Звіти фіксують це обмеження замість представлення локальних файлів як опублікованих релізних артефактів: [база](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) та [інтеграція](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json). Інтеграційна збірка й перевірки ES5/нативного коду проходять. Також проходять шість цільових браузерних перевірок: відновлення/скидання журналу, клавіатура діалогів, вказівник LG webOS і NetCast, вибір двома клацаннями PC та очікування Plex із власником.

<a id="browser-gate-integration"></a>

## Інтеграція браузерного етапу

![Підтверджені результати локальної перевірки браузерів](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/browser-verification-results.svg)

Вихідна ревізія `c52f4d07` включає PR 779 із main `1ecbc0e7`. Команди тестів, перевірки відновлення та твердження для діалогів Plex обох гілок збережені. Проходять TypeScript, lint, документація, контракти пакування/лінкера, виробнича збірка та повні перевірки скомпільованих пакетів. Усі 27 створених JavaScript-файлів програвача/провайдерів залишаються побайтово тотожними виміряним вище артефактам. Повний набір браузерних тестів пристроїв цієї збірки завершується з **196 успішними тестами та одним очікуваним пропуском Chromium** для нативного HLS, якому потрібен WebKit.

Точний упакований архів Mode A розпакували лише після перевірки джерела, контрольної суми й складу пакетів/провайдерів. Chromium 156.0.8078.4, Firefox 157.0 і WebKit 27.2 кожен пройшов усі п'ять сценаріїв профілю без пропусків і повторів: **15 локальних успіхів** із Playwright 1.64.0. Реальний хост працював на macOS 26.7.1, а не на раннері `macos-15`, названому в обраних профілях. Протоколи явно фіксують цю відмінність і **не є проходженням хмарної матриці чи кваліфікацією релізу**. Див. [локальний підсумок](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/summary.json) і [рецепт відтворення](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/reproduce.sh), який очікує наявну виробничу збірку й відмовляється замінювати каталог розпакованого кандидата.

[Браузерна політика](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-uk) вимагає п'яти хмарних цілей і 25 виконань сценаріїв для перевірок PR/бети; повний RC має 35 цілей і 166 виконань. Це налаштовані вимоги, а не виміряне покриття.

![Як перевірка кандидата створює докази](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/candidate-verification-flow.svg)

Окремий [бета-пайплайн](https://github.com/open-ott-play/ottplay-foss/actions/runs/38856793467) для main `1ecbc0e7` завершився успішно. Він не включає цей PR. Інтеграції досі потрібні власні успішні хмарний CI і рецензування, а потім координація релізу; наведені локальні результати не стверджують, що ці етапи доставки пройдено.

<a id="delivery"></a>

## Доставка

- [Програвач, документація й i18n — PR 781](https://github.com/open-ott-play/ottplay-foss/pull/781).
- [Сервер керування та CLI — PR 106](https://github.com/open-ott-play/ottplay-control-server/pull/106).
- [Вподобання доріжок Android — PR 68](https://github.com/open-ott-play/ottplay-android/pull/68).

Ці PR містять поточний стан CI та злиття. Зміна програвача йде після погоджених поточних виправлень Plex та їхньої бети як окрема хвиля доставки.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
