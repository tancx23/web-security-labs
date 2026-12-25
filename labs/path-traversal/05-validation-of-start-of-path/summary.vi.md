# PT-05 · Kiểm tra phần đầu đường dẫn chưa đủ để bảo vệ thư mục ảnh

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

## Tóm tắt

Ứng dụng kiểm tra phần đầu đường dẫn để giới hạn tệp được trả về. Dù vậy, chức năng tải ảnh sản phẩm đã gửi các bản ghi tài khoản Linux đến máy khách.

[Ảnh 1](evidence/PT-05-01-product-image.png) cho thấy dữ liệu ảnh JPEG bình thường. [Ảnh 2](evidence/PT-05-02-response.png) cho thấy dữ liệu từ `/etc/passwd` trong một phản hồi có cùng mã HTTP và kiểu nội dung. Bằng chứng xác nhận lộ tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập. Các bản ghi hiển thị không chứa mật khẩu dạng rõ.

**Ưu tiên khắc phục** là dùng mã ảnh do máy chủ quản lý và giới hạn quyền đọc của dịch vụ trong kho ảnh. Quyết định cấp quyền phải áp dụng cho đúng tệp được mở sau khi phân giải đường dẫn.

**Điều kiện nghiệm thu** gồm ảnh hợp lệ vẫn tải được, tệp ngoài phạm vi bị từ chối trước khi đọc và nhật ký cho phép đối chiếu tài nguyên đã duyệt với tài nguyên thực tế được gửi.

[Bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
