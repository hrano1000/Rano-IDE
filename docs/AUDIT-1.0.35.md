# Rano IDE 1.0.35 · Communication Notifications

Rano preserves the Boolean Communication Notifications entitlement from a Flutter Runner's selected build configuration in the built application and archive. If a development or App Store profile lacks the grant, signing identifies the affected app or extension and its bundle ID. Signing setup looks for a profile that grants the capability for that target.

Enable **Communication Notifications** for the relevant App ID in **Apple Developer → Certificates, Identifiers & Profiles → Identifiers**. Then retrieve or regenerate its provisioning profile. For an App Store export, open **Signing setup** and retrieve the updated profile or import the downloaded App Store profile. For device Run, refresh the development profile by running online.

The capability is configured in the Developer portal. Rano uses the app's existing intent declarations and notification code. [Apple's implementation guide](https://developer.apple.com/documentation/usernotifications/implementing-communication-notifications) · [Supported iOS capabilities](https://developer.apple.com/help/account/reference/supported-capabilities-ios)
