<a id="xtream-movies-and-series"></a>

# Xtream 電影與影集

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[改進](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hant)

設定 Xtream 供應商並載入其直播目錄，然後開啟媒體庫。**Movies** 和 **Series** 是兩個按需載入的獨立根節點：開啟媒體庫不會同時下載兩個目錄。開啟影集時才會載入各集詳細資料。共用核心中現有的 Xtream 剖析器負責產生身分識別與串流 URL；傳統配接器只負責呈現及請求生命週期。

每次選取都會針對目前帳戶重新解析其穩定的請求。儲存的項目不包含已驗證的串流 URL。已刪除的項目無法從配接器之前解析過的列中還原。更換憑證／供應商或關閉所屬內容環境，會取消尚未完成的工作；過時回應無法填入下一個帳戶的畫面。供應商提供的名稱與圖片仍屬於供應商資料。

```mermaid
sequenceDiagram
  actor Viewer as 觀眾
  participant Library as 媒體庫
  participant Adapter as 配接器
  participant API as Xtream API
  Viewer->>Library: 電影 / 影集
  Library->>Adapter: 載入選取的根節點
  Adapter->>API: 驗證 + 選取的目錄
  API-->>Library: 穩定的項目中繼資料
  Viewer->>Library: 播放項目 / 單集
  Library->>Adapter: 解析目前項目參照
  Adapter->>API: 目前目錄 / 影集詳細資料
  API-->>Adapter: 目前可播放的項目
  Adapter-->>Library: URL 位於記憶體中，屬於目前帳戶
```

供應商必須允許用戶端請求（透過 CORS 或已設定的原生傳輸），裝置也必須支援傳回的媒體。這不是離線目錄、跨帳戶移轉、DRM 繞過方式或新的轉碼器。為維持目錄的即時性，選取時需要發出一次請求。錯誤透過現有的本地化媒體庫錯誤訊息回報；無法使用的結果不會開始播放。

執行 `node tests/test_xtream_media.cjs`，檢查按需根節點、編碼後的憑證、不含秘密資訊的已儲存請求、已刪除項目及來源取消；執行 `node tests/test_provider_drivers.cjs`，檢查實際的供應商生命週期。

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
