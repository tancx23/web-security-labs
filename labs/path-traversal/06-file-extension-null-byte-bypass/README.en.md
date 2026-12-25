# PT-06 · File extension validation failed to prevent data disclosure

**English** | [Tiếng Việt](summary.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

The product image service sent Linux account metadata to the client. [Capture 1](evidence/PT-06-01-product-image.png) and [capture 3](evidence/PT-06-03-response.png) show identical HTTP status and media type. Only the latter contains account records. The [separate error response](evidence/PT-06-02-file-error.png) establishes that one request returned no file data.

**Impact.** The response exposed account names, user and group IDs, home directories and login shells. The visible records contain no plaintext passwords or password hashes.

**Priority action.** Map image IDs to approved objects. Reject ambiguous filenames before accessing storage and ensure the service opens only the authorized file.

**Acceptance criteria.** Valid images remain available. Invalid input triggers no file read. Delivery logs identify the authorized object, the object actually served and the transfer outcome.

[Evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
