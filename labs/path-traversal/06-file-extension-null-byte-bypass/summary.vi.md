# PT-06 · Lộ dữ liệu tài khoản Linux dù ứng dụng kiểm tra đuôi tệp ảnh

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

## Tóm tắt

Chức năng tải ảnh sản phẩm đã gửi dữ liệu tài khoản Linux đến máy khách. [Ảnh 1](evidence/PT-06-01-product-image.png) và [ảnh 3](evidence/PT-06-03-response.png) có cùng mã HTTP và kiểu nội dung, nhưng chỉ ảnh 3 chứa bản ghi tài khoản. [Ảnh 2](evidence/PT-06-02-file-error.png) ghi nhận một yêu cầu khác chỉ trả về thông báo lỗi.

**Tác động.** Phản hồi làm lộ tên tài khoản, UID, GID, thư mục cá nhân và shell đăng nhập. Các bản ghi hiển thị không chứa mật khẩu dạng rõ hay giá trị băm mật khẩu.

**Ưu tiên khắc phục.** Dùng mã ảnh để tra cứu tài nguyên được phép, từ chối tên tệp có thể bị diễn giải theo nhiều cách trước khi truy cập kho lưu trữ và bảo đảm dịch vụ chỉ mở đúng tệp đã được cấp quyền.

**Tiêu chí nghiệm thu.** Ảnh hợp lệ vẫn tải được. Đầu vào không hợp lệ không làm phát sinh lượt đọc tệp. Nhật ký cho phép đối chiếu tài nguyên đã duyệt, tài nguyên thực tế được gửi và kết quả truyền.

[Bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
