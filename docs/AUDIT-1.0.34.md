# Rano IDE 1.0.34 · Swift bridging headers

The Flutter build now carries supported bridge imports into the generated Swift compiler header. It keeps the original AppDelegate, including calls such as Firebase Messaging's early notification delegate setup. Rano supplies its existing Flutter plugin registrant and uses Clang's normal header availability checks for the other imports.

Supported bridge directives include public framework or package headers in angle brackets, Clang module imports such as `@import firebase_messaging;`, and `__has_include` checks with an optional fallback import. The imported headers or modules must be available through the selected iOS SDK or a native dependency the build can compile. The compatibility check reports a file and line for unsupported directives. Projects with private headers or their own Objective-C implementation still require an adapter or a toolchain that builds those sources.

Open the project in **Workbench**, choose **Check compatibility**, then build or archive with the existing settings. The IDE prepares the bridge in its separate build workspace. The same behavior applies to Run, Build and Archive when they use Rano's local Flutter compiler.

See the [Swift Package Manager documentation on public headers and module maps](https://docs.swift.org/main/documentation/packagemanagerdocs/modulemaps/).
