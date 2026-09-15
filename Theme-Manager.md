# Theme Manager

Theme Manager is an optional seventh InfoStack page in v1.2.1. It
opens from **TOOLS > Theme Manager** and manages readable JSON files under
`DarkOneJSP3\themes`.

## Add the page

The updated maintainer-exported FCL includes this page. To add it to an older
layout, add a seventh JScript Panel 3 child to `DOJSP3.InfoStack`, set its
exact custom title to:

```text
DOJSP3.ThemeManager
```

Load:

```text
<profile>\DarkOneJSP3\jscript\DarkOneJSP3 - Theme Manager.txt
```

Reload InfoStack or restart foobar2000. The page then announces its availability
to InfoStack and writes a short-lived presence beacon. Availability resolution
is retried outside the notification callback to tolerate component-startup
timing. **TOOLS > Theme Manager** remains an authoritative guarded lookup.

The stock six-child layout is not probed during startup and never draws or waits
for a placeholder. Without a current beacon or availability reply, no startup
lookup occurs; if the child is genuinely absent, TOOLS displays setup guidance
while the existing six-page layout continues normally.

The InfoStack page and menu item are labelled **Theme**. An unavailable page is
omitted from INFOSTACK and Tab settings; after the child resolves, it appears
in both. Use **Tab settings > Visible tabs > Theme** to control only the
horizontal tab. Even when that tab is hidden, **TOOLS > Theme Manager** and the
optional INFOSTACK button can open the resolved page without changing the
preference.

## Operations

- **Apply** previews the current draft across available supported panels.
- **Save** updates a personal theme; with `Default.json` selected it opens
  Save as instead.
- **Save as** creates a named JSON theme.
- **Rename** writes the new file before removing the previous file.
- **Delete** asks for confirmation. The factory theme cannot be deleted.
- **Capture current** reads DarkOneJSP3-owned settings from all available
  panels into the unsaved draft without applying or saving it automatically.
- **Reset default** reloads and applies protected `Default.json`.

Save as updates the live theme name only after its JSON write succeeds. Apply
uses the validated command file as the reliable cross-component path. Theme
Manager writes the request, bottom commit and canonical state, then waits for
Bottom Controls to stage the matching JSplitter work and acknowledge an
attainable absolute apply time. It next stages JScript-owned values without
painting and releases both host domains at that boundary. This prevents Quick
Search from briefly combining its old local background mode with the new parent
colour. A 750 ms fallback keeps Apply usable if Bottom Controls is unavailable.

Each bottom panel commits its theme and background through one timer. The wider
theme broadcast then waits for paint-callback receipts from the four JScript
bottom panels and the Bottom Controls backing, allowing them to paint before
other panels reload. Missing receipts use a bounded 1.5-second fallback; the
JSplitter relay has an independent 2-second recovery path. An unchanged backing
does not request another repaint. Colour-only changes avoid rebuilding control
geometry and the volume knob.

Receipts confirm script callbacks, not Windows compositor presentation. Perfect
frame synchronisation still needs native testing. Repeated identical requests
preserve pending cache refreshes; obsolete receipts cannot release a newer
request. Enable `DARKONEJSP3.THEME.DEBUG.TIMING` in participating panels'
properties, including Bottom Controls, for console timestamps identifying
preparation, commit and paint callback. Logging is off by default.

A failed commit or canonical-state write removes the matching theme command
instead of launching a partial Apply. Bottom Controls updates in place without
rewriting the revision or reloading, and the final Theme Apply suppresses the
redundant repaint after a completed stage.

Control Left, Display, Control Right and Quick Search also refresh in place at
the shared boundary. They rebuild their affected colours, fonts, geometry and
button resources without independently recreating their native JScript Panel
windows, preventing one bottom region from completing several display frames
after another. Roles without a complete live-refresh implementation retain the
safe reload fallback.

Capture current merges unique panel values, including saved properties missing
from a manually shortened JSON theme. Direct JScript Panel responses are
combined with a short-lived file-backed JSplitter query/response bridge through
Bottom Controls. If several panels disagree about a field that the theme format
intentionally shares, that field remains unchanged and the status line reports
the conflict. Missing core JSplitter responses are reported rather than treated
as successful captures. Save or Save as only after reviewing the captured
draft.

Availability and visibility remain separate during capture. **Theme tab
visible** is read only from
`DarkOneJSP3.InfoStack.Tab.ThemeManager.Visible`; detecting the installed
`DOJSP3.ThemeManager` child does not enable its horizontal tab. Theme Apply
refreshes InfoStack in place and therefore cannot publish the resolved Theme
child as unavailable in `darkonejsp3.infostack-menu-state.json`.

## JSON and safety

Themes use UTF-8 indented JSON grouped into palette, typography, controls,
bottom area, InfoStack, pages, playlists, artwork and layout. Colours use
`#AARRGGBB`; manually entered `#RRGGBB` values are also accepted.

```json
{
  "format": "DarkOneJSP3 Theme",
  "formatVersion": 1,
  "name": "My Theme",
  "appearance": {}
}
```

Unknown fields are preserved but never applied. Only explicit DarkOneJSP3
appearance properties are allow-listed, numeric values are clamped, malformed
or expired bridge commands are ignored, and JSON content is never evaluated as
JavaScript. Capture responses are additionally restricted to the exact theme
paths owned by their declared role, normalised through the same rules used by
Apply, size-limited and accepted once per request.

## Manager interface

The sixth **Manager** category customises the Theme Manager itself. **Font size
(0 = automatic)** selects a fixed 8–24 px base or automatic sizing, while
**Automatic base scale (%)** adjusts the normal 12 px automatic base from
50–200%. Typography, spacing, row heights, controls, hit targets and scroll
steps scale together. The values are saved under `appearance.manager`.

Action-button fills and outlines retain matching scaled corner radii. In colour
rows, the hexadecimal value remains immediately to the left of a right-anchored
preview swatch with a stable scaled gap, preventing overlap throughout the
supported Manager scale range.

The Controls category labels roundness as **Button roundness (%)** and provides
the same Automatic, 0%, 20%, 33%, 60%, 100% and Custom options as **TOOLS >
Buttons**. Automatic follows the current button style. It remains encoded as
`-1` in compatible JSON files, but the interface displays **Automatic** instead
of the internal sentinel.

## Panel-specific colours

The **Colours** category contains **Playlist colour type** and **Playlist
Manager colour type**, each with Custom, Dynamic and Off choices. JS Playlist
also exposes text, highlight, background, selected background, mood and rating;
Playlist Manager exposes text, background and selected background. The type is
stored as the readable JSON string `"Custom"`, `"Dynamic"` or `"Off"` and maps
to a mutually exclusive native switch pair. Capture normalises an older state
with both switches enabled to Dynamic.

The **Controls** category adds dedicated Quick Search text, background and
border colours beside their mode selectors. It also provides **Quick Search
fixed font size (0 = auto)** and **Quick Search automatic base scale (%)**.
InfoStack's separate equivalents are labelled **Fixed tab font size (0 =
auto)** and **Tab automatic base scale (%)**. Dedicated playlist and Quick
Search paths avoid shared-field conflicts during Capture current. Earlier
Themes saved by earlier development builds still apply through compatibility fallbacks and are migrated
to the dedicated paths by Capture current.

Native Enhanced Spectrum Analyser and Waveform Minibar preferences remain in
their components' own menus and are not imported by Capture current. See
[Configuration Guide](Configuration-Guide) and
[Layout and Panel Map](Layout-and-Panel-Map).

## Theme details and included presets

Open the **Manager** category to edit **Theme author** and **Theme description**.
Use **Save** or **Save as** to keep the changes in the JSON file. Blank values
are allowed; cancelling keeps the previous text. Author supports up to 160
characters and description up to 2,048; longer entries are rejected without
truncating the existing text. Use **Save as** for edits to the protected default.

The supplied presets are `Default.json` (display name **Default**) and
`DarkOne v4 Revival.json` (display name **DarkOne v4 Revival**). Their filenames
and embedded names are preserved as supplied. **Reset default** still loads
`Default.json`.

## Information-page refresh

Theme Apply refreshes page colours in place for Album Notes + Album Art,
Properties, Last.fm Artist Info + User Info, Queue Viewer and Last.fm Bio +
Images. Colour-only changes retain loaded text, artwork, scroll position and
queue selection. Wallpaper is reloaded only when its settings change; combined
artwork layouts resize when visibility or ratio changes. Failed live refreshes
retain the reload fallback. This does not make a guarantee about native frame
presentation or eliminate all possible UI stalls.

These handlers are shared imports, including the Queue Viewer compatibility
path for saved wrappers. Update the supplied files with foobar2000 closed and
restart; replacing the FCL is not required for this improvement.

## Supported reader variants

Album Notes and Last.fm Bio support Theme Manager with or without images.
The legacy `Allmusic Review.txt` entry retains its Album Notes behaviour;
`Allmusic Review + Album Art.txt` uses the AllMusic provider with the shared
page colours, wallpaper and configurable artwork presentation.

Artwork controls are hidden when the responding reader panels are text-only.
They remain available when any responding reader supports artwork. The manager
refreshes this detection every five seconds. With no replies, it keeps the
controls available for compatibility with older saved entries. Hidden settings
remain in the draft and saved theme. Text-only readers do not apply or capture
image settings.

Reload the Theme Manager and both AllMusic entry scripts after updating.
Existing Album Notes and Last.fm Bio entries use the updated shared helpers.
No FCL re-import is needed.
