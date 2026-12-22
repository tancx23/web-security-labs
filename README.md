# Web Security Labs

**English** | [Tiếng Việt](README.vi.md)

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC

I analyze HTTP evidence from PortSwigger training labs, assess the impact and propose fixes. Each report explains what a SOC analyst would need to verify a similar incident.

## Path Traversal reports

### PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

I compared a file error and a confirmed disclosure with a product image from an earlier run. The case explains why a SOC analyst needs the application’s access decision to interpret a file error.

[Technical report](labs/path-traversal/02-absolute-path-bypass/README.md) · [Executive summary](labs/path-traversal/02-absolute-path-bypass/README.en.md) · [View capture 3](labs/path-traversal/02-absolute-path-bypass/evidence/PT-02-03-response.png)

### PT-01 · File path traversal, simple case

I compared four responses in Burp Suite. Two returned `200 OK` and `image/jpeg`. One contained a product image. The other disclosed Linux account records.

[Technical report](labs/path-traversal/01-simple-case/README.md) · [Executive summary](labs/path-traversal/01-simple-case/README.en.md) · [View capture 4](labs/path-traversal/01-simple-case/evidence/PT-01-04-response.png)

## Topic index

These 32 topics organize my study plan. The Path Traversal folder contains two reports. The remaining topic folders contain review questions.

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
