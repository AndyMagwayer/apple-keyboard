# apple-keyboard

## The connector shape is drawn in CSS

[main.css](main.css) draws the tall stroke above the keyboard in `.keyboard:before` and the shorter connector in `.keyboard:after`, both anchored at the keyboard’s top edge with `bottom: 100%`. Change or hide those shapes in CSS for a standalone cropped keyboard; they are not extra keys in the HTML.
