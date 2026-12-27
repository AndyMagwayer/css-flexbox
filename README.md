# css-flexbox

Open [index.html](index.html) to inspect the browser exercise.

## Observe the difference between line packing and hidden overflow

The `.block` in [style.css](style.css) has a fixed height of 500px but no `overflow` rule. Add enough trial `.box` elements in DevTools to force more than six 80px-high rows. The natural row heights now exceed the 498px inner height, so `align-content: space-between` cannot create positive spacing and the rows can extend below the aqua area. In a reusable bounded panel decide whether to grow the container or enable scrolling; alignment is not an overflow policy.
