# XSS-04 · DOM XSS in jQuery selector sink using a hashchange event

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## 1. Lab overview

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

| Component | Details |
| --- | --- |
| Feature | Automatic scrolling to a blog post on the home page |
| Source | `window.location.hash` |
| Event | `hashchange` |
| Sink | jQuery `$()` receives a selector built from URL data |
| Outcome | Firefox opened print preview. PortSwigger marked the lab **Solved**. |

## 2. Finding

The home page uses the URL fragment after `#` to locate a post. The application incorporates the title into a jQuery selector, allowing the input to influence how jQuery interprets the expression. During the lab, the browser called `print()` and opened print preview.

## 3. Technical analysis and evidence

### 3.1. Automatic scrolling to a post

With `#The Art Of Communication` in the URL, the page scrolled to **The Art Of Communication**. In Firefox **Inspector**, we identified the page’s `hashchange` handler. It searches the list of post headings and calls `scrollIntoView()` on the first match.

![Figure 1 · Post heading and event handler](evidence/XSS-04-01-post-navigation.webp)

*Figure 1. The home page displays The Art Of Communication.*

### 3.2. Comparing the fragment with the title

In the Firefox **Console**, `window.location.hash` initially returned an empty string. After navigating to the post, we compared three representations of its title.

| Stage | Observed value |
| --- | --- |
| Fragment in `location.hash` | `#The%20Art%20Of%20Communication` |
| Without the leading `#` | `The%20Art%20Of%20Communication` |
| After URL decoding | `The Art Of Communication` |

The decoded text matches the heading on the page. The application uses that text in a `:contains()` expression to find the post.

![Figure 2 · Fragment values in the Firefox Console](evidence/XSS-04-02-fragment-text.webp)

*Figure 2. The fragment represents spaces in the heading as `%20`.*

### 3.3. Confirming DOM XSS

During the next observation, Firefox opened the **Print** dialog with a preview of the blog. This was the visible result of the lab’s `print()` call. The behavior demonstrated JavaScript execution in a feature intended only to scroll the page.

![Figure 3 · Firefox print preview](evidence/XSS-04-03-print-preview.webp)

*Figure 3. Firefox displays the first page of a five-page preview.*

### 3.4. Web Security Academy result

Figure 4 documents the response body on the server provided by PortSwigger. Figure 5 records the completion banner and **Solved** status.

![Figure 4 · Test response in the lab environment](evidence/XSS-04-04-lab-response.webp)

*Figure 4. The test code has been redacted for publication.*

![Figure 5 · Lab completion status](evidence/XSS-04-05-solved.webp)

*Figure 5. PortSwigger confirms completion of XSS-04.*

## 4. Root cause

The handler allowed fragment data to become part of the syntax interpreted by jQuery. The jQuery configuration in this lab could interpret input as HTML. URL decoding restores the original characters. The fix belongs in the heading lookup that precedes scrolling.

## 5. Impact

The lab used the print dialog to demonstrate JavaScript execution. In a deployed application, code running in the page context could change displayed content or read data available to page scripts.

## 6. Remediation and acceptance criteria

Replace the existing handler with the implementation below. A constant selector retrieves existing headings. The `includes()` comparison preserves case-sensitive substring matching while treating the title as text.

```javascript
function scrollToPost() {
  const raw = window.location.hash.slice(1);
  if (!raw) return;

  let title;
  try {
    title = decodeURIComponent(raw);
  } catch {
    return;
  }

  const headings = document.querySelectorAll("section.blog-list h2");
  for (const heading of headings) {
    if (heading.textContent.includes(title)) {
      heading.scrollIntoView();
      return;
    }
  }
}

window.addEventListener("hashchange", scrollToPost);
```

| Case | Expected result |
| --- | --- |
| Title with encoded spaces | The matching post scrolls into view. |
| Several titles contain the same phrase | Only the first match in DOM order scrolls into view. |
| Title contains parentheses or special characters | The comparison treats them literally and leaves the selector unchanged. |
| Empty, malformed or unmatched fragment | The scroll position stays unchanged and no JavaScript error occurs. |

## SOC analysis

[Splunk SPL](spl/fragment-print-review.spl) · [Microsoft Sentinel KQL](kql/fragment-print-review.kql)

**Data source.** The browser processes the URL fragment locally and omits it from the HTTP request. Access logs and WAF records may show the home page load while omitting the fragment that influenced the browser.

**Sample queries.** For applications that collect browser events, the queries look for `beforeprint` within five seconds after `hashchange` on the same site and page view. Five seconds is an initial tuning choice. Use event timestamps with millisecond precision.

| Sample field | Meaning |
| --- | --- |
| `site` | Website where the event occurred |
| `view_id` | Random ID unique to a page view, separate from session cookies |
| `event_name` | `hashchange` or `beforeprint` |
| `_time` / `TimeGenerated` | Event time in Splunk / Sentinel |

The SPL example uses the `browser_events` index. The KQL example uses a custom `BrowserEvents_CL` table. Both work without storing raw fragments.

**Triage.** A reader who manually opens print preview after navigating to a post can generate the same sequence. Correlate the events with user activity and the deployed application version. This query is a review aid specific to the behavior observed in this lab.

## References

[MDN · URI fragment](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment) · [MDN · hashchange](https://developer.mozilla.org/en-US/docs/Web/API/Window/hashchange_event) · [jQuery · :contains()](https://api.jquery.com/contains-selector/) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [MDN · beforeprint](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeprint_event)
