# Check and Strike

**Live:** https://sonusario.github.io/strike_toggle_prototype/

A checklist prototype where "done" and "struck through" are two separate toggles. The box marks an item done; the bar under it strikes the item out. Together they give four states: Open, Done, Dropped (struck, not done) and Done, not counted (done, then struck, such as a fix that was later reverted).

- Works offline and installs as an app.
- The list is kept in this browser only (localStorage key `strike-toggle-items`).
- Each toggle is keyboard-reachable and announces the item's new state to screen readers.

Single file (`index.html`) plus `sw.js`, `manifest.webmanifest` and icons. No build step.
