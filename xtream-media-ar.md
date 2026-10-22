<a id="xtream-movies-and-series"></a>

# أفلام ومسلسلات Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="ar" dir="rtl">

[التحسينات](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar)

اضبط مزوّد Xtream وحمّل فهرس البث المباشر، ثم افتح مكتبة الوسائط. يمثل **Movies** و**Series** جذرين منفصلين يُحمَّلان عند الحاجة: فتح المكتبة لا ينزّل الفهرسين معًا. يؤدي فتح مسلسل إلى تحميل تفاصيل حلقاته. ينشئ محلّل Xtream الموجود في النواة المشتركة الهويات وعناوين URL للبث؛ أما المهايئ التقليدي فيدير العرض وعمر الطلب فقط.

يعيد كل اختيار حل طلبه الثابت بالنسبة إلى الحساب الحالي. لا تتضمن العناصر المحفوظة عنوان URL للبث الموثّق. لا يمكن إحياء عنصر محذوف من صف سبق أن حلّه المهايئ. يؤدي تغيير بيانات الاعتماد/المزوّد أو إغلاق السياق المالك إلى إلغاء العمل المعلّق؛ ولا يمكن للردود القديمة ملء شاشة الحساب التالي. تظل الأسماء والصور المقدّمة من المزوّد بيانات خاصة بالمزوّد.

<div dir="ltr">

```mermaid
sequenceDiagram
  actor Viewer as المشاهد
  participant Library as المكتبة
  participant Adapter as المهايئ
  participant API as واجهة Xtream API
  Viewer->>Library: أفلام / مسلسلات
  Library->>Adapter: تحميل الجذر المحدد
  Adapter->>API: مصادقة + الفهرس المحدد
  API-->>Library: بيانات وصفية ثابتة للعنصر
  Viewer->>Library: تشغيل العنصر / الحلقة
  Library->>Adapter: حل مرجع العنصر الحالي
  Adapter->>API: الفهرس الحالي / تفاصيل المسلسل
  API-->>Adapter: عنصر قابل للتشغيل حاليًا
  Adapter-->>Library: URL في الذاكرة، يملكه الحساب الحالي
```

</div>

يجب أن يسمح المزوّد بطلبات العميل (CORS أو النقل الأصلي المضبوط)، وأن يدعم الجهاز الوسائط المعادة. هذه ليست آلية فهرس دون اتصال أو ترحيل بين الحسابات أو تجاوز DRM أو محوّل ترميز جديد. الحفاظ على حداثة الفهرس يتطلب طلبًا عند الاختيار. تُبلَّغ الأخطاء عبر رسالة خطأ المكتبة المترجمة الموجودة؛ ولا تبدأ النتائج غير المتاحة التشغيل.

شغّل `node tests/test_xtream_media.cjs` لاختبار الجذور المحمّلة عند الحاجة وبيانات الاعتماد المرمّزة والطلبات المحفوظة الخالية من الأسرار والعناصر المحذوفة وإلغاء المصدر، وشغّل `node tests/test_provider_drivers.cjs` لدورة حياة المزوّد الفعلية.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
