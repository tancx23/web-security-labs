# XSS-05 · Reflected XSS trong ô tìm kiếm của blog

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Danh mục XSS](../README.vi.md) · [Trang chính](../../../README.vi.md)

## Phát hiện

Trang blog hiển thị từ khóa ở hai vị trí. Tại ô tìm kiếm, Firefox diễn giải một phần từ khóa thành thuộc tính xử lý sự kiện. Trình duyệt thực thi JavaScript khi con trỏ đi vào ô.

## Tác động

Mã chạy trong trang có thể thay đổi nội dung người dùng nhìn thấy hoặc đọc thông tin mà trang cho phép truy cập. Bài lab xác nhận thực thi JavaScript sau tương tác. 

## Ưu tiên khắc phục

1. Mã hóa từ khóa theo ngữ cảnh thuộc tính HTML ở ô tìm kiếm và văn bản HTML ở tiêu đề.
2. Kiểm tra từ khóa chứa dấu nháy, ký tự `&` và hai dấu `<`, `>` để bảo đảm nội dung hiển thị nguyên vẹn và không phát sinh thuộc tính mới.
3. Đối chiếu thuộc tính bất thường với bằng chứng phía trình duyệt và phiên bản ứng dụng đang triển khai.

[Xem hai ảnh bằng chứng](README.vi.md#3-phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
