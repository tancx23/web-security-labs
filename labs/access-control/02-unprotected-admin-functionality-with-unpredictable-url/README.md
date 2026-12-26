# AC-02 · Unprotected admin functionality with unpredictable URL

**English** | [Tiếng Việt](README.vi.md) · [Access control](../README.md) · [Executive summary](README.en.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

## Finding

The storefront omitted the **Admin panel** link when `isAdmin` was `false`. The administration page still displayed the user list, and the application confirmed the deletion of `carlos`. The hidden navigation and unpredictable URL left administrative functions exposed.

## Assessment objective

Did the server enforce the same privilege boundary as the navigation menu? This assessment of vertical access control considered permission to view accounts separately from permission to delete them.

## Evidence

### 1. Determine what the interface condition controls

The storefront shows **Home** and **My account**. In the corresponding JavaScript, `isAdmin` is `false`, so the branch that creates the **Admin panel** link does not run. The browser still receives the link definition.

This explains the missing menu item. The client-side value alone cannot establish how the server handles an administrative operation.

![Storefront navigation alongside the JavaScript condition that controls the Admin panel link.](evidence/AC-02-01-navigation.webp)

### 2. Assess access to the user list

The administration page displayed `wiener` and `carlos` under **Users**. Both names were visible even though the storefront had omitted the administrative link.

The page exposed account information. The **Delete** links beside the names provided no evidence yet that the server would accept a change.

![The original list displays two accounts with a Delete link beside each name.](evidence/AC-02-02-user-list.webp)

### 3. Assess the effect of the deletion

The application reported **User deleted successfully!**. The list retained `wiener`, while `carlos` was absent. The **Solved** badge confirmed completion of the lab.

The change in account state establishes the integrity impact alongside the earlier disclosure of usernames.

![The application confirms the deletion. Only wiener remains in the list.](evidence/AC-02-03-solved.webp)

## Root cause and impact

The `isAdmin` condition controls navigation in the browser. The server still needs to authorize each operation, even at an unpredictable URL. The evidence cannot distinguish an omitted check from a misconfigured policy.

The demonstrated impact covers disclosure of account names and deletion of one account. The assessment does not establish control of other administrative functions.

## Remediation and acceptance criteria

Enforce separate permissions for listing and deleting users on the server. Check the caller's permission for the specific operation and target before returning data or committing a change. Deny by default when the application cannot establish authorization.

| Acceptance criterion | Expected result |
| --- | --- |
| Caller lacks administrative access | The application returns no user list and leaves accounts unchanged. |
| Reviewer has read access only | The reviewer sees only permitted accounts. A deletion is denied. |
| Administrator has deletion permission | Only an authorized, in-scope account can be removed. |

[OWASP · Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## SOC analysis

**Prioritize unauthorized operations even when the URL changes.** Ordinary access logs cannot establish whether someone opened developer tools or read browser-side JavaScript. The `isAdmin` flag in the screenshot leaves the server-side identity unresolved.

Start with a completed `user.delete` event. Compare the actor, target and effective permissions at event time. Correlate the deletion's request ID across sources. For asynchronous processing, verify the final result by job ID. Use the earlier `user.list` event to assess exposure.

The following searches are templates. They have not been run against live Splunk data.

| Source | Required evidence | Question |
| --- | --- | --- |
| Web server, reverse proxy or WAF | Time, site, source IP, route, method, status, request ID | Which requests were logged? Does the WAF record permitted requests? |
| Application audit | Actor, operation, target, final outcome | Did the service return data or commit a change? |
| Authorization service and entitlement history | Decision and permissions for this target at event time | Did the application's decision match the caller's assigned access? |

### Prepare the data

- In **Splunk → Search & Reporting**, map `web`, `app_audit`, `authz`, `app.example.com` and example fields to the deployment. Remove inline `earliest` and `latest` for historical investigations and select an absolute time range. The screenshots lack precise timestamps.
- `route_id` is a stable name supplied by the gateway or application. Map both examples to the configured routes. The literal path in SPL 01 applies only to this lab instance. Use a query-free `uri_path`.
- SPL 02 expects a single event with `user.list` or `user.delete`, final outcome `success`, authentication state `authenticated` or `anonymous`, and decision `allow` or `deny`. Use SPL 03 for separate logs. WAF actions describe filtering and cannot substitute for application authorization.
- Enrich `permission_at_event` from independent entitlement history for the same actor, operation, target and time. Use `not_granted` only for an explicit lack of permission. Leave missing context unset. Never derive permissions from the browser's `isAdmin` flag.

### SPL 01 · Web timeline

Review recorded requests for the monitored application. Verify client IP handling at the trusted proxy. Use route IDs where available. A shared IP cannot identify the actor.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Show SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(route_id="admin.users" OR route_id="admin.users.delete" OR uri_path="/admin-digif4" OR uri_path="/admin-digif4/*")
| sort 0 _time
| table _time src url_domain route_id http_method uri_path status action request_id
```

</details>

### SPL 02 · Successful operations and permission conflicts

Run independently of web traffic. The first matching condition determines the label. Check the remaining columns for additional conflicts. Separate Review results from incident alerts.

[`02-audit-conflicts.spl`](spl/02-audit-conflicts.spl)

<details>
<summary>Show SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval op=lower(trim(operation)), authn=lower(trim(coalesce(authn_state,"unknown"))), decision=lower(trim(coalesce(authz_decision,"unknown")))
| eval entitlement=lower(trim(coalesce(permission_at_event,"unknown"))), principal=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    decision="deny","DENY_WITH_SUCCESS",
    authn="anonymous","ANONYMOUS_SUCCESS",
    entitlement="not_granted","OUTSIDE_PERMISSION",
    decision!="allow" OR authn!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")),"INCOMPLETE_AUDIT",
    entitlement!="granted","UNVERIFIED_PERMISSION",
    true(),"NO_CONFLICT")
| eval priority=case(in(finding,"INCOMPLETE_AUDIT","UNVERIFIED_PERMISSION"),"Review",finding="NO_CONFLICT","None",op="user.delete","High",true(),"Medium")
| where finding!="NO_CONFLICT"
| table _time app request_id src actor_id target_user op outcome authn decision entitlement finding priority
```

</details>

| Finding | Triage |
| --- | --- |
| `DENY_WITH_SUCCESS` | Verify that the denial and completed operation share the same target and scope. |
| `ANONYMOUS_SUCCESS` | Verify that the application explicitly identified an anonymous actor. |
| `OUTSIDE_PERMISSION` | Compare an apparent success with independent entitlement history, including delegation and emergency grants. |
| `INCOMPLETE_AUDIT` or `UNVERIFIED_PERMISSION` | Investigate data quality. Missing evidence cannot establish an unauthorized action. |

**Operational use.** Start with a five-minute schedule and a 15-minute lookback for SPL 02. Tune for ingestion delay. Deduplicate by unique audit event ID where available. Prioritize conflicting deletions over list access. Confirm the account state and preserve the audit record before escalation. Never log tokens or session cookies.

### SPL 03 · Trace the original request

Replace the placeholder with a trusted request ID. Verify operation, actor and target, especially if several operations share a request. A matching timestamp alone is insufficient.

[`03-request-trace.spl`](spl/03-request-trace.spl)

<details>
<summary>Show SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=authz app="app.example.com") OR (index=app_audit app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src route_id http_method uri_path status action actor_id target_user operation authn_state authz_decision outcome
```

</details>

### SPL 04 · Audit data quality

Count missing identifiers, decisions and independent permissions among recorded successes. The columns overlap. Empty results may indicate missing ingestion. Compare with application totals before drawing conclusions.

[`04-audit-coverage.spl`](spl/04-audit-coverage.spl)

<details>
<summary>Show SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-24h latest=now
(operation="user.list" OR operation="user.delete") outcome="success"
| eval has_id=if(in(trim(coalesce(request_id,"-")),"","-","unknown"),0,1)
| eval has_decision=if(in(lower(trim(authz_decision)),"allow","deny"),1,0)
| eval has_permission=if(in(lower(trim(permission_at_event)),"granted","not_granted"),1,0)
| stats count AS events sum(has_id) AS linked sum(has_decision) AS decisions sum(has_permission) AS entitlements BY app operation
| eval missing_id=events-linked, missing_decision=events-decisions, missing_permission=events-entitlements
| table app operation events missing_id missing_decision missing_permission
```

</details>

### SPL 05 · Synthetic classification check

Run this standalone search in Splunk. Expect eight PASS rows. It checks classification and exclusion of a failed operation. It cannot validate production fields or log coverage.

[`05-self-check.spl`](spl/05-self-check.spl)

<details>
<summary>Show SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval operation=if(n=2 OR n=7,"user.list","user.delete"), outcome=if(n=8,"failure","success")
| eval actor_id=if(n=2,null(),"sample-actor"), target_user=if(n=4 OR operation="user.list",null(),"sample-target")
| eval authn_state=if(n=2,"anonymous","authenticated"), authz_decision=case(n=1 OR n=8,"deny",n=7,null(),true(),"allow")
| eval permission_at_event=case(n=3,"not_granted",n=5,null(),true(),"granted")
| eval expected=case(n=1,"DENY_WITH_SUCCESS",n=2,"ANONYMOUS_SUCCESS",n=3,"OUTSIDE_PERMISSION",n=4 OR n=7,"INCOMPLETE_AUDIT",n=5,"UNVERIFIED_PERMISSION",n=6,"NO_CONFLICT",n=8,"EXCLUDED")
| eval op=lower(trim(operation)), authn=lower(trim(coalesce(authn_state,"unknown"))), decision=lower(trim(coalesce(authz_decision,"unknown")))
| eval entitlement=lower(trim(coalesce(permission_at_event,"unknown"))), principal=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    decision="deny","DENY_WITH_SUCCESS",
    authn="anonymous","ANONYMOUS_SUCCESS",
    entitlement="not_granted","OUTSIDE_PERMISSION",
    decision!="allow" OR authn!="authenticated" OR in(principal,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown")),"INCOMPLETE_AUDIT",
    entitlement!="granted","UNVERIFIED_PERMISSION",
    true(),"NO_CONFLICT")
| eval priority=case(in(finding,"INCOMPLETE_AUDIT","UNVERIFIED_PERMISSION"),"Review",finding="NO_CONFLICT","None",op="user.delete","High",true(),"Medium")
| eval actual=if(outcome="success",finding,"EXCLUDED")
| eval result=if(actual=expected,"PASS","FAIL")
| table n operation outcome expected actual result
```

</details>

### Monitoring references

- [OWASP · Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · Comparison and conditional functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/evaluation-functions/comparison-and-conditional-functions)
- [Splunk · makeresults](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/makeresults)
