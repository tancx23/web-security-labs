# AC-01 · Unprotected admin functionality

**English** | [Tiếng Việt](README.vi.md) · [Access control](../README.md) · [Executive summary](README.en.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

## Finding

The lab exposed its user list and accepted the deletion of `carlos`. The public `robots.txt` file disclosed an administrative path. The account change establishes the impact of the authorization failure.

## Assessment objective

How far did the impact extend beyond disclosure of the path? The assessment of vertical access control considered two separate permissions, one for viewing account names and another for deleting an account.

## Evidence

### 1. Assess the public path disclosure

The `HTTP/2 200 OK` response belongs to `robots.txt`. Its `Disallow` entry refers to an administrative area. [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html#section-3) defines this directive as guidance for crawlers.

This response establishes that the public file contained the path. Whether the application exposed account data is a separate question.

![The robots.txt response highlights a Disallow directive. The session cookie value is redacted.](evidence/AC-01-00-robots.webp)

### 2. Establish what data the page returned

Burp Suite's **Render** view shows `wiener` and `carlos` under **Users**. The displayed request contains no `Cookie` or `Authorization` header. The response includes both account names.

Each name has a **Delete** link. The presence of the control leaves open whether the server would authorize a change.

![The user list contains wiener and carlos while the lab shows Not solved.](evidence/AC-01-01-user-list.webp)

### 3. Confirm the effect on the account

The application reported **User deleted successfully!**. The updated list retained `wiener` and no longer contained `carlos`. The lab changed from **Not solved** to **Solved**.

The difference between the two lists identifies the affected account. The confirmation and lab status establish that the deletion took effect in this exercise.

![The application confirms the deletion and displays only wiener in the updated list.](evidence/AC-01-02-lab-solved.webp)

## Root cause and impact

The application failed to enforce permissions for viewing and deleting accounts. Removing the path from `robots.txt` would only change the information available in that public file.

The lab demonstrated disclosure of usernames and an unauthorized change to account data. In production, the affected user could lose access to the service.

## Remediation and acceptance criteria

Enforce separate permissions for listing and deleting users on the server. Check the caller's permission for the specific operation and target before returning data or committing a change. Deny by default when the application cannot establish authorization.

| Acceptance criterion | Expected result |
| --- | --- |
| Caller lacks administrative access | The application returns no user list and leaves accounts unchanged. |
| Reviewer has read access only | The reviewer sees only permitted accounts. A deletion is denied. |
| Administrator has deletion permission | Only an authorized, in-scope account can be removed. |

[OWASP · Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## SOC analysis

**Prioritize the account deletion.** The 200 response in the first capture belongs to `robots.txt`. A crawler or clients sharing an IP could explain the web activity. Even a subsequent administrative request from the same IP leaves the actor and permission unresolved.

Identify a completed `user.delete` event for the affected account. Correlate the authorization decision using the deletion's own request ID. A list refresh may have a different ID. Without a shared identifier, treat IP, time and user agent as supporting context only.

The following searches are templates. They have not been run against live Splunk data.

| Source | Available evidence | Limit |
| --- | --- | --- |
| Web server, reverse proxy or WAF | Client IP, site, path, time, method, HTTP status and WAF action | A block-only log can miss allowed requests. HTTP 200 may contain a login page. |
| Application audit | Operation, actor, target and committed result | For asynchronous work, check completion separately from acceptance. |
| Identity and authorization services | Authentication state and access decision for a specific operation and resource | Current entitlements may differ from those at event time. |

### Prepare the data

1. In **Splunk → Search & Reporting**, replace `web`, `app_audit`, `authz` and `app.example.com` with actual indexes and application identifiers. For historical review, remove inline `earliest` and `latest` and select an absolute time range. The screenshots lack the timestamps needed to set it.
2. Map `src` to the trusted client IP at the proxy, `url_domain` to the destination site and `uri_path` to the path without the query string. Splunk's `host` may identify the log sender. Check extraction on a sample event.
3. Example audit fields use `operation=user.list|user.delete`, `outcome=success|failure`, `authn_state=authenticated|anonymous` and `authz_decision=allow|deny`. Map `actor_id` to the caller and `target_user` to the affected account. WAF `action=allow` only describes a network filtering decision.

### SPL 01 · Review the web timeline

Read the events in time order and compare IPs, user agents and status codes. Narrow to a verified source if appropriate. Replace the lab paths with those of the monitored application.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Show SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(uri_path="/robots.txt" OR uri_path="/administrator-panel" OR uri_path="/administrator-panel/*")
| sort 0 _time
| table _time src url_domain http_method uri_path status action user http_user_agent request_id
```

</details>

### SPL 02 · Identify related web activity within five minutes

Find an administrative request after a successful crawler file response on the same site and IP, with a positive gap of up to 300 seconds. Keep denials and redirects for triage. Treat this as low-priority context. Shared IPs, crawlers and monitoring agents can produce matches. Run SPL 03 independently even if this search is empty.

[`02-web-sequence.spl`](spl/02-web-sequence.spl)

<details>
<summary>Show SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-15m latest=now
(uri_path="/robots.txt" OR uri_path="/administrator-panel" OR uri_path="/administrator-panel/*")
| where isnotnull(src) AND src!="" AND src!="-"
| eval path=mvindex(split(uri_path,"?"),0)
| eval robots_ts=if(path="/robots.txt" AND tostring(status)="200",_time,null())
| sort 0 _time
| streamstats current=f max(robots_ts) AS prior_robots BY src url_domain
| eval gap_sec=_time-prior_robots
| where match(path,"^/administrator-panel(/|$)") AND gap_sec>0 AND gap_sec<=300
| eval robots_time=strftime(prior_robots,"%Y-%m-%d %H:%M:%S %z")
| table _time robots_time gap_sec src url_domain http_method path status action http_user_agent request_id
```

</details>

### SPL 03 · Review successful operations for permission conflicts

Each audit event must carry the final outcome and authorization context of the same operation. If decisions are logged separately, correlate with SPL 04 before classification. Both operations in this example require authentication. Adapt to the actual application policy.

[`03-audit-review.spl`](spl/03-audit-review.spl)

<details>
<summary>Show SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), decision=lower(trim(coalesce(authz_decision,"unknown"))), identity=lower(trim(coalesce(authn_state,"unknown")))
| eval principal=trim(coalesce(actor_id,"unknown")), target=trim(coalesce(target_user,"unknown"))
| eval reason=case(
    decision="deny" OR decision="denied", "DENY_WITH_SUCCESS",
    identity="anonymous" OR identity="unauthenticated", "ANONYMOUS_SUCCESS",
    decision!="allow" OR identity!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")), "INCOMPLETE_AUDIT",
    true(), "NO_CONFLICT")
| where reason!="NO_CONFLICT"
| eval priority=case(reason="INCOMPLETE_AUDIT","Review",op="user.delete","High",true(),"Medium")
| table _time app request_id src actor_id target_user operation outcome identity decision reason priority
```

</details>

### SPL 04 · Trace one request across sources

Replace `REPLACE_WITH_REQUEST_ID` with a trusted server-generated ID. Compare application, operation, actor and target. Check operation identifiers if one request includes multiple actions. When there is no shared ID, time, IP and account can narrow the search, but attribution remains uncertain.

[`04-request-trace.spl`](spl/04-request-trace.spl)

<details>
<summary>Show SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=app_audit app="app.example.com") OR (index=authz app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src http_method uri_path status action actor_id target_user operation authn_state authz_decision outcome
```

</details>

### Triage

| SPL 03 result | Recommended action |
| --- | --- |
| `DENY_WITH_SUCCESS` | Prioritize deletions. Verify that the denial applies to the completed operation, check account state and escalate confirmed conflicts. |
| `ANONYMOUS_SUCCESS` | Verify that the application explicitly recorded an anonymous caller. Check for service identities or logging gaps. |
| `INCOMPLETE_AUDIT` | Obtain the missing evidence. An unauthorized deletion remains unconfirmed. |
| No matches | Check source coverage, ingestion delays and field mapping. A flawed policy can still record `allow`. Independently compare entitlements and resource scope at event time. |

**Scheduling.** Establish a baseline first. A starting point for SPL 02 and 03 is every 5 minutes over 15 minutes, adjusted for ingestion lag. Deduplicate overlapping results using app, request ID, operation and target when available. Route data gaps separately. Limit the site, paths and time range before using `sort 0`.

### SPL 05 · Synthetic classification check

This search runs independently with `makeresults`. Expect six rows covering one permission conflict (`sample-1`), two anonymous operations (`sample-2`, `sample-5`) and three incomplete records (`sample-3`, `sample-6`, `sample-7`). The failed and authorized examples should drop out. This only checks classification logic.

[`05-audit-self-check.spl`](spl/05-audit-self-check.spl)

<details>
<summary>Show SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval app="app.example.com", request_id="sample-" . tostring(n), actor_id=if(n=2 OR n=3,null(),"sample-operator"), target_user=if(n=6,null(),"sample-account")
| eval operation=if(n=5,"user.list","user.delete"), outcome=if(n=4,"failure","success")
| eval authz_decision=case(n=1 OR n=4,"deny",n=3 OR n=7,null(),true(),"allow"), authn_state=case(n=2 OR n=5,"anonymous",n=3,null(),true(),"authenticated")
| search (operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), decision=lower(trim(coalesce(authz_decision,"unknown"))), identity=lower(trim(coalesce(authn_state,"unknown")))
| eval principal=trim(coalesce(actor_id,"unknown")), target=trim(coalesce(target_user,"unknown"))
| eval reason=case(
    decision="deny" OR decision="denied", "DENY_WITH_SUCCESS",
    identity="anonymous" OR identity="unauthenticated", "ANONYMOUS_SUCCESS",
    decision!="allow" OR identity!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")), "INCOMPLETE_AUDIT",
    true(), "NO_CONFLICT")
| where reason!="NO_CONFLICT"
| eval priority=case(reason="INCOMPLETE_AUDIT","Review",op="user.delete","High",true(),"Medium")
| table _time app request_id src actor_id target_user operation outcome identity decision reason priority
```

</details>

### Monitoring references

- [OWASP · Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · streamstats](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/streamstats)
- [Splunk · sort](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.3/search-commands/sort)
