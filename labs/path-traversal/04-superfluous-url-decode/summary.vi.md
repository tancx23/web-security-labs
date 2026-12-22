# PT-04 · Lộ dữ liệu tài khoản Linux qua chức năng tải ảnh sản phẩm

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

## Tóm tắt

Chức năng tải ảnh sản phẩm trong lab PortSwigger đã trả về các bản ghi tài khoản Linux từ tệp `/etc/passwd`. [Ảnh 3](evidence/PT-04-03-product-image.png) và [ảnh 7](evidence/PT-04-07-response.png) cùng hiển thị `200 OK` và `image/jpeg`. Body phản hồi ở ảnh 7 chứa văn bản mô tả tài khoản hệ thống. Đây là căn cứ xác nhận dữ liệu đã được gửi đến phía người dùng.

**Tác động.** Dữ liệu lộ gồm tên tài khoản, mã định danh, thư mục cá nhân và shell đăng nhập. Bằng chứng hiện có chưa cho thấy lộ mật khẩu hoặc tài khoản bị chiếm quyền.

**Ưu tiên khắc phục.** Chỉ phục vụ tệp từ danh mục ảnh được phép. Bảo đảm tài nguyên được kiểm tra quyền cũng chính là tài nguyên được mở sau khi xử lý URL. Rà soát và xóa các phản hồi sai khỏi bộ nhớ đệm.

**Điều kiện nghiệm thu.** Ảnh hợp lệ tiếp tục hiển thị bình thường. Tài nguyên ngoài phạm vi bị từ chối trước khi đọc và không được trả về từ bộ nhớ đệm. Nhật ký cho phép đối chiếu quyết định truy cập và kết quả truyền dữ liệu theo từng yêu cầu.

[Đối chiếu bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
