# PT-02 · Dịch vụ tải ảnh làm lộ dữ liệu tài khoản hệ thống

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

## Tóm tắt

Dịch vụ tải ảnh trong bài thực hành PortSwigger đã trả về các bản ghi tài khoản Linux. Một phản hồi báo lỗi tệp. Phản hồi còn lại làm lộ dữ liệu dù có cùng mã HTTP và kiểu nội dung với ảnh sản phẩm hợp lệ từ lần thực hành trước. Tôi xác nhận sự cố dựa vào phần thân phản hồi.

**Tác động.** Thông tin bị lộ gồm tên tài khoản, mã định danh, thư mục cá nhân và shell đăng nhập. Chưa có bằng chứng lộ mật khẩu, chỉnh sửa tệp hoặc thực thi lệnh.

**Ưu tiên khắc phục.** Giới hạn dịch vụ trong danh mục ảnh do máy chủ quản lý. Khi nghiệm thu, cần xác nhận ứng dụng kiểm tra tài nguyên thực tế trước khi đọc tệp và vẫn hiển thị đúng ảnh sản phẩm.

**Giám sát.** Ghi loại tài nguyên và quyết định cấp quyền theo mã yêu cầu để SOC phân biệt lỗi thiếu ảnh, truy cập bị chặn và sự cố lộ dữ liệu mà không cần lưu toàn bộ phản hồi.

**Trạng thái** · Đã xác nhận lộ dữ liệu trong lab. Chưa xác minh kết quả khắc phục.

[Đối chiếu ba ảnh Burp Suite](README.vi.md#bằng-chứng) · [Tiêu chí nghiệm thu](README.vi.md#khắc-phục-và-nghiệm-thu) · [Phân tích SOC](README.vi.md#phân-tích-soc)
