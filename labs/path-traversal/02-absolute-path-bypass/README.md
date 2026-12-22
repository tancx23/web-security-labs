# PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

The product image service returned the contents of `/etc/passwd` on the Linux server. The response declared `Content-Type: image/jpeg`, yet its body contained local account records.

| Scope | Details |
| --- | --- |
| Environment | PortSwigger Web Security Academy · Training lab |
| Feature | Product image delivery · `GET /image` |
| PortSwigger topic | Path Traversal |
| Lab variant | File path traversal involving an absolute path |
| MITRE CWE mapping | [CWE-36 · Absolute Path Traversal](https://cwe.mitre.org/data/definitions/36.html), a subtype of [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Finding | Confirmed disclosure of local account metadata |
| Remediation | Proposed controls, pending verification |

## Evidence

| Capture | HTTP status | Content-Type | Content-Length (bytes) | Response body |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-02-01-product-image.png) | 200 OK | `image/jpeg` | 146,454 | Binary image data with an Exif marker |
| [2](evidence/PT-02-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-02-03-response.png) | 200 OK | `image/jpeg` | 2,316 | Plain-text Linux account records |

### Capture 1 · Normal product image response

The service returned `200 OK` and `Content-Type: image/jpeg` for the product image `10.jpg`. The binary data and `Exif` marker on line 6 are consistent with a JPEG image. This response serves as a baseline for capture 3.

![Burp response for the reference image showing HTTP 200 and an Exif marker](evidence/PT-02-01-product-image.png)

### Capture 2 · HTTP 400 for a relative path

The service returned `400 Bad Request` for the relative path. The response body contained only the JSON string `"No such file"`.

The lab description states that the application blocks parent-directory references. This restriction could explain the error. The message alone cannot distinguish a policy denial from a failed file lookup.

![HTTP 400 with a JSON response containing No such file](evidence/PT-02-02-file-error.png)

### Capture 3 · Product image service disclosed the contents of `/etc/passwd`

In this PortSwigger **Path Traversal** lab, the product image service mishandled an absolute path and disclosed the contents of `/etc/passwd` on the Linux server.

Captures 1 and 3 both show `200 OK` and `Content-Type: image/jpeg`. The difference lies in the response body. Starting at line 6 in capture 3, each record contains seven colon-separated fields. The account names, user and group IDs, home directories and login shells match the structure of `/etc/passwd`.

![The same response shows HTTP 200, image/jpeg and Linux system account records directly below the headers](evidence/PT-02-03-response.png)

## Impact and root cause

**Impact.** The service exposed local account information on the Linux server. The `x` in the password field is a placeholder. The evidence does not establish plaintext password disclosure, file modification or command execution.

**Root cause.** The application failed to confine the file it opened to the approved image directory. Input filtering addresses only certain path formats. The application must also verify the file’s resolved location before reading it.

## Remediation and acceptance criteria

The following three controls require verification after implementation.

| Recommended change | Acceptance criterion |
| --- | --- |
| Accept an image ID and map it to an approved resource on the server. | Valid products display the correct image. An unknown ID returns no file content. |
| If the service must accept paths, reject absolute paths and check the resolved location, including symbolic links, before opening the file. | Every resource outside the approved directory is denied before any read. |
| Restrict the service account’s read permissions to the resources it needs. | A permissions review confirms that the image service cannot read unrelated system files. |

## SOC analysis

Captures 1 and 3 share the same HTTP status and `Content-Type`. To identify the resource the service returned, SOC analysts can correlate access logs and application events by `request_id`.

| Correlated evidence | Triage decision |
| --- | --- |
| HTTP 400 with no reason recorded by the application | Leave the cause open. A missing catalog image could explain the error. |
| The application denied the request before opening the file and returned no file data | Record a prevented access attempt and review related events. |
| The service read a resource outside the catalog and delivered its contents | Escalate for disclosure review and identify other affected resources. |

Record the resource category, access decision, reason and delivery outcome. Exclude session values and raw file contents from routine logs.

## References

- [PortSwigger · Preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-36 – Absolute Path Traversal](https://cwe.mitre.org/data/definitions/36.html)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
