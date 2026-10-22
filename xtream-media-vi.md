<a id="xtream-movies-and-series"></a>

# Phim và phim bộ Xtream

<!-- language-navigation:start -->
<p dir="ltr">
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media" lang="en" dir="ltr">English</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ar" lang="ar" dir="rtl">العربية</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-bn" lang="bn" dir="ltr">বাংলা</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-cs" lang="cs" dir="ltr">Čeština</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-de" lang="de" dir="ltr">Deutsch</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-es" lang="es" dir="ltr">Español</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fa" lang="fa" dir="rtl">فارسی</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-fr" lang="fr" dir="ltr">Français</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-he" lang="he" dir="rtl">עברית</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-hi" lang="hi" dir="ltr">हिन्दी</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-id" lang="id" dir="ltr">Bahasa Indonesia</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-it" lang="it" dir="ltr">Italiano</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ja" lang="ja" dir="ltr">日本語</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-ko" lang="ko" dir="ltr">한국어</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-nl" lang="nl" dir="ltr">Nederlands</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pl" lang="pl" dir="ltr">Polski</a>
<br>
<a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-pt" lang="pt" dir="ltr">Português</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-RU" lang="ru" dir="ltr">Русский</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-th" lang="th" dir="ltr">ไทย</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-tr" lang="tr" dir="ltr">Türkçe</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-uk" lang="uk" dir="ltr">Українська</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-vi" lang="vi" dir="ltr">Tiếng Việt</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hans" lang="zh-Hans" dir="ltr">简体中文</a> · <a href="https://github.com/open-ott-play/ottplay-foss/wiki/xtream-media-zh-Hant" lang="zh-Hant" dir="ltr">繁體中文</a>
</p>
<!-- language-navigation:end -->

[Cải tiến](https://github.com/open-ott-play/ottplay-foss/wiki/roadmap-delivery-vi)

Cấu hình nhà cung cấp Xtream và tải danh mục truyền hình trực tiếp, sau đó mở Thư viện đa phương tiện. **Movies** và **Series** là các mục gốc riêng biệt được tải khi cần: mở thư viện không tải xuống cả hai danh mục. Mở một phim bộ sẽ tải chi tiết các tập. Bộ phân tích Xtream hiện có trong lõi dùng chung tạo danh tính và URL luồng; bộ chuyển tiếp cổ điển chỉ xử lý cách trình bày và vòng đời yêu cầu.

Mỗi lần chọn đều phân giải lại yêu cầu ổn định của nó theo tài khoản hiện tại. Mục đã lưu không chứa URL luồng có xác thực. Không thể khôi phục mục đã bị xóa từ hàng mà bộ chuyển tiếp từng phân giải. Thay thông tin đăng nhập/nhà cung cấp hoặc đóng ngữ cảnh sở hữu sẽ hủy công việc đang chờ; phản hồi cũ không thể điền vào màn hình tài khoản tiếp theo. Tên và hình ảnh do nhà cung cấp đưa ra vẫn là dữ liệu của họ.

```mermaid
sequenceDiagram
  actor Viewer as Người xem
  participant Library as Thư viện
  participant Adapter as Bộ chuyển tiếp
  participant API as API Xtream
  Viewer->>Library: Phim / Phim bộ
  Library->>Adapter: Tải mục gốc đã chọn
  Adapter->>API: Xác thực + danh mục đã chọn
  API-->>Library: Siêu dữ liệu mục ổn định
  Viewer->>Library: Phát mục / tập
  Library->>Adapter: Phân giải tham chiếu mục hiện tại
  Adapter->>API: Danh mục hiện tại / chi tiết phim bộ
  API-->>Adapter: Mục hiện có thể phát
  Adapter-->>Library: URL trong bộ nhớ, thuộc tài khoản hiện tại
```

Nhà cung cấp phải cho phép yêu cầu của máy khách (CORS hoặc cơ chế truyền tải gốc đã cấu hình), và thiết bị phải hỗ trợ nội dung trả về. Đây không phải danh mục ngoại tuyến, chuyển đổi giữa các tài khoản, cách vượt DRM hay bộ chuyển mã mới. Để giữ danh mục cập nhật, mỗi lần chọn cần một yêu cầu. Lỗi được báo qua thông báo lỗi thư viện đã bản địa hóa hiện có; kết quả không khả dụng sẽ không bắt đầu phát.

Chạy `node tests/test_xtream_media.cjs` để kiểm tra mục gốc tải khi cần, thông tin đăng nhập được mã hóa biểu diễn, yêu cầu lưu không chứa bí mật, mục đã xóa và hủy nguồn; chạy `node tests/test_provider_drivers.cjs` để kiểm tra vòng đời thực tế của nhà cung cấp.

---

Source revision: [f51bac7a](https://github.com/open-ott-play/ottplay-foss/tree/f51bac7ac2327d6cfab9e4c72a02f0d7e7311ff0). This documentation may describe changes awaiting release; use the matching build.
