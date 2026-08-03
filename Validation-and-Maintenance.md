# Validation and Maintenance

DarkOneJSP3 includes a modular release validator and a compatibility-mirror synchronisation utility. These tools are intended for maintainers, contributors and users diagnosing an incomplete package.

## Run the validator

From the package or repository root containing both `DarkOneJSP3` and `user-components-x64`:

```text
python DarkOneJSP3/tools/validate_release.py .
```

## What the validator checks

The v0.9.19 validator covers, among other things:

- required package, documentation, controller, wrapper, sample and bitmap files;
- build metadata and layout-manifest version agreement;
- exact custom titles and layout-manifest source resolution;
- local `@import` resolution and JavaScript syntax;
- combined preprocessor syntax in actual import order;
- Python maintenance-tool compilation;
- standalone enhanced-sample staging without the DarkOneJSP3 directory;
- current and legacy reset protocol behaviour;
- malformed reset-scope rejection;
- compatibility-mirror and generated-adapter synchronisation;
- persistent-property/default coverage;
- playlist rendering, scrolling and refresh-cadence safeguards;
- Album Notes source, identity, cache and request-state behaviour;
- documentation headings, links, current version and installation paths;
- temporary, backup, empty and case-colliding package files.

## Compatibility mirrors

Some files intentionally provide legacy aliases or component-local mirrors. One canonical source is used, and the synchronisation utility plus validator ensure generated or mirrored copies remain byte-for-byte consistent where required.

```text
python DarkOneJSP3/tools/sync_mirrors.py
```

Run the synchronisation utility only as part of deliberate source maintenance, then review all generated changes before committing them.

## FCL policy

Routine validation, hardening, hotfixes and tooling must not patch, regenerate or otherwise modify:

```text
DarkOneJSP3/fcl/DarkOneJSP3.fcl
```

The layout map is authoritative. The included FCL is an optional maintainer-exported convenience snapshot.

## Contribution checklist

Before opening a focused pull request:

1. Keep the change narrowly scoped.
2. Preserve author headers, credits and third-party licence notices.
3. Update documentation and fixed module-version metadata when applicable.
4. Run the validator from the complete package root.
5. Confirm the affected panels in a live foobar2000 installation.
6. Include relevant console output and reproduction steps.
7. Do not include temporary, backup or generated cache files.

## Source documents

- [Validation report](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/docs/VALIDATION_REPORT.txt)
- [Release validator](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/tools/validate_release.py)
- [Mirror synchronisation utility](https://github.com/Pav-Osmolski/DarkOneJSP3/blob/HEAD/DarkOneJSP3/tools/sync_mirrors.py)
- [Contributing guidance](https://github.com/Pav-Osmolski/DarkOneJSP3#contributing)
