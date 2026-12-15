# 🚀 Rano IDE

**A free Windows workbench for building, archiving, signing and uploading supported iOS applications.**

<p align="center"><img src="assets/RanoIDE-logo.png" width="160" height="160" alt="Rano IDE logo"></p>

Rano IDE brings project files, build commands, dependency setup, iPhone connections and App Store Connect delivery into one desktop application. Its supported build paths run locally on Windows through WSL; Rano IDE does not send your project to a build server operated by us.

**Current release: 1.0.36 · Windows x64 · Free to download and use · Application source is private.**

👉 **[Download Rano IDE 1.0.36](https://github.com/hrano1000/Rano-IDE/releases/download/v1.0.36/RanoIDESetup-1.0.36.exe)**

📦 **[All releases and downloads](https://github.com/hrano1000/Rano-IDE/releases)** · 🐛 **[Report a problem](https://github.com/hrano1000/Rano-IDE/issues)** · 📜 **[License](LICENSE)** · 🔐 **[Privacy and security](SECURITY.md)**

This public repository contains the downloads, user documentation, branding and dependency notices. It does not publish the Rano IDE desktop application's development source. GitHub's automatically generated repository ZIP contains these documents; choose the **EXE installer** to install the application.

## 🆕 What's new in 1.0.36

- 🛠️ Workaround for a Clang crash in libwebp during Flutter iOS release builds. Rebuild after updating. [Details](docs/AUDIT-1.0.36.md).

### Also included from 1.0.35

- 🔔 Flutter release builds preserve the Communication Notifications entitlement. Signing identifies targets that need a fresh Apple provisioning profile. [Read the setup steps](docs/AUDIT-1.0.35.md).

### Also included from 1.0.34

- 🧩 The local Flutter Swift build now preserves public Objective-C imports and header availability checks from the Runner bridging header. This supports Firebase Messaging's early setup in AppDelegate and the same import patterns for other compatible native libraries.
- 🧾 When a bridging header contains unsupported syntax, Rano reports the file and line. Private project headers and custom Objective-C implementation files still require native build support. [See supported bridge syntax](docs/AUDIT-1.0.34.md).

### Also included from 1.0.33

- 🔎 **Review permissions** checks the app, embedded frameworks and app extensions for possible missing iOS permission descriptions. The same checks run on supported release IPAs regardless of the project framework.
- 🛠️ Rano can restore an existing explanation during export or let you add one in the organizer. **Fix and re-sign copy** checks the new release and leaves the original IPA intact.
- 🔒 Reuse approved explanations only for the same signing team, app and target. [Read how the checks work and what they can miss](docs/AUDIT-1.0.33.md).

### Also included from 1.0.32

- 📍 Supported Flutter apps that declare only **When In Use** location access now compile the geolocator plugin without its optional Always request. Rebuild from source to pick up the change.
- 🔍 **Check before upload** warns when the app or a bundled framework references Always location access without its purpose string. Review any warning in the upload confirmation.
- 📦 **Delivery receipts** show the recognised Info.plist key for Apple warning 90683 when Apple supplies it. The receipt distinguishes file transfer, processing and validation results.

### Also included from 1.0.31

- 🗣️ Flutter iOS projects using the reviewed `flutter_tts` 4.2.5 release now get automatic native preparation in the separate build workspace.
- 🔒 The adapter preserves the plugin's original Swift implementation and stops on unreviewed or modified plugin source instead of silently changing it.
- 📱 Previous iPhone USB recovery and App Store Connect preflight fixes remain included.

## 🧭 Contents

- [What Rano IDE does](#-what-rano-ide-does)
- [Supported projects and current limits](#-supported-projects-and-current-limits)
- [Requirements](#-requirements)
- [Download and install](#-download-and-install)
- [Set up missing tools inside the app](#-set-up-missing-tools-inside-the-app)
- [Open a project and use Workbench](#-open-a-project-and-use-workbench)
- [Enter your own build command](#-enter-your-own-build-command)
- [Build settings, Dart defines and scripts](#-build-settings-dart-defines-and-scripts)
- [Check and update dependencies](#-check-and-update-dependencies)
- [Rano IDE help and official links](#-rano-ide-help-and-official-links)
- [Dependencies, plugins and assets](#-dependencies-plugins-and-assets)
- [Build and run on an iPhone](#-build-and-run-on-an-iphone)
- [Create and view archives](#-create-and-view-archives)
- [Set up signing and distribute](#-set-up-signing-and-distribute)
- [Upload output and delivery receipts](#-upload-output-and-delivery-receipts)
- [Versions and build numbers](#-versions-and-build-numbers)
- [Multiple projects and appearance](#-multiple-projects-and-appearance)
- [Clean builds, updates and backups](#-clean-builds-updates-and-backups)
- [Troubleshooting](#-troubleshooting)
- [Privacy, licensing and verification](#-privacy-licensing-and-verification)

## ✨ What Rano IDE does

Rano IDE provides:

- 🛠️ An in-app environment check and installation flow for the supported Windows/WSL development tools.
- 📂 A project chooser, recent projects, file navigator, source editor, line numbers and syntax highlighting for Swift and Dart.
- ⌨️ A prominent **Build command** editor in **Workbench**, with commands saved separately for each project.
- 🧩 Dependency resolution and compatibility checks in separate build copies.
- 📱 Supported development build, signing, install and run workflows for connected iPhones.
- 📦 Local release archives with bundle ID, version, build, SDK information and available matching debug symbols.
- 🔏 Distribution certificate/profile setup and signing of a separate export copy.
- ☁️ Explicit App Store Connect uploads, readable progress output and saved delivery receipts.
- 🪟 Independent project windows and project-scoped archive/IPA/receipt lists.
- 🌗 **System**, **Light** and **Dark** appearance. System is the default.

**Build, archive, export, upload and App Review are different steps.** Building does not automatically upload your app. Uploading a build does not automatically submit it for App Review or publish it on the App Store.

## 🧪 Supported projects and current limits

Rano IDE is a practical development tool with experimental compiler integrations. It is not a complete replacement for every Xcode feature or every iOS project's build tools.

| Project or artifact | What is available in 1.0.35 | What to know before using it |
| --- | --- | --- |
| Flutter | Local Debug/Release iOS builds, release AOT compilation, IPA output, archives and supported iPhone Run workflows | Native plugins must be compatible with the local compiler or a supported adapter. Downloading a package alone cannot make an unsupported native implementation work. Profile builds are not supported. |
| SwiftPM applications compatible with xtool | Local Swift application builds, Debug/Release configuration and existing signing/device workflows | An arbitrary Swift library package is not automatically an installable iOS application. The project needs an appropriate application configuration. |
| Native `.xcodeproj` / `.xcworkspace` | **Experimental** Swift/Objective-C/C++ target builds, configuration files, dependency resolution, resource/script phases and local archives | A SwiftUI application with a local Swift package was built and archived through the Windows UI. Resource and build-tool coverage is incomplete. |
| React Native / Expo | **Experimental** JavaScript dependency installation, Expo native project generation, CocoaPods, code generation, native compilation and release bundling | A React Native 0.87.1 example with a programmatic launch configuration compiled locally. Its stock launch storyboard remains unsupported. Device execution and Apple acceptance of this new path are not yet verified. |
| Existing App Store release IPA | Inspection, project association and the shared delivery workflow, regardless of its original framework | The IPA still needs valid distribution signing, matching metadata and Apple validation. Delivery support does not establish compilation support for its framework. |
| Other folders/frameworks | File browsing and editing; recognized native containers can use the native path | No universal compiler support is inferred from opening a folder or entering a command. |

Use **Check compatibility** beside the Workbench command editor or **Product → Check project compatibility** before a long build. The report reads project metadata and explains known requirements; it does not certify uninstalled dependencies. See the [Windows build and setup audit](docs/COMPATIBILITY.md) for the current evidence and remaining work.

The general native pipeline currently stops on unsupported **storyboards, XIBs, Core Data models, Metal source, string catalogs, newer icon formats, some additional dependency/extension asset catalogs, and App Intents metadata extraction**. Native Xcode/React Native device **Run** is not enabled yet. Some specifically supported Flutter adapters handle their reviewed resources; that does not imply a general-purpose storyboard/XIB compiler.

Unsupported inputs should produce a diagnosis rather than a successful build with missing code or resources. Apple performs the final validation of every uploaded binary.

## 💻 Requirements

You need:

- Windows 10/11 **x64** with support for **WSL 2** and hardware virtualization enabled.
- Internet access for initial tool/SDK/package downloads and Apple services.
- Permission to install required Windows components. Windows may ask for administrator approval and a restart.
- Enough disk space for the toolchain, SDK extraction, dependency caches and your projects. The toolchain flow checks for at least **25 GB** free; SDK import checks the download size plus **40 GB** of extraction/build headroom. These checks are not a maximum storage estimate.
- An iOS SDK obtained independently from Apple under Apple's applicable terms.
- Your own Apple accounts and appropriate developer-program access for signing and App Store Connect delivery.
- A trusted, supported physical iPhone for the implemented device Run workflows; the tested connection path targets iOS 17 or later.

You do **not** need Python installed on Windows to run the EXE. The installer includes the Windows application's runtime. Compilers and development tools are installed/configured separately through **Environment → Automatic setup**.

Automatic setup checks executable health and SDK resources, detects a Swift/SDK mismatch, and repairs damaged cached Node/native-engine installations. Temporary WSL startup failures are retried before deciding tools are missing. If an existing environment cannot be checked, setup stops instead of creating another copy. A build can rediscover and reuse an installed Flutter environment before offering setup. Retry through the setup UI after an interrupted installation.

**Environment → WSL health…** verifies the selected existing environment and offers **Reconnect and check** without restarting WSL or reinstalling compilers. Rano IDE retains its own Linux connection while open and verifies the filesystem identity before build/setup commands. An unreadable environment is reported as a connection failure rather than a missing SDK; it does not silently switch to another registered distribution or create a replacement. **Update WSL…** offers the pinned official Microsoft engine supported by this IDE release, checks the download hash and uses normal administrator approval. Save Linux work first: the Microsoft installer may interrupt Linux sessions or require a Windows restart. Newer WSL versions are retained. Automatic setup also links to WSL health.

Large projects and compiler setup can need substantial time, memory and storage. Existing compatible tools and cached downloads are reused where possible.

## 📥 Download and install

The installer shows **Create a desktop shortcut**, checked by default. A Start menu shortcut is also created. Clear the desktop checkbox if you prefer to launch from the Start menu.

1. Download **RanoIDESetup-1.0.35.exe** from the [official release page](https://github.com/hrano1000/Rano-IDE/releases/tag/v1.0.35).
2. Compare the download with the release's **SHA256SUMS.txt** if you want to verify its integrity. On Windows, the file's SHA-256 can be checked with a checksum utility or `Get-FileHash`.
3. Open the EXE and choose **Install & open Rano IDE**.
4. The application installs under your Windows user's local Programs directory and creates desktop/Start menu shortcuts.
5. Open **Environment** and complete the setup described below.

The current EXE is **not Windows code-signed**. A checksum identifies the published file but is not a publisher signature. Use the official repository's release assets; do not install repackaged copies from unknown links. A managed computer may require its administrator's approval.

The portable ZIP is optional. Extract the complete archive and open **RanoIDE.exe**, keeping `_internal` beside it. The EXE by itself inside that ZIP is not a complete portable installation.

Reopening an identical installer can reuse the matching installation. Before replacing an installation that is running, save your work and close that copy. A failed/locked installation should preserve the previous installation.

## 🔄 Updates when you open Rano IDE

The **Apple SDK releases** page separates **Current SDK**, **Latest stable release**, and the update status. **Up to date** requires matching recorded Xcode source identities for both build tools. Older installations without a recorded source still show their real iOS SDK version/build, with a verification notice. Offline checks show saved release information rather than claiming it is current. The installed versions are read again after import or rollback; selecting a download never changes the installed version.

Each normal launch checks both the official stable **Rano IDE release** on GitHub and **Apple Xcode/SDK releases**. The check runs once per application session; opening another project window does not repeat it. If an update is available or the installed SDK source needs verification, an update prompt appears before continuing. **Continue** lets you defer; offline or unavailable checks remain clearly labelled and do not permanently lock you out.

- **Update Rano IDE…** downloads the published Windows installer. Its release URL, size and SHA-256 must pass verification. Choose **Run installer…** afterward; save your work and close the old IDE windows before using the updated version. Downloading alone never runs an installer. A changed download is refused. **Cancel download** retains the current app. Prereleases and older versions are not automatically installed.
- **Review SDK update…** opens the Apple SDK release manager. Choose an in-app or browser download, then import the matching `.xip`. Apple sign-in/terms and SDK compiler compatibility still apply. Missing tools can be set up through the same UI.
- **Help → Check IDE and SDK updates…** repeats a fresh check whenever needed. Only published releases can be offered to other users; an unpublished local build is not an available update.

## 🛠️ Set up missing tools inside the app

1. Open **Environment → Automatic setup** and select **Drive for new installations**. Your choice is remembered. Existing build environments stay in their registered locations and are reused; this choice does not move them. Linux tools, SDKs and Linux caches in a new environment use the selected drive. Windows projects, archives, the application and Windows download cache keep their existing locations.
2. Select **Check & install missing tools**.
3. Read the component status and installation output. Follow any normal Windows administrator/restart prompts yourself.
4. After a restart, reopen Rano IDE and run the check again. Existing components are detected so setup can resume.
5. If the SDK is missing, choose **Get iOS SDK from Apple**. The **Apple SDK releases** screen checks Apple’s official release feed and selects the latest stable release explicitly listed for App Store submissions when available. Choose **Download from Apple**, sign in on the embedded Apple page and select the matching full Xcode `.xip`. Alternatively, **Open Apple downloads in your browser** opens the selected release’s official Apple download page in your default browser; download there, then return to **Import downloaded Xcode**. Betas and Release Candidates are labelled separately.
6. Allow the download/import/compiler preparation to finish. Use **Import downloaded Xcode** for an existing `.xip`. Its Xcode product build, read from **Contents/version.plist → ProductBuildVersion**, must match the selected release. The compiler build in Xcode’s Info.plist can differ and is not used to identify the product release. A mismatch shows both build IDs and stops before SDK replacement; download the matching release and import the new file. For example, an RC archive cannot satisfy a selected stable release merely because both say 27.1; **Use the downloaded archive’s release** allows other genuine archives. The complete archive and its device SDK metadata are checked before replacement.
7. Check the environment again before starting your first build.

The supported setup flow includes WSL components, a dedicated Ubuntu environment, Swift/xtool, an isolated Flutter toolchain, LLVM/native tools, iPhone/USB tools, release and asset compilers, and native/JavaScript tooling including Node and CocoaPods. Some native compilers are built from pinned source on the first setup and cached afterward.

**Installing the EXE is the first step; it does not silently complete all development setup.** Apple authentication, license acceptance, Windows administrator approval, restarts and hardware/device trust still need the user's input. No external terminal commands are required for the supported setup flow. Unsupported machine policies, network restrictions or third-party build tools may need separate resolution.

The SDK is private to your PC and is **not included in the installer or redistributed by this repository**. The experimental Windows workflow is not an Apple-supported Xcode replacement and does not grant additional rights to use Apple software. Review [Apple's Xcode/SDK agreement](https://www.apple.com/legal/sla/docs/xcode.pdf).

## 📂 Open a project and use Workbench

Choose **Open project** on Home or in the File menu. You can also reopen a recent project. Selecting a Flutter iOS subfolder resolves the owning Flutter project; a React Native iOS subfolder resolves its owning JavaScript application.

Workbench contains:

- **Top toolbar:** Home, Run, Stop, project, run destination and pane controls.
- **Left:** Project files and file filter.
- **Center:** Application target selector with bundle ID, Build command editor, current source file and Build & Run output.
- **Right:** File information, configuration, build settings and archive controls.
- **Top right:** Appearance selector.

![Workbench in Light mode](docs/workbench-light.png)

Save source edits before building. The editor warns about unsaved changes and files changed outside the editor. Build progress and errors appear in **Build & Run**. **Activity** provides task output; save sanitized logs only after reviewing them.

Choose **Application target** above **Build command**. Native iOS and React Native choices are remembered per project and container. If several apps exist, select one explicitly. **Refresh** rereads available targets; a removed saved target must be selected again. Notification extensions, tests and libraries are not main-app choices. Flutter currently builds **Runner**; additional Flutter app targets are marked unavailable. Swift packages show their configured app. The bundle ID shown is the project's declared ID for the selected configuration, not a provisioning-profile name.

For Flutter device testing, choose **Run App ID** beneath Application target. **Project bundle ID (default)** signs and launches the project's exact ID, overriding old `xcross.bundle_id` choices and inherited `XCROSS_BUNDLE_ID` values for that Run. Select **Team-prefixed development ID** to use the separate development installation. Choices are saved per project. Different IDs have separate app data; the IDE does not delete the other installation. If Apple refuses the selected ID, or only another ID's profile is cached offline, Run stops rather than installing a different app. Initial provisioning still requires Apple online. Read-only development-service lookups get at most three attempts; signing mutations are not automatically replayed. This control does not change archives or App Store distribution.

### 🔐 Development capabilities

Apple-ID provisioning reads the enabled resources returned by Developer Services, including responses without the public capability-type field. Explicitly disabled resources are excluded. The project declares its required capabilities; the IDE checks Apple’s enabled capabilities and the actual provisioning-profile grants before device installation. First-time Sign in with Apple setup explicitly selects **Primary App ID**; already-enabled configurations and groupings are preserved. Apple ID provisioning uses the capability relationship required by Developer Services; API-key provisioning retains the public App Store Connect request format. A rejected capability request stops Run instead of silently installing an app without Apple sign-in, push or another declared capability. Existing cached profiles must also cover the required permissions.

If Apple rejects automatic setup, open **Apple Developer → Certificates, Identifiers & Profiles → Identifiers**, select the exact project bundle ID, enable the required capability and save. To group a new related app with an existing primary App ID, configure that grouping in Apple Developer before Run. Run again online to obtain a fresh profile. **Declared** in Project settings describes source configuration; it does not confirm Apple has enabled it. The IDE does not override existing Apple sign-in groupings.

## ⌨️ Enter your own build command

The **Build command** editor is visible above the source editor in Workbench.

1. Open the intended project.
2. Paste your complete command or multiline script.
3. The editor selects **Use my build command** when text is entered.
4. Choose **Save command** to retain it. **Build project** and Flutter device **Run** also save the current command before executing it.
5. To return to the default, choose **Use the default build**. A blank command uses the default build.

For Flutter device **Run**, the complete script must succeed and produce exactly one iOS app for the selected project. The IDE then signs, installs and launches that completed app using the Workbench device and Run App ID. It does not perform a second default build. Script commands after compilation run before installation. The command's Debug/Release choice controls the launched app even when it differs from the inspector's default. Missing, failed, stale or ambiguous outputs stop Run; an older app is not substituted.

Supported `flutter build ios` / `flutter build ipa` commands work for device Run. A custom `flutter run` command can also supply the supported build options. Select the device in Workbench; unsupported device or compiler flags produce a diagnosis. Custom cloud simulator commands remain unsupported and do not fall back silently.

Commands are saved **per project**, not globally. They run in **Bash in the local WSL environment**, in a separate build copy. They are not PowerShell scripts. Windows-only commands need an appropriate tool or adaptation. User scripts have normal access as the configured WSL user; a build copy is not a security sandbox.

### Flutter example

```bash
flutter build ios --release \
  --dart-define=PUBLIC_WEB_URL=https://example.com
```

Supported Flutter `build ios` / `build ipa` commands are translated to Rano IDE's local iOS compiler. Supported flags include release/debug selection, target, flavor, Dart defines, defines files and build name/number. Unsupported flags are reported explicitly; entering a command does not emulate every Flutter/Xcode option.

### Environment values and a multiline script

```bash
export API_URL="https://api.example.com"

flutter build ios --release \
  --dart-define="API_URL=$API_URL" \
  --build-name=1.1.0 \
  --build-number=2
```

Use your own public client configuration. Never embed a server/admin/service-role secret in an application build; app binaries can be inspected.

### Native iOS / React Native example

```bash
xcodebuild \
  -workspace ios/MyApp.xcworkspace \
  -scheme MyApp \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  archive
```

Replace the workspace/scheme with names that exist in your project. Supported `xcodebuild build` / `archive` selections use the experimental local native adapter, not a macOS Xcode executable. Choose an application target in Project settings when the workspace has multiple applications. Rano IDE manages output directories; export/upload commands and arbitrary Xcode options are not supported by this adapter.

### SwiftPM application example

```bash
swift build -c release
```

For an xtool-compatible SwiftPM application, this uses the local app build path. A successful unrelated shell command is not proof that an iOS application was created.

## ⚙️ Build settings, Dart defines and scripts

Open **Project settings** in Workbench. Flutter settings include a Build tab and **Signing & Capabilities**. Select the application directly in **Workbench → Application target**; native settings also link back to that control.

For Flutter configuration, you can:

- Select a **JSON/JSONC** file containing Dart define values.
- Use **Map JSON values** to map named Dart defines to JSON pointers.
- Use **Use Supabase configuration…** to select a compatible configuration file and map its public client values.

For example, a configuration file may contain:

```json
{
  "vars": {
    "NEXT_PUBLIC_SUPABASE_URL": "https://YOUR_PROJECT.supabase.co",
    "NEXT_PUBLIC_SUPABASE_ANON_KEY": "YOUR_PUBLIC_CLIENT_KEY"
  }
}
```

Map `/vars/NEXT_PUBLIC_SUPABASE_URL` to `SUPABASE_URL` and `/vars/NEXT_PUBLIC_SUPABASE_ANON_KEY` to `SUPABASE_ANON_KEY`, or use the preset. Only selected values become Dart defines. Project configuration is read again on later builds, so changes do not require pasting fixed values into the application.

**Before build** and **After build** select optional Bash `.sh` files:

- **Before build:** Runs preparation commands before compilation.
- **After build:** Runs only after a successful build.
- A failed hook stops the archive workflow; it should not silently claim a complete release.

Hooks run in separate processes. An `export` inside a before-build hook does **not** change the parent build process's environment. Put exports and the build command together in the Workbench command editor, or use the supported configuration/defines-file mapping. Use hooks to generate files or perform other preparation that survives the process boundary.

Relative monorepo configuration and declared local dependencies are preserved inside the staged checkout where supported. Files outside the copied checkout, linked source directories and unsupported tools can still require adaptation.

## 🔄 Check and update dependencies

Use the new **Dependencies** menu in the top menu bar:

1. **Check project dependency updates…** opens the current project's package maintenance dialog.
2. **Check updates** reports package versions in a separate check workspace. The original source manifest and lockfile are retained.
3. **Preview compatible updates** shows the package manager's update plan or compatible version report.
4. **Apply updates** is enabled after a successful preview. It backs up the previous manifests and lockfiles, then applies compatible updates to the current source project. Rebuild and test afterward.
5. **Cancel operation** stops a running package operation. Any saved backup remains available.

Supported update actions: Flutter/Dart `pub`, npm, pinned pnpm, pinned Yarn Classic, and Swift packages with `Package.swift`. Existing version constraints are respected; incompatible major upgrades are not applied automatically. Modern Yarn and native-container dependency updates without `Package.swift` are not covered by this action yet. JavaScript package update actions skip installation scripts; the normal build resolves dependencies afterward. A JavaScript monorepo can share one lockfile, so that lockfile may change even when updating one app.

Backups are saved privately under the app's **dependency-backups** folder, grouped by project and date/time. A failed update retains its backup and is not automatically repeated.

**Check / repair build tools…** opens the supported toolchain setup/repair flow. Compiler versions are pinned for compatibility; reviewed compiler updates arrive with Rano IDE releases. **Update iOS SDK…** opens **Apple SDK releases**, also available directly in Environment. It checks Apple automatically when opened, reusing the last check for up to one day; **Check releases** refreshes immediately. Offline results show the saved check date and retain manual import. Downloads may require Apple sign-in and license acceptance; there are no guessed or unauthenticated direct download links. Import updates both Swift and Flutter SDKs for the selected WSL account, even when they are already installed. Both replacements must pass health and source-identity checks; failure restores the previous SDKs. Retrying recovers an interrupted replacement. The actual source Xcode and SDK build IDs are retained locally. Existing IPAs retain their original SDK: build a new archive afterward. Finish other project windows’ builds first, and keep at least 40 GB free in WSL while old SDKs are retained. A newer SDK can require a reviewed compiler update and does not guarantee App Review eligibility. Package updates and compiler compatibility are different: installing a newer package does not add a missing native implementation.

Package command references: [Dart package updates](https://dart.dev/tools/pub/cmd/pub-upgrade), [npm updates](https://docs.npmjs.com/cli/v11/commands/npm-update/), [pnpm outdated reports](https://pnpm.io/cli/outdated), and [Swift package commands](https://docs.swift.org/latest/documentation/userdocs/commands/).

## 📚 Rano IDE help and official links

**Help → Rano IDE documentation…** opens the built-in, topic-based user guide, including setup, Workbench, commands, dependencies, devices, archives and delivery. The guide works without opening an external documentation site.

**Help → Official Rano IDE GitHub** opens this official repository. **Report a problem** opens our issue tracker. The About page uses the same Rano IDE links. Third-party license and source-access notices remain included.

## 🧩 Dependencies, plugins and assets

Each project resolves its own declared dependencies and versions. Shared tool installations and download caches can be reused, but two projects may legitimately require different package versions and their own native build outputs.

Flutter builds resolve Dart packages before preparing native plugins. React Native builds resolve JavaScript packages, install native dependencies and perform the supported code-generation/bundling steps. Native Swift dependencies retain the project's declared selection and available lockfile pins.

Only empty folders declared as Flutter asset directories are preserved in the separate build copy. Unreferenced empty folders are skipped. Generated/ignored folders still follow the staging exclusion rules.

**Flutter native preparation is automatic for supported packages.** Just choose **Build** or **Archive**. No Project Settings entry is required for the reviewed releases below; the settings table shows **Automatic on build**. The IDE preserves your actual plugin code, privacy resources and relevant locked native dependency versions in the separate build copy. It does not change your Pub cache, drop plugins or silently upgrade your project.

| Newly covered package | Reviewed release |
| --- | --- |
| `disk_space_plus` | 0.2.6 |
| `flutter_inappwebview_ios` | 1.1.2 |
| `flutter_local_notifications` | 18.0.1 |
| `flutter_secure_storage` | 9.2.4 |
| `video_thumbnail` | 0.5.6 |

Existing reviewed native adapters remain available. Unknown or modified releases stop with the affected package and reason, rather than an instruction to fill in an unusable settings field. Use **Help → Official Rano IDE GitHub** for IDE updates or **Dependencies** to preview compatible package updates. Advanced developers can still choose a complete matching SwiftPM package under **Advanced native package overrides**. These adapters do not provide universal CocoaPods or storyboard conversion.


The app's automatic setup installs its supported tooling. It does **not** guarantee that every third-party plugin, CocoaPods package, custom command or macOS-only executable can be installed or compiled on Windows. An unsupported dependency needs a compatible implementation or an explicit adapter.

Messages such as **“newer versions available”** from package resolution are not automatically a failed build. Read the failing phase and the actual compiler error before changing dependency constraints. Do not upgrade every package merely to remove informational notices.

For supported icon catalogs, the pipeline uses your project's original artwork and can generate missing sizes from valid source artwork in a temporary copy. It preserves required icon metadata and device families and checks compiled output. It does not invent a replacement logo when suitable artwork is missing. Unsupported formats/variants must be corrected or adapted.

## 📱 Build and run on an iPhone

For the implemented Flutter/SwiftPM development workflows:

1. Complete environment setup and the appropriate development signing login.
2. Connect and unlock your iPhone.
3. Complete Apple's normal **Trust** and **Developer Mode** steps on the phone yourself.
4. Select the detected iPhone in the run destination menu.
5. If offered, select **Connect iPhone** to connect that Apple USB device to the configured WSL environment. Windows may ask for administrator approval.
6. Select **Run**. The supported path builds, signs, installs and launches the development app.
7. Flutter Debug sessions expose **Hot reload** and **Hot restart** where supported.

**Release** is the default Flutter build configuration; **Debug** is optional for development. An unsigned IPA cannot simply be installed on an iPhone. Development signing and App Store distribution signing are different workflows.

Windows does not run Apple's local iOS Simulator. The Simulator setup entry explains that limitation. The optional **Appetize** cloud-iPhone integration uses your own external provider account and supported simulator artifacts; provider quotas/prices apply. It is not required for local builds or App Store delivery.

## 📦 Create and view archives

Choose **Product → Archive** or **Archive** in Workbench to build a new local release archive. When the build finishes, the organizer displays its app identity, version/build, timestamp, SDK metadata and available matching symbols. Release symbols are collected automatically from the exact IPA/app and copied into a verified managed cache. Deep Windows paths are supported. The build output lists symbols that could not be recovered from stripped binaries.

To see builds you already have, choose **View → Archives**. Viewing archives does **not** rebuild the project.

The organizer contains:

- **Local archives:** Select an archive, inspect its details, open its folder or begin distribution.
- **Release IPAs:** Select an existing signed export and inspect/upload it.
- **App Store account:** Connect your organization's App Store Connect API credentials.
- **Delivery receipts:** Review saved delivery states and check a selected delivery later.

Archives, release IPAs and receipts are associated with the current project. Existing history is recovered automatically when its metadata/source links identify the project reliably. Ambiguous records are kept rather than shown under the wrong project; manual import/association remains available when automatic identification is insufficient. Imports copy/record supported artifacts without rebuilding their source.

## 🔏 Set up signing and distribute

You need your own Apple Developer/App Store Connect access, an app record with the correct bundle ID, and signing assets authorized for the app and its extensions.

1. Select a completed archive.
2. Open **Signing setup**.
3. Connect the required App Store Connect API account using your **Key ID**, **Issuer ID** and `.p8` key in the app's secure account UI.
4. Use **Retrieve existing assets**, **Set up automatically**, or manual import as appropriate. Automatic creation may require additional Apple permissions. Existing certificates are useful only when their matching private keys are available; Apple cannot return a lost private key.
5. Confirm the distribution certificate, team, expiration and profiles for the app and extensions.
6. Select **Done**, then **Distribute App…**.
7. Choose **App Store Connect** or **Export App Store IPA locally**. Inspect the version/build and continue.
8. Choose an export location. The signer works on a separate copy and verifies the result. The source archive is retained.

Saved credentials and valid signing assets are reused. You normally do not repeat setup for every upload. New bundle IDs/extensions, changed capabilities, expiry, revoked assets, different teams or lost credentials can require new setup.

For App Store Connect delivery, select the IPA in **Release IPAs** and use **Check before upload** to find the matching Apple app and check its release and build number. Review the result, then select **Upload…** and confirm the delivery.

### 🔎 Review permission descriptions

1. Open **Archives & Distribution → Release IPAs**. Select an export and click **Check before upload**. On an older saved IPA this also refreshes its checks.
2. Choose **Review permissions**. For each relevant app or extension, explain exactly what the person can do with the requested access. For example, an expense app that uses the camera to attach receipts could say “Photograph a receipt to attach it to this expense.”
3. Leave unrelated fields blank. An unused library may still contain an access request. Check whether the library can be configured or removed, then rebuild if needed. For photos and health data, describe only the access the app actually uses.
4. Choose **Fix and re-sign copy**. This requires the matching distribution identity and profiles in **Signing setup**. Check the new IPA, verify its destination and build number, then confirm delivery when ready. A signed copy does not replace a build already sent to Apple.

On future exports, Rano can restore missing text from the bundle's development-language **InfoPlist.strings** or a description you chose to remember on this PC. Updating the project's actual permission descriptions remains the best way to share them with other developers. These checks cannot determine the reason for access, enable capabilities or complete the App Store privacy questionnaire.

Apple's membership requirements, app-record rules, permissions, agreements and signing restrictions still apply. Rano IDE does not bypass those controls.

## ☁️ Upload output and delivery receipts

**Upload output** shows stages such as metadata inspection, release-version checks, checksum computation, upload/file record creation, chunk transfer, checksum/completion acknowledgment and subsequent Apple processing state.

Transfer completion means Apple received the file. **Processing** means Apple has not completed build validation yet. **Complete** is not App Review approval and is not public release.

Receipts preserve available upload and file identifiers. While the organizer is open, Rano checks a pending delivery at increasing intervals until a terminal result, error or cancellation. Use **Check selected delivery** to refresh an older receipt. A verified IPA can still be processing on Apple's servers. A warning alone does not establish the reason for a delay.

If Apple reports **90683**, review the missing key on the receipt. For an app that needs location only while in use, keep an accurate `NSLocationWhenInUseUsageDescription` and rebuild from source with the supported geolocator adapter. If your app needs Always access, describe that use accurately in `NSLocationAlwaysAndWhenInUseUsageDescription`. Changing an archive's build number will reuse its compiled code. See the [location and delivery notes](docs/AUDIT-1.0.32.md).

Interrupted or uncertain submissions are **not automatically re-uploaded**. Check the existing receipt and App Store Connect before creating a duplicate upload. Apple may return final warnings/errors after a transfer that initially succeeded.

## 🔢 Versions and build numbers

Rano IDE's **1.0.35** version is separate from your application's version.

- Flutter normally gets app version/build from `pubspec.yaml` and supported build overrides.
- Native Xcode projects use their selected configuration's marketing/build settings.
- The distribution dialog offers explicit **Version** and **Build number** fields for the export copy.
- **Manage build number automatically** checks occupied build numbers and adjusts on a clash; it should not increment every build unnecessarily.

Increasing the build number does not reopen an Apple release train whose marketing version is closed. If Apple reports **90186 / 90062**, select a higher marketing version as required and create/export a corresponding new build. Changing the desktop version never changes your app's release train.

## 🪟 Multiple projects and appearance

Use **File → New Window** or **Open Project in New Window** to work on another project. Use **Window** to switch workbenches. Each project window has its own files, unsaved edits, output, build state, destination and organizer. Accounts/signing assets and appearance preferences are shared where appropriate.

The top-right selector offers **System**, **Light** and **Dark**. System follows Windows and is the default on a fresh installation. A manual choice is saved and applied across project windows.

![Workbench in Dark mode](docs/workbench-dark.png)

## 🧹 Clean builds, updates and backups

Use **Product → Clean Build** to remove managed build data before rebuilding. Read the scope and selected options before confirming. Dependency caches, saved archives and exported IPAs are separate choices where offered; deleting generated builds is different from deleting an archive you want to retain.

Cleanup does not remove builds from Apple, revoke certificates or uninstall your app from an iPhone. Do not use it as a substitute for diagnosing a compiler error. Externally imported artifacts and user source directories are outside the normal managed cleanup scope.

For an update, download the new official installer, save your work and close the installation being replaced. Earlier desktop project/account storage is retained so renaming to Rano IDE does not require importing every artifact again. Back up important source projects, archives and signing material independently.

Protected credentials are tied to the Windows user account. Copying an encrypted profile to another PC/user is not a reliable signing-key backup. Use supported secure backup/export options and store them privately.

## 🩺 Troubleshooting

| What you see | What to check |
| --- | --- |
| WSL connection needs attention | Open **Environment → WSL health… → Reconnect and check**. Installed SDKs, tools and projects are retained. Review **Update WSL…** if offered. |
| Missing WSL/toolchain/SDK | Open **Environment → Automatic setup**, check/install missing tools and import the SDK. Follow restart/admin prompts yourself. |
| First setup or dependency stage takes a long time | Read the current phase/output. First-time source compiler builds and package downloads can be slow; later runs reuse caches. Do not start another concurrent build to guess whether the first is active. |
| Package/plugin not supported | Check the named package/version and native implementation. A compatible package/adapter may be needed; `pub get` alone cannot supply a missing native compiler feature. |
| Unsupported storyboard/XIB/Metal/Core Data resource | The general native compiler does not support that resource yet. Use a compatible project configuration/implementation or wait for a verified adapter. Do not delete functional resources merely to force a build to pass. |
| Build workspace preparation fails | The default command does not cause this error. Read the affected file and reason in Build & Run. Version 1.0.2 and later handle long Windows paths, exclude generated monorepo caches and keep partial copies cleanable. Use **Product → Clean Build** for damaged copies; resolve a reported disk-space or access issue before retrying. |
| Custom command fails | Confirm the selected project, Bash syntax, relative paths, installed tools and supported flags. Put required environment values in the same script as the build or use configuration mappings. |
| Archive list is empty | Ensure the selected project actually completed an archive build. A failed build creates no new archive. **View → Archives** only displays existing history. |
| Certificate/profile validation fails | Check team, private-key availability, expiry, bundle/extension IDs, certificate authorization and capabilities in **Signing setup**. |
| Upload button is disabled | Select a release IPA, connect the App Store Connect account and click **Check before upload**. Read the result in **Upload output**. |
| Apple requires an updated agreement | The Apple Account Holder reviews pending terms on the Apple Developer account page or in **App Store Connect → Business → Agreements**, then retries the check. |
| Duplicate/conflicting build | Check the existing version/build in Apple and use the explicit or automatic build-number controls. Do not submit the same occupied combination again. |
| Closed release train: 90186 / 90062 | Use a marketing version higher than the approved/closed version as Apple requires; a build-number-only change is insufficient. |
| Missing icons: 90022 / 90023 / 90713 | Check original artwork, required sizes, device-family declarations and app-icon metadata. Build a fresh corrected artifact and inspect it before another upload. |
| Invalid `Assets.car`: 90562 | Review catalog compilation/validation output. Use the current supported compiler and build a new artifact; do not substitute an empty/fake catalog. |
| Upload interrupted or outcome uncertain | Save/review sanitized output and the retained receipt. Check Apple before retrying. Automatic mutation retries are deliberately avoided. |
| Apple stays in Processing | Review App Store Connect's build details, errors/warnings and account email. Check the receipt again later. If prolonged, contact Apple with the app/version/build and sanitized upload details; avoid repeatedly uploading the same file. |
| iPhone missing or Run fails | Unlock/trust the device, enable Developer Mode as required, verify USB forwarding and development signing, and use a workflow whose Run support is implemented. |

When reporting a problem, include the Rano IDE version, Windows version, framework/tool versions, failing stage, sanitized error text and a safe screenshot. Never attach private keys, tokens, passwords, full signing backups or your entire private project. See [SECURITY.md](SECURITY.md).

## 🔐 Privacy, licensing and verification

Builds run locally through WSL in separate project copies. Rano IDE does not require a backend service hosted by us. Apple API keys and distribution private keys are stored using Windows current-user protection. Local archives, caches and logs can contain sensitive project information; protect them like your original project.

Your computer contacts external services when required: tool/package providers for downloads, Apple for SDK/account/signing/delivery operations, and Appetize only when you choose its integration. Uploading an IPA to Apple sends the compiled application and its assets to Apple. Building locally does not automatically upload it.

Rano IDE is **freeware with private application source**. Included/downloaded third-party components retain their licenses and source-access rights. Qt is dynamically packaged so compatible libraries can be replaced and modified-library debugging remains permitted. Some independent backend scripts/patches are source-available under their own licenses. Keeping application source private is not a promise that executable contents or embedded helper scripts cannot be inspected.

Read [LICENSE](LICENSE), [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [DEPENDENCY_SOURCE_ACCESS.md](DEPENDENCY_SOURCE_ACCESS.md). Apple SDKs, project sources, credentials, signing profiles and developer build caches are excluded from the published release assets.

Read the [1.0.31 Flutter TTS adapter notes](docs/AUDIT-1.0.31.md), the [1.0.24 USB connection notes](docs/AUDIT-1.0.24.md), the [1.0.23 App Store Connect notes](docs/AUDIT-1.0.23.md), and the [1.0.21 audit](docs/AUDIT-1.0.21.md) for verification details and limitations.

For 1.0.14, the shared bundle generator writes standard Xcode product identity fields from the matching verified SDK import before signing. This corrects the omission left in 1.0.13's report-only metadata change. The actual Linux compiler and host remain separately recorded; no macOS host or stable build identifier is invented. **Check before upload** and the UI delivery guard reject missing, testing, conflicting and known unaccepted beta identities before transfer. **Release IPAs → Export details…** exposes the generated fields. Existing IPAs are unchanged; create a new archive to use the fix. Local verification does not establish Apple App Review acceptance of a new build. Transfer/signing and asset compilation implementations remain unchanged. The earlier WSL recovery protections and documented project/setup limitations remain applicable.
