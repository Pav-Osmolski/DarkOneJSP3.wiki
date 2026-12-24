# Architecture and Repository Structure

Use the [panel map](Layout-and-Panel-Map) to set up the layout. This page explains which part of the project controls each feature and where to look when investigating a problem.

| Feature | Start with | What to check |
| --- | --- | --- |
| Startup and queue actions | `DOJSP3.Root` | Startup timing, queue contents and responses to queue commands |
| Main layout | `DOJSP3.Main` | Which columns are visible and how much space each receives |
| Information pages | `DOJSP3.InfoStack` | Selected page, tab visibility and the optional Theme Manager |
| Album cover and spectrum | `DOJSP3.ArtSpectrum` | How the two panels share the column |
| Lower buttons and search | `DOJSP3.Controls` | Panel positions and messages shared between components |
| Display and waveform | `DOJSP3.DisplayStack` | Waveform visibility, spacing and inherited background |

[Runtime layout](#runtime-architecture) · [Queue communication](#playback-queue-bridge) · [Rendering](#rendering-and-allocation-model) · [Files](#repository-structure)

## Runtime architecture

DarkOneJSP3 replaces the six numbered Panel Stack Splitter instances used by DarkOne2021 with six numbered JSplitter controllers:

```text
Column
└─ DOJSP3.Root
   ├─ DOJSP3.Main
   │  ├─ DOJSP3.InfoStack
   │  ├─ DOJSP3.ArtSpectrum
   │  └─ DOJSP3.Playlist
   └─ DOJSP3.Controls
      ├─ DOJSP3.ControlsLeft
      ├─ DOJSP3.QuickSearch
      ├─ DOJSP3.DisplayStack
      └─ DOJSP3.ControlsRight
```

JSplitter controllers locate child panels by exact `DOJSP3.*` Columns UI custom titles. These titles are runtime identifiers, not decorative labels. Use the complete [Layout and Panel Map](Layout-and-Panel-Map) when creating or repairing the hierarchy.

## Component-host boundary

JScript Panel 3 and JSplitter use separate notification domains. Same-component notifications are used where possible, but they cannot be relied upon to cross between the two hosts.

The shared bottom-area appearance therefore uses a revisioned canonical state
file plus a short-lived coordinated commit marker:

```text
js_data\darkonejsp3.bottom-area-state.txt
js_data\darkonejsp3.bottom-area-command.txt
```

- The three bottom JScript panels read the canonical state once during initialisation.
- Live changes are staged against one shared apply timestamp so JSP3 and JSplitter surfaces repaint together.
- Bottom Controls is the sole cross-host polling owner. One ordered scheduler
  checks active commits every 25 ms, Quick Search and View commands every 100 ms,
  and canonical state plus reset commands every 500 ms. After five quiet
  seconds the recovery state interval rises to 2 s and hidden View and Quick
  Search command checks run every 200 ms. Root checks queue commands every
  50 ms, easing to 200 ms while hidden or minimised and idle.
- It relays the same coordinated commit to Display/Waveform inside the JSplitter domain.
- `DOJSP3.DisplayStack` opts the native `DOJSP3.Waveform` child into JSplitter pseudo-transparency so Waveform Minibar can reveal the resolved host backing.
- Waveform Minibar 1.2.69-patched independently observes native repaint events
  across the host ancestor chain and refreshes its backing immediately. This
  component-side event path needs no DarkOneJSP3-specific message or normal
  polling; a guarded 100 ms fallback is used only if subscription setup fails.
- Rapid successive selections supersede older pending commits instead of flashing intermediate colours.
- The current v5 state revision identifies its originating commit. If a
  canonical write fails, the applied appearance is retained, bounded retries
  repair the file, and only a provably newer revision may supersede it.
- Legacy v1 state migrates directly to v5. The former
  source-tree state file is removed after successful canonical persistence.

Coordinated factory reset uses a second short-lived bridge:

```text
js_data\darkonejsp3.reset-command.txt
```

The Bottom Controls host checks reset commands every 500 ms, validates each
command ID and age, rebroadcasts the reset within the JSplitter domain, then
removes the processed file. Reset peers apply defaults locally and only the
initiator publishes the coordinated bottom-area commit. Runtime bridge files
are user state and are excluded from release archives.

## Playback Queue bridge

The scripted Queue Viewer uses a separate bidirectional bridge owned by the
always-running `DOJSP3.Root` controller:

```text
js_data\darkonejsp3.queue-state.json
js_data\darkonejsp3.queue-command.json
js_data\darkonejsp3.queue-command-result.json
```

JSplitter publishes `plman.GetPlaybackQueueContents()` directly, so the project
Queue Viewer receives only real queue entries rather than discovering them by
scanning every playlist row. The state advertises whether mutation is writable
and which operations are supported.

The JScript Panel writes generation-bound commands for remove, multi-remove,
clear, reorder and skip operations. `DOJSP3.Root` validates the active session
and queue generation before applying them through JSplitter, then republishes
the authoritative queue and acknowledges the command. Stale commands are
rejected rather than applied to a changed queue. Duplicate occurrences are
addressed by queue position.

Queue-aware skip removes only entries before the chosen position and invokes
foobar2000's normal Next action, which consumes the target while preserving the
remaining tail. Before any destructive reconstruction or skip, the bridge
snapshots each entry's playlist source coordinates and handle. Playlist-backed
entries retain their source association, while entries whose original playlist
source has disappeared remain recoverable by handle. If an operation fails,
the bridge attempts a transactional rollback to the original queue and always
publishes the authoritative final state—even if the host also rejects rollback
and leaves a partial queue.

The generic Enhanced Sample Library Queue Viewer does not depend on these files.
Outside DarkOneJSP3 it remains read-only and uses its bounded
`%queue_indexes%` fallback scanner. Runtime bridge files are generated state and
are excluded from release archives.

## Colour representation and native picker boundary

DarkOneJSP3 keeps saved and rendered colours in one opaque ARGB representation.
Native colour-picker methods use host-specific integer conventions, so the
shared colour helper normalises the current value only at the API boundary:

- JScript Panel receives the 32-bit colour as a signed integer.
- Returned signed or unsigned values are accepted only when they are finite,
  whole numbers inside the supported 32-bit range.
- The result is converted back to the established opaque ARGB form before
  properties, runtime state or rendering are updated.
- Cancelling or returning the unchanged value leaves the current mode intact.
- Native picker exceptions are logged with context and do not modify state.

The optional **TOOLS** button owns the DarkOne Tools popup locally in whichever
control panel invokes it; it is the sole launcher, so cross-panel popup ownership
and duplicate context-menu entry points are avoided. Its complete hierarchy is
managed as one lifecycle protected by `try/finally`, ensuring every native popup
object is disposed exactly once after selection, cancellation, partial
construction or failure. Startup is presented there through a dedicated bridge:
the root JSplitter publishes its authoritative state and receives only the
selected set, preview or restore action. Current panel entries import the
canonical shared helper directly; a validated local fallback remains for older
saved entry text.

## Principal migration changes

- Panel Stack Splitter title-format scripts became JavaScript controllers.
- Numeric child indexes became stable `DOJSP3.*` custom-title identifiers.
- PSS global variables became persistent JSplitter or JScript Panel properties.
- `$movepanel` and `$showpanel` operations became `PanelObject.Move` and `PanelObject.Show` calls.
- GDI resources moved to JScript Panel 3 DirectWrite and Direct2D handling.
- ActiveX and WScript dependencies were removed.
- State remains owned by the relevant panel instead of being duplicated in the root controller.
- Compatibility mirrors have canonical sources and are checked by maintenance tooling.
- Composite surfaces explicitly resolve inherited colours where native child-window transparency cannot provide a uniform result.

## Rendering and allocation model

### Reading resize statistics

Open **TOOLS > Diagnostics > Reset performance statistics**, drag an edge and then open **Performance statistics**. A controller’s layout time can include a child’s move time. Adding those numbers together counts some work twice.

A width change can leave every visible playlist row in place. Changing height can add or remove rows. Compare those two actions separately and check the final row after you release the mouse. The [diagnostics guide](Configuration-Guide#controller-diagnostics) explains the counters.

### What the panels reuse

The rendering model reduces recurring native calls, temporary object allocation and Direct2D bitmap churn without changing user-facing layout behaviour:

- JS Playlist caches selection and playback state outside the row paint path, reuses visible row objects during sequential scrolling and retains resolved column geometry until layout inputs change.
- Control panels reuse button and volume-knob objects during resizing instead of reconstructing the complete control system for each size callback.
- Dot Matrix values draw directly from cached Direct2D sprite sheets rather than rebuilding composite bitmaps whenever time, bitrate or track number changes.
- InfoStack caches visible tabs, labels, rectangles and resolved colours until configuration or layout invalidates the model.
- The scripted Queue Viewer enumerates and mutates the queue through the direct JSplitter bridge; the standalone sample retains bounded incremental scanning, early completion for non-empty queues and constant-time visible selection lookup.
- Bottom Controls snapshots its seven appearance properties once per paint;
  JScript gradient brushes and coalesced JSplitter gradient rows are reused until
  colour or geometry changes.
- Album Art creates blurred artwork only when a blur-using layout actually requests it and safely cancels or disposes pending resources.

Shared Display calls are validated against the methods actually exported by `Object_DisplaySystem.js`, preventing stale compatibility calls from surviving refactors.

## Repository structure

```text
assets/                    Repository artwork and screenshots

DarkOneJSP3/
├── docs/                  Documentation, changelog, credits and guides
├── fcl/                   Current maintainer-exported Columns UI layout
├── images/                DarkOne artwork and display/icon sheets
├── jscript/               DarkOne JScript Panel 3 wrappers and modules
├── jsplitter/             JSplitter controllers, loaders and shared helpers
├── reference/             Original DarkOne2021 migration reference
├── shared/                Shared project scripts and reset support
├── themes/                Bundled Theme Manager JSON theme files
├── tools/                 Validator and compatibility-mirror utilities
├── build-info.json        Release metadata
└── darkonejsp3-layout-manifest.json
                           Supported layout and package manifest

user-components-x64/
└── foo_jscript_panel3/
    ├── licenses/          Retained third-party licence notices
    └── samples/           Standalone enhanced sample library
```

## Ownership boundary

The standalone sample implementations and their reusable runtime utilities live inside the JScript Panel component tree. DarkOneJSP3 adds layout coordination, InfoStack integration, project-specific controls and coordinated factory resets on top of the same samples.

The optional INFOSTACK button keeps popup ownership inside its invoking JScript Panel. InfoStack publishes a lightweight runtime-only menu-state snapshot under `js_data`, and the control panel sends only the selected menu action through the established view-command bridge after the popup closes.

Startup configuration is independent of that InfoStack snapshot. `DOJSP3.Root`
publishes a dedicated runtime-only state file for TOOLS and remains the sole
owner of the transition and timing properties. InfoStack retains only its
startup-readiness handshake.

## Further reading

- [Migration from DarkOne2021](Migration-from-DarkOne2021)
- [Enhanced Sample Library](Enhanced-Sample-Library)
- [Validation and Maintenance](Validation-and-Maintenance)
- [Repository source](https://github.com/Pav-Osmolski/DarkOneJSP3)
