<a id="recoverable-multi-key-settings"></a>

# Відновлювані налаштування з кількома ключами

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Поліпшення](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-uk)

Підтримувані пакети запису localStorage використовують `ottplaySettingsJournalV1` — внутрішній журнал скасування, який не входить до експорту, хмарних даних і звичайного переліку налаштувань. Перед зміною компонент запису зберігає старий/новий рядок кожного ключа (або null), перечитує журнал, записує й перевіряє пакет, а потім видаляє журнал як точку фіксації. Зміни під час виконання публікуються лише доки зафіксований власник налаштувань залишається поточним. Імпорт не очищає сторонні ключі.

Міграція батьківського PIN зберігає точне початкове значення в пам'яті для перевірки конфліктів, але як значення відкату записує лише його захищену заміну. Невдалий імпорт або перерване відновлення не повинні повертати читабельний старий PIN. Формат журналу залишається версії 1. Перед оновленням або відновленням старіших налаштувань прочитайте [про міграцію PIN і обмеження](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md).

```mermaid
flowchart LR
  A[Зберегти старі й нові значення] --> B[Записати й перечитати журнал скасування]
  B --> C[Записати й перевірити налаштування]
  C --> D[Видалити журнал: фіксація]
  B -. перервано .-> R[Наступний запуск: захищений відкат]
  C -. перервано .-> R
  R -->|успіх| H[Завантажити налаштування]
  R -->|помилка| Q[Відновлення: налаштування заблоковано]
  Q -->|Повторити| R
  Q -->|Очищення підтверджено| X[Очистити налаштування й перезавантажити]
  D --> P[Опублікувати поточні значення виконання]
```

Запуск виконує відновлення перед завантаженням налаштувань. Старе значення повертається лише доки збережене значення ще дорівнює новому значенню цього пакета: пізніша стороння зміна зберігається. Журнал і власник перевіряються протягом усього відновлення. Невдалий або пошкоджений журнал відкриває екран відновлення ще до запуску плеєра. Часткові налаштування облікового запису та застарілі резервні значення cookies не завантажуються; звичайний запис налаштувань залишається заблокованим. **Retry** повторює захищене відновлення й перезавантажує лише після успіху. **Clear settings** потребує другого явного підтвердження; Cancel/Back залишає дані недоторканими. Очищаються localStorage цього origin і зареєстровані cookies плеєра за їхнім кореневим шляхом. Сторонні cookies не змінюються. Постійний маркер скидання й порожній список дозволених резервних значень не дають незареєстрованим старим cookies відродити налаштування, зокрема коли localStorage стає недоступним; нові резервні записи потрапляють до списку дозволених. Бар'єр журналу видаляється лише після перевірки правил скидання та видалення. Помилка зберігає екран відновлення й бар'єр. Tab/стрілки/Enter і кнопки пульта працюють до звичайної ініціалізації інтерфейсу. Нічого не скидається автоматично, і екран ніколи не показує вміст журналу. За потреби до вибору Clear settings приватно збережіть початкове сховище для діагностики. Обмеження журналу: 16 000 записів і 2 MiB серіалізованого тексту.

![Захищене відновлення під час запуску та явне скидання](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**Межа гарантій:** один компонент запису й одне підтримуване нативне сховище localStorage. Браузери не забезпечують атомарної операції compare-and-swap між вкладками. Не запускайте одночасні імпорти в кількох вікнах: це не транзакція між вкладками й не база даних. Стійкість до втрати живлення обмежена самим сховищем браузера/ОС. Адаптери cookies/сесії/спеціалізованих пристроїв зберігають захищений відкат у межах можливого; постійного журналу вони не отримують. Розподіленої транзакції з віддаленим контролером або іншим плеєром немає.

Журнал тимчасово містить старі/нові значення налаштувань, можливо й облікові дані провайдера, у тому самому сховищі origin, де вони вже є. Це не телеметрія; його не можна копіювати до публічних повідомлень про помилки. Помилка квоти під час підготовки журналу зупиняє операцію до записів. Не видаляйте незавершений журнал лише для приховування невдалого імпорту: це знищить інформацію для відновлення.

Виконайте `node tests/test_settings_journal.cjs`, `node tests/test_settings_store.cjs`, `node tests/test_local_settings_backup.cjs` і `node tests/test_cloud_settings_session.cjs`. Тести перезапускаються зі знімків перерваних записів, переривають саме відновлення, зберігають сторонні значення та перевіряють помилки квоти/пошкодження/повторного входу. Тести відновлення також охоплюють ізольоване читання/запис, справжній ранній захист запуску, повтор після тимчасової помилки сховища, явне підтвердження скидання, ввід клавіатури/пульта, перервані скидання, відхилене видалення cookies, сторонні cookies з обмеженням за шляхом і нативні/cookie резервні механізми після скидання. Ранній HTML-завантажувач мови дотримується того самого списку дозволених після скидання.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
