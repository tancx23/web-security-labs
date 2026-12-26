# AC-04 · User role can be modified in user profile

**English** | [Tiếng Việt](README.vi.md) · [Access control](../README.md) · [Executive summary](README.en.md)

PortSwigger Web Security Academy · Access control · Apprentice · **Solved**

## Finding

The email update feature allowed users to change their own account roles. In the lab, the standard account `wiener` gained administrative privileges and deleted the account `carlos`.

## Where the authorization check failed

The application uses the account’s `roleid` attribute to determine access rights. A standard user has `roleid = 1`, while an administrator has `roleid = 2`.

The profile form only offered an email change. Analysis of the HTTP requests and responses in Burp Suite showed that the server also accepted changes to other account attributes, including `roleid`, without checking whether the user had permission to edit each field.

As a result, `wiener` could assume the administrator role, access the **Admin panel**, view the user list and delete another account.

This behavior is consistent with **mass assignment** leading to **vertical privilege escalation**. The server should limit email updates to the permitted field and authorize role assignments separately.

## Evidence of impact

**Figure 1 · Administrative access.** The admin panel lists both `wiener` and `carlos` with account deletion controls. At this point, the lab still shows **Not solved**.

![Admin panel showing wiener and carlos while the lab is still open](evidence/AC-04-01-users.webp)

**Figure 2 · Confirmed deletion.** The application reports “User deleted successfully!” and only `wiener` remains in the list. PortSwigger marks the lab **Solved**. Together, these observations confirm that the server processed the administrative action.

![Deletion confirmation, remaining user wiener and Solved badge](evidence/AC-04-02-result.webp)

## SOC analysis

The deletion confirmation establishes the lab outcome. To attribute that action in a production system, correlate application audit events for the profile update, the role change and the deletion. Use the actor ID to follow the account across requests and a request ID to join records from the same operation. Check whether the acting account had permission to grant the role at that time.

[Audit timeline in SPL](spl/01-audit-timeline.spl) assumes an example index and field names. Map them to the application logs and select the incident time range. Look for a successful change to the actor’s own role followed by a successful deletion targeting another account. Check the approval record before classifying the event. Missing role history leaves the cause unresolved.

## Remediation and regression checks

| Control | Expected result after the fix |
| --- | --- |
| [Limit writable fields](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) to the email address in the email update model. | A valid email change succeeds. The stored role and effective permissions remain unchanged. |
| Use a separate role management operation with an explicit permission check. | A standard user cannot grant themselves privileges. An authorized role change records the actor, affected account and old and new roles. |
| [Enforce authorization on every request](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html), including account deletion. | A standard user cannot view the admin panel or delete another account. The target account remains intact. |

*Scope: PortSwigger training environment. The public evidence excludes raw HTTP captures and the profile screenshot because they contain session data, an API key or an email address.*
