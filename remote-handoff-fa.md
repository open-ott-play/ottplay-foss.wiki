<a id="explicit-playback-handoff"></a>

# واگذاری صریح پخش

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/remote-handoff-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

<div lang="fa" dir="rtl">

[بهبودها](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-fa)

با پخش‌کننده و CLI کنترلِ به‌روز، `ott handoff SOURCE TARGET` را اجرا کنید. مبدأ به پخش ادامه می‌دهد. مقصد به همان منبع/حساب پیکربندی‌شده و یک شناسهٔ کانال یکتا و پایدار نیاز دارد. ارجاع‌های کانال اثرانگشت‌های محلی نسخه‌دار هستند، نه شناسه‌های خام آیتم‌های ارائه‌دهنده. ردیف‌های M3U کلاسیک URL دقیق جریان را فقط به‌عنوان ورودی هش محلی به کار می‌برند. بنابراین URLهایی که جداگانه امضا یا بازنویسی شده‌اند، برای ایمنی تطبیق داده نمی‌شوند. تطبیق تقریبی نام انجام نمی‌شود و اطلاعات ورود یا URL قابل پخش انتقال نمی‌یابد. نسخهٔ 1 از پخش زنده/آرشیو برای M3U، Xtream و Stalker پشتیبانی می‌کند؛ VOD/سریال و همگام‌سازی پیوستهٔ سابقهٔ تماشا پشتیبانی نمی‌شوند.

`playback_handoff_export` پارامترهای خالی را می‌پذیرد و `data.handoff` را برمی‌گرداند:

<div dir="ltr">

```json
{"version":1,"provider":"m3u","source_id":"opaque-source-id","item_id":"channel-v1:01234567.89abcdef","kind":"live"}
```

</div>

ارجاع‌های آرشیو از `kind: "archive"` و عدد صحیح `archive_start` (نقطهٔ فعلی پخش برحسب ثانیهٔ Unix) استفاده می‌کنند. `playback_handoff_import` فقط `{"handoff": ...}` را می‌پذیرد. مقصد پیش از ارسال فرمان، هویت فهرست، دسترس‌پذیری آرشیو، سیاست والدین/کیوسک و مالکیت فعلی کنترل را بررسی می‌کند. جریان‌ها را از طریق ارائه‌دهندهٔ خودش پیدا می‌کند. واردکردنِ پذیرفته‌شده `{"status":"ok","data":{"dispatched":true,"kind":"live"}}` را برمی‌گرداند. ارسال فرمان تأیید نمی‌کند که ویدئو رمزگشایی شده یا صدای HDMI شنیده می‌شود.

رد درخواست فقط یک کد خطا نشان می‌دهد: `unsupported`, `invalid_request`, `no_current_item`, `source_mismatch`, `item_unavailable`, `ambiguous_item`, `policy_denied`, `busy`, `playback_failed`, `context_changed`. ارجاع‌ها محدودند؛ گیرنده فیلدهای اضافی را رد می‌کند. برای صدور/ورود از مجوزهای اپراتور با دامنهٔ محدود استفاده کنید و اتصال به کنترل‌کننده را محافظت کنید. هویت منبع یک کلید تطبیقِ مبهم است، نه اطلاعات ورودِ قابل انتقال برای دسترسی.

`node tests/test_remote_handoff.cjs` را اجرا کنید. برای احراز هویت، نتیجه‌ها و رفتار TTL فرمان‌ها به [راهنمای کنترل](https://github.com/open-ott-play/ottplay-control-server/blob/main/docs/reliable-control.md) مراجعه کنید.

</div>

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
