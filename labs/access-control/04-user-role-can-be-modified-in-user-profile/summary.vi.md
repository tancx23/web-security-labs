# AC-04 · Người dùng có thể tự thay đổi vai trò khi cập nhật hồ sơ

[English](README.en.md) | **Tiếng Việt** · [Access control](../README.md) · [Báo cáo kỹ thuật](README.vi.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

Chức năng đổi email cho phép tài khoản thường `wiener` thay đổi vai trò của chính mình và truy cập trang quản trị. Ứng dụng xác nhận đã xóa `carlos` và danh sách chỉ còn `wiener`. Nếu sự cố xảy ra trên hệ thống thực tế, người dùng bị xóa tài khoản có thể mất quyền truy cập dịch vụ.

**Ưu tiên xử lý** · Chỉ cho phép cập nhật các trường thông tin cá nhân được phép sửa. Kiểm tra riêng quyền gán vai trò và quyền xóa tài khoản.

**Xác minh** · Sau khi đổi email, quyền của người dùng phải được giữ nguyên. Máy chủ phải từ chối yêu cầu xóa tài khoản do người dùng thường gửi. Nhật ký cần ghi nhận người thực hiện, tài khoản đích, vai trò cũ, vai trò mới và kết quả.

[Xem kết quả lab](evidence/AC-04-02-result.webp)
