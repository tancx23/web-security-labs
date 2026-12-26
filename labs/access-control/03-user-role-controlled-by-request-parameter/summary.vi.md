# AC-03 · Vertical Privilege Escalation qua cookie

[English](README.en.md) | **Tiếng Việt** · [Access control](../README.md) · [Báo cáo đầy đủ](README.vi.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

Ứng dụng dựa vào role do client gửi trong HTTP request để cấp quyền quản trị. Response thứ hai có thêm liên kết **Admin panel** dù username vẫn là `wiener`. Trang quản trị sau đó hiển thị hai tài khoản và xác nhận xóa `carlos`.

**Tác động.** Tài khoản thông thường có thể xem username của người khác và thực hiện thao tác xóa dành cho admin. Chưa có bằng chứng cho thấy role của tài khoản thay đổi vĩnh viễn.

**Khắc phục.** Sau bước authentication, server cần thực hiện authorization cho từng request, kiểm tra riêng quyền xem danh sách và quyền xóa theo phạm vi được cấp.

[Bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
