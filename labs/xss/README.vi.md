# Cross-site scripting (XSS)

[English](README.md) | **Tiếng Việt** · [Trang chính](../../README.vi.md) · [Tất cả báo cáo](../../summary.vi.md)

## XSS-05 · Reflected XSS trong thuộc tính HTML khi ứng dụng đã mã hóa dấu `<` và `>`

Trang blog hiển thị từ khóa ở cả tiêu đề kết quả và ô tìm kiếm. Hai ảnh Firefox DevTools cho thấy thuộc tính của ô tìm kiếm thay đổi và trình duyệt thực thi JavaScript khi con trỏ đi vào ô.

[Báo cáo kỹ thuật](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.vi.md) · [Tóm tắt](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/summary.vi.md) · [Bằng chứng](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/evidence/) · [SPL](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/spl/search-attribute-review.spl) · [KQL](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/kql/search-attribute-review.kql)

[Xem phân tích trong Firefox DevTools](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)

## XSS-04 · DOM XSS trong jQuery selector khi xử lý sự kiện `hashchange`

Trang chủ dùng URL fragment để cuộn đến bài viết. Báo cáo phân tích cách jQuery xử lý tiêu đề, kết quả trên Firefox và lý do SOC cần thêm dữ liệu trình duyệt để xác minh sự kiện.

[Báo cáo kỹ thuật](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.vi.md) · [Tóm tắt](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/summary.vi.md) · [Bằng chứng](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/evidence/) · [SPL](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/spl/fragment-print-review.spl) · [KQL](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/kql/fragment-print-review.kql)

[Xem phân tích trong Firefox DevTools](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)

## XSS-03 · DOM XSS trong thuộc tính `href` của liên kết Back

Liên kết **Back** trên trang **Submit feedback** nhận đích từ tham số `returnPath`. Báo cáo đối chiếu địa chỉ xem trước với thuộc tính `href` trong DOM và phân tích rủi ro khi ứng dụng không kiểm tra giao thức của URL.

[Báo cáo kỹ thuật](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.vi.md) · [Tóm tắt](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/summary.vi.md) · [Bằng chứng](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/evidence/) · [SPL](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/spl/return-path-review.spl) · [KQL](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/kql/return-path-review.kql)

[Xem phân tích trong Chrome DevTools](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)

## XSS-02 · DOM XSS khi hiển thị từ khóa bằng `innerHTML`

Trong tiêu đề kết quả, từ khóa tìm kiếm trở thành một phần tử HTML. Hai ảnh từ Firefox cho thấy sự khác biệt giữa thay đổi cấu trúc DOM và thực thi JavaScript. Báo cáo đề xuất dùng `textContent` để hiển thị nguyên văn từ khóa.

[Báo cáo kỹ thuật](02-dom-xss-in-innerhtml-sink-using-source-location-search/README.vi.md) · [Tóm tắt](02-dom-xss-in-innerhtml-sink-using-source-location-search/summary.vi.md) · [Bằng chứng](02-dom-xss-in-innerhtml-sink-using-source-location-search/evidence/) · [SPL](02-dom-xss-in-innerhtml-sink-using-source-location-search/spl/search-review.spl) · [KQL](02-dom-xss-in-innerhtml-sink-using-source-location-search/kql/search-review.kql)

[Xem phân tích trong Firefox DevTools](02-dom-xss-in-innerhtml-sink-using-source-location-search/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)

## XSS-01 · DOM XSS trong chức năng theo dõi từ khóa tìm kiếm

Chức năng theo dõi tìm kiếm ghép từ khóa từ `location.search` vào chuỗi HTML rồi chuyển cho `document.write()`. Hai ảnh trong Chrome DevTools cho thấy cấu trúc DOM thay đổi và trình duyệt thực thi JavaScript. Báo cáo giải thích vì sao chỉ dựa vào HTTP status thì chưa thể xác nhận việc thực thi.

[Báo cáo kỹ thuật](01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md) · [Tóm tắt](01-dom-xss-in-document-write-sink-using-source-location-search/summary.vi.md) · [Bằng chứng](01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

[Xem phân tích trong Chrome DevTools](01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)
