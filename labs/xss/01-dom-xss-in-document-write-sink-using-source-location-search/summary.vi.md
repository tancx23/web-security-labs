# XSS-01 · DOM XSS trong chức năng theo dõi từ khóa tìm kiếm

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## Phát hiện

Chức năng theo dõi tìm kiếm đưa từ khóa vào chuỗi HTML dùng để tạo ảnh tracking. Hai ảnh chụp cho thấy sự khác biệt giữa lần tìm kiếm thông thường và lần trình duyệt tạo thêm phần tử trong DOM kèm hộp thoại JavaScript.

## Tác động

Trình duyệt đã thực thi JavaScript trong trang lab. Trên ứng dụng thực tế, mã chạy trong trang có thể thay đổi nội dung hoặc đọc dữ liệu mà script được phép truy cập. Chưa có bằng chứng về mất dữ liệu hoặc tài khoản bị xâm phạm.

## Ưu tiên khắc phục

1. Tạo ảnh tracking bằng API của DOM và lưu từ khóa dưới dạng giá trị tham số URL.
2. Kiểm tra khả năng giữ nguyên ký tự đặc biệt và xác nhận chức năng chỉ tạo đúng ảnh dự kiến.
3. Dùng log web để chọn request cần rà soát và bằng chứng trên trình duyệt để xác nhận thực thi.

[Xem hai ảnh bằng chứng](README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
