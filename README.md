# Web Security Labs

**English** | [Tiếng Việt](README.vi.md)

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC

These reports analyze HTTP evidence from PortSwigger training labs, assess impact and recommend fixes. Each report also identifies the data a SOC analyst would need to verify a similar incident.

## Path Traversal reports

### PT-06 · File path traversal, validation of file extension with null byte bypass

Three responses show the limits of extension checks. The report compares a JPEG, an error message and a response containing Linux account records.

[Technical report](labs/path-traversal/06-file-extension-null-byte-bypass/README.md) · [Executive summary](labs/path-traversal/06-file-extension-null-byte-bypass/README.en.md) · [View capture 3](labs/path-traversal/06-file-extension-null-byte-bypass/evidence/PT-06-03-response.png)

### PT-05 · File path traversal, validation of start of path

The service checked the path prefix and still exposed Linux account data. The report compares two responses and explains how to verify which file the service opened.

[Technical report](labs/path-traversal/05-validation-of-start-of-path/README.md) · [Executive summary](labs/path-traversal/05-validation-of-start-of-path/README.en.md) · [View capture 2](labs/path-traversal/05-validation-of-start-of-path/evidence/PT-05-02-response.png)

### PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode

Two responses shared the same status and media type. Their bodies revealed a product image in one case and Linux account records in the other. The report examines how to verify what reached the client.

[Technical report](labs/path-traversal/04-superfluous-url-decode/README.md) · [Executive summary](labs/path-traversal/04-superfluous-url-decode/README.en.md) · [View capture 7](labs/path-traversal/04-superfluous-url-decode/evidence/PT-04-07-response.png)

### PT-03 · File path traversal, traversal sequences stripped non-recursively

The report links the browser’s product image reference to four HTTP responses and documents a Linux account data disclosure despite non-recursive filtering.

[Technical report](labs/path-traversal/03-non-recursive-filter/README.md) · [Executive summary](labs/path-traversal/03-non-recursive-filter/README.en.md) · [View capture 6](labs/path-traversal/03-non-recursive-filter/evidence/PT-03-06-response.png)

### PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

The product image service exposed Linux account records. The report examines the evidence in the response body and explains why an HTTP 400 error alone cannot establish that the service denied access.

[Technical report](labs/path-traversal/02-absolute-path-bypass/README.md) · [Executive summary](labs/path-traversal/02-absolute-path-bypass/README.en.md) · [View capture 3](labs/path-traversal/02-absolute-path-bypass/evidence/PT-02-03-response.png)

### PT-01 · File path traversal, simple case

Two of the four responses captured in Burp Suite shared the same `200 OK` status and `image/jpeg` media type. One contained a product image. The other disclosed Linux account records.

[Technical report](labs/path-traversal/01-simple-case/README.md) · [Executive summary](labs/path-traversal/01-simple-case/README.en.md) · [View capture 4](labs/path-traversal/01-simple-case/evidence/PT-01-04-response.png)

## Topic index

The study plan covers 32 topics. The Path Traversal folder contains six reports. The remaining topic folders contain review questions.

### Server-side (14)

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

### Client-side (6)

- [Cross-site scripting (XSS)](labs/xss/)
- [Cross-site request forgery (CSRF)](labs/csrf/)
- [Cross-origin resource sharing (CORS)](labs/cors/)
- [Clickjacking](labs/clickjacking/)
- [DOM-based vulnerabilities](labs/dom-based/)
- [WebSockets](labs/websockets/)

### Advanced (12)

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

[Academy topics](https://portswigger.net/web-security/all-topics)
