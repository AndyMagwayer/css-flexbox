# css-flexbox

Browser prototype. Source: [index.html](index.html), [style.css](style.css).

## Compare alignment on the two cross axes

The default direction is a row. In this wrapped 500 px tall container, `align-content: space-between` distributes the rows vertically; `align-items` instead positions boxes within each individual row. In DevTools, disable wrapping to see why changing `align-content` then stops changing the layout. The later boxes repeat the label 4; the text is not a unique item ID.
