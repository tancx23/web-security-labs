# AC-08 · API key disclosure in a redirect response

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Access Control](../README.md)

## Finding

The application redirected the user to the home page while sending a private API key in the redirect response. Burp Suite recorded two profiles in the same authenticated session.

## Impact

The session associated with `wiener` received a key belonging to `carlos`. The evidence does not establish downstream use of the key, account takeover or any profile changes.

## Priorities

Authorize access before rendering profile data. Exclude private fields from denial and redirect responses. Revoke and replace any exposed live key and review its usage history.

**Acceptance criterion** · Every response delivered to an unauthorized viewer must exclude another account’s private data.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
