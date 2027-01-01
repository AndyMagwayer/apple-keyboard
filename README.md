# Apple-style key visualizer

Open [index.html](index.html) to view the three-key browser mockup.

## Check the modifier legend at small sizes

The light theme in [main.css](main.css) uses 50% grayscale text on 95% grayscale keycaps. Their solid-color contrast is approximately 3.64:1, below the 4.5:1 target for normal-sized text. The `command` legend uses `.keyboard__key-line--small` (0.875em), so its text should be checked separately from the larger C and V legends. Compare this label with the dark theme; a future light-theme palette can darken the text without changing key geometry or press animation.
