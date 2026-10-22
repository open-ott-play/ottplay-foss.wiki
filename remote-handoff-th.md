<a id="explicit-playback-handoff"></a>

# การส่งต่อการเล่นอย่างชัดเจน

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[การปรับปรุง](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-th)

เมื่ออัปเดตตัวเล่นและ CLI ควบคุมแล้ว ให้เรียกใช้ `ott handoff SOURCE TARGET` ต้นทางจะเล่นต่อไป ปลายทางต้องกำหนดค่าแหล่งที่มา/บัญชีเดียวกัน และมี ID ช่องที่ไม่ซ้ำและคงที่ การอ้างอิงช่องเป็นลายนิ้วมือภายในเครื่องที่มีเวอร์ชัน ไม่ใช่ ID ดิบของรายการจากผู้ให้บริการ แถว M3U แบบคลาสสิกใช้ URL สตรีมที่ตรงทุกตัวอักษรเป็นเพียงข้อมูลเข้าของแฮชภายในเครื่อง ดังนั้น URL ที่ลงนามหรือเขียนใหม่แยกกันจะไม่ถูกจับคู่เพื่อความปลอดภัย ไม่มีการจับคู่ชื่อแบบประมาณ และไม่มีการส่งข้อมูลรับรองหรือ URL ที่เล่นได้ เวอร์ชัน 1 รองรับรายการสด/ย้อนหลังสำหรับ M3U, Xtream และ Stalker แต่ไม่รองรับ VOD/ซีรีส์หรือการซิงก์ประวัติการรับชมอย่างต่อเนื่อง

`playback_handoff_export` รับพารามิเตอร์ว่างและส่งคืน `data.handoff`:

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

การอ้างอิงรายการย้อนหลังใช้ `kind: "archive"` และจำนวนเต็ม `archive_start` (ตำแหน่งการเล่นปัจจุบันเป็นวินาที Unix) `playback_handoff_import` รับเฉพาะ `{"handoff": ...}` ก่อนส่งคำสั่ง ปลายทางจะตรวจสอบตัวตนของแค็ตตาล็อก ความพร้อมของรายการย้อนหลัง นโยบายผู้ปกครอง/คีออสก์ และความเป็นเจ้าของการควบคุมในปัจจุบัน ปลายทางหาสตรีมผ่านผู้ให้บริการของตนเอง การนำเข้าที่ได้รับการยอมรับจะส่งคืน `{"status":"ok","data":{"dispatched":true,"kind":"live"}}` การส่งคำสั่งไม่ใช่การยืนยันว่าถอดรหัสวิดีโอได้หรือได้ยินเสียง HDMI

เมื่อปฏิเสธ จะเปิดเผยเพียงรหัสข้อผิดพลาด: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed` การอ้างอิงมีขอบเขตจำกัด และผู้รับจะปฏิเสธฟิลด์เพิ่มเติม ใช้สิทธิ์ผู้ปฏิบัติงานที่จำกัดขอบเขตสำหรับการส่งออก/นำเข้า และป้องกันการเชื่อมต่อกับตัวควบคุม ตัวตนของแหล่งที่มาเป็นคีย์ทึบแสงสำหรับการจับคู่ ไม่ใช่ข้อมูลรับรองการเข้าถึงที่โอนให้กันได้

เรียกใช้ `node tests/test_remote_handoff.cjs` ดู [คู่มือการควบคุม](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) สำหรับการยืนยันตัวตน ผลลัพธ์ และพฤติกรรม TTL ของคำสั่ง

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
