# Web Security Labs

**tancx23** · PortSwigger Web Security Academy · Burp Suite · SOC analysis

Tôi ghi lại các bài thực hành trên PortSwigger Web Security Academy dưới dạng báo cáo kỹ thuật. Mỗi báo cáo trình bày bằng chứng HTTP, đánh giá tác động, đề xuất cách sửa và nêu dữ liệu mà đội SOC cần để nhận diện sự cố tương tự.

[Đọc báo cáo tiếng Việt](labs/path-traversal/01-simple-case/README.md) · [Read in English](labs/path-traversal/01-simple-case/README.en.md) · [Danh mục 32 chủ đề](#danh-mục-lab)

## Báo cáo nổi bật · Path traversal

**Làm sao nhận ra một phản hồi tải ảnh đã làm lộ dữ liệu khi cả mã HTTP và kiểu nội dung đều có vẻ hợp lệ?**

Trong bài [File path traversal, simple case](labs/path-traversal/01-simple-case/README.md), tôi đối chiếu bốn phản hồi trong Burp Suite. Hai phản hồi cùng trả về `200 OK` và khai báo `image/jpeg`, nhưng nội dung khác nhau.

| Dữ liệu đối chiếu | Ảnh sản phẩm | Phản hồi làm lộ dữ liệu |
| --- | --- | --- |
| Content-Length | 166 515 byte | 2 316 byte |
| Nội dung | Dữ liệu nhị phân JPEG | Các bản ghi tài khoản Linux |
| Kết luận | Ứng dụng trả đúng loại tài nguyên | Ứng dụng trả nội dung tệp ngoài thư mục ảnh |

**Góc nhìn SOC.** Nếu access log chỉ ghi mã HTTP và kiểu nội dung, hai phản hồi trên trông giống nhau. Báo cáo đề xuất ghi thêm mã tài nguyên và kết quả kiểm tra quyền ở tầng ứng dụng để SOC có thể đối chiếu theo mã yêu cầu.

## English summary

I document controlled web security labs from both application security and SOC perspectives. In the [featured case study](labs/path-traversal/01-simple-case/README.en.md), I compared four HTTP responses and identified a system file disclosure behind an apparent JPEG response. The report separates confirmed impact from possible risks and defines acceptance criteria for a fix.

## Danh mục lab

Chọn một chủ đề để xem danh sách báo cáo trong thư mục. Những chủ đề chưa có báo cáo có sẵn câu hỏi định hướng phân tích.

### Phía máy chủ · Server-side (14)

| Chủ đề | Chủ đề |
| --- | --- |
| [SQL injection](labs/sql-injection/) | [Authentication](labs/authentication/) |
| [Path Traversal](labs/path-traversal/) | [OS command injection](labs/os-command-injection/) |
| [Business logic vulnerabilities](labs/business-logic/) | [Information disclosure](labs/information-disclosure/) |
| [Access control vulnerabilities](labs/access-control/) | [File upload vulnerabilities](labs/file-upload/) |
| [Race conditions](labs/race-conditions/) | [Server-side request forgery (SSRF)](labs/ssrf/) |
| [XML external entity (XXE) injection](labs/xxe/) | [NoSQL injection](labs/nosql-injection/) |
| [API testing](labs/api-testing/) | [Web cache deception](labs/web-cache-deception/) |

### Phía trình duyệt · Client-side (6)

| Chủ đề | Chủ đề |
| --- | --- |
| [Cross-site scripting (XSS)](labs/xss/) | [Cross-site request forgery (CSRF)](labs/csrf/) |
| [Cross-origin resource sharing (CORS)](labs/cors/) | [Clickjacking](labs/clickjacking/) |
| [DOM-based vulnerabilities](labs/dom-based/) | [WebSockets](labs/websockets/) |

### Nâng cao · Advanced (12)

| Chủ đề | Chủ đề |
| --- | --- |
| [Insecure deserialization](labs/insecure-deserialization/) | [MCP server vulnerabilities](labs/mcp/) |
| [Web LLM attacks](labs/web-llm/) | [GraphQL API vulnerabilities](labs/graphql/) |
| [Server-side template injection](labs/server-side-template-injection/) | [Web cache poisoning](labs/web-cache-poisoning/) |
| [HTTP Host header attacks](labs/http-host-header/) | [HTTP request smuggling](labs/http-request-smuggling/) |
| [OAuth authentication](labs/oauth/) | [JWT](labs/jwt/) |
| [Prototype pollution](labs/prototype-pollution/) | [Essential skills](labs/essential-skills/) |

---

[Danh mục gốc của PortSwigger](https://portswigger.net/web-security/all-topics) · [Quy ước thêm báo cáo](templates/README.md) · [Mẫu tiếng Việt](templates/report.vi.md)

Phạm vi dự án giới hạn trong môi trường thực hành. Các báo cáo công khai đã lược bỏ thông tin phiên, địa chỉ máy lab và dữ liệu tài khoản chi tiết.
