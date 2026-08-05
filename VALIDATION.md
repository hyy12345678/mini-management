# Manual Validation

Automated build and unit-test success does not complete these checks. Record device model, Android API level, app build/commit, date, and result when each item is run.

## Pending

### Router and TabBar

- [ ] Install the debug APK built from the existing two-tab `mini-compiler/app.json.tabBar.list` demo.
- [ ] Switch from the entry tab to an unvisited tab: verify `onLoad`, `onShow`, render, and `onReady` order.
- [ ] Navigate from a tab to a detail page, then select another tab: verify detail `onUnload` runs and the former tab receives `onHide`.
- [ ] Return to a cached tab: verify data and component instance state remain, `onLoad` does not run again, and `onShow` renders the preserved state.
- [ ] Select the already selected tab while on a detail page: verify it is a no-op and does not clear the detail stack.
- [ ] Force a target tab script evaluation failure: verify the visible tab and current detail stack remain unchanged.

### Existing Runtime and Renderer

- [ ] Verify the index page renders its WXML `component:tap-summary` token and updates the summary when list items are tapped.
- [ ] Verify index -> second -> back preserves index data and lifecycle ordering.
- [ ] Verify `bindtap`, `catchtap`, `bindlongtap`, and `catchlongtap` on a physical device without duplicate click or text-selection behavior.
- [ ] Inspect a deliberate V8 and renderer error in Logcat; confirm source and line information are useful.
- [ ] Open Android WebView DevTools and confirm `app.css.map` maps generated styles back to source `.wxss` files.
- [ ] Verify source edit -> compiler build/sync -> APK/WebView refresh timing and behavior.

## Completed

No manual validation has been recorded in this repository yet.
