# AC-06 · IDOR exposed another user’s API key

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [Access Control index](../README.md)

**Scope** · Personal profiles in the PortSwigger Web Security Academy training environment.

## Finding and impact

The application returned the profile and full API key of `carlos` to a session belonging to `wiener`. The two original requests carried the same session cookie. The disclosure affected another user at the same privilege level. The evidence establishes exposure of the key. Its use and the scope of any further impact remain unverified.

[Owner’s response](evidence/AC-06-own-account.png) · [Other account’s response](evidence/AC-06-other-account.png) · [Evidence review](README.md#technical-analysis-and-evidence)

## Recommended action

In production, revoke exposed keys and review their use by key identifier. Restrict profile access to the owner or an explicitly authorized delegate. Remove full secrets from routine profile responses.

**Closure criteria** · Unauthorized responses contain no other person’s data. Owners retain access to their own profiles, and the application records the authorization outcome without logging secrets.
