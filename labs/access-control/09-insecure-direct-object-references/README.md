# AC-09 · Insecure direct object references

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Access Control](../README.md) · [Home](../../../README.md)

**PortSwigger Web Security Academy** · Apprentice · Insecure direct object reference (IDOR) · Burp Suite

## Finding

The **View transcript** feature exports a Live Chat conversation as a text file. The same session received both its own conversation and another user’s transcript, which exposed **the plaintext password for the `carlos` account**.

## Technical analysis and evidence

### 01 · Live Chat transcript exports

After sending `hello` in **Live Chat**, the user selected **View transcript** to download the conversation. Burp Suite’s HTTP history shows two consecutive exports named `2.txt` and `3.txt`.

![Live Chat transcript exports](evidence/AC-09-01-http-history.png)

*Figure 1. Rows 811–816 show the filename advancing from 2.txt to 3.txt across the two exports.*

### 02 · Matching 2.txt to the current conversation

The server returned `200 OK` for `2.txt`. The response body included `You: hello`, matching the message just sent. This identified the transcript belonging to the current session.

![Matching 2.txt to the current conversation](evidence/AC-09-02-session-transcript.png)

*Figure 2. The response for 2.txt has a text/plain content type and a Content-Length of 120 bytes.*

### 03 · Plaintext password exposed in 1.txt

In the same session, the server also returned `200 OK` for `1.txt`. The body contained a different user’s conversation with a support agent. On line 12, the user disclosed a password in plaintext.

![Plaintext password exposed in 1.txt](evidence/AC-09-03-private-transcript.png)

*Figure 3. The 520-byte response for 1.txt contains a conversation the session had no permission to read.*

### 04 · Account under review

The login form identifies `carlos` as the account under review in the lab. The browser had yet to display the outcome of the authentication request.

![Account under review](evidence/AC-09-04-login.png)

*Figure 4. The Username field displays carlos.*

### 05 · Confirmed impact on the carlos account

After authentication, the **My Account** page displayed `Your username is: carlos`. PortSwigger marked the lab **Solved**, confirming access to that account.

![Confirmed impact on the carlos account](evidence/AC-09-05-lab-result.png)

*Figure 5. The account page and lab completion banner.*

## Root cause and impact

The two consecutive exports, `2.txt` and `3.txt`, indicate predictable filenames. The server must verify read access regardless of how it names the files.

**The IDOR occurred because the server returned the contents of `1.txt` to a session without permission to read it.** Both responses had status `200 OK`. The conversation contents and the session’s entitlement to each transcript establish the authorization failure.

The disclosure exposed private messages and the password for `carlos`. The My Account page confirmed that the impact extended to account access in the lab.

## Remediation and acceptance criteria

- Enforce read permissions on the server for each transcript before returning any content. For guests, bind the transcript to the session that created the conversation.
- Store transcripts privately and apply the same access policy to every download path. Deny access by default when permissions cannot be established.
- Keep passwords out of support conversations. Direct users to a password reset process and invalidate exposed credentials.

| Scenario | Expected result after remediation |
| --- | --- |
| Owner with a valid session | Receives only the authorized transcript. |
| Another user without delegated access | Receives no transcript content, including partial content. |
| Expired guest session or unresolved ownership | Access is denied and the authorization decision is logged. |

## SOC analysis

[Splunk SPL](spl/transcript-access-review.spl) · [Microsoft Sentinel KQL](kql/transcript-access-review.kql)

These sample queries use application audit events from `app_audit` or `AppAudit`. Map the fields to the local schema before use. `content_delivered=true` means the application actually sent transcript content. Use comparable pseudonymous IDs for the requester and owner.

Prioritize **delivered_after_denial** and **cross_account**. For **missing_identity** or **verify_delegation**, check the application’s ownership records and support permissions at the time of the event. Correlate the request ID and timestamps with authentication logs. Never record passwords, raw cookies or transcript text in the SIEM.

## References

[OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
