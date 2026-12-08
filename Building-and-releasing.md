# Building and releasing

JDK 17, the Android SDK (compile SDK 36), the Gradle wrapper.

```
./gradlew :app:testDebugUnitTest :app:assembleDebug
./gradlew :app:assembleRelease :app:bundleRelease
```

Outputs are named `Tattletale-<debug|release>-<version>-<UTC time>.apk/.aab`. The version comes from `VERSION`; versionCode is major×10000 + minor×100 + patch.

## Signing

Release builds are signed from outside the repository, found in this order:

1. `$TATTLETALE_SIGNING_PROPERTIES`
2. `~/.config/tattletale/keystore.properties`
3. `~/dev/keys/tattletale-signing.properties`

with `storeFile`, `storePassword`, `keyAlias`, `keyPassword`. Without one, the release build is unsigned rather than broken. Never commit signing material.

## Releasing

1. Bump `VERSION`, add a section to `RELEASE_NOTES.md`.
2. Build, then `apksigner verify --print-certs` the APK.
3. `shasum -a 256 Tattletale-release-*.apk Tattletale-release-*.aab > SHA256SUMS.txt`
4. `gh release create v<version> <apk> <aab> SHA256SUMS.txt --notes-file <notes>`

## A second copy

`./gradlew :app:assembleDebug -PidSuffix=.second` installs beside the first, to compare per-app values (Android ID, Widevine ID) between two apps.
