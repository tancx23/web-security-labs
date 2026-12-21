# Lab 01 · File path traversal, simple case

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

**The product image service returned Linux account records from `/etc/passwd` while labeling the response as a JPEG.** I confirmed the disclosure by comparing the response bodies in four Burp Suite captures. The status code and media type were identical for the valid image and the exposed file.

| Scope | Details |
| --- | --- |
| Environment | [PortSwigger Web Security Academy](https://portswigger.net/web-security/file-path-traversal/lab-simple) · Training lab |
| Affected feature | Product image delivery · `GET /image` · `filename` parameter |
| Classification | [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Evidence | Burp Suite Proxy HTTP history and Repeater, captures 1–4 |
| Status | Disclosure confirmed in the lab · Remediation unverified |

## Evidence

The image service should return only authorized product images. Capture 1 shows the expected behavior. Capture 4 shows where that boundary failed.

| Capture | HTTP status | Declared type | Content-Length | Observed response body |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-01-01-product-image.png) | 200 OK | `image/jpeg` | 166,515 | Binary JPEG data for product image `9.jpg` |
| [2](evidence/PT-01-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-01-03-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [4](evidence/PT-01-04-response.png) | 200 OK | `image/jpeg` | 2,316 | Plain-text Linux account records |

### Capture 1 · Expected product image

Burp shows a JPEG response with binary data after the headers. The table uses the `Content-Length` value of 166,515 bytes. Burp’s HTTP history separately lists 166,611 in the Length column.

![Burp Proxy response showing HTTP 200, image/jpeg, Content-Length 166515 and the start of the binary image body](evidence/PT-01-01-product-image.png)

### Captures 2 and 3 · File errors

Both responses returned the same 14-byte JSON error. These errors establish that two requests failed. They do not tell us whether the application enforced a directory restriction.

| Capture 2 | Capture 3 |
| --- | --- |
| ![Capture 2 showing HTTP 400 and No such file](evidence/PT-01-02-file-error.png) | ![Capture 3 showing HTTP 400 and No such file](evidence/PT-01-03-file-error.png) |

### Capture 4 · Account records labeled as a JPEG

The server again declared `image/jpeg` and returned `200 OK`. A legitimate thumbnail could also be 2,316 bytes, so the size alone would be inconclusive.

![Capture 4 in Burp Repeater. The JPEG response header and plain-text system account records appear in the same response.](evidence/PT-01-04-response.png)

**What confirmed the disclosure?** Starting at line 6, the body contains plain-text records with seven colon-separated fields. Each record includes an account name, password placeholder, user and group IDs, description, home directory and login shell. This structure matches the Linux account file `/etc/passwd`.

> All four images show excerpts from the Burp Suite response pane. Capture 4 includes only standard system entries. The request pane, session cookie, lab hostname and lab-specific user records are omitted.

## Impact and root cause

**Confirmed impact.** The service disclosed local account names, numeric IDs, home directories and login shells. The password field displayed a placeholder. The captures provide no evidence of plaintext password disclosure, file modification or command execution.

**Likely cause.** The service failed to limit the file it returned to the permitted image collection. Source code and server logs were unavailable, so the exact path resolution logic and the service account's wider read permissions remain unknown.

## Remediation and acceptance criteria

The following checks are proposed for the application owner. All remain pending.

| Recommended change | Evidence required to close the finding |
| --- | --- |
| Map each image ID to an approved catalog entry and check access before opening the file. | A valid request returns the correct product image. A request for an unapproved resource returns no file content. |
| If filenames remain necessary, resolve the actual file location, including symbolic links, and enforce the allowed directory boundary with filesystem APIs. | Application tests show that resources outside the allowed directory are rejected before any file read. |
| Limit the image service's filesystem access to its required assets. | A permissions review confirms the service cannot read unrelated files in the deployment environment. |
| Record resource decisions without storing sensitive request data. | An analyst can trace a denied request across logs using a request ID, with no session values or raw response bodies in the events. |

## SOC analysis

A rule based on `200 OK` and `image/jpeg` would treat captures 1 and 4 alike. The missing evidence in ordinary access logs is **which resource the application actually served**.

I would correlate the access log and application event using a server-generated request ID. The application should record the resource classification, authorization outcome and whether it returned file data. These are proposed fields, unavailable in the four captures.

| Correlated evidence | Analyst decision |
| --- | --- |
| Approved image, access allowed, valid image returned | Consistent with normal delivery, including small thumbnails. |
| Access denied before the file read, no file content returned | Record the denial. Check related events before escalating. |
| A resource outside the approved image collection was read and its contents returned | Escalate for disclosure review and determine the scope of affected resources. |
| Only a status code, content type and byte count are available | Keep the outcome unconfirmed until application evidence is available. |

## References

- [PortSwigger · Preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
