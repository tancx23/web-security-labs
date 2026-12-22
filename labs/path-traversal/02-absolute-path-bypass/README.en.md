# PT-02 · Product image service disclosed system account data

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

A product image service in a PortSwigger training lab returned Linux account records. One response contained a file error. The other disclosed account data under the same status and media type as a legitimate JPEG from an earlier run. The text in the response body confirmed the disclosure.

**Impact.** The service revealed account names, IDs, home directories and login shells. The evidence does not establish password disclosure, file modification or command execution.

**Priority action.** Limit the service to a server-managed catalog of authorized images. Verify that it checks the final resource before reading a file and can still serve valid images.

**Monitoring.** Record the resource category and access decision against a request ID. This helps analysts distinguish missing images, prevented access and actual disclosures without collecting response bodies.

**Status** · Confirmed in the lab. Remediation remains unverified.

[Review the three captures](README.md#evidence) · [Acceptance criteria](README.md#remediation-and-acceptance-criteria) · [SOC analysis](README.md#soc-analysis)
