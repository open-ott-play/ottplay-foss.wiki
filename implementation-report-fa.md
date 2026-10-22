<div lang="fa" dir="rtl">

# از فهرست قابلیت‌ها تا رفتار راستی‌آزمایی‌شده

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[قراردادهای قابلیت‌ها](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa) · [شواهد اندازه](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fa)

این گزارش روند پیاده‌سازی و مقاوم‌سازی را ثبت می‌کند، نه اعلام انتشار را. نسخهٔ لحظه‌ای اندازه‌گیری‌شدهٔ پخش‌کننده `652726f8` و نسخهٔ بومی Android که جداگانه ساخته شده `be0d800` است. CI، ادغام و ارتقای انتشار همچنان دروازه‌های جداگانه‌اند. کامیت‌های بعدی که فقط مستندات یا آزمون‌ها را تغییر می‌دهند، بررسی محلی را به اثبات به‌روزرسانی دستگاه نصب‌شده تبدیل نمی‌کنند. وضعیت‌های زیر به همین نسخه‌های تاریخی مربوط‌اند، نه پیگیری زندهٔ انتشار. برای ساخت‌های منتشرشده [GitHub Releases](https://github.com/open-ott-play/ottplay-foss/releases) را ببینید.

![روند پیاده‌سازی و دروازه‌های پذیرش آن](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-process.svg)

<a id="how-the-work-was-checked"></a>

## کار چگونه بررسی شد

درخواست اولیه به 13 بخش قابل‌استفاده میان پخش‌کنندهٔ کلاسیک، سرویس کنترل/CLI و برنامهٔ مستقل بومی Android تقسیم شد. مسئولیت بر پایهٔ مؤلفه تعیین شد تا تغییرات هم‌زمان بدون جایگزین‌کردن کار مؤلفه‌ای دیگر بازبینی و یکپارچه شوند. رابط جدید برچسب‌های ترجمه‌شدهٔ موجود را به کار گرفت یا به کاتالوگ هر 88 زبان مدخل افزود؛ راهنماهای کامل مهندسی ابتدا به انگلیسی و روسی نوشته شدند. اکنون راهنمای اصلی و راهنماهای جفت‌شدهٔ قابلیت‌ها نسخه‌های کامل به [24 زبان مستندات](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md) دارند.

پس از پیاده‌سازی، بازبینی متقاطع مستقل و آزمون‌های اجرایی پس‌رفت انجام شد. پیش از تغییر کد، مسئلهٔ گزارش‌شده با مسیر واقعی فراخوانی بازگشتی، رمزگشا، ذخیره‌سازی یا تمرکز تطبیق داده شد. شکست آزمون‌ها به پس‌رفت رفتاری و انتخابگرهای قدیمی تقسیم شد. برای مثال، تغییر ردیف‌های کلاسیک از `button` به `option` به‌روزرسانی انتخابگرها را لازم داشت، نه تضعیف رفتار موردانتظار کلیک را.

سپس ساخت‌های تولیدی پاک، خروجی‌های ES5 و کل هزینهٔ JavaScript شامل ماژول‌های اختیاری ارائه‌دهندگان را بررسی کردند. آزمون‌های هدفمند مرورگر از بارگذار، بسته و سازگارکننده‌های دستگاهِ توزیع‌شده استفاده کردند. Android بومی اجرای جداگانهٔ آزمون Gradle، lint و بسته‌سازی داشت. بررسی‌های PR و رشته‌های بازبینی پس از ارسال دوباره کنترل می‌شوند؛ موفقیت ساخت محلی جایگزین آن‌ها نیست.

<a id="what-changed-during-review"></a>

## چه چیزهایی هنگام بازبینی تغییر کرد

![پنج رفتار اصلاح‌شده و هزینهٔ اندازه‌گیری‌شدهٔ JavaScript](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-results.svg)

- **تجزیهٔ HLS و تلاش مجدد:** شکست‌های تجزیه ابتدا دسته‌بندی عمومی شبکه را داشتند. اکنون حداکثر یک اتصال مجدد به همان URL در سهمیهٔ دو تلاش برای خطاهای گذرا دارند؛ رمزگشاهای جدید و URLهای پشتیبان آن را بازنشانی نمی‌کنند. خطای نهایی احراز هویت/DRM تلاش گذرایی را که قبلاً در صف قرار گرفته نیز لغو می‌کند.
- **جایگزین بومی Auto:** رسیدگی به خطای بومی می‌توانست درخواست را بازنشسته کند، درحالی‌که Auto از قبل مالک مسیر جایگزین بود. اکنون مالک موجود آن گذار را نگه می‌دارد؛ لغو همچنان فراخوانی‌های تأخیردار آن را بی‌اعتبار می‌کند.
- **Enter در پنجرهٔ مودال:** تمرکز خودکار بر نخستین دکمهٔ لغو، Enter در پنجرهٔ انتظار Plex را به لغو تبدیل می‌کرد. اکنون پنجره‌ها با تمرکز روی خود پنجره شروع می‌شوند. Tab صریحاً به دکمه‌ها می‌رسد؛ پنجره‌های معمول اطلاعات و تأیید رفتار Enter و Escape/بازگشت را نگه می‌دارند.
- **انتخاب با اشاره‌گر در PC:** تمرکز ماوس پیش از رسیدگی به کلیک انتخاب را تغییر می‌داد و نخستین کلیک را به فعال‌سازی تبدیل می‌کرد. تمرکز ناشی از اشاره‌گر دیگر ردیف را پیشاپیش انتخاب نمی‌کند. PC همچنان ابتدا انتخاب و سپس فعال می‌کند؛ LG رفتار تک‌کلیکی را حفظ می‌کند. تمرکز صفحه‌کلید همچنان دنبال انتخاب می‌رود.
- **ترک‌های Android:** انتخاب بی‌برچسب مورد جاری ممکن بود با تأیید Auto خودش یا تغییر ترجیح زیرنویس پاک شود، یا به مورد دیگری با `TrackGroup` برابر نشت کند. اکنون فقط برای مورد جاری از نوشتن‌های تأخیردار جان سالم به در می‌برد. ترجیحات معنایی از زبان/نقش/برچسب استفاده می‌کنند؛ ViewModel مالک ذخیرهٔ پایدار است، پس بستن پنل نوشتن را لغو نمی‌کند.

13 بخش تحویل‌شده عبارت‌اند از: نمونهٔ A/V؛ راه‌اندازی ادامه‌پذیر Local/Home؛ بازیابی محدود؛ سقف کیفیت؛ ترجیحات ترک Android؛ کلیدهای کنترل محدوده‌دار؛ اتصال‌های XMLTV؛ فیلم/سریال Xtream؛ دسترس‌پذیری کلاسیک؛ نتایج پایدار فرمان؛ واگذاری صریح؛ جریان‌های پشتیبان؛ دسته‌های بازیابی‌پذیر تنظیمات. [راهنمای قابلیت‌ها](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa) دامنه و محدودیت هر یک را تعریف می‌کند.

<a id="evidence-and-remaining-gates"></a>

## شواهد و دروازه‌های باقی‌مانده

برای `652726f8` پنج سناریوی هدفمند مرورگر موفق بودند: ناوبری اشاره‌گر LG webOS، ناوبری LG NetCast، رفتار دوکلیکی PC، معنای صفحه‌کلید پنجره‌ها، و مجموعه/حل‌کردن/لغو/تلاش مجدد Plex. TypeScript، فیکسچر واحد دسترس‌پذیری، lint محدوده‌دار، ES5 و بررسی بودجهٔ بسته موفق شدند. اجرای کامل مرورگر برای این ساخت با **194 موفق و یک مورد ردشده از اجرا** پایان یافت: HLS بومی به WebKit نیاز دارد، ولی این اجرا از Chromium استفاده می‌کرد. CI میزبانی‌شده و ترتیب ادغام توافق‌شده دروازه‌های جداگانه‌اند.

زنجیرهٔ باقی‌ماندهٔ `test:port` و `test:unified` پس از اصلاح فیکسچرهای منفرد در بخش‌های ازسرگرفته‌شده کامل شد. هر هدف ناموفق دوباره با موفقیت اجرا شد و فرمان‌های باقی‌مانده نیز موفق شدند؛ این ادعای یک اجرای پیوستهٔ `npm test` نیست. مرحلهٔ دقیق نه‌فرمانی CI پل Android نیز محلی موفق شد.

برای Android `be0d800`، **101 آزمون برنامه و 62 آزمون هستهٔ مشترک** محلی موفق شدند؛ lint حالت debug/release، ساخت APKهای Debug/Release/Full، بستهٔ انتشار و کامپایل APK androidTest نیز موفق بود. کامپایل APK آزمون‌های ابزارگذاری‌شده به معنی اجرای آن روی دستگاه نیست. سه یافتهٔ تأییدشدهٔ بازبینی در [Android PR 68](https://github.com/open-ott-play/ottplay-android/pull/68) پاسخ گرفتند و حل شدند. آن PR بررسی‌ها را گذراند و با `5b644b94` ادغام شد؛ CI پس از ادغام جداگانه پیگیری می‌شود. نمودار دروازهٔ کلی CI/انتشار پخش‌کننده را معلق نگه می‌دارد.

کل JavaScript وب از **964,459 / 305,344** بایت خام/gzip به **995,858 / 315,207** تغییر کرد: **+31,399 / +9,863 بایت** (حدود 3.26% / 3.23%). نامزد قابلیت‌ها 995,587 / 315,103 بود؛ مقاوم‌سازی بعدی 271 / 104 افزود. ورودی اصلی نهایی آن نسخه 875,197 / 270,425 است. [اندازه‌گیری مبنا](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json)، [اندازه‌گیری خروجی نهایی](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json) و [روش اندازه‌گیری](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fa) را ببینید.

این‌ها هزینه‌های تاریخی JavaScript بر حسب بایت‌اند، **نه افزایش سرعت اندازه‌گیری‌شده**. مجموع‌ها موتورهای رسانه، واژه‌نامه‌ها، CSS، تصاویر و ویدیو را شامل نمی‌شوند. بسته‌های آن نسخه جداگانه کلیپ A/V با 464,652 بایت را حمل می‌کردند. پس از [تغییر میزبانی](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-fa)، فایل `diagnostics/av-v1.mp4` با تولیدکننده و اعتبارسنج خود برای بازتولیدپذیری در مخزن می‌ماند، اما از بسته‌های Web/OTTPlay Server، Tauri، Capacitor و Docker حذف می‌شود. پخش‌کننده فقط برای بررسی صریح A/V که اینترنت می‌خواهد آن را از here.now می‌گیرد؛ پخش هنگام شروع آن را دریافت نمی‌کند. حذف 464,652 بایت خام رسانه میزان صرفه‌جویی در نصب‌کننده‌های فشرده را اثبات نمی‌کند و اندازه‌گیری تاریخی JavaScript را تغییر نمی‌دهد. زمان شروع، نظم فریم‌ها، حافظه، تجربهٔ صفحه‌خوان، صدای واقعی HDMI و رفتار ارائه‌دهنده اندازه‌گیری جداگانه روی دستگاه هدف می‌خواهند. گزارش نتیجهٔ تازهٔ دستگاه واقعی یا انتشار بتا را ادعا نمی‌کند. [فهرست پذیرش فیزیکی](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa#physical-acceptance-before-promotion) و [راهبرد انتشار](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md) همچنان معیار ارتقا هستند.

<a id="post-beta-integration-and-review"></a>

## یکپارچه‌سازی و بازبینی پس از بتا

پس از انتشار beta.4، منبع `39287792` در این شاخه یکپارچه شد. بازبینی اجرایی `9663b681` همچنین بازگشت به لبهٔ زنده زیر محدودیت کیفیت HLS را اصلاح می‌کند و ژورنال تنظیمات آسیب‌دیده را پیش از شروع معمول بازیابی‌پذیر می‌سازد. صفحهٔ بازیابی بارگذاری جزئی وضعیت حساب را مسدود می‌کند، تلاش مجدد و بازنشانی تأییدشده دارد، کوکی‌های نامرتبط را حفظ می‌کند و مانع بازگشت تنظیمات قدیمی کوکی پس از بازنشانی می‌شود. [فرآیند بازیابی](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-fa) و نمودار SVG آن را ببینید.

![مقایسهٔ کامل JavaScript پس از بتا](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

بازتولید هر دو منبع با Node 26.8.2، Rollup 4.64.5 و Terser 5.51.2 برای منبع beta.4 **964,876 / 305,452** بایت خام/gzip و برای یکپارچه‌سازی **1,000,388 / 316,600** می‌دهد: **+35,512 / +11,148 بایت** (3.68% / 3.65%). این مجموع‌ها همهٔ ارائه‌دهندگان اختیاری را شامل می‌شوند: هفت در مبنا و هشت در نسخهٔ یکپارچه. ورودی جدید 879,533 / 271,761 است. این مقایسه از نمودارهای قبلیِ ثابت‌شدهٔ بالا جداست.

هر دو ساخت تولیدی محلی پنج فایل اجرایی ردیابی‌شده را بازتولید می‌کنند و ادعای بازبینی منبع پاک را حذف می‌کنند. گزارش‌ها این محدودیت را ثبت می‌کنند، نه اینکه فایل‌های محلی را خروجی انتشارشده معرفی کنند: [مبنا](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) و [یکپارچه‌سازی](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json). ساخت یکپارچه و بررسی‌های ES5/بومی موفق‌اند. شش بررسی هدفمند مرورگر نیز موفق‌اند: بازیابی/بازنشانی ژورنال، صفحه‌کلید پنجره‌ها، اشاره‌گر LG webOS و NetCast، انتخاب دوکلیکی PC و انتظار مالک‌دار Plex.

<a id="browser-gate-integration"></a>

## یکپارچه‌سازی دروازهٔ مرورگرها

![نتایج تأییدشدهٔ اعتبارسنجی محلی مرورگر](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/browser-verification-results.svg)

منبع `c52f4d07`، PR 779 از main `1ecbc0e7` را در بر دارد. فرمان‌های آزمون، بررسی‌های بازیابی و گزاره‌های پنجرهٔ Plex در هر دو شاخه حفظ شده‌اند. TypeScript، lint، مستندات، قراردادهای بسته‌بندی/پیونددهنده، ساخت تولیدی و بررسی کامل بستهٔ کامپایل‌شده موفق‌اند. هر 27 فایل JavaScript خروجی پخش‌کننده/ارائه‌دهنده با خروجی‌های اندازه‌گیری‌شدهٔ بالا بایت‌به‌بایت یکسان می‌مانند. مجموعهٔ کامل مرورگر-دستگاه این ساخت با **196 موفق و یک مورد عمداً اجرا‌نشده در Chromium** برای HLS بومیِ نیازمند WebKit پایان می‌یابد.

آرشیو دقیق بسته‌بندی‌شدهٔ Mode A تنها پس از بررسی منبع، checksum و فهرست بسته‌ها/ارائه‌دهندگان استخراج شد. Chromium 156.0.8078.4، Firefox 157.0 و WebKit 27.2 هر یک هر پنج سناریوی نمایه را بدون ردکردن یا تلاش مجدد گذراندند: **15 موفقیت محلی** با Playwright 1.64.0. میزبان واقعی macOS 26.7.1 بود، نه اجراگر `macos-15` نام‌برده در نمایه‌ها. رسیدها این تفاوت را صریح ثبت می‌کنند و **تأیید صلاحیت ماتریس میزبانی‌شده یا انتشار نیستند**. [خلاصهٔ محلی](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/summary.json) و [دستور بازتولید](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/reproduce.sh) را ببینید؛ دستور، ساخت تولیدی موجود می‌خواهد و جایگزینی پوشهٔ نامزد استخراج‌شده را نمی‌پذیرد.

[سیاست مرورگر](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-fa) برای بررسی PR/بتا پنج هدف میزبانی‌شده و 25 اجرای سناریو می‌خواهد؛ RC کامل 35 هدف و 166 اجرا دارد. این‌ها الزامات پیکربندی‌شده‌اند، نه پوشش اندازه‌گیری‌شده.

![چگونگی تولید شواهد با اعتبارسنجی نامزد](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/candidate-verification-flow.svg)

[خط لولهٔ بتا](https://github.com/open-ott-play/ottplay-foss/actions/runs/38856793467)ی جداگانه برای main `1ecbc0e7` موفق شد. این PR را شامل نمی‌شود. یکپارچه‌سازی همچنان CI میزبانی‌شده و بازبینی موفق خود، سپس هماهنگی انتشار را لازم دارد؛ نتایج محلی بالا مدعی گذراندن این دروازه‌های تحویل نیستند.

<a id="delivery"></a>

## تحویل

- [پخش‌کننده، مستندات و i18n — PR 781](https://github.com/open-ott-play/ottplay-foss/pull/781).
- [سرور کنترل و CLI — PR 106](https://github.com/open-ott-play/ottplay-control-server/pull/106).
- [ترجیحات ترک Android — PR 68](https://github.com/open-ott-play/ottplay-android/pull/68).

این PRها وضعیت کنونی CI و ادغام را دارند. تغییر پخش‌کننده پس از اصلاحات کنونی توافق‌شدهٔ Plex و انتشار بتای آن‌ها، موج تحویل جداگانه‌ای است.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
