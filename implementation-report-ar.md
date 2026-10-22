<div lang="ar" dir="rtl">

# من قائمة الميزات إلى سلوك تم التحقق منه

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[عقود الميزات](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar) · [أدلة الحجم](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ar)

يسجّل هذا التقرير عملية التنفيذ والتحصين، وليس إعلان إصدار. لقطة المشغّل المقاسة هي `652726f8`؛ ولقطة Android الأصلي المبنية منفصلًا هي `be0d800`. تظل CI والدمج وترقية الإصدار بوابات مستقلة. التعديلات اللاحقة التي تخص التوثيق أو الاختبارات فقط لا تحوّل فحصًا محليًا إلى دليل على تحديث جهاز مثبّت. حالات البوابات أدناه تخص تلك اللقطات التاريخية؛ وليست متتبّع إصدارات مباشرًا. راجع [GitHub Releases](https://github.com/open-ott-play/ottplay-foss/releases) للبُنى المنشورة.

![عملية التنفيذ وبوابات قبولها](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-process.svg)

<a id="how-the-work-was-checked"></a>

## كيف جرى فحص العمل

قُسّم الطلب الأولي إلى 13 جزءًا وظيفيًا قابلًا للاستخدام موزّعة على المشغّل الكلاسيكي وخدمة التحكم/CLI وتطبيق Android الأصلي المستقل. أُسندت الملكية بحسب المكوّن حتى يمكن مراجعة التغييرات المتزامنة ودمجها دون استبدال عمل مكوّن آخر. أعادت الواجهة الجديدة استخدام التسميات المترجمة القائمة أو أضافت إدخالات إلى كتالوجات اللغات الـ88 كلها؛ وكُتبت الأدلة الهندسية الكاملة أصلًا بالإنجليزية والروسية. بات الدليل الرئيسي وأدلة الميزات المتناظرة يتوافران الآن بإصدارات كاملة في [24 لغة توثيق](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md).

أعقبت التنفيذ مراجعة متقاطعة مستقلة واختبارات انحدار قابلة للتنفيذ. فُحصت كل مشكلة مُبلّغ عنها مقابل المسار الفعلي للاستدعاء الراجع أو مفكّك الترميز أو التخزين أو التركيز قبل تغيير الشيفرة. وفُصلت إخفاقات الاختبارات إلى انحدارات سلوكية ومحددات اختبار متقادمة. مثلًا، استلزم تحويل الصفوف الكلاسيكية من `button` إلى `option` تحديث المحددات، ولم يبرّر تخفيف سلوك النقر المتوقع.

ثم تحققت بُنى إنتاج نظيفة من نواتج ES5 ومن كلفة JavaScript الكاملة، بما فيها وحدات المزوّدين الاختيارية. استخدمت اختبارات المتصفح المستهدفة المحمّل والحزمة ومهايئات الأجهزة الموزّعة. وخضع Android الأصلي لتشغيل منفصل لاختبارات Gradle وlint وبناء الحزم. تُفحص اختبارات PR ونقاشات المراجعة مجددًا بعد الدفع؛ ونجاح البناء المحلي ليس بديلًا عنها.

<a id="what-changed-during-review"></a>

## ما الذي تغيّر أثناء المراجعة

![خمسة سلوكيات صُححت وكلفة JavaScript المقاسة](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-results.svg)

- **تحليل HLS وإعادة المحاولة:** كانت إخفاقات التحليل تتشارك التصنيف الشبكي العام. أصبحت تسمح بإعادة اتصال واحدة على الأكثر إلى عنوان URL نفسه، ضمن ميزانية محاولتين للأخطاء العابرة؛ ولا تعيد مفكّكات الترميز أو عناوين الاحتياط الجديدة ضبطها. كما يُلغي فشل المصادقة/DRM النهائي محاولة عابرة سبق وضعها في الطابور.
- **البديل الأصلي في Auto:** كان التعامل مع الخطأ الأصلي قد يسحب الطلب بينما Auto يمتلك بديلًا بالفعل. يحتفظ المالك الحالي الآن بذلك الانتقال؛ ولا يزال الإلغاء يُبطل استدعاءاته المؤجّلة.
- **Enter في النوافذ المشروطة:** كان التركيز التلقائي على أول زر إلغاء يحوّل Enter في مربع انتظار Plex إلى إلغاء. تبدأ الحوارات الآن بتركيز على الحوار نفسه. يصل Tab إلى أزرارها صراحة؛ وتحتفظ حوارات المعلومات والتأكيد العادية بسلوك Enter وEscape/رجوع.
- **الاختيار بالمؤشر على PC:** كان تركيز الفأرة يغيّر الاختيار قبل معالج النقر، فيحوّل النقرة الأولى إلى تفعيل. لم يعد التركيز الناجم عن المؤشر يختار الصف مسبقًا. يظل PC يختار ثم يفعّل؛ ويحتفظ LG بسلوك النقرة الواحدة. ولا يزال تركيز لوحة المفاتيح يتبع الاختيار.
- **مسارات Android:** كان اختيار بلا تسمية للعنصر الحالي قد يُمحى بتأكيد Auto الخاص به أو بتحديث تفضيل الترجمة، أو يتسرّب إلى عنصر آخر ذي `TrackGroup` مساوٍ. صار ينجو من الكتابات المؤجلة للعنصر الحالي فقط. تستخدم التفضيلات الدلالية اللغة/الدور/التسمية؛ ويتولى ViewModel الحفظ الدائم، لذا لا يُلغي إغلاق اللوحة الكتابة.

الأجزاء الـ13 المسلّمة هي: عينة A/V؛ إعداد Local/Home قابل للاستئناف؛ استعادة محدودة؛ سقوف الجودة؛ تفضيلات مسارات Android؛ مفاتيح تحكم محدّدة النطاق؛ روابط XMLTV؛ أفلام/مسلسلات Xtream؛ إمكانية الوصول الكلاسيكية؛ نتائج أوامر دائمة؛ تسليم صريح؛ تدفقات احتياطية؛ دفعات إعدادات قابلة للاستعادة. يحدّد [دليل الميزات](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar) نطاق كل منها وقيوده.

<a id="evidence-and-remaining-gates"></a>

## الأدلة والبوابات المتبقية

في `652726f8` نجحت سيناريوهات المتصفح الخمسة المستهدفة: تنقل المؤشر في LG webOS، وتنقله في LG NetCast، وسلوك النقرتين في PC، ودلالات لوحة المفاتيح للحوارات، ومجموعة Plex/حلّها/إلغاؤها/إعادة محاولتها. نجحت TypeScript وتجهيزة اختبار الوحدة لإمكانية الوصول وlint المحدود النطاق وفحوص ES5 وميزانية الحزمة. وانتهى تشغيل المتصفح الكامل لهذا البناء بـ **194 نجاحًا واختبار واحد متخطّى**: يتطلب HLS الأصلي WebKit، بينما استخدم هذا التشغيل Chromium. تظل CI المستضافة وتسلسل الدمج المتفق عليه بوابتين منفصلتين.

اكتملت سلسلة `test:port` و`test:unified` المتبقية عبر مقاطع مستأنفة بعد تصحيح تجهيزات اختبار منفردة. أُعيد كل هدف فاشل بنجاح، وانتهت بقية الأوامر بنجاح؛ وليس هذا ادعاءً بتشغيل واحد متصل لـ`npm test`. كما نجحت محليًا خطوة CI الدقيقة لجسر Android ذات الأوامر التسعة.

في Android `be0d800` نجح محليًا **101 اختبار للتطبيق و62 للنواة المشتركة**، وكذلك lint debug/release، وتجميع APK بنسخ Debug/Release/Full، وحزمة الإصدار، وترجمة APK الخاص بـandroidTest. ترجمة APK للاختبارات المُجهزة لا تعني تنفيذها على جهاز. أُجيب عن ملاحظات المراجعة الثلاث المؤكدة وحُلّت في [Android PR 68](https://github.com/open-ott-play/ottplay-android/pull/68). اجتاز ذلك PR فحوصه ودُمج بوصفه `5b644b94`؛ وتُتابع CI بعد الدمج منفصلة. يترك المخطط بوابة CI/الإصدار العامة للمشغّل معلّقة.

تغيّر إجمالي JavaScript للويب من **964,459 / 305,344** بايت خام/gzip إلى **995,858 / 315,207**: **+31,399 / +9,863 بايت** (نحو 3.26% / 3.23%). كان مرشح الميزات 995,587 / 315,103؛ وأضاف التحصين اللاحق 271 / 104. المدخل الرئيسي النهائي في تلك اللقطة هو 875,197 / 270,425. راجع [القياس الأساسي](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json) و[قياس الناتج النهائي](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json) و[طريقة القياس](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ar).

هذه كُلف تاريخية لبايتات JavaScript، **وليست تحسينات سرعة مقاسة**. تستثني الإجماليات محركات الوسائط والقواميس وCSS والصور والفيديو. حملت حزم تلك اللقطة مقطع A/V بحجم 464,652 بايت منفصلًا. بعد [تغيير الاستضافة](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-ar)، بقي `diagnostics/av-v1.mp4` في المستودع مع مولّده ومدقّقه لإعادة الإنتاج، لكنه مستبعد من حزم Web/OTTPlay Server وTauri وCapacitor وDocker. يجلبه المشغّل من here.now فقط عند فحص A/V الصريح الذي يحتاج الإنترنت؛ ولا يجلبه تشغيل البداية. إزالة 464,652 بايت وسائط خام لا تثبت الوفر في المثبّتات المضغوطة ولا تغيّر قياسات JavaScript التاريخية. تحتاج مدة البدء وانتظام الإطارات والذاكرة وتجربة قارئ الشاشة وصوت HDMI الفعلي وسلوك المزوّد إلى قياس مستقل على الأجهزة المستهدفة. لا يدّعي التقرير نتيجة جديدة على جهاز فعلي أو إصدار بيتا. تظل [قائمة القبول الفعلي](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar#physical-acceptance-before-promotion) و[استراتيجية الإصدار](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md) معايير الترقية.

<a id="post-beta-integration-and-review"></a>

## التكامل والمراجعة بعد بيتا

بعد نشر beta.4 دُمج المصدر `39287792` في هذا الفرع. يصلح تعديل وقت التشغيل `9663b681` أيضًا الاستعادة إلى الطرف الحي تحت حدود جودة HLS، ويجعل سجل إعدادات تالفًا قابلًا للاستعادة قبل البدء الطبيعي. تحجب شاشة الاستعادة التحميل الجزئي لحالة الحساب، وتدعم إعادة المحاولة وإعادة الضبط المؤكدة، وتحافظ على ملفات الارتباط غير المعنية، وتمنع عودة إعدادات ملفات الارتباط القديمة بعد الضبط. راجع [عملية الاستعادة](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-ar) ومخطط SVG الخاص بها.

![مقارنة JavaScript الكاملة بعد بيتا](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

تعطي إعادة إنتاج المصدرين باستخدام Node 26.8.2 وRollup 4.64.5 وTerser 5.51.2 حجم **964,876 / 305,452** بايت خام/gzip لمصدر beta.4، و**1,000,388 / 316,600** للتكامل: **+35,512 / +11,148 بايت** (3.68% / 3.65%). تشمل الإجماليات جميع المزوّدين الاختياريين: سبعة في الأساس وثمانية في التكامل. المدخل الجديد 879,533 / 271,761. هذه مقارنة منفصلة عن الرسوم المجمدة السابقة أعلاه.

تعيد بُنيتا الإنتاج المحليتان توليد خمسة ملفات تشغيل متعقّبة، وتحذفان ادعاء مراجعة مصدر نظيفة. تسجّل التقارير هذا القيد بدل تعريف الملفات المحلية بوصفها نواتج إصدار منشورة: [الأساس](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) و[التكامل](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json). ينجح بناء التكامل وفحوص ES5/الأصلية. وتنجح أيضًا ستة فحوص متصفح مستهدفة: استعادة/ضبط السجل، ولوحة مفاتيح الحوار، ومؤشر LG webOS وNetCast، واختيار PC بنقرتين، وانتظار Plex ذي المالك.

<a id="browser-gate-integration"></a>

## تكامل بوابة المتصفحات

![نتائج مؤكدة للتحقق المحلي من المتصفحات](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/browser-verification-results.svg)

يدمج المصدر `c52f4d07` طلب PR 779 من main `1ecbc0e7`. تُحفظ أوامر الاختبار وفحوص الاستعادة وتأكيدات حوار Plex في الفرعين. تنجح TypeScript وlint والتوثيق وعقود التغليف/الربط وبناء الإنتاج وفحوص الحزم المترجمة الكاملة. تظل ملفات JavaScript الـ27 الناتجة للمشغّل/المزوّدين مطابقة بايتًا ببايت للنواتج المقاسة أعلاه. تنتهي مجموعة اختبار الجهاز والمتصفح الكاملة لهذا البناء بـ **196 نجاحًا وتخطٍّ واحد متوقع في Chromium** لحالة HLS الأصلي التي تحتاج WebKit.

لم يُفك أرشيف Mode A المعبأ نفسه إلا بعد التحقق من مصدره ومجموعه الاختباري وجرد الحزم/المزوّدين. اجتاز كل من Chromium 156.0.8078.4 وFirefox 157.0 وWebKit 27.2 سيناريوهات الملف الخمسة جميعًا دون تخطٍّ أو إعادة: **15 نجاحًا محليًا** باستخدام Playwright 1.64.0. كان المضيف الفعلي macOS 26.7.1، وليس المشغّل `macos-15` المذكور في الملفات المختارة. تسجّل الإثباتات هذا الفرق صراحة، وهي **ليست تأهيلًا لمصفوفة مستضافة أو لإصدار**. راجع [الملخص المحلي](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/summary.json) و[وصفة إعادة الإنتاج](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/reproduce.sh)، التي تتوقع بناء إنتاج موجودًا وترفض استبدال دليل مرشح مستخرج.

تتطلب [سياسة المتصفحات](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-ar) خمسة أهداف مستضافة و25 تنفيذ سيناريو لفحوص PR/بيتا؛ ويضم RC الكامل 35 هدفًا و166 تنفيذًا. هذه متطلبات مضبوطة، وليست تغطية مقاسة.

![كيف ينتج التحقق من المرشح أدلة](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/candidate-verification-flow.svg)

اكتملت [سلسلة بيتا](https://github.com/open-ott-play/ottplay-foss/actions/runs/38856793467) المنفصلة لـmain `1ecbc0e7` بنجاح. وهي لا تشمل هذا PR. لا يزال التكامل يحتاج إلى CI مستضافة ومراجعة ناجحتين خاصتين به ثم تنسيق الإصدار؛ ولا تدّعي النتائج المحلية أعلاه اجتياز بوابات التسليم هذه.

<a id="delivery"></a>

## التسليم

- [المشغّل والتوثيق وi18n — PR 781](https://github.com/open-ott-play/ottplay-foss/pull/781).
- [خادم التحكم وCLI — PR 106](https://github.com/open-ott-play/ottplay-control-server/pull/106).
- [تفضيلات مسارات Android — PR 68](https://github.com/open-ott-play/ottplay-android/pull/68).

تحمل طلبات PR هذه الحالة الحالية لـCI والدمج. يلي تغيير المشغّل إصلاحات Plex الحالية المتفق عليها ونسختها التجريبية كموجة تسليم مستقلة.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
