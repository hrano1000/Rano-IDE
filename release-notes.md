## Rano IDE 1.0.36

Fixes a Clang crash in libwebp's image conversion file during Flutter iOS release builds. Rebuild your project after updating.

Download RanoIDESetup-1.0.36.exe for Windows x64. SHA256SUMS.txt contains checksums for the release files. The backend source archive contains the corresponding independently licensed components.

The workaround was checked by compiling the affected C file with the reported toolchain. A complete device build requires the project and its signing setup.
