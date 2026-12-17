# apple-keyboard

## Distinguish a pointer press from a mapped keypress

[main.css](main.css) styles both `:active` and the `.active` class, but they have different sources: pointer pressing uses the browser state, whereas [inex.js](inex.js) applies the class to the button matched by `data-key`. When debugging a new key that looks pressed with the mouse but not with the keyboard, inspect its `data-key` mapping.
