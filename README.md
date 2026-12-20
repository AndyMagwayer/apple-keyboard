# apple-keyboard

## Check the focus ring separately from pressed state

The keyboard keys in [index.html](index.html) are native `button` elements. [main.css](main.css) draws a visual focus cue with `.keyboard__key:focus-visible:before`. Tab through the three buttons without pressing the represented keys to test the cue independently from the keypress highlights.
