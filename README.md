# css-flexbox

Open [index.html](index.html) to inspect this browser exercise.

## Compare wrapping with a single shrinking flex line

In [style.css](style.css), the `.box` items have `width: 80px` but no explicit `flex-shrink` override. To isolate flex shrink, temporarily switch `.block` from `wrap` to `nowrap` and inspect actual computed child widths (16 items compete for the 498px inner width). A width declaration does not guarantee an 80px used flex size. Compare the result with `flex-shrink: 0` to see the overflowing uncompressed row.
