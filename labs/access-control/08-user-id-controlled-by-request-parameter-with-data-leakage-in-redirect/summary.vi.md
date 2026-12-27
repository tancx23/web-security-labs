# AC-08 · API key bị lộ khi chuyển về trang chủ

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Access Control](../README.md)

## Phát hiện

Ứng dụng chuyển người dùng về trang chủ nhưng vẫn gửi API key của tài khoản khác trong response chuyển hướng. Hai response trong Burp Suite có cùng phiên đăng nhập nhưng chứa dữ liệu của hai chủ tài khoản khác nhau.

## Ảnh hưởng

Phiên đăng nhập của `wiener` nhận được khóa của `carlos`. Chưa có thông tin xác nhận khóa đã được sử dụng, tài khoản bị chiếm quyền hoặc hồ sơ bị thay đổi.

## Ưu tiên xử lý

Kiểm tra quyền trước khi tạo nội dung hồ sơ. Loại bỏ các trường riêng khỏi mọi response từ chối và chuyển hướng. Với khóa thực tế đã bị lộ, thu hồi, cấp lại và kiểm tra lịch sử sử dụng.

**Nghiệm thu** · Xác nhận từng response gửi đến người dùng không có quyền đều không chứa thông tin riêng của tài khoản khác.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
