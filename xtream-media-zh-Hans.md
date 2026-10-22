<a id="xtream-movies-and-series"></a>

# Xtream 电影与剧集

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[改进](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-zh-Hans)

配置 Xtream 提供商并加载其直播目录，然后打开媒体库。**Movies** 和 **Series** 是两个按需加载的独立根节点：打开媒体库不会同时下载两个目录。打开剧集时才会加载分集详情。共享核心中现有的 Xtream 解析器负责生成身份标识和流 URL；经典适配器只负责呈现与请求生命周期。

每次选择都会针对当前账户重新解析其稳定的请求。保存的条目不包含已认证的流 URL。已删除的条目不能从适配器之前解析过的行中恢复。替换凭据／提供商或关闭所属上下文会取消未完成的工作；过时响应不能填入下一个账户的界面。提供商给出的名称和图片仍属于提供商数据。

```mermaid
sequenceDiagram
  actor Viewer as 观众
  participant Library as 媒体库
  participant Adapter as 适配器
  participant API as Xtream API
  Viewer->>Library: 电影 / 剧集
  Library->>Adapter: 加载选定根节点
  Adapter->>API: 认证 + 选定目录
  API-->>Library: 稳定的条目元数据
  Viewer->>Library: 播放条目 / 分集
  Library->>Adapter: 解析当前条目引用
  Adapter->>API: 当前目录 / 剧集详情
  API-->>Adapter: 当前可播放条目
  Adapter-->>Library: URL 位于内存中，属于当前账户
```

提供商必须允许客户端请求（通过 CORS 或已配置的原生传输），设备也必须支持返回的媒体。这不是离线目录、跨账户迁移、DRM 绕过方案或新的转码器。为保持目录新鲜度，选择时需要发出一次请求。错误通过现有的本地化媒体库错误消息报告；不可用的结果不会开始播放。

运行 `node tests/test_xtream_media.cjs` 检查按需根节点、编码后的凭据、不含秘密信息的已保存请求、已删除条目和来源取消；运行 `node tests/test_provider_drivers.cjs` 检查实际的提供商生命周期。

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
