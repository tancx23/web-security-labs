# PT-06 · File path traversal, validation of file extension with null byte bypass

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

**The product image service returned data from the Linux account file `/etc/passwd`.** Captures 1 and 3 both show `200 OK` and `image/jpeg`. The difference appears on line 6, where the response body begins. Capture 1 contains binary image data. Capture 3 contains account records.

| Scope | Details |
| --- | --- |
| Lab | File path traversal, validation of file extension with null byte bypass |
| Platform | PortSwigger Web Security Academy · Practitioner |
| Lab classification | Path Traversal · File extension validation in the presence of a NUL character |
| Affected function | Product image delivery via `GET /image` |
| MITRE mapping | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) covers path confinement and [CWE-158](https://cwe.mitre.org/data/definitions/158.html) covers improper NUL handling. |

## Evidence

### Capture 1 : Normal response for product image 5.jpg

The original request referenced `5.jpg`. The server declared a `Content-Length` of 184,879 bytes. The opening bytes of the body contain binary data and an `Exif` marker, consistent with a JPEG. This response establishes the baseline for normal image delivery.

![Image response for 5.jpg with an Exif marker on line 6](evidence/PT-06-01-product-image.png)

### Capture 2 : The service returns “No such file”

The server returned `400 Bad Request` with a 14-byte JSON string, `"No such file"`. The client received only an error message. Distinguishing a filename validation failure from a file-open error would require the validation decision and file access result from server logs.

![HTTP 400 response containing the JSON string No such file](evidence/PT-06-02-file-error.png)

### Capture 3 : Path traversal exposes Linux account records from /etc/passwd

The server declared `image/jpeg`, yet the body contains seven colon-separated fields per line. The visible account names, user and group IDs, home directories and login shells match the [Linux account record format](https://man7.org/linux/man-pages/man5/passwd.5.html).

The response confirms **disclosure of local account metadata** in the lab. The `x` in the password field is a placeholder. The records shown contain no plaintext passwords or password hashes.

![Four system account records under an image/jpeg response header](evidence/PT-06-03-response.png)

### Response comparison

| Capture | HTTP status | Declared media type | Content-Length (bytes) | Response body |
| --- | --- | --- | ---: | --- |
| [1](evidence/PT-06-01-product-image.png) | 200 OK | `image/jpeg` | 184,879 | Binary data with Exif |
| [2](evidence/PT-06-02-file-error.png) | 400 Bad Request | `application/json` | 14 | `"No such file"` |
| [3](evidence/PT-06-03-response.png) | 200 OK | `image/jpeg` | 2,316 | Linux account records |

The public excerpts preserve the start of each Burp Suite response. They exclude the request panes, session cookies, lab hostname and individual lab user accounts. The supplied description says `Not solved`. The captures confirm disclosure but do not show the platform’s completion status.

## Root cause and impact

The lab describes a check on the filename extension. This check establishes one property of the input string. The application must also verify that the actual file belongs to the approved image store and contains valid image data.

NUL handling becomes a risk when components interpret the same filename differently. The service may then open a different file from the one it validated. Here, the response shows that the client received data outside the product image collection. Identifying the exact component responsible would require application code or server traces.

Account names, home directories and login shells can reveal how the host organizes service accounts. The evidence does not establish file modification, command execution or account compromise.

### Do these captures identify a JavaScript extension check?

[DevTools Sources](https://developer.chrome.com/docs/devtools/sources) shows resources loaded by the page, including client-side JavaScript. When validation runs entirely on the [server](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/First_steps/Introduction), an ordinary HTTP response exposes the result of that processing. The three Burp Suite captures do not identify a programming language, validation function or execution environment.

## Remediation and acceptance criteria

| Control | Acceptance criterion |
| --- | --- |
| Map image IDs to a server-managed catalog. | Valid IDs return the intended images. Unknown IDs trigger no file read. |
| Interpret filenames consistently and reject NUL characters and malformed input before opening files. | The service records the reason for rejection and stops before filesystem access. |
| Confine file opens to the image store after resolving paths and symbolic links. | The actual file matches the authorized object and lies within the approved scope. |
| Verify image formats at ingestion and control outgoing content. | The service distributes only valid images. Invalid content is neither sent nor cached. |

## SOC analysis

### Detecting unusual traffic

For file delivery services, distinguish **unusual input**, **out-of-scope access** and **data sent to a client**. Each calls for different evidence.

- **WAF and proxy logs** can reveal bursts of validation failures, unusual counts of distinct resources and changes in error rates by source, identity and route. Compare with the service baseline, deployment activity and scheduled bulk downloads.
- **Application logs** should identify targets outside the approved scope and discrepancies between authorized and opened objects. A single unexpected read warrants investigation.
- **Delivery logs** can capture the observed content class, volume relative to comparable resources, response source and connection state. An unusual size helps prioritize review.

When application telemetry includes content classification, compare the approved resource class with the class independently observed by the service. Deriving both fields from a user-supplied extension would conceal mismatches in the outgoing data.

### Investigating access outcomes

Correlate WAF, proxy, application and file access events by request or trace ID. Check cache activity because a client can receive content without a fresh read at the origin.

| Evidence for the same request | Assessment and next action |
| --- | --- |
| The WAF blocked without forwarding, or the application denied access before reading. No cached content was served. | **Blocked.** Record the enforcement layer and rule. |
| The application recorded an open or read failure and sent only an error. | **Read failed.** Verify the reason in application logs. |
| The service read an out-of-scope file, but the source of outgoing data is unknown. | **Read confirmed, disclosure unverified.** Match the resource identity to the response. |
| Client evidence or delivery records link out-of-scope content to bytes actually sent. | **Disclosure confirmed.** Identify recipients, time range, affected resources and the extent of the transfer. |
| Only a status code, declared media type or size is available. | **Inconclusive.** Collect access and transfer records. |

An interrupted connection may have carried part of the content. Determine what left the service before the interruption. For confirmed disclosure, preserve evidence, scope related requests and coordinate resource isolation or cache cleanup.

<details>
<summary>Splunk SPL · Detect unusual traffic and trace a request</summary>

The examples use illustrative indexes and normalized fields. Map them to actual log sources before use. Resource scope and validation results must come from application events or a trusted enrichment process.

**1. Find request groups for review**

The example assumes one access event per request. It flags individual out-of-scope requests and groups with repeated validation failures. Tune the illustrative five-minute window and three-failure threshold for each service.

Compare `approved_object` and `opened_object` only if both use the same identifier scheme for a single request and are present on the same enriched event. A missing field skips this comparison. Check legitimate mappings before classifying an incident.

```spl
index=web_access service_type="file_delivery"
| eval mismatch=if(isnotnull(approved_object) AND isnotnull(opened_object)
                   AND approved_object!=opened_object,1,0)
| bin _time span=5m
| eval invalid=if(validation_result="invalid",1,0),
       outside=if(resource_scope="outside",1,0),
       failed=if(status>=400 AND status<500,1,0)
| stats count AS requests sum(invalid) AS invalid_requests
        sum(mismatch) AS mismatches sum(outside) AS outside_requests sum(failed) AS errors_4xx
        dc(resource_id) AS resources values(request_id) AS request_ids
        BY _time src service route
| where mismatches>0 OR outside_requests>0 OR invalid_requests>=3
| sort 0 - mismatches - outside_requests - invalid_requests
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
        access_decision read_result approved_object opened_object
        expected_class observed_class response_source body_bytes_sent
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
