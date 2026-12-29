# Web Security Labs

[English](README.md) | **Tiếng Việt**

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · Chrome DevTools · Firefox DevTools · SOC

Các báo cáo phân tích request, response và hành vi của trình duyệt trong các bài lab của PortSwigger. Mỗi bài trình bày tác động, cách khắc phục và dữ liệu SOC cần để xác minh sự cố tương tự.

[Tổng hợp 21 báo cáo](summary.vi.md) · [Cross-site scripting](#báo-cáo-cross-site-scripting) · [Access Control](#báo-cáo-access-control) · [Path Traversal](#báo-cáo-path-traversal) · [32 chủ đề](#danh-mục-chủ-đề)

## Báo cáo Cross-site scripting

### XSS-05 · Reflected XSS trong thuộc tính HTML khi ứng dụng đã mã hóa dấu `<` và `>`

Trang blog hiển thị từ khóa ở cả tiêu đề kết quả và ô tìm kiếm. Hai ảnh Firefox DevTools cho thấy thuộc tính của ô tìm kiếm thay đổi và trình duyệt thực thi JavaScript khi con trỏ đi vào ô.

[Báo cáo kỹ thuật](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.vi.md) · [Tóm tắt](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/summary.vi.md) · [Bằng chứng](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/evidence/) · [SPL](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/spl/search-attribute-review.spl) · [KQL](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/kql/search-attribute-review.kql)

### XSS-04 · DOM XSS trong jQuery selector khi xử lý sự kiện `hashchange`

Trang chủ dùng URL fragment để cuộn đến bài viết. Báo cáo phân tích cách jQuery xử lý tiêu đề, kết quả trên Firefox và lý do SOC cần thêm dữ liệu trình duyệt để xác minh sự kiện.

[Báo cáo kỹ thuật](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.vi.md) · [Tóm tắt](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/summary.vi.md) · [Bằng chứng](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/evidence/) · [SPL](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/spl/fragment-print-review.spl) · [KQL](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/kql/fragment-print-review.kql)

### XSS-03 · DOM XSS trong thuộc tính `href` của liên kết Back

Liên kết **Back** trên trang **Submit feedback** nhận đích từ tham số `returnPath`. Báo cáo đối chiếu địa chỉ xem trước với thuộc tính `href` trong DOM và phân tích rủi ro khi ứng dụng không kiểm tra giao thức của URL.

[Báo cáo kỹ thuật](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.vi.md) · [Tóm tắt](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/summary.vi.md) · [Bằng chứng](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/evidence/) · [SPL](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/spl/return-path-review.spl) · [KQL](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/kql/return-path-review.kql)

### XSS-02 · DOM XSS khi hiển thị từ khóa bằng `innerHTML`

Trong tiêu đề kết quả, từ khóa tìm kiếm trở thành một phần tử HTML. Hai ảnh từ Firefox cho thấy sự khác biệt giữa thay đổi cấu trúc DOM và thực thi JavaScript. Báo cáo đề xuất dùng `textContent` để hiển thị nguyên văn từ khóa.

[Báo cáo kỹ thuật](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/README.vi.md) · [Tóm tắt](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/summary.vi.md) · [Bằng chứng](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/evidence/) · [SPL](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/spl/search-review.spl) · [KQL](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/kql/search-review.kql)

### XSS-01 · DOM XSS trong chức năng theo dõi từ khóa tìm kiếm

Chức năng theo dõi tìm kiếm ghép từ khóa từ `location.search` vào chuỗi HTML rồi chuyển cho `document.write()`. Hai ảnh trong Chrome DevTools cho thấy cấu trúc DOM thay đổi và trình duyệt thực thi JavaScript. Báo cáo giải thích vì sao chỉ dựa vào HTTP status thì chưa thể xác nhận việc thực thi.

[Báo cáo kỹ thuật](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/README.vi.md) · [Tóm tắt](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/summary.vi.md) · [Bằng chứng](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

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

Kế hoạch học tập gồm 32 chủ đề. Trong đó, 21 báo cáo thuộc 3 nhóm là Cross-site scripting (5), Access Control (10) và Path Traversal (6).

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

- [Cross-site scripting (XSS)](labs/xss/README.vi.md)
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
