# PT-05 · A path prefix check failed to confine access to product images

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

The application used a path prefix check to restrict file delivery. The product image service nevertheless sent Linux account records to the client.

[Capture 1](evidence/PT-05-01-product-image.png) shows a normal JPEG response. [Capture 2](evidence/PT-05-02-response.png) shows data from `/etc/passwd` under the same HTTP status and media type. The disclosed records include account names, user and group IDs, home directories and login shells. No plaintext passwords appear in the records shown.

**Priority action.** Use server-managed image IDs and confine the service’s read access to image storage. Authorization must cover the file actually opened after path resolution.

**Acceptance criteria.** Valid images still load, the service denies out-of-scope files before reading, and logs allow analysts to match the approved resource to the content delivered.

[Evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
