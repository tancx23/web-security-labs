# PT-05 · File path traversal, validation of start of path

**English** | [Tiếng Việt](README.vi.md)

[Portfolio](../../../README.md) · [Path Traversal](../README.md) · [Executive summary](README.en.md) · [Evidence](#evidence) · [SOC analysis](#soc-analysis)

**The product image service returned the contents of the Linux account file `/etc/passwd`.** Both responses carried `200 OK` and declared `image/jpeg`. The first line of each response body tells a different story. Capture 1 contains binary image data. Capture 2 shows system account records.

| Scope | Details |
| --- | --- |
| Lab | File path traversal, validation of start of path |
| Platform | PortSwigger Web Security Academy · Practitioner |
| Lab classification | Path Traversal · Path prefix validation |
| Affected function | Product image delivery via `GET /image` |
| MITRE mapping | [CWE-22 · Improper restriction of a pathname to a restricted directory](https://cwe.mitre.org/data/definitions/22.html) |

## Evidence

### Capture 1 : Normal response for product image 18.jpg

The original request supplied a full path to `18.jpg`. The response declared a `Content-Length` of 133,418 bytes. On line 6, Burp Suite displays binary data with an `Exif` marker, consistent with the declared JPEG media type.

![Product image response with binary data and an Exif marker on line 6](evidence/PT-05-01-product-image.png)

### Capture 2 : Path traversal exposes Linux account records from /etc/passwd

Line 6 begins with a system account record. The following lines share the same seven colon-separated fields. Account names, user and group IDs, home directories and login shells are visible. This structure matches the [Linux passwd file format](https://man7.org/linux/man-pages/man5/passwd.5.html).

The `x` in the password field is a placeholder. The capture confirms **disclosure of local account metadata**. The visible records contain no plaintext passwords or password hashes.

![Four Linux account records under an image/jpeg header in the same response](evidence/PT-05-02-response.png)

### Response comparison

| Capture | HTTP | Content-Type | Content-Length (bytes) | Response body |
| --- | --- | --- | ---: | --- |
| [1](evidence/PT-05-01-product-image.png) | 200 OK | `image/jpeg` | 133,418 | Binary image data with Exif |
| [2](evidence/PT-05-02-response.png) | 200 OK | `image/jpeg` | 2,316 | Linux account records |

Byte counts come from the `Content-Length` header. The body establishes what the service disclosed. These public excerpts show the beginning of each response and exclude the request panes, session cookies, lab hostname and individual lab user records.

## Root cause and impact

According to the lab description, the application checks whether the supplied path begins with the expected image directory. This check compares a string prefix. The operating system resolves the full path to determine which file to open. A matching prefix alone cannot establish that the final file resides inside the image directory.

**The security decision must apply to the file the service actually opens.** Capture 2 confirms that the client received data outside the intended image collection. Account names and login environments can reveal how the host organizes service accounts. The evidence does not establish file modification, command execution or account compromise.

The supplied lab description shows `Not solved`. The two Burp Suite captures establish the disclosure. The platform’s completion status remains unverified.

## Remediation and acceptance criteria

| Control | Acceptance criterion |
| --- | --- |
| Map image IDs to a server-managed catalog. | Each valid ID serves the intended image. Unknown IDs return no file data. |
| If paths are necessary, confine file opens to the image directory and enforce containment after resolving the target, including symbolic links. | The service denies out-of-scope targets before reading. The opened file is the authorized object. |
| Limit service read privileges and isolate image storage from system data. | The service account can access only resources required for image delivery. |
| Log access decisions and transfer results under a common request ID. | Analysts can trace each event without storing cookies or file contents in routine logs. |

## SOC analysis

### Detecting unusual traffic

For file delivery services, distinguish **unusual input**, **out-of-scope access** and **data sent to a client**. Each calls for different evidence.

- **WAF and proxy logs** can reveal bursts of validation failures, unusual counts of distinct resources and changes in error rates by source, identity and route. Compare with the service baseline, deployment activity and scheduled bulk downloads.
- **Application logs** should identify targets outside the approved scope and discrepancies between authorized and opened objects. A single unexpected read warrants investigation.
- **Delivery logs** can capture the observed content class, volume relative to comparable resources, response source and connection state. An unusual size helps prioritize review.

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
