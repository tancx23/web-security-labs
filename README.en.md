# Web Security Labs · Executive summaries

**English** | [Tiếng Việt](summary.vi.md) · [Home](README.md) · [32 topics](README.md#topic-index)

**21 reports** · [Cross-site scripting (5)](#cross-site-scripting) · [Access Control (10)](#access-control) · [Path Traversal (6)](#path-traversal)

Each entry links to an impact summary and a technical report with evidence, remediation and SOC analysis.

## Cross-site scripting

| ID | Finding | Summary | Technical report |
| --- | --- | --- | --- |
| **XSS-05** | Firefox ran JavaScript when the pointer entered a search field that had acquired an unexpected event handler. | [Summary](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.en.md) | [Report](labs/xss/05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.md) |
| **XSS-04** | The scrolling feature treated URL data as part of a jQuery selector, leading to DOM XSS. | [Summary](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.en.md) | [Report](labs/xss/04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.md) |
| **XSS-03** | The **Back** link accepted an external address and a URL capable of running JavaScript. | [Summary](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.en.md) | [Report](labs/xss/03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.md) |
| **XSS-02** | The browser executed JavaScript when the blog rendered the search term with `innerHTML`. | [Summary](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/README.en.md) | [Report](labs/xss/02-dom-xss-in-innerhtml-sink-using-source-location-search/README.md) |
| **XSS-01** | The browser executed JavaScript when the search tracker treated a search term as HTML. | [Summary](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/README.en.md) | [Report](labs/xss/01-dom-xss-in-document-write-sink-using-source-location-search/README.md) |

## Access Control

AC-01 through AC-05 document unauthorized administrative actions. AC-06 through AC-08 confirm exposure of another user’s API key. Subsequent use of the key remains unverified. AC-09 and AC-10 cover password disclosure in chat transcripts and account pages.

| ID | Finding | Summary | Technical report |
| --- | --- | --- | --- |
| **AC-10** | My Account returned the administrator’s plaintext password to the session associated with `wiener`. | [Summary](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.en.md) | [Report](labs/access-control/10-user-id-controlled-by-request-parameter-with-password-disclosure/README.md) |
| **AC-09** | A Live Chat transcript exposed the plaintext password for the `carlos` account. | [Summary](labs/access-control/09-insecure-direct-object-references/README.en.md) | [Report](labs/access-control/09-insecure-direct-object-references/README.md) |
| **AC-08** | The redirect response body contained another account’s API key. | [Summary](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.en.md) | [Report](labs/access-control/08-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect/README.md) |
| **AC-07** | A profile identified by UUID exposed another user’s API key. | [Summary](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.en.md) | [Report](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.md) |
| **AC-06** | One session received private data from two accounts. | [Summary](labs/access-control/06-user-id-controlled-by-request-parameter/README.en.md) | [Report](labs/access-control/06-user-id-controlled-by-request-parameter/README.md) |
| **AC-05** | A non-admin session could list users and delete an account. | [Summary](labs/access-control/05-url-based-access-control-can-be-circumvented/README.en.md) | [Report](labs/access-control/05-url-based-access-control-can-be-circumvented/README.md) |
| **AC-04** | The email update feature let a user grant themselves administrator privileges. | [Summary](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.en.md) | [Report](labs/access-control/04-user-role-can-be-modified-in-user-profile/README.md) |
| **AC-03** | The server granted administrative access based on a role supplied by the browser. | [Summary](labs/access-control/03-user-role-controlled-by-request-parameter/README.en.md) | [Report](labs/access-control/03-user-role-controlled-by-request-parameter/README.md) |
| **AC-02** | An admin page with an unpredictable address still allowed unauthorized account deletion. | [Summary](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.en.md) | [Report](labs/access-control/02-unprotected-admin-functionality-with-unpredictable-url/README.md) |
| **AC-01** | The admin panel exposed usernames and allowed unauthorized account deletion. | [Summary](labs/access-control/01-unprotected-admin-functionality/README.en.md) | [Report](labs/access-control/01-unprotected-admin-functionality/README.md) |

## Path Traversal

All six reports document Linux account records in image service responses. To establish what reached the browser, compare the response body with the file the server actually read.

| ID | Finding | Summary | Technical report |
| --- | --- | --- | --- |
| **PT-06** | File extension checks failed to prevent disclosure of Linux account records. | [Summary](labs/path-traversal/06-file-extension-null-byte-bypass/README.en.md) | [Report](labs/path-traversal/06-file-extension-null-byte-bypass/README.md) |
| **PT-05** | Checking the path prefix failed to confine reads to the image directory. | [Summary](labs/path-traversal/05-validation-of-start-of-path/README.en.md) | [Report](labs/path-traversal/05-validation-of-start-of-path/README.md) |
| **PT-04** | Two responses shared a status code and media type. Only one contained a product image. | [Summary](labs/path-traversal/04-superfluous-url-decode/README.en.md) | [Report](labs/path-traversal/04-superfluous-url-decode/README.md) |
| **PT-03** | A single filename filtering pass left data outside the image directory exposed. | [Summary](labs/path-traversal/03-non-recursive-filter/README.en.md) | [Report](labs/path-traversal/03-non-recursive-filter/README.md) |
| **PT-02** | One request produced a file error. Another returned Linux account records. | [Summary](labs/path-traversal/02-absolute-path-bypass/README.en.md) | [Report](labs/path-traversal/02-absolute-path-bypass/README.md) |
| **PT-01** | A response labeled `image/jpeg` contained Linux account data. | [Summary](labs/path-traversal/01-simple-case/README.en.md) | [Report](labs/path-traversal/01-simple-case/README.md) |

## Remediation priorities

- **Cross-site scripting** · Use HTML attribute encoding when rendering the search term in the input field. Keep title selectors constant. Restrict the Back link to approved internal destinations. Render the term in the results heading with `textContent`. Create the tracking image with DOM APIs and set the search term with `URLSearchParams.set()`.
- **Access Control** · Enforce permissions on the server for each resource and operation. Restrict which profile fields users can update.
- **Path Traversal** · Restrict file access to the image directory and validate the resolved path before opening a file.

---

[Back to home](README.md) · [Tiếng Việt](summary.vi.md)
