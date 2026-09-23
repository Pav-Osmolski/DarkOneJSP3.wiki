# Quick Start

This is the shortest supported path to a working DarkOneJSP3 installation. Read the full [Installation and Upgrading](Installation-and-Upgrading) page before replacing an existing customised setup.

## 1. Install the required components

Install compatible x64 versions of:

- [foobar2000 v2 x64](https://www.foobar2000.org/windows)
- [Columns UI](https://www.foobar2000.org/components/view/foo_ui_columns)
- [JScript Panel 3.8.5](https://hydrogenaudio.org/index.php/topic,110516.msg1067716.html#msg1067716)
- [JSplitter 4.x, tested with 4.1.17](https://github.com/dima-lur/jsplitter/releases)
- [Enhanced Spectrum Analyser v1.9.2.0](https://hydrogenaudio.org/index.php/topic,116014.msg1026710.html#msg1026710) | [Enhanced build patcher](https://github.com/Pav-Osmolski/foo_enhanced_spectrum_analyzer/releases/)
- [Waveform Minibar (mod) 1.2.69-patched](https://github.com/Pav-Osmolski/foo_wave_minibar_mod-patched/releases)

The Enhanced build patcher is an optional update to Enhanced Spectrum Analyser;
the original v1.9.2.0 remains a supported option. Follow the instructions on the
patcher release page if you choose to use it.

DarkOneJSP3 supplies scripts and sample files, not third-party component DLLs.

## 2. Back up the current profile

Close foobar2000 and back up:

- the active foobar2000 profile;
- the current Columns UI layout or exported FCL;
- the existing `DarkOneJSP3` directory; and
- `user-components-x64\foo_jscript_panel3\samples` plus `helpers.txt`.

## 3. Merge both package directories

Ensure that the components listed under Requirements are fully installed before proceeding.

Copy both top-level package directories into the location used by `%fb2k_profile_path%`:

```text
DarkOneJSP3\
user-components-x64\
```

Do not install duplicate copies in both the portable root and a `profile` subdirectory.

## 4. Create or restore the layout

Choose one of the following setup methods.

### Quick setup: FCL import

For the easiest setup, import the included maintainer-exported FCL snapshot:

`DarkOneJSP3/fcl/DarkOneJSP3.fcl` (included in the full build archive)

The FCL contains one saved layout, `DarkOneJSP3`, configured with the scripted Queue Viewer, Quick Search, and Theme Manager.

Import it via:

```text
foobar2000 > Preferences > Display > Columns UI > (Setup tab) Import configuration...
```

After importing, compare the resulting layout against the documented panel titles and script assignments. The panel map remains the canonical reference for the supported layout.

If you see extra Columns UI toolbars at the top, disable them via:

```text
foobar2000 > Preferences > Display > Columns UI > (Main window tab) Show toolbars
```

### Manual setup: advanced users

For a fully manual setup, build the Columns UI hierarchy from the exact [Layout and Panel Map](Layout-and-Panel-Map), then assign the documented panel titles and scripts.

Use the manual method if you are customising the layout, troubleshooting panel assignments, or want to verify the structure from scratch.

Panel 02 (`DOJSP3.LastfmBio`) accepts `samples\Last.fm Bio.txt` or
`samples\Last.fm Bio + Images.txt`. Panel 04 (`DOJSP3.AlbumNotes`) accepts
`samples\Album Notes.txt` or `samples\Album Notes + Album Art.txt`.
Choose one script per panel: the plain versions provide text, while the combined
versions add images. Keep the same custom title and position for either choice.

## 5. Restart and check the console

After restarting foobar2000:

1. Confirm all six original InfoStack tabs work. Also test the included [Theme Manager](Theme-Manager) page.
2. Confirm Album Notes loads without a child-panel error.
3. Confirm `DOJSP3.Queue` loads `DarkOneJSP3\jscript\DarkOneJSP3 - Queue Viewer.txt`.
4. Right-click a queue entry and confirm the writable remove and reorder commands are available when the queue is non-empty.
5. Confirm `DOJSP3.QuickSearch` is a JScript Panel 3 instance loading `DarkOneJSP3 - Quick Search.txt`.
6. Confirm the display, waveform, dividers and bottom controls align.
7. Configure an optional **TOOLS** button with `DarkOneJSP3/Tools/Menu` and
   confirm the DarkOne Tools popup opens beneath the clicked button. Verify that
   **Startup** appears below **High-DPI / scaling** and **Utilities** is the last
   top-level item.
8. Open **View → Console** and check for JavaScript or `[DarkOneJSP3]` errors.
9. Export a fresh local FCL once the setup is confirmed.

## Next steps

- [Configuration Guide](Configuration-Guide)
- [Enhanced Sample Library](Enhanced-Sample-Library)
- [Troubleshooting](Troubleshooting)
