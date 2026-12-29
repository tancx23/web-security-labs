# Web Security Labs

**English** | [Tiếng Việt](README.vi.md)

**[tancx23](https://github.com/tancx23)** · PortSwigger Web Security Academy · Burp Suite · Chrome DevTools · Firefox DevTools · SOC

These PortSwigger Web Security Academy reports examine HTTP requests, responses and browser behavior. Each report describes the impact, recommends a fix and identifies the evidence a SOC analyst would need to verify a similar incident.

[All 21 summaries](README.en.md) · [Cross-site scripting](#cross-site-scripting-reports) · [Access Control](#access-control-reports) · [Path Traversal](#path-traversal-reports) · [32 topics](#topic-index)

## Cross-site scripting reports

### XSS-05 · Reflected XSS into attribute with angle brackets HTML-encoded

The blog displays the search term in both the results heading and the search field. Two Firefox captures show how the field’s attributes changed and confirm JavaScript execution when the pointer entered the field.

[Technical report](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.md) · [Executive summary](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.en.md) · [Evidence](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/evidence/) · [SPL](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/spl/search-attribute-review.spl) · [KQL](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/kql/search-attribute-review.kql)

### XSS-04 · DOM XSS in jQuery selector sink using a hashchange event

The home page uses the URL fragment to scroll to a post. The report examines how jQuery handles the title, what Firefox displayed and why analysts need browser events to verify the behavior.

[Technical report](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.md) · [Executive summary](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.en.md) · [Evidence](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/evidence/) · [SPL](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/spl/fragment-print-review.spl) · [KQL](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/kql/fragment-print-review.kql)

### XSS-03 · DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

The feedback page takes its **Back** link destination from `returnPath`. The report compares the browser’s link preview with the live `href` attribute and explains the risk of accepting an unchecked URL scheme.

[Technical report](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.md) · [Executive summary](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.en.md) · [Evidence](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/evidence/) · [SPL](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/spl/return-path-review.spl) · [KQL](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/kql/return-path-review.kql)

### XSS-02 · DOM XSS in `innerHTML` sink using source `location.search`

The blog rendered the search term as an HTML element in the results heading. Two Firefox captures distinguish a change in DOM structure from JavaScript execution. The report shows how to display the term as text with `textContent`.

[Technical report](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/README.md) · [Executive summary](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/README.en.md) · [Evidence](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/evidence/) · [SPL](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/spl/search-review.spl) · [KQL](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/kql/search-review.kql)

### XSS-01 · DOM XSS in `document.write` sink using source `location.search`

The search tracker passed a term from `location.search` to `document.write()` as part of an HTML string. Two Chrome DevTools captures show how the DOM changed and confirm JavaScript execution. The report explains why HTTP status alone cannot establish what ran in the browser.

[Technical report](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/README.md) · [Executive summary](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/README.en.md) · [Evidence](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

## Access Control reports

### AC-10 · User ID controlled by request parameter with password disclosure

My Account returned the administrator’s plaintext password to the session associated with `wiener`. The report compares the HTML response with the rendered page and the confirmed account deletion in the lab.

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

The study plan covers 32 topics. The 21 reports span three categories — Cross-site scripting (5), Access Control (10) and Path Traversal (6).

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

- [Cross-site scripting (XSS)](labs/xss/README.md)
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
