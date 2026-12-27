# AC-10 · Lộ mật khẩu quản trị qua trang My Account

[English](README.md) | **Tiếng Việt** · [Tóm tắt](summary.vi.md) · [Access Control](../README.md) · [Trang chính](../../../README.vi.md)

**PortSwigger Web Security Academy** · Access Control · IDOR · Burp Suite

## Tóm tắt phát hiện

Trong phiên của `wiener`, máy chủ trả về **mật khẩu hiện tại của `administrator`** trong HTML của trang My Account. Trình duyệt hiển thị các dấu chấm trong ô Password, nhưng mật khẩu đã được gửi về máy khách ở dạng rõ.

## Phân tích kỹ thuật và bằng chứng

### 01 · Request ban đầu của tài khoản wiener

Sau khi đăng nhập bằng tài khoản `wiener`, người dùng mở **My Account**. Burp Suite ghi nhận tham số `id` xác định hồ sơ được yêu cầu. Máy chủ trả về `200 OK` cùng response HTML dài 3.917 byte.

![Request ban đầu của tài khoản wiener](evidence/AC-10-01-profile.png)

*Ảnh 1. Request đầu tiên tương ứng với hồ sơ của người dùng đang đăng nhập.*

### 02 · Response chứa mật khẩu của administrator

Hai request gốc sử dụng cùng session cookie. Trong response của hồ sơ `administrator`, máy chủ đã điền sẵn mật khẩu hiện tại vào trường Password của form đổi mật khẩu. Giá trị này có trong HTML trước khi trình duyệt hiển thị trang.

![Response chứa mật khẩu của administrator](evidence/AC-10-02-password-field.png)

*Ảnh 2. Máy chủ đã gửi mật khẩu quản trị ở dạng rõ trong response.*

### 03 · Đối chiếu với giao diện My Account

Trang **My Account** hiển thị username `administrator` và liên kết **Admin panel**. Ô Password hiển thị các dấu chấm. Riêng việc xuất hiện liên kết quản trị chưa đủ để xác nhận một thao tác quản trị đã thành công.

![Đối chiếu với giao diện My Account](evidence/AC-10-03-administrator.png)

*Ảnh 3. Hồ sơ quản trị và trường Password đã được điền sẵn.*

### 04 · Xác nhận tác động đến tài khoản carlos

Trang quản trị hiển thị **User deleted successfully!** và danh sách Users chỉ còn `wiener`. Đối chiếu kết quả này với mục tiêu của lab và trạng thái **Solved** cho thấy tài khoản `carlos` đã bị xóa.

![Xác nhận tác động đến tài khoản carlos](evidence/AC-10-04-result.png)

*Ảnh 4. Thông báo xóa thành công và trạng thái hoàn thành lab.*

## Nguyên nhân và tác động

Tham số `id` xác định hồ sơ được yêu cầu. Máy chủ cần kiểm tra riêng quyền đọc hồ sơ của người đang đăng nhập. Trong lab, phiên của `wiener` nhận được dữ liệu thuộc tài khoản `administrator`. Đây là lỗi phân quyền theo đối tượng (IDOR).

Ứng dụng còn gửi mật khẩu hiện tại về trình duyệt. Kiểu trường Password chỉ quyết định cách hiển thị ký tự trên màn hình. Ngay cả khi người dùng xem đúng hồ sơ của mình, response cũng không nên chứa mật khẩu hiện tại. Các ảnh chưa cho biết mật khẩu được lưu trong cơ sở dữ liệu theo cách nào.

Lab xác nhận tài khoản `carlos` đã bị xóa. Các ảnh thể hiện giao diện quản trị và kết quả thao tác. Chưa có bằng chứng cho thấy tài khoản `wiener` được gán vai trò quản trị vĩnh viễn.

## Khắc phục và tiêu chí nghiệm thu

- **Quyền đọc hồ sơ** · Kiểm tra chủ sở hữu hoặc quyền được cấp trước khi tạo response. Từ chối truy cập trái phép và không trả về dữ liệu hồ sơ.
- **Đổi mật khẩu** · Để trống các trường mật khẩu. Xác thực lại người dùng trước khi chấp nhận thay đổi mật khẩu.
- **Xóa tài khoản** · Kiểm tra quyền quản trị trên máy chủ. Ghi nhận người thực hiện, tài khoản bị tác động và kết quả.
- **Ứng phó sự cố** · Đặt lại mật khẩu đã lộ, thu hồi các phiên còn hiệu lực và rà soát lịch sử thay đổi hoặc xóa tài khoản.

Chỉ nghiệm thu khi response của chủ hồ sơ không chứa mật khẩu hiện tại, người không có quyền không nhận được dữ liệu hồ sơ và người dùng thông thường không thể xóa tài khoản.

## Phân tích SOC

Ứng dụng cần ghi cờ boolean `current_password_in_response` khi response hồ sơ thực sự chứa mật khẩu hiện tại. Một ô Password trống không làm bật cờ này. Không ghi mật khẩu, HTML gốc, cookie hoặc CSRF token vào log.

Ưu tiên điều tra **disclosure_after_denial** và **cross_account**. Với **missing_identity**, cần xác minh chủ phiên. Trường hợp **own_profile** vẫn là lỗi trả mật khẩu. Đối chiếu request ID và thời gian với log đăng nhập quản trị và sự kiện xóa tài khoản. Xác minh người thực hiện, tài khoản bị tác động và kết quả.

[Splunk SPL](spl/profile-password-exposure.spl) · [Microsoft Sentinel KQL](kql/profile-password-exposure.kql)

Hai truy vấn mẫu dùng `app_audit` và `AppAudit`. Cần ánh xạ các trường theo audit log thực tế trước khi triển khai.

## Tài liệu tham khảo

[OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [MDN Password input](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/password)
