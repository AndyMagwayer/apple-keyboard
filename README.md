# Physical-key highlight demo

Open [index.html](index.html) and press and release **c** or **v** to see the matching key highlight. Press **Command** on an Apple device or **Control** on other devices to test the shared modifier key.

[inex.js](inex.js) uses window keydown and keyup events, maps the platform modifier to `data-key="cmd"`, and adds or removes the `active` class. This is visual feedback only: it does not read, copy or paste clipboard contents.
