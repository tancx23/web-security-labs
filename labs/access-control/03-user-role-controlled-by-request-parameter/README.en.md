# AC-03 · A standard user could perform administrative actions

**English** | [Tiếng Việt](summary.vi.md) · [Access control](../README.md) · [Full report](README.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

The application relied on a browser-supplied role to authorize administration. The account page still identified the user as `wiener` when the **Admin panel** link appeared. The administration page then exposed two account names and confirmed the deletion of `carlos`.

**Impact.** A standard user could view other account names and perform a deletion reserved for administrators. The evidence does not establish a permanent change to the user's assigned role.

**Remediation.** Resolve permissions from a trusted server-side source and enforce separate checks for reading the list, deleting an account and managing the target.

[Evidence](README.md#evidence) · [SOC analysis](README.md#soc-analysis)
