# AC-07 · User ID controlled by request parameter, with unpredictable user IDs

[English](README.md) | [Tiếng Việt](README.vi.md)

* **Platform:** PortSwigger Web Security Academy
* **Category:** Access Control / IDOR (Insecure Direct Object Reference)
* **Severity:** High (Horizontal Privilege Escalation / Sensitive Data Exposure)
* **Tools:** Burp Suite (Proxy, Repeater)
* **Evidence:** `evidence/` · **SPL:** `spl/profile-access-review.spl`

## 1. Executive Summary
The `/my-account` endpoint accepts a user UUID in the `id` query parameter without verifying ownership against the authenticated session. Although UUIDs are unpredictable, `carlos`'s UUID is leaked via public blog author links (`/blogs?userId=`). Authenticated as `wiener`, substituting `carlos`'s UUID into `/my-account?id=` returns `200 OK` with `carlos`'s profile and API key (`5Bj9TXtJwqeFUzwbnkjQReAYWHn5bn9z`).

## 2. Reconnaissance & Discovery
1. Public blog post (*Procrastination*) displays `carlos` as the author link.  
   ![Author carlos](evidence/AC-07-author-carlos.png)
2. Clicking `carlos` exposes UUID `43e888ac-72dc-443a-966d-379b509bf303` in `/blogs?userId=`.  
   ![Carlos UUID URL](evidence/AC-07-carlos-uuid-url.png)
3. Authenticated session for `wiener` loads `/my-account?id=541fcb4e-66d1-42b0-8f12-6169747b3339`.  
   ![Wiener account](evidence/AC-07-wiener-account.png)

## 3. Exploitation & Evidence
1. In Burp Repeater, keep `wiener`'s `session` cookie and request:
   ```http
   GET /my-account?id=43e888ac-72dc-443a-966d-379b509bf303 HTTP/2
   ```
2. Server responds `200 OK` with `carlos`'s API key ![Carlos API key](evidence/AC-07-carlos-api-key.png).
3. Submit API key ![Submit solution](evidence/AC-07-submit-solution.png) and confirm lab completion ![Lab solved](evidence/AC-07-solved.png).

## 4. Impact & Remediation
* **Impact:** Horizontal privilege escalation and API key disclosure; UUID unpredictability fails once identifiers are leaked publicly.
* **Remediation:** Derive user identity from the server-side session, enforce `session.user_id == resource.owner_id` (`403 Forbidden`), decouple public author slugs from internal UUIDs, and rotate exposed API keys.

## 5. SOC Analyst Capture & Incident Tracing

### 5.1 Log Capture & Timeline
Reconstructed web server / reverse proxy / WAF log sequence showing `wiener`'s session harvesting `carlos`'s UUID and querying a different user's profile with `200 OK`:

```text
[18:50:12] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/post?postId=9" status=200
[18:50:18] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/blogs?userId=43e888ac-72dc-443a-966d-379b509bf303" status=200
[18:50:31] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/my-account?id=541fcb4e-66d1-42b0-8f12-6169747b3339" status=200
[18:50:49] src_ip=203.0.113.45 user=wiener session=SESS_WIENER_01 method=GET uri="/my-account?id=43e888ac-72dc-443a-966d-379b509bf303" status=200  <-- [ALERT: IDOR]
```

### 5.2 Correlation & Triage
* **Pivot Keys:** Correlate by `session_id` combined with `src_ip` and `User-Agent` to distinguish accidental configuration issues from intentional cross-account access.
* **Priority Signal:** `200 OK` responses on `/my-account?id=` where the requested `id` does not match the session owner, especially shortly after a `/blogs?userId=` lookup.

### 5.3 Detection Logic (SPL / KQL)
**Splunk (SPL)** (also saved in `spl/profile-access-review.spl`):
```spl
index=web_logs uri_path="/my-account" status=200
| rex field=uri_query "id=(?<requested_uuid>[0-9a-fA-F-]{36})"
| stats dc(requested_uuid) as unique_uuids values(requested_uuid) as uuids by session_id, src_ip
| where unique_uuids > 1
| table src_ip, session_id, unique_uuids, uuids
```

**KQL (Microsoft Sentinel / Defender):**
```kql
WebAccessLogs
| where RequestUri has "/my-account?id=" and HttpStatusCode == 200
| extend RequestedUUID = extract(@"id=([0-9a-fA-F-]{36})", 1, RequestUri)
| summarize UniqueUUIDs = dcount(RequestedUUID), UUIDList = make_set(RequestedUUID) by SessionId, SrcIP, bin(TimeGenerated, 15m)
| where UniqueUUIDs > 1
```

### 5.4 Incident Response & Verification
1. **Triage & Scope:** Query all `200 OK` requests to `/my-account?id=` matching the attacker's `session_id` or `src_ip` to list every exposed victim account.
2. **Containment:** Invalidate the involved session (`SESS_WIENER_01`), suspend the account if malicious, and enable temporary WAF/rate-limit monitoring for mismatched user-to-ID access.
3. **Eradication, Recovery & Verification:** Rotate affected API keys, deploy server-side ownership enforcement (`403 Forbidden`), and verify that cross-UUID queries are blocked post-patch.
