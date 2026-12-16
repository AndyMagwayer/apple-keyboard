# apple-keyboard

## Color modes and scaling

[main.css](main.css) switches themes with `prefers-color-scheme`. The root font scales with viewport width, and the key sizes are in `em`, so changing the root scale also changes the keyboard footprint. Emulate light and dark color schemes at the same width first, then resize without changing schemes to isolate the two effects.
