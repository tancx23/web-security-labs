# AC-08 · User ID controlled by request parameter with data leakage in redirect

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Access Control](../README.md) · [Home](../../../README.md)

**PortSwigger Web Security Academy** · Apprentice · Insecure direct object reference (IDOR) · Burp Suite

## Executive summary

The server returned two profiles to the same session belonging to `wiener`. One response contained the username `carlos` and the full API key for that account. **The response body delivered private data to the client** even though the application redirected the user to the home page.

## Technical analysis and evidence

### Profile of the signed-in user

Burp Suite’s **Pretty** view displays HTML for **My Account**. The `account-content` block identifies `wiener` and includes a *Your API Key* field, followed by an email update form. These fields establish that the response contains a private account view.

This profile provides a reference for the session. The signed-in user and the profile owner match, as expected for a personal account page.

![The account-content block identifies wiener](evidence/AC-08-own-profile.png)

### Another user’s data in the same session

The two requests carry the same session cookie. In the other response, the `account-content` block identifies `carlos` and contains a different API key. Both fields appear together in the profile section of the HTML.

The comparison shows that the server delivered another user’s private data to the current session. The `id` parameter identifies the requested profile. The server must separately determine whether the authenticated user may read that profile.

![The account-content block identifies carlos](evidence/AC-08-other-profile.png)

### Copy and Submit API value

![Confirmation dialog over the account page for wiener](evidence/AC-08-account-context.png)

### Validation and limits of the finding

The platform accepts the result while **My Account** continues to display `wiener`. This supports the finding that the value associated with `carlos` was disclosed. No evidence establishes a subsequent API transaction or a change to the account’s email address.

![Successful validation with the profile for wiener still visible](evidence/AC-08-validation.png)

## How a redirect can disclose data

A redirect tells the browser where to navigate next. Any body included in that response also reaches the client. When the browser loads the destination, the new page may leave the earlier body out of view.

| Evidence | Observation | Interpretation |
| --- | --- | --- |
| Session cookies | Matching values | The requests share a session |
| Username in HTML | `wiener` and `carlos` | Two distinct profiles reached that session |
| API key field | Different values | Private data included another account’s key |
| Status line and `Location` header | Outside the visible portion of the Burp responses | The exact status code and header value remain unverified |

[PortSwigger](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) identifies the home page as the redirect destination. The **My Account** page visible during validation cannot independently establish where an earlier redirect led.

### Server-side behavior to verify

The application may have prepared the profile before completing authorization or continued rendering it after deciding to redirect. To distinguish these possibilities, compare the code path with the authorization decision and the point at which the server finalized the response.

## Impact and scope

- **Confirmed** · One user’s authenticated session received another account’s API key.
- **Unverified** · Key permissions, subsequent usage, write access and the number of accounts affected.
- **Potential impact** · If the key remains valid, further exposure depends on the permissions assigned to it and any additional authentication requirements.

## Remediation and acceptance criteria

Authorize the viewer before retrieving sensitive fields or rendering a profile. End processing after producing a safe denial response. If the product requires a redirect, return only generic navigation content. Revoke and replace exposed live keys and review their usage using a non-secret key identifier.

| Scenario | Required result |
| --- | --- |
| An owner views their account | The response contains only the owner’s permitted fields |
| The viewer lacks permission | Neither a denial nor a redirect contains the owner’s API key, email or other private fields |
| Navigation completes | Both the redirect response and the destination page exclude unauthorized private data |

**The acceptance criterion applies to each response the server sends.** Arriving at the expected destination verifies navigation alone.

## SOC analysis

### Evidence to correlate

An access log can identify a redirect. Assessing key disclosure also requires an application event recorded when the server finalizes the response.

| Proposed field | Source and purpose |
| --- | --- |
| `request_id`, timestamp | Correlate the application event with the corresponding reverse proxy transaction |
| `actor_id`, `owner_id` | Compare the authenticated user and actual record owner using the same identifier scheme |
| `authz_decision`, `delegated_access` | Review the authorization decision and scope of any valid delegation |
| `http_status`, `response_kind` | Identify the redirect response |
| `api_key_in_body` | Boolean application flag indicating that a full key value was present in the outgoing body |

Keep raw keys, session cookies and complete response bodies out of logs. The field names and sources above describe a proposed audit schema.

### Detection and response

[Splunk SPL](spl/redirect-disclosure-review.spl) · [KQL](kql/redirect-disclosure-review.kql)

The example queries select private profile redirects marked as containing a key. Prioritize denied reads and events where the actor differs from the record owner. Recover missing identity context before classifying an incident. Neither query has been run against live logs.

Treat a redirect seen in access logs alone as a lead for review. For confirmed exposures, correlate the response timestamp with the API service’s key usage history. Record disclosure and subsequent use as separate findings.

## References

- [RFC 9110 · Location](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.2)
- [OWASP · Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP · Application logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
