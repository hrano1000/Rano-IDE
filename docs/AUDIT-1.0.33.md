# Rano IDE 1.0.33 · Permission checks before delivery

## What gets checked

Rano inspects supported App Store IPAs regardless of the original build framework. It checks a set of known iOS permission descriptions for empty values, invalid types, unresolved build variables and common placeholders. It looks for native API references in the main executable, bundled frameworks and app extensions, then reports the affected bundle identifier and key. Previously cached checks must be refreshed.

Signals include camera and microphone access, location, speech, contacts, Face ID, Bluetooth, motion, photo library access, tracking authorization, calendar events, reminders, media library access, local network discovery, Siri and NFC. Some APIs need a developer decision. For example, a Photos request may allow saving only or reading, and a HealthKit request may read or write. A reference in a library does not establish that the app requests access at runtime.

## How repair works

The export step looks for a usable description in the same bundle's development-language InfoPlist.strings, or an explanation remembered locally for the same signing team, app and target. It only fills a detected gap in the separate export copy. Existing valid descriptions take priority. Selecting **Review permissions** lets you supply missing explanations before delivery. A new local copy goes through distribution signing and IPA checks, and the organizer stops for your review.

The repair does not change the source project, original archive, original IPA, App IDs or entitlements. For an unused Always Location request from a supported foreground-only geolocator configuration, rebuild the source project to remove the request. Adding a permission string does not remove compiled code.

## Verification and limits

Local regression coverage uses synthetic releases, separate app and extension targets, saved text scoped to different teams, existing descriptions, localized development strings and the organizer's repair workflow with a simulated signer. No production account or upload is required by these tests.

Static inspection cannot find every dynamic call, distinguish every access level or evaluate the accuracy of translations. Confirm the feature and explanation on a device. Apple's processing and App Review remain separate. See Apple's [protected resource guidance](https://developer.apple.com/documentation/uikit/requesting-access-to-protected-resources) and [EventKit guidance](https://developer.apple.com/documentation/eventkit/accessing-the-event-store).
