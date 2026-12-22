# PT-02 · File path traversal, traversal sequences blocked with absolute path bypass

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

**The product image service returned Linux account records under a JPEG content type.** I confirmed the disclosure by reading the response body in Burp Suite. A separate request returned a file error, leaving the reason for that failure unresolved.

| Scope | Details |
| --- | --- |
| Environment | PortSwigger Web Security Academy · Training lab |
| Feature | Product image delivery · `GET /image` |
| Classification | [CWE-22 · Path Traversal](https://cwe.mitre.org/data/definitions/22.html) |
| Finding | Confirmed disclosure of local account metadata |
| Remediation | Proposed controls, pending verification |

## Evidence

Captures 2 and 3 came from the same lab instance. I included capture 1 from an earlier run to show how a normal image response looks. The numbers identify exhibits across the two runs.

| Capture | HTTP status | Declared type | Bytes¹ | Observed body |
| :---: | --- | --- | ---: | --- |
| [1](evidence/PT-02-01-product-image.png) | 200 OK | `image/jpeg` | 146,454 | Binary image data with an Exif marker |
| [2](evidence/PT-02-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-02-03-response.png) | 200 OK | `image/jpeg` | 2,316 | Plain-text Linux account records |

¹ Sizes come from the HTTP `Content-Length` header. The public excerpts omit the request pane, session cookies, lab hostname and lab-specific user entries.

### Capture 1 · Product image from an earlier run

The body of the response for `10.jpg` begins with binary data. Line 6 contains the Exif marker, consistent with a JPEG image.

![Burp response for the reference image showing HTTP 200 and an Exif marker](evidence/PT-02-01-product-image.png)

### Capture 2 · What the error tells us

Burp displays a 14-byte JSON error. A missing file and an access denial can look alike to the client. I could confirm that this response contained no file data. The screenshot alone cannot tell me which server-side check produced the error.

![HTTP 400 with a JSON response containing No such file](evidence/PT-02-02-file-error.png)

### Capture 3 · Why I classified this as a disclosure

The response again declares `image/jpeg`. Starting at line 6, each visible line follows the seven-field structure of a Linux account record. The repeated fields include account names, user and group IDs, home directories and login shells. This matches the contents of `/etc/passwd`.

![The same response shows HTTP 200, image/jpeg and Linux system account records directly below the headers](evidence/PT-02-03-response.png)

The body provides the decisive evidence. A 2,316-byte product thumbnail could be legitimate. Neither the byte count nor the success code identifies the returned resource.

## Impact and root cause

**Confirmed impact.** The service disclosed local account metadata. The `x` in the password field is a placeholder. The captures provide no evidence of plaintext password exposure, file modification or command execution.

**Control failure.** The service returned a file outside the product image collection. Filtering text in a filename cannot guarantee that the file the server ultimately opens belongs to the approved collection. The available evidence does not establish the exact filtering logic or the full extent of the service account’s file permissions.

## Remediation and acceptance criteria

The application owner should verify each control before closing the finding.

| Recommended change | Acceptance criterion |
| --- | --- |
| Accept an image ID and map it to an approved resource on the server. | Valid products display the correct image. An unknown ID returns no file content. |
| If the service must accept paths, reject absolute paths and check the resolved location, including symbolic links, before opening the file. | Every resource outside the approved directory is denied before any read. |
| Restrict the service account’s read permissions to the resources it needs. | A permissions review confirms that the image service cannot read unrelated system files. |

## SOC analysis

I would use a server-generated request ID to correlate access logs with application events. The table describes the signals I would look for in production. The screenshots do not contain those logs.

| Correlated evidence | Triage decision |
| --- | --- |
| HTTP 400 with no reason recorded by the application | Leave the cause open. A missing catalog image could explain the error. |
| The application denied the request before opening the file and returned no file data | Record a prevented access attempt and review related events. |
| The service read a resource outside the catalog and delivered its contents | Escalate for disclosure review and identify other affected resources. |

Record the resource category, access decision, reason and delivery outcome. Exclude session values and raw file contents from routine logs.

## References

- [PortSwigger · Preventing path traversal](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack)
- [MITRE · CWE-22](https://cwe.mitre.org/data/definitions/22.html)
