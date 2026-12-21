# File path traversal, simple case

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [PortSwigger Web Security Academy](https://portswigger.net/web-security/file-path-traversal/lab-simple) · [CWE-22](https://cwe.mitre.org/data/definitions/22.html)

**The product image service disclosed Linux account records from `/etc/passwd` in the lab.** The response carried the same HTTP status and media type as a valid product image. The response body established the disclosure.

## Evidence

I compared four Burp Suite captures of the image service. The sizes below come from the HTTP `Content-Length` header.

| Capture | HTTP status | Declared media type | Bytes | Observed body |
| --- | --- | --- | ---: | --- |
| 1 | 200 OK | `image/jpeg` | 166,515 | JPEG data for a product image |
| 2 | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| 3 | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| 4 | 200 OK | `image/jpeg` | 2,316 | Text records consistent with the Linux account file |

Capture 4 contained a repeating sequence of account names, password placeholders, user and group IDs, descriptions, home directories and login shells. The two errors establish only that those individual requests failed.

## Impact and limitations

The service exposed account metadata outside the image directory. The captures show no plaintext passwords, file modification or command execution. The behavior is consistent with inadequate path restrictions. The exact implementation remains unverified without source code.

## Recommended changes

- Accept an image ID and resolve it against a server-side catalog. Check authorization before reading the file.
- If filenames are required, restrict them to approved entries. Resolve symbolic links and use a path-aware containment check against the image directory.
- Isolate the image store and limit the service account’s read permissions to required resources.

## Acceptance criteria for a fix

These checks describe the expected behavior after remediation. The supplied captures do not establish whether a fix has been deployed.

- [ ] An approved image decodes correctly and belongs to the requested product.
- [ ] The service denies access to files outside the catalog or permitted directory before reading them. The response contains no file data or internal paths.
- [ ] Application logs record a request ID and a reason for each denial without storing session cookies.

## SOC perspective

Status and media type alone would group captures 1 and 4 together. Log the resource ID and authorization decision in the application, then correlate them with access logs by request ID. Response size can support triage, but legitimate images also vary in size.

---

This report summarizes four lab screenshots. Session information, lab hostnames, query strings and individual account records have been omitted.

[PortSwigger prevention guidance](https://portswigger.net/web-security/file-path-traversal#how-to-prevent-a-path-traversal-attack) · [MITRE CWE-22](https://cwe.mitre.org/data/definitions/22.html)
