<a id="xtream-movies-and-series"></a>

# ภาพยนตร์และซีรีส์ Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[การปรับปรุง](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-th)

กำหนดค่าผู้ให้บริการ Xtream และโหลดแค็ตตาล็อกรายการสด แล้วเปิดคลังสื่อ **Movies** และ **Series** เป็นหมวดรากแยกกันซึ่งโหลดเมื่อจำเป็น การเปิดคลังไม่ได้ดาวน์โหลดทั้งสองแค็ตตาล็อก การเปิดซีรีส์จะโหลดรายละเอียดของแต่ละตอน ตัวแยกวิเคราะห์ Xtream ที่มีอยู่ในแกนกลางร่วมสร้างข้อมูลระบุตัวตนและ URL สตรีม ส่วนอะแดปเตอร์แบบคลาสสิกจัดการเพียงการแสดงผลและอายุของคำขอ

ทุกครั้งที่เลือก ระบบจะค้นหาคำขอที่คงที่นั้นใหม่โดยอ้างอิงบัญชีปัจจุบัน รายการที่บันทึกไม่เก็บ URL สตรีมที่มีข้อมูลยืนยันตัวตน รายการที่ถูกลบแล้วไม่สามารถคืนมาจากแถวที่อะแดปเตอร์เคยประมวลผลไว้ การเปลี่ยนข้อมูลรับรอง/ผู้ให้บริการหรือปิดบริบทเจ้าของจะยกเลิกงานที่ค้างอยู่ การตอบกลับเก่าไม่สามารถเติมข้อมูลลงในหน้าจอของบัญชีถัดไป ชื่อและภาพจากผู้ให้บริการยังคงเป็นข้อมูลของผู้ให้บริการ

```mermaid
sequenceDiagram
  actor Viewer as ผู้ชม
  participant Library as คลังสื่อ
  participant Adapter as อะแดปเตอร์
  participant API as Xtream API
  Viewer->>Library: ภาพยนตร์ / ซีรีส์
  Library->>Adapter: โหลดหมวดรากที่เลือก
  Adapter->>API: ยืนยันตัวตน + แค็ตตาล็อกที่เลือก
  API-->>Library: เมทาดาทารายการที่คงที่
  Viewer->>Library: เล่นรายการ / ตอน
  Library->>Adapter: ค้นหาการอ้างอิงรายการปัจจุบัน
  Adapter->>API: แค็ตตาล็อกปัจจุบัน / รายละเอียดซีรีส์
  API-->>Adapter: รายการที่เล่นได้ในขณะนี้
  Adapter-->>Library: URL ในหน่วยความจำ เป็นของบัญชีปัจจุบัน
```

ผู้ให้บริการต้องอนุญาตคำขอของไคลเอนต์ (CORS หรือการรับส่งแบบเนทีฟที่กำหนดไว้) และอุปกรณ์ต้องรองรับสื่อที่ส่งกลับ นี่ไม่ใช่แค็ตตาล็อกออฟไลน์ การย้ายข้ามบัญชี การข้าม DRM หรือตัวแปลงรหัสใหม่ การรักษาแค็ตตาล็อกให้เป็นปัจจุบันต้องใช้คำขอเมื่อเลือก ข้อผิดพลาดจะแจ้งผ่านข้อความผิดพลาดของคลังที่แปลไว้แล้ว ผลลัพธ์ที่ไม่พร้อมใช้งานจะไม่เริ่มเล่น

เรียกใช้ `node tests/test_xtream_media.cjs` เพื่อตรวจหมวดรากที่โหลดตามต้องการ ข้อมูลรับรองที่เข้ารหัสรูปแบบ คำขอที่บันทึกโดยไม่มีความลับ รายการที่ถูกลบ และการยกเลิกแหล่งที่มา ส่วน `node tests/test_provider_drivers.cjs` ใช้ตรวจวงจรชีวิตจริงของผู้ให้บริการ

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
