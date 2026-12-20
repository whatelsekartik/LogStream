# LOGSTREAM 50K

**High-Performance Virtualized Log Intelligence Terminal**  
Version 2026.1 | SCRIPT_WARS.OS 2026 | Challenge 04

A static, single-file developer terminal with a custom virtualizer, 50,000 initial records, a live 25-record/second generator, severity filtering, full-dataset search, exact match navigation and a hard limit of **60 connected `.log-row` elements**.

The terminal is the interface: compact typography, an obsidian workspace, restrained severity colors, a reusable log window and optional diagnostics. There are no application frameworks, virtualization libraries, charting libraries or backend services.

## Delivery Status

`index.html` contains the complete interface, application logic, inline regex worker, deterministic generator adapter and native integration tests. `README.md` is the only additional file needed for documentation.

The repository was empty when inspected. There was no supplied `generator.js` to integrate, and no existing implementation was overwritten.

**Verification disclosure:** source and invariants were reviewed with the available file tools. This environment does not provide a JavaScript runner, browser automation or screenshot capture. The 20-check browser suite has not been executed here. No test pass counts, performance benchmarks, screenshots or recordings are claimed in this delivery.

**Hosting constraint:** this hosted edition includes the platform-required Tailwind browser CDN script. No Tailwind utility classes are used; the interface is handwritten CSS and the application is Vanilla JavaScript. The script's presence nevertheless conflicts with the competition's strict no-Tailwind rule. That rule is not fully satisfied in this hosted edition. Google Fonts are also requested, with local font fallbacks.

## Run It

1. Serve this directory with any static HTTP server. For example, `python3 -m http.server 8080`.
2. Open `http://localhost:8080` in a current browser with JavaScript enabled.
3. Wait for the batched 50K initialization. The default policy is to start at the latest record with auto-follow enabled.
4. Use the flask icon in the left rail, or **Settings > Open test suite**, to run validation.
5. Download the actual test report from the test dialog after the suite finishes.

No installation, package manager, build step, API key or backend is needed. The page can be opened directly as a file in browsers that permit blob workers there, but HTTP hosting is recommended for consistent worker and clipboard behavior. Font or CDN failure does not remove the handwritten application styles or virtualization logic.

For static deployment, publish `index.html` and `README.md` to a static host. A content security policy must permit the inline application script, blob workers, the required CDN script and the requested font origins. Do not apply `script-src 'self'` without updating the single-file hosting arrangement.

## Using The Terminal

| Control | Behavior |
| --- | --- |
| Pause / Resume stream | Stops or starts the one managed ingestion timer. Existing records, filters and position remain intact. |
| Search | Finds case-insensitive substrings in every severity-filtered record, not just DOM rows. |
| `.*` | Interprets the query as a case-insensitive regex in a time-limited worker. |
| Up / down search arrows | Previous / next matching record; both wrap. |
| Severity checkboxes | Multi-select INFO, WARN, ERROR and DEBUG. All and None are explicit actions. |
| Auto-follow | Turns sticky following on or explicitly off. Scrolling upward temporarily unpins it. |
| Jump to latest | Re-pins the tail and clears the unseen-record count. Appears when unpinned. |
| Click a row | Opens a separate fixed-layout record inspector with the complete message and ID. |
| Export | Downloads the severity-filtered records as JSON or plain text. Search highlights do not exclude nonmatching records from export. |
| Clear | Requires confirmation, removes in-memory records and preserves the active search and levels. Live ingestion continues if it was enabled. |
| Diagnostics | Expands real rendering, data, geometry and search statistics. |
| Settings | Theme, density, UTC/local timestamps, tail threshold, highlights and reduced motion. |

Logs are ordered by ingestion, not sorted again by timestamp. The UTC display is the default. Complete ISO timestamps are available in the inspector.

### Keyboard Shortcuts

| Key | Action |
| --- | --- |
| Ctrl / Cmd K, or `/` | Focus search |
| Enter in search | Next match |
| Shift Enter in search | Previous match |
| Escape in search | Clear search |
| Space outside form controls | Pause / resume |
| G | Jump to latest |
| F | Toggle follow |
| D | Toggle diagnostics |
| ? | Open shortcut guide |
| Arrows, Page Up/Down, Home/End in terminal | Native scrolling with explicit user-intent detection |

Shortcuts do not hijack typing or open modal dialogs. Buttons and settings also work without keyboard shortcuts. System reduced-motion preferences are respected.

## Architecture

The distribution is deliberately one HTML file. Responsibility is separated into small functions and state owners inside a strict-mode closure rather than separate network-loaded modules.

| Responsibility | Actual implementation |
| --- | --- |
| Configuration | Frozen `CONFIG`, `LEVELS` |
| Preferences | `loadPreferences()`, `savePreferences()`, `applyPreferences()` |
| Resource lifetime | `createResourceScope()`, `mountApplication()`, `destroyApplication()` |
| Generator adapter | `initializeGenerator()` |
| Authoritative data | `store`, `updateLogStore()`, `loadInitialLogs()` |
| Live ingestion | `startStream()`, `generateIncomingLogs()`, `appendLogs()`, `pauseStream()`, `resumeStream()` |
| Geometry | `calculateRowHeight()`, `calculateContentHeight()`, `getVisibleRange()`, `updateSpacer()`, `resizeVirtualizer()` |
| Rendering | `scheduleRender()`, `renderGeometryChange()`, `renderVirtualRows()`, `rowPool`, `recycleRow()`, `updateRowContent()` |
| DOM enforcement | `assertDOMLimit()`, `verifyDOMLimit()`, `state.maxDOM` |
| Follow / intent | `detectUserScrollIntent()`, `handleVirtualScroll()`, `setProgrammaticScroll()`, `updateAutoScrollState()`, `jumpToLatest()` |
| Indexes | `applySeverityFilters()`, `rebuildFilteredIndices()`, `performSearch()`, `updateSearchResults()` |
| Regex isolation | `regexWorkerMain()`, `performRegexSearch()`, `stopRegexWorker()`, `requestRegexHighlights()` |
| Match navigation | `navigateMatch()`, `navigateToNextMatch()`, `navigateToPreviousMatch()`, `scrollToFilteredIndex()` |
| Safe highlighting | `literalRanges()`, `highlightText()` |
| Statistics | `recordRenderMetrics()`, `getDiagnostics()`, `updateStatistics()` |
| Optional tools | `inspectRecord()`, `exportFilteredLogs()`, `clearLogs()` |
| Integration tests | `runValidationSuite()`, `verifyRenderedWindow()`, `assertSearchMapping()` |

### Dataset

Each record has `id`, `timestamp`, `level`, `source` and `message`. Timestamps are ISO strings and IDs are monotonically assigned as `log-000000001`, etc. Clearing logs does not reset the ID sequence.

`store.logs` is authoritative. `store.texts` caches one combined searchable string per record. `store.counts` contains the four current in-memory severity counts. `store.received` counts records received after initialization, including records subsequently cleared.

`state.filteredIndices` contains numbers pointing into `store.logs`; it does not duplicate the record objects. `state.matchPositions` contains sorted positions in that filtered ordering. `state.currentMatch` indexes `state.matchPositions`, not `store.logs`.

Initial generation is split into 2,000-record batches with an animation-frame yield and real progress updates. No row is created for each stored record. The model is fully populated before the initial virtual window is displayed.

### Generator Integration

There was no generator file in the supplied repository. The replacement lives in `initializeGenerator(seed = 202604)` and has this documented adapter contract:

| Method | Contract |
| --- | --- |
| `initialize()` | Prepares the adapter and returns it. |
| `createBatch(count, { live = false } = {})` | Returns exactly `count` normalized log records with globally unique IDs for this adapter's lifetime. No timers and no DOM work. |
| `destroy()` | Releases generator-owned resources. The replacement owns none. |

The replacement uses seeded xorshift32 for reproducible message/level/source choices; session time provides the timestamp origin. It covers AUTH_SERVICE, DATABASE, API_GATEWAY, PAYMENT_SERVICE, USER_SERVICE, WORKER, CACHE_SERVICE, SYSTEM, NETWORK and STORAGE. Messages include successes, retries, failures, queries, timeouts and real-looking measurements.

To integrate a subsequently supplied generator, inspect its real API first and replace only this adapter. Normalize its records to the documented shape and let `startStream()` remain the sole owner of scheduling. Do not run an external generator's push timer alongside the application timer. No uninspected external API is assumed by this project.

## Question 01: Pooling And The 60-Node Ceiling

**`renderVirtualRows()` reuses a bounded pool; it does not rebuild a slice with HTML.** The active pool grows only to the requested window size and shrinks before any new nodes are added. `recycleRow()` is called only by that central renderer and is the only function that creates `.log-row` elements.

The relevant operations in the source are:

```js
while (rowPool.length > range.count) rowPool.pop().remove();
while (rowPool.length < Math.min(range.count, CONFIG.MAX_DOM_ROWS)) {
  rowPool.push(recycleRow());
}
const row = rowPool[position % rowPool.length];
updateRowContent(row, position);
```

The modulo assignment makes the pool a ring. When the range moves by one position at a constant pool size, most nodes retain their record IDs and only the entering record needs its text replaced. Transforms, classes and datasets are written only when changed. Each recycled node receives fresh record/index metadata and severity, match and selection state. Text/highlights are refreshed on record or search-revision changes.

### Zoom-Responsive Geometry

`calculateRowHeight()` uses the actual viewport height and this expression:

```js
Math.max(
  preferences.density,
  Math.ceil((Math.max(1, height) + 1) /
    (CONFIG.MAX_DOM_ROWS - 2 * CONFIG.OVERSCAN - 1))
)
```

`MAX_DOM_ROWS = 60`, `OVERSCAN = 4`, and the denominator is **51**. The extra pixel and one-row reserve account for partially visible rows and rounding. At most 52 rows can intersect the viewport, plus four before and four after: **the exact maximum rendered count is 60**.

`getVisibleRange()` calculates:

```js
first = Math.floor(offset / rowHeight);
lastVisible = Math.min(count, Math.ceil((offset + height) / rowHeight));
start = Math.max(0, first - CONFIG.OVERSCAN);
end = Math.min(count, lastVisible + CONFIG.OVERSCAN,
               start + CONFIG.MAX_DOM_ROWS);
```

The final range clamp and a pre-creation capacity guard are independent of that geometry proof. `verifyDOMLimit()` calls the actual document-wide `assertDOMLimit()` after every render. The assertion throws if `document.querySelectorAll('.log-row').length > 60`. Maximum observed count is recorded in `state.maxDOM` and displayed in diagnostics. An unexpected violation is reported, retained in the health state, and excess nodes are removed immediately; it is not silently ignored.

`ResizeObserver` watches the viewport. Window resize, orientation changes and `visualViewport.resize` also trigger coalesced geometry updates. Opening diagnostics changes the observed viewport. `resizeVirtualizer()` converts the cached pre-resize offset into a logical row, recalculates geometry, then remaps that row to the new height. Scroll events caused by an unsettled viewport size defer to this resize path rather than overwriting the saved anchor. `renderGeometryChange()` updates geometry and row transforms in the same task to avoid painting mixed old/new row heights.

### Logical Spacer And Very Long Sessions

Normally, the spacer is exactly `filteredLogCount * rowHeight` and the scroll scale is 1. Rows are absolutely positioned in one translated window layer; the browser never lays out 50,000 row elements.

After the logical canvas exceeds 16,000,000 pixels, `updateSpacer()` caps its physical height below common browser scroll-height ceilings and computes:

```text
scrollScale = (logicalHeight - viewportHeight) /
              (physicalHeight - viewportHeight)
logicalOffset = viewport.scrollTop * scrollScale
windowY = renderStart * rowHeight - logicalOffset + viewport.scrollTop
```

This preserves the same row math without discarding records. Target logical offsets are divided by `scrollScale` before being assigned to the native scrollbar. At large scales the scrollbar is necessarily coarser; direct match navigation still uses logical row positions.

## Question 02: Manual Intent And Filtered Navigation

### Who Moved The Scrollbar?

`state.follow` says whether the tail is currently pinned. `state.allowFollow` distinguishes temporary historical browsing from explicitly turning following off.

`detectUserScrollIntent()` listens for wheel, touch, keyboard scrolling and pointer interactions at the scrollbar. Upward wheel/key/touch intent calls `unpin()` immediately, before waiting for a scroll event. Genuine input invalidates an older programmatic marker. Pointer intent is released on pointer-up, cancellation or window blur.

Every application-owned scroll goes through `setProgrammaticScroll()`. It creates a `programmaticScroll` marker containing a unique operation ID, expected physical offset, reason and a **220ms expiry**, writes `scrollTop` and updates `state.lastOffset` to the browser's resulting value.

`handleVirtualScroll()` checks both the marker's expiry and whether the actual position is within 1.5 pixels of its expected position. Matching operations are owned, not manual. User input wins over an old marker. Markers are consumed or expire; no permanent auto-scroll boolean can get stuck waiting for an animation to finish.

`appendLogs()` follows only when `state.follow` was enabled. Otherwise it extends the model/index/spacer and unseen count without moving the logical viewport. A change in the long-session scroll scale can remap the native offset while preserving that logical position. Manual arrival within `preferences.threshold` logical pixels of the bottom re-pins only when `state.allowFollow` permits it. `jumpToLatest()` explicitly enables both states. Match navigation intentionally unpins with reason `match navigation`, which is different from incorrectly classifying it as manual input.

### Exact Next Match Under A Level Filter

`navigateMatch()` changes `state.currentMatch` with wraparound. It resolves the matching **filtered position** as:

```js
state.matchPositions[state.currentMatch]
```

That value is passed to `scrollToFilteredIndex()`. The actual log is independently resolved through `state.filteredIndices[position]`. `calculateScrollOffset(position)` computes:

```js
clamp(position * state.rowHeight, 0, maxLogicalOffset())
```

`setProgrammaticScroll()` converts that logical target to physical scrollbar coordinates using `state.scrollScale`. The renderer is scheduled, the navigation awaits a frame, and `updateRowContent()` gives the current matching record the `is-current-match` class. The original array index is never substituted for the filtered position.

## Search And Filtering

Severity changes build a new numeric index with `rebuildFilteredIndices()`. Search scans the actual cached record strings. The current full-data view stays available until an atomic index commit. Literal scans yield once a processing slice exceeds five milliseconds, checked at 2,000-record batch boundaries; this is a cooperative budget, not a guaranteed real-time deadline on every device.

Rebuild tokens discard stale requests. The scan includes any tail appended while it yielded, so a live batch cannot disappear at commit. An original-record anchor preserves historical browsing through filter changes. The current match is preserved when its original record remains a valid match.

Live literal matches are indexed incrementally. Live regex batches are evaluated asynchronously, with `state.indexRevision` rejecting stale results after filter/search changes. Visual-only settings use the separate `state.searchRevision`, so changing density cannot discard an otherwise valid incoming search result.

### Regex Safeguards

- User expressions are evaluated in a blob Web Worker, including visible-row highlighting, never repeatedly against log strings on the main thread.
- Each worker request has a 300ms wall-clock budget; timeout terminates the worker and rejects its pending requests.
- Expressions are limited to 128 characters. Nested repetition and numeric backreferences are conservatively rejected.
- Regex searchable text is limited to the first 8,192 characters of each combined record. Generated records are much shorter; literal search still covers full strings.
- Highlight ranges are capped at 64 per field, and the visible-record highlight cache is periodically bounded to approximately 300 records.
- Invalid syntax or a failed rebuild leaves the last committed search/index intact and displays an error. A live-worker error is visible rather than represented as a false zero-match success.
- Regex requires Worker/blob support and compatible hosting policy. Substring search does not.

The input contains the expression only, without surrounding slashes or flags. Case-insensitive mode is fixed. A blank expression clears search. Regex can match across the combined fields; field-local highlights appear only where the expression also matches a displayed field.

## Streaming And Performance

`startStream()` owns at most one interval. Each 200ms tick accrues elapsed-time credit at 25 records/second, usually generating five records. `appendLogs()` updates the store and indexes as one batch and requests at most one queued animation-frame render. Pause clears the timer; resume resets its clock and does not generate logs for intentionally paused time.

Background-tab throttling can delay ticks. Catch-up is bounded to 250 records per tick so a large elapsed interval cannot synchronously generate an arbitrarily large backlog. Incoming rate is measured from actual counts and completed tick durations over a rolling five-second sample window, not hardcoded to 25.

`performance.now()` measures actual virtual DOM-update work. The last duration and mean of up to 120 renders are shown; this is not a browser paint/GPU benchmark. Statistics refresh at 2Hz rather than every animation frame. Healthy status requires a preserved DOM cap and an average render below the eight-millisecond target. No device-specific speed figures are prefilled or claimed here.

The store deliberately has no automatic retention policy. Memory therefore grows with a genuinely long-running stream. Numeric indexes and a bounded DOM do not make unlimited in-memory history free. Multi-hour heap behavior must be measured on the deployment device; a production unbounded log archive would normally move older data to an explicit persistence/retention layer.

## Security And Cleanup

Messages, sources, IDs, inspector fields, errors and test details are assigned using `textContent` or safe DOM text nodes. `highlightText()` builds `<mark>` elements around text nodes. No log content or query is inserted with `innerHTML`. The XSS test injects literal script and image-handler strings and checks the actual rendered row for executable elements and a sentinel side effect.

`createResourceScope()` owns UI listeners through an AbortController, intervals, timeouts, rendering frames and observers. `destroyApplication()` stops the stream, cancels rebuild/load generations, terminates the worker, rejects/clears worker watchdogs, revokes outstanding download URLs, cancels managed frames/timers and disconnects observers. A back-forward-cache page hide installs a one-shot restore handler only when a persisted page actually needs it.

Only display/filter preferences use localStorage. Records, search terms and test reports are not persisted. Clipboard failures are reported and do not interrupt the terminal.

## Native Test Suite

The test runner invokes production functions and uses the actual row pool and viewport. It temporarily swaps an isolated fixture into the production store, pauses normal ingestion, records actual results, and restores the user's record-array references, filters, query, density, inspector, scroll position and prior live state in `finally`. Fixture IDs continue the same generator sequence, so restoring a session cannot introduce duplicate future IDs.

| Test | Actual check |
| --- | --- |
| 01 | Loads 50,000 records with the production loader; validates unique IDs, levels, timestamps, source/message presence and DOM cap. |
| 02 | Queries actual connected rows and checks pool/range/ID/transform geometry. |
| 03 | Performs nine rapid full-dataset jumps; checks every visible position, duplicates, overlap and drift. |
| 04 | Resizes the real viewport element from 140 to 8,000px, changes widths, checks fractional geometry, anchor preservation and compressed scrolling. |
| 05 | Appends 25 real generator records and verifies exact insertion and severity deltas. |
| 06 | Uses the actual timer for 1.15s; verifies approximate rate, paused stability and idempotent resume. |
| 07 | Compares each severity and multi-level filter against authoritative data, including live inclusion/exclusion. |
| 08 | Independently verifies case-insensitive search over all filtered records. |
| 09 | Checks both navigation directions, wraparound, selected-row highlighting and exact clamped offsets. |
| 10 | Verifies a case where filtered and original indexes differ. |
| 11 | Appends while pinned and verifies the final record is rendered at the tail. |
| 12 | Dispatches upward input, changes native scroll position, appends data and checks immediate unpin and stable history. |
| 13 | Distinguishes owned-scroll markers from deliberate match-navigation unpin. |
| 14 | Tests valid worker regex, invalid syntax preservation, empty regex, special literal characters and zero matches. |
| 15 | Checks script/image-handler text, safe marks, lack of executable descendants and an unchanged execution sentinel. |
| 16 | Verifies no levels produces zero rows, matches, logical height and offset with an empty state. |
| 17 | Ingests 25,000 records in 100 accelerated batches; checks IDs, counters, history, search and DOM. |
| 18 | Destroys and remounts the actual application; checks resource registries and removed/restored wheel listeners. |
| 19 | Searches unique probes at the beginning, middle and end and navigates to their exact IDs. |
| 20 | Combines twelve cycles of ingestion, filtering, regex, navigation, resizing, manual intent and repeated resume. |

Results start as **NOT RUN**. Assertions determine PASS or FAIL. Reports contain browser identity, timestamps, durations, failure reasons and the maximum actually observed DOM count. The runner does not label an accelerated endurance check as a multi-hour soak, or element resizing as actual browser zoom.

### Manual Validation Still Required

1. Run all native checks in each target browser and save the report.
2. Exercise actual browser zoom at 50%, 67%, 100%, 150% and 200%, including a tall external display. Observe the DOM maximum in diagnostics.
3. Test real wheel, trackpad, touch, scrollbar dragging and keyboard input. Synthetic input tests cannot fully reproduce native compositor input.
4. Leave a live stream running for the desired multi-hour session duration and monitor heap growth with the browser's tools.
5. Inspect the browser console, verify download/clipboard permissions and repeat under the deployment CSP.
6. Capture the real rendered interface and any demonstration recording after the browser checks.

## Screenshots And Recording

No screenshots or video were captured in this environment, and no generated image is presented as a screenshot. To produce a submission artifact, open the application at a desktop viewport, expand diagnostics so the observed DOM count is visible, and use the browser or operating system's native screenshot recorder. A useful short recording shows manual unpin, continued ingestion, a WARN+ERROR search, Next Match, and Jump to Latest.

## Console Inspection

`window.LogStream` provides `diagnostics()`, `assertDOMLimit()`, `pause()`, `resume()`, `jumpToLatest()`, `search(term, regex)`, `setLevels(levels)`, `export(type)`, `tests()` and `destroy()`. Read-only property accessors expose the actual `records`, `filteredIndices` and `matchPositions` references for challenge inspection; these arrays should be treated as inspection-only by consumers.

`LogStream.tests()` returns the actual report when finished. `LogStream.assertDOMLimit()` performs the document-wide assertion immediately. No private test-only renderer or substitute data engine is used.