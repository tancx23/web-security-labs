# Dịch vụ tải ảnh sản phẩm làm lộ thông tin tài khoản Linux

[English](README.en.md) | **Tiếng Việt**

[Trang chính](../../../README.vi.md) · [Path Traversal](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

**Tóm tắt · PortSwigger Web Security Academy · Lab 01**

Chức năng tải ảnh sản phẩm trong lab đã trả về các bản ghi tài khoản Linux. Cả ảnh hợp lệ và tệp hệ thống đều có mã HTTP `200 OK` và kiểu nội dung `image/jpeg`. Tôi xác định sự khác biệt khi đối chiếu phần thân phản hồi trong Burp Suite.

## Tác động

Dữ liệu bị lộ gồm tên tài khoản, mã người dùng và nhóm, thư mục cá nhân và shell đăng nhập. Bốn ảnh chụp chưa cho thấy mật khẩu dạng rõ bị lộ hoặc dữ liệu trên máy chủ bị thay đổi.

## Khuyến nghị khắc phục

Giới hạn quyền đọc của dịch vụ trong danh mục ảnh sản phẩm. Khi nghiệm thu, cần xác nhận ứng dụng từ chối tài nguyên ngoài phạm vi trước khi đọc tệp và vẫn hiển thị đúng ảnh cho sản phẩm hợp lệ.

## Khuyến nghị giám sát

Ghi loại tài nguyên và kết quả kiểm tra quyền theo mã yêu cầu. SOC có thể dùng các trường này để phân biệt ảnh thu nhỏ hợp lệ với sự cố trả nhầm tệp mà không phải lưu toàn bộ nội dung phản hồi.

**Trạng thái** · Đã xác nhận lộ dữ liệu trong môi trường lab. Chưa xác minh kết quả khắc phục.

[Đối chiếu bốn ảnh Burp Suite](README.vi.md#bằng-chứng) · [Tiêu chí nghiệm thu](README.vi.md#khắc-phục-và-nghiệm-thu) · [Phân tích SOC](README.vi.md#phân-tích-soc)
