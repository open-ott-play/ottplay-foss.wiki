<a id="recoverable-multi-key-settings"></a>

# Восстановимые настройки с несколькими ключами

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Улучшения](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU)

Поддерживаемые пакетные записи localStorage используют `ottplaySettingsJournalV1` — внутренний журнал отмены, который не включается в экспорт, облачные данные и обычное перечисление настроек. Перед изменением компонент записи сохраняет старую/новую строку каждого ключа (или null), перечитывает журнал, записывает и проверяет пакет, затем удаляет журнал как точку фиксации. Изменения во время выполнения публикуются только пока зафиксированный владелец настроек остаётся текущим. Импорт не очищает посторонние ключи.

Миграция родительского PIN сохраняет точное исходное значение в памяти для проверки конфликтов, но записывает в качестве значения отката только его защищённую замену. Неудачный импорт или прерванное восстановление не должны возвращать читаемый старый PIN. Формат журнала остаётся версии 1. Перед обновлением или восстановлением старых настроек прочитайте [о миграции PIN и ограничениях](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md).

```mermaid
flowchart LR
  A[Сохранить старые и новые значения] --> B[Записать и перечитать журнал отмены]
  B --> C[Записать и проверить настройки]
  C --> D[Удалить журнал: фиксация]
  B -. прервано .-> R[Следующий запуск: защищённый откат]
  C -. прервано .-> R
  R -->|успех| H[Загрузить настройки]
  R -->|ошибка| Q[Восстановление: настройки заблокированы]
  Q -->|Повторить| R
  Q -->|Очистка подтверждена| X[Очистить настройки и перезагрузить]
  D --> P[Опубликовать текущие значения выполнения]
```

При запуске восстановление выполняется до загрузки настроек. Старое значение возвращается только пока сохранённое значение ещё равно новому значению этого пакета: более поздняя посторонняя правка сохраняется. Журнал и владелец проверяются на протяжении всего восстановления. Неудачный или повреждённый журнал открывает экран восстановления до запуска плеера. Частичные настройки аккаунта и устаревшие резервные значения cookies не загружаются; обычная запись настроек остаётся заблокированной. **Retry** повторяет защищённое восстановление и перезагружает только после успеха. **Clear settings** требует второго явного подтверждения; Cancel/Back оставляет данные нетронутыми. Очищаются localStorage этого origin и зарегистрированные cookies плеера по их корневому пути. Посторонние cookies не затрагиваются. Постоянный маркер сброса и пустой список разрешённых резервных значений не дают незарегистрированным старым cookies возродить настройки, в том числе когда localStorage становится недоступным; новые резервные записи добавляются в список разрешённых. Барьер журнала удаляется только после проверки правил сброса и удаления. При ошибке экран восстановления и барьер сохраняются. Tab/стрелки/Enter и кнопки пульта работают до обычной инициализации интерфейса. Ничего не сбрасывается автоматически, и экран никогда не выводит содержимое журнала. При необходимости до выбора Clear settings приватно сохраните исходное хранилище для диагностики. Ограничения журнала: 16 000 записей и 2 MiB сериализованного текста.

![Защищённое восстановление при запуске и явный сброс](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Граница гарантий:** один компонент записи и одно поддерживаемое нативное хранилище localStorage. Браузеры не предоставляют атомарную операцию compare-and-swap между вкладками. Не запускайте одновременные импорты в нескольких окнах: это не транзакция между вкладками и не база данных. Устойчивость к потере питания ограничена самим хранилищем браузера/ОС. Адаптеры cookies/сессии/специализированных устройств сохраняют защищённый откат в пределах возможного; постоянного журнала они не получают. Распределённой транзакции с удалённым контроллером или другим плеером нет.

Журнал временно содержит старые/новые значения настроек, возможно и учётные данные провайдера, в том же хранилище origin, где они уже находятся. Это не телеметрия; его нельзя копировать в публичные сообщения об ошибках. Ошибка квоты при подготовке журнала останавливает операцию до записей. Не удаляйте незавершённый журнал только ради сокрытия неудачного импорта: это уничтожит информацию для восстановления.

Выполните `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs` и `node tests/test_cloud_settings_session.cjs`. Тесты перезапускаются из снимков прерванных записей, прерывают само восстановление, сохраняют посторонние значения и проверяют ошибки квоты/повреждения/повторного входа. Тесты восстановления также охватывают изолированные чтения/записи, настоящий ранний барьер запуска, повтор после временной ошибки хранилища, явное подтверждение сброса, ввод с клавиатуры/пульта, прерванные сбросы, отклонённое удаление cookies, посторонние cookies с ограничением по пути и нативные/cookie резервные механизмы после сброса. Ранний HTML-загрузчик языка соблюдает тот же список разрешённых после сброса.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
