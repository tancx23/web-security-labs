# AUTH-02 · 2FA simple bypass

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Authentication](../README.md)

## Metadata

- **ID:** AUTH-02
- **Category:** Authentication
- **Difficulty:** Apprentice
- **Endpoints:** `POST /login`, `GET /login2`, `GET /my-account`
- **Tools:** Browser
- **Status:** Solved

## Technical Analysis and Evidence

### 1. Baseline 2FA flow with `wiener:peter`
Logging in with `wiener:peter` prompted for a 4-digit security code at `/login2`.

![AUTH-02 Wiener 2FA Prompt](evidence/AUTH-02-01-wiener-2fa-prompt.png)

Checking the lab email client (`exploit-server.net/email`) retrieved the security code **`1146`** sent to `wiener`.

![AUTH-02 Wiener Email Code](evidence/AUTH-02-02-wiener-email-code.png)

Submitting `1146` on `/login2` completed the normal 2FA flow and redirected to `/my-account?id=wiener`.

![AUTH-02 Wiener Enter Code](evidence/AUTH-02-03-wiener-enter-code.png)

![AUTH-02 Wiener My Account](evidence/AUTH-02-04-wiener-my-account.png)

### 2. Bypassing 2FA for `carlos:montoya`
After logging out, logging in with the victim credentials `carlos:montoya` redirected to `/login2` requesting the 4-digit security code.

![AUTH-02 Carlos Login](evidence/AUTH-02-05-carlos-login.png)

![AUTH-02 Carlos 2FA Prompt](evidence/AUTH-02-06-carlos-2fa-prompt.png)

Without entering any verification code, manually navigating to **`/my-account`** directly loaded Carlos's account page (`carlos@carlos-montoya.net`) and marked the lab as **Solved**.

![AUTH-02 Carlos My Account Solved](evidence/AUTH-02-07-carlos-my-account-solved.png)

## Root Cause

The application authenticated the user session immediately after `POST /login` succeeded and relied purely on client-side redirection to `/login2` to enforce 2FA. Protected endpoints such as `/my-account` did not verify a server-side `mfa_verified=true` flag before rendering account data.

## Remediation

1. **Enforce server-side MFA state:** Keep the session in a restricted pre-MFA state (`auth_stage=password_verified`) after `POST /login` and allow access only to `/login2` and `/logout`.
2. **Block protected routes:** Deny requests to `/my-account` and all other authenticated endpoints until the server records successful 2FA verification (`auth_stage=authenticated`).
3. **Rotate session cookie:** Regenerate the session identifier upon successful 2FA verification.

## SOC Analysis

- **SPL:** [spl/2fa-bypass.spl](spl/2fa-bypass.spl)
- **KQL:** [kql/2fa-bypass.kql](kql/2fa-bypass.kql)
- **Key indicators:** A session completes `POST /login`, receives `HTTP 200` on `/my-account`, and never submits a successful `POST /login2` request.
- **Visibility gap:** Without correlating session IDs across `/login`, `/login2`, and `/my-account`, standard access logs show `/my-account` as a normal `HTTP 200`.
