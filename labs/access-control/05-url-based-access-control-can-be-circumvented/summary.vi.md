# AC-05 · Lỗi phân quyền cho phép xem danh sách và xóa tài khoản người dùng

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Mục lục Access Control](../README.md)

**Phạm vi** · Chức năng quản lý người dùng trong môi trường thực hành PortSwigger Web Security Academy.

## Kết quả và tác động

Một phiên kiểm thử không có quyền quản trị vẫn xem được hai tên tài khoản và xóa được `carlos`. Ứng dụng xác nhận xóa thành công và danh sách sau đó chỉ còn `wiener`. Nếu xảy ra trên hệ thống vận hành, sự cố có thể khiến người dùng mất quyền truy cập dịch vụ.

[Danh sách trước khi xóa](README.vi.md#ảnh-5) · [Xác nhận sau khi xóa](README.vi.md#ảnh-7) · [Toàn bộ 7 ảnh](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng)

## Ưu tiên xử lý

Kiểm tra riêng quyền xem và quyền xóa tại ứng dụng. Rà soát cách proxy và ứng dụng xác định đường dẫn để làm rõ nguyên nhân. Bộ ảnh xác nhận tác động nhưng chưa xác định được quy tắc cấu hình gây lỗi.

**Tiêu chí đóng phát hiện** · Người dùng thường không xem được danh sách. Tài khoản chỉ có quyền xem không thể xóa tài khoản khác. Mọi yêu cầu xóa bị từ chối đều có nhật ký đối chiếu và không làm thay đổi dữ liệu.
