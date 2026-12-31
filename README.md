# apple-keyboard

Source: [entry page](index.html).

## Avoid invalid selectors from unrelated keys

The window listeners in [`inex.js`](inex.js) interpolate every `event.key` into the quoted `[data-key="..."]` selector. Press an unrelated double-quote or backslash key in a disposable preview and inspect the console: these values can break the CSS selector even though no matching key is intended. A future implementation can first restrict input to the three supported identifiers (`cmd`, `c`, `v`) or compare dataset values without constructing selectors. This does not require intercepting copy/paste operations.
