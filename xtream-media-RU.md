<a id="xtream-movies-and-series"></a>

# Фильмы и сериалы Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Улучшения](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU)

Настройте провайдера Xtream и загрузите его каталог эфира, затем откройте медиатеку. **Movies** и **Series** — отдельные корневые разделы с загрузкой по требованию: открытие медиатеки не скачивает оба каталога. При открытии сериала загружаются сведения об эпизодах. Существующий парсер Xtream в общем ядре создаёт идентичности и URL потоков; классический адаптер отвечает только за представление и время жизни запросов.

При каждом выборе стабильный запрос заново разрешается для текущего аккаунта. В сохранённых элементах нет аутентифицированного URL потока. Удалённый элемент нельзя восстановить из ранее разрешённой строки адаптера. Замена учётных данных/провайдера или закрытие контекста-владельца отменяет незавершённые операции; устаревшие ответы не могут заполнить экран следующего аккаунта. Предоставленные провайдером названия и изображения остаются данными провайдера.

```mermaid
sequenceDiagram
  actor Viewer as Зритель
  participant Library as Медиатека
  participant Adapter as Адаптер
  participant API as API Xtream
  Viewer->>Library: Фильмы / Сериалы
  Library->>Adapter: Загрузить выбранный раздел
  Adapter->>API: Аутентификация + выбранный каталог
  API-->>Library: Стабильные метаданные элемента
  Viewer->>Library: Воспроизвести элемент / эпизод
  Library->>Adapter: Разрешить текущую ссылку на элемент
  Adapter->>API: Текущий каталог / сведения о сериале
  API-->>Adapter: Доступный сейчас для воспроизведения элемент
  Adapter-->>Library: URL в памяти, принадлежит текущему аккаунту
```

Провайдер должен разрешать запросы клиента (CORS или настроенный нативный транспорт), а устройство — поддерживать возвращаемые медиа. Это не офлайн-каталог, миграция между аккаунтами, обход DRM или новый транскодер. Актуальность каталога требует запроса при выборе. Ошибки сообщаются через существующую локализованную ошибку медиатеки; недоступные результаты не запускают воспроизведение.

Выполните `node tests/test_xtream_media.cjs` для проверки разделов по требованию, закодированных учётных данных, сохранённых запросов без секретов, удалённых элементов и отмены источника, а `node tests/test_provider_drivers.cjs` — для реального жизненного цикла провайдера.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
