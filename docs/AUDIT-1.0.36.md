# Rano IDE 1.0.36 · Flutter release compiler

This release adds a workaround for a Clang crash while compiling libwebp's `picture_csp_enc.c` in a Linux-hosted iOS release build. Rano uses the original libwebp source and disables optimization for that file. Other C files retain their normal compiler settings.

The workaround applies when the release build resolves `libwebp-Xcode` in the SwiftPM cache. Rebuild the project from Workbench after updating Rano. Your Flutter package versions and original project files do not need to change.

The reported failure occurred during native plugin compilation with Clang exit code 139. Package update notices and WebView deprecation warnings were unrelated. The workaround is based on that crash trace. A full build of the original application is still needed to confirm the complete release on its device.
