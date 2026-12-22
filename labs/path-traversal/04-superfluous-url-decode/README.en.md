# PT-04 · Product image service exposed Linux account data

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

The PortSwigger lab’s product image service returned Linux account records from `/etc/passwd`. [Capture 3](evidence/PT-04-03-product-image.png) and [capture 7](evidence/PT-04-07-response.png) both show `200 OK` and `image/jpeg`. The account records in the body of capture 7 confirm that system data reached the client.

**Impact.** The disclosed records include account names, numeric identifiers, home directories and login shells. The evidence does not establish password exposure or account compromise.

**Priority action.** Restrict delivery to a catalog of approved images. Ensure that URL processing preserves the identity of the authorized resource through the file open. Review caches and remove incorrect responses.

**Acceptance criteria.** Valid images continue to load. The service denies out-of-scope objects before reading and prevents cached copies from reaching clients. Logs link each request to the authorization decision and delivery outcome.

[Review the evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
