# AC-01 · Thiếu kiểm soát quyền tại trang quản trị

[English](README.en.md) | **Tiếng Việt** · [Access control](../README.md) · [Báo cáo đầy đủ](README.vi.md)

PortSwigger Web Security Academy · Unprotected admin functionality · Apprentice · **Solved**

Trang quản trị để lộ danh sách người dùng và cho phép xóa tài khoản `carlos` trong phạm vi lab. Tệp `robots.txt` có chứa đường dẫn quản trị. Tác động đáng chú ý nhất là ứng dụng đã chấp nhận thay đổi dữ liệu người dùng.

Hai tác động đã ghi nhận là lộ tên tài khoản và thay đổi trái phép dữ liệu người dùng. Trên hệ thống thực tế, tài khoản bị xóa có thể mất quyền truy cập dịch vụ.

Tách quyền xem danh sách khỏi quyền xóa tài khoản. Trước khi trả về dữ liệu hoặc ghi thay đổi, máy chủ phải xác định người thực hiện có quyền đối với thao tác và đối tượng cụ thể hay không. Mặc định từ chối nếu chưa xác định được quyền.

[Bằng chứng](README.vi.md#bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)
