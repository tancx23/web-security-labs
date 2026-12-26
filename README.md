# Web Security Labs

English | [Tiếng Việt](README.vi.md)

*tancx23 · PortSwigger Web Security Academy · Burp Suite · SOC*

These reports analyze HTTP evidence from PortSwigger training labs, assess impact and recommend fixes. Each report also identifies the data a SOC analyst would need to verify a similar incident.

## Access Control reports

**AC-07 · User ID controlled by request parameter, with unpredictable user IDs**
A public blog author link exposed another user's UUID, allowing the same authenticated session to retrieve that user's profile and API key via `/my-account?id=`. Includes detailed SOC log capture, correlation indicators, and SPL/KQL detection queries.
[Technical report](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.md) · [Executive summary](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/README.md#1-executive-summary) · [SPL](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/spl/profile-access-review.spl) · [Evidence](labs/access-control/07-user-id-controlled-by-request-parameter-unpredictable-ids/evidence/AC-07-carlos-api-key.jpg)

**AC-06 · IDOR exposed another user’s API key**
Two responses in the same authenticated session exposed different users’ profiles. The evidence confirms disclosure of another user’s API key. Subsequent use of that key remains unverified.
[Technical report](labs/access-control/06-user-id-controlled-by-request-parameter/README.md) · [Executive summary (VI)](labs/access-control/06-user-id-controlled-by-request-parameter/summary.vi.md) · [SPL](labs/access-control/06-user-id-controlled-by-request-parameter/spl/profile-access-review.spl)

**AC-05 · Broken access control exposed the user list and allowed account deletion**
A session without administrative privileges viewed two usernames and deleted one account.

**AC-04 · User role can be modified in user profile**
The email update feature allowed a standard user to grant themselves administrative privileges.

**AC-03 · User role controlled by request parameter**
The application trusted a role supplied by the browser.

**AC-02 · Unprotected admin functionality with unpredictable URL**
The storefront hid the admin link, yet the application still displayed user records and accepted a deletion.

**AC-01 · Unprotected admin functionality**
The application exposed account names and allowed a user to be deleted.

## Path Traversal reports

**PT-06 · File path traversal, validation of file extension with null byte bypass**
**PT-05 · File path traversal, validation of start of path**
**PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode**
**PT-03 · File path traversal, traversal sequences stripped non-recursively**
**PT-02 · File path traversal, traversal sequences blocked with absolute path bypass**
**PT-01 · File path traversal, simple case**

## Topic index

The study plan covers 32 topics. The 13 reports are grouped into Access Control (7) and Path Traversal (6).
