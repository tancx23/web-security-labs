# PT-03 · Chức năng tải ảnh làm lộ thông tin tài khoản Linux

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

## Tóm tắt

Trong bài lab **Path Traversal** của PortSwigger, dịch vụ tải ảnh sản phẩm đã trả về nội dung tệp `/etc/passwd`. Cơ chế lọc tên tệp một lần chưa bảo đảm dịch vụ chỉ đọc tệp trong thư mục ảnh.

**Bằng chứng.** [Ảnh 3](evidence/PT-03-03-product-image.png) và [ảnh 6](evidence/PT-03-06-response.png) đều có mã `200 OK` và khai báo `image/jpeg`. Body phản hồi ở ảnh 3 chứa dữ liệu JPEG, còn ảnh 6 hiển thị bản ghi tài khoản Linux.

**Tác động.** Thông tin bị lộ gồm tên tài khoản, mã định danh, thư mục cá nhân và shell đăng nhập. Chưa có bằng chứng lộ mật khẩu dạng rõ hoặc thay đổi dữ liệu.

**Ưu tiên khắc phục.** Dùng danh mục ảnh do máy chủ quản lý và giới hạn quyền đọc của dịch vụ. Khi nghiệm thu, cần xác nhận dịch vụ vẫn trả đúng ảnh hợp lệ và từ chối tài nguyên ngoài phạm vi trước khi đọc.

**Giám sát.** Đối chiếu log truy cập với quyết định cấp quyền và kết quả đọc tệp của ứng dụng. Mã HTTP và kiểu nội dung riêng lẻ chưa đủ để xác định sự cố.

**Trạng thái** · Đã ghi nhận lộ dữ liệu trong lab. Chưa xác minh kết quả khắc phục.

[Bằng chứng](README.vi.md#bằng-chứng) · [Tiêu chí nghiệm thu](README.vi.md#khắc-phục-và-nghiệm-thu) · [Phân tích SOC](README.vi.md#phân-tích-soc)
