# Вики документации OTT-play

[English](https://github.com/open-ott-play/ottplay-foss/wiki/Home) · [Русское руководство](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/README.ru.md) · [Все языки интерфейса](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/readme/README.md)

Это версионируемый индекс документации в репозитории исходного кода. GitHub
показывает эти Markdown-файлы напрямую; инструкции, схемы и код проходят один
review. Отдельная [GitHub Wiki](https://github.com/open-ott-play/ottplay-foss/wiki)
публикуется из этих исходников; внизу каждой страницы указана ревизия.
[Как обновить публикацию](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/wiki-publishing.md).

## Начало работы и установка

- [Полное практическое руководство RU](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/README.ru.md) и [EN](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/README.md).
- [Краткие инструкции для всех 88 языков](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/readme/README.md): переведённые
  подписи интерфейса и шаги навигации. Это не 88 переводов инженерных руководств;
  подробные инструкции поддерживаются на английском и русском.
- [Android Full/API 22 и обновления](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/android-distributions.md),
  [сборка Android](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/android/README.md), [Capacitor iOS/Android](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/capacitor-mobile.md).
- [Локальная доставка macOS](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/macos-local-delivery.md),
  [подпись и обновление Tauri](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/tauri-updater-notarize.md),
  [локальные HTTP-инстансы](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/local-http-deployment.md).

## Процесс и результат

- [Браузерная приёмка и проверка кандидата](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility)): цели проверок, цветные схемы,
  проверка точного пакета и отдельные локальные результаты.

- [Отчёт с цветными диаграммами](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report)): ход работы, исправленные ошибки,
  измерения и оставшиеся условия выпуска.

## Новые возможности

- [Реализованные функции и границы платформ](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery)).
- [Пределы качества, резервные потоки и восстановление эфира](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy)).
- [Ручная XMLTV-привязка и доступность классического интерфейса](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/guide-binding-accessibility)).
- [Встроенная проверка изображения и звука](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-RU)
  ([English](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check)). Онлайн-демо с движущейся таблицей беззвучно.
- [Каталог фильмов и сериалов Xtream](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU) ([English](https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media)).
- [Handoff между плеерами одного источника](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU) ([English](https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff)).
- [Журнал настроек и восстановление](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU) ([English](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery)).
- [Надёжное управление, возобновление профилей и handoff](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.ru.md)
  ([English](https://github.com/open-ott-play/ottplay-control-server/blob/9b28c08eefca3948c78336e7e16a45e6fc492e31/docs/reliable-control.md)).
  Нужны согласованная версия контроллера/CLI и настроенные разрешения.
- [Сохранение языка и роли аудио/субтитров в нативном Android](https://github.com/open-ott-play/ottplay-android/blob/be0d8008c75b0badede7022dbb9096e11914227f/docs/TRACK-PREFERENCES.ru.md)
  ([English](https://github.com/open-ott-play/ottplay-android/blob/be0d8008c75b0badede7022dbb9096e11914227f/docs/TRACK-PREFERENCES.md)).
  Kotlin-приложение устанавливается отдельно от Capacitor APK этого репозитория.

## Источники, настройка и диагностика

- [Plex](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/plex-provider.md), [серверная медиатека](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/synology-library.md),
  [архитектура программы передач](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/guide-architecture.md),
  [диагностика hosted EPG](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/hosted-epg-diagnostics.md).
- [Оформление интерфейса](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/interface-settings.md),
  [история и авторы тем](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/interface-history.md), [локализация и клавиатуры](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/localization.md).
- [Удалённая рабочая панель](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/remote-workbench.md),
  [диагностика исполнения](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/runtime-debug.md), [разрешения и очистка логов](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/diagnostic-security.md).
- [Проверки нативных устройств](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/mode-b-device-smoke.md),
  [Tauri](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/mode-b-tauri-smoke.md), [оконные кнопки браузера](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/browser-window-controls.md).

- [Измеренный объём новых функций](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-RU), исходные данные и SVG-график.

## Разработка и выпуски

- [Архитектура и владение ресурсами](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/architecture.md),
  [сеансы воспроизведения](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/playback-session-architecture.md),
  [сборка ES5](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/build-pipeline.md), [имена ресурсов](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/asset-layout.md).
- [Политика релизов](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/RELEASING.md), [инструкция оператора](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/release-workflow.md),
  [фаззинг RC](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/FUZZING.md), [приватность](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/privacy-policy.md), [лицензия MIT](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/LICENSE).

Если поменялись подписи интерфейса или общий шаблон краткого запуска, выполните
`npm run docs:generate`, затем `npm run check:docs`. Обновляйте EN/RU-руководства
парой. Ограничения платформ должны стоять рядом с описанием функции; локальные
тесты не заменяют проверки реального устройства. Схемы хранятся в репозитории:
[пример SVG привязки XMLTV](https://github.com/open-ott-play/ottplay-foss/blob/eeb41ffd817d3c842df3460feb0e57cb92cde9bc/docs/images/guide-binding.svg). Проверка ссылок
подтверждает наличие локальных файлов, но не доступность внешних сайтов и не
все якоря заголовков Markdown.

---

Source revision: [eeb41ffd](https://github.com/open-ott-play/ottplay-foss/tree/eeb41ffd817d3c842df3460feb0e57cb92cde9bc). This documentation may describe changes awaiting release; use the matching build.
