# apple-keyboard

## Check the keyboard at very narrow widths

[main.css](main.css) uses flex layout for the keyboard, but the three keycaps have fixed `em` widths and default flex shrink behavior. Their combined width, horizontal margins and container padding can compete with the keyboard's 18.5em width as an embedding wrapper gets narrower. Inspect the computed widths of the C, V and wider Command key together at narrow widths; if equal-size C/V and a wider modifier are required, preserve their proportions explicitly instead of treating the declared width alone as the final rendered width.
