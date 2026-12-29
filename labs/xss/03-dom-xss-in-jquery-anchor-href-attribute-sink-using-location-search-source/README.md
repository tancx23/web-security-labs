# XSS-03 · DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## 1. Lab overview

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Chrome DevTools

| Component | Details |
| --- | --- |
| Feature | **Back** link on the **Submit feedback** page |
| Page | `/feedback` |
| Source | The `returnPath` parameter in `window.location.search` |
| Element | `a#backLink` |
| Sink | The `href` attribute set through jQuery `.attr()` |

## 2. Finding

The feedback page takes the destination of its **Back** link directly from the `returnPath` query parameter. The label stays the same while the URL determines what happens when a user clicks the link. The application accepted both an external address and a URL capable of executing JavaScript.

## 3. Technical analysis and evidence

### 3.1. Comparing the Back link destination

In the first capture, `returnPath` contains `https://google.com`. When we hovered over **Back**, Chrome displayed that same destination in the lower-left corner.

In the **Elements** panel, the `href` attribute of `a#backLink` also contained `https://google.com`. The script below the link shows that `URLSearchParams` reads `returnPath` from `window.location.search` and jQuery assigns the result to `href`. The matching values establish that the query parameter controls the destination.

![Figure 1 · Destination of the Back link](evidence/XSS-03-01-back-link.webp)

*Figure 1. The query parameter, the live `href` attribute and the browser’s link preview show the same address.*

### 3.2. Confirming DOM XSS

In the second capture, the same link contains a URL capable of executing JavaScript. The expression visible in the DOM refers to `document.origin`. The feedback form remains visible, and PortSwigger marks the lab **Solved**.

Together, the captures show that URL data determines both the destination and how the browser handles the **Back** link. The DOM XSS affects this link independently of form submission.

![Figure 2 · Link attribute and lab result](evidence/XSS-03-02-lab-result.webp)

*Figure 2. Chrome DevTools shows the updated `href` and PortSwigger confirms lab completion.*

## 4. Root cause

The application expects an internal return path but accepts the entire input as a URL. The jQuery `.attr()` method sets the attribute it receives. The application omits validation of the scheme and destination before updating the link.

## 5. Impact

Clicking **Back** could take a user off-site or run JavaScript in the page context. Such code could alter the feedback form or read information a user has entered into its fields.

## 6. Remediation and acceptance criteria

If **Back** always leads home, define the destination in HTML and remove the script that overwrites `href` from `returnPath`.

```html
<a id="backLink" href="/">Back</a>
```

For multiple destinations, map short identifiers to approved internal paths. Default to the home page when the identifier is missing or unknown.

| Case | Expected result |
| --- | --- |
| Missing or empty parameter | **Back** leads home. |
| External address or unapproved scheme | The link retains the default internal destination. |
| Page load and jQuery initialization complete | The resolved destination remains approved. |
| User clicks **Back** | The browser navigates to the intended internal page without submitting the form. |

## SOC analysis

[Splunk SPL](spl/return-path-review.spl) · [Microsoft Sentinel KQL](kql/return-path-review.kql)

Both queries review requests to `/feedback` over 24 hours. They extract `returnPath` before URL-decoding it once, then group by site, source IP and destination type without displaying the full query string.

| Signal | Review |
| --- | --- |
| `web_url` | Compare the destination host with the allowlist. An absolute URL can still point to the same site. |
| `other_scheme` | Prioritize review of the scheme, timestamp, WAF action and browser activity. |
| `network_path` | Check the destination host of a `//host` reference because it can point to another site. |

A request for `/feedback` records a page load. To confirm a click on **Back**, correlate it with browser navigation or link-click events. The HTTP status of the feedback page cannot establish which link the user selected.

SPL expects `index=web` and a URL in `url`, `uri` or `request_uri`. KQL expects a full URL in `CommonSecurityLog.RequestURL`. Both queries assume raw query strings.

## References

[jQuery · .attr()](https://api.jquery.com/attr/) · [MDN · URLSearchParams.get()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/get) · [OWASP · XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
