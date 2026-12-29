# XSS-02 · DOM XSS trong tiêu đề kết quả tìm kiếm

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## Phát hiện

Trang blog xử lý từ khóa như HTML. Ảnh đầu ghi nhận chữ `travel` trở thành tiêu đề riêng. Ảnh sau cho thấy phần tử mới tại cùng vị trí và hộp thoại JavaScript của trình duyệt.

## Tác động

JavaScript đã chạy trong trang lab và có thể thay đổi nội dung hoặc đọc dữ liệu mà script trên trang được phép truy cập. Chưa có bằng chứng về việc lưu trữ từ khóa hay thất thoát dữ liệu.

## Ưu tiên khắc phục

1. Dùng `textContent` để hiển thị từ khóa.
2. Xác minh từ khóa hiển thị nguyên văn và không tạo phần tử con.
3. Đối chiếu request nghi vấn với bằng chứng trên trình duyệt trước khi kết luận JavaScript đã thực thi.

[Xem hai ảnh bằng chứng](README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
