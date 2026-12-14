# Rano IDE 1.0.32 · Location permissions and Apple delivery

## Flutter builds

For the Flutter Runner target, Rano checks the app's location reasons and background modes. If the project specifies only When In Use access and uses a recognised geolocator Apple package layout, the IDE sets the plugin's own `BYPASS_PERMISSION_LOCATION_ALWAYS=1` definition in a private build copy. The Swift package fingerprint changes so the compiler can rebuild the plugin. The plugin's privacy manifest and the original package files are preserved.

This applies to the reviewed Swift package layouts in geolocator_apple 2.3.14 and 2.4.1–2.5.0. Rano leaves custom manifests and user-selected package overrides alone. It does not add purpose descriptions, change a background location declaration or grant location permissions. Check custom build settings and third-party frameworks separately.

The permission handler from geolocator_apple 2.3.14 was compiled for iOS ARM64 with the Apple SDK. The foreground configuration retained the When In Use request and excluded the Always request. The original configuration retained both. This check covers the plugin's permission handler, not a complete application or App Review decision.

## Before delivery

Use **Archives & Distribution → Release IPAs → Check before upload**. The check looks for the Always request selector in the main executable and embedded frameworks and compares it with the main Info.plist. This is an advisory check. A reference does not establish that the app calls the API. Other privacy requirements, nested apps and extensions need independent review.

## After delivery

**Delivery receipts → Check selected delivery** reads the current Apple upload status. Recognised privacy key names from Apple's 90683 messages are retained in diagnostics without copying provider messages. A completed file transfer and a pending build can coexist. Open **TestFlight → Build Uploads** for Apple's current result. Rebuilding the app cannot change a file Apple already received.

The build upload and file completion requests were checked against Apple's App Store Connect API 4.6.1 specification. Rano does not retry uploads automatically. Apple controls processing time.

- [Apple build upload statuses](https://developer.apple.com/help/app-store-connect/reference/app-uploads/build-upload-statuses/)
- [Apple location authorization guidance](https://developer.apple.com/documentation/bundleresources/choosing-the-location-services-authorization-to-request)
- [Geolocator setup](https://pub.dev/packages/geolocator)
