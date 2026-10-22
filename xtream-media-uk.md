<a id="xtream-movies-and-series"></a>

# Фільми та серіали Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Поліпшення](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk)

Налаштуйте провайдера Xtream і завантажте його каталог ефіру, а потім відкрийте медіатеку. **Movies** і **Series** — окремі кореневі розділи, що завантажуються на вимогу: відкриття медіатеки не завантажує обидва каталоги. Відкриття серіалу завантажує відомості про епізоди. Наявний парсер Xtream у спільному ядрі створює ідентичності й URL потоків; класичний адаптер відповідає лише за подання та час життя запитів.

Кожен вибір знову розв'язує свій стабільний запит щодо поточного облікового запису. Збережені елементи не містять автентифікованого URL потоку. Видалений елемент не можна відновити з раніше розв'язаного рядка адаптера. Заміна облікових даних/провайдера або закриття контексту-власника скасовує незавершені операції; застарілі відповіді не можуть заповнити екран наступного облікового запису. Назви й зображення від провайдера залишаються даними провайдера.

```mermaid
sequenceDiagram
  actor Viewer as Глядач
  participant Library as Медіатека
  participant Adapter as Адаптер
  participant API as API Xtream
  Viewer->>Library: Фільми / Серіали
  Library->>Adapter: Завантажити вибраний розділ
  Adapter->>API: Автентифікація + вибраний каталог
  API-->>Library: Стабільні метадані елемента
  Viewer->>Library: Відтворити елемент / епізод
  Library->>Adapter: Розв'язати поточне посилання на елемент
  Adapter->>API: Поточний каталог / відомості про серіал
  API-->>Adapter: Доступний зараз для відтворення елемент
  Adapter-->>Library: URL у пам'яті, належить поточному обліковому запису
```

Провайдер має дозволяти запити клієнта (CORS або налаштований нативний транспорт), а пристрій — підтримувати повернуті медіа. Це не офлайн-каталог, міграція між обліковими записами, обхід DRM чи новий транскодер. Актуальність каталогу потребує запиту під час вибору. Помилки повідомляються через наявну локалізовану помилку медіатеки; недоступні результати не запускають відтворення.

Виконайте `node tests/test_xtream_media.cjs` для перевірки розділів на вимогу, закодованих облікових даних, збережених запитів без секретів, видалених елементів і скасування джерела; `node tests/test_provider_drivers.cjs` перевіряє справжній життєвий цикл провайдера.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
