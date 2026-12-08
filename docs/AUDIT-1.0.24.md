# Rano IDE 1.0.24

The iPhone connection flow now classifies `usbipd` attach failures instead of reporting every failure as a WSL 2 problem. A Windows-held or busy iPhone directs the user to close Apple Devices, iTunes, or other phone-management software and retry. An unregistered distribution points to WSL health; other errors retain a general USB/WSL recovery message.

## Verification

- The complete desktop suite passed **858 checks**, with **27 platform or opt-in checks skipped**.
- A live Windows USB check with usbipd-win 5.3.0 reproduced `Device busy (exported)` for the connected Apple Mobile Device USB Composite Device. Both configured Linux distributions were running on WSL 2. usbipd reported that Windows software still held the device, confirming that this case must not direct users to restart WSL.
- The new regression checks verify the busy-device guidance, WSL-registration guidance, and that a busy-device result does not proceed to WSL transport preparation.
- The release excludes Qt WebEngine's debug-only resource packs, which are not used for normal browser rendering. The packaged cloud-browser and SDK/setup UI smoke checks verify that the regular WebEngine resources remain sufficient.
- A credential-pattern scan of the installer, portable ZIP, and backend-source ZIP found no account, signing, or user-project credentials. Normal WebEngine resource packs are retained.
- The owner confirmed through the Workbench UI that the new busy-device message appears and correctly identifies Windows as holding the phone.
- This environment did not validate a successful physical iPhone attach: the Windows process still held the phone during the check. Close Apple Devices, iTunes, or other software using the phone, then retry Connect in Rano IDE.
- No Apple submission, signing, archive, IPA, or upload implementation was changed for this update.
