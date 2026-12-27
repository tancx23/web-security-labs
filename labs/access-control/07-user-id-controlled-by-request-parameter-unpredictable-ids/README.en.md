# AC-07 · Cross-account API key disclosure

**English** | [Tiếng Việt](summary.vi.md) · [Full report](README.md)

## Finding

One authenticated session received private data belonging to two accounts. The second profile exposed another user’s full API key. The UUID used to identify the profile did not prevent disclosure.

## Business impact

The confirmed impact is loss of confidentiality. The key’s scope and usage history determine whether any additional service was affected. There is no evidence of profile changes or account takeover.

## Priorities

Restrict profile reads to the owner or an explicitly authorized delegate. Remove full keys from profile responses. For exposed live credentials, revoke and replace the affected key and review downstream activity using its non-secret identifier.

[Evidence](README.md#technical-analysis-and-evidence) · [SOC review](README.md#soc-analysis)

## Evidence

![Author and publication date on Procrastination](evidence/AC-07-author-carlos.png)

![Article on the public author listing](evidence/AC-07-carlos-uuid-url.png)

![Response identifying wiener as the profile owner](evidence/AC-07-wiener-account.png)

![Response identifying carlos as the profile owner](evidence/AC-07-carlos-api-key.png)

![Account name visible in the browser](evidence/AC-07-submit-solution.png)

![Email update form on the account page](evidence/AC-07-solved.png)
