# Dojo Walk Manage — App Updates

This public repository contains update metadata and downloadable Android APK releases only.

## Update metadata

The app will read:

`https://raw.githubusercontent.com/DOJOWALK/dojo-walk-updates/main/version.json`

We will add `version.json` after confirming the installed app's current version and Android package/signing details. Do not add placeholder APK URLs or hashes.

## Releases

Each published version will be attached to a GitHub Release, for example:

- Release tag: `v1.0.1`
- APK asset: `Dojo-Walk-Manage.apk`

## Security

- Never upload Flutter source code, keystore files, passwords, API keys, or GitHub tokens here.
- APK authenticity will be checked in the app using the expected signing-certificate fingerprint.
- APK SHA-256 will be used to detect download corruption.
