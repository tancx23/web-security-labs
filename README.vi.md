# Web Security Labs

[English](README.md) | **Tiếng Việt**

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC

Tôi phân tích bằng chứng HTTP từ các bài thực hành của PortSwigger, đánh giá tác động và đề xuất cách khắc phục. Mỗi báo cáo có phần riêng về những dữ liệu SOC cần để xác minh sự cố.

## Báo cáo nổi bật

### PT-01 · Lỗi Path Traversal trong chức năng tải ảnh sản phẩm

Tôi đối chiếu bốn phản hồi trong Burp Suite. Hai phản hồi đều có mã `200 OK` và kiểu `image/jpeg`. Một phản hồi chứa ảnh sản phẩm, phản hồi còn lại chứa dữ liệu tài khoản Linux.

[Báo cáo kỹ thuật](labs/path-traversal/01-simple-case/README.vi.md) · [Tóm tắt](labs/path-traversal/01-simple-case/summary.vi.md) · [Xem ảnh 4](labs/path-traversal/01-simple-case/evidence/PT-01-04-response.png)

## Danh mục chủ đề

Mục lục gồm 32 chủ đề trong kế hoạch học tập. PT-01 là báo cáo đầu tiên. Các thư mục khác có câu hỏi định hướng phân tích.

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
