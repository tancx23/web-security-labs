# AC-02 · Unprotected admin functionality with unpredictable URL

**English** | [Tiếng Việt](summary.vi.md) · [Access control](../README.md) · [Full report](README.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

The storefront omitted the **Admin panel** link when `isAdmin` was `false`. The administration page still displayed the user list, and the application confirmed the deletion of `carlos`. The hidden navigation and unpredictable URL left administrative functions exposed.

The demonstrated impact covers disclosure of account names and deletion of one account. The assessment does not establish control of other administrative functions.

Enforce separate permissions for listing and deleting users on the server. Check the caller's permission for the specific operation and target before returning data or committing a change. Deny by default when the application cannot establish authorization.

[Evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
