# PT-04 · File path traversal, traversal sequences stripped with superfluous URL-decode

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

**The product image service returned the contents of `/etc/passwd` in a response labeled as a JPEG.** Both the normal `5.jpg` response and the disclosure carried `200 OK` and `image/jpeg`. The response bodies distinguish the two events. One contains binary image data. The other contains Linux account records.

| Scope | Details |
| --- | --- |
| Lab matching the captures | File path traversal, traversal sequences stripped with superfluous URL-decode |
| Topic and level | [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs) · Path Traversal · Practitioner |
| Affected function | Product image delivery via `GET /image` |
| Lab classification | Path traversal associated with redundant URL decoding |
| MITRE mapping | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) covers path confinement. [CWE-174](https://cwe.mitre.org/data/definitions/174.html) describes the related risk of decoding the same input twice. |
| Assessment | Disclosure confirmed in the lab. No post-remediation results are available. |

## Evidence

### Capture 1 : Product image for Cheshire Cat Grin

The product’s `img` element references `5.jpg`. The value `16` belongs to the product details link, and `rating3.png` is the rating graphic. This identifies `5.jpg` as the correct file for the baseline comparison.

![Product markup showing 5.jpg next to Cheshire Cat Grin](evidence/PT-04-01-product-html.png)

### Capture 2 : Browser resources in DevTools

The **Sources** panel lists `5.jpg` alongside several other numbered images. The panel shows resources loaded by the browser. The physical directory structure on the server remains unknown.

![Browser resource list containing the entry for 5.jpg](evidence/PT-04-02-browser-resources.png)

### Capture 3 : Normal response for 5.jpg

The service returned `200 OK` and declared `image/jpeg`. Binary data containing the `Exif` marker begins on line 6, consistent with a JPEG. This response establishes the baseline for normal image delivery.

![Product image response showing Content-Length 184879 and Exif](evidence/PT-04-03-product-image.png)

### Capture 4 : Absolute path returns “No such file”

The service returned `400 Bad Request`. The entire response body was the JSON string `"No such file"`. A failed lookup and a denied request could both produce this message if the application uses a common error response.

![JSON error response for the absolute path case](evidence/PT-04-04-absolute-path.png)

### Capture 5 : Relative path returns the same error

The status, media type and error message match capture 4. Neither response delivered file contents. Server logs would be needed to establish whether both requests failed at the same stage.

![Relative path response with status 400 and No such file](evidence/PT-04-05-relative-path.png)

### Capture 6 : Relative path with nested sequences

The response body again contains only `"No such file"`. The three matching errors show that different inputs received the same external response. The application’s validation decision and file-open result would help establish the reason for each error.

![Error response containing the 14-byte JSON string](evidence/PT-04-06-nested-path.png)

### Capture 7 : Path traversal exposes Linux account records from /etc/passwd

The service still declared `image/jpeg`. Starting at line 6, the response body contains text records with seven colon-separated fields. The account names, user and group IDs, home directories and login shells match the layout of the Linux account file `/etc/passwd`.

**The response confirms that account metadata reached the client.** The `x` in the password field is a placeholder. The excerpt shows no plaintext passwords.

![System account records and the image/jpeg header in the same response](evidence/PT-04-07-response.png)

### Comparison of the five HTTP responses

| Capture | Case | HTTP | Declared media type | Bytes | Response body |
| --- | --- | --- | --- | ---: | --- |
| [3](evidence/PT-04-03-product-image.png) | Product image | 200 | `image/jpeg` | 184,879 | Binary data with Exif |
| [4](evidence/PT-04-04-absolute-path.png) | Absolute path | 400 | `application/json` | 14 | `"No such file"` |
| [5](evidence/PT-04-05-relative-path.png) | Relative path | 400 | `application/json` | 14 | `"No such file"` |
| [6](evidence/PT-04-06-nested-path.png) | Nested sequences | 400 | `application/json` | 14 | `"No such file"` |
| [7](evidence/PT-04-07-response.png) | Disclosure | 200 | `image/jpeg` | 2,316 | Linux account records |

Byte counts come from `Content-Length`. The Burp Suite excerpts show only the response panes. The case labels come from the original captures. The public excerpts exclude cookies, the lab hostname and individual lab user records.

## Root cause and impact

The lab concerns redundant URL decoding. A service can validate one path and later open a different resource if further processing changes the path. **The file actually opened must remain within the approved image store.** Capture 7 demonstrates a violation of that boundary. Identifying which components decoded the input and in what order would require source code or server traces.

The exposed data reveals account names, numeric identifiers and login environments. The evidence establishes a read disclosure. File modification, command execution and account compromise remain unproven.

## Remediation and acceptance criteria

| Control | Acceptance criterion |
| --- | --- |
| Map image IDs to approved files in a server-managed catalog. | Valid IDs return the intended image. Unknown or unauthorized IDs return no file data. |
| Define a consistent decoding policy across the proxy and application in line with [RFC 3986, section 2.4](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.4). | Processing after authorization cannot change the approved resource. |
| Enforce containment after resolving paths and symbolic links. Restrict the service’s read privileges. | The service denies out-of-scope resources before reading and logs the decision and request ID. |
| Validate image data before sending it and review caches. | Only valid image data is served or cached. Incorrect cached entries are removed. |

## SOC analysis

### Detecting unusual traffic

Establish a baseline for each service and file delivery route. Track distinct resource counts, input validation failure rates and response size distributions by resource type. Separate cached responses from origin traffic when evaluating file reads.

- **Possible probing** includes a burst of invalid values from one source or account. Check deployment activity, crawlers and authorized jobs before escalating.
- **High-priority signals** include an out-of-scope resource, a mismatch between the authorized and opened objects, or content inconsistent with the expected resource type. Direct evidence can justify investigation of a single event.
- **Useful telemetry** includes request ID, service, resource ID, authorization decision, read result, response source and transfer state. Keep cookies, full response bodies and sensitive records out of routine logs.

### Investigating access outcomes

Correlate the same request across WAF, proxy, application and file access logs. Use a shared trace ID or a mapping when the components assign different IDs. Assess the server-side read and the outbound transfer separately.

| Evidence for the same request | Assessment |
| --- | --- |
| The WAF issued a terminating block without forwarding the request, or the application denied access before reading. No cached content was served. | **Blocked** at the identified layer. |
| The application recorded a failed file open and sent only an error message. | **Read failed**. Document the cause from application logs. |
| The server read an out-of-scope resource, but the outgoing content is unknown. | **Read confirmed, disclosure unverified**. Check the response source and transfer state. |
| Client evidence or delivery records tie the out-of-scope content to bytes actually sent, including cache hits. | **Disclosure confirmed**. Determine how much was sent, to whom, when and which resources were affected. |
| Only HTTP status, media type or size is available. | **Inconclusive**. Obtain additional evidence. |

An interrupted connection may still have transferred part of the content. Check actual bytes sent and the content source. For confirmed disclosure, preserve evidence under the applicable retention policy, scope related requests and coordinate access restrictions and cache cleanup with the application team.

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
        access_decision read_result approved_object opened_object
        response_source body_bytes_sent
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
