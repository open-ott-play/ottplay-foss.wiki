# Ручна перевірка зображення та звуку

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Відновлення потоку](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-uk) · [Специфікація зразка](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/README.md)

Виберіть **меню програвача → Інформація → Звук → Відтворити**, щоб перевірити зображення та звук за допомогою відомого восьмисекундного ролика. Це звукова A/V-перевірка; демонстрація рухомого візерунка під час першого знайомства із застосунком беззвучна.

![A/V-перевірка: джерело в репозиторії, розміщений ролик і явний запуск](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/av-check-flow.svg)

<a id="start-the-check"></a>

## Запуск перевірки

1. Установіть комфортну гучність телевізора, колонок або навушників. Перевірка використовує поточну гучність програвача й тимчасово вмикає звук його відео; системну гучність телевізора вона не підвищує.
2. Відкрийте меню програвача, виберіть **Інформація**, потім **Звук**, потім **Відтворити**. Саме відкриття меню не завантажує й не відтворює ролик.
3. Дивіться на екран і слухайте описану нижче послідовність. Для дострокового завершення виберіть **Інформація → Звук → Зупинити**.

Перевірка використовує керований головний шлях HTML5, коли програвач простоює або прямий ефір відтворюється чи призупинений. Вона відмовляє за активного запиту VOD/архіву, запиту прямого ефіру, який ще завантажується, і режиму очікування. Вона також недоступна, якщо адаптер пристрою замінює головний рушій, зокрема **PC2/Video.js** і нативні заміни рушія; саме використання елемента HTML5 video не робить адаптер сумісним. Відмова не замінює поточне відтворення. Щоб перевірити зі стану простою, спершу зупиніть поточний запит; на цих адаптерах це не вмикає перевірку. Назви меню відповідають вибраній мові інтерфейсу.

<a id="what-you-should-see-and-hear"></a>

## Що має бути видно й чутно

На тлі рухається тестовий візерунок. Короткі білі позначки спалахують у верхній лівій або правій половині синхронно з тихими звуковими імпульсами тривалістю приблизно 150 ms:

- **0–2 секунди:** щосекунди імпульс 440 Hz у лівому каналі зі спалахом лівої позначки.
- **2–4 секунди:** імпульс 880 Hz у правому каналі з правою позначкою.
- **4–6 секунд:** імпульси в обох каналах, обидві позначки.
- **6–8 секунд:** візерунок далі рухається без звуку. Ця тиша навмисна.

Монофонічний телевізор або зведення каналів може відтворювати обидва канали одним динаміком. Перевірте фізичний екран і звуковий вихід самостійно. Програвач не вимірює вихід динаміків і не видає автоматичний висновок про успіх чи невдачу A/V-перевірки.

<a id="where-the-clip-comes-from"></a>

## Звідки береться ролик

Програвач використовує цю абсолютну HTTPS-адресу:

[`https://mantra-basin-76mq.here.now/diagnostics/av-v1.mp4`](https://mantra-basin-76mq.here.now/diagnostics/av-v1.mp4)

Він запитує ролик лише після вибору **Відтворити**, ніколи не завантажуючи наперед під час запуску. Файл має **464 652 байти**, відео H.264 baseline 640×360 / 25 fps і стереозвук AAC. Його виключено з пакетів Web, OTTPlay Server, Tauri, Capacitor і контейнерів. [Початковий файл](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/av-v1.mp4), генератор і верифікатор залишаються в репозиторії; вони не є автономним резервом установленого програвача.

Потрібні інтернет і робоче HTTPS-з'єднання з цим хостом. Вбудованого резерву чи альтернативного діагностичного URL немає. Відкриття посилання в браузері допомагає перевірити доступність файла, але не перевіряє володіння декодером програвача чи повернення до каналу. Хостинг отримує звичайні відомості про з'єднання; див. [подробиці конфіденційності](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/privacy-policy.md#optional-hosted-audio-video-check).

<a id="how-playback-returns"></a>

## Як повертається відтворення

Перевірка використовує головний декодер і тимчасово замінює зображення прямого ефіру. Вона завершується наприкінці ролика, після **Звук → Зупинити** або за помилки медіа. **Захисний термін 15 секунд починається з прийняття перевірки** й охоплює завантаження; тому повільне завантаження може завершити її до відтворення всіх восьми секунд.

На цих шляхах програвач намагається відновити збережений запит прямого ефіру в актуальній точці трансляції, включно зі станом паузи, лише якщо запит ще належить поточному джерелу й інше відтворення не перебрало керування. URL прямого ефіру визначається заново; відновлення й далі залежить від провайдера та мережі. Перевірка з простою повертається в простій.

Звичайна команда відтворення **Stop**, режим очікування або вибір іншого каналу скасовують перевірку без повторного запуску збереженого каналу. Зміна джерела чи його сесії також запобігає застарілому відновленню. Під час виходу перевірка скасовує своє тимчасове ввімкнення звуку; якщо ви вимкнули звук під час перевірки, він залишається вимкненим. Вона не змінює збережений вибір рушія, не записує тестові секунди до історії каналу й не надсилає ОС хибне завершення каналу або тестові метадані.

<a id="if-the-result-is-unexpected"></a>

## Якщо результат несподіваний

- **Перевірка не запускається:** переконайтеся, що програвач простоює або перебуває на вже відтворюваному/призупиненому живому каналі через керований головний шлях HTML5, без заміни рушія пристроєм. Непідтримуваний стан або помилка медіа може показати **“Stream could not be played”**.
- **Нічого не завантажується або перевірка закривається раніше:** перевірте інтернет і пряме HTTPS-посилання. Мережева помилка чи вичерпання терміну не доводять несправність декодера або динаміків. Відновіть зв'язок перед повторним відтворенням.
- **Зображення є, звуку немає:** останні дві секунди навмисно беззвучні. У перші шість секунд перевірте вимкнення звуку/гучність програвача, гучність телевізора, вибраний аудіовихід і підключення колонок/навушників.
- **Звучить лише один фізичний динамік:** спершу перевірте монофонічний вихід чи зведення каналів телевізора, перш ніж вважати це помилкою маршрутизації каналів.

Це коротка перевірка відомого MP4 через керований головний шлях HTML5 для зображення/звуку. Вона не доводить працездатність потоку провайдера, HLS/DASH, DRM, багатоканального звуку або вищої роздільності й не вимірює пропускну здатність мережі чи затримку синхронізації. Обмеження якості та налаштування резервних живих потоків не змінюють цей діагностичний ролик.

Володіння й очищення перевіряють [`tests/test_media_backend.cjs`](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/tests/test_media_backend.cjs) та [`tests/test_port_engine_lifecycle.cjs`](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/tests/test_port_engine_lifecycle.cjs). Автоматичні перевірки декодування й життєвого циклу не замінюють перегляд і прослуховування на реальному пристрої; цей посібник не заявляє нових результатів фізичних перевірок.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
