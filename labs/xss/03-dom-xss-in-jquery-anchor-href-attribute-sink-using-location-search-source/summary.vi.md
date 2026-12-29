# XSS-03 · DOM XSS tại liên kết Back trên trang phản hồi

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## Phát hiện

Trang **Submit feedback** lấy đích của liên kết **Back** từ tham số `returnPath`. Cùng một liên kết có thể trỏ đến website bên ngoài hoặc chứa URL thực thi JavaScript.

## Tác động

Khi nhấp **Back**, người dùng có thể bị chuyển sang trang ngoài hoặc kích hoạt mã có khả năng đọc và sửa nội dung biểu mẫu.

## Ưu tiên khắc phục

1. Cố định đích của **Back** hoặc chỉ cho phép các đường dẫn nội bộ đã phê duyệt.
2. Kiểm tra đích thực tế sau khi toàn bộ JavaScript trên trang đã chạy.
3. Đối chiếu log truy cập với sự kiện điều hướng để xác minh hành động của người dùng.

[Xem bằng chứng](README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
