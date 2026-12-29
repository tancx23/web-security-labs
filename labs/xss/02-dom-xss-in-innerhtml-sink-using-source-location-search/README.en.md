# XSS-02 · DOM XSS in the search results heading

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## Finding

The blog treated the search term as HTML. One capture shows the word `travel` rendered as a new heading. A second capture pairs a new element in that same region with a JavaScript dialog.

## Impact

The browser executed JavaScript in the lab page. This could affect page content or data available to page scripts. The evidence does not establish persistence or data loss.

## Priorities

1. Use `textContent` to render the search term.
2. Verify that the term stays readable and creates no child elements.
3. Review suspicious search requests alongside browser evidence before classifying execution as confirmed.

[View both captures](README.md#3-technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
