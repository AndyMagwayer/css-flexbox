# css-flexbox

Open [index.html](index.html) alongside its stylesheet to inspect the demo.

## Predict the third row from the item count

The 500px `.block` in [style.css](style.css) uses border-box sizing and a 1px border, leaving 498px for 80px boxes. Six boxes fit per line, so the 16 children in [index.html](index.html) form rows of 6, 6 and 4. The four colored `nth-child` rules only mark the first four items, regardless of their line. Count all 16 boxes before comparing `align-content: space-between` with other alignment settings.
