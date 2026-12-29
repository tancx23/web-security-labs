# AUTH-03 · Lỗi logic đặt lại mật khẩu (Password reset broken logic)

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Authentication](../README.md)

## Phát hiện

Endpoint `POST /forgot-password` vẫn chấp nhận giá trị rỗng cho `temp-forgot-password-token` ở cả query string lẫn body, trả về `HTTP/2 302 Found` và đổi mật khẩu cho bất kỳ tài khoản nào được chỉ định qua tham số `username`.

## Tác động

Kẻ tấn công đặt lại mật khẩu của `carlos` thành `11111` mà không cần token của nạn nhân, đăng nhập thành công và truy cập `/my-account?id=carlos`, dẫn tới chiếm toàn bộ tài khoản.

## Ưu tiên khắc phục

Kiểm tra `temp-forgot-password-token` phía máy chủ theo cơ chế dùng một lần, có TTL và gắn chặt với đúng tài khoản. Không tin tưởng tham số `username` do client gửi khi đặt lại mật khẩu, đồng thời thu hồi các phiên cũ sau khi đổi mật khẩu.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
