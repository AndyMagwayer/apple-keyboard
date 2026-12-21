# apple-keyboard

Browser prototype. Open [index.html](index.html) to inspect the demo.

## Test key release when the window loses focus

[inex.js](inex.js) adds the pressed class on `keydown` and removes it on `keyup`. There is no window-blur cleanup. Hold a mapped key, switch focus away, then release it outside the page to test for a stuck visual state. In a derivative, clear pressed classes on blur before debugging the CSS.
