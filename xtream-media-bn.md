<a id="xtream-movies-and-series"></a>

# Xtream চলচ্চিত্র ও সিরিজ

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[উন্নতি](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-bn)

Xtream প্রদানকারী কনফিগার করে তার লাইভ ক্যাটালগ লোড করুন, তারপর মিডিয়া লাইব্রেরি খুলুন। **Movies** ও **Series** আলাদা মূল বিভাগ, যা প্রয়োজনমতো লোড হয়: লাইব্রেরি খুললেই দুটি ক্যাটালগ ডাউনলোড হয় না। সিরিজ খুললে তার পর্বের বিবরণ লোড হয়। শেয়ার করা কোরের বিদ্যমান Xtream পার্সার পরিচয় ও স্ট্রিম URL তৈরি করে; ক্লাসিক অ্যাডাপ্টার শুধু উপস্থাপনা ও অনুরোধের জীবনকাল পরিচালনা করে।

প্রতিটি নির্বাচন বর্তমান অ্যাকাউন্টের ভিত্তিতে তার স্থিতিশীল অনুরোধ আবার সমাধান করে। সংরক্ষিত আইটেমে প্রমাণীকৃত স্ট্রিম URL থাকে না। অ্যাডাপ্টারের আগে সমাধান করা সারি থেকে সরানো আইটেম ফিরিয়ে আনা যায় না। শংসাপত্র/প্রদানকারী বদলানো বা মালিক প্রসঙ্গ বন্ধ করা অসমাপ্ত কাজ বাতিল করে; পুরোনো উত্তর পরবর্তী অ্যাকাউন্টের স্ক্রিন পূরণ করতে পারে না। প্রদানকারীর দেওয়া নাম ও ছবি প্রদানকারীর তথ্যই থাকে।

```mermaid
sequenceDiagram
  actor Viewer as দর্শক
  participant Library as লাইব্রেরি
  participant Adapter as অ্যাডাপ্টার
  participant API as Xtream API
  Viewer->>Library: চলচ্চিত্র / সিরিজ
  Library->>Adapter: নির্বাচিত মূল বিভাগ লোড
  Adapter->>API: প্রমাণীকরণ + নির্বাচিত ক্যাটালগ
  API-->>Library: স্থিতিশীল আইটেম মেটাডেটা
  Viewer->>Library: আইটেম / পর্ব চালান
  Library->>Adapter: বর্তমান আইটেম রেফারেন্স সমাধান
  Adapter->>API: বর্তমান ক্যাটালগ / সিরিজের বিবরণ
  API-->>Adapter: এখন চালানো যায় এমন আইটেম
  Adapter-->>Library: মেমোরিতে URL, বর্তমান অ্যাকাউন্টের মালিকানাধীন
```

প্রদানকারীকে ক্লায়েন্টের অনুরোধ অনুমোদন করতে হবে (CORS বা কনফিগার করা নেটিভ ট্রান্সপোর্ট), এবং ডিভাইসকে ফেরত আসা মিডিয়া সমর্থন করতে হবে। এটি অফলাইন ক্যাটালগ, অ্যাকাউন্টের মধ্যে মাইগ্রেশন, DRM এড়ানোর উপায় বা নতুন ট্রান্সকোডার নয়। ক্যাটালগ হালনাগাদ রাখতে নির্বাচনের সময় একটি অনুরোধ লাগে। বিদ্যমান স্থানীয়কৃত লাইব্রেরি ত্রুটির মাধ্যমে সমস্যা জানানো হয়; অনুপলব্ধ ফলাফল প্লেব্যাক শুরু করে না।

প্রয়োজনমতো মূল বিভাগ লোড, এনকোড করা শংসাপত্র, গোপন তথ্যবিহীন সংরক্ষিত অনুরোধ, সরানো আইটেম ও উৎস বাতিলের জন্য `node tests/test_xtream_media.cjs` চালান; প্রদানকারীর প্রকৃত জীবনচক্রের জন্য `node tests/test_provider_drivers.cjs` চালান।

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
