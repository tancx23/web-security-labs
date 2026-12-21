# Web Security Labs

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC analysis

I document web security findings from controlled labs and connect them to the evidence a SOC analyst would need to investigate a similar event. Each report explains what the evidence establishes, what remains uncertain and how to verify a fix.

[Featured report](labs/path-traversal/01-simple-case/README.md) · [Topic index](#topic-index) · [Report template](templates/report.md)

## Featured case study · Path traversal

**How did a response labeled as a JPEG reveal Linux account data?**

I compared four HTTP responses in Burp Suite. Two shared the same status and declared media type, yet their contents differed.

| Observation | Product image | File disclosure |
| --- | --- | --- |
| HTTP status | 200 OK | 200 OK |
| Content-Type | `image/jpeg` | `image/jpeg` |
| Content-Length | 166,515 bytes | 2,316 bytes |
| Response body | JPEG data | Linux account records |

The response body confirmed the disclosure. To distinguish these events in production logs, I would record the resource ID and authorization decision, then correlate them with the access log using a request ID.

**[Read the full report](labs/path-traversal/01-simple-case/README.md)** · [Executive summary](labs/path-traversal/01-simple-case/README.en.md)

## Topic index

The 32 topics below organize my study plan. Each folder contains review questions or published reports. The featured case study is the first completed report.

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

[Academy topic directory](https://portswigger.net/web-security/all-topics) · [Writing a report](templates/README.md)

All examples come from training environments. I omit session data, private hostnames and individual account records from public reports.
