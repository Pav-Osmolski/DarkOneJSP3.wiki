# Enhanced Sample Library

For the full theme, follow the [installation guide](Installation-and-Upgrading). To use individual panels in another layout, choose an entry below and install the shared files once per profile.

## Choose a sample

| What you want | Entry in `samples` |
| --- | --- |
| Artist biography | `Last.fm Bio.txt` or `Last.fm Bio + Images.txt` |
| Album notes from multiple sources | `Album Notes.txt` or `Album Notes + Album Art.txt` |
| The legacy text entry or the dedicated AllMusic reader with art | `Allmusic Review.txt` or `Allmusic Review + Album Art.txt` |
| Album cover on its own | `Album Art.txt` |
| A list of playlists | `Smooth Playlist Manager.txt` |
| Tracks in the selected playlist | `JS Playlist.txt` |
| Standalone playback queue | `Queue Viewer.txt` (read-only) |

For an editable queue in DarkOneJSP3, use `DarkOneJSP3\jscript\DarkOneJSP3 - Queue Viewer.txt`.

## Installation outside DarkOneJSP3

1. Install JScript Panel 3.8.5 and restart foobar2000. Close it before copying files.
2. Back up `helpers.txt` and `samples` inside your active `user-components-x64\foo_jscript_panel3` folder. Other layouts may share those files.
3. Merge the supplied `user-components-x64\foo_jscript_panel3` folder into the matching location in that profile. Keep the installed component DLL.
4. Start the player and load one top-level `.txt` sample in a JScript Panel 3 instance. If an imported helper is missing, check that you copied the entire supplied component folder.

You can use these entries without installing the DarkOneJSP3 layout. After a JScript Panel update, check that the enhanced helpers and samples are still present.

## InfoStack panel choices

Panel 02 (`DOJSP3.LastfmBio`) accepts `samples\Last.fm Bio.txt` or
`samples\Last.fm Bio + Images.txt`. Panel 04 (`DOJSP3.AlbumNotes`) accepts
`samples\Album Notes.txt` or `samples\Album Notes + Album Art.txt`.
Choose one script per panel: the plain versions provide text, while the combined
versions add images. Keep the same custom title and position for either choice.

## Show or hide artwork

Right-click the text area to restore a hidden image. **Display images** or **Display album art** controls the foreground. **Image background** uses the artwork behind the whole panel. Turn it off if you want to see your page colour or wallpaper.

## Combined image layouts

`Last.fm Bio + Images.txt` places downloaded Last.fm artist imagery beside the
Biography panel. A visible playing-artist view automatically requests missing
images without relying on one exact playback second, prevents duplicate active
requests and retries failed or empty results at a bounded cadence. Completed
downloads refresh immediately; hidden panels suspend periodic image work and
unload releases timers, request bookkeeping and Direct2D resources. The empty
image region centres downloading, retry/error or confirmed-unavailable status,
and the JScript Panel console records each request, result, file and completion.
Gallery extraction supports the normal DOM path plus a raw-markup fallback for
current Last.fm pages. Unrecognised verification, consent or truncated responses
remain error/retry states and cannot be mistaken for a confirmed-empty gallery.
HTTP status and headers are retained so non-2xx responses never enter the
gallery parser. Transient transport, 408/425/429 and 5xx failures remain
retryable; diagnostics record the HTTP reason, response length, selected safe
headers and a short sanitised body preview. Permanent HTTP errors require a
manual **Download now** retry.

`Album Notes + Album Art.txt` provides the same two-region presentation for the
consolidated Album Notes providers and current album artwork. It preserves the
source, cache, MusicBrainz and diagnostic commands while reusing Album Art's
lazy blur and resource-lifecycle implementation.

Both combined titles reserve their full font height before the upper scroll
arrow in either orientation, including at larger fonts and DPI.
`header_gap = _scale(0)` is the visually aligned baseline; increasing it adds
display-scaled spacing. The separate two-pixel control inset compensates for the
arrow glyph's built-in top padding. The Biography text region remains bounded
to the visible panel in both orientations, so its lower scroll arrow appears
whenever additional text is available. Scrollable DirectWrite text also fades
linearly over a small display-scaled band only at edges where the matching
scroll arrow is visible. The scrolled TextLayout is rendered once to a reusable
transparent surface and composited through a cached continuous vertical alpha
mask, so the fade stays smooth at high DPI without repeatedly redrawing the
full layout for every fade pixel. The text alpha fades out while the arrow glyph
itself stays fully opaque. The same shared rendering is used by Album
Notes/AllMusic, Last.fm Biography, Play Log, Console and Text Reader; styled
Console ranges keep their individual colours while fading.

Both samples provide:

- the shared **Colours** and **Background Wallpaper** menus;
- **Display images** / **Display album art**, which collapses the complete
  foreground image region when disabled;
- an independent displayed-image background with enable, blur and
  Light/Medium/Dark shade controls;
- None, Solid and Sunken foreground borders with default or custom colours;
- left/right and top/bottom orientation plus Ctrl+wheel ratio adjustment.

The displayed-image background sits above the generic page background. Disable
**Image background > Use displayed image as background** to reveal the selected
page colour or generic wallpaper. When the foreground image is hidden, the same
appearance controls remain available by right-clicking the text region.

Last.fm Bio + Images places **Hide if no images available** directly below
Download now. It collapses the region only after a successful Last.fm response
confirms there are no usable artist images. Network and parsing failures remain
visible, and a manual retry restores the region while it is active.

## Album Art enhancements

Album Art wheel navigation uses an 80 ms trailing debounce. Rapid wheel input updates a pending artwork type but decodes and converts only the final selection after scrolling settles. Keyboard and context-menu choices remain immediate.

Album Art also provides **Panel sizing** with **Fit square inside panel** and **Fill panel height (crop sides)**. The latter keeps a 1:1 square based on panel height and allows horizontal clipping when the host becomes narrower than the artwork square.

Pending wheel work is cancelled when metadata changes or the script unloads. During unload, active normal and blurred Direct2D bitmaps are explicitly disposed. Blurred artwork is generated lazily only when a blur-using layout paints, and repeated blur requests are coalesced into one deferred operation.

Existing compatible panel entries receive the runtime improvement from the shared `samples\js\albumart.js` file. Loading the current `Album Art.txt` entry also updates the displayed sample name and version.

## Rendering and efficiency improvements

The standalone library uses the same rendering and efficiency improvements as DarkOneJSP3:

- **JS Playlist:** caches selection and playback state, reuses visible rows during sequential scrolling, and caches column geometry and group-header measurements.
  When DarkOneJSP3 Quick Search is running, JS Playlist also consumes its small runtime bridge to expose **Search for same** for enabled tags. Standalone JS Playlist use remains independent and shows no Quick Search menu when that bridge is absent.
- **Smooth Playlist Manager:** avoids querying `PlaylistCount` from the paint path and uses callback-maintained state.
- **Queue Viewer:** uses constant-time selection lookup, short yielding scan slices, targeted refreshes for common queue changes, `%queue_total%` early completion when a non-empty queue is discovered, and clears selection when empty list space is clicked.
- **Album Art:** retains the 80 ms wheel debounce, adds lazy blur generation and disposes active and pending bitmap resources explicitly.

These changes are automatic and do not require new panel properties. Older compatible entry text continues to import the enhanced shared implementations.

## DarkOneJSP3 integration

DarkOneJSP3 uses these same standalone samples. Its project-specific code adds layout coordination, InfoStack integration and coordinated factory-reset commands, but the sample implementations and shared runtime utilities are owned by the JScript Panel component tree.

## Validation

The release validator stages `user-components-x64` by itself, with no DarkOneJSP3 directory, and resolves every distributed sample entry import. It also checks legacy `helpers.txt` fallbacks, neutral and legacy reset notifications, property compatibility, the optional page-background alias, Dynamic page-colour restoration, shared wallpaper path/blur/render/disposal behaviour, generic context-menu routing without inactive enhanced submenus, native colour-picker conversion and return validation, Album Art wheel behaviour, lazy blur lifecycle and explicit bitmap disposal. Combined-layout tests additionally cover collapsed image geometry, independent image backgrounds, blur/shade choices, all border styles and colours, visible Last.fm automatic acquisition, in-flight request de-duplication and bounded retry, plus the single-render masked text-edge fade, cached vertical gradient mask and arrow-visibility binding. It also validates native-call-free playlist painting, row/geometry reuse, Queue Viewer fallback scan budgets, empty-space deselection and read-only standalone behaviour, and current Display API usage.

## Compatibility design

- Existing sample filenames, module filenames, constructors and import paths are retained.
- `helpers.txt` carries guarded performance and UI-cadence fallbacks for older saved playlist entries.
- Current enhanced entries import reusable files from `samples\shared` rather than `%fb2k_profile_path%DarkOneJSP3\shared`.
- Existing `DARKONEJSP3.*`, `JSPLAYLIST.*` and `SMOOTH.*` property keys remain intact.
- The neutral `JSP3Enhanced.Reset.Properties` notification and legacy `DarkOneJSP3.Reset.Properties` notification are both supported.
- `darkonejsp3_reset.js` remains a generated self-contained legacy adapter for saved entries created before the standalone refactor.
- `enhanced_page_background` is the neutral `_panel` option; `darkonejsp3_page_background` remains a supported alias.
- The component-local colour helper mirrors the canonical picker behaviour: native methods reported as host objects are supported, picker arguments are normalised to the required signed 32-bit form, returned values are range-checked, and cancellation or native failure is non-destructive.
- Participating information pages expose a shared **Colours** menu containing
  **Enable Dynamic**, **Page background** and **Text**. Dynamic uses the current
  artwork palette without discarding each page's remembered fixed choices.
- The same participating pages expose Playlist Manager-compatible **Background
  Wallpaper** controls for the playing front cover or an independent custom
  image, with optional blur, hidden-page deferral and explicit native-resource
  cleanup.
- DarkOneJSP3's project Queue wrapper additionally enables **Selected background**;
  the generic standalone Queue Viewer deliberately retains its neutral read-only
  appearance outside the project bridge.
- The standalone Queue Viewer remains read-only and deliberately uses its JScript Panel `%queue_indexes%` discovery path. DarkOneJSP3 enables its direct, writable JSplitter bridge only from the project-specific wrapper, so the generic component sample keeps no project-folder runtime dependency.

[Panel assignments](Layout-and-Panel-Map) · [Image troubleshooting](Troubleshooting#lastfm-combined-sample-does-not-download-images-automatically)
