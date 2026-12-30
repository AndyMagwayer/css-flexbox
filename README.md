# css-flexbox

Source: [index.html](index.html).

## Distinguish stretched lines from stretched items

In [style.css](style.css), all items specify `height: 80px`. Temporarily switch the wrapped container to `align-content: stretch`, then inspect its first 80px-high item: the flex lines can grow into the unused cross-axis space, yet that explicit child height does not become automatic. To observe child stretching in the same exercise, remove the first item's height and use `align-items: stretch`. Compare the line box and the child individually.
