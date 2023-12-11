## Tags
This is a list of tags implemented in Quadratic.
### `<quad-center>`
Centers the contents of the element. Functionally the same as `<center>`.
### `<quad-marquee>`
Loops the contents of the element right-to-left over & over. Functionally similar to `<marquee>`.
### `<quad-blink interval=[int seconds]>`
"Blinks" the contents of the element with an interval of `interval` seconds. Functionally the same as `<blink>`.
### `<quad-strike>`, `<quad-s>`
"Strikethrough"s the text contents of an element (puts a line *through* the text). Functionally the same as `<s>` (a.k.a. `<strike>`).
### `<quad-u>`
Underlines the text contents of an element (puts a line *under* the text). Functionally the same as `<u>`.
### `<quad-tt>`
Makes the text into a teletype-esque style. Functionally the same as `<tt>`.
### `<quad-big>`
Increases text size. Functionally the same as `<big>`.
### `<quad-font [font-family face] [Color color] [FontSize size]>`
Changes font properties of the inside of the tag. This tag is functionally identical to `<font>`.
The attribute `face` changes the `font-family` of the contents of the element.
The attribute `color` changes the text color of the contents of the element to any CSS-defined color, hex color, `rgb` color, etc.
The attribute `size` changes the text size of the contents of the element to any value with measurements (e.g. `em` or `px`). 