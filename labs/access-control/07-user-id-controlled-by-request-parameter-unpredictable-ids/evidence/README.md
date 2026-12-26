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
   `evidence/AC-07-author-carlos.jpg`
2. Clicking `carlos` exposes UUID `43e888ac-72dc-443a-966d-379b509bf303` in `/blogs?userId=`.  
   `evidence/AC-07-carlos-uuid-url.jpg`
3. Authenticated session for `wiener` loads `/my-account?id=541fcb4e-66d1-42b0-8f12-6169747b3339`.  
   `evidence/AC-07-wiener-account.jpg`

## 3. Exploitation & Evidence
1. In Burp Repeater, keep `wiener`'s `session` cookie and request:
   ```http
   GET /my-account?id=43e888ac-72dc-443a-966d-379b509bf303 HTTP/2
   ```
2. Server responds `200 OK` with `carlos`'s API key (`evidence/AC-07-carlos-api-key.jpg`).
3. Submit API key (`evidence/AC-07-submit-solution.png`) and confirm lab completion (`evidence/AC-07-solved.png`).

## 4. Impact & Remediation
* **Impact:** Horizontal privilege escalation and API key disclosure; UUID unpredictability fails once identifiers are leaked publicly.
* **Remediation:** Derive user identity from the server-side session, enforce `session.user_id == resource.owner_id` (`403 Forbidden`), decouple public author slugs from internal UUIDs, and rotate exposed API keys.

## 5. SOC Capture & Tracing
* Correlate `session_id`, `src_ip`, and `User-Agent` across `/blogs?userId=` and `/my-account?id=`.
* Reference query: `spl/profile-access-review.spl`.
