# AC-03 · User role controlled by request parameter

**English** | [Tiếng Việt](README.vi.md) · [Access control](../README.md) · [Executive summary](README.en.md)

PortSwigger Web Security Academy · Apprentice · **Solved**

## Finding

The application allowed the standard account `wiener` to use administrative functions. It relied on a browser-supplied role cookie to determine administrative privileges. In this lab, the vertical access control failure exposed the user list and led to the deletion of `carlos`.

## Assessment objective

Assess how the application enforces permissions for the standard account `wiener`, from the account page through access to the user list and the deletion of another account.

## Evidence

### 1. Initial account view

After sign-in, the **My Account** page for `wiener` showed **Home**, **My account** and **Log out**. The request captured in Burp Suite carried the role information and the session identifier in separate cookies.

![Figure 1. The original account page for wiener has no administrative link.](evidence/AC-03-01-account.webp)

### 2. Administrative navigation appeared in the same session

The two Burp Suite captures showed the same account and session identifier but different role information. The second response included an **Admin panel** link in the navigation bar.

![Figure 2. Burp Suite renders an Admin panel link on the same account page.](evidence/AC-03-02-navigation.webp)

The browser displayed **Admin panel** beside **My account**. The profile still read **Your username is: wiener**, linking the change in navigation to the original account.

![Figure 3. The browser displays the username wiener and the Admin panel link together.](evidence/AC-03-03-browser.webp)

### 3. The administration page exposed the user list

The **Users** page listed `wiener` and `carlos`, with a **Delete** link beside each name. The application had returned user management data to the standard account. This list also established which accounts were present before the deletion.

![Figure 4. The initial administrative list contains both wiener and carlos.](evidence/AC-03-04-users.webp)

### 4. Deletion of carlos confirmed

The application returned **User deleted successfully!**. Compared with Figure 4, the **Users** list now contained only `wiener`. The removal of `carlos` confirmed that the standard user could complete an operation reserved for administrators.

![Figure 5. The application confirms deletion and shows only wiener in the remaining list.](evidence/AC-03-05-result.webp)

*Cookie values, the email address and instance identifiers are redacted in the published evidence.*

## Root cause and impact

Authentication identifies the account using the service. Authorization determines which operations that account can perform on each resource. Here the application accepted a browser-supplied role as authority for a privileged operation while the signed-in account remained a standard user.

Figure 4 shows the `HttpOnly` and `Secure` attributes. The former restricts JavaScript access to the cookie and the latter limits its transmission to secure connections. Neither attribute establishes the account's administrative privileges.

The observed impact covers username disclosure and one account deletion. In production, the affected user could lose access. The evidence does not establish a persistent change to the assigned role of `wiener` or control over the entire service.

## Remediation and acceptance criteria

Resolve the authenticated account's permissions from a trusted server-side source. Check the permissions to list users and delete individual accounts separately. If authorization cannot be established, deny the operation before returning data or committing a change.

| Case | Expected outcome |
| --- | --- |
| Standard user | No administrative data is returned. Other accounts remain unchanged. |
| Read-only reviewer | Only in-scope accounts are visible. The server denies deletion. |
| Administrator | Changes are limited to accounts within the administrator's scope. |
| Browser role conflicts with assigned permissions | The server grants no additional privileges. |

[OWASP · Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) · [OWASP · Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## SOC analysis

**Prioritize completed deletions** where independent evidence shows the actor lacked permission for that target at event time. A role mismatch alone can also reflect a recent permission change or stale session data.

### Correlate the evidence

| Source | Investigative use |
| --- | --- |
| Web server or WAF | Reconstruct timing and locate request IDs. HTTP 200 may contain a message page. A WAF allow action describes traffic filtering. |
| Application audit | Identify the actor, target, action and final outcome. For asynchronous work, check completion by job ID. |
| Authorization service and entitlement history | Confirm permissions for the specific actor, operation, target and time. Include temporary or delegated access. |

For this case, start with the deletion event targeting `carlos`. Resolve the actor from the server records. The displayed username `wiener` alone cannot attribute a specific audit event. The screenshots omit the deletion time, HTTP status and request ID.

### Splunk data assumptions

Map `web`, `app_audit`, `authz` and `app.example.com` to the deployment. Remove inline `earliest` and `latest` for a historical investigation and select the relevant time range. These templates have not been run on a live Splunk deployment.

- `operation` is `user.list` or `user.delete`. The `outcome` field records the final business result. `actor_id` identifies the caller and `target_user` identifies the affected account.
- `authz_decision` records `allow` or `deny`. Enrich `permission_at_event` with `granted` or `not_granted` from independent entitlement history. Leave unknown values unset.
- `role_mismatch` is a proposed server-generated comparison between the browser's role claim and the assigned role. Record only `yes`, `no` or an unset value if comparison is unavailable. Exclude raw Cookie headers, session identifiers and tokens from logs.

### SPL 01 · Web timeline

Review responses for the monitored application. Use the trusted proxy client IP and the path without a query string. A shared IP cannot identify the actor.

[`01-web-timeline.spl`](spl/01-web-timeline.spl)

<details>
<summary>Show SPL</summary>

```spl
index=web url_domain="app.example.com" earliest=-30m latest=now
(uri_path="/my-account" OR uri_path="/admin" OR uri_path="/admin/*")
| sort 0 _time
| table _time src url_domain http_method uri_path status action user request_id
```

</details>

### SPL 02 · Compare the outcome with effective permissions

Run independently of the web search. This search assumes an enriched audit event per operation. If authorization data is separate, use SPL 03 to correlate it. The first matching condition sets the label.

[`02-role-conflicts.spl`](spl/02-role-conflicts.spl)

<details>
<summary>Show SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-15m latest=now
(operation="user.list" OR operation="user.delete")
| eval op=lower(trim(operation)), result=lower(trim(coalesce(outcome,"unknown")))
| eval decision=lower(trim(coalesce(authz_decision,"unknown"))), entitlement=lower(trim(coalesce(permission_at_event,"unknown")))
| eval mismatch=lower(trim(coalesce(role_mismatch,"unknown"))), actor=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    result="success" AND decision="deny","DENY_WITH_SUCCESS",
    result="success" AND entitlement="not_granted","OUTSIDE_PERMISSION",
    result="success" AND mismatch="yes","MISMATCH_WITH_SUCCESS",
    result="success" AND (decision!="allow" OR entitlement!="granted" OR in(actor,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown"))),"REVIEW_CONTEXT",
    result="denied" AND mismatch="yes","MISMATCH_DENIED",
    mismatch="yes","MISMATCH_OTHER",
    true(),"NO_MATCH")
| eval priority=case(in(finding,"NO_MATCH","REVIEW_CONTEXT","MISMATCH_OTHER"),"Review",finding="MISMATCH_DENIED","Low",finding="MISMATCH_WITH_SUCCESS","Medium",op="user.delete","High",true(),"Medium")
| where finding!="NO_MATCH"
| table _time app request_id src actor_id target_user op result decision entitlement mismatch finding priority
```

</details>

| Finding | Interpretation |
| --- | --- |
| `DENY_WITH_SUCCESS` or `OUTSIDE_PERMISSION` | Prioritize deletion. Verify the committed result, scope, delegated access and event time before escalation. |
| `MISMATCH_WITH_SUCCESS` | The operation succeeded despite differing roles. Verify the entitlement, including recent changes. |
| `MISMATCH_DENIED` | The recorded operation was denied. Check for a later successful event. |
| `REVIEW_CONTEXT` or `MISMATCH_OTHER` | Resolve missing context or an inconclusive outcome before attributing an incident. |

A valid permission can coexist with a stale role claim. Separate data quality reviews from incident alerts. Deduplicate by audit event ID across overlapping search windows.

### SPL 03 · Trace one request

Replace the placeholder with the trusted ID for the original operation. Check actor, target and operation when the same ID covers multiple events. A subsequent refresh can have a different ID.

[`03-request-trace.spl`](spl/03-request-trace.spl)

<details>
<summary>Show SPL</summary>

```spl
((index=web url_domain="app.example.com") OR (index=authz app="app.example.com") OR (index=app_audit app="app.example.com"))
request_id="REPLACE_WITH_REQUEST_ID" earliest=-30m latest=now
| sort 0 _time
| table _time index request_id src http_method uri_path status action actor_id target_user operation role_mismatch permission_at_event authz_decision outcome
```

</details>

### SPL 04 · Check audit coverage

The missing-field counts can overlap. If every event lacks the role comparison, the mismatch rule cannot measure that signal. Verify ingestion independently when the search returns no rows.

[`04-coverage.spl`](spl/04-coverage.spl)

<details>
<summary>Show SPL</summary>

```spl
index=app_audit app="app.example.com" earliest=-24h latest=now
(operation="user.list" OR operation="user.delete")
| eval no_id=if(in(trim(coalesce(request_id,"-")),"","-","unknown"),1,0)
| eval no_compare=if(in(lower(trim(role_mismatch)),"yes","no"),0,1)
| eval no_permission=if(in(lower(trim(permission_at_event)),"granted","not_granted"),0,1)
| eval no_decision=if(in(lower(trim(authz_decision)),"allow","deny"),0,1)
| stats count AS events sum(no_id) AS missing_id sum(no_compare) AS missing_comparison sum(no_permission) AS missing_entitlement sum(no_decision) AS missing_decision BY app operation
```

</details>

### SPL 05 · Synthetic classification check

Run separately with no index dependency. Expect eight PASS rows. Case 7 is an authorized deletion that SPL 02 would exclude. This exercises the labels only, not field extraction or real data coverage.

[`05-self-check.spl`](spl/05-self-check.spl)

<details>
<summary>Show SPL</summary>

```spl
| makeresults count=8
| streamstats count AS n
| eval operation=if(n=6 OR n=8,"user.list","user.delete"), actor_id="demo-actor", target_user=if(operation="user.delete","demo-target",null())
| eval outcome=case(n=5,"denied",n=6,"failure",true(),"success")
| eval authz_decision=if(n=1 OR n=5,"deny","allow"), permission_at_event=case(n=2 OR n=8,"not_granted",n=4,null(),true(),"granted")
| eval role_mismatch=if(in(n,2,3,5,6),"yes","no")
| eval expected=case(n=1,"DENY_WITH_SUCCESS",n=2 OR n=8,"OUTSIDE_PERMISSION",n=3,"MISMATCH_WITH_SUCCESS",n=4,"REVIEW_CONTEXT",n=5,"MISMATCH_DENIED",n=6,"MISMATCH_OTHER",n=7,"NO_MATCH")
| eval op=lower(trim(operation)), result=lower(trim(coalesce(outcome,"unknown")))
| eval decision=lower(trim(coalesce(authz_decision,"unknown"))), entitlement=lower(trim(coalesce(permission_at_event,"unknown")))
| eval mismatch=lower(trim(coalesce(role_mismatch,"unknown"))), actor=trim(coalesce(actor_id,"-")), target=trim(coalesce(target_user,"-"))
| eval finding=case(
    result="success" AND decision="deny","DENY_WITH_SUCCESS",
    result="success" AND entitlement="not_granted","OUTSIDE_PERMISSION",
    result="success" AND mismatch="yes","MISMATCH_WITH_SUCCESS",
    result="success" AND (decision!="allow" OR entitlement!="granted" OR in(actor,"","-","unknown") OR (op="user.delete" AND in(target,"","-","unknown"))),"REVIEW_CONTEXT",
    result="denied" AND mismatch="yes","MISMATCH_DENIED",
    mismatch="yes","MISMATCH_OTHER",
    true(),"NO_MATCH")
| eval priority=case(in(finding,"NO_MATCH","REVIEW_CONTEXT","MISMATCH_OTHER"),"Review",finding="MISMATCH_DENIED","Low",finding="MISMATCH_WITH_SUCCESS","Medium",op="user.delete","High",true(),"Medium")
| eval check_result=if(finding=expected,"PASS","FAIL")
| table n operation outcome expected finding priority check_result
```

</details>

### Monitoring references

- [OWASP · Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk · CIM Web](https://help.splunk.com/en/splunk-cloud-platform/common-information-model/8.5/data-models/web)
- [Splunk · Comparison and conditional functions](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/evaluation-functions/comparison-and-conditional-functions)
- [Splunk · makeresults](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/makeresults)
