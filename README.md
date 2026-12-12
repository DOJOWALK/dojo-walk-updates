# DOJO WALK Manage — App Updates

This public repository hosts Android app update metadata and downloadable APK releases only. Flutter application source code and signing credentials remain in the private app repository.

## Production update channel

The installed production app reads:

`https://raw.githubusercontent.com/DOJOWALK/dojo-walk-updates/main/version.json`

Current production metadata: **1.0.2** (version code **3**).

Each production APK is attached to a GitHub Release and referenced by `version.json`. The metadata includes the version name/code, official APK URL, APK size, SHA-256 digest, release notes, and force-update flag.

## Test update channel

Test builds use a separate metadata URL:

`https://raw.githubusercontent.com/DOJOWALK/dojo-walk-updates/main/test-version.json`

The test metadata file is created or updated only when the private app repository's workflow is manually run with **publish_test_update** enabled. It points to a test-only GitHub Release, which is marked as a **pre-release**. Test metadata and releases are separate from production `version.json` and production releases.

A test APK should be installed only on a device intentionally enrolled in the test flow. Do not use test metadata as the production update feed.

## APK releases

Production releases use tags such as `v1.0.2` and contain the asset `Dojo-Walk-Manage.apk`.

Test releases use tags such as `test-v1.0.4-run170` and are marked as pre-releases. Do not commit APK binaries directly to this repository.

## Security

- Never upload Flutter source code, keystore files, passwords, API keys, or GitHub tokens here.
- The app verifies the APK SHA-256 digest from the selected metadata file before installation.
- Android also checks that the APK package name and signing certificate match the installed app before opening the system installer.
- Android installation remains user-confirmed; this update mechanism does not silently install APKs.
