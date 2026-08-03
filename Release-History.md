# Release History

## v0.9.19 — Enhanced Sample Library documentation

- Added a dedicated Enhanced Sample Library section to the repository README.
- Documented the standalone architecture, compatibility contract and benefits for other themes.
- Added direct README links to the distributed enhanced-samples guide.
- Added validator checks requiring the section and guide link to remain present.

## v0.9.18 — Standalone compatibility hardening

- Fixed factory reset for saved pre-v0.9.17 sample entries through a generated self-contained legacy adapter.
- Added runtime coverage for all eight migrated sample-reset roles using the old import arrangement.
- Rejected malformed reset scopes and unknown roles across standalone, JScript Panel and JSplitter receivers.
- Made current entries load canonical performance and UI-cadence helpers before `helpers.txt`.
- Removed redundant metadata-network imports.
- Hardened native profiler reset handling for JScript Panel COM methods.
- Expanded static and runtime validation for the compatibility refactor.

## v0.9.17 — Standalone enhanced-sample compatibility

- Removed hard DarkOneJSP3 profile-path dependencies from enhanced sample entries.
- Added component-local colour, performance, UI-cadence and reset utilities.
- Split sample defaults from project-owned theme defaults while preserving saved properties.
- Added the neutral `JSP3Enhanced.Reset.Properties` protocol and retained legacy aliases.
- Added guarded helper fallbacks for older saved playlist entries.
- Added neutral page-background integration with the legacy option retained as an alias.
- Fixed generic panel context-menu routing when optional colour support is absent.
- Added standalone staging validation and documentation.

## Earlier releases

The repository contains the complete project history:

- [Full changelog](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/docs/CHANGELOG.txt)
- [GitHub releases](https://github.com/Pav-Osmolski/DarkOneJSP3/releases)

These wiki pages were prepared against **v0.9.19**. The GitHub Releases page is the source of truth for newer published versions.
