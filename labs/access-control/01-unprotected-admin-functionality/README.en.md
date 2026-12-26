# AC-01 · Unprotected admin functionality

**English** | [Tiếng Việt](summary.vi.md) · [Access control](../README.md) · [Full report](README.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

The lab exposed its user list and accepted the deletion of `carlos`. The public `robots.txt` file disclosed an administrative path. The account change establishes the impact of the authorization failure.

The lab demonstrated disclosure of usernames and an unauthorized change to account data. In production, the affected user could lose access to the service.

Enforce separate permissions for listing and deleting users on the server. Check the caller's permission for the specific operation and target before returning data or committing a change. Deny by default when the application cannot establish authorization.

[Evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
