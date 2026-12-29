# Cross-site scripting (XSS)

[English](README.md) | **Tiếng Việt** · [Trang chính](../../README.vi.md) · [Tất cả báo cáo](../../summary.vi.md)

## XSS-01 · DOM XSS trong chức năng theo dõi từ khóa tìm kiếm

Chức năng theo dõi tìm kiếm ghép từ khóa từ `location.search` vào chuỗi HTML rồi chuyển cho `document.write()`. Hai ảnh trong Chrome DevTools cho thấy cấu trúc DOM thay đổi và trình duyệt thực thi JavaScript. Báo cáo giải thích vì sao chỉ dựa vào HTTP status thì chưa thể xác nhận việc thực thi.

[Báo cáo kỹ thuật](01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md) · [Tóm tắt](01-dom-xss-in-document-write-sink-using-source-location-search/summary.vi.md) · [Bằng chứng](01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

[Xem phân tích trong Chrome DevTools](01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng)
