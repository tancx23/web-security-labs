# AC-10 · User ID controlled by request parameter with password disclosure

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Access Control](../README.md) · [Home](../../../README.md)

**PortSwigger Web Security Academy** · Access Control · IDOR · Burp Suite

## Finding

The session associated with `wiener` received the **current password for `administrator`** in the HTML of My Account. The browser displayed dots in the password field, but the server had already sent the password in plaintext.

## Technical analysis and evidence

### 01 · The original account request

Burp Suite recorded a request for the `wiener` profile. The `id` parameter identifies the requested profile. The server returned `200 OK` with a 3,917-byte HTML response. This is the reference point for the comparison.

![The original account request](evidence/AC-10-01-profile.png)

*Figure 1. The first request corresponds to the signed-in user’s own profile.*

### 02 · Administrator password in the response

The original captures show the same session cookie for both requests. The second response included the administrator’s current password in the password field of the account form. The server had prefilled the field before the browser rendered it.

![Administrator password in the response](evidence/AC-10-02-password-field.png)

*Figure 2. The response already contained the password before the form appeared on screen.*

### 03 · What the browser displayed

My Account displayed `administrator` as the username and showed an **Admin panel** link. The dots in the password field reflect how the browser presents the value. The link alone does not establish that an administrative action succeeded.

![What the browser displayed](evidence/AC-10-03-administrator.png)

*Figure 3. The administrator profile and the prefilled password field.*

### 04 · Confirmed administrative impact

The Admin panel displayed **User deleted successfully!** The user list showed only `wiener`. The completion banner and the stated lab objective together confirm that the deleted account was `carlos`.

![Confirmed administrative impact](evidence/AC-10-04-result.png)

*Figure 4. The deletion confirmation and the Solved status establish the lab outcome.*

## Root cause and impact

The profile identifier tells the server which record was requested. The server must separately decide whether the signed-in user may read that record. Here, the session received data belonging to another account. This is an insecure direct object reference (IDOR).

The application also sent the current password to the browser. A password field controls how characters appear on screen. Even the owner’s profile response should omit the current password. The screenshots do not establish how passwords are stored in the database.

The lab confirmed the deletion of `carlos`. The screenshots show the account page and the result of the action. They do not establish that the original `wiener` account acquired a permanent administrator role.

## Remediation and acceptance criteria

- **Profile access** · Check ownership or explicit permission before rendering a profile. Deny unauthorized reads without returning any profile fields.
- **Password changes** · Leave password fields empty. Verify the user’s identity again before accepting a password change.
- **Account deletion** · Check administrative privileges on the server. Log the actor, target account and outcome.
- **Incident response** · Reset the exposed password, revoke active sessions and review account changes and deletion events.

A passing regression test must show that the profile owner receives no current password, an unauthorized user receives no profile data, and a non-admin cannot delete an account.

## SOC analysis

Use an application-generated boolean, `current_password_in_response`, to indicate that the server included an existing password in a profile response. Never log the password, raw HTML, cookie or CSRF token. A password field alone does not trigger this flag.

Prioritize **disclosure_after_denial** and **cross_account**. For **missing_identity**, verify the session owner. **own_profile** still indicates a disclosure. Correlate request IDs and timestamps with successful administrator authentication and deletion events. Check the actor, target and result before attributing a change.

[Splunk SPL](spl/profile-password-exposure.spl) · [Microsoft Sentinel KQL](kql/profile-password-exposure.kql)

The queries are templates for `app_audit` and `AppAudit`. Map the sample fields to your audit schema before use.

## References

[OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) · [MDN Password input](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/password)
