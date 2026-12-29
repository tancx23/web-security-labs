# XSS-03 · DOM XSS in the feedback page’s Back link

**English** | [Tiếng Việt](summary.vi.md) · [Technical report](README.md) · [XSS reports](../README.md) · [Home](../../../README.md)

## Finding

The **Submit feedback** page takes its **Back** link destination from the `returnPath` parameter. The same link accepted an external address and a URL capable of running JavaScript.

## Impact

Clicking **Back** could lead users off-site or activate code that can read or change the contents of the feedback form.

## Priorities

1. Fix the destination or restrict it to approved internal paths.
2. Verify the resolved destination after the page scripts finish running.
3. Correlate page requests with browser navigation events to verify user activity.

[View evidence](README.md#3-technical-analysis-and-evidence) · [SOC analysis](README.md#soc-analysis)
