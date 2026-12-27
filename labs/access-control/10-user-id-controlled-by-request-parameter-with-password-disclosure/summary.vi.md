# AC-10 · Lộ mật khẩu quản trị qua trang My Account

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Access Control](../README.md)

## Phát hiện

Trong phiên của `wiener`, máy chủ trả về **mật khẩu hiện tại của `administrator`** trong HTML của trang My Account. Trình duyệt hiển thị các dấu chấm trong ô Password, nhưng mật khẩu đã được gửi về máy khách ở dạng rõ.

## Tác động

Lab xác nhận tài khoản `carlos` đã bị xóa. Các ảnh thể hiện giao diện quản trị và kết quả thao tác. Chưa có bằng chứng cho thấy tài khoản `wiener` được gán vai trò quản trị vĩnh viễn.

## Ưu tiên khắc phục

Kiểm tra chủ sở hữu hoặc quyền được cấp trước khi tạo response. Từ chối truy cập trái phép và không trả về dữ liệu hồ sơ. Để trống các trường mật khẩu. Xác thực lại người dùng trước khi chấp nhận thay đổi mật khẩu.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
