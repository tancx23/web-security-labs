# AC-09 · Lộ mật khẩu qua bản ghi Live Chat (IDOR)

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Access Control](../README.md)

## Phát hiện

Hai lần xuất nội dung Live Chat tạo ra `2.txt` và `3.txt`. Cùng phiên đó nhận được cả `1.txt`, bản ghi của người khác. Máy chủ không thực thi đúng quyền đọc trên từng bản ghi.

## Tác động

Tệp `1.txt` chứa mật khẩu của `carlos` ở dạng rõ. Trang My Account và trạng thái Solved xác nhận đăng nhập thành công vào tài khoản này trong lab.

## Ưu tiên khắc phục

Kiểm tra quyền đọc trước khi trả từng bản ghi. Vô hiệu hóa mật khẩu đã lộ và dùng quy trình đặt lại mật khẩu khi hỗ trợ người dùng. Xác nhận người không có quyền không nhận được nội dung hội thoại.

[Phân tích kỹ thuật](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
