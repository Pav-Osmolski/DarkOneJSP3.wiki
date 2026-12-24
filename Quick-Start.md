# Quick Start

Use this page for a fresh installation. If you already have DarkOneJSP3, follow the [upgrade steps](Installation-and-Upgrading#6-upgrading-and-hotfixes).

[Watch the installation video](https://www.youtube.com/watch?v=evxQxIQNOq8) or follow the steps below. Use the component versions listed here if the video shows older ones.

## 1. Back up your setup

If you already use foobar2000, export your Columns UI layout, close the player and copy the active profile to a safe location.

## 2. Install the components

- [foobar2000 v2 x64](https://www.foobar2000.org/windows)
- [Columns UI](https://www.foobar2000.org/components/view/foo_ui_columns)
- [JScript Panel 3.8.5](https://hydrogenaudio.org/index.php/topic,110516.msg1067716.html#msg1067716)
- [JSplitter 4.4.8 or later](https://github.com/dima-lur/jsplitter/releases)
- [Enhanced Spectrum Analyser v1.9.2.0](https://hydrogenaudio.org/index.php/topic,116014.msg1026710.html#msg1026710)
  - Optional [Enhanced build patcher](https://github.com/Pav-Osmolski/foo_enhanced_spectrum_analyzer/releases/)
- [Waveform Minibar (mod) 1.2.69-patched](https://github.com/Pav-Osmolski/foo_wave_minibar_mod-patched/releases)

Install the x64 components separately. The original Enhanced Spectrum Analyser works without the patcher.

Restart foobar2000. In **Preferences > Components**, confirm **JScript Panel 3.8.5** and **JSplitter 4.4.8 or later**. If you cannot see the JScript Panel attachment, sign in to Hydrogenaudio.

## 3. Copy the two folders

1. [Download the full build](https://github.com/Pav-Osmolski/DarkOneJSP3/releases/latest) and extract it.
2. Find the active profile containing `user-components-x64\foo_jscript_panel3`. [Check the standard and portable examples](Installation-and-Upgrading#3-fresh-installation) if you are unsure.
3. Close foobar2000. Copy **DarkOneJSP3** and **user-components-x64** into that profile. Merge folders and replace matching files.

**Quick check** — You should see `DarkOneJSP3` and `user-components-x64` next to each other. If you see two nested copies of either folder, move the contents up one level.

## 4. Create or restore the layout

Start foobar2000. Open **Preferences > Display > Columns UI > Setup > Import configuration...** and select `DarkOneJSP3\fcl\DarkOneJSP3.fcl` in the profile. An FCL is a saved Columns UI layout.

Prefer to set up your own layout? Follow the [panel map](Layout-and-Panel-Map) instead. The [component settings](Installation-and-Upgrading#enhanced-spectrum-analyser-component-preferences) explain how to match the spectrum and waveform in the screenshots.

## 5. Restart and check the console

Play a track. Try the biography, album notes and queue tabs, then open **View > Console**. If you see a script error, [match the first error to a fix](Troubleshooting#1-before-troubleshooting).

## Next steps

- [Try DarkOne v4 Revival or save your own theme](Theme-Manager).
- [Add the TOOLS button](Configuration-Guide#opening-the-menus).
- [Choose text or images for your information panels](Layout-and-Panel-Map#jscript-panel-3-script-assignments).
