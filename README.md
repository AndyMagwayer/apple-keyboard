# apple-keyboard

Source: [entry page](index.html).

## Check the modifier with uppercase key values

`inex.js` matches `event.key` directly to lowercase `data-key` values `c` and `v`. Shift+C can yield `C`, so the matching key may not highlight; releasing Shift before C can also change which value is delivered on keyup. Test both sequences using dummy keyboard input. For a physical-key visualizer, normalize letter identity consistently on press and release, or use stable physical `event.code` values with an explicit mapping. This demo does not alter clipboard contents.
