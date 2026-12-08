# Rano IDE 1.0.31 verification notes

## Flutter `flutter_tts` native preparation

This release adds a source-verified native preparation adapter for Flutter iOS projects that resolve `flutter_tts` 4.2.5. The adapter matches the package's reviewed source digest, stages it in Rano IDE's separate build workspace, retains the plugin's Swift implementation and Objective-C compatibility shim, and supplies the SwiftPM manifest/registrar bridge needed by the local native compiler.

The adapter fails closed when the package version or source digest differs. It does not update or edit the developer's Flutter dependencies, and it does not claim compatibility with other `flutter_tts` versions or every Flutter plugin. A plugin version that has not been reviewed remains an explicit unsupported dependency.

## Verification

- Full automated suite: 1,157 passed, 28 skipped.
- Targeted native-adapter tests: 22 passed, 4 skipped.
- Adapter smoke check: verified the 4.2.5 source digest, staged manifest and registrar bridge, preserved original Swift/Objective-C sources, and confirmed the Pub cache remained unchanged.
- Frozen Windows release startup and feature smoke checks are run by the release builder before the downloadable assets are published.
- App Store upload, signing, archive, metadata and Flutter asset-compiler files are outside this change. The saved baseline manifest has older mismatches in four App Store workflow files (last modified before this fix); this patch did not edit them. The full suite and the packaged App Store organizer smoke checks cover the current code path.

## Scope and limits

The adapter was verified at the native-preparation boundary; this audit does not claim a physical-iPhone build/install or App Store review result. Apple credentials, profiles, archives and SDK downloads are not included in the release. The full iOS compiler/toolchain remains experimental and has project/plugin-specific limits documented in [the compatibility guide](COMPATIBILITY.md).
