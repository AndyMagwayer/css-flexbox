# css-flexbox

Open [index.html](index.html) to inspect this browser exercise.

## Isolate the free space inside a partial row

The current [style.css](style.css) leaves `justify-content` commented out, so each row starts at the main-axis start. The last line contains four 80px boxes, leaving 178px of the 498px inner width unused. Temporarily set `justify-content: space-between` and inspect that row: the gaps distribute approximately 59.3px each, independently of the vertical gaps controlled by `align-content`.
