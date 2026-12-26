# AC-02 · Thiếu kiểm soát quyền tại trang quản trị có URL khó đoán

[English](README.en.md) | **Tiếng Việt** · [Access control](../README.md) · [Báo cáo đầy đủ](README.vi.md)

PortSwigger Web Security Academy · Unprotected admin functionality with unpredictable URL · Apprentice · **Solved**

Trang chủ ẩn liên kết **Admin panel** khi `isAdmin` có giá trị `false`. Dù vậy, trang quản trị vẫn hiển thị danh sách người dùng và ứng dụng xác nhận đã xóa tài khoản `carlos`. Việc ẩn liên kết và sử dụng URL khó đoán chưa bảo vệ được chức năng quản trị.

Phạm vi ảnh hưởng đã xác nhận trong lab gồm lộ tên người dùng và xóa một tài khoản. Chưa có cơ sở mở rộng kết luận sang các chức năng quản trị khác.

Tách quyền xem danh sách khỏi quyền xóa tài khoản. Trước khi trả về dữ liệu hoặc ghi thay đổi, máy chủ phải xác định người thực hiện có quyền đối với thao tác và đối tượng cụ thể hay không. Mặc định từ chối nếu chưa xác định được quyền.

[Bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
