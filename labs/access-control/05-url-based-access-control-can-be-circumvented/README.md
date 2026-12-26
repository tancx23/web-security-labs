# AC-05 · Broken access control exposed the user list and allowed account deletion

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [Access Control index](../README.md)

## Overview

**Scope** : User administration in the PortSwigger Web Security Academy training environment. The evidence consists of four browser screenshots and three HTTP response excerpts from Burp Suite.

**Result** : A test session without administrative privileges received a list containing `wiener` and `carlos`. The application subsequently confirmed the deletion of `carlos`. Comparing the [initial list](#figure-5) with the [final view](#figure-7) shows that only `wiener` remained.

## Vulnerability description

Listing users and deleting an account require separate permission checks. Direct access to the administrative page returned `Access denied`. During the same assessment, the application disclosed user records and accepted a deletion. These results establish **broken access control** affecting both read and write operations.

## Technical analysis and evidence

### Figure 1

**Identify the function under review:** The storefront displays **Admin panel** alongside **Home** and **My account**. The link establishes that the interface exposes a navigation option. Assessing access requires examining the server response.

![Storefront navigation with an Admin panel link](evidence/AC-05-01-home.webp)

### Figure 2

**Establish the denial baseline:** Direct access to `/admin` returned only `"Access denied"`. This response provides a reference for the later observations. The browser screenshot shows no HTTP status, so the evidence does not establish a `403` response.

![Browser displaying Access denied at the administrative path](evidence/AC-05-02-denied.webp)

### Figure 3

**Compare error handling:** Burp Suite recorded `HTTP/2 404 Not Found` with the content type `application/json`. The difference from the denial in figure 2 warrants a review of routing and authorization. The `404` alone cannot identify the component that handled the request.

![Burp Suite response excerpt showing 404 Not Found](evidence/AC-05-03-not-found.png)

### Figure 4

**Verify disclosure in the response:** Burp Suite’s **Render** tab displays a **Users** section containing `wiener` and `carlos`. This is the first direct evidence that the server returned administrative data. The **Delete** links beside the names leave the server’s enforcement of deletion permissions unverified.

![Burp Suite displaying both usernames and deletion controls](evidence/AC-05-04-burp-render.png)

### Figure 5

**Record the initial account state:** The browser list matches the response in figure 4. Both `wiener` and `carlos` are present. This baseline identifies which account changed in the final view.

![Both wiener and carlos listed before deletion](evidence/AC-05-05-users.webp)

### Figure 6

**Assess the deletion response:** Burp Suite recorded `HTTP/2 302 Found`. The `Location` field points to the administrative page and `Content-Length` is `0`. The redirect contains no confirmation of the operation’s outcome. Verifying the account state is necessary before reporting a successful deletion.

![Redirect response with an empty body](evidence/AC-05-06-redirect.png)

### Figure 7

**Confirm the change:** The application reports `User deleted successfully!`. Compared with figure 5, only `wiener` remains. The success message and the absence of `carlos` confirm the deletion at the application level.

![Deletion confirmation with only wiener remaining](evidence/AC-05-07-result.webp)

## Root cause analysis

**Confirmed control failure:** The system denied direct access to the administrative page yet allowed both protected operations. The access decision on the external path failed to enforce permissions for the functions the application actually handled.

**Technical hypothesis.** The observations are consistent with the proxy evaluating a different path from the one the application processed. Review the trust placed in routing metadata such as `X-Original-URL` and the point at which the application checks permissions after resolving the route.

**Evidence needed for confirmation:** Correlate the proxy path, application route and authorization decision for each request. The captures alone cannot identify the exact proxy rule or code responsible.

## Security impact

- **Confidentiality** : The application disclosed two usernames to an unauthorized caller.
- **Integrity** : A caller without administrative privileges deleted one account.
- **Service access** : The affected user could lose access. The evidence does not establish the duration of disruption, recoverability or effects on other accounts.

## Remediation

| Priority | Control | Acceptance criteria |
| --- | --- | --- |
| 1 | Authenticate the caller and authorize listing and deletion separately. Deny by default when permission is absent. | Anonymous and standard users cannot list accounts. A read-only administrator cannot delete users. |
| 2 | Strip client-supplied routing overrides. Accept internal routing metadata only from trusted proxies. | Authorization covers the operation the application performs, including after a proxy rewrite. |
| 3 | Log the actor, target, authorization decision and outcome. | A denied deletion leaves the account intact and produces an audit record with the reason for denial. |

## SOC analysis

Start with a successful deletion in the administrative audit trail. Use a request ID assigned by trusted infrastructure to correlate the operation with the caller’s identity and permissions.

| Source | Fields | Investigative purpose |
| --- | --- | --- |
| Administrative audit trail | `action`, `target_id`, `result` | Identify the affected account and the final outcome. |
| Application | `actor_id`, `authn_state`, `authz_decision`, `app_route` | Establish the actor, authentication state and permission decision for the operation. |
| Proxy or WAF | `request_id`, `src_ip`, `edge_path`, `edge_decision` | Check the request source and the decision at the edge. |

**Priority signal** : An operation succeeds while the application explicitly records an unauthenticated caller or a denial for the same action. Legitimate proxy rewrites can explain path differences. The presence of `wiener` in the final list does not identify who deleted `carlos`.

The [sample SPL search](spl/01-request-review.spl) groups events by `request_id` and retains groups containing `user_list` or `user_delete`. These operations may have separate request IDs. Map index and field names to local data and review events missing request IDs or action fields separately. The search has not been run against production logs.

[OWASP · Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP · Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
