# XSS-01 · DOM XSS in search tracking

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## Finding

The blog search tracker treats the search term as part of the page markup. The two browser captures show the difference between an ordinary tracking image and a changed DOM accompanied by a JavaScript dialog.

## Impact

The browser executed JavaScript in the lab page. In a deployed application, this could affect page content or data available to scripts. The evidence establishes no data loss or account compromise.

## Priorities

1. Create the tracking image with DOM APIs and store the term as a URL parameter.
2. Verify that special characters survive unchanged and the tracker creates only the expected image.
3. Use web logs to flag requests for review and browser evidence to confirm execution.

[Review the screenshots](README.md#3-technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
