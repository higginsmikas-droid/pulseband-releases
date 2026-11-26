# PulseBand releases

Public downloads for the PulseBand Android app.

This repository holds **release packages only**. It does not contain app source code, signing keys, or other secrets.

## Latest APK

[Download the latest PulseBand APK](https://github.com/higginsmikas-droid/pulseband-releases/releases/latest/download/PulseBand.apk)

That link always points at the newest release’s `PulseBand.apk` asset.

## Publishing a new version

1. Build and **sign** the APK as usual (do not commit the keystore or `key.properties`).
2. Create a new GitHub release tagged like `v1.0.15`.
3. Upload the signed APK as a release asset named **exactly** `PulseBand.apk`.
4. The “latest” download URL above will then serve the new file. The website download button uses that same URL.

Do not add source code, certificates, or passwords to this repository.
