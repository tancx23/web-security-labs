# AC-04 · Người dùng có thể tự thay đổi vai trò khi cập nhật hồ sơ

[English](README.md) | **Tiếng Việt** · [Access control](../README.md) · [Tóm tắt](summary.vi.md)

PortSwigger Web Security Academy · Kiểm soát truy cập · Apprentice · **Đã hoàn thành**

## Phát hiện

Chức năng đổi email cho phép người dùng tự thay đổi vai trò của tài khoản. Trong lab, tài khoản thường `wiener` đã có quyền quản trị và xóa được tài khoản `carlos`.

## Lỗi phân quyền nằm ở đâu?

Ứng dụng phân quyền dựa trên thuộc tính `roleid` của tài khoản. Giá trị `roleid = 1` tương ứng với người dùng thông thường, còn `roleid = 2` tương ứng với quản trị viên.

Giao diện cập nhật hồ sơ chỉ cho phép thay đổi địa chỉ email. Tuy nhiên, kết quả phân tích yêu cầu và phản hồi HTTP bằng Burp Suite cho thấy máy chủ còn chấp nhận thay đổi các thuộc tính khác của tài khoản, bao gồm cả `roleid`, mà không kiểm tra người dùng có quyền sửa từng thuộc tính hay không.

Do đó, tài khoản `wiener` có thể tự nâng quyền lên quản trị viên, truy cập **Admin panel**, xem danh sách người dùng và xóa tài khoản khác.

Đây là biểu hiện của lỗi **Mass Assignment** dẫn đến **leo thang đặc quyền theo chiều dọc** (Vertical Privilege Escalation). Máy chủ cần giới hạn các trường được phép cập nhật khi đổi email và kiểm tra riêng quyền gán vai trò.

## Bằng chứng và tác động

**Ảnh 1 · Quyền truy cập trang quản trị.** Danh sách người dùng hiển thị cả `wiener` và `carlos`, mỗi tài khoản đều có tùy chọn xóa. Tại thời điểm này, trạng thái lab vẫn là **Not solved**.

![Trang quản trị hiển thị hai tài khoản wiener và carlos](evidence/AC-04-01-users.webp)

**Ảnh 2 · Xác nhận kết quả.** Ứng dụng hiển thị “User deleted successfully!”, danh sách chỉ còn `wiener` và PortSwigger chuyển trạng thái lab sang **Solved**. Các dấu hiệu này xác nhận máy chủ đã xử lý thao tác xóa tài khoản.

![Thông báo xóa thành công, danh sách chỉ còn wiener và trạng thái Solved](evidence/AC-04-02-result.webp)

## Phân tích SOC

Thông báo xóa thành công xác nhận kết quả trong lab. Để xác định người thực hiện trên hệ thống thực tế, cần đối chiếu nhật ký cập nhật hồ sơ, thay đổi vai trò và xóa tài khoản. Dùng mã tài khoản để theo dõi người thực hiện qua nhiều yêu cầu và mã yêu cầu để ghép các bản ghi của cùng một thao tác. Kiểm tra quyền gán vai trò tại thời điểm phát sinh sự kiện.

[Truy vấn SPL dựng dòng thời gian](spl/01-audit-timeline.spl) sử dụng tên index và trường dữ liệu minh họa. Cần ánh xạ theo log ứng dụng và chọn khoảng thời gian của sự cố. Đối chiếu lần tự đổi vai trò thành công với lần xóa tài khoản khác sau đó, rồi kiểm tra hồ sơ phê duyệt. Nếu thiếu lịch sử vai trò, chưa đủ căn cứ để kết luận nguyên nhân.

## Khắc phục và kiểm tra sau khi sửa

| Biện pháp | Kết quả mong đợi |
| --- | --- |
| [Giới hạn các trường được phép cập nhật](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) để chức năng đổi email chỉ ghi nhận địa chỉ email. | Email hợp lệ được cập nhật. Vai trò đã lưu và quyền thực tế của tài khoản giữ nguyên. |
| Tách chức năng gán vai trò và kiểm tra quyền của người thực hiện. | Người dùng thường không thể tự cấp quyền. Với thay đổi hợp lệ, nhật ký ghi nhận người thực hiện, tài khoản bị tác động, vai trò cũ và vai trò mới. |
| [Kiểm tra quyền trên từng yêu cầu](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), bao gồm cả thao tác xóa tài khoản. | Người dùng thường không thể xem trang quản trị hoặc xóa người dùng khác. Tài khoản đích vẫn tồn tại. |

*Phạm vi đánh giá chỉ giới hạn trong môi trường lab PortSwigger. Bản công khai lược bỏ ảnh chụp HTTP và trang hồ sơ vì các ảnh này chứa thông tin phiên, khóa API hoặc địa chỉ email.*
