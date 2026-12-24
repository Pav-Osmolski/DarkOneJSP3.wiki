# Validation and Maintenance

DarkOneJSP3 includes a modular release validator and a compatibility-mirror synchronisation utility. These tools are intended for maintainers, contributors and users diagnosing an incomplete package.

## Run the validator

From the package or repository root containing both `DarkOneJSP3` and `user-components-x64`:

```text
python DarkOneJSP3/tools/validate_release.py .
```

## Validator structure

The Python checks are separated by responsibility:

- `package_checks.py` handles package hygiene, metadata, namespaces and required paths;
- `manifest_checks.py` validates the durable public layout contracts;
- `documentation_checks.py` verifies current documentation, headings, links and menu coverage;
- `source_contract_checks.py` protects runtime APIs, reset ownership and feature invariants;
- `performance_checks.py` contains rendering, allocation and hot-path safeguards;
- `static_checks.py` is the small orchestrator for those focused modules; and
- `runtime_checks.py` handles staging, syntax, mirror integrity, Python compilation and behavioural execution.

The behavioural JavaScript tests are grouped by subsystem under
`validation/js`. A shared harness executes every registered suite in its own VM
context with a named failure and bounded timeout. Syntax and behavioural
validation therefore require only two Node processes while preserving isolation
between tests.

## What the validator checks

The validator covers, among other things:

- explicit release-file inventory and bitmap headers/payload bounds;
- recursive sample entry checks, including `samples/basic`;
- complete six-controller/fourteen-panel title, source, type and version contracts;
- executed Waveform geometry and scroll-fade replacement/unload lifecycles;
- bounded Last.fm image history, missing-callback deadlines and late-callback isolation;
- per-suite timer cleanup and an outer 60-second Node process deadline;
- required package, documentation, controller, wrapper, sample and bitmap files;
- build metadata, durable layout-manifest contracts, release-version agreement
  and panel source-header version agreement;
- exact custom titles and layout-manifest source resolution;
- local `@import` resolution, batched JavaScript syntax, combined preprocessor
  execution-order checks and one isolated behavioural-suite harness;
- JSP3 3.8.5 host/API guards rejecting legacy or cross-host calls such as `fb.GetQueryItems()`, JSplitter/SMP-only `plman.PlaylistItemCount()`, JSP3 `FillSolidRect()` use and invalid `on_fonts_changed()` callbacks;
- native JSP3 wrapper usage without unreliable JavaScript `typeof == function` gates for `Dispose()`, `Find()` or `GetItem()`, plus explicit disposal opportunities for temporary playlist handle lists;
- JS Playlist/Smooth native image replacement and unload cleanup so repeatedly generated `IJSImage` resources do not accumulate across font, colour or resize changes;
- in-process Python maintenance-tool compilation;
- standalone enhanced-sample staging without the DarkOneJSP3 directory;
- current and legacy reset protocol behaviour and malformed-scope rejection;
- isolated JScript Panel and JSplitter reset propagation through the command bridge;
- first-paint bottom-area persistence and one-time JScript initialisation;
- the complete six-mode bottom-background matrix across both component hosts;
- transparent inherited-background resolution and Display cache consistency;
- coordinated Bottom-area commits with a 25 ms command check, shared 50 ms
  apply target, 100 ms Quick Search/View cadence and 500 ms canonical-state/reset
  cadence under one ordered cross-host scheduler;
- the supported public v1-to-v5 bottom-area state migration, rejection of
  unpublished v2-v4 state, revision ordering, bounded write retry/repair, exact
  30% gradient derivation, continuous nested coordinates and cross-host
  persistence/reset behaviour;
- strict v5 transient commits, unsafe-ID and apply-time rejection, obsolete
  commit retirement and canonical-state recovery without legacy argument-count
  overloads;
- independent Flat/Soft depth state and the exact in-place four-row
  `#000000` / `#0F0F0F` / two-row 20%-brighter painting contract;
- default-on lower-divider visibility, saved-colour retention, divider-only
  update efficiency and single-application repaint behaviour;
- end-to-end execution of the real DarkOne Tools popup through the optional
  `DarkOneJSP3/Tools/Menu` button command, including top-level order,
  descriptive button-style labels, unique IDs, shared style/depth/roundness
  propagation, malformed-property defaults, both bottom-area Custom commands,
  Bottom area depth, Background linear gradient and Bottom side dividers;
- signed native picker arguments, finite 32-bit return validation, selected-colour persistence, cancellation and failure preservation;
- contextual picker diagnostics and exactly-once disposal of every generated
  popup object through success, cancellation, partial construction and failure
  paths;
- runtime write failures, eight bounded retries, stale-state hold/repair,
  migration and one-observation invalid/empty command retirement;
- Album Art wheel debounce, lazy blur generation, cancellation and bitmap disposal;
- persistent LAYOUT/SPECTRUM view commands, four-mode layout cycling and
  divider rules, synchronous transition ordering, both InfoStack/Playlist width
  priorities, invariant InfoStack tab sizing and Album Art square-sizing
  geometry;
- stale/malformed view-command acknowledgement and runtime-file package hygiene;
- JS Playlist selection/playback caching, visible-row reuse, cached column geometry and native-call-free row painting;
- JS Playlist fractional viewport-culling coverage so free/smooth scrolling always loads every row intersecting the visible panel without changing full-row scrollbar semantics;
- control-panel object reuse during resizing and Display font/value-measurement caching;
- proportional `DOJSP3.Waveform` vertical inset within `DOJSP3.DisplayStack`, with rejection of the retired fixed 20 px spacer;
- direct Dot Matrix sprite rendering without mutable composite bitmap rebuilding;
- direct Queue Viewer state publication and writable command serialisation,
  processed-command removal, bounded failed-publication retry,
  acknowledged-generation waiting, queue-preserving skip, single/multi removal,
  clear, all four reorder variants across mixed playlist-backed/detached queues,
  stale-generation rejection, duplicate occurrences, pre-mutation
  playlist-source snapshot preservation, transactional rollback success/failure
  and authoritative partial state publication, plus standalone fallback scan
  budgets, source-focus double-click, empty-space deselection and read-only
  behaviour;
- shared information-page Colours menus, unique command IDs, fixed-choice
  restoration after Dynamic, artwork-derived page/text/selection palettes,
  Transparent inherited-background contrast, older Queue-wrapper detection and
  avoidance of inactive enhanced-colour submenu allocations;
- shared information-page wallpaper None/front/custom sources, absolute and
  profile-relative path resolution, 50-strength blur, crop geometry, 10%
  opacity, artwork-only refreshes, hidden-page deferral, reset defaults and
  source/bitmap/unload disposal without generic-panel submenu allocations;
- combined-artwork Display toggles and collapsed geometry, independent
  displayed-image backgrounds, blur and Light/Medium/Dark shading,
  None/Solid/Sunken borders, default/custom border colours, visible Last.fm
  automatic acquisition, in-flight de-duplication, bounded retry, centred
  lifecycle status, console diagnostics, raw-gallery fallback, unreadable-page
  classification and confirmed-empty-only collapse; the observed 136-character
  HTTP 502 response is checked for transient status classification, selected
  safe-header reporting and sanitised preview output, while permanent HTTP
  errors suppress automatic retry without disabling **Download now**; plus zero-baseline title
  clearance with explicit scroll-arrow top-inset compensation and bounded
  Last.fm Biography height that keeps the lower scroll control visible, plus
  shared single-render text-edge fading that composites a reusable transparent
  TextLayout surface through a cached continuous alpha mask only where the
  corresponding up/down arrow is visible and leaves the arrow glyph outside the
  faded draw path;
- InfoStack geometry changes stay on the lightweight resize path; scroll-edge fade validation requires the single-render `DrawImageWithMask` path with a cached continuous vertical alpha mask, and rejects the former per-pixel TextLayout redraw loop;
- configurable Queue selected-background painting and volume-knob indicator
  Default/Custom persistence, reset behaviour and direct paint output;
- scripted Quick Search result-mode persistence, persistent-GUID-plus-mask Standard-results lock ownership/refresh and rename/target cleanup, scoped reset behaviour, responsive defaults, fixed-path custom PNG safeguards, shared Normal/Error background inheritance, exact parent-space gradient continuation through the panel and input field, configurable Border colour, genuinely borderless Frame None, integer-aligned coordinates for exact Enabled/Sunken edges and corners, rejection of centred outline-stroke regressions and conditional JS Playlist **Search for same** bridge behaviour;
- InfoStack render-model caching and Playlist Manager paint-path state reuse;
- one seven-field Bottom Controls paint snapshot, reusable JScript gradient
  brushes and cached/coalesced JSplitter gradient rows with geometry-aware
  invalidation;
- InfoStack optional-button local popup ownership, state snapshot and selected-action bridge behaviour;
- removal of Startup from both InfoStack menu surfaces, dedicated root-owned
  Startup state/action transport, TOOLS menu ordering and bottom-positioned
  Utilities grouping;
- TOOLS sole-launcher enforcement: control-panel context menus retain only
  panel-specific Optional buttons and the Display context menu retains only its
  Display settings;
- rejection of the obsolete notification-triggered InfoStack popup path, change-driven menu-state snapshot writes and newest-first DarkOne-owned JSplitter version histories;
- real `display_system` call validation against methods exported by `Object_DisplaySystem.js`;
- compatibility-mirror and generated-adapter synchronisation;
- playlist rendering, scrolling and refresh-cadence safeguards;
- Album Notes source, identity, cache and request-state behaviour;
- documentation headings, current version and installation paths;
- clickable Installation/Configuration/Troubleshooting Contents links with GitHub-style heading-anchor validation;
- Markdown-only `DarkOneJSP3/docs` packaging, canonical document filenames, retired `.txt` reference rejection, local file/heading-link integrity and fixed-width fenced-structure protection;
- one-layout FCL metadata requiring the scripted queue and search panels;
- rejection of obsolete external queue/search dependency and alternate-layout
  references throughout distributed text, source and metadata files;
- rejection of runtime bridge files, temporary files, backups, empty files and case collisions.

## Native menu and picker validation

The validator exercises the actual `darkOneToolsMenu()` command path instead of
calling a helper in isolation. Mock popup objects construct the complete nested
menu, verify command-ID uniqueness and shared button-setting notifications,
return the live background and divider Custom command IDs, invoke a native
picker mock and record disposal. The test suite covers successful selection,
cancellation, malformed saved values, partial construction, unchanged results
and thrown native errors, and requires every created popup object to be disposed
exactly once.

Picker mocks deliberately reject unsigned values outside the native signed
32-bit range, reproducing the host `Overflow` failure that a permissive ordinary
JavaScript function would otherwise hide.

## Runtime files and package hygiene

The following files are generated by the running theme and must not be committed to source or included in release archives:

```text
js_data\darkonejsp3.bottom-area-state.txt
js_data\darkonejsp3.bottom-area-command.txt
js_data\darkonejsp3.bottom-area-ack.txt
js_data\darkonejsp3.reset-command.txt
js_data\darkonejsp3.queue-state.json
js_data\darkonejsp3.queue-command.json
js_data\darkonejsp3.queue-command-result.json
js_data\darkonejsp3.quicksearch-layout-command.txt
js_data\darkonejsp3.view-command.txt
js_data\darkonejsp3.infostack-menu-state.json
js_data\darkonejsp3.quicksearch-context-tags.json
```

The repository `.gitignore` and validator both enforce this boundary.

## Validate and build both packages

Keep the Wiki checkout separate from the full release tree. From the package root:

```text
python DarkOneJSP3/tools/validate_release.py . --wiki ../wiki
python DarkOneJSP3/tools/test_validation.py
python DarkOneJSP3/tools/build_release.py . --wiki ../wiki --output ../release-output
```

The builder requires both trees to pass, then writes the full ZIP, Wiki ZIP and a
JSON report containing archive and per-file SHA-256 hashes. It normalises member
order, timestamps and permissions and checks the actual ZIP members against the
validated source. Use a fresh output directory; existing outputs are not overwritten.
Byte-identical output assumes the same Python/zlib toolchain and input bytes.

`release-inventory.json` is a reviewed path allowlist, not an automatically updated
list of whatever happens to be present. Update it deliberately when adding or
removing release files. The optional FCL is excluded from semantic validation;
packaging only copies and hashes its bytes without changing them.

The mutation tests intentionally damage temporary copies and confirm rejection.
They do not modify the supplied release tree. These automated checks do not replace
live Windows/foobar2000 testing of rendering, resizing, menus and network callbacks.

## Compatibility mirrors

Some files intentionally provide legacy aliases or component-local mirrors. One canonical source is used, and the synchronisation utility plus validator ensure generated or mirrored copies remain consistent where required.

```text
python DarkOneJSP3/tools/sync_mirrors.py
```

Run the synchronisation utility only as part of deliberate source maintenance, then review all generated changes before committing them.

## FCL policy

Routine validation, hardening, hotfixes and tooling must not patch, regenerate or otherwise modify:

```text
DarkOneJSP3/fcl/DarkOneJSP3.fcl
```

The layout map is authoritative. The included FCL is an optional maintainer-exported convenience snapshot containing one `DarkOneJSP3` layout using the scripted Queue Viewer and scripted Quick Search. FCL changes should be deliberate manual exports rather than validator or maintenance-tool output.

## Contribution checklist

Before opening a focused pull request:

1. Keep the change narrowly scoped.
2. Preserve author headers, credits and third-party licence notices.
3. Update documentation and fixed module-version metadata when applicable.
4. Run the validator from the complete package root.
5. Confirm affected panels in a live foobar2000 installation.
6. Include relevant console output and reproduction steps.
7. Do not include runtime bridge files, temporary files, backups or generated caches.

## Source documents

- [Validation report](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/docs/VALIDATION_REPORT.md)
- [Release validator](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/tools/validate_release.py)
- [Mirror synchronisation utility](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/tools/sync_mirrors.py)
- [Issue tracker](https://github.com/Pav-Osmolski/DarkOneJSP3/issues)

## Reader compatibility rebuild verification

The reader compatibility checks cover text-only page theme application and
capture, AllMusic artwork property isolation, and capability replies. Theme
Manager tests cover text-only and mixed reader layouts, stale replies, the
no-response fallback and preservation of the theme draft during filtering.

## Startup theme backing

Startup backing tests use the bundled Revival theme to check the bottom-area
colour and gradient, black readiness/preview curtains, malformed or missing state,
legacy state fallback and absence of file reads in paint callbacks. To check
the startup transition in foobar2000, restart with a non-default theme and
watch the bottom panels for a brief flash of the default grey.

## Icon font compatibility

Automated checks cover Fluent preference, MDL2 fallback, missing fonts, font-probe
exceptions, cached font selection, unchanged icon mappings with Fluent/MDL2,
readable emergency symbols and preservation of text-format control characters.
The five shared icon consumers are checked for use of the selected font.
On Windows 10, check that the icons remain legible without Segoe Fluent Icons.

## Resize regression checks

Simulated drags exercise hidden tools, row reuse and scroll clamping, open
settings edits, flyout animation, cached scrollbar images and colour changes.
A 120-step width-only test checks that the warmed playlist keeps its rows
without new scrollbar graphics or playlist-name lookups. A separate burst
checks the last InfoStack dimensions, merged messages and timer cleanup.
Diagnostics checks cover request matching, stale or malformed responses,
reset and forwarding of existing cadence notifications.

In foobar2000, drag the window edges and corners with artwork, the spectrum
and a large playlist visible. After releasing the mouse, check the last row,
scrollbar and search text. Click each tab to verify that its visible bounds
match its clickable area. Repeat with playlist settings open, then maximise
and restore the window.
