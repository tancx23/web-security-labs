# AC-10 · User ID controlled by request parameter with password disclosure

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Access Control](../README.md)

## Finding

The session associated with `wiener` received the **current password for `administrator`** in the HTML of My Account. The browser displayed dots in the password field, but the server had already sent the password in plaintext.

## Impact

The lab confirmed the deletion of `carlos`. The screenshots show the account page and the result of the action. They do not establish that the original `wiener` account acquired a permanent administrator role.

## Priorities

Check ownership or explicit permission before rendering a profile. Deny unauthorized reads without returning any profile fields. Leave password fields empty. Verify the user’s identity again before accepting a password change.

[Technical analysis](README.md#technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
