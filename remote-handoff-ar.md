<a id="explicit-playback-handoff"></a>

# نقل التشغيل بشكل صريح

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="ar" dir="rtl">

[التحسينات](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ar)

باستخدام المشغّل وواجهة سطر أوامر التحكم المحدّثَين، شغّل `ott handoff SOURCE TARGET`. يواصل المصدر التشغيل. تحتاج الوجهة إلى إعداد المصدر/الحساب نفسه وإلى معرّف قناة فريد وثابت. مراجع القنوات بصمات محلية ذات إصدار، وليست أبدًا معرّفات عناصر المزوّد الخام. تستخدم صفوف M3U التقليدية عنوان URL الدقيق للبث فقط كمدخل للتجزئة المحلية. لذلك لا تُطابَق عناوين URL الموقّعة أو المعاد كتابتها بصورة مستقلة حفاظًا على الأمان. لا توجد مطابقة تقريبية للأسماء، ولا تُنقل بيانات اعتماد أو عناوين URL قابلة للتشغيل. يدعم الإصدار 1 البث المباشر/الأرشيف لـ M3U وXtream وStalker؛ ولا يدعم الفيديو عند الطلب/المسلسلات أو المزامنة المستمرة لسجل المشاهدة.

يقبل `playback_handoff_export` معاملات فارغة ويعيد `data.handoff`:

<div dir="ltr">

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

</div>

تستخدم مراجع الأرشيف `kind: "archive"` والعدد الصحيح `archive_start` (موضع التشغيل الحالي بثواني Unix). لا يقبل `playback_handoff_import` سوى `{"handoff": ...}`. تتحقق الوجهة من هوية الفهرس وتوافر الأرشيف وسياسة الرقابة الأبوية/الكشك وملكية التحكم الحالية قبل إرسال الأمر. وتحدّد البث عبر مزوّدها الخاص. يعيد الاستيراد المقبول `{"status":"ok","data":{"dispatched":true,"kind":"live"}}`. إرسال الأمر لا يؤكد فك ترميز الفيديو أو سماع صوت HDMI.

لا يكشف الرفض إلا رمز خطأ: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. للمراجع حدود، ويرفض المستقبِل الحقول الإضافية. استخدم صلاحيات مشغّل محدودة النطاق للتصدير/الاستيراد واحمِ الاتصال بوحدة التحكم. هوية المصدر مفتاح مطابقة معتم وليست بيانات اعتماد وصول قابلة للنقل.

شغّل `node tests/test_remote_handoff.cjs`. راجع [دليل التحكم](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) للمصادقة والنتائج وسلوك مدة صلاحية الأوامر TTL.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
