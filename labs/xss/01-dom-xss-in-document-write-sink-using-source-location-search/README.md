# XSS-01 · DOM XSS in `document.write` sink using source `location.search`

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## 1. Lab overview

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Chrome DevTools

| Component | Details |
| --- | --- |
| Feature | Blog search and search-term tracking |
| Request | `GET /` with the `search` parameter |
| Source | `window.location.search` |
| Function | `trackSearch(query)` |
| Sink | `document.write()` |

## 2. Finding

The search tracker builds an HTML string containing the search term to create a tracking image. In the first capture, the term `travel` appears in the image URL. In the second, the browser creates an additional DOM element and displays a dialog containing `1`. The captures document JavaScript execution in the context of the lab page.

## 3. Technical analysis and evidence

### 3.1. One search term appears in two places

At `/?search=travel`, the heading reads `0 search results for 'travel'`. Even with no matching posts, the tracker creates an image. The **Elements** panel shows its `src` value as `/resources/images/tracker.gif?searchTerms=travel`.

The script in Figure 1 uses `URLSearchParams` to read the `search` parameter from `window.location.search`. The `trackSearch()` function uses the same value in the image URL under a different parameter name, `searchTerms`. This accounts for the term appearing in both the results heading and the tracking image.

![Figure 1 · The term travel in the results heading and tracking URL](evidence/XSS-01-01-search-tracking.webp)

*Figure 1. The highlighted area in Elements shows the tracking function and the image it creates.*

### 3.2. Browser execution

In the second capture, the results heading still displays the search string as text. In the DOM, the tracking image has an empty `searchTerms` value and a separate `svg` element immediately follows the `img` element. The browser displays a dialog containing `1`.

The change in DOM structure and the dialog together establish execution. The results heading alone would only show that the page displayed the input. Both captures show the live DOM after browser processing. Neither shows the original HTTP response body.

![Figure 2 · Live DOM and browser dialog](evidence/XSS-01-02-browser-result.webp)

*Figure 2. Elements shows two distinct nodes. The dialog at the top records the execution result.*

## 4. Root cause

`trackSearch()` concatenates URL data into an HTML string and passes it to `document.write()`. The browser parses the string as HTML, allowing the search term to change the page structure. The defect is in the client-side code that creates the tracking image. A change limited to the results heading would leave this code unchanged.

## 5. Impact

JavaScript running in the page context could alter displayed content or read data available to scripts on that page. The lab demonstrates execution through a dialog. The captures provide no evidence of sensitive data access, account compromise or effects on other users.

## 6. Remediation and acceptance criteria

Replace `document.write()` with a DOM creation API. Fix the image origin and path, then set the query value with `URLSearchParams.set()`. The example assumes that `document.body` is available.

```javascript
function trackSearch(query) {
  if (!query) return;

  const url = new URL("/resources/images/tracker.gif", window.location.origin);
  url.searchParams.set("searchTerms", query);

  const tracker = document.createElement("img");
  tracker.alt = "";
  tracker.src = url.href;
  document.body.appendChild(tracker);
}
```

| Case | Expected result |
| --- | --- |
| Search for `travel` | Exactly one tracking image has `searchTerms` equal to `travel`. |
| Search for `Hà Nội & "Huế" + 50%` | Reading back `searchTerms` returns the original text. The origin and path stay fixed. |
| Empty search term | The function adds no tracking image. |
| Regression check against the recorded case | The function creates only the intended image. No unexpected element or dialog appears. |

## SOC analysis

[Splunk SPL](spl/search-review.spl) · [Microsoft Sentinel KQL](kql/search-review.kql)

The sample queries review the previous 24 hours. They extract `search` before decoding the value once, then look for both HTML tag syntax and an event handler attribute. Results are grouped by source IP and destination site. Searches for programming examples can also match.

- **Log requirements.** SPL assumes `index=web` and a raw query string in `url`, `uri` or `request_uri`. KQL uses `CommonSecurityLog` with a full URL in `RequestURL`. Check field mappings and URL normalization before use.
- **Review.** Correlate time, source IP, destination site, WAF action and HTTP status. Logs that omit the query string cannot support this review.
- **Conclusion.** HTTP 200 and WAF Allow describe request handling. Confirming execution requires browser evidence such as Figure 2. The sample queries have not been run in a live SIEM.

## References

[OWASP · DOM based XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html) · [MDN · document.write()](https://developer.mozilla.org/en-US/docs/Web/API/Document/write) · [MDN · URLSearchParams.set()](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams/set)
