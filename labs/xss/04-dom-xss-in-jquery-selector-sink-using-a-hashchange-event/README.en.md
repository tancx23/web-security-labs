# XSS-04 · DOM XSS in automatic post navigation

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## Finding

The home page incorporated a post title from the URL into a jQuery selector. In the lab, automatic scrolling led to JavaScript execution and opened Firefox print preview.

## Impact

Code running in the page could read or change the content a user sees. The browser handles the fragment locally, so analysts need browser events to investigate this behavior.

## Priorities

1. Keep the selector constant and compare post titles as plain text.
2. Test titles with special characters, empty fragments and unmatched posts.
3. Review navigation and print events within the same page view when investigating an alert.

[View all five captures](README.md#3-technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
