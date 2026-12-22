# PT-03 · Product image service exposed Linux account information

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

In this PortSwigger **Path Traversal** lab, the product image service returned the contents of `/etc/passwd`. A single filename filtering pass failed to restrict file reads to the image directory.

**Evidence.** [Capture 3](evidence/PT-03-03-product-image.png) and [capture 6](evidence/PT-03-06-response.png) both show `200 OK` and `image/jpeg`. The first body contains JPEG data. The second contains Linux account records.

**Impact.** The response disclosed account names, IDs, home directories and login shells. The evidence does not establish plaintext password exposure or data modification.

**Priority action.** Serve images from a server-managed catalog and restrict the service's read permissions. Verify that valid images still load and that the service denies access to out-of-scope resources before reading them.

**Monitoring.** Correlate access logs with authorization decisions and file read outcomes. HTTP status and media type alone cannot establish disclosure.

**Status** · Disclosure confirmed in the lab. Remediation remains unverified.

[Evidence](README.md#evidence) · [Acceptance criteria](README.md#remediation-and-acceptance-criteria) · [SOC analysis](README.md#soc-analysis)
