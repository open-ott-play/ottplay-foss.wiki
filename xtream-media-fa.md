<a id="xtream-movies-and-series"></a>

# فیلم‌ها و سریال‌های Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="fa" dir="rtl">

[بهبودها](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa)

ارائه‌دهندهٔ Xtream را پیکربندی و فهرست پخش زندهٔ آن را بارگیری کنید، سپس کتابخانهٔ رسانه را باز کنید. **Movies** و **Series** ریشه‌های جداگانه‌اند که هنگام نیاز بارگیری می‌شوند: بازکردن کتابخانه هر دو فهرست را دانلود نمی‌کند. بازکردن یک سریال جزئیات قسمت‌هایش را بارگیری می‌کند. تجزیه‌گر فعلی Xtream در هستهٔ مشترک، هویت‌ها و URLهای جریان را می‌سازد؛ آداپتور کلاسیک فقط نمایش و طول عمر درخواست را مدیریت می‌کند.

هر انتخاب، درخواست پایدارش را دوباره بر پایهٔ حساب فعلی حل می‌کند. آیتم‌های ذخیره‌شده URL احراز هویت‌شدهٔ جریان را ندارند. آیتم حذف‌شده را نمی‌توان از ردیفی که آداپتور قبلاً حل کرده احیا کرد. جایگزینی اطلاعات ورود/ارائه‌دهنده یا بستن زمینهٔ مالک، کارهای در انتظار را لغو می‌کند؛ پاسخ‌های قدیمی نمی‌توانند صفحهٔ حساب بعدی را پر کنند. نام‌ها و تصاویر ارائه‌شده همچنان دادهٔ ارائه‌دهنده هستند.

<div dir="ltr">

```mermaid
sequenceDiagram
  actor Viewer as بیننده
  participant Library as کتابخانه
  participant Adapter as آداپتور
  participant API as API Xtream
  Viewer->>Library: فیلم‌ها / سریال‌ها
  Library->>Adapter: بارگیری ریشهٔ انتخاب‌شده
  Adapter->>API: احراز هویت + فهرست انتخاب‌شده
  API-->>Library: فرادادهٔ پایدار آیتم
  Viewer->>Library: پخش آیتم / قسمت
  Library->>Adapter: حل ارجاع فعلی آیتم
  Adapter->>API: فهرست فعلی / جزئیات سریال
  API-->>Adapter: آیتم قابل پخش در حال حاضر
  Adapter-->>Library: URL در حافظه، متعلق به حساب فعلی
```

</div>

ارائه‌دهنده باید درخواست‌های کلاینت را مجاز کند (CORS یا انتقال بومی پیکربندی‌شده) و دستگاه باید از رسانهٔ برگشتی پشتیبانی کند. این قابلیت فهرست آفلاین، مهاجرت میان حساب‌ها، دورزدن DRM یا مبدل کدک تازه نیست. به‌روز نگه‌داشتن فهرست به یک درخواست هنگام انتخاب نیاز دارد. خطاها با پیام خطای بومی‌سازی‌شدهٔ فعلی کتابخانه گزارش می‌شوند؛ نتیجهٔ ناموجود پخش را آغاز نمی‌کند.

برای ریشه‌های بارگیری‌شونده هنگام نیاز، اطلاعات ورود کدگذاری‌شده، درخواست‌های ذخیره‌شدهٔ بدون راز، آیتم‌های حذف‌شده و لغو منبع، `node tests/test_xtream_media.cjs` را اجرا کنید؛ برای چرخهٔ عمر واقعی ارائه‌دهنده نیز `node tests/test_provider_drivers.cjs` را اجرا کنید.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
