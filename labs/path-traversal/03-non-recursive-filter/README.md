# PT-03 · File path traversal, traversal sequences stripped non-recursively

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

Two responses from the product image service returned `200 OK` and declared `image/jpeg`. Capture 3 contains JPEG data. Capture 6 contains Linux account records from `/etc/passwd`. **The response body confirms that the service disclosed data outside the image directory.**

| Scope | Details |
| --- | --- |
| Platform | PortSwigger Web Security Academy |
| Topic and level | Path Traversal · Practitioner |
| Feature | Product images served by `GET /image` |
| Filter described in the lab | The application filters the filename once without rechecking the result. |
| MITRE CWE mapping | [CWE-22 · Improper Limitation of a Pathname to a Restricted Directory](https://cwe.mitre.org/data/definitions/22.html) |
| Finding | Disclosure confirmed in the lab. Remediation remains unverified. |

## Evidence

### Capture 1 : Image for the Hologram Stand In product

The `img` element above the product name references `12.jpg` through the `/image` service. The element below the name uses `rating1.png` for the product rating. This distinction identifies `12.jpg` as the product image for the comparison.

![The product image appears above the product name and the rating image below it](evidence/PT-03-01-product-html.png)

### Capture 2 : Resource structure in DevTools

The **Sources** panel lists several product images under the same `/image` URL path, each with a different `filename` value. The entry for `12.jpg` matches the HTML. This view shows how the browser addresses resources. It does not establish their physical location on the server.

![DevTools lists 12.jpg alongside other product images](evidence/PT-03-02-browser-resources.png)

### Capture 3 : Normal product image response

The service returned `200 OK`, `Content-Type: image/jpeg` and `Content-Length: 236166`. The binary data and `Exif` marker on line 6 are consistent with the declared JPEG format.

![Burp Suite showing the normal response for 12.jpg](evidence/PT-03-03-product-image.png)

### Capture 4 : Absolute path

The application returned `400 Bad Request` with the 14-byte JSON string `"No such file"`. This response contains no file data and does not reveal how the server processed the path.

![HTTP 400 and No such file for the absolute path](evidence/PT-03-04-absolute-path.png)

### Capture 5 : Relative path

The response again contained `400 Bad Request` and `"No such file"`. The lab description states that the application filters filenames before use, which could explain this outcome. Identical error messages do not establish that both requests failed for the same reason.

![HTTP 400 and No such file for the relative path](evidence/PT-03-05-relative-path.png)

### Capture 6 : Relative path with nested traversal sequences

This case illustrates the PortSwigger lab **File path traversal, traversal sequences stripped non-recursively**. The term *nested sequences* describes the input. *Non-recursive filtering* describes the application's handling of the filename.

The service returned `200 OK` with `image/jpeg`, just as in capture 3. Starting at line 6, the response body contains text records with seven colon-separated fields. Account names, user and group IDs, home directories and login shells match the structure of `/etc/passwd`. This evidence confirms that **Path Traversal** exposed local Linux account information through the image service.

![The response declares image/jpeg above Linux account records](evidence/PT-03-06-response.png)

### Comparison of the four Burp Suite responses

| Capture | Case | HTTP | Content-Type | Content-Length (bytes) | Response body |
| :---: | --- | --- | --- | ---: | --- |
| [3](evidence/PT-03-03-product-image.png) | Product image | 200 OK | `image/jpeg` | 236,166 | JPEG data |
| [4](evidence/PT-03-04-absolute-path.png) | Absolute path | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [5](evidence/PT-03-05-relative-path.png) | Relative path | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [6](evidence/PT-03-06-response.png) | Relative path with nested sequences | 200 OK | `image/jpeg` | 2,316 | Linux account records |

## Root cause and impact

PortSwigger describes a single pass over the filename. That filtering did not ensure that the file the service opened stayed inside the image directory. Capture 6 demonstrates the failure of this restriction. The screenshots do not establish the exact server-side implementation.

The response exposed account names, IDs, home directories and login shells. The `x` in the password field is a placeholder. The evidence does not establish plaintext password disclosure, file modification or command execution.

## Remediation and acceptance criteria

| Proposed change | Acceptance criterion |
| --- | --- |
| Map image IDs to a server-managed catalog. | Valid IDs return the correct product image. Unknown IDs return no file content. |
| Restrict file opens to the image directory, including when symbolic links are present. | The service denies access to out-of-scope resources before reading them. An application event records the decision. |
| Restrict the service account's read permissions and isolate image storage from system data. | The service can read only the resources required for image delivery. |

## SOC analysis

**Investigation goals.** Determine whether the request was unusual, whether the service read a resource outside the caller's permissions and whether the service returned that data to the caller. Each conclusion requires separate evidence.

### Detecting unusual traffic

Establish normal traffic patterns by service, file delivery route and user group. Compare similar time periods to account for scheduled activity.

| Signal | What to check |
| --- | --- |
| A file parameter violates the application's expected format | Correlate WAF alerts with application validation and resource scope. Prioritize even a single request involving an out-of-scope resource. |
| A source or account requests many distinct resources in a short period | Compare volume, distinct resource count and error rate with the baseline for that route. Account for synchronization jobs, bulk downloads and shared IP addresses. |
| A successful response follows repeated denials | Reconstruct the timeline by account and service. Determine whether the later resource relates to the earlier requests or represents a separate legitimate transaction. |
| Response size, resource category or transfer state is unusual | Compare similar legitimate responses. Check caching, compression and partial downloads before assigning priority. |

### Investigating individual requests

1. **Scope the event.** Record the timestamp, time zone, service, HTTP method, route and source. Correlate events using a request ID assigned by a trusted component. If a shared ID is unavailable, use time, source, route and account together and record the lower confidence.
2. **Review WAF and proxy decisions.** Check the final action, matching rule, client status, upstream status and cache result. An `ALLOW` action describes only the WAF decision. A cache hit can produce a response without a new application event.
3. **Verify application activity.** Compare the caller's permissions with the resolved resource. Check the authorization decision and file read outcome. When necessary, consult operating system audit events to identify the process and file. A file open alone does not establish transmission.
4. **Verify outbound data.** Correlate the response body source with the resource read, actual body bytes sent and connection state. Error pages also have bodies. An interrupted connection can still result in partial disclosure.
5. **Determine scope.** Review related requests by source, account, service and resource. Record the first and last events, distinct request count, affected resources and remaining evidence gaps.

### Decision criteria

| Evidence | Conclusion and action |
| --- | --- |
| The WAF blocked the request without forwarding it, or the application denied access before reading and returned no out-of-scope data | **Prevented for this request.** Examine related requests individually. |
| The service recorded a missing file or a failed read, with no out-of-scope data returned from another source | **Retrieval failed.** The failure alone does not establish that a security control intervened. |
| Evidence consists only of HTTP status, a WAF allow decision, a byte count or incomplete logs | **Inconclusive.** Obtain application, proxy or cache evidence. |
| The service read a resource beyond the caller's permissions, but the response contents remain unknown | **Unauthorized read confirmed, external disclosure unverified.** Escalate and investigate response delivery. |
| Response evidence or correlated logs establish that unauthorized content was sent to the client | **Disclosure confirmed.** Assess partial or complete transfer, preserve evidence and initiate incident response. |

Retain request IDs, minimized resource identifiers and processing outcomes. Exclude session cookies, tokens and raw file contents from routine monitoring logs.

<details>
<summary>Splunk SPL · Detect unusual traffic and trace a request</summary>

The examples use illustrative indexes and normalized fields. Map them to actual log sources before use. Resource scope and validation results must come from application events or a trusted enrichment process.

**1. Find request groups for review**

The example assumes one access event per request. It flags individual out-of-scope requests and groups with repeated validation failures. Tune the illustrative five-minute window and three-failure threshold for each service.

```spl
index=web_access service_type="file_delivery"
| bin _time span=5m
| eval invalid=if(validation_result="invalid",1,0),
       outside=if(resource_scope="outside",1,0),
       failed=if(status>=400 AND status<500,1,0)
| stats count AS requests sum(invalid) AS invalid_requests
        sum(outside) AS outside_requests sum(failed) AS errors_4xx
        dc(resource_id) AS resources values(request_id) AS request_ids
        BY _time src service route
| where outside_requests>0 OR invalid_requests>=3
| sort 0 - outside_requests - invalid_requests
```

Missing `resource_scope` or `validation_result` values can cause missed detections. Check field coverage before use. The `request_ids` list includes legitimate requests in the same group.

**2. Correlate a request across log sources**

Select the investigation time range in Splunk and replace `SERVICE_ID` and `REQUEST_ID` with the relevant values. The example assumes a shared request ID. If components assign separate IDs, use a mapping or a shared trace ID.

```spl
(index=waf OR index=web_access OR index=app_audit)
service="SERVICE_ID" request_id="REQUEST_ID"
| sort 0 _time
| table _time index service request_id src route waf_action rule_id
        status upstream_status cache_status resource_id resource_scope
        access_decision read_result response_source body_bytes_sent
        transfer_state
```

Read the timeline against the decision criteria above. An empty field indicates missing information in that event. Check other sources before drawing a conclusion.

</details>

### Prevention and monitoring references

- [Microsoft Learn · Controlling file paths derived from user input](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca3003#how-to-fix-violations)
- [AWS WAF · Log fields and terminating actions](https://docs.aws.amazon.com/waf/latest/developerguide/logging-fields.html)
- [Apache HTTP Server · Connection status and transfer sizes](https://httpd.apache.org/docs/2.4/mod/mod_log_config.html#formats)
- [Splunk · Aggregating events with stats](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/9.4/search-commands/stats)

[Back to Path Traversal](../README.md) · [Executive summary](README.en.md)
