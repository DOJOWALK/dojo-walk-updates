# DOJO WALK Manage — App Updates

This public repository hosts only Android app update metadata and downloadable APK releases. The Flutter application source and signing credentials remain in the private app repository.

## Update metadata

The installed app reads:

`https://raw.githubusercontent.com/DOJOWALK/dojo-walk-updates/main/version.json`

The current metadata file is the installed baseline (`1.0.1`, version code `2`). When the private app repository publishes a tagged release, its GitHub Actions workflow updates this file with the new version name/code, APK URL, APK size, SHA-256 digest, release notes, and force-update flag.

## APK releases

Each APK is attached to a GitHub Release, for example:

- Release tag: `v1.0.2`
- APK asset: `Dojo-Walk-Manage.apk`

Do not commit APK binaries directly to this repository.

## Security

- Never upload Flutter source code, keystore files, passwords, API keys, or GitHub tokens here.
- The app verifies the APK SHA-256 digest from `version.json` before installation.
- Android also checks that the APK package name and signing certificate match the installed app before opening the system installer.
- Android installation remains user-confirmed; this update mechanism does not silently install APKs.
