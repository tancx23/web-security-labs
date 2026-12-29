# AUTH-01 · Lộ tên đăng nhập qua phản hồi khác nhau

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Authentication](../README.md)

## Phát hiện

Endpoint `POST /login` trả về thông báo lỗi khác nhau tùy theo việc tên đăng nhập có tồn tại hay không: `Invalid username` cho tài khoản không tồn tại và `Incorrect password` cho tài khoản hợp lệ `ao`, kèm chênh lệch độ dài phản hồi 2 byte (3352 so với 3354 byte).

## Tác động

Kết hợp với việc thiếu giới hạn tần suất (rate limiting), kẻ tấn công đã dò ra tên đăng nhập hợp lệ `ao` và dò mật khẩu thành công (`abc123`), nhận `HTTP/2 302 Found` cùng cookie `session` hợp lệ và truy cập trang `/my-account?id=ao`.

## Ưu tiên khắc phục

Trả về cùng một thông báo lỗi chung và giữ nguyên cấu trúc phản hồi cho cả hai trường hợp sai username hoặc sai password. Áp dụng rate limiting và khóa tạm thời theo cả tài khoản lẫn địa chỉ IP, đồng thời thực hiện dummy hash check khi tài khoản không tồn tại.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
