<a id="xtream-movies-and-series"></a>

# Xtream फ़िल्में और सीरीज़

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[सुधार](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-hi)

Xtream प्रदाता कॉन्फ़िगर करें और उसका लाइव कैटलॉग लोड करें, फिर मीडिया लाइब्रेरी खोलें। **Movies** और **Series** अलग-अलग रूट हैं जो ज़रूरत पर लोड होते हैं: लाइब्रेरी खोलने से दोनों कैटलॉग डाउनलोड नहीं होते। कोई सीरीज़ खोलने पर उसके एपिसोड का विवरण लोड होता है। साझा कोर का मौजूदा Xtream पार्सर पहचान और स्ट्रीम URL बनाता है; क्लासिक अडैप्टर केवल प्रस्तुति और अनुरोध के जीवनकाल को संभालता है।

हर चयन अपना स्थिर अनुरोध वर्तमान खाते के संदर्भ में फिर से हल करता है। सहेजे गए आइटम में प्रमाणीकृत स्ट्रीम URL नहीं होता। हटाया गया आइटम अडैप्टर की पहले हल की गई पंक्ति से वापस नहीं लाया जा सकता। क्रेडेंशियल/प्रदाता बदलने या स्वामी संदर्भ बंद करने से लंबित काम रद्द होता है; पुराने उत्तर अगले खाते की स्क्रीन नहीं भर सकते। प्रदाता के दिए नाम और चित्र प्रदाता का ही डेटा रहते हैं।

```mermaid
sequenceDiagram
  actor Viewer as दर्शक
  participant Library as लाइब्रेरी
  participant Adapter as अडैप्टर
  participant API as Xtream API
  Viewer->>Library: फ़िल्में / सीरीज़
  Library->>Adapter: चुना गया रूट लोड करें
  Adapter->>API: प्रमाणीकरण + चुना कैटलॉग
  API-->>Library: स्थिर आइटम मेटाडेटा
  Viewer->>Library: आइटम / एपिसोड चलाएँ
  Library->>Adapter: वर्तमान आइटम संदर्भ हल करें
  Adapter->>API: वर्तमान कैटलॉग / सीरीज़ विवरण
  API-->>Adapter: अभी चलाया जा सकने वाला आइटम
  Adapter-->>Library: मेमोरी में URL, वर्तमान खाते का स्वामित्व
```

प्रदाता को क्लाइंट के अनुरोधों की अनुमति देनी चाहिए (CORS या कॉन्फ़िगर किया गया नेटिव ट्रांसपोर्ट), और डिवाइस को लौटाए गए मीडिया का समर्थन करना चाहिए। यह ऑफ़लाइन कैटलॉग, खातों के बीच माइग्रेशन, DRM को दरकिनार करने का तरीका या नया ट्रांसकोडर नहीं है। कैटलॉग को ताज़ा रखने के लिए चयन पर एक अनुरोध करना पड़ता है। त्रुटियाँ लाइब्रेरी के मौजूदा स्थानीयकृत त्रुटि संदेश से बताई जाती हैं; अनुपलब्ध परिणाम प्लेबैक शुरू नहीं करते।

ज़रूरत पर लोड होने वाले रूट, एनकोड किए गए क्रेडेंशियल, रहस्यों से मुक्त सहेजे गए अनुरोध, हटाए गए आइटम और स्रोत रद्द करने के लिए `node tests/test_xtream_media.cjs` चलाएँ; प्रदाता के वास्तविक जीवनचक्र के लिए `node tests/test_provider_drivers.cjs` चलाएँ।

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
