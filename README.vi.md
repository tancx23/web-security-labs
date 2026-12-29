# Web Security Labs

[English](README.md) | **Tiếng Việt**

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC

Các báo cáo tổng hợp bằng chứng HTTP từ các bài thực hành của PortSwigger, phân tích tác động và đề xuất cách khắc phục. Mỗi báo cáo cũng nêu rõ dữ liệu SOC cần để xác minh sự cố.

[Tổng hợp 16 báo cáo](summary.vi.md) · [Access Control](#báo-cáo-access-control) · [Path Traversal](#báo-cáo-path-traversal) · [32 chủ đề](#danh-mục-chủ-đề)

## Báo cáo Access Control

### AC-10 · Lộ mật khẩu quản trị qua trang My Account

Trang My Account trả về mật khẩu của `administrator` trong HTML cho phiên của `wiener`. Báo cáo đối chiếu HTML với giao diện và kết quả xóa tài khoản trong lab.

[Báo cáo kỹ thuật](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.vi.md) · [Tóm tắt](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/summary.vi.md) · [Bằng chứng](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [SPL](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/spl/profile-password-exposure.spl) · [KQL](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/kql/profile-password-exposure.kql)

### AC-09 · Lộ mật khẩu qua bản ghi Live Chat (IDOR)

Bản ghi Live Chat làm lộ mật khẩu của tài khoản `carlos` ở dạng rõ. Phiên hiện tại đã đọc được cuộc trò chuyện của người khác. Trang My Account xác nhận đăng nhập thành công.

[Báo cáo kỹ thuật](labs/access-control/09-insecure-direct-object-references/README.vi.md) · [Tóm tắt](labs/access-control/09-insecure-direct-object-references/summary.vi.md) · [Bằng chứng](labs/access-control/09-insecure-direct-object-references/README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [SPL](labs/access-control/09-insecure-direct-object-references/spl/transcript-access-review.spl) · [KQL](labs/access-control/09-insecure-direct-object-references/kql/transcript-access-review.kql)

### AC-08 · Lộ API key trong nội dung phản hồi chuyển hướng

Cùng một phiên đăng nhập nhận được dữ liệu của hai hồ sơ. Báo cáo đối chiếu nội dung HTML trong Burp Suite với giao diện trình duyệt và giải thích vì sao chuyển hướng vẫn có thể làm lộ khóa.

[Báo cáo kỹ thuật](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.vi.md) · [Tóm tắt](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/summary.vi.md) · [Bằng chứng](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [SPL](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/spl/redirect-disclosure-review.spl) · [KQL](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/kql/redirect-disclosure-review.kql)

### AC-07 · Lỗi IDOR làm lộ API key dù hồ sơ dùng UUID

Máy chủ trả về hồ sơ và API key của người dùng khác trong cùng một phiên đăng nhập. Báo cáo giải thích vì sao UUID khó đoán vẫn cần đi kèm kiểm tra quyền truy cập và cách phát hiện sự kiện tương tự bằng SPL và KQL.

[Báo cáo kỹ thuật](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.vi.md) · [Tóm tắt](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/summary.vi.md) · [SPL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/spl/profile-access-review.spl) · [Bằng chứng](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/evidence/) · [KQL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/kql/profile-access-review.kql)

### AC-06 · Lỗi IDOR làm lộ API key của người dùng khác

Cùng một phiên đăng nhập nhận được dữ liệu của hai hồ sơ khác nhau. Kết quả đối chiếu xác nhận API key của người dùng khác đã bị lộ. Chưa có bằng chứng về việc sử dụng khóa.

[Báo cáo kỹ thuật](labs/access-control/06-user-id-controlled-by-request-parameter/README.vi.md) · [Tóm tắt](labs/access-control/06-user-id-controlled-by-request-parameter/summary.vi.md) · [Đối chiếu hồ sơ](labs/access-control/06-user-id-controlled-by-request-parameter/README.vi.md#phân-tích-kỹ-thuật-và-bằng-chứng) · [SPL](labs/access-control/06-user-id-controlled-by-request-parameter/spl/)

### AC-05 · Lỗi phân quyền cho phép xem danh sách và xóa tài khoản người dùng

Phiên kiểm thử không có quyền quản trị vẫn xem được hai tên tài khoản và xóa được một tài khoản. Báo cáo đối chiếu danh sách trước và sau khi xóa, đồng thời xác định các nguồn log cần thiết để kiểm tra quyết định phân quyền.

[Báo cáo kỹ thuật](labs/access-control/05-url-based-access-control-can-be-circumvented/README.vi.md) · [Tóm tắt](labs/access-control/05-url-based-access-control-can-be-circumvented/summary.vi.md) · [Bằng chứng](labs/access-control/05-url-based-access-control-can-be-circumvented/evidence/AC-05-07-result.webp) · [SPL](labs/access-control/05-url-based-access-control-can-be-circumvented/spl/)

### AC-04 · Người dùng có thể tự thay đổi vai trò khi cập nhật hồ sơ

Máy chủ cho phép tài khoản thường tự cấp quyền quản trị qua chức năng đổi email. Hai ảnh chụp cho thấy danh sách người dùng trước và sau khi ứng dụng xác nhận xóa tài khoản.

[Báo cáo kỹ thuật](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.vi.md) · [Tóm tắt](labs/access-control/04-user-role-can-be-modified-in-user-profile/summary.vi.md) · [Bằng chứng](labs/access-control/04-user-role-can-be-modified-in-user-profile/evidence/AC-04-02-result.webp) · [SPL](labs/access-control/04-user-role-can-be-modified-in-user-profile/spl/)

### AC-03 · Ứng dụng xác định quyền dựa trên dữ liệu từ trình duyệt

Báo cáo đối chiếu danh tính tài khoản đang đăng nhập với các thao tác quản trị mà ứng dụng cho phép.

[Báo cáo kỹ thuật](labs/access-control/03-user-role-controlled-by-request-parameter/README.vi.md) · [Tóm tắt](labs/access-control/03-user-role-controlled-by-request-parameter/summary.vi.md) · [Bằng chứng](labs/access-control/03-user-role-controlled-by-request-parameter/evidence/AC-03-05-result.webp) · [SPL](labs/access-control/03-user-role-controlled-by-request-parameter/spl/)

### AC-02 · Chức năng quản trị thiếu kiểm soát truy cập dù dùng URL khó đoán

Trang bán hàng ẩn liên kết quản trị nhưng ứng dụng vẫn hiển thị danh sách người dùng và cho phép xóa tài khoản.

[Báo cáo kỹ thuật](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.vi.md) · [Tóm tắt](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/summary.vi.md) · [Bằng chứng](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/evidence/AC-02-03-solved.webp) · [SPL](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/spl/)

### AC-01 · Chức năng quản trị thiếu kiểm soát truy cập

Ứng dụng để lộ tên người dùng và cho phép xóa tài khoản. Báo cáo phân biệt việc lộ đường dẫn với lỗi thiếu kiểm tra quyền.

[Báo cáo kỹ thuật](labs/access-control/01-unprotected-admin-functionality/README.vi.md) · [Tóm tắt](labs/access-control/01-unprotected-admin-functionality/summary.vi.md) · [Bằng chứng](labs/access-control/01-unprotected-admin-functionality/evidence/AC-01-02-lab-solved.webp) · [SPL](labs/access-control/01-unprotected-admin-functionality/spl/)

## Báo cáo Path Traversal

### PT-06 · Lộ dữ liệu tài khoản Linux dù ứng dụng kiểm tra đuôi tệp ảnh

Báo cáo đối chiếu ảnh JPEG, thông báo lỗi và dữ liệu tài khoản Linux để đánh giá hiệu quả của việc kiểm tra đuôi tệp.

[Báo cáo kỹ thuật](labs/path-traversal/06-file-extension-null-byte-bypass/README.vi.md) · [Tóm tắt](labs/path-traversal/06-file-extension-null-byte-bypass/summary.vi.md) · [Bằng chứng](labs/path-traversal/06-file-extension-null-byte-bypass/evidence/PT-06-03-response.png)

### PT-05 · Lộ dữ liệu tài khoản Linux khi ứng dụng chỉ kiểm tra phần đầu đường dẫn

Ứng dụng kiểm tra phần đầu đường dẫn nhưng vẫn trả về dữ liệu tài khoản Linux. Báo cáo đối chiếu hai phản hồi và nêu cách xác minh tệp thực tế được mở.

[Báo cáo kỹ thuật](labs/path-traversal/05-validation-of-start-of-path/README.vi.md) · [Tóm tắt](labs/path-traversal/05-validation-of-start-of-path/summary.vi.md) · [Bằng chứng](labs/path-traversal/05-validation-of-start-of-path/evidence/PT-05-02-response.png)

### PT-04 · Lộ dữ liệu tài khoản Linux qua chức năng tải ảnh sản phẩm

Hai phản hồi có cùng mã HTTP và kiểu nội dung. Một phản hồi chứa ảnh sản phẩm, phản hồi còn lại chứa dữ liệu tài khoản Linux. Báo cáo phân tích cách xác minh dữ liệu đã đến phía người dùng.

[Báo cáo kỹ thuật](labs/path-traversal/04-superfluous-url-decode/README.vi.md) · [Tóm tắt](labs/path-traversal/04-superfluous-url-decode/summary.vi.md) · [Bằng chứng](labs/path-traversal/04-superfluous-url-decode/evidence/PT-04-07-response.png)

### PT-03 · Lộ thông tin tài khoản Linux dù ứng dụng đã lọc tên tệp

Báo cáo đối chiếu ảnh sản phẩm trong trình duyệt với bốn phản hồi HTTP, qua đó xác nhận lộ thông tin tài khoản Linux dù ứng dụng đã lọc tên tệp.

[Báo cáo kỹ thuật](labs/path-traversal/03-non-recursive-filter/README.vi.md) · [Tóm tắt](labs/path-traversal/03-non-recursive-filter/summary.vi.md) · [Bằng chứng](labs/path-traversal/03-non-recursive-filter/evidence/PT-03-06-response.png)

### PT-02 · Lộ thông tin tài khoản Linux qua chức năng tải ảnh sản phẩm

Chức năng tải ảnh sản phẩm đã trả về dữ liệu tài khoản Linux. Báo cáo phân tích dấu hiệu lộ dữ liệu trong body phản hồi và lý do mã HTTP 400 chưa đủ để kết luận ứng dụng đã chặn truy cập.

[Báo cáo kỹ thuật](labs/path-traversal/02-absolute-path-bypass/README.vi.md) · [Tóm tắt](labs/path-traversal/02-absolute-path-bypass/summary.vi.md) · [Bằng chứng](labs/path-traversal/02-absolute-path-bypass/evidence/PT-02-03-response.png)

### PT-01 · Lỗi Path Traversal trong chức năng tải ảnh sản phẩm

Trong bốn phản hồi ghi nhận bằng Burp Suite, hai phản hồi cùng có mã `200 OK` và kiểu `image/jpeg`. Một phản hồi chứa ảnh sản phẩm, phản hồi còn lại chứa dữ liệu tài khoản Linux.

[Báo cáo kỹ thuật](labs/path-traversal/01-simple-case/README.vi.md) · [Tóm tắt](labs/path-traversal/01-simple-case/summary.vi.md) · [Bằng chứng](labs/path-traversal/01-simple-case/evidence/PT-01-04-response.png)

## Danh mục chủ đề

Kế hoạch học tập gồm 32 chủ đề. Hiện có 16 báo cáo, gồm 10 bài Access Control và 6 bài Path Traversal.

### Phía máy chủ (14)

- [SQL injection](labs/sql-injection/)
- [Authentication](labs/authentication/)
- [Path Traversal](labs/path-traversal/)
- [OS command injection](labs/os-command-injection/)
- [Business logic vulnerabilities](labs/business-logic/)
- [Information disclosure](labs/information-disclosure/)
- [Access control vulnerabilities](labs/access-control/)
- [File upload vulnerabilities](labs/file-upload/)
- [Race conditions](labs/race-conditions/)
- [Server-side request forgery (SSRF)](labs/ssrf/)
- [XML external entity (XXE) injection](labs/xxe/)
- [NoSQL injection](labs/nosql-injection/)
- [API testing](labs/api-testing/)
- [Web cache deception](labs/web-cache-deception/)

### Phía trình duyệt (6)

- [Cross-site scripting (XSS)](labs/xss/)
- [Cross-site request forgery (CSRF)](labs/csrf/)
- [Cross-origin resource sharing (CORS)](labs/cors/)
- [Clickjacking](labs/clickjacking/)
- [DOM-based vulnerabilities](labs/dom-based/)
- [WebSockets](labs/websockets/)

### Nâng cao (12)

- [Insecure deserialization](labs/insecure-deserialization/)
- [MCP server vulnerabilities](labs/mcp/)
- [Web LLM attacks](labs/web-llm/)
- [GraphQL API vulnerabilities](labs/graphql/)
- [Server-side template injection](labs/server-side-template-injection/)
- [Web cache poisoning](labs/web-cache-poisoning/)
- [HTTP Host header attacks](labs/http-host-header/)
- [HTTP request smuggling](labs/http-request-smuggling/)
- [OAuth authentication](labs/oauth/)
- [JWT](labs/jwt/)
- [Prototype pollution](labs/prototype-pollution/)
- [Essential skills](labs/essential-skills/)

---

[Danh mục PortSwigger](https://portswigger.net/web-security/all-topics)


## Authentication

AUTH-01 minh họa việc dò tên đăng nhập qua thông báo lỗi và độ dài phản hồi khác nhau, sau đó dò mật khẩu tự động.

| Mã | Phát hiện | Tóm tắt | Kỹ thuật |
| --- | --- | --- | --- |
| **AUTH-03** | Để rỗng `temp-forgot-password-token` cho phép đổi mật khẩu của `carlos` thành `11111` qua tham số `username`. | [Tóm tắt](labs/authentication/03-password-reset-broken-logic/summary.vi.md) | [Báo cáo](labs/authentication/03-password-reset-broken-logic/README.vi.md) |
| **AUTH-02** | Đổi trực tiếp URL sang `/my-account` sau `POST /login` giúp bỏ qua bước 2FA tại `/login2` của `carlos`. | [Tóm tắt](labs/authentication/02-2fa-simple-bypass/summary.vi.md) | [Báo cáo](labs/authentication/02-2fa-simple-bypass/README.vi.md) |
| **AUTH-01** | `POST /login` trả về `Incorrect password` (3354 byte) cho user `ao` so với `Invalid username` (3352 byte), dẫn tới dò trúng mật khẩu `abc123`. | [Tóm tắt](labs/authentication/01-username-enumeration-via-different-responses/summary.vi.md) | [Báo cáo](labs/authentication/01-username-enumeration-via-different-responses/README.vi.md) |

