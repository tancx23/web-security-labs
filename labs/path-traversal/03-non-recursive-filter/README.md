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

### Capture 1 · Image for the Hologram Stand In product

The `img` element above the product name references `12.jpg` through the `/image` service. The element below the name uses `rating1.png` for the product rating. This distinction identifies `12.jpg` as the product image for the comparison.

![The product image appears above the product name and the rating image below it](evidence/PT-03-01-product-html.png)

### Capture 2 · Resource structure in DevTools

The **Sources** panel lists several product images under the same `/image` URL path, each with a different `filename` value. The entry for `12.jpg` matches the HTML. This view shows how the browser addresses resources. It does not establish their physical location on the server.

![DevTools lists 12.jpg alongside other product images](evidence/PT-03-02-browser-resources.png)

### Capture 3 · Normal product image response

The service returned `200 OK`, `Content-Type: image/jpeg` and `Content-Length: 236166`. The binary data and `Exif` marker on line 6 are consistent with the declared JPEG format.

![Burp Suite showing the normal response for 12.jpg](evidence/PT-03-03-product-image.png)

### Capture 4 · Absolute path

The application returned `400 Bad Request` with the 14-byte JSON string `"No such file"`. This response contains no file data and does not reveal how the server processed the path.

![HTTP 400 and No such file for the absolute path](evidence/PT-03-04-absolute-path.png)

### Capture 5 · Relative path

The response again contained `400 Bad Request` and `"No such file"`. The lab description states that the application filters filenames before use, which could explain this outcome. Identical error messages do not establish that both requests failed for the same reason.

![HTTP 400 and No such file for the relative path](evidence/PT-03-05-relative-path.png)

### Capture 6 · Relative path with nested traversal sequences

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

HTTP status and media type alone make captures 3 and 6 look identical. The difference in size helps prioritize review, but valid images can also be small. **A response length of 2,316 bytes alone is an unreliable alert condition.**

Correlating access logs and application events by `request_id` can help determine the scope of disclosure. The following triage decisions are proposals. No server logs were available to validate them in this lab.

| Correlated evidence | Triage decision |
| --- | --- |
| HTTP 400 with a generic error | Check the application reason before concluding that access was blocked. |
| HTTP 200 with a resource in the image catalog | Verify the image ID and delivery outcome to confirm normal activity. |
| The service read an out-of-scope file and delivered its contents | Escalate for disclosure review. Determine the time window, affected resources and number of responses. |

Application logs should record the resource category, authorization decision, file read outcome and bytes sent. Exclude session cookies and file contents from monitoring logs.

[Back to Path Traversal](../README.md) · [Executive summary](README.en.md)
