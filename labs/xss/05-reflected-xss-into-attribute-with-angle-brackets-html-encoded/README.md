# XSS-05 · Reflected XSS into attribute with angle brackets HTML-encoded

**English** | [Tiếng Việt](README.vi.md) · [Executive summary](README.en.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## 1. Lab overview

**PortSwigger Web Security Academy** · Apprentice · Cross-site scripting · Firefox DevTools

| Component | Details |
| --- | --- |
| Feature | Blog search |
| Request | Form configured for `GET` on `/` with the `search` parameter |
| Display locations | Text in the `h1` heading and the search field’s `value` attribute |
| Affected context | HTML attribute on the `input` element |
| Result | Firefox displayed a dialog containing `1`. PortSwigger marked the lab **Solved**. |

## 2. Finding

The blog puts the search term back in the field so readers can refine their search. In the second capture, Firefox interpreted part of the search data as an event handler on that field. When the pointer entered the field, Firefox ran JavaScript and displayed a dialog.

## 3. Technical analysis and evidence

### 3.1. Comparing the two display locations

The search for `a` returned five results. In Firefox **Inspector**, the `h1` heading reads `5 search results for 'a'`. The form below it contains an `input` with `name="search"` and `value="a"`.

The same character appears as text in the heading and as an attribute value in the search field. This first capture establishes where the page displays the term.

![Figure 1 · Firefox showing five results and the value of the search field](evidence/XSS-05-01-search-field.webp)

*Figure 1. The visible search term matches the attribute value selected in Inspector.*

### 3.2. Confirming JavaScript execution

In the second capture, the field displays its **Search the blog...** placeholder again. Inspector shows an empty `value` and a separate `onmouseover` attribute on the same element. The lab description identifies the pointer entering the field as the trigger. The dialog containing `1` and the **Solved** status confirm the outcome.

![Figure 2 · JavaScript dialog and the input element in Firefox](evidence/XSS-05-02-browser-dialog.webp)

*Figure 2. Firefox displays the dialog and marks the event on the search field.*

| Observation | Figure 1 | Figure 2 |
| --- | --- | --- |
| Field value | `a` | Empty |
| `onmouseover` attribute on the field | Absent | Present |
| JavaScript dialog | None visible | Displays `1` |

Both captures show the DOM after Firefox parsed the HTML. The **reflected XSS** classification follows the lab description and the browser evidence. The raw HTTP response was unavailable for a character-by-character comparison with the DOM.

## 4. Root cause

The application encoded `<` and `>`, but double quotes also delimit the field’s `value` attribute. Incomplete handling of quotes during rendering can cause the browser to interpret part of the term as HTML syntax. This explains why the existing input element acquired an extra attribute.

## 5. Impact

The lab demonstrates JavaScript execution in the page following user interaction. In a production application, code running in that context could alter the page or read information available to its scripts. The captures provide no evidence of data leaving the browser.

## 6. Remediation and acceptance criteria

When rendering the initial HTML on the server, use context-aware template escaping. Quote the attribute value and apply HTML attribute encoding. Apply HTML text encoding to the heading. Check the initial HTML before client-side updates run.

For subsequent updates to existing DOM elements, assign the original term to the field’s `value` property and set the heading’s `textContent`. The following example accepts the existing elements and the unencoded term.

```javascript
function showSearchResults(field, heading, term, count) {
  field.value = term;
  heading.textContent = `${count} search results for '${term}'`;
}
```

| Case | Expected result |
| --- | --- |
| Search for `a` against the data in Figure 1 | Five results, with the original term in the field. |
| Search for `Áo "xanh" & trắng` | Both locations preserve the quotes and ampersand. |
| Search for `2 < 3 > 1` | Both locations show the complete text. The field’s attribute list stays unchanged. |
| Pointer enters the field after page load | No unexpected dialog or event handler. |

## SOC analysis

[Splunk SPL](spl/search-attribute-review.spl) · [Microsoft Sentinel KQL](kql/search-attribute-review.kql)

**Data sources** — If access logs or the WAF record query strings, correlate search requests by time, site and request ID. An HTTP 200 response alone cannot establish JavaScript execution. Figure 2 provides browser evidence in this case.

**Sample queries** — The queries review the last 24 hours in the Splunk index `browser_events` or the custom Sentinel table `BrowserEvents_CL`. They require the application to compare the field’s attribute names against an approved list on initial render and after updates. Emit one event for each unexpected event-handler attribute using the fields below. The attribute name is sufficient. Omit the search term, handler body and cookies.

| Example field | Value or meaning |
| --- | --- |
| `site`, `view_id` | Site and a random identifier for each page view |
| `event_name` | `unexpected_attribute` |
| `element_name` | `search`, from the field’s `name` attribute |
| `attribute_name` | Name of the attribute outside the approved list |
| `_time` / `TimeGenerated` | Time the browser observed the event |

**Triage** — Each row groups observations by site, page view and attribute name. Review the deployed version and legitimate UI changes. The count measures observations of an attribute. Confirm execution separately using browser evidence. Both queries use an illustrative schema and have not been run against production logs.

## References

[OWASP · HTML attribute encoding](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#output-encoding-for-html-attribute-contexts) · [MDN · HTMLInputElement.value](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/value) · [MDN · textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent) · [MDN · getAttributeNames()](https://developer.mozilla.org/en-US/docs/Web/API/Element/getAttributeNames)
