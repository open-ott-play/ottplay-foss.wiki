<div lang="he" dir="rtl">

# מרשימת תכונות להתנהגות מאומתת

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[חוזי תכונות](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he) · [ראיות לגודל](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-he)

דוח זה מתעד את תהליך המימוש וההקשחה, ואינו הודעת שחרור. תמונת המצב שנמדדה של הנגן היא `652726f8`; תמונת Android המקורי, שנבנתה בנפרד, היא `be0d800`. CI, מיזוג וקידום גרסה נשארים שערים נפרדים. קומיטים מאוחרים יותר של תיעוד או בדיקות בלבד אינם הופכים בדיקה מקומית להוכחה שהתקן מותקן עודכן. מצבי השערים להלן שייכים לתמונות ההיסטוריות הללו; זה אינו מעקב גרסאות חי. לבניות שפורסמו ראו [GitHub Releases](https://github.com/open-ott-play/ottplay-foss/releases).

![תהליך המימוש ושערי הקבלה שלו](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-process.svg)

<a id="how-the-work-was-checked"></a>

## כיצד נבדקה העבודה

הבקשה הראשונית פוצלה ל־13 חלקים תפקודיים שימושיים בנגן הקלאסי, בשירות הבקרה/CLI וביישום Android המקורי העצמאי. האחריות חולקה לפי רכיבים כדי לאפשר סקירה ושילוב של שינויים מקבילים בלי להחליף עבודה של רכיב אחר. הממשק החדש השתמש מחדש בתוויות מתורגמות קיימות או הוסיף רשומות לקטלוגים בכל 88 השפות; המדריכים ההנדסיים המלאים נכתבו תחילה באנגלית וברוסית. למדריך הראשי ולמדריכי התכונות המקבילים יש כעת מהדורות מלאות ב־[24 שפות תיעוד](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/manual-translations.md).

אחרי המימוש נערכו סקירה צולבת עצמאית ובדיקות נסיגה ניתנות להרצה. בעיה שדווחה נבדקה מול הנתיב האמיתי של callback, מפענח, אחסון או מיקוד לפני שינוי הקוד. כשלי בדיקות הופרדו לנסיגות התנהגות ולבוררי בדיקה מיושנים. למשל, שינוי שורות קלאסיות מ־`button` ל־`option` חייב עדכון בוררים; הוא לא הצדיק החלשת התנהגות הלחיצה הצפויה.

לאחר מכן בניות ייצור נקיות בדקו את תוצרי ES5 ואת מלוא עלות ה־JavaScript, כולל מודולי ספקים אופציונליים. בדיקות דפדפן ממוקדות השתמשו בטוען, בחבילה ובמתאמי ההתקנים המסופקים. Android מקורי קיבל הרצה נפרדת של בדיקות Gradle, lint ואריזה. בדיקות PR ודיוני סקירה נבדקים שוב אחרי הדחיפה; בנייה מקומית שעברה אינה תחליף לכך.

<a id="what-changed-during-review"></a>

## מה השתנה במהלך הסקירה

![חמש התנהגויות שתוקנו ועלות JavaScript שנמדדה](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/implementation-results.svg)

- **ניתוח HLS וניסיונות חוזרים:** כשלי הניתוח חלקו תחילה את סיווג הרשת הכללי. כעת הם מקבלים לכל היותר חיבור מחדש אחד לאותה כתובת URL, במסגרת מכסת שני הניסיונות לכשלים חולפים; מפענחים חדשים וכתובות גיבוי אינם מאפסים אותה. כשל סופי באימות/DRM גם מבטל ניסיון חולף שכבר הוכנס לתור.
- **חלופה מקורית ב־Auto:** טיפול בשגיאה מקורית יכול היה להוציא בקשה משימוש בזמן ש־Auto כבר החזיק חלופה. הבעלים הקיים שומר כעת על המעבר הזה; ביטול עדיין פוסל את ה־callbacks המושהים שלו.
- **Enter בחלון מודאלי:** מיקוד אוטומטי בכפתור הביטול הראשון הפך Enter בחלון ההמתנה של Plex לביטול. חלונות מתחילים כעת כשהמיקוד על החלון עצמו. Tab מגיע לכפתורים במפורש; חלונות מידע ואישור רגילים שומרים על התנהגות Enter ו־Escape/חזרה.
- **בחירה במצביע במחשב:** מיקוד עכבר שינה את הבחירה לפני מטפל הלחיצה והפך את הלחיצה הראשונה להפעלה. מיקוד שנגרם מהמצביע אינו בוחר עוד את השורה מראש. PC עדיין בוחר ואז מפעיל; LG שומר על לחיצה אחת. מיקוד מקלדת עדיין עוקב אחרי הבחירה.
- **רצועות Android:** בחירה ללא תווית בפריט הנוכחי יכלה להימחק באישור Auto שלה או בעדכון העדפת כתוביות, או לזלוג לפריט אחר עם `TrackGroup` שווה. כעת היא שורדת כתיבות מושהות רק עבור הפריט הנוכחי שלה. העדפות סמנטיות משתמשות בשפה/תפקיד/תווית; ViewModel מחזיק באחריות לשמירה מתמשכת ולכן סגירת החלונית אינה מבטלת כתיבה.

13 החלקים שסופקו הם: דגימת A/V; הגדרת Local/Home הניתנת להמשך; שחזור מוגבל; תקרות איכות; העדפות רצועות Android; מפתחות בקרה עם תחום מוגדר; שיוכי XMLTV; סרטים/סדרות Xtream; נגישות קלאסית; תוצאות פקודות עמידות; העברה מפורשת; שידורי גיבוי; אצוות הגדרות הניתנות לשחזור. [מדריך התכונות](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he) מגדיר את התחום וההגבלות של כל חלק.

<a id="evidence-and-remaining-gates"></a>

## ראיות ושערים שנותרו

עבור `652726f8`, חמשת תרחישי הדפדפן הממוקדים עברו: ניווט במצביע LG webOS, ניווט במצביע LG NetCast, התנהגות שתי לחיצות PC, סמנטיקת מקלדת בחלונות, ואוסף/פתרון/ביטול/ניסיון חוזר ב־Plex. TypeScript, מערך בדיקת היחידה לנגישות, lint מוגבל תחום, ES5 ובדיקות תקציב חבילה עברו. הרצת הדפדפן המלאה על הבנייה הזו הסתיימה עם **194 שעברו ואחד שדולג**: HLS מקורי דורש WebKit, ואילו הרצה זו השתמשה ב־Chromium. CI מתארח וסדר המיזוג המוסכם נשארים שערים נפרדים.

השרשרת שנותרה של `test:port` ו־`test:unified` הושלמה במקטעים שחודשו אחרי תיקון מערכי בדיקה נקודתיים. כל יעד שנכשל הורץ מחדש בהצלחה, ושאר הפקודות הסתיימו בהצלחה; זו אינה טענה להרצת `npm test` יחידה ורציפה. גם שלב ה־CI המדויק של גשר Android, ובו תשע פקודות, עבר מקומית.

עבור Android `be0d800`, **101 בדיקות יישום ו־62 בדיקות ליבה משותפת** עברו מקומית, וכך גם lint debug/release, הרכבת APK מסוג Debug/Release/Full, חבילת השחרור וקומפילציית APK androidTest. קומפילציה של APK בדיקות מכשור אינה הרצה על התקן. שלושת ממצאי הסקירה המאומתים נענו ונפתרו ב־[Android PR 68](https://github.com/open-ott-play/ottplay-android/pull/68). PR זה עבר בדיקות ומוזג כ־`5b644b94`; CI לאחר המיזוג מנוטר בנפרד. התרשים משאיר את שער ה־CI/שחרור הכולל של הנגן בהמתנה.

סך JavaScript האינטרנט השתנה מ־**964,459 / 305,344** בתים גולמיים/gzip ל־**995,858 / 315,207**: **+31,399 / +9,863 בתים** (כ־3.26% / 3.23%). מועמד התכונות היה 995,587 / 315,103; ההקשחה בהמשך הוסיפה 271 / 104. נקודת הכניסה הראשית הסופית באותה תמונה היא 875,197 / 270,425. ראו [מדידת בסיס](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json), [מדידת התוצר הסופי](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json) ו־[שיטת המדידה](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-he).

אלו עלויות JavaScript היסטוריות בבתים, **לא שיפורי מהירות שנמדדו**. הסכומים אינם כוללים מנועי מדיה, מילונים, CSS, תמונות ווידאו. חבילות אותה תמונה נשאו בנפרד את קטע ה־A/V בגודל 464,652 בתים. אחרי [שינוי האירוח](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-he), `diagnostics/av-v1.mp4` נשאר במאגר עם המחולל והמאמת שלו לשם שחזור התהליך, אבל מוחרג מחבילות Web/OTTPlay Server, Tauri, Capacitor ו־Docker. הנגן מוריד אותו מ־here.now רק לבדיקה מפורשת של A/V שדורשת אינטרנט; הניגון בהפעלה אינו מוריד אותו. הסרת 464,652 בתים גולמיים של מדיה אינה קובעת את החיסכון במתקינים דחוסים ואינה משנה מדידות JavaScript היסטוריות. זמן עלייה, קצב פריימים עקבי, זיכרון, חוויית קורא מסך, שמע HDMI אמיתי והתנהגות ספקים דורשים מדידות משלהם בהתקני היעד. הדוח אינו טוען לתוצאת התקן פיזי חדשה או לשחרור בטא. [רשימת הקבלה הפיזית](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-he#physical-acceptance-before-promotion) ו־[אסטרטגיית השחרור](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/RELEASING.md) נשארות תנאי הקידום.

<a id="post-beta-integration-and-review"></a>

## שילוב וסקירה אחרי הבטא

אחרי פרסום beta.4 שולב מקור `39287792` בענף הזה. מהדורת זמן הריצה `9663b681` גם מתקנת שחזור לקצה השידור החי תחת מגבלות איכות HLS ומאפשרת שחזור יומן הגדרות פגום לפני הפעלה רגילה. מסך השחזור חוסם טעינת מצב חלקית של חשבון, תומך בניסיון חוזר ובאיפוס מאושר, שומר עוגיות לא קשורות ומונע מהגדרות עוגיות ישנות לחזור אחרי איפוס. ראו [תהליך השחזור](https://github.com/open-ott-play/ottplay-foss/wiki/settings-recovery-he) ותרשים ה־SVG שלו.

![השוואת JavaScript מלאה אחרי בטא](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

שחזור שתי גרסאות המקור עם Node 26.8.2, Rollup 4.64.5 ו־Terser 5.51.2 נותן **964,876 / 305,452** בתים גולמיים/gzip למקור beta.4, ו־**1,000,388 / 316,600** לשילוב: **+35,512 / +11,148 בתים** (3.68% / 3.65%). הסכומים כוללים את כל הספקים האופציונליים: שבעה בבסיס ושמונה בשילוב. נקודת הכניסה החדשה היא 879,533 / 271,761. זו השוואה נפרדת מהגרפים המוקפאים הקודמים לעיל.

שתי בניות הייצור המקומיות מייצרות מחדש חמישה קובצי זמן ריצה במעקב ומשמיטות את הטענה למהדורת מקור נקייה. הדוחות רושמים מגבלה זו במקום לזהות קבצים מקומיים כתוצרי שחרור שפורסמו: [בסיס](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) ו־[שילוב](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json). בניית השילוב ובדיקות ES5/מקוריות עוברות. גם שש בדיקות דפדפן ממוקדות עוברות: שחזור/איפוס יומן, מקלדת חלונות, מצביע LG webOS ו־NetCast, בחירה בשתי לחיצות PC והמתנת Plex עם בעלים.

<a id="browser-gate-integration"></a>

## שילוב שער הדפדפנים

![תוצאות מאומתות של בדיקות דפדפן מקומיות](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/browser-verification-results.svg)

מקור `c52f4d07` משלב PR 779 מתוך main `1ecbc0e7`. פקודות הבדיקה, בדיקות השחזור וקביעות הבדיקה של חלונות Plex משני הענפים נשמרות. TypeScript, lint, תיעוד, חוזי אריזה/קישור, בניית ייצור ובדיקות מלאות של חבילות מקומפלות עוברים. כל 27 קובצי JavaScript של הנגן/הספקים שנוצרו נשארים זהים בית לבית לתוצרים שנמדדו לעיל. חבילת בדיקות התקן־דפדפן המלאה על אותה בנייה מסתיימת עם **196 שעברו ודילוג Chromium צפוי אחד** עבור HLS מקורי הדורש WebKit.

ארכיון Mode A הארוז המדויק חולץ רק לאחר בדיקת המקור, סכום הביקורת ומלאי החבילות/הספקים שלו. Chromium 156.0.8078.4, Firefox 157.0 ו־WebKit 27.2 עברו כל אחד את כל חמשת תרחישי הפרופיל ללא דילוגים או ניסיונות חוזרים: **15 הצלחות מקומיות** עם Playwright 1.64.0. המארח בפועל היה macOS 26.7.1, ולא ה־runner בשם `macos-15` שבפרופילים הנבחרים. האסמכתאות מתעדות במפורש את ההבדל והן **אינן אישור כשירות של מטריצה מתארחת או שחרור**. ראו [סיכום מקומי](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/summary.json) ו־[מתכון שחזור](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post779-local-acceptance/reproduce.sh), המצפה לבניית ייצור קיימת ומסרב להחליף תיקיית מועמד שחולצה.

[מדיניות הדפדפנים](https://github.com/open-ott-play/ottplay-foss/wiki/browser-compatibility-he) דורשת חמישה יעדים מתארחים ו־25 הרצות תרחישים לבדיקות PR/בטא; ה־RC המלא כולל 35 יעדים ו־166 הרצות. אלו דרישות מוגדרות, לא כיסוי שנמדד.

![כיצד אימות מועמד מפיק ראיות](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/candidate-verification-flow.svg)

[צינור הבטא](https://github.com/open-ott-play/ottplay-foss/actions/runs/38856793467) הנפרד עבור main `1ecbc0e7` הסתיים בהצלחה. הוא אינו כולל PR זה. השילוב עדיין דורש CI מתארח וסקירה מוצלחים משלו, ולאחר מכן תיאום שחרור; התוצאות המקומיות לעיל אינן טוענות ששערי המסירה האלה עברו.

<a id="delivery"></a>

## מסירה

- [נגן, תיעוד ו־i18n — PR 781](https://github.com/open-ott-play/ottplay-foss/pull/781).
- [שרת בקרה ו־CLI — PR 106](https://github.com/open-ott-play/ottplay-control-server/pull/106).
- [העדפות רצועות Android — PR 68](https://github.com/open-ott-play/ottplay-android/pull/68).

בקשות PR אלה נושאות את מצב ה־CI והמיזוג הנוכחי. שינוי הנגן מגיע אחרי תיקוני Plex הנוכחיים שהוסכמו והבטא שלהם, כגל מסירה נפרד.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
