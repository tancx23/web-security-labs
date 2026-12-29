# Cross-site scripting (XSS)

**English** | [Tiếng Việt](README.vi.md) · [Home](../../README.md) · [All reports](../../README.en.md)

## XSS-01 · DOM XSS in `document.write` sink using source `location.search`

The search tracker passed a term from `location.search` to `document.write()` as part of an HTML string. Two Chrome DevTools captures show how the DOM changed and confirm JavaScript execution. The report explains why HTTP status alone cannot establish what ran in the browser.

[Technical report](01-dom-xss-in-document-write-sink-using-source-location-search/README.md) · [Executive summary](01-dom-xss-in-document-write-sink-using-source-location-search/README.en.md) · [Evidence](01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

[Review the Chrome DevTools captures](01-dom-xss-in-document-write-sink-using-source-location-search/README.md#3-technical-analysis-and-evidence)
