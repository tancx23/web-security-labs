# XSS-02 · DOM XSS in `innerHTML` sink using source `location.search`

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## 1. Lab overview

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

| Component | Details |
| --- | --- |
| Feature | Search term in the results heading |
| Request | `GET /` with the `search` parameter |
| Source | `window.location.search` |
| Function | `doSearchQuery(query)` |
| Sink | The `innerHTML` property of `span#searchMessage` |

## 2. Finding

The search feature is vulnerable to **DOM XSS**. Figure 1 shows the browser creating an HTML element from the search term. Figure 2 confirms that JavaScript from the input ran in the lab page.

## 3. Technical analysis and evidence

### 3.1. Confirming HTML injection

For the first search, we entered `<h1>travel</h1>` in the **Search** field. The page returned zero results. The search field preserved the full string, while the results heading displayed `travel` in large type on a separate line.

In Firefox **Inspector**, we saw an `h1` element containing `travel` inside `span#searchMessage`.

The highlighted script uses `URLSearchParams` to read `search` from `window.location.search`. The function `doSearchQuery()` assigns the value to the search message’s `innerHTML` property.

The browser created an `h1` element from the search term, confirming **HTML injection**. At this point, we had no evidence that JavaScript from the input had run.

![Figure 1 · Search box, results heading and live DOM](evidence/XSS-02-01-search-heading.webp)

*Figure 1. The search box preserves the tag characters while the results area renders a new heading.*

### 3.2. Confirming DOM XSS

In the second capture, Inspector shows an `img` element with an event handler inside the same `span#searchMessage`. A browser dialog identifies the lab domain and displays `1`, matching the value in the function call visible in the DOM.

The matching dialog and DOM element show that JavaScript from the search term ran in the lab page, confirming **DOM XSS**. The screenshot does not include the Network panel, so it cannot establish the image request’s HTTP status or the original response body.

![Figure 2 · Image element in the results heading and browser dialog](evidence/XSS-02-02-browser-dialog.webp)

*Figure 2. The selected node on the right and the dialog on the left document the same page view.*

## 4. Root cause

The page needs to display a search term as plain text. Assigning a string to `innerHTML` instructs the browser to parse it as HTML and create child elements. In this case, URL data determined the structure of the results heading.

In [XSS-01](../01-dom-xss-in-document-write-sink-using-source-location-search/README.md), the defect affected the tracking image. For XSS-02, the fix belongs in the function that renders the search term.

## 5. Impact

JavaScript running in the page context could change visible content or read information available to scripts on that page. The evidence confirms execution in the lab browser. It does not demonstrate storage in a blog post, impact on another user or disclosure of data.

## 6. Remediation and acceptance criteria

Use `textContent` in `doSearchQuery()` to display the search term. Update only `span#searchMessage` to preserve the result count and surrounding quotation marks.

```javascript
function doSearchQuery(query) {
  const message = document.getElementById("searchMessage");
  if (message) message.textContent = query ?? "";
}
```

| Input | Expected result |
| --- | --- |
| `travel` | The term appears inline with the result count. |
| `<h1>travel</h1>` | Both tags appear as literal text. The search message has no child elements. |
| `Hà Nội & "Huế" + 50%` | The function preserves all characters in the decoded term. |
| Empty string or `null` | Calling the function clears any previous term and preserves the surrounding heading. |

## SOC analysis

[Splunk SPL](spl/search-review.spl) · [Microsoft Sentinel KQL](kql/search-review.kql)

Both sample queries review the last 24 hours. They extract the raw `search` value, URL-decode it once and group requests by site, source IP and signal.

| Signal | Interpretation |
| --- | --- |
| `markup_only` | The term resembles HTML. Legitimate searches for programming examples can match. Figure 1 illustrates the browser evidence needed to establish how the page rendered the term. |
| `markup_with_handler` | The term also resembles an event handler attribute. Prioritize review of the timestamp, WAF action and browser evidence such as Figure 2. |

**Log requirements.** SPL expects `index=web` with a raw query string in `url`, `uri` or `request_uri`. KQL expects a full URL in `CommonSecurityLog.RequestURL`. Adjust normalization if the log source already decodes URLs. Neither query has been run in a live SIEM.

**Evidence limits.** HTTP 200 and WAF Allow cannot establish JavaScript execution. With web logs alone, report a suspicious request and identify the missing browser evidence.

## References

[MDN · innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [OWASP · DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
