# AUTH-02 · 2FA simple bypass

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Authentication](../README.md)

## Finding

After verifying `carlos:montoya` at `POST /login`, the application redirected to `/login2` for the 4-digit security code, yet failed to enforce the 2FA completion state on `/my-account`.

## Impact

Navigating directly from `/login2` to `/my-account` bypassed the second factor completely and loaded Carlos's account page (`carlos@carlos-montoya.net`), confirming full account takeover with only the primary password.

## Priorities

Track authentication state server-side and refuse access to protected routes such as `/my-account` until both primary authentication and 2FA verification succeed. Issue a new fully authenticated session cookie only after 2FA passes.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
