# AUTH-01 · Username enumeration via different responses

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Authentication](../README.md)

## Metadata

- **ID:** AUTH-01
- **Category:** Authentication
- **Difficulty:** Apprentice
- **Endpoint:** `POST /login` (`username`, `password`)
- **Tools:** Burp Suite Professional (Repeater, Intruder), Browser
- **Status:** Solved

## Technical Analysis and Evidence

### 1. Baseline check (`Invalid username`)
A `POST /login` request sent via Burp Repeater with `username=administrator&password=123` returned the login form with the warning **`Invalid username`**.

![AUTH-01 Baseline Invalid Username](evidence/AUTH-01-01-baseline-invalid-username.png)

### 2. Username enumeration via response length and message
Using Burp Intruder (**Sniper**) on the `username` parameter:
- Unknown usernames returned `HTTP 200 OK` with a length of `3352` bytes.
- The payload **`ao`** returned `HTTP 200 OK` with a length of **`3354` bytes** (+2 bytes).
- Inspecting the HTML body confirmed the warning changed from `Invalid username` to `<p class=is-warning>Incorrect password</p>`, proving that `ao` is a valid account.

![AUTH-01 Intruder Username Enumeration](evidence/AUTH-01-02-intruder-username-enum.png)

### 3. Password brute-force setup and hit
With `username=ao` fixed, the payload position was moved to `password=§123§` using Burp Intruder (**Sniper**).

![AUTH-01 Intruder Password Positions](evidence/AUTH-01-03-intruder-password-positions.png)

During the password attack:
- Incorrect passwords returned `HTTP 200 OK` with a length of `3354` bytes.
- The payload **`abc123`** returned **`HTTP 302`** with a length of **`184` bytes**.

![AUTH-01 Intruder Password Results](evidence/AUTH-01-04-intruder-password-results.png)

### 4. Account takeover verification
Replaying `username=ao&password=abc123` in Burp Repeater returned `HTTP/2 302 Found`, redirecting to `Location: /my-account?id=ao` and issuing a new authenticated `session` cookie (`Secure; HttpOnly; SameSite=None`).

![AUTH-01 Repeater 302 Login](evidence/AUTH-01-05-repeater-login-302.png)

Loading `/my-account?id=ao` in the browser displayed the **My Account** page for `ao` (`ao@normal-user.net`) and confirmed the lab status as **Solved**.

![AUTH-01 My Account Solved](evidence/AUTH-01-06-my-account-solved.png)

## Redacted Proof of Concept

```http
POST /login HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<redacted-preauth-session>
Content-Type: application/x-www-form-urlencoded

username=ao&password=abc123
```

```http
HTTP/2 302 Found
Location: /my-account?id=ao
Set-Cookie: session=<redacted-authenticated-session>; Secure; HttpOnly; SameSite=None
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

## Remediation

1. **Normalize authentication errors:** Return the same generic message (e.g., `Invalid username or password`), status code, and HTML template length regardless of whether the username exists.
2. **Prevent automated guessing:** Enforce rate limiting and progressive backoff by both account identifier and source IP; trigger CAPTCHA or MFA after repeated failures.
3. **Eliminate timing side-channels:** Perform a dummy password hash comparison when a username is not found so response times remain consistent.

## SOC Analysis

- **SPL:** [spl/login-enumeration.spl](spl/login-enumeration.spl)
- **KQL:** [kql/login-enumeration.kql](kql/login-enumeration.kql)
- **Key indicators:** Burst of `POST /login` requests with high distinct username counts from a single IP, followed by repeated attempts against a single account (`ao`) and ending with an `HTTP 302` redirect.
- **Visibility gap:** Without response body or exact byte-length logging, analysts cannot identify which enumerated username triggered `Incorrect password` solely from `HTTP 200` status codes.
