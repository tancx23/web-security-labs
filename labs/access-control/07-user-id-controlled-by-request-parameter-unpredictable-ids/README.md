# AC-07 · User ID controlled by request parameter, with unpredictable user IDs

**English** | [Tiếng Việt](README.vi.md) · [Executive brief](README.en.md)

* **Platform** · PortSwigger Web Security Academy
* **Category** · Access Control / IDOR (Insecure Direct Object Reference)
* **Severity** · High (Horizontal Privilege Escalation / Sensitive Data Exposure)
* **Tools** · Burp Suite (Proxy, Repeater)
* [Evidence](evidence/) · [SPL](spl/profile-access-review.spl) · [KQL](kql/profile-access-review.kql)

## 1. Executive Summary

The application returned two private profiles in the same authenticated session. The session belonging to `wiener` received the full API key associated with `carlos`. This is an insecure direct object reference (IDOR) affecting profile confidentiality.

<a name="technical-analysis-and-evidence"></a>

## 2. Technical analysis and evidence

The blog and **My Account** both display a username. On the blog, it identifies the author. On the account page, it identifies the owner of the private profile. Comparing that owner with the signed-in user establishes whose data the session received.

### Public author information

The post *Procrastination* credits `carlos` beside the publication date of 2 December 2026. Readers can see the author’s name alongside the article. The byline gives no information about which account is signed in.

![Author and publication date on Procrastination](evidence/AC-07-author-carlos.png)

### Identifier on the author page

The author page lists *Procrastination* and uses a UUID in its URL to identify the author. Readers can encounter this identifier during normal use of the public blog.

A UUID distinguishes one account from another. Even when the identifier is hard to guess, the server must check the viewer’s permissions before returning private account data.

![Article on the public author listing](evidence/AC-07-carlos-uuid-url.png)

### Profile of the signed-in user

In Burp Suite, the **Render** view shows **My Account** with the username `wiener`. The response contains the email address and API key associated with that profile.

The profile for `wiener` provides a reference for this session. The request cookie helps establish which transactions belong to the same session. The username and API key in each response identify the data the server returned.

![Response identifying wiener as the profile owner](evidence/AC-07-wiener-account.png)

## 3. Comparing profiles in the same session

### Profile owners in the two responses

The two requests recorded in Burp Suite carry the same session cookie. One response contains the profile for `wiener` and the other contains the profile for `carlos`. The API key values also differ between the two profiles.

| Observation | Profile for `wiener` | Profile for `carlos` |
| --- | --- | --- |
| Signed-in account | `wiener` | `wiener` |
| Username on **My Account** | `wiener` | `carlos` |
| API key in the response | Key belonging to `wiener` | Key belonging to `carlos` |
| Relationship to the profile | Owner | Another user |

The blog already displays the name `carlos` publicly. The evidence of an authorization failure is that **the session belonging to `wiener` received the API key for `carlos`**. An ordinary user could read private data belonging to another account at the same privilege level.

![Response identifying carlos as the profile owner](evidence/AC-07-carlos-api-key.png)

### Data visible on My Account

The browser displays the username `carlos` and the full value of **Your API Key**. This value matches the key in the response for `carlos` recorded by Burp Suite.

The viewer could read the key directly on the account page. Once the server sends a key in the response, masking its value in the interface still leaves the data available to the browser.

![Account name visible in the browser](evidence/AC-07-submit-solution.png)

### Email update form

On the **My Account** page for `carlos`, an **Email** field and an **Update email** button appear below the account details.

The form shows that the interface offers an email update. No recorded response confirms that the server saved a change to this account. The evidence establishes read access only.

![Email update form on the account page](evidence/AC-07-solved.png)

### Scope of the authorization failure

On **My Account**, authentication identifies the account using the session. Authorization determines which profiles and fields that account may read. The application returned private data belonging to `carlos` while the session belonged to `wiener`.

Identifying the underlying cause requires correlating the authenticated identity, the owner of the returned record and the authorization decision in application logs. The available evidence leaves open whether the server omitted a check or applied an incorrect condition.

## 4. Impact & Remediation

The exposed key may carry permissions for an API. Any further impact depends on its scope, validity and additional authentication requirements. The available evidence does not establish use of the key or account takeover.

- Resolve the owner of **My Account** from the authenticated session. For delegated access, verify the grant for the specific profile and operation before releasing any data.
- Separate public author fields from private account records. Show only a masked key reference on routine profile views. Revoke and replace any exposed live key and review its activity.
- Add regression tests for the owner, an unrelated user and an authorized delegate. Check that denied responses contain no private fields.

<a name="soc-analysis"></a>

## 5. SOC Analyst Capture & Incident Tracing

### 5.1 Log Capture & Timeline

Illustrative application events with surrogate identifiers and no secret values.

```text
18:50:31  request_id=R1  actor_id=A  owner_id=A  action=profile_read  result=success
18:50:49  request_id=R2  actor_id=A  owner_id=B  action=profile_read  result=success
```

In `R1`, the signed-in user and profile owner are both `A`. In `R2`, the actor remains `A` while the returned record belongs to `B`. Prioritize `R2` and check whether a valid delegation covered that read at the time. Neither example event records whether the response included an API key.

### 5.2 Correlation & Triage

Correlate application, authentication and authorization events by `request_id` and time. Compare the server-side session principal (`actor_id`) with the owner of the actual record returned (`owner_id`). Both must use the same identifier scheme. A client-supplied identifier tells the analyst which object was requested, leaving the response contents unconfirmed.

Prioritize mismatches where `api_key_in_response=true`. Check `authz_decision`, delegation scope and source IP before classifying an event. Review downstream usage separately using a non-secret key reference. Log a Boolean flag for key presence and keep raw keys, cookies and response bodies out of logs.

### 5.3 Detection Logic (SPL / KQL)

Both queries flag sessions associated with multiple profile identifiers for review. The status code and identifier count alone cannot establish disclosure. These examples have not been tested against production logs.

[Splunk SPL](spl/profile-access-review.spl)

```spl
index=web_logs uri_path="/my-account" status=200
| rex field=uri_query "id=(?<requested_uuid>[0-9a-fA-F-]{36})"
| stats dc(requested_uuid) as unique_uuids values(requested_uuid) as uuids by session_id, src_ip
| where unique_uuids > 1
| table src_ip, session_id, unique_uuids, uuids
```

[KQL](kql/profile-access-review.kql)

```kql
WebAccessLogs
| where RequestUri has "/my-account?id=" and HttpStatusCode == 200
| extend RequestedUUID = extract(@"id=([0-9a-fA-F-]{36})", 1, RequestUri)
| summarize UniqueUUIDs = dcount(RequestedUUID), UUIDList = make_set(RequestedUUID) by SessionId, SrcIP, bin(TimeGenerated, 15m)
| where UniqueUUIDs > 1
```

### 5.4 Incident Response & Verification

Verify delegation at the time of access and the fields actually returned. Revoke and replace any exposed live key and review its usage logs. After remediation, confirm that each user can read only authorized profiles.
