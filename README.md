# css-flexbox

Open [index.html](index.html) to view the browser demo.

## Show why the items move to a new row

With the current 500px border-box and 80px items in [style.css](style.css), six items fit per full row. The 16 boxes in [index.html](index.html) therefore form a **6 → 6 → 4** pattern. In developer tools, change only the item width to 100px; four fit because the 1px borders leave 498px of inner width. This isolates wrapping from the row-spacing setting.
