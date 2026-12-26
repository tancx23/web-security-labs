# AC-06 · Lỗi IDOR làm lộ API key của người dùng khác

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md) · [Mục lục Access Control](../README.md)

**Phạm vi** · Chức năng xem hồ sơ cá nhân trong môi trường thực hành PortSwigger Web Security Academy.

## Kết quả và tác động

Ứng dụng trả về hồ sơ và toàn bộ API key của `carlos` trong phiên đăng nhập của `wiener`. Hai request gốc có cùng cookie phiên. Đây là lỗi phân quyền theo chiều ngang giữa hai người dùng cùng cấp quyền. Bằng chứng xác nhận khóa bị lộ, chưa xác nhận khóa đã được sử dụng hoặc gây thêm thiệt hại.

[Hồ sơ chính chủ](evidence/AC-06-own-account.png) · [Hồ sơ tài khoản khác](evidence/AC-06-other-account.png) · [Phân tích bằng chứng](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng)

## Ưu tiên xử lý

Trên hệ thống vận hành, thu hồi khóa bị lộ và kiểm tra lịch sử sử dụng theo mã khóa. Giới hạn quyền đọc hồ sơ cho chính chủ hoặc người được ủy quyền rõ ràng. Loại giá trị khóa đầy đủ khỏi response hồ sơ thông thường.

**Tiêu chí đóng phát hiện** · Response cho người không có quyền không chứa dữ liệu của tài khoản khác. Chính chủ vẫn xem được hồ sơ và ứng dụng ghi nhận quyết định phân quyền mà không lưu giá trị khóa vào log.
