# Web Security Labs

**English** | [Tiếng Việt](README.vi.md)

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · SOC

These reports analyze HTTP evidence from PortSwigger training labs, assess impact and recommend fixes. Each report also identifies the data a SOC analyst would need to verify a similar incident.

[All 16 summaries](README.en.md) · [Access Control](#access-control-reports) · [Path Traversal](#path-traversal-reports) · [32 topics](#topic-index)

## Authentication

AUTH-01 demonstrates username enumeration via distinct login error messages and response lengths, followed by automated password brute-force.

| ID | Finding | Summary | Technical report |
| --- | --- | --- | --- |
| **AUTH-03** | Empty `temp-forgot-password-token` allowed resetting `carlos`'s password to `11111` via `username` parameter. | [Summary](labs/authentication/03-password-reset-broken-logic/README.en.md) | [Report](labs/authentication/03-password-reset-broken-logic/README.md) |
| **AUTH-02** | Direct navigation to `/my-account` after `POST /login` bypassed `/login2` 2FA verification for `carlos`. | [Summary](labs/authentication/02-2fa-simple-bypass/README.en.md) | [Report](labs/authentication/02-2fa-simple-bypass/README.md) |
| **AUTH-01** | `POST /login` returned `Incorrect password` (3354 bytes) for valid user `ao` vs `Invalid username` (3352 bytes), enabling brute-force of `abc123`. | [Summary](labs/authentication/01-username-enumeration-via-different-responses/README.en.md) | [Report](labs/authentication/01-username-enumeration-via-different-responses/README.md) |

## Access Control reports

### AC-10 · User ID controlled by request parameter with password disclosure

My Account returned the administrator’s plaintext password to the session associated with `wiener`.The report compares the HTML response with the rendered page and the confirmed account deletion in the lab.

[Technical report](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.md) · [Executive summary](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.en.md) · [Evidence](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.md#technical-analysis-and-evidence) · [SPL](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/spl/profile-password-exposure.spl) · [KQL](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/kql/profile-password-exposure.kql)

### AC-09 · Insecure direct object references

A Live Chat transcript exposed the plaintext password for the `carlos` account. The session received another user’s conversation. The My Account page confirmed successful login.

[Technical report](labs/access-control/09-insecure-direct-object-references/README.md) · [Executive summary](labs/access-control/09-insecure-direct-object-references/README.en.md) · [Evidence](labs/access-control/09-insecure-direct-object-references/README.md#technical-analysis-and-evidence) · [SPL](labs/access-control/09-insecure-direct-object-references/spl/transcript-access-review.spl) · [KQL](labs/access-control/09-insecure-direct-object-references/kql/transcript-access-review.kql)

### AC-08 · User ID controlled by request parameter with data leakage in redirect

Two profiles reached the same authenticated session. The report compares the HTML recorded in Burp Suite with the browser view and explains how a redirect can disclose an API key.

[Technical report](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.md) · [Executive summary](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.en.md) · [Evidence](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.md#technical-analysis-and-evidence) · [SPL](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/spl/redirect-disclosure-review.spl) · [KQL](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/kql/redirect-disclosure-review.kql)

### AC-07 · User ID controlled by request parameter, with unpredictable user IDs

The server returned two private profiles to one authenticated session, exposing another user’s API key. The report explains why UUIDs still require an authorization check and how to review cross-account reads in SPL and KQL.

[Technical report](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.md) · [Executive summary](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.md#1-executive-summary) · [SPL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/spl/profile-access-review.spl) · [Evidence](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/evidence/) · [KQL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/kql/profile-access-review.kql)

### AC-06 · IDOR exposed another user’s API key

Two responses in the same authenticated session exposed different users’ profiles. The evidence confirms disclosure of another user’s API key. Subsequent use of that key remains unverified.

[Technical report](labs/access-control/06-user-id-controlled-by-request-parameter/README.md) · [Executive summary](labs/access-control/06-user-id-controlled-by-request-parameter/README.en.md) · [Compare profiles](labs/access-control/06-user-id-controlled-by-request-parameter/README.md#technical-analysis-and-evidence) · [Executive summary (VI)](labs/access-control/06-user-id-controlled-by-request-parameter/summary.vi.md) · [SPL](labs/access-control/06-user-id-controlled-by-request-parameter/spl/profile-access-review.spl)

### AC-05 · Broken access control exposed the user list and allowed account deletion

A session without administrative privileges viewed two usernames and deleted one account. The report compares the account list before and after deletion and identifies the logs needed to verify the authorization decision.

[Technical report](labs/access-control/05-url-based-access-control-can-be-circumvented/README.md) · [Executive summary](labs/access-control/05-url-based-access-control-can-be-circumvented/README.en.md) · [Evidence](labs/access-control/05-url-based-access-control-can-be-circumvented/evidence/AC-05-07-result.webp) · [SPL](labs/access-control/05-url-based-access-control-can-be-circumvented/spl/)

### AC-04 · User role can be modified in user profile

The email update feature allowed a standard user to grant themselves administrative privileges. Two captures show the user list before and after the application confirmed the deletion of another account.

[Technical report](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.md) · [Executive summary](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.en.md) · [Evidence](labs/access-control/04-user-role-can-be-modified-in-user-profile/evidence/AC-04-02-result.webp) · [SPL](labs/access-control/04-user-role-can-be-modified-in-user-profile/spl/)

### AC-03 · User role controlled by request parameter

The application trusted a role supplied by the browser. The report compares the account identity with the administrative actions the application allowed.

[Technical report](labs/access-control/03-user-role-controlled-by-request-parameter/README.md) · [Executive summary](labs/access-control/03-user-role-controlled-by-request-parameter/README.en.md) · [Evidence](labs/access-control/03-user-role-controlled-by-request-parameter/evidence/AC-03-05-result.webp) · [SPL](labs/access-control/03-user-role-controlled-by-request-parameter/spl/)

### AC-02 · Unprotected admin functionality with unpredictable URL

The storefront hid the admin link, yet the application still displayed user records and accepted a deletion.

[Technical report](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.md) · [Executive summary](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.en.md) · [Evidence](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/evidence/AC-02-03-solved.webp) · [SPL](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/spl/)

### AC-01 · Unprotected admin functionality

The application exposed account names and allowed a user to be deleted. The report separates the disclosure of a page location from the missing authorization checks.

[Technical report](labs/access-control/01-unprotected-admin-functionality/README.md) · [Executive summary](labs/access-control/01-unprotected-admin-functionality/README.en.md) · [Evidence](labs/access-control/01-unprotected-admin-functionality/evidence/AC-01-02-lab-solved.webp) · [SPL](labs/access-control/01-unprotected-admin-functionality/spl/)

## Path Traversal reports

### PT-06 · File path traversal, validation of file extension with null byte bypass

Three responses show the limits of extension checks. The report compares a JPEG, an error message and a response containing Linux account records.

[Technical report](labs/path-traversal/06-file-extension-null-byte-bypass/README.md) · [Executive summary](labs/path-traversal/06-file-extension-null-byte-bypass/README.en.md) · [Evidence](labs/path-traversal/06-file-extension-null-byte-bypass/evidence/PT-06-03-response.png)

### PT-05 · File path traversal, validation of start of path

The service checked the path prefix and still exposed Linux account data. The report compares two responses and explains how to verify which file the service opened.

[Technical report](labs/path-traversal/05-validation-of-start-of-path/README.md) · [Executive summary](labs/path-traversal/05-validation-of-start-of-path/README.en.md) · [Evidence](labs/path-traversal/05-validation-of-start-of-path/evidence/PT-05-02-response.png)

### PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode

Two responses shared the same status and media type. Their bodies revealed a product image in one case and Linux account records in the other. The report examines how to verify what reached the client.

[Technical report](labs/path-traversal/04-superfluous-url-decode/README.md) · [Executive summary](labs/path-traversal/04-superfluous-url-decode/README.en.md) · [Evidence](labs/path-traversal/04-superfluous-url-decode/evidence/PT-04-07-response.png)

### PT-03 · File path traversal, traversal sequences stripped non-recursively

The report links the browser’s product image reference to four HTTP responses and documents a Linux account data disclosure despite non-recursive filtering.

[Technical report](labs/path-traversal/03-non-recursive-filter/README.md) · [Executive summary](labs/path-traversal/03-non-recursive-filter/README.en.md) · [Evidence](labs/path-traversal/03-non-recursive-filter/evidence/PT-03-06-response.png)

### PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

The product image service exposed Linux account records. The report examines the evidence in the response body and explains why an HTTP 400 error alone cannot establish that the service denied access.

[Technical report](labs/path-traversal/02-absolute-path-bypass/README.md) · [Executive summary](labs/path-traversal/02-absolute-path-bypass/README.en.md) · [Evidence](labs/path-traversal/02-absolute-path-bypass/evidence/PT-02-03-response.png)

### PT-01 · File path traversal, simple case

Two of the four responses captured in Burp Suite shared the same `200 OK` status and `image/jpeg` media type. One contained a product image. The other disclosed Linux account records.

[Technical report](labs/path-traversal/01-simple-case/README.md) · [Executive summary](labs/path-traversal/01-simple-case/README.en.md) · [Evidence](labs/path-traversal/01-simple-case/evidence/PT-01-04-response.png)

## Topic index

The study plan covers 32 topics. The 16 reports are grouped into Access Control (10) and Path Traversal (6).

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
