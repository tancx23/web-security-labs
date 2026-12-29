# Cross-site scripting (XSS)

**English** | [Tiếng Việt](README.vi.md) · [Home](../../README.md) · [All reports](../../README.en.md)

## XSS-05 · Reflected XSS into attribute with angle brackets HTML-encoded

The blog displays the search term in both the results heading and the search field. Two Firefox captures show how the field’s attributes changed and confirm JavaScript execution when the pointer entered the field.

[Technical report](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.md) · [Executive summary](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.en.md) · [Evidence](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/evidence/) · [SPL](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/spl/search-attribute-review.spl) · [KQL](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/kql/search-attribute-review.kql)

[Review the Firefox DevTools captures](05-reflected-xss-into-attribute-with-angle-brackets-html-encoded/README.md#3-technical-analysis-and-evidence)

## XSS-04 · DOM XSS in jQuery selector sink using a hashchange event

The home page uses the URL fragment to scroll to a post. The report examines how jQuery handles the title, what Firefox displayed and why analysts need browser events to verify the behavior.

[Technical report](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.md) · [Executive summary](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.en.md) · [Evidence](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/evidence/) · [SPL](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/spl/fragment-print-review.spl) · [KQL](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/kql/fragment-print-review.kql)

[Review the Firefox DevTools captures](04-dom-xss-in-jquery-selector-sink-using-a-hashchange-event/README.md#3-technical-analysis-and-evidence)

## XSS-03 · DOM XSS in jQuery anchor `href` attribute sink using `location.search` source

The feedback page takes its **Back** link destination from `returnPath`. The report compares the browser’s link preview with the live `href` attribute and explains the risk of accepting an unchecked URL scheme.

[Technical report](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.md) · [Executive summary](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.en.md) · [Evidence](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/evidence/) · [SPL](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/spl/return-path-review.spl) · [KQL](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/kql/return-path-review.kql)

[Review the Chrome DevTools captures](03-dom-xss-in-jquery-anchor-href-attribute-sink-using-location-search-source/README.md#3-technical-analysis-and-evidence)

## XSS-02 · DOM XSS in `innerHTML` sink using source `location.search`

The blog rendered the search term as an HTML element in the results heading. Two Firefox captures distinguish a change in DOM structure from JavaScript execution. The report shows how to display the term as text with `textContent`.

[Technical report](02-dom-xss-in-innerhtml-sink-using-source-location-search/README.md) · [Executive summary](02-dom-xss-in-innerhtml-sink-using-source-location-search/README.en.md) · [Evidence](02-dom-xss-in-innerhtml-sink-using-source-location-search/evidence/) · [SPL](02-dom-xss-in-innerhtml-sink-using-source-location-search/spl/search-review.spl) · [KQL](02-dom-xss-in-innerhtml-sink-using-source-location-search/kql/search-review.kql)

[Review the Firefox DevTools captures](02-dom-xss-in-innerhtml-sink-using-source-location-search/README.md#3-technical-analysis-and-evidence)

## XSS-01 · DOM XSS in `document.write` sink using source `location.search`

The search tracker passed a term from `location.search` to `document.write()` as part of an HTML string. Two Chrome DevTools captures show how the DOM changed and confirm JavaScript execution. The report explains why HTTP status alone cannot establish what ran in the browser.

[Technical report](01-dom-xss-in-document-write-sink-using-source-location-search/README.md) · [Executive summary](01-dom-xss-in-document-write-sink-using-source-location-search/README.en.md) · [Evidence](01-dom-xss-in-document-write-sink-using-source-location-search/evidence/) · [SPL](01-dom-xss-in-document-write-sink-using-source-location-search/spl/search-review.spl) · [KQL](01-dom-xss-in-document-write-sink-using-source-location-search/kql/search-review.kql)

[Review the Chrome DevTools captures](01-dom-xss-in-document-write-sink-using-source-location-search/README.md#3-technical-analysis-and-evidence)
