# css-flexbox

Open [index.html](index.html) to inspect this browser exercise.

## Measure a cross-axis alignment change using unequal item heights

All `.box` items in [style.css](style.css) are explicitly 80px high, so switching `align-items` may look ineffective within an 80px row. Temporarily make just the first box 40px high while keeping wrapping and `align-content` unchanged. Compare `align-items: flex-start`, `center` and `flex-end`: only the shorter item's vertical position within the first line should distinguish those settings. This isolates per-item alignment from the row distribution.
