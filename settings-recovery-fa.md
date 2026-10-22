<a id="recoverable-multi-key-settings"></a>

# تنظیمات چندکلیدی قابل بازیابی

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="fa" dir="rtl">

[بهبودها](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa)

دسته‌های پشتیبانی‌شدهٔ localStorage از `ottplaySettingsJournalV1` استفاده می‌کنند؛ این دفتر ثبت داخلی برای واگردانی، از خروجی‌گیری، داده‌های ارسالی به ابر و فهرست‌کردن معمول تنظیمات کنار گذاشته می‌شود. پیش از تغییر تنظیمات، نویسنده رشتهٔ قدیمی/جدید هر کلید (یا null) را ثبت می‌کند، دفتر را دوباره می‌خواند، دسته را می‌نویسد و بررسی می‌کند و سپس با حذف دفتر، عملیات را نهایی می‌کند. تغییرات زمان اجرا تنها تا وقتی منتشر می‌شوند که مالکِ ثبت‌شدهٔ تنظیمات همچنان مالک فعلی باشد. واردکردن، کلیدهای نامرتبط را پاک نمی‌کند.

مهاجرت PIN والدین مقدار اصلی دقیق را برای بررسی تعارض در حافظه نگه می‌دارد، اما فقط جایگزین محافظت‌شدهٔ آن را به‌عنوان مقدار بازگردانی می‌نویسد. واردکردن ناموفق یا بازیابی قطع‌شده نباید PIN قدیمی خواندنی را برگرداند. قالب دفتر ثبت همچنان نسخهٔ 1 است. پیش از به‌روزرسانی یا بازیابی تنظیمات قدیمی، [مهاجرت PIN و محدودیت‌ها](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/parental-pin-storage.md) را بخوانید.

<div dir="ltr">

```mermaid
flowchart LR
  A[ثبت مقادیر قدیمی و جدید] --> B[نوشتن و بازخوانی دفتر واگردانی]
  B --> C[نوشتن و بررسی تنظیمات]
  C --> D[حذف دفتر: نهایی‌سازی]
  B -. قطع‌شده .-> R[راه‌اندازی بعدی: واگردانی محافظت‌شده]
  C -. قطع‌شده .-> R
  R -->|موفقیت| H[بارگیری تنظیمات]
  R -->|شکست| Q[صفحهٔ بازیابی: تنظیمات مسدود]
  Q -->|تلاش دوباره| R
  Q -->|پاک‌کردن تأیید شد| X[پاک‌کردن تنظیمات و بارگیری دوباره]
  D --> P[انتشار مقادیر فعلی زمان اجرا]
```

</div>

راه‌اندازی پیش از بارگیری تنظیمات، بازیابی را انجام می‌دهد. تنها هنگامی مقدار قدیمی را برمی‌گرداند که مقدار ذخیره‌شده هنوز برابر مقدار جدید این دسته باشد؛ به این ترتیب ویرایش بعدیِ بخش دیگری حفظ می‌شود. دفتر و مالکیت در سراسر بازیابی اعتبارسنجی می‌شوند. دفتر ناموفق یا خراب پیش از شروع پخش‌کننده صفحهٔ بازیابی را باز می‌کند. تنظیمات ناقص حساب یا مقادیر پشتیبان کهنهٔ کوکی بارگیری نمی‌شوند و نوشتن عادی تنظیمات مسدود می‌ماند. **Retry** بازیابی محافظت‌شده را تکرار می‌کند و فقط پس از موفقیت دوباره بارگیری می‌کند. **Clear settings** به تأیید صریح دوم نیاز دارد؛ Cancel/Back داده‌ها را دست‌نخورده می‌گذارد. این عملیات localStorage مبدأ و کوکی‌های ثبت‌شدهٔ پخش‌کننده را در مسیر ریشهٔ آن‌ها پاک می‌کند. کوکی‌های دیگر دست‌نخورده می‌مانند. نشانگر پایدار بازنشانی و فهرست مجاز خالیِ مقادیر پشتیبان، جلوی زنده‌شدن تنظیمات از کوکی‌های قدیمی ثبت‌نشده را می‌گیرند، حتی اگر localStorage از دسترس خارج شود؛ نوشتن‌های پشتیبان جدید وارد فهرست مجاز می‌شوند. مانع دفتر تنها پس از بررسی سیاست بازنشانی و حذف برداشته می‌شود. شکست، صفحهٔ بازیابی و مانع را نگه می‌دارد. کلیدهای Tab/جهت‌ها/Enter و کنترل از راه دور دستگاه پیش از راه‌اندازی عادی رابط کار می‌کنند. هیچ‌چیز خودکار بازنشانی نمی‌شود و صفحه هرگز محتوای دفتر را نمایش نمی‌دهد. در صورت نیاز، پیش از انتخاب Clear settings نسخهٔ اصلی فضای ذخیره‌سازی را خصوصی برای عیب‌یابی حفظ کنید. محدودیت‌های دفتر: 16 000 مدخل و 2 MiB متن سریال‌شده.

![بازیابی محافظت‌شده هنگام راه‌اندازی و روند بازنشانی صریح](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/settings-recovery.svg)

**مرز تضمین:** یک نویسنده و یک فضای ذخیره‌سازی بومیِ پشتیبانی‌شدهٔ localStorage. مرورگرها compare-and-swap اتمی میان زبانه‌ها ارائه نمی‌کنند. واردکردن هم‌زمان را در چند پنجره اجرا نکنید؛ این قابلیت تراکنش چندزبانه‌ای یا پایگاه داده نیست. دوام در قطع برق به فضای ذخیره‌سازی خود مرورگر/سیستم‌عامل محدود است. آداپتورهای کوکی/نشست/دستگاه سفارشی بازگردانی محافظت‌شده در حد توان را حفظ می‌کنند؛ دفتر پایدار به آن‌ها اضافه نمی‌شود. تراکنش توزیع‌شده‌ای با کنترل‌کنندهٔ دوردست یا پخش‌کنندهٔ دیگر وجود ندارد.

دفتر موقتاً مقادیر قدیمی/جدید تنظیمات، و احتمالاً اطلاعات ورود ارائه‌دهنده، را در همان فضای ذخیره‌سازی مبدأ که از قبل آن‌ها را دارد نگه می‌دارد. این تله‌متری نیست و نباید در گزارش عمومی خطا کپی شود. خطای سهمیه هنگام آماده‌سازی دفتر پیش از نوشتن‌ها عملیات را متوقف می‌کند. دفتر معلق را فقط برای پنهان‌کردن واردکردن ناموفق حذف نکنید؛ این کار اطلاعات بازیابی را دور می‌ریزد.

`node tests/test_settings_journal.cjs`، `node tests/test_settings_store.cjs`، `node tests/test_local_settings_backup.cjs` و `node tests/test_cloud_settings_session.cjs` را اجرا کنید. آزمون‌ها از تصویر لحظه‌ای نوشتن‌های قطع‌شده دوباره آغاز می‌شوند، خود بازیابی را قطع می‌کنند، مقادیر دیگران را حفظ می‌کنند و شکست سهمیه/خرابی/ورود مجدد را می‌آزمایند. همچنین خواندن/نوشتن قرنطینه‌شده، محافظ واقعی شروع زودهنگام، تلاش مجدد پس از خرابی موقت ذخیره‌سازی، تأیید صریح بازنشانی، ورودی صفحه‌کلید/کنترل، بازنشانی‌های قطع‌شده، رد حذف کوکی، کوکی‌های دیگران با دامنهٔ مسیر مشخص و مسیرهای جایگزین بومی/کوکی پس از بازنشانی را پوشش می‌دهند. بارگذار زودهنگام زبان HTML همان فهرست مجاز بازنشانی را دنبال می‌کند.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
