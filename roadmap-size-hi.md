<a id="measured-javascript-cost"></a>

# JavaScript की मापी गई लागत

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-size-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[सुविधा मार्गदर्शिका](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-hi) · [मूल साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-size-20261015.json)

![एक ही टूलचेन से पूरे प्लेयर JavaScript की तुलना](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/roadmap-size.svg)

यह पृष्ठ नीचे दिए स्रोत स्नैपशॉट के JavaScript माप सुरक्षित रखता है। ये वर्तमान रिविज़न, इंस्टॉलेशन पैकेज या नेटवर्क ट्रैफ़िक को नहीं मापते।

शुरुआती तुलना में मुख्य एंट्री और सभी वैकल्पिक प्रदाता परिवार मिलकर **31 128 असंपीड़ित बाइट / 9 759 gzip बाइट**, लगभग **3.23% / 3.20%**, बढ़े। यह सुविधाओं की लागत में वृद्धि है, आकार या निष्पादन गति में सुधार का दावा नहीं। Xtream अभी भी ज़रूरत पर लोड होता है; उसे एंट्री से बाहर करने पर वह कुल से नहीं हटता।

माप साफ़ स्रोत आर्काइव `bbf9ca7b` और `cae971da` की तुलना करता है, दोनों संस्करण 1.1.55, और Node 26.8.2, TypeScript 5.9.3, Terser 5.51.2 तथा zlib 1.2.12 इस्तेमाल करता है। इसमें प्रोडक्शन ES5 असेंबलर, ऑप्टिमाइज़र, नाम नीति और सही साफ़-स्रोत पहचान प्रयोग होती है। हर निकले हुए एसेट पर gzip स्तर 9 अलग से लगाया जाता है।

- वेब एंट्री: 848 092 / 262 392 → 874 926 / 270 321 असंपीड़ित/gzip बाइट।
- वेब एंट्री + सभी प्रदाता: 964 459 / 305 344 → 995 587 / 315 103।
- नेटिव एंट्री: 848 050 / 262 460 → 874 884 / 270 372।
- नेटिव एंट्री + सभी प्रदाता: 964 417 / 305 412 → 995 545 / 315 154।
- वैकल्पिक M3U में 184 असंपीड़ित / 82 gzip बाइट बढ़ते हैं; नया Xtream 4 110 / 1 748 है। बाकी छह वैकल्पिक परिवार बाइट-दर-बाइट समान हैं।

क्लिप को here.now पर ले जाने से पहले, उसका URL रूट से शुरू होने वाले स्थानीय पथ में बदलने पर इस ऐतिहासिक क्रम में एक असंपीड़ित JavaScript बाइट बढ़ा। यह बाद के होस्ट किए URL का माप नहीं है। सीमित HLS पार्स-पुनःप्रयास सुधार उसी स्नैपशॉट की अलग तुलना में 37 असंपीड़ित / 36 gzip बाइट जोड़ता है ([साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/parse-recovery-size-20261015.json))। नेटिव Auto हैंडऑफ़ स्वामित्व सुधार 101 असंपीड़ित / 39 gzip बाइट और जोड़ता है ([साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/auto-recovery-size-20261015.json))। अभिगम्यता रिग्रेशन सुधारों से पहले परिणामी कुल 995 726 असंपीड़ित बाइट है; अंतिम कमिट में बिल्ड पहचान और gzip बाइट बदल सकते हैं। ठीक उसी वितरित रिविज़न के लिए अंतिम `build/reports/classic-bundle.json` और `npm run check:size` ही निर्णायक हैं। बाद का साफ़ बिल्ड `652726f8`, जिसमें पॉइंटर/संवाद फ़ोकस सुधार हैं, पूरे वेब प्लेयर के लिए **995 858 असंपीड़ित / 315 207 gzip बाइट** मापता है ([अंतिम आर्टिफ़ैक्ट साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/roadmap-final-size-20261015.json))। उसकी एंट्री 875 197 / 270 425 है; नेटिव कुल 995 816 / 315 259 हैं। उस स्नैपशॉट की सीमाओं ने नेटिव/Node/रिलीज़ प्रत्यय की पिछली गुंजाइश रखी: एंट्री के लिए 875 300 असंपीड़ित / 271 600 gzip; एंट्री + प्रदाताओं के लिए 996 100 / 316 400।

<a id="post-beta-integration"></a>

## बीटा के बाद एकीकरण

![beta.4 एकीकरण के बाद पूरा JavaScript](https://raw.githubusercontent.com/wiki/open-ott-play/ottplay-foss/assets/post-beta-size.svg)

बाद की तुलना beta.4 स्रोत `39287792` को runtime `9663b681` के सामने पुनरुत्पादित करती है, जिसमें Plex एकीकरण और क्षतिग्रस्त सेटिंग रिकवरी शामिल हैं, उन्हीं Node 26.8.2, Rollup 4.64.5 और Terser 5.51.2 के साथ:

- वेब एंट्री: 848 315 / 262 443 → 879 533 / 271 761 असंपीड़ित/gzip बाइट।
- वेब एंट्री + सभी प्रदाता: 964 876 / 305 452 → 1 000 388 / 316 600।
- नेटिव एंट्री + सभी प्रदाता: 964 834 / 305 520 → 1 000 346 / 316 654।
- पूरे वेब पेलोड की वृद्धि: **35 512 / 11 148 बाइट (3.68% / 3.65%)**।

बेसलाइन सात प्रदाता परिवार गिनती है; एकीकरण आठ, जिनमें ज़रूरत पर लोड होने वाला Xtream है। उस स्नैपशॉट की एंट्री सीमाएँ 879 900 / 273 000 थीं; कुल सीमाएँ 1 000 800 / 317 800 थीं, नेटिव, Node और रिलीज़ पहचान के लिए जगह रखते हुए। दोनों स्थानीय प्रोडक्शन बिल्ड पाँच ट्रैक किए runtime फ़ाइलों को दोबारा बनाते हैं और साफ़ स्रोत रिविज़न का दावा छोड़ देते हैं। ये स्थानीय रूप से पुनरुत्पादित आर्टिफ़ैक्ट हैं, प्रकाशित बीटा बाइनरी नहीं। टूल संस्करण, हैश और यह सीमा [बेसलाइन साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-baseline-size-20261015.json) तथा [एकीकरण साक्ष्य](https://github.com/open-ott-play/ottplay-foss/blob/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0/docs/evidence/post-beta-candidate-size-20261015.json) में दर्ज हैं। [कार्यान्वयन रिपोर्ट](https://github.com/open-ott-play/ottplay-foss/wiki/implementation-report-hi#post-beta-integration-and-review) सुधार और सत्यापन समझाती है।

**दायरा:** इन JavaScript कुलों में बाहरी मीडिया इंजन, भाषा शब्दकोश, CSS, चित्र और वीडियो शामिल नहीं हैं। पुराने प्लेयर पैकेज में **464 652-बाइट की A/V क्लिप** भी थी, जो ऊपर के कुलों से बाहर है। उसकी वर्तमान डिलीवरी इन मापों से अलग है:

- **रिपॉज़िटरी:** पुनरुत्पादकता के लिए `diagnostics/av-v1.mp4` अपने जनरेटर और सत्यापक के साथ बना रहता है। स्रोत फ़ाइल रखने का अर्थ उसे पैकेज में शामिल करना नहीं है।
- **पैकेज:** Web/OTTPlay Server, Tauri, Capacitor और Docker क्लिप को शामिल नहीं करते। इससे 464 652 असंपीड़ित मीडिया-एसेट बाइट हटते हैं; यह संपीड़ित इंस्टॉलर में मापी गई 464 652-बाइट कमी नहीं है। आर्काइव फ़ॉर्मैट और अन्य बिल्ड बदलाव उस आकार को प्रभावित करते हैं।
- **नेटवर्क:** प्लेयर क्लिप here.now से तभी लाता है जब उपयोगकर्ता [A/V जाँच](https://github.com/open-ott-play/ottplay-foss/wiki/audio-video-check-hi) शुरू करता है। जाँच को इंटरनेट चाहिए; शुरुआती प्लेबैक के लिए क्लिप नहीं लाई जाती।

ऊपर के ऐतिहासिक JavaScript माप नहीं बदलते। होस्ट किए URL का JavaScript या वर्तमान इंस्टॉलर पर प्रभाव मापने के लिए नई तुलना चाहिए। 88 स्थानीयकृत README रिपॉज़िटरी दस्तावेज़ हैं, प्लेयर पेलोड नहीं। इस बाइट तुलना से स्टार्टअप समय, फ़्रेम दर, मेमोरी या बड़े कैटलॉग के प्रदर्शन का दावा नहीं निकलता। इनके लिए लक्ष्य उपकरणों पर अलग माप आवश्यक हैं।

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
