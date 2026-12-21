# File path traversal, simple case

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Full report](README.md)

## Executive summary

A product image service in a PortSwigger training lab returned Linux account records. Both the legitimate image and the disclosed file arrived with HTTP status `200 OK` and media type `image/jpeg`. The difference was visible in the response body.

**Impact.** The response exposed account names, numeric identifiers, home directories and login shells. The available evidence does not establish password disclosure or command execution.

**Recommended action.** Map approved image IDs to files on the server and limit the service account to the files it needs. Record authorization decisions with request IDs so analysts can investigate without collecting response bodies.

[Review the four captures and acceptance criteria](README.md#evidence)
