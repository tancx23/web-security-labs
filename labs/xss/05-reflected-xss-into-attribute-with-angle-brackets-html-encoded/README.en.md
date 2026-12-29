# XSS-05 · Reflected XSS in the blog search field

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## Finding

The blog displayed a search term in two places. In the search field, Firefox interpreted part of the term as an event handler. The browser ran JavaScript when the pointer entered the field.

## Impact

A script running in the page could change what readers see or read information available to the page. The lab confirms execution after interaction. The captures show no evidence of data theft.

## Priorities

1. Apply HTML attribute encoding to the search field and HTML text encoding to the heading.
2. Verify that search terms containing quotes, ampersands and angle brackets display intact without introducing extra attributes.
3. Review unexpected field attributes alongside browser evidence and the deployed application version.

[View both captures](README.md#3-technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
