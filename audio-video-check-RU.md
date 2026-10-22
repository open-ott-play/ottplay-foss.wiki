# Ручная проверка изображения и звука

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Восстановление потока](https://github.com/open-ott-play/ottplay-foss/wiki/playback-stream-policy-RU) · [Спецификация образца](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/README.md)

Выберите **меню плеера → Информация → Звук → Воспроизвести**, чтобы проверить изображение и звук на известном восьмисекундном ролике. Это проверка A/V со звуком; демонстрация движущегося узора при первом знакомстве с приложением беззвучна.

![Проверка A/V: исходник в репозитории, размещённый ролик и явный запуск](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/av-check-flow.svg)

<a id="start-the-check"></a>

## Запуск проверки

1. Установите комфортную громкость телевизора, колонок или наушников. Проверка использует текущую громкость плеера и временно включает звук его видео; системную громкость телевизора она не повышает.
2. Откройте меню плеера, выберите **Информация**, затем **Звук**, затем **Воспроизвести**. Само открытие меню не загружает и не воспроизводит ролик.
3. Смотрите на экран и слушайте описанную ниже последовательность. Для досрочного завершения выберите **Информация → Звук → Остановить**.

Проверка использует управляемый основной путь воспроизведения HTML5, когда плеер простаивает либо прямой эфир воспроизводится или приостановлен. Она отказывает при активном запросе VOD/архива, ещё загружающемся запросе прямого эфира и режиме ожидания. Она также недоступна, если адаптер устройства заменяет основной движок, включая **PC2/Video.js** и нативные подмены движка; само использование HTML5-элемента video не делает адаптер совместимым. Отказ не заменяет текущего воспроизведения. Чтобы проверить из состояния простоя, сначала остановите текущий запрос; на перечисленных адаптерах это не включает проверку. Названия меню следуют выбранному языку интерфейса.

<a id="what-you-should-see-and-hear"></a>

## Что должно быть видно и слышно

На фоне движется тестовый узор. Короткие белые метки вспыхивают в верхней левой или правой половине синхронно с тихими звуковыми импульсами примерно по 150 ms:

- **0–2 секунды:** каждую секунду в левом канале звучит импульс 440 Hz, вспыхивает левая метка.
- **2–4 секунды:** импульс 880 Hz в правом канале, с правой меткой.
- **4–6 секунд:** звучат оба канала, вспыхивают обе метки.
- **6–8 секунд:** узор продолжает двигаться без звука. Эта тишина намеренная.

Монофонический телевизор или сведение каналов может воспроизводить оба канала через один динамик. Проверьте физический экран и звуковой выход самостоятельно. Плеер не измеряет звук динамиков и не выдаёт автоматический вердикт успешности A/V-проверки.

<a id="where-the-clip-comes-from"></a>

## Откуда берётся ролик

Плеер использует этот абсолютный HTTPS-адрес:

[`https://mantra-basin-76mq.here.now/diagnostics/av-v1.mp4`](https://mantra-basin-76mq.here.now/diagnostics/av-v1.mp4)

Он запрашивает ролик только после выбора **Воспроизвести**, никогда не предзагружая его при старте. Размер файла — **464 652 байта**; видео H.264 baseline 640×360 / 25 fps и стереозвук AAC. Файл исключён из пакетов Web, OTTPlay Server, Tauri, Capacitor и контейнеров. [Исходный файл](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/diagnostics/av-v1.mp4), генератор и верификатор остаются в репозитории; они не являются автономным резервом установленного плеера.

Нужны доступ в интернет и рабочее HTTPS-соединение с этим хостом. Встроенного резерва или альтернативного диагностического URL нет. Открытие ссылки выше в браузере помогает проверить доступность файла, но не проверяет владение декодером плеера или возврат к каналу. Хостинг получает обычные сведения о соединении; см. [сведения о конфиденциальности](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/privacy-policy.md#optional-hosted-audio-video-check).

<a id="how-playback-returns"></a>

## Как возвращается воспроизведение

Проверка использует основной декодер, временно заменяя изображение прямого эфира. Она завершается в конце ролика, после **Звук → Остановить** или при ошибке медиа. **Защитный срок 15 секунд начинается при принятии проверки** и включает загрузку; поэтому медленное скачивание может прервать её до воспроизведения всех восьми секунд.

На этих путях плеер пытается восстановить сохранённый запрос прямого эфира на текущей точке трансляции, включая состояние паузы, только если запрос ещё принадлежит текущему источнику и его не заменило другое воспроизведение. URL прямого эфира разрешается заново; восстановление по-прежнему зависит от провайдера и сети. Проверка из простоя возвращается в простой.

Обычная команда воспроизведения **Stop**, режим ожидания или выбор другого канала отменяют проверку без перезапуска сохранённого канала. Изменение источника или его сессии также предотвращает устаревшее восстановление. При выходе проверка отменяет своё временное включение звука; если вы выключили звук во время проверки, он остаётся выключенным. Она не меняет сохранённый выбор движка, не записывает тестовые секунды в историю канала и не отправляет ОС ложное завершение канала или тестовые метаданные.

<a id="if-the-result-is-unexpected"></a>

## Если результат неожиданный

- **Проверка не запускается:** убедитесь, что плеер простаивает или находится на уже воспроизводимом/приостановленном живом канале с управляемым основным HTML5-путём (без подмены движка устройством). При неподдерживаемом состоянии или ошибке медиа может появиться **“Stream could not be played”**.
- **Ничего не загружается или проверка закрывается раньше:** проверьте интернет и прямую HTTPS-ссылку. Сетевая ошибка или истечение срока не доказывают поломку декодера либо динамиков. Восстановите соединение перед повторным выбором воспроизведения.
- **Есть изображение, но нет звука:** последние две секунды намеренно беззвучны. В первые шесть секунд проверьте отключение звука/громкость плеера, громкость телевизора и выбранный звуковой выход, подключение колонок/наушников.
- **Звучит только один физический динамик:** сначала проверьте монофонический выход или сведение каналов телевизора, прежде чем считать это ошибкой маршрутизации каналов.

Это короткая проверка известного MP4 через управляемый основной HTML5-путь изображения/звука. Она не доказывает, что будут работать поток провайдера, HLS/DASH, DRM, многоканальный звук или более высокое разрешение, и не измеряет пропускную способность сети либо задержку синхронизации. Ограничения качества и настройки резервов прямого эфира не меняют этот диагностический ролик.

Владение декодером и очистка проверяются в [`tests/test_media_backend.cjs`](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/tests/test_media_backend.cjs) и [`tests/test_port_engine_lifecycle.cjs`](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/tests/test_port_engine_lifecycle.cjs). Автоматические проверки декодирования и жизненного цикла не заменяют просмотр и прослушивание на реальном устройстве; эта инструкция не заявляет новых результатов физических испытаний.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
