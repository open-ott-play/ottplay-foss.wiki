<a id="xtream-movies-and-series"></a>

# סרטים וסדרות ב־Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="he" dir="rtl">

[שיפורים](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he)

הגדירו את ספק Xtream וטענו את קטלוג השידורים החיים שלו, ואז פתחו את ספריית המדיה. **Movies** ו־**Series** הם שורשים נפרדים הנטענים לפי הצורך: פתיחת הספרייה אינה מורידה את שני הקטלוגים. פתיחת סדרה טוענת את פרטי הפרקים שלה. מנתח Xtream הקיים בליבה המשותפת יוצר זהויות וכתובות זרם; המתאם הקלאסי מטפל רק בתצוגה ובמשך חיי הבקשה.

כל בחירה פותרת מחדש את הבקשה היציבה שלה מול החשבון הנוכחי. פריטים שמורים אינם כוללים את כתובת הזרם המאומתת. אי אפשר להחיות פריט שהוסר מתוך שורה שהמתאם פתר בעבר. החלפת פרטי הזדהות/ספק או סגירת הקשר הבעלים מבטלת עבודה ממתינה; תשובות מיושנות אינן יכולות למלא את מסך החשבון הבא. שמות ותמונות שסופקו נשארים נתונים של הספק.

<div dir="ltr">

```mermaid
sequenceDiagram
  actor Viewer as צופה
  participant Library as ספרייה
  participant Adapter as מתאם
  participant API as Xtream API
  Viewer->>Library: סרטים / סדרות
  Library->>Adapter: טעינת השורש שנבחר
  Adapter->>API: אימות + הקטלוג שנבחר
  API-->>Library: מטא־נתונים יציבים של פריט
  Viewer->>Library: ניגון פריט / פרק
  Library->>Adapter: פתרון הפניית הפריט הנוכחית
  Adapter->>API: קטלוג נוכחי / פרטי סדרה
  API-->>Adapter: פריט שניתן לנגן כעת
  Adapter-->>Library: כתובת בזיכרון, בבעלות החשבון הנוכחי
```

</div>

הספק חייב לאפשר את בקשות הלקוח (CORS או התעבורה הילידית שהוגדרה), והמכשיר חייב לתמוך במדיה שהוחזרה. אין כאן קטלוג לא מקוון, העברה בין חשבונות, עקיפת DRM או מקודד־מחדש חדש. שמירת עדכניות הקטלוג דורשת בקשה בעת בחירה. שגיאות מדווחות באמצעות שגיאת הספרייה המקומית הקיימת; תוצאות לא זמינות אינן מתחילות ניגון.

הריצו `node tests/test_xtream_media.cjs` לבדיקת שורשים הנטענים לפי הצורך, פרטי הזדהות מקודדים, בקשות שמורות ללא סודות, פריטים שהוסרו וביטול מקור, ו־`node tests/test_provider_drivers.cjs` לבדיקת מחזור החיים האמיתי של הספק.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
