# Frequently Asked Questions

**Common questions** · [Installation](#should-i-import-the-included-fcl) · [Upgrades](#does-an-upgrade-require-a-factory-reset) · [Images](#can-the-combined-biography-and-album-notes-samples-hide-their-images) · [Queue](#which-queue-viewer-should-i-use) · [Rollback](#how-do-i-roll-back)

## Why did several panels stop working after installing JScript Panel?

Check **Preferences > Components** for JScript Panel 3.8.5. Installing the component can put back stock sample files. [Restore the enhanced files](Troubleshooting#restore-the-enhanced-files) and restart before changing any panel settings.

## Where is Theme Manager?

Choose **TOOLS > Theme Manager** or the **Theme** tab. A hidden tab can still open through TOOLS. If you see setup instructions, [check the optional panel](Theme-Manager#add-the-page).

## Is DarkOneJSP3 an official DarkOne release?

No. It is an unofficial community continuation and does not imply endorsement by the original theme, component or sample authors.

## Which foobar2000 architecture is required?

DarkOneJSP3 targets **foobar2000 v2 x64** with Columns UI. The documented setup uses **JScript Panel 3.8.5** and **JSplitter 4.4.8 or later**.

## Should I import the included FCL?

For a new installation, [importing the supplied FCL](Installation-and-Upgrading#quick-setup-fcl-import) is the quickest way to start. It includes the scripted Queue Viewer, Quick Search and Theme Manager. If you already have a layout you like, keep it and use the [panel map](Layout-and-Panel-Map) to check the assignments.

## Does an upgrade require a factory reset?

Normally, no. Persistent JScript Panel and JSplitter properties are retained. Use a factory reset only when intentionally restoring defaults or when troubleshooting a configuration-specific issue.

## Do I need to re-import the JScript Panel entries after upgrading?

Not normally. Older saved entries are supported through compatibility helpers and reset adapters. Re-importing supplied entries is useful when you want the newest displayed sample metadata and import structure.

## Can the enhanced samples be used by other themes?

Yes. The enhanced sample tree is standalone and does not require the `DarkOneJSP3` project directory. See [Enhanced Sample Library](Enhanced-Sample-Library).

## Will the sample library overwrite files used by another theme?

It may replace matching files in `foo_jscript_panel3\samples` and `helpers.txt`. Back them up first, especially when another theme includes locally modified versions.

## Why does the Display panel report `resetRenderedImages` is unsupported?

The display and its shared configuration script are out of sync. Close the player and merge `DarkOneJSP3` and `user-components-x64` from the same full package. Restart and [check the console](Troubleshooting#1-before-troubleshooting).

## Why does Album Art wheel navigation no longer load every intermediate image?

The enhanced Album Art implementation deliberately waits 80 ms after the final wheel event, then loads only the selected artwork type. This prevents rapid wheel movement from synchronously decoding several images and stalling the interface. Keyboard and menu selection remain immediate.

## How is rendering performance optimised?

The playlist reuses rows and graphics during a drag. Closed settings pages stay idle. The display reuses its digit images, and Album Art builds a blurred background only when needed. These optimisations run automatically.

If the window still stutters, [compare side, bottom and corner drags](Troubleshooting#slow-window-resizing).

## How do the information-page Colours settings work?

Biography, Last.fm, Album Notes, Properties and the scripted Queue Viewer each
remember independent **Page background** and **Text** choices. **Enable Dynamic**
temporarily replaces them with a palette derived from the current artwork;
disabling it restores the remembered fixed choices. Queue also provides
**Selected background**, with Default, Custom and artwork-derived Dynamic modes.

## Can the other InfoStack pages use a background wallpaper?

Yes. Biography, Last.fm, Album Notes, Queue and Properties each provide an
independent **Background Wallpaper** submenu matching Playlist Manager. Choose
the playing track's front cover or a custom image, optionally enable Blur, and
the page paints it below the header at 10% opacity. Relative custom paths are
resolved from the foobar2000 profile directory.

## Can the combined Biography and Album Notes samples hide their images?

Yes. **Display images** or **Display album art** collapses the complete
foreground image region and gives that space to the text. Right-click the text
region to restore it. The independent **Image background** can remain enabled
when the foreground is hidden, or be disabled to reveal the page's normal
colour or **Background Wallpaper**. Borders can be None, Solid or Sunken with a
default or custom colour.

## Can I change the small grey dot inside the volume knob?

Yes. Right-click the knob and open **Knob indicator colour**. Default restores
the original `#404040`; Custom reapplies the remembered colour and **Set custom
colour...** edits it. The blue drag and red mute indicators remain fixed feedback
colours.

## How do the shared bottom-area colours work?

**Bottom area background** is one setting shared by the bottom-left control panel, bottom-right control panel, centre Display panel, Bottom Controls backing and—when Automatic is selected—the Display/Waveform host.

**Bottom area side divider colour** controls both lower vertical divider strips. Live background/divider changes are coordinated across the separate JSP3 and JSplitter hosts so the visible surfaces switch together. The scripted Quick Search uses its own configurable normal/error background and frame settings.

**Bottom area depth** can be Flat or Soft. Soft paints a four-row in-place top
edge without changing panel geometry. **Background linear gradient** optionally
darkens the selected background by 30% from top to bottom, using continuous
coordinates across nested surfaces. **Bottom side dividers** independently shows
or hides both lower strips while retaining their selected colour.

## How do Custom colour and Set custom colour... work?

**Custom colour** is a normal mode choice and immediately reapplies the last
stored custom value. **Set custom colour...** opens the native picker to replace
that stored value. Cancelling the picker, accepting it without changing the
colour, or encountering a picker failure is non-destructive and preserves the
existing mode and stored colour.

## Why can native colour-picker values appear negative in diagnostics?

DarkOneJSP3 stores and renders colours as opaque ARGB values. JScript Panel's
native `ColourPicker` expects the same 32-bit bit pattern as a signed integer,
so values with an opaque alpha byte may be negative only while crossing that
native API boundary. The selected value is normalised back to the established
opaque ARGB representation before it is stored or rendered.

## Why does Transparent / inherit parent use `#181818`?

JScript Panel and JSplitter child windows expose different native backings when they literally paint nothing. DarkOneJSP3 therefore resolves the composite bottom area's inherited colour to `DOJSP3.colours.separator` (`#181818`) across every participating surface, producing a uniform result.

## What does Automatic mean for the Display/Waveform Host background?

Automatic follows the effective shared Bottom area background. It is the default for new configurations and appearance resets. Existing explicitly stored fixed Host background modes remain fixed until Automatic is selected.

## Which Waveform Minibar build should I use?

Use [Waveform Minibar 1.2.69-patched](https://github.com/Pav-Osmolski/foo_wave_minibar_mod-patched/releases)
on Windows x64. It updates pseudo-transparent backgrounds from native ancestor
repaint events, prevents unrelated host paints from flashing over the waveform
and adds persistent **Enable anti-aliasing** plus 25-144 FPS choices. Start at
60 FPS; use 25 or 30 FPS when lower steady-state CPU use matters more than
smoother cursor motion. Anti-aliasing affects cached waveform generation rather
than every playback frame.

## What are the files in `js_data` beginning with `darkonejsp3.`?

Some store preferences, including the shared bottom-area appearance. Others pass queue commands, theme changes and diagnostic snapshots between panels. Leave them in place in your active profile. Exclude them when preparing a public build. See [runtime files](Validation-and-Maintenance#runtime-files-and-package-hygiene).

## Which Queue Viewer should I use?

Use the DarkOneJSP3 scripted Queue Viewer. Its JScript Panel UI uses the
always-running JSplitter root as a direct, writable queue bridge, providing fast
enumeration, queue editing and queue-preserving skip by double-click or
**Skip to this track**. The generic Enhanced Sample Library Queue Viewer stays
read-only when used outside DarkOneJSP3 because the project bridge is not
present. A normal click in empty Queue Viewer list space clears the current
selection.

## Why does Album Notes report an AllMusic HTTP 403?

AllMusic may reject scripted requests even when the page works in a normal browser. Album Notes can attempt a MusicBrainz relationship lookup as an AllMusic URL resolver. Some albums still require **Fetch from manual AllMusic URL...** or another enabled source.

## Why does Album Notes say MusicBrainz could not match an album?

The automatic search could not confidently identify the release. Supply a MusicBrainz release-group or release MBID, correct the tags, forget the saved identity and resolve again, or use a manual AllMusic URL where appropriate.

## Why are there many “Playlist loaded” console lines?

foobar2000 reports each restored playlist during startup. These lines are informational unless accompanied by an actual error or failed script initialisation.

## Why does the theme briefly show a native grey or black surface at startup?

With Startup set to **Off**, native Columns UI or JSplitter backing surfaces may briefly appear before every child completes its first paint. Use **Black reveal** when this is noticeable. Optional reveal modes intentionally coordinate nested controller readiness.

## Why does JS Playlist use more CPU at 8 ms?

An 8 ms refresh interval targets very smooth animation but performs more frequent work. Select 10, 12 or 16 ms when lower CPU usage is more important.

## Why can’t I find a setting mentioned in the guide?

Right-click location matters. Playlist rows, empty panel areas, scrollbars, the volume knob, centre display, narrow waveform host and InfoStack tab strip expose different menus. See the [Configuration Guide](Configuration-Guide).

## What should I include in a bug report?

Use the [bug report template](Troubleshooting#10-diagnostics-to-include-in-a-bug-report). Include the first error, what you clicked and the component versions. Remove API keys and personal information from screenshots and logs.

## How do I roll back?

Close foobar2000. Restore your backed-up `DarkOneJSP3` folder, samples and `helpers.txt` together. If the layout changed, [restore your exported FCL](Installation-and-Upgrading#7-rollback).
