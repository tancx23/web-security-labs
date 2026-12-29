# Web Security Labs · Tổng hợp báo cáo

[English](README.en.md) | **Tiếng Việt** · [Trang chính](README.vi.md) · [32 chủ đề](README.vi.md#danh-mục-chủ-đề)

**16 báo cáo** · [Access Control (10)](#access-control) · [Path Traversal (6)](#path-traversal)

Các báo cáo phân tích bằng chứng HTTP từ PortSwigger Web Security Academy. Mỗi bài có bản tóm tắt tác động và báo cáo kỹ thuật kèm bằng chứng, hướng khắc phục và phân tích SOC.

## Authentication

AUTH-01 minh họa việc dò tên đăng nhập qua thông báo lỗi và độ dài phản hồi khác nhau, sau đó dò mật khẩu tự động.

| Mã | Phát hiện | Tóm tắt | Kỹ thuật |
| --- | --- | --- | --- |
| **AUTH-03** | Để rỗng `temp-forgot-password-token` cho phép đổi mật khẩu của `carlos` thành `11111` qua tham số `username`. | [Tóm tắt](labs/authentication/03-password-reset-broken-logic/summary.vi.md) | [Báo cáo](labs/authentication/03-password-reset-broken-logic/README.vi.md) |
| **AUTH-02** | Đổi trực tiếp URL sang `/my-account` sau `POST /login` giúp bỏ qua bước 2FA tại `/login2` của `carlos`. | [Tóm tắt](labs/authentication/02-2fa-simple-bypass/summary.vi.md) | [Báo cáo](labs/authentication/02-2fa-simple-bypass/README.vi.md) |
| **AUTH-01** | `POST /login` trả về `Incorrect password` (3354 byte) cho user `ao` so với `Invalid username` (3352 byte), dẫn tới dò trúng mật khẩu `abc123`. | [Tóm tắt](labs/authentication/01-username-enumeration-via-different-responses/summary.vi.md) | [Báo cáo](labs/authentication/01-username-enumeration-via-different-responses/README.vi.md) |

## Access Control

Các bài AC-01 đến AC-05 ghi nhận thao tác quản trị trái phép. Các bài AC-06 đến AC-08 xác nhận lộ API key của người dùng khác. Chưa có bằng chứng cho thấy khóa đã được sử dụng. AC-09 và AC-10 ghi nhận lộ mật khẩu trong bản ghi trò chuyện và trang tài khoản.

| Mã | Phát hiện | Tóm tắt | Kỹ thuật |
| --- | --- | --- | --- |
| **AC-10** | Trang My Account trả về mật khẩu của `administrator` trong HTML cho phiên của `wiener`. | [Tóm tắt](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/summary.vi.md) | [Báo cáo](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.vi.md) |
| **AC-09** | Bản ghi Live Chat làm lộ mật khẩu của tài khoản `carlos` ở dạng rõ. | [Tóm tắt](labs/access-control/09-insecure-direct-object-references/summary.vi.md) | [Báo cáo](labs/access-control/09-insecure-direct-object-references/README.vi.md) |
| **AC-08** | Body của response chuyển hướng chứa API key của tài khoản khác. | [Tóm tắt](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/summary.vi.md) | [Báo cáo](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.vi.md) |
| **AC-07** | Hồ sơ dùng UUID vẫn để lộ API key của tài khoản khác. | [Tóm tắt](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/summary.vi.md) | [Báo cáo](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.vi.md) |
| **AC-06** | Cùng một phiên đăng nhập nhận được dữ liệu riêng của hai tài khoản. | [Tóm tắt](labs/access-control/06-user-id-controlled-by-request-parameter/summary.vi.md) | [Báo cáo](labs/access-control/06-user-id-controlled-by-request-parameter/README.vi.md) |
| **AC-05** | Một phiên không có quyền quản trị xem được danh sách người dùng và xóa được tài khoản. | [Tóm tắt](labs/access-control/05-url-based-access-control-can-be-circumvented/summary.vi.md) | [Báo cáo](labs/access-control/05-url-based-access-control-can-be-circumvented/README.vi.md) |
| **AC-04** | Chức năng đổi email cho phép người dùng tự cấp quyền quản trị. | [Tóm tắt](labs/access-control/04-user-role-can-be-modified-in-user-profile/summary.vi.md) | [Báo cáo](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.vi.md) |
| **AC-03** | Ứng dụng cấp quyền quản trị dựa trên vai trò do trình duyệt gửi. | [Tóm tắt](labs/access-control/03-user-role-controlled-by-request-parameter/summary.vi.md) | [Báo cáo](labs/access-control/03-user-role-controlled-by-request-parameter/README.vi.md) |
| **AC-02** | Trang quản trị có URL khó đoán vẫn cho phép người dùng không đủ quyền xóa tài khoản. | [Tóm tắt](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/summary.vi.md) | [Báo cáo](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.vi.md) |
| **AC-01** | Trang quản trị để lộ tên người dùng và cho phép xóa tài khoản trái phép. | [Tóm tắt](labs/access-control/01-unprotected-admin-functionality/summary.vi.md) | [Báo cáo](labs/access-control/01-unprotected-admin-functionality/README.vi.md) |

## Path Traversal

Cả sáu bài đều ghi nhận dữ liệu tài khoản Linux trong response của dịch vụ tải ảnh. Để xác định dữ liệu đã gửi đến trình duyệt, cần đối chiếu nội dung response với tệp mà máy chủ thực sự đọc.

| Mã | Phát hiện | Tóm tắt | Kỹ thuật |
| --- | --- | --- | --- |
| **PT-06** | Dịch vụ vẫn trả dữ liệu tài khoản Linux dù đã kiểm tra đuôi tệp. | [Tóm tắt](labs/path-traversal/06-file-extension-null-byte-bypass/summary.vi.md) | [Báo cáo](labs/path-traversal/06-file-extension-null-byte-bypass/README.vi.md) |
| **PT-05** | Điều kiện kiểm tra phần đầu đường dẫn chưa giới hạn được tệp mà dịch vụ có thể đọc. | [Tóm tắt](labs/path-traversal/05-validation-of-start-of-path/summary.vi.md) | [Báo cáo](labs/path-traversal/05-validation-of-start-of-path/README.vi.md) |
| **PT-04** | Hai response có cùng mã HTTP và kiểu nội dung nhưng chỉ một response chứa ảnh sản phẩm. | [Tóm tắt](labs/path-traversal/04-superfluous-url-decode/summary.vi.md) | [Báo cáo](labs/path-traversal/04-superfluous-url-decode/README.vi.md) |
| **PT-03** | Sau một lần lọc tên tệp, dịch vụ vẫn trả dữ liệu ngoài thư mục ảnh. | [Tóm tắt](labs/path-traversal/03-non-recursive-filter/summary.vi.md) | [Báo cáo](labs/path-traversal/03-non-recursive-filter/README.vi.md) |
| **PT-02** | Một request gặp lỗi tệp. Một request khác vẫn nhận được dữ liệu tài khoản Linux. | [Tóm tắt](labs/path-traversal/02-absolute-path-bypass/summary.vi.md) | [Báo cáo](labs/path-traversal/02-absolute-path-bypass/README.vi.md) |
| **PT-01** | Response mang nhãn `image/jpeg` chứa thông tin tài khoản Linux. | [Tóm tắt](labs/path-traversal/01-simple-case/summary.vi.md) | [Báo cáo](labs/path-traversal/01-simple-case/README.vi.md) |

## Ưu tiên khắc phục

- **Access Control** · Kiểm tra quyền của người dùng đối với từng tài nguyên và thao tác trên máy chủ. Giới hạn các trường hồ sơ được phép cập nhật.
- **Path Traversal** · Giới hạn quyền đọc trong thư mục ảnh và xác minh đường dẫn cuối cùng trước khi mở tệp.

---

[Về trang chính](README.vi.md) · [English](README.en.md)
