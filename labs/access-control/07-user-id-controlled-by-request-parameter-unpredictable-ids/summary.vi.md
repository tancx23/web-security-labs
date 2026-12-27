# AC-07 · Lộ API key của tài khoản khác

[English](README.en.md) | **Tiếng Việt** · [Báo cáo kỹ thuật](README.vi.md)

## Phát hiện

Một phiên đăng nhập nhận được dữ liệu riêng của hai tài khoản. Hồ sơ thứ hai chứa đầy đủ API key của người dùng khác dù ứng dụng dùng UUID để định danh hồ sơ.

## Tác động

Đã xác nhận việc lộ dữ liệu riêng. Cần đối chiếu phạm vi quyền và lịch sử sử dụng khóa để xác định ảnh hưởng đến các dịch vụ liên quan. Chưa ghi nhận bằng chứng sửa hồ sơ hay chiếm quyền tài khoản.

## Việc cần ưu tiên

Giới hạn quyền đọc hồ sơ cho chủ tài khoản và người được ủy quyền hợp lệ. Loại bỏ giá trị đầy đủ của khóa khỏi response thông thường. Nếu khóa đang hoạt động bị lộ, thu hồi, cấp lại và rà soát hoạt động liên quan theo mã quản lý khóa.

[Bằng chứng](README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [Phân tích SOC](README.vi.md#phân-tích-soc)

## Bằng chứng

![Tên tác giả và ngày đăng bài Procrastination](evidence/AC-07-author-carlos.png)

![Bài Procrastination trong danh sách bài viết của tác giả](evidence/AC-07-carlos-uuid-url.png)

![Response hiển thị hồ sơ wiener](evidence/AC-07-wiener-account.png)

![Response hiển thị hồ sơ carlos](evidence/AC-07-carlos-api-key.png)

![Trình duyệt hiển thị tên tài khoản carlos](evidence/AC-07-submit-solution.png)

![Biểu mẫu cập nhật email trên trang tài khoản](evidence/AC-07-solved.png)
