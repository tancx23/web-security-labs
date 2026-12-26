# AC-06 · IDOR exposed another user’s API key

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Access Control index](../README.md)

## Overview

**Finding** · The **My Account** function returned the profile and API key of `carlos` in a session belonging to `wiener`. The two requests captured in Burp Suite carried the same session cookie, while their responses displayed different account records.

**Scope** · Personal profile access in the PortSwigger Web Security Academy training environment. The public excerpts retain the usernames for comparison and omit cookie values, email addresses and API keys. Observations about the session and keys are based on the four original captures.

## Vulnerability description

The application uses the request parameter `id` to identify a profile. The server must separately determine whether the signed-in user may read that record. The observed behavior allowed one user to read another user’s profile at the same privilege level. This is an **Insecure Direct Object Reference (IDOR)** resulting in horizontal unauthorized access.

## Technical analysis and evidence

### Establish the signed-in identity

The **My Account** page identifies the user as `wiener`. The original browser capture also shows the full API key for this account. These details establish a baseline for the data the current user is entitled to view.

![Browser showing the profile of wiener](evidence/AC-06-profile.png)

### Verify the owner’s response

In Burp Suite, the profile identifier in the first request matches the username `wiener` in the **Render** tab. The API key in the response matches the key displayed in the browser. The application returned the expected record for the owner.

![Burp Suite rendering the profile of wiener](evidence/AC-06-own-account.png)

### Confirm disclosure across accounts

The session cookie is identical in both original requests. The subsequent response displays `Your username is: carlos` and an API key distinct from the one belonging to `wiener`. The change in both fields establishes that the original session received a second user’s account data.

![Burp Suite rendering the username carlos](evidence/AC-06-other-account.png)

### Recheck the browser identity

The final **My Account** view still identifies the user as `wiener`. Taken together, the captures establish unauthorized read access. They provide no evidence of a sign-in as `carlos` or a change in account privileges.

![Final browser view identifying the user as wiener](evidence/AC-06-final-view.png)

## Root cause analysis

**Authentication** establishes who sent the request. **Authorization** determines whether that person may read a particular profile. Here, the application returned data belonging to a different owner within the same session. The object-level access control failed to protect the profile.

Including a full API key in a routine profile response increased the impact. Identifying the precise implementation defect requires reviewing the profile lookup, the read authorization policy and the fields selected for the response.

## Security impact

**Confirmed** · The session belonging to `wiener` received the username and API key of `carlos`. The evidence covers one other profile.

**Unverified** · The captures do not establish use of the key, data modification or account takeover. Further impact depends on the validity and permissions of the exposed key.

## Remediation

| Area | Control | Acceptance criteria |
| --- | --- | --- |
| Profile access | Derive the owner of **My Account** from the authenticated session. Require object-level authorization for any delegated access. | Owners can view their own records. Unauthorized responses contain no other user’s profile data. |
| API key protection | Omit full secrets from ordinary profile responses. Display a reference or masked value when necessary. | No full key appears in the response body, including hidden page data. |
| Exposure response | In production, revoke and replace exposed keys and review usage by key identifier. | The old key is invalid and usage during the exposure window has been reviewed. |

## SOC analysis

The [sample SPL search](spl/profile-access-review.spl) compares the authenticated session’s `actor_id` with the `owner_id` of the profile **actually returned**. Both must use the same identifier scheme. A client-supplied `id` alone cannot establish disclosure.

Prioritize successful cross-account reads. Correlate the authorization decision by `request_id` and check for legitimate support or delegated access. The `api_key_in_response` field should record only a boolean. Exclude key and cookie values from logs.

If disclosure is confirmed, correlate the key identifier with API audit records to assess subsequent use. The search uses illustrative index and field names and has not run against production data.

[OWASP · IDOR prevention](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) · [OWASP · Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
