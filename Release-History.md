# Release History

See the [upgrade steps](Installation-and-Upgrading#6-upgrading-and-hotfixes) before replacing files. For a list of published packages, visit [GitHub Releases](https://github.com/Pav-Osmolski/DarkOneJSP3/releases).

[Window resizing](#v141---window-resizing-and-performance-statistics) · [Layout and diagnostics](#v140---layout-diagnostics-and-window-controls) · [JSplitter controllers](#v130---jsplitter-controller-improvements) · [Last.fm image browsing](#v124---smoother-lastfm-image-browsing)

## v1.4.1 - Window resizing and performance statistics

- JS Playlist skips closed settings pages and the playlist flyout during
  resizing. Opening either uses the latest panel dimensions. Open settings
  retain edits and scroll position during a drag.
- Reuse visible playlist items, header buttons and scrollbar graphics. Keep
  the current scroll position within the new bounds as the viewport changes.
- Avoid repeated scroll restoration in Smooth Playlist Manager, redundant
  artwork layouts and bottom-area messages, and repeated font measurements
  in Quick Search and Display.
- Keep panel placement and tab hit targets current during a drag. Combine
  secondary InfoStack updates and use the latest width when the drag ends.
- Add per-child move timings and JS Playlist resize counters to
  **TOOLS > Diagnostics > Performance statistics**.
- The resize fixes span **DarkOneJSP3** and **user-components-x64**. Merge both
  folders when upgrading. The FCL and panel map are unchanged, so you can keep
  your existing layout without re-importing the FCL.
- Requirements remain JSplitter 4.4.8 or later and JScript Panel 3.8.5.

## v1.4.0 - Layout, diagnostics and window controls

- Require JSplitter 4.4.8 or later. JScript Panel 3.8.5 and the layout are unchanged.
- Size the selected InfoStack page before showing it. Avoid unchanged moves,
  visibility calls and width broadcasts. Use the painted tab boundaries for
  clicks and redraw only affected tabs on hover.
- Defer repaints while controllers are hidden. Slow idle recovery
  checks and background queue polling while keeping theme coordination fast.
- Allow an earlier reveal after startup readiness and background painting,
  with the previous timing as a fallback.
- Add TOOLS > Window for fullscreen, maximise, restore and minimise.
- Expand TOOLS > Diagnostics with installation checks, panel and bridge
  status, timing counters, a reset action and a native dialog.

## v1.3.0 - JSplitter controller improvements

- Fixed strict-mode controller loading when no previous unload callback exists
  (Main Columns and ArtSpectrum), preserving runtime and existing cleanup.

- Target JSplitter 4.2.1, with feature-detected fallbacks for the new APIs.
- Added TOOLS > Diagnostics with per-controller session timings, memory snapshots,
  available system information and the effective high-resolution timer setting.
  Reports cover JSplitter controllers; they do not profile JScript Panel 3 samples.
- Use BroadcastChannel for routine main-area width updates, with NotifyOthers
  fallback. Startup readiness, theme commits and command/query traffic retain
  their synchronous ordering. Unloading closes the channel.
- InfoStack painting skips tabs outside the update rectangle and restricts the
  background fill to the affected area; older paint callbacks retain full drawing.
- JSplitter colour pickers now use their owning panel window handle.

## v1.2.4 - Smoother Last.fm image browsing

- Clarified that InfoStack panels 02 and 04 support either the text-only or
  combined image scripts; updated setup, migration and troubleshooting guidance.

- Mouse-wheel image selection now restarts the slideshow interval after the
  selected image is ready, so it remains visible for a full cycle duration.

- Improved Last.fm image browsing with an 80 ms scroll debounce, a three-image
  cache (up to 64 MiB of estimated bitmap pixels), display copies capped at 2048
  pixels on the longest side, and blurred backgrounds prepared from copies no
  larger than 256 pixels. Original image files remain unchanged.
- Folder refreshes preserve the selected image. Excluded files no longer cause
  repeated refreshes every three seconds. Cache signature inspection is spread
  across timer callbacks; images are decoded on use instead of decoding the whole
  folder up front. Download validation reuses prepared display bitmaps.
- Artist changes and panel unload cancel deferred work and release cached images.

## v1.2.3 - Last.fm request identity and image validation

- Last.fm images are checked with the image decoder and their file signatures.
  Mislabelled cached/downloaded GIF, JPEG, PNG, WebP, BMP and TIFF images receive
  the correct extension without overwriting existing files. Corrected files are
  recognised on later downloads. GIFs display as a static frame in the panel.

- Last.fm Bio variants now share Album Notes HTML request identity profiles for
  extra-info and image requests. Browser-verification pages preserve cached data
  and stop automatic image retries; manual retries remain available.

## v1.2.2 - Startup appearance and icon compatibility

- Startup reveal now paints the saved bottom-area background, gradient and depth
  behind the hidden controls, avoiding a fixed Default-grey strip with custom themes.
- Icon rendering now prefers Segoe Fluent Icons and falls back automatically to
  Segoe MDL2 Assets when Fluent is unavailable. This covers reader scroll arrows,
  playlist/filter icons, rating stars and shared sample controls.
- If neither icon font is available, basic text symbols replace private-use
  glyphs so controls remain readable. Font selection is cached per panel.
- Existing users can merge the updated files and restart foobar2000. No FCL
  re-import or manual font installation is required for the MDL2 fallback.

## v1.2.1 - Information-page theme refresh

- Added Theme Manager support to both legacy AllMusic entries, retaining the
  text entry's Album Notes provider behaviour and the artwork entry's AllMusic provider.
- Text-only Album Notes and Last.fm Bio apply and capture page appearance without
  writing image settings. AllMusic artwork uses the shared appearance and live refresh helpers.
- Theme Manager filters reader artwork controls using current capability replies;
  mixed text/image layouts retain applicable controls and saved values are preserved.
- Removed release-specific availability wording from the Theme Manager guide.

- Album Notes + Album Art, Properties, Last.fm Artist Info + User Info,
  Queue Viewer and Last.fm Bio + Images now refresh supported theme settings
  without reloading their panels. Shared imports also support saved wrappers.
- Refresh cached page colours and selection colours directly. Reload wallpaper
  only when its mode, path or blur changes. Resize combined artwork layouts
  only for visibility or ratio changes; refresh artwork only when its required
  resources change. Colour-only updates preserve content and scroll state.
- Preserve reload recovery for failed or unsupported in-place refreshes.
- Added executed regression coverage for all five roles, combined artwork,
  repeated Apply, wallpaper reuse, preserved state and both dispatch paths.
- Theme engine is **0.2.8**, sample reset bridge **0.2.6**, and validator
  **0.11.25**. Native playback verification remains outstanding.


## v1.2.0 — Theme Manager

- Finalised release documentation, removed obsolete development-status labels
  and corrected the remaining bundled-FCL setup instructions. Added a shared
  release-documentation status check; validator is **0.11.24**.

- Included the latest maintainer-exported FCL with Theme Manager and the final
  Default and DarkOne v4 Revival presets. Existing layouts can be upgraded
  manually without importing the replacement layout.

- Added editable theme author and description under Manager, with cancellation
  and length guards. Included the updated Default and DarkOne v4 Revival
  presets. Theme Manager is **0.1.15**; validator is **0.11.23**.

- Fixed disappearing JS Playlist settings tabs after live Theme Apply. Tab
  buttons now rebuild with their replacement image, retaining the selected
  page, page scroll and unfinished text edits. Added executed regression
  coverage for repeated Apply, tab selection and resize. JS Playlist is
  **0.6.9**; release validator is **0.11.22**.

- Improved Apply during playback by refreshing JS Playlist, Playlist Manager,
  Main Columns and Art/Spectrum without native reload. Colour-only updates
  preserve playlist position and unchanged wallpaper. Added opt-in Apply
  timing and skipped redundant property writes. Native pause reduction remains
  subject to recording-based confirmation.

- Final release review fixed an in-flight Apply/draft-edit race, blocked Capture
  during Apply, handled capture timer failures and preserved reset/delete error
  statuses. Theme Manager is 0.1.14.

- JS Playlist scrolling dialogs preserve unchanged values, reject blank and
  non-finite input, and retain Automatic (0) free-scroll distance on OK.
  Its smoothness path already updated in place without reloading.

- Smooth Playlist Manager smoothness and wheel row-step dialogs update live
  without reloading. Repeated OK is a no-op; cancelled, blank or invalid input
  leaves preferences unchanged. Regression tests preserve non-Compact row
  spacing and disabled alternate-row shading through repeated changes.

- Consolidated each bottom panel's theme/background commit into one timer and
  deferred wider theme delivery until the four JScript bottom panels and the
  Bottom Controls backing acknowledge their paint callbacks. This reduces
  contention from other panels reloading during the bottom update.
- Fixed identical rapid Apply requests discarding pending cache refreshes.
  Superseding requests retain dirty property names; stale paint receipts cannot
  release a newer request. Failed acknowledgement writes retain the request for
  retry instead of starting an unacknowledged apply.
- Removed duplicate repaint requests and redundant Display colour refreshes.
  Background-only changes no longer rebuild button geometry or the volume knob.
  Quick Search uses the commit's parent background and retains its user state.
  Display/Waveform theme background changes also refresh without native reload.
- Added bounded recovery for missing paint receipts and failed timers, plus
  opt-in `DARKONEJSP3.THEME.DEBUG.TIMING` console traces for preparation, commit
  and paint callback. Timing is disabled by default.
- Extended existing regression suites for identical supersession, dirty-name
  preservation, commit/watchdog ownership, mismatched revisions, failed
  acknowledgement writes and request-bound paint completion. Updated obsolete
  validation contracts and excluded new runtime receipt files from releases.
- The seven-Apply recording of the preceding build still showed child-panel
  spreads up to 50 ms and exposed backing delays around 217–283 ms. These changes
  target those paths; perfect native frame synchronisation is not yet verified.
  Paint receipts confirm script callbacks, not Windows compositor presentation.
- Fixed theme Apply changing the resolved Theme entry to unavailable in the
  persisted InfoStack menu snapshot. InfoStack appearance now refreshes in
  place without resetting structural optional-child state.
- Replaced segmented bottom-colour updates with the existing revisioned 50 ms
  commit used by TOOLS. Every JScript and JSplitter bottom surface stages the
  same state and repaints at one absolute boundary; the wider theme notification
  is delayed to that boundary rather than revealing the new colour early.
- Separated Quick Search and InfoStack automatic font scales during Apply and
  Capture current. Quick Search now exposes dedicated fixed-size and automatic
  base-scale fields, while InfoStack labels explicitly refer to the tab strip.
- Fixed saved themes leaving the bottom area split between the new colour and
  the previous custom colour, with TOOLS still checked as Custom. Apply now
  publishes canonical bottom-area state before panel reloads and cancels its
  command if that required state cannot be written.
- Fixed Capture current rejecting every JS Playlist value when the optional
  wallpaper path was empty. Rating and the other dedicated playlist colours now
  pass strict response validation, and Reset default can clear an existing
  wallpaper path.
- Fixed Playlist Manager `Overflow` errors when opening its custom Text,
  Background or Selected background picker after applying a theme. Playlist
  Manager and JS Playlist now route every custom-colour command through the
  signed JScript Panel native-picker adapter.
- Added independent JS Playlist and Playlist Manager colour types and custom
  colours to the Theme Manager. Custom, Dynamic and Off are stored as readable
  JSON values and map to deterministic, mutually exclusive panel switches.
- Added dedicated Quick Search text, background and border custom colours.
  Playlist and Quick Search settings no longer collide with shared palette
  fields during Capture current; older development JSON retains compatibility fallbacks.
- Fixed **Capture current** for JSplitter-owned settings by adding a bounded
  file-backed query/response bridge through Bottom Controls. Hidden Theme-tab
  state is now read from its saved visibility property and can no longer be
  inferred from Theme Manager availability.
- Restricted captured responses to each role's exact mapped theme paths and
  normalised value rules. Requests and responses are size-limited, expire after
  five seconds, retain the first response per role, clean up only their own
  runtime files and report missing core JSplitter responders instead of silently
  preserving a potentially stale draft value.
- Added **Capture current**, which reads live DarkOneJSP3-owned appearance
  settings from available panels into the unsaved draft without applying or
  saving it automatically.
- Added reverse mappings for project and enhanced-sample roles, including
  readable colour conversion and recovery of properties omitted from manually
  trimmed JSON themes.
- Detects divergent values for shared theme fields and leaves those fields
  unchanged, avoiding nondeterministic last-response-wins behaviour.
- Clipped scrolled Theme Manager rows and hit targets below the fixed category
  description, eliminating header overlap.
- Preserved a remembered Theme selection until optional-child discovery
  completes, then restored Theme as both the visible and internal active page.
- Made `available` authoritative in both InfoStack menus: unresolved Theme is
  omitted, resolved Theme is configured like other pages, and `visible`
  continues to control only its horizontal tab.
- Added a short-lived presence beacon alongside the notification handshake for
  deterministic bounded discovery without blind probes in six-child layouts.
- Replaced the raw Theme Manager roundness number with **Button roundness (%)**
  and the same Automatic/preset/custom menu used by TOOLS. Automatic no longer
  exposes its internal `-1` sentinel, and existing JSON themes remain valid.
- Matched Theme Manager button outlines to their rounded fills and replaced the
  colour-row's conflicting fixed/percentage positions with one scaled layout.
  Hexadecimal values now remain cleanly to the left of right-anchored preview
  swatches throughout the 50–200% Manager scale range.
- Fixed false missing-panel reports when `DOJSP3.ThemeManager` exists but its
  cross-component availability notification is missed or arrives during child
  initialisation. Resolution now receives bounded deferred retries and explicit
  Theme access performs one guarded recovery lookup.
- Kept TOOLS as the explicit missing-child recovery route. Restore Defaults now
  retains the shortened **Theme** label.
- Made Save as transactional, made the Apply notification a best-effort fast
  path after reliable command persistence, refreshed Manager scaling after
  external theme applies and corrected scaled theme-list positioning.
- Renamed the seventh InfoStack page label to **Theme**, added it to the
  optional INFOSTACK-button menu and separated direct page access from visual
  tab visibility. A hidden Theme tab remains accessible through TOOLS and
  INFOSTACK without its preference being changed.
- Added a sixth **Manager** category with fixed font-size and automatic
  base-scale controls that resize typography and interface geometry together.
- Removed an action-ID collision between Theme selection and the InfoStack
  side-divider custom-colour editor.
- Guarded every JScript-panel theme callback so a missing or stale optional
  theme engine cannot stop Control Left, Control Right, Display, Quick Search
  or Queue Viewer.
- Added notification-based optional-child discovery. The stock six-child
  InfoStack no longer probes, draws or waits for a missing Theme Manager, and
  any other missing child is logged once while the remaining UI starts in a
  usable degraded state.
- Added optional `DOJSP3.ThemeManager` as a seventh InfoStack page, opened from
  **TOOLS > Theme Manager**.
- Added a responsive dark interface for JSON load/apply/save, Save as, rename,
  delete and protected reset through `themes\Default.json`.
- Added strict format validation, allow-listed cross-panel property mappings,
  safe numeric clamping and an expiring, deduplicated JScript Panel-to-JSplitter
  command bridge.
- The updated bundled FCL includes Theme Manager; older layouts can add the
  optional child manually.
- Expanded behavioural regression coverage from 36 to 41 suites.

## v1.1.3 — Markdown documentation and release hardening

- Rebalanced **DOJSP3.Waveform** vertically inside **DOJSP3.DisplayStack**. Waveform Minibar uses roughly the upper two-thirds of its child surface for visible waveform content, so the host now uses a proportional quarter-of-lower-region inset instead of the legacy fixed 20 px spacer. This produces matching apparent breathing room above and below and scales naturally with the bottom-area height.
- Converted the complete maintained `DarkOneJSP3/docs` set from legacy `.txt` files to native Markdown (`.md`). Existing underline-style headings were normalised to ATX Markdown headings for consistent GitHub and editor rendering.
- Updated repository links, documentation cross-references, layout-manifest metadata and validator expectations to use the new Markdown filenames. No maintained `.txt` documentation remains under `DarkOneJSP3/docs`.
- Corrected whitespace-sensitive structures exposed by GitHub rendering after the conversion. Layout trees, script/controller assignments, folder maps, profile paths, persistent-property groups and other fixed-width examples now use explicit fenced `text` blocks rather than TXT-era spacing.
- Made `INSTALLATION.md`, `CONFIGURATION_GUIDE.md` and `TROUBLESHOOTING.md` Contents entries clickable against their matching GitHub heading anchors. The Installation and Troubleshooting Wiki pages now include the same high-level navigation.
- Hardened release validation so the canonical Markdown document set is required, retired documentation filenames cannot be reintroduced or referenced by current package material, local file/heading links must resolve, numbered Contents entries must be clickable and fixed-width fenced structures cannot silently collapse back into ordinary paragraphs.
- Added explicit replacement/unload disposal for scroll-fade images while retaining unchanged-cache reuse and single-render compositing.
- Bounded Last.fm image history to 256 artists and concurrent downloads to 32 artists. HTTP requests expire after 45 seconds and file batches after 120 seconds, including while hidden. Late callbacks cannot complete newer requests; expired file paths remain quarantined until completion, with at most 256 tracked paths.
- Added executed Waveform geometry and fade-lifecycle tests, recursive basic-sample checks, exact manifest contracts, malformed-JSON diagnostics, process deadlines and timer cleanup. Split source contracts by subsystem and added validator mutation tests.
- Added an explicit release inventory, shared full-documentation/Wiki checks and reproducible archive packaging with per-file SHA-256 reports. Corrected component-link formatting, the migration-tree fence and an orphan validation bullet.
- Advanced the release validator to **0.10.52**. The bundled FCL remains byte-for-byte unchanged; the shared enhanced-sample helpers include the lifecycle and download hardening above.

## v1.1.2 — Last.fm diagnostics and scroll-edge text fading

- Forwarded HTTP status and response headers through both Last.fm image entry points. Non-2xx responses are classified before gallery parsing, so Last.fm's observed 136-character **502 Bad Gateway** response is identified as an upstream failure rather than an unrecognised gallery.
- Added bounded HTTP diagnostics with reason, response length, selected non-sensitive content/CDN headers and a sanitised short body preview. Transient transport, 408/425/429 and 5xx failures remain retryable and can honour `Retry-After`; permanent HTTP errors require **Download now**.
- Added a small display-scaled linear alpha fade to scrollable DirectWrite text wherever the matching up/down arrow is visible. Only text fades; the arrow glyphs remain fully opaque, so partially clipped lines no longer end at a hard edge while scrolling.
- Applied the shared treatment to Album Notes and its AllMusic provider, Last.fm Biography, Play Log, Console and Text Reader, including the Last.fm Bio + Images and legacy AllMusic + Album Art overrides. Styled Console colour ranges retain their colours while their existing alpha is multiplied by the fade.
- Fixed high-DPI fade banding exposed when the InfoStack tab strip changes the active page height. The overall fade remains display-scaled, but now uses a native continuous alpha-gradient mask so a partially clipped line stays smooth regardless of page-height alignment. No forced child repaint is required.
- Removed the expensive per-pixel DirectWrite redraw loop from the fade path. The scrolled TextLayout is rendered once into a reusable transparent surface and then composited through a cached one-pixel-wide vertical mask, preventing rapid wheel scrolling in the combined text/artwork panels from monopolising the foobar2000 UI thread.
- Extended release validation for the masked single-render fade path and arrow-visibility binding, including rejection of the old per-band TextLayout loop. Advanced Last.fm Bio + Images to **0.1.12**, Last.fm Bio to **0.1.5**, AllMusic to **0.6.6**, AllMusic + Album Art to **0.6.7**, Album Notes to **0.6.12**, Album Notes + Album Art to **0.6.14**, the legacy AllMusic-slot entry to **0.6.8**, the InfoStack controller to **0.6.34** and the release validator to **0.10.48**.

## v1.1.1 — Album-review and combined-header corrections

- Hardened the AllMusic full-album-page fallback so it accepts only a semantic or recognised editorial-review container. Generic streaming/account prompts, navigation, section labels and footer text can no longer be saved when an album has no review.
- Added conservative removal of page-shell text cached by earlier builds while preserving bare review-endpoint fragments. Console diagnostics now distinguish a genuinely missing review from ignored page chrome.
- Reserved the complete title-line height before the upper scroll control in **Album Notes + Album Art**, **Last.fm Bio + Images** and the legacy **AllMusic + Album Art** composition.
- Made `header_gap = _scale(0)` the visually aligned baseline and accounted separately for the arrow glyph's two-pixel top inset. Positive gap values now add spacing intuitively without requiring a negative default.
- Corrected Last.fm Bio + Images text-region height after reserving the header. Its lower scroll button now stays inside the visible top/bottom layout and the down arrow appears whenever more biography text is available.
- Advanced AllMusic to **0.6.5**, AllMusic + Album Art to **0.6.6**, Album Notes to **0.6.11**, Album Notes + Album Art to **0.6.13**, the legacy AllMusic-slot entry to **0.6.7** and Last.fm Bio + Images through the v1.1.1 combined-header revisions.

## v1.1.0 — Combined information, artwork and waveform integration

- Added **Album Notes + Album Art**, combining the consolidated multi-provider Album Notes panel with current album artwork and left/right or top/bottom ratio controls.
- Modernised **Last.fm Bio + Images** to the current Biography baseline with complete author metadata, reset compatibility, bounded small-panel geometry and deterministic cleanup.
- Added the enhanced **Colours** and **Background Wallpaper** menus to both combined entries. Their displayed artwork is an independent full-panel background layer with enable, blur and Light/Medium/Dark controls; disabling it reveals the selected page colour or generic wallpaper.
- Added **Display images** / **Display album art** commands that collapse the foreground image region completely, plus None, Solid and Sunken foreground borders with default or custom colours. The controls remain accessible from the text region while the image is hidden.
- Made visible Last.fm combined panels request missing playing-artist imagery without depending on one exact playback second. Active requests are de-duplicated, failed or empty results use at most three attempts separated by 30 seconds, and **Download now** remains immediate.
- Refreshed completed artist-image downloads immediately, suspended periodic image work while hidden, and released image-cycle timers, request bookkeeping and normal/blurred Direct2D bitmaps deterministically.
- Added centred Last.fm image acquisition states for downloading, retry/error and confirmed-unavailable results, plus request/result/file/completion diagnostics in the JScript Panel console.
- Added raw-markup recovery for current Last.fm galleries when JScript Panel DOM conversion yields no nodes. Unrecognised verification, consent or truncated responses now remain retryable errors and cannot be misreported as **No images available**.
- Added **Hide if no images available** below Download now. It collapses the region only after a successful empty Last.fm result, keeps temporary failures visible and restores the region during a manual retry. Repeated Download now clicks no longer duplicate an active artist request.
- Expanded **LAYOUT** to four persistent modes with an InfoStack-priority two-column view. The earlier InfoStack/Playlist mode keeps InfoStack at its standard width; the new mode keeps Playlist at its standard right-column width and expands InfoStack into the remainder.
- Kept InfoStack's automatic tab font, padding and tab-area height identical in the expanded layout by supplying its real main-area reference width.
- Fixed Quick Search's Normal and Error **Transparent / inherit parent** backgrounds so they reproduce the exact Bottom-area surface instead of flattening it to one colour. The optional linear gradient now continues through both the complete panel and the input field at the correct parent-space offset.
- Extended the bottom-area geometry message with Quick Search's offset, retained backward parsing and made gradient-only state changes repaint inherited Quick Search surfaces immediately.
- Updated the required component to the public Windows x64 **Waveform Minibar 1.2.69-patched** release and replaced the former foobar2000 component-page reference with the maintained [patched-release page](https://github.com/Pav-Osmolski/foo_wave_minibar_mod-patched/releases).
- Documented all seven playback-rate choices—25, 30, 50, 60, 100, 120 and 144 FPS—the persistent default-on **Enable anti-aliasing** command and the performance trade-off between lower and high-refresh rates.
- Documented immediate event-driven native ancestor repaint handling for pseudo-transparent solid and gradient backgrounds. The normal path requires no DarkOneJSP3-specific plugin communication or polling, with an automatic guarded 100 ms fallback if native subscription setup is unavailable.
- Documented host child clipping and last-completed-composite retention, which prevent unrelated Playlist, Playlist Manager and InfoStack repaints from briefly covering or blanking the waveform.
- Added troubleshooting for stale backgrounds, click-triggered flashes, anti-aliased colour-key fringes and high playback CPU use while preserving the existing JSplitter `SupportPseudoTransparency` host opt-in.
- Expanded required-file, documentation, source-contract, lifecycle and runtime regression coverage for the patched Waveform Minibar contract, combined appearance controls, Last.fm acquisition and raw-gallery recovery, explicit Album Art composition mode, all four main layouts and aligned Quick Search gradient inheritance. Advanced Last.fm Bio + Images to **0.1.7**, Album Notes + Album Art to **0.6.11**, Album Art to **0.1.4**, Main Columns to **0.7.41**, InfoStack to **0.6.33**, Quick Search to **0.1.21**, sample defaults to **0.1.4**, the combined-artwork helper to **0.1.0**, shared bottom-area appearance to **0.3.1** and the release validator to **0.10.38**.

## v1.0.22 — Shared InfoStack background wallpapers

- Ported Playlist Manager's **Background Wallpaper** controls to Biography, Last.fm, Album Notes, Queue and Properties. Each page independently remembers None, Front cover of playing track or Custom image.
- Added **Custom image path...** with absolute-path and foobar2000 profile-relative resolution, plus the existing optional 50-strength **Blur** effect.
- Painted cover-cropped wallpapers below the shared page header at the same 10% opacity used by Playlist Manager, preserving the active fixed or Dynamic page colours beneath the image.
- Refreshed playing-cover wallpapers on playback and artwork changes without reloading them for metadata-only dynamic updates or flashing them off during intermediate track transitions.
- Existing FCL-saved page wrappers gain the controls through the shared page helper without requiring a layout replacement.
- Deferred image loading and blur while an InfoStack page is hidden; only the latest requested wallpaper is generated when that page next becomes visible.
- Added explicit source-image, replacement-bitmap and script-unload disposal, per-page appearance-reset defaults and regression coverage for menu commands, path resolution, blur, geometry, opacity, repainting and resource lifetime.
- Advanced Biography, Last.fm and Properties to **0.1.3**, Album Notes to **0.6.10**, Queue Viewer to **0.8.6**, the shared page-background module to **0.2.0**, sample defaults to **0.1.2** and the release validator to **0.10.31**.

## v1.0.21 — Dynamic information-page colours

- Consolidated Biography, Last.fm, Album Notes, Queue and Properties under a consistent **Colours** menu containing **Enable Dynamic**, **Page background** and **Text**. Each panel instance retains its independent fixed choices.
- Added artwork-derived Dynamic palettes to every participating information page. Playback and artwork changes refresh background/text colours without overwriting the remembered fixed values, which return when Dynamic is disabled.
- Added **Queue Viewer > Colours > Selected background**. Default preserves the previous translucent highlight; Custom uses the chosen opaque fill with automatic contrasting text, while Dynamic follows the artwork selection pair.
- Recognised the project Queue bridge in older FCL-saved Queue wrappers, allowing Selected background to appear after upgrading without replacing the layout or manually reloading the current wrapper.
- Added **Knob indicator colour** to the volume-knob context menu, with remembered Default and Custom modes plus **Set custom colour...**. Default restores the original `#404040` moving indicator without discarding Custom; blue drag and red mute feedback remain independent.
- Made a normal left-click in empty Queue Viewer list space clear the current selection while preserving row, scrollbar and outside-panel click behaviour.
- Corrected a page-background command-ID collision that could route **Set custom colour...** to Transparent instead of opening the picker.
- Hardened Transparent page contrast against the inherited Columns UI colour, removed inactive enhanced-colour submenu allocations from generic panels, reused the resolved Queue selection colour during paint and suppressed transient Dynamic refreshes during intermediate playback stops.
- Added persistent/reset defaults and expanded regression coverage for menu hierarchy, unique commands, Dynamic restoration, Queue selection painting and mouse geometry, older wrapper detection, volume-indicator persistence and the new hardening contracts. The behavioural harness remains at **33 isolated suites**.
- Advanced Control Right to **3.0.39**, Queue Viewer to **0.8.5**, Album Notes to **0.6.9**, the page-colour helper to **0.1.7**, sample defaults to **0.1.1** and the release validator to **0.10.30**.

## v1.0.20 — Configurable Quick Search border colour

- Added **Appearance > Colours > Border** to the scripted Quick Search, with Default and Custom choices plus the native colour picker.
- Replaced the three flat Frame commands with a dedicated **None**, **Enabled** and **Sunken** submenu.
- Removed the compulsory parent-JSplitter grey frame and expanded the Quick Search child into the existing complete slot. Frame None is now genuinely borderless, while permanent two-pixel content insets keep the icon, text and status badge in the same positions for every frame choice.
- Enabled paints an exact two-pixel in-place ring using the selected Border colour. Sunken uses the selected outer colour and a darker derived inner shade.
- Preserved the former Enabled and Sunken shades in Default mode. Custom mode applies the chosen colour to Enabled and derives the darker Sunken inner shade from it.
- Replaced centred outline strokes with integer-aligned filled edge strips, avoiding antialiasing and overlapping corner pixels.
- Included the setting in persistent properties and appearance/complete resets, with coordinate-level regression coverage for borderless painting, exact Enabled/Sunken edges and corners, default compatibility, custom-colour persistence, unchanged content geometry and removal of the parent-owned frame.
- Advanced Quick Search to **0.1.20** and the release validator to **0.10.26**.

## v1.0.19 — Queue-aware skip-to-track playback

- Added **Skip to this track** to the scripted Queue Viewer context menu and made it the default double-click action inside DarkOneJSP3.
- Removed only queued entries before the chosen position, then used foobar2000's normal Next action to consume the target while preserving every later queued entry in order.
- Kept **Play source item now** as a separate direct source-play command because that native action may clear the playback queue.
- Supported both playlist-backed and detached queue entries. The standalone read-only sample retains its original source-focus double-click behaviour outside DarkOneJSP3.
- Added generation validation and complete queue rollback if playback advance fails after preceding entries have been removed.
- Expanded regression coverage for context-menu and double-click dispatch, exact queue-position serialisation, tail preservation, detached targets, stale-generation rejection and failed-advance restoration.
- Advanced Queue Viewer to **0.8.2**, the root controller to **0.7.40**, the direct queue bridge to **0.2.5** and the release validator to **0.10.23**.
- Updated the developed-and-tested JSplitter target to **4.1.14**.

## v1.0.18 — Third main layout and bottom-area appearance

- Expanded the optional **LAYOUT** button to cycle through three persistent main views: `InfoStack | ArtSpectrum | Playlist`, `ArtSpectrum | Playlist` and the new `InfoStack | Playlist` layout.
- Added **TOOLS > Appearance > Bottom area depth** with **Flat** and **Soft** choices. Soft paints an in-place four-row edge—`#000000`, `#0F0F0F`, then two rows derived 20% brighter from the selected background—without moving or resizing the panels.
- Added the optional **Background linear gradient**, which begins with the selected Bottom area background and ends 30% less bright across the three bottom columns. Nested JScript and JSplitter surfaces share the owning column's gradient coordinates so the effect remains continuous.
- Added the default-on **Bottom side dividers** toggle. Disabling it hides both lower divider strips while preserving their selected colour for later restoration.
- Kept depth, gradient and divider visibility independent: Flat/Soft works with either a solid or gradient background, and hiding the lower dividers does not alter their colour or the upper Album Art/Spectrum dividers.
- Replaced the unpublished bottom-area protocol with revisioned v5 state and commit payloads. Public v1 state from v1.0.17 migrates directly to v5 with gradient off, side dividers on and Flat depth; unpublished v2-v4 state and v1-v4 transient commits are rejected.
- Retired the former source-tree state file after successful migration so stale settings cannot later reappear.
- Hardened persistence failures with up to eight bounded JScript retries and an owner-side hold/repair path. Applied state no longer flashes backwards while canonical persistence is stale, and only a provably newer revision may supersede it.
- Consolidated Bottom Controls runtime-file work into one ordered scheduler: active commits at 25 ms, Quick Search and View commands at 100 ms, and canonical-state/reset fallbacks at 500 ms. Together with a 50 ms root queue poll and absent-file guards, nominal idle bridge file operations fall from roughly 122 to 84 per second.
- Added transactional playback-queue reorder recovery. Reconstruction failures attempt a full rollback, rollback failures are reported separately, and the authoritative final queue—including a partial queue—is always published.
- Removed invalid, expired, empty and obsolete Queue, bottom-area, reset, Quick Search and View commands after one observation. Obsolete blank-file acknowledgement fallbacks were removed for the supported JSplitter 4.1.12 runtime.
- Reduced Bottom Controls paint-time property access from as many as 28 reads to one seven-field snapshot. JScript gradient brushes and coalesced JSplitter gradient rows are cached until colour or geometry changes.
- Preserved the exact Soft-depth edge in the centre Display/Waveform host during extreme short-height resizing without changing geometry.
- Made reset peers apply bottom-area defaults locally while only the initiator publishes one coordinated commit.
- Corrected the Smooth Playlist Manager input-box `launch_timer` cleanup typo and tightened commit identifier/apply-time validation.
- Expanded static and runtime regression coverage for three-mode layout geometry, gradient derivation and continuity, exact Soft-edge painting, menu state, revisioned persistence and repair, reset behaviour, public state migration, command retirement, paint caching, queue rollback and authoritative state publication. The behavioural harness now runs 32 isolated suites.
- Corrected the swapped Display/Control Right version labels in the layout manifest and added automatic source-header verification for every manifest panel that declares a version.
- Advanced Control Left to **3.0.32**, Control Right to **3.0.37**, Display to **3.0.36**, the root controller to **0.7.39**, JSplitter protocols and shared bottom-area appearance to **0.3.0**, the direct queue bridge to **0.2.4** and the release validator to **0.10.22**.

## v1.0.17 — Enhanced Spectrum Analyser reference preferences

- Added the maintainer's complete **Enhanced Spectrum Analyser** reference setup to both installation guides, including the Peak gradient, RMS and Peak Max behaviour, background, overlay, tilt, refresh, FFT and averaging values.
- Clarified that colour swatches assigned only to disabled lines and overlays do not affect the reference display.
- Added permanent validation for the package installation guidance and advanced the release validator to **0.10.15**.

## v1.0.16 — TOOLS Startup and Utilities consolidation

- Moved **Startup** from both InfoStack menu surfaces into **TOOLS**, immediately below **High-DPI / scaling**. `DOJSP3.Root` remains the sole property owner and now exchanges dedicated menu state and selected actions through the established view-command bridge.
- Preserved the InfoStack startup-readiness handshake while removing obsolete Startup configuration state, menu construction and relay code from InfoStack.
- Added a bottom-positioned **Utilities** submenu containing renderer status, the three folder shortcuts, panel properties, script configuration and panel reload commands.
- Advanced Control Left to **3.0.30**, Control Right to **3.0.35**, InfoStack to **0.6.32**, the root startup controller to **0.7.38**, DarkOne Tools, the InfoStack bridge helper and the view bridge to **0.2.0**, and the release validator to **0.10.14**.

## v1.0.15 — Release validation and manifest streamlining

- Reduced the layout manifest to durable release contracts rather than duplicating validator implementation details and test-presence flags.
- Split static validation into focused package, manifest, documentation, source-contract and performance modules behind a small orchestrator, with immutable source reads cached across them.
- Extracted all 31 behavioural JavaScript suites into five grouped modules and a shared harness providing isolated VM contexts, named failures and bounded timeouts.
- Reduced validation to two Node processes by batching syntax and behavioural execution separately. Removed dead code, duplicate import resolution, redundant wrapper-only parsing and nine Python compilation subprocesses while retaining the complete regression suite and release safeguards.
- Advanced the release validator to **0.10.13**.

## v1.0.14 — TOOLS launcher and shared button appearance consolidation

- Added the optional `DarkOneJSP3/Tools/Menu` command, normally labelled **TOOLS**. The popup is owned locally by the invoking left or right JScript control panel and opens beneath the clicked button.
- Made TOOLS the sole DarkOne Tools launcher. Removed duplicate entries from both control-panel context menus and the centre Display context menu; control-panel right-click menus now retain only their panel-specific **Optional buttons**.
- Moved shared **Button style**, **Button depth** and **Button roundness** controls into a top-level **Buttons** submenu immediately after **Appearance**, preserving saved property values and synchronising both control panels.
- Renamed the five style choices without changing stored values: **Standard**, **Thick**, **Round**, **Round (Alt)** and **Round (Alt + Narrow)**.
- Centralised style/depth normalisation and hardened native popup cleanup for partial construction failures in the optional, Display and DarkOne Tools menu paths.
- Consolidated the bundled FCL to one **DarkOneJSP3** layout using the scripted Queue Viewer and scripted JScript Panel 3 Quick Search panels.
- Removed superseded external queue/search requirements and aligned the README, package guides, Wiki, manifest and validation policy with the integrated scripted implementations.
- Added validation that rejects obsolete dependency, alternate-layout and component-reference drift throughout current distributed text, source and metadata files while preserving historical release and migration-reference material verbatim.
- Expanded static and runtime coverage for local ownership, sole-launcher rules, hierarchy/order, unique IDs, shared-setting batches, malformed saved values and cleanup. Advanced the left control panel to **3.0.29**, right control panel and Display to **3.0.34**, optional-button menu integration to **0.1.2** and the release validator to **0.10.11**.

## v1.0.13 — Second-pass hardening and source-history cleanup

- Removed the obsolete notification-triggered `infostack-menu` popup fallback, so legacy/manual view-command payloads can no longer recreate the cross-panel popup-dismissal path fixed in v1.0.12. Button-opened popups remain locally owned and only selected `infostack-action:<id>` commands cross the bridge.
- Made the runtime InfoStack menu-state snapshot change-driven so unchanged resizes, cancelled menus and already-published action paths do not rewrite the state file redundantly.
- Hoisted immutable INFOSTACK colour-menu descriptors out of popup construction and removed unused InfoStack/root protocol aliases without changing menu IDs, saved properties or LAYOUT/SPECTRUM behaviour.
- Normalised DarkOne-owned JSplitter source histories to explicit newest-first ordering while preserving upstream enhanced-sample provenance comments.
- Expanded hardening coverage for local popup ownership, ignored legacy popup commands, snapshot write coalescing and version-history ordering; InfoStack is now 0.6.31, the InfoStack bridge helper 0.1.2 and the release validator 0.10.9.

## v1.0.12 — InfoStack optional-button popup ownership fix

- Fixed the optional **INFOSTACK** button causing brief Waveform Minibar flicker and Enhanced Spectrum Analyser pauses when its popup/submenus were dismissed.
- The button-opened InfoStack popup is now owned locally by the invoking JScript Panel control panel, matching the existing hamburger/OPEN/PB. ORDER menu ownership model; only the selected action is forwarded to InfoStack after the popup closes.
- Added a runtime-only InfoStack menu-state snapshot so the local popup retains current page labels, visibility/check states, colour modes and Startup values without opening a cross-panel modal menu.
- Kept the normal InfoStack tab-strip right-click menu unchanged and retained backward compatibility with legacy InfoStack menu bridge payloads and existing LAYOUT/SPECTRUM commands.
- Added regression coverage for local popup ownership, state serialisation and selected-action transport; InfoStack is now 0.6.30, the view bridge 0.1.2 and the release validator 0.10.8.

## v1.0.11 — InfoStack navigation button and optional tab strip

- Added `DarkOneJSP3/InfoStack/Menu` for an optional **INFOSTACK** control button that opens the shared InfoStack navigation/configuration menu aligned with the clicked button.
- Moved the six page choices directly to the top level and grouped configuration under **Tab settings**, **Appearance** and **Startup**.
- Added persistent **Show tab strip** control; when hidden, the active page fills the InfoStack host and the configured tab-area height is preserved for restoration. Appearance reset restores the strip.
- Extended the existing v1 view-command bridge with an optional normalised horizontal anchor while retaining compatibility with existing LAYOUT/SPECTRUM payloads.
- Added regression coverage for menu structure, hidden-strip layout, reset behaviour, command detection and anchor propagation; InfoStack is now 0.6.29, the view bridge 0.1.1 and the release validator 0.10.7.

## v1.0.10 — JS Playlist fractional viewport culling fix

- Fixed JS Playlist demand-driven row culling at fractional free/smooth-scroll offsets, which could leave a visible blank strip at the bottom of the playlist at particular panel heights.
- The loader now instantiates the additional bottom row only when it actually intersects the viewport, without changing full-row scrollbar or paging semantics.
- Added permanent regression coverage for fractional viewport boundaries and advanced JS Playlist to 0.6.4.

## v1.0.9 — JScript Panel 3 API and resource hardening

- Audited the DarkOneJSP3 JScript Panel 3 scripts against the supplied JSP3 3.8.5 documentation/API reference and added permanent host/API guards to the release validator.
- Hardened JS Playlist native resource lifetime: regenerated top-bar, header, scrollbar, playlist-manager and settings images dispose their previous `IJSImage` resources before replacement, with current UI images released on unload.
- Explicitly disposed temporary playlist/selection `IMetadbHandleList` objects used by JS Playlist drag/drop, selection-count and duration paths.
- Removed unreliable `typeof == function` checks around JSP3 native `Find()`, `GetItem()` and `Dispose()` methods; selective render-cache invalidation now calls native methods directly under exception handling and disposes temporary handles.
- Applied the same image-replacement cleanup to the shared Smooth scrollbar, corrected the DirectWrite Fonts sample to use `on_font_changed()`, and hardened Quick Search/optional-menu disposal.
- Added static guards for legacy `fb.GetQueryItems()`, JSplitter/SMP-only `plman.PlaylistItemCount()`, JSP3 `FillSolidRect()` use, invalid font callbacks, chained temporary playlist lists and native wrapper method-type checks.
- Advanced JS Playlist to **v0.6.3**, Smooth Playlist Manager to **v0.5.7**, Quick Search to **v0.1.17**, performance helpers to **v0.1.5**, playlist render cache to **v0.1.1** and the release validator to **v0.10.5**.

## v1.0.8 — Waveform Minibar pseudo-transparency integration

- Enabled JSplitter `SupportPseudoTransparency` for the native `DOJSP3.Waveform` child so Waveform Minibar's **Transparent background** option reveals the resolved `DOJSP3.DisplayStack` backing instead of falling back to black.
- Preserved the existing Waveform host background modes and synchronised Bottom-area colour updates; pseudo-transparency affects only the native child backing and does not replace Waveform Minibar's component-owned waveform colours.
- Added installation guidance for Waveform Minibar preferences that are not restored by the bundled FCL, including the reference DarkOneJSP3 custom colours, transparent background, border and playback-blanking settings.
- Replaced obsolete configuration/troubleshooting advice that recommended disabling native transparency and manually matching background swatches.
- Added regression coverage for the Waveform pseudo-transparency host opt-in and advanced the release validator to **v0.10.4**.

## v1.0.7 — Synchronised Bottom-area colour commits

- Reworked Bottom area background and side-divider changes into one coordinated visual commit so participating JSP3 and JSplitter surfaces switch together rather than exposing a staggered update.
- Added a shared 50 ms apply target and short-lived `js_data\darkonejsp3.bottom-area-command.txt` marker; Bottom Controls uses a lightweight 25 ms existence check for active commits while the 100 ms canonical state path remains the startup/recovery fallback.
- Hardened fallback ordering so canonical state cannot repaint early while a commit is pending, and rapid successive selections supersede older pending commits without flashing intermediate colours.
- Extended the coordinated apply path to inherited Quick Search backgrounds and Automatic Display/Waveform backing.
- Added package-hygiene and regression coverage for coordinated timing, rapid supersession, inherited consumers and fallback behaviour.
- Advanced Quick Search to **v0.1.16**, Bottom area appearance to **v0.2.14**, the shared JSplitter protocol module to **v0.2.2** and the release validator to **v0.10.3**.

## v1.0.6 — Layout/Spectrum controls and shared Quick Search backgrounds

- Added persistent internal **LAYOUT** (`DarkOneJSP3/Layout/Toggle`) and **SPECTRUM** (`DarkOneJSP3/Visualiser/Toggle`) optional-button commands.
- Added standard and alternate upper layouts. Alternate hides InfoStack, moves ArtSpectrum left and expands Playlist; when Spectrum is also hidden, ArtSpectrum can use a full-height square-leading width for 1:1 Album Art.
- Corrected view transitions to apply final geometry synchronously without the transient Album Art edge flash seen in test builds.
- Standard layout retains both upper side dividers with or without Spectrum; alternate layout draws only the right ArtSpectrum divider.
- Added Album Art **Panel sizing**: **Fit square inside panel** or **Fill panel height (crop sides)**.
- Advanced Quick Search to **v0.1.15** and standardised Normal/Error backgrounds on the shared DarkOneJSP3 palette, including **Transparent / inherit parent** and live Bottom-area colour inheritance; Error retains its dark-red Default.
- Hardened the view-command bridge so malformed or expired command files are acknowledged instead of being reread indefinitely.
- Expanded runtime/static regression coverage for view geometry, divider state, synchronous transitions, Album Art square sizing, Quick Search background inheritance and view-command cleanup.
- Advanced Album Art - Enhanced to **v0.1.2**, Main Columns to **v0.7.38** and the release validator to **v0.10.2**.

## v1.0.5 — Scripted Quick Search and release hardening

### Quick Search v0.1.14

- Added the recommended JScript Panel 3 Quick Search implementation, with JSplitter used only for parent-owned responsive width/height geometry.
- Added Media library, Current playlist, inline Current playlist and All playlists sources; Match all/any, Exact, Prefix and Extended modes; Autosearch, autocomplete, history, favourites, custom tags and JS Playlist **Search for same** integration.
- Added persistent Standard results, New playlist and New autoplaylist modes. Standard results can use native playlist locks; the recommended default disables adding, removing, reordering, replacing and renaming while leaving playlist deletion available.
- Added Automatic, 1-line and 2-line responsive heights with 2 lines as default, configurable width, responsive/fixed font sizing, automatic font base scale and resize-safe layout that cannot overlap the controls above.
- Added the scalable built-in search icon and optional transparent `DarkOneJSP3\images\quicksearch.png`; Custom PNG is available only when that fixed file exists, with no file picker or external helper process.
- Added placeholder visibility, optional status indicator, frame modes and configurable normal/error colours using the remembered **Custom colour** / **Set custom colour...** interaction model.
- Corrected variable-height caret and selection rendering, focus-loss ghost carets and cleared-text restoration on blur; hardened auto-Extended state, inline-result invalidation, image disposal/reload and malformed persisted settings.
- Corrected **Append search text to new playlist name** so it affects only New playlist/autoplaylist output. The reusable Standard target now always keeps its exact configured name.
- Corrected valid zero-match Standard searches so the reusable results playlist is cleared and remains locked instead of retaining stale tracks from the previous query.
- Corrected Extended-query and autoplaylist validation paths to use the JSP3 3.x `IMetadbHandleList.GetQueryItems()` API instead of the removed legacy `fb.GetQueryItems()` call.
- Hardened Standard-results lock ownership using persistent playlist GUID plus expected-mask identity, including safe refresh, target changes, allowed renames, deletion and reset without claiming unrelated JScript Panel locks.
- Separated Appearance, Behaviour and complete Quick Search reset scopes so scoped factory resets preserve unrelated settings and user Tag/history/favourite data.
- Added permanent runtime/static regression coverage for Results persistence, Standard lock ownership/refresh, reset scopes, responsive sizing, fixed-path PNG handling and the JS Playlist context bridge.

### Release integration

- Promoted `DOJSP3.QuickSearch` in the documented panel map to JScript Panel 3 using `DarkOneJSP3 - Quick Search.txt`.
- Updated current FCL documentation for the two maintained presets: `DarkOneJSP3` uses the scripted Queue Viewer and scripted Quick Search, while `DarkOneJSP3 Native` uses the native Queue Viewer and Quick Search Toolbar.
- Retained Queue Viewer and Quick Search Toolbar in Requirements because the bundled native preset uses both native components.
- Removed redundant JSP3-owned Quick Search settings from the JSplitter reset registry; the parent retains only the layout geometry it actually owns.
- Added Quick Search runtime bridge files to package-hygiene/`.gitignore` enforcement and advanced JS Playlist - Enhanced to 0.6.2 for conditional **Search for same** integration.
- Advanced the release validator to 0.10.1 and added Quick Search 0.1.14 to build metadata and required-path validation.

## v1.0.4 — Remembered Custom colour selection and picker separation

- Separated selecting the remembered **Custom colour** mode from editing the stored colour through **Set custom colour...**.
- Fixed switching from a fixed preset back to Custom so the remembered colour is reapplied immediately without requiring an RGB/HSL change in the native picker.
- Applied the behaviour consistently to bottom-area colours, Display accent, InfoStack colours, upper side dividers, Display/Waveform host and enhanced standalone JScript Panel page backgrounds.
- Preserved non-destructive cancellation/failure behaviour and added regression coverage for remembered-colour restoration without invoking the picker.
- Refreshed the bundled maintainer-exported FCL and current documentation.

## v1.0.3 — Queue bridge and release hardening

- Acknowledged and removed processed queue command files so the 25 ms JSplitter poll does not repeatedly reread an already-consumed command payload.
- Added bounded retry for failed queue-state publication and made the Queue Viewer wait for the generation acknowledged by an accepted mutation result before consuming bridge state.
- Expanded reorder regression coverage across all four Move variants using mixed playlist-backed and detached entries, including adjacent and non-adjacent multi-selection.
- Restored Queue Viewer to Requirements and documented both the default `DarkOneJSP3` scripted-queue layout and the alternative `DarkOneJSP3 Native Queue` layout included in the bundled FCL.
- Removed redundant timer/font/queue-state parameters and aligned current documentation and validation with the hardened queue bridge.

## v1.0.2 — Queue reorder playlist-source API correction

- Fixed the remaining Move regression that converted playlist-backed queue entries into detached handle-backed entries, causing Queue Viewer title formatting to fall back to filenames and JS Playlist queue-position badges to disappear.
- Corrected the JSplitter root to validate playlist sources with the SMP-derived `plman.PlaylistItemCount()` API; v1.0.1 had incorrectly used the JScript Panel-style `GetPlaylistItemCount()` call, whose caught failure forced the detached fallback path.
- Strengthened validation so the JSplitter runtime mock exposes the real count API and explicitly verifies playlist-backed queue reconstruction uses `AddPlaylistItemToPlaybackQueue()`.

## v1.0.1 — Queue reorder source-association hotfix

- Attempted to fix queue Move operations rebuilding from live playback-queue wrappers after the destructive flush had invalidated their playlist-source fields; the fix remained incomplete because its JSplitter playlist-count guard used the wrong API name.
- Snapshot playlist/item coordinates and handles before the flush, then restore playlist-backed entries with their source association intact and detached entries by handle.
- Intended to preserve Queue Viewer title formatting and JS Playlist queue-position badges after reordering.
- Added regression coverage that invalidates the live wrapper source fields at flush time and verifies the rebuilt queue retains playlist-backed source coordinates.

## v1.0.0 — Writable scripted Queue Viewer milestone

- Promoted the DarkOneJSP3 scripted Queue Viewer to the recommended `DOJSP3.Queue` implementation; the separate native component remains an optional alternative.
- Extended the direct queue bridge into a versioned bidirectional state/command/result protocol owned by `DOJSP3.Root`.
- Added queue-position-safe remove, multi-remove and clear operations plus Move up/down and Move to top/bottom.
- Added Delete-key removal, multi-selection-aware reordering and preservation of duplicate queued occurrences and detached queue handles.
- Bound mutations to the active bridge session and generation so stale commands are rejected rather than applied to a changed queue.
- Kept the standalone Enhanced Sample Library Queue Viewer read-only and independent from the project bridge.
- Expanded validation for the writable producer/consumer path, all mutation operations, stale commands, duplicate entries, detached entries and standalone fallback behaviour.

## v0.9.40 — Direct scripted Queue Viewer bridge

- Added a project-only JSplitter bridge that publishes `plman.GetPlaybackQueueContents()` directly to the scripted Queue Viewer.
- Removed playlist-wide `%queue_indexes%` discovery from normal DarkOneJSP3 queue use while retaining the standalone incremental scanner as an automatic fallback.
- Preserved queue entries whose original playlist source disappears and added protection for queue-callback ordering races.
- Added `%queue_total%` early completion to non-empty standalone fallback scans.

## v0.9.39 — Scripted Queue Viewer scan optimisation

- Added targeted refreshes for queue removals and playback advance instead of repeating complete discovery scans.
- Removed redundant full-playlist handle-list allocation, reduced scheduler yield time and prioritised likely source playlists.
- Published fallback scan results progressively and added safe recovery when playlist topology or cached queue sources change.

## v0.9.38 — Stopped-volume display label fix

- Kept `TIME` / `TIME REMAINING` inactive when volume changes while playback is stopped, so only `VOLUME` receives the temporary highlight.
- Preserved the existing playing-state behaviour and added regression coverage for both time display modes.

## v0.9.37 — Custom colour release hardening

- Consolidated fixed and Custom bottom-area choices through one command dispatcher.
- Protected the complete DarkOne Tools popup lifecycle with `try/finally`, ensuring every native menu object is disposed exactly once after success, cancellation or failure.
- Added strict finite integer and signed/unsigned 32-bit return validation.
- Treated cancellation and unchanged results as non-destructive, preserving the previous mode and colour.
- Added contextual native-picker diagnostics to shared JScript Panel and JSplitter colour helpers.
- Made current control-panel entries import the canonical shared colour helper directly while retaining a validated fallback for older saved entry text.
- Replaced isolated helper tests with an end-to-end runtime test of the real DarkOne Tools hierarchy, command routing, persistence and cleanup.

## v0.9.36 — Signed native colour-picker correction

- Fixed bottom-area Custom colour commands reaching the native picker but failing with `Overflow`.
- Converted opaque ARGB values to signed 32-bit integers only at the native `utils.ColourPicker()` boundary.
- Preserved the established opaque ARGB representation for properties, runtime-state serialisation and rendering.
- Applied the boundary conversion to project helpers, the Enhanced Sample Library mirror and the legacy bottom-area fallback.
- Added validation that deliberately reproduces native overflow behaviour for out-of-range picker arguments.

## v0.9.32–v0.9.35 — Custom colour picker investigation

Superseded test builds used while diagnosing native picker detection, signatures and popup-menu behaviour. The working correction is documented under v0.9.36.

## v0.9.31 — Display startup hotfix and package refresh

- Fixed the Display panel failing during bottom-area appearance initialisation because shared configuration still called the removed `DisplaySystem.resetRenderedImages()` API.
- Removed the obsolete call; the direct-sprite Display now refreshes through `InitColours()` and `setColours()`.
- Added static validation that compares shared `display_system` calls with methods actually exported by `Object_DisplaySystem.js`.
- Updated the repository screenshots from JPEG to WebP and corrected README asset references and repository layout.
- Refreshed the maintainer-exported `DarkOneJSP3.fcl` convenience snapshot.
- Revised the README and static validation checks for the final v0.9.31 package.

## v0.9.30 — Rendering performance and allocation optimisation

- Cached JS Playlist selection and playback state outside the visible-row paint path.
- Reused visible playlist row objects during sequential scrolling and cached column geometry and group-header measurements.
- Reused control buttons and the volume knob during resizing, with font recreation only when effective settings change.
- Replaced mutable Dot Matrix composites with direct source-rectangle draws from cached Direct2D sprite sheets.
- Added cached InfoStack render state and shorter yielding Queue Viewer source scans.
- Removed Playlist Manager `PlaylistCount` reads from paint.
- Deferred Album Art blur generation until requested and added pending-resource cancellation and disposal.

## v0.9.29 — Release hardening and runtime efficiency

- Applied persisted bottom-area colours before the first panel paint.
- Prevented resize callbacks from rereading shared state or querying peers repeatedly.
- Avoided rebuilding JScript buttons and Display caches for divider-only changes.
- Moved waveform blanking into the behaviour-reset scope.
- Kept visible colour synchronisation at 100 ms while checking reset commands every 500 ms.
- Acknowledged processed reset commands instead of rereading stale files indefinitely.
- Removed obsolete JScript polling code.
- Explicitly disposed active Album Art Direct2D bitmaps during unload.

## v0.9.28 — Bottom-area fixed-mode regression correction

- Restored DarkOne grey (`#202020`) across the three bottom JScript panels.
- Added a complete six-mode validation matrix across the JScript panels, Bottom Controls host and Automatic Display/Waveform host.

## v0.9.27 — Uniform bottom-area inherited background

- Resolved **Transparent / inherit parent** to the uniform DarkOne dark grey tone (`#181818`) across all bottom JScript and JSplitter surfaces.
- Updated cached Display rendering to remove mismatched `#202020` rectangles.
- Kept transparent lower dividers revealing the same resolved backing.

## v0.9.26 — Automatic Display/Waveform host background

- Added **Automatic — Bottom area background** and made it the default for new properties and appearance resets.
- Preserved every existing fixed Host background mode and numeric property value.
- Reused the sole Bottom Controls state poller and relayed changes within the JSplitter domain.

## v0.9.25 — Faster bottom-area synchronisation

- Reduced the sole Bottom Controls runtime-state poll interval from 500 ms to 100 ms.
- Retained the single-poller architecture; the three JScript panels do not poll continuously.

## v0.9.24 — Cross-host reset and runtime-state hardening

- Added a short-lived factory-reset command bridge so JScript Panel and JSplitter-owned settings reset together.
- Moved persistent bottom-area state into `js_data` with automatic migration from the older project-folder location.
- Reduced four state-file pollers to one Bottom Controls poller.
- Added write diagnostics and retry handling.
- Removed obsolete cross-component notification plumbing and aligned shared menu mappings.
- Updated the tested JSplitter version to 4.1.12.

## v0.9.23 — Bottom-area state persistence correction

- Corrected the JScript Panel state writer to use the supported two-argument `WriteTextFile` form.
- Fixed bottom-background and divider selections updating the host-owned regions and surviving restart.

## v0.9.22 — File-backed bottom-area synchronisation

- Replaced the unreliable cross-component notification bridge with shared file-backed state.
- Allowed the Bottom Controls host to repaint its full backing, layout gaps and divider strips independently of the JScript Panel notification domain.

## v0.9.21 — Shared bottom-area appearance controls

- Added one shared **Bottom area background** setting for the left control, right control, Display panel and Bottom Controls backing.
- Added one shared **Bottom area side divider colour** setting for both lower divider strips.
- Preserved DarkOne grey and DarkOne dark grey as the respective defaults.

## v0.9.20 — Album Art wheel performance

- Added an 80 ms trailing debounce so rapid wheel input loads only the final artwork selection.
- Preserved immediate keyboard and context-menu selection.
- Cancelled pending work on metadata change and script unload.
- Updated the sample identity to **Album Art — Enhanced v0.1.0**.

## v0.9.19 — Enhanced Sample Library documentation

- Added a dedicated Enhanced Sample Library section to the repository README.
- Documented the standalone architecture, compatibility contract and benefits for other themes.
- Added direct README links to the distributed enhanced-samples guide.

## v0.9.18 — Standalone compatibility hardening

- Fixed factory reset for saved pre-v0.9.17 sample entries through a generated self-contained legacy adapter.
- Rejected malformed reset scopes and unknown roles across standalone, JScript Panel and JSplitter receivers.
- Made current entries load canonical performance and UI-cadence helpers before `helpers.txt`.
- Expanded static and runtime validation for the compatibility refactor.

## v0.9.17 — Standalone enhanced-sample compatibility

- Removed hard DarkOneJSP3 profile-path dependencies from enhanced sample entries.
- Added component-local colour, performance, UI-cadence and reset utilities.
- Preserved saved properties and older entry-script compatibility.
- Added the neutral `JSP3Enhanced.Reset.Properties` protocol while retaining legacy aliases.

## Earlier releases

The repository contains the complete project history:

- [Full changelog](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/docs/CHANGELOG.md)
- [GitHub releases](https://github.com/Pav-Osmolski/DarkOneJSP3/releases)

The GitHub Releases page is the source of truth for the current published package and any releases newer than this history page.
