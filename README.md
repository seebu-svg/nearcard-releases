# NearCard for Android — releases

Direct APK downloads for [NearCard](https://nearcard.me), the proximity networking
app that hands over your card when you walk up to someone.

**Latest build:** [nearcard.apk](https://github.com/seebu-svg/nearcard-releases/releases/latest/download/nearcard.apk)
(release notes for every version are on the [releases page](https://github.com/seebu-svg/nearcard-releases/releases)).

## Installing

1. Tap the link above and let the download finish.
2. Open the file. Android asks you to allow installs from this source — confirm once.
3. Launch NearCard and create your card.

No Play Store account and no side-loading tooling needed. The app asks for
Bluetooth and notification permissions on first use, because discovery runs on
the radio.

## Versioning

The tag is the app version, e.g. `v0.3.0` matches `version: 0.3.0+3` in the app.
The asset is always named `nearcard.apk` so the `latest/download` link above
never goes stale. Each release also ships `nearcard.apk.sha1` with the checksum
of the binary.

## Signing

All builds here are signed with the same NearCard release key, so an update
installs over the old one without losing your card or contacts. Builds handed
out before this key existed were debug-signed and cannot be updated in place —
uninstall those first.
