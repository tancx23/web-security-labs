# AC-04 · User role can be modified in user profile

**English** | [Tiếng Việt](summary.vi.md) · [Access control](../README.md) · [Full report](README.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

The email update feature allowed the standard account `wiener` to change its own role and access the admin panel. The application confirmed that it deleted `carlos`, and the revised user list showed only `wiener`. In a live service, an affected user could lose access to their account.

**Priority fix** · Limit profile updates to editable personal details. Require separate authorization to grant roles and delete accounts.

**Verification** · Confirm that a change of email leaves privileges unchanged and that the server denies a standard user’s deletion request. Review the audit trail for the actor, target, previous role, new role and outcome.

[View the lab result](evidence/AC-04-02-result.webp)
