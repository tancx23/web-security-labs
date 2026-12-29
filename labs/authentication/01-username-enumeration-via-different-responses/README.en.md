# AUTH-01 · Username enumeration via different responses

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Authentication](../README.md)

## Finding

The `POST /login` endpoint returned different error messages depending on whether the username existed: `Invalid username` for unknown accounts and `Incorrect password` for the valid username `ao`, with a 2-byte response length difference (3352 vs 3354 bytes).

## Impact

Combined with missing rate limiting, an attacker enumerated the valid username `ao` and brute-forced its password (`abc123`), receiving `HTTP/2 302 Found` with a valid authenticated session cookie and access to `/my-account?id=ao`.

## Priorities

Return identical generic error messages and HTTP responses for both invalid username and invalid password. Enforce rate limiting and progressive backoff per account and source IP, and perform a dummy password hash check when the username does not exist.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
