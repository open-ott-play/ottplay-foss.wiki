<a id="xtream-movies-and-series"></a>

# Xtreamの映画とシリーズ

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[改善点](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-ja)

Xtreamプロバイダーを設定してライブカタログを読み込み、メディアライブラリを開きます。**Movies** と **Series** は、それぞれ必要になるまで読み込まれない独立したルートです。ライブラリを開いただけでは両方のカタログをダウンロードしません。シリーズを開くとエピソードの詳細を読み込みます。共有コアにある既存のXtreamパーサーが識別子とストリームURLを作成し、従来のアダプターは表示とリクエストのライフサイクルだけを扱います。

選択するたびに、安定したリクエストを現在のアカウントに対して再解決します。保存する項目には認証済みストリームURLを含めません。削除済みの項目を、アダプターが以前に解決した行から復活させることはできません。認証情報／プロバイダーを置き換えるか、所有コンテキストを閉じると、未完了の処理を取り消します。古い応答が次のアカウントの画面を埋めることはありません。プロバイダーが提供する名前や画像は、引き続きプロバイダーのデータです。

```mermaid
sequenceDiagram
  actor Viewer as 視聴者
  participant Library as ライブラリ
  participant Adapter as アダプター
  participant API as Xtream API
  Viewer->>Library: 映画 / シリーズ
  Library->>Adapter: 選択したルートを読み込む
  Adapter->>API: 認証 + 選択したカタログ
  API-->>Library: 安定した項目メタデータ
  Viewer->>Library: 項目 / エピソードを再生
  Library->>Adapter: 現在の項目参照を解決
  Adapter->>API: 現在のカタログ / シリーズ詳細
  API-->>Adapter: 現在再生可能な項目
  Adapter-->>Library: メモリ内のURL、現在のアカウントが所有
```

プロバイダーがクライアントのリクエストを許可していること（CORSまたは設定済みのネイティブ転送方式）、およびデバイスが返されたメディアを扱えることが必要です。これはオフラインカタログ、アカウント間の移行、DRM回避、新しいトランスコーダーではありません。カタログを最新に保つため、選択時にリクエストを1回行います。エラーは既存のローカライズ済みライブラリエラーで通知し、利用できない結果では再生を開始しません。

必要時に読み込むルート、エンコードされた認証情報、秘密情報のない保存リクエスト、削除済み項目、ソースの取り消しは `node tests/test_xtream_media.cjs` で、実際のプロバイダーライフサイクルは `node tests/test_provider_drivers.cjs` で確認します。

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
