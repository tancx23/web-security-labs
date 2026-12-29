# AUTH-03 · Password reset broken logic

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Authentication](../README.md)

## Metadata

- **ID:** AUTH-03
- **Category:** Authentication
- **Difficulty:** Apprentice
- **Endpoints:** `POST /forgot-password`, `POST /login`, `GET /my-account`
- **Tools:** Burp Suite Professional (Repeater), Browser
- **Status:** Solved

## Technical Analysis and Evidence

### 1. Baseline password reset request with valid token
Capturing the password reset submission for `wiener` in Burp Repeater showed `POST /forgot-password?temp-forgot-password-token=<token>` with `username=wiener`, `new-password-1=12345`, and `new-password-2=12345` returning `HTTP/2 302 Found` to `/`.

![AUTH-03 Repeater Valid Token](evidence/AUTH-03-01-repeater-valid-token.png)

### 2. Confirming missing token validation
Removing the `temp-forgot-password-token` value from both the URL query string and the POST body while updating `wiener`'s password to `11111` still returned `HTTP/2 302 Found`.

![AUTH-03 Repeater Empty Token](evidence/AUTH-03-02-repeater-empty-token.png)

Confirming `wiener`'s account page loaded normally after the reset flow.

![AUTH-03 Wiener My Account](evidence/AUTH-03-03-wiener-my-account.png)

### 3. Arbitrary account password reset and takeover
With `temp-forgot-password-token=` left blank in both locations, changing `username` to `carlos` and setting `new-password-1=11111` / `new-password-2=11111` returned `HTTP/2 302 Found` and rotated the `session` cookie.

![AUTH-03 Repeater Carlos Reset](evidence/AUTH-03-04-repeater-carlos-reset.png)

Logging in as `carlos` with password `11111` succeeded and loaded `/my-account?id=carlos` with the lab marked **Solved**.

![AUTH-03 Carlos Login](evidence/AUTH-03-05-carlos-login.png)

![AUTH-03 Carlos My Account Solved](evidence/AUTH-03-06-carlos-my-account-solved.png)

## Redacted Proof of Concept

```http
POST /forgot-password?temp-forgot-password-token= HTTP/2
Host: <lab-id>.web-security-academy.net
Cookie: session=<redacted-session>
Content-Type: application/x-www-form-urlencoded

temp-forgot-password-token=&username=carlos&new-password-1=11111&new-password-2=11111
```

```http
HTTP/2 302 Found
Location: /
Set-Cookie: session=<redacted-rotated-session>; Secure; HttpOnly; SameSite=None
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

## Remediation

1. **Enforce server-side token validation:** Reject missing, empty, expired, or previously used `temp-forgot-password-token` values before mutating credentials.
2. **Bind token to account:** Derive the target user strictly from the verified server-side token record rather than a client-supplied `username` field.
3. **Rotate sessions & notify:** Invalidate active sessions upon password reset and send a security notification to the account owner.

## SOC Analysis

- **SPL:** [spl/password-reset-bypass.spl](spl/password-reset-bypass.spl)
- **KQL:** [kql/password-reset-bypass.kql](kql/password-reset-bypass.kql)
- **Key indicators:** `POST /forgot-password` requests with missing or empty `temp-forgot-password-token` returning `HTTP 302`, followed by a successful login for a different account.
- **Visibility gap:** Access logs that strip query strings or omit POST parameters will not show empty reset tokens without WAF/reverse-proxy field logging.
