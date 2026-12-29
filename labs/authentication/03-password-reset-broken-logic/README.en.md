# AUTH-03 · Password reset broken logic

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Authentication](../README.md)

## Finding

`POST /forgot-password` accepted empty `temp-forgot-password-token` values in both the query string and request body while still returning `HTTP/2 302 Found` and updating the password for any `username` parameter.

## Impact

An attacker reset the victim's password (`carlos`) to `11111` without possessing Carlos's reset token, logged in, and accessed `/my-account?id=carlos`, resulting in full account takeover.

## Priorities

Validate `temp-forgot-password-token` server-side against a stored, single-use, time-bound token bound to the specific account. Do not trust a client-controlled `username` field during password reset, and invalidate existing sessions after password changes.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
