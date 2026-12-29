# XSS-04 · DOM XSS trong chức năng tự cuộn đến bài viết

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## Phát hiện

Trang chủ ghép tiêu đề lấy từ URL vào jQuery selector. Trong bài lab, chức năng tự cuộn dẫn đến thực thi JavaScript và mở cửa sổ xem trước khi in của Firefox.

## Tác động

Mã chạy trong trang có thể đọc hoặc thay đổi nội dung mà người dùng đang xem. Trình duyệt xử lý fragment tại máy người dùng nên SOC cần dữ liệu phía trình duyệt để đối chiếu sự kiện.

## Ưu tiên khắc phục

1. Dùng selector cố định và so sánh tiêu đề dưới dạng văn bản.
2. Kiểm tra tiêu đề có ký tự đặc biệt, fragment rỗng và trường hợp không tìm thấy bài viết.
3. Đối chiếu sự kiện điều hướng và in trên cùng lượt mở trang khi có cảnh báo.

[Xem năm ảnh bằng chứng](README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
