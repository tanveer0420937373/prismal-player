# Prismal Player

Offline-first native Android music player with a Liquid Glass interface.

> **Repository bootstrap:** the Android source archive still needs to be uploaded to this empty repository. The CI workflow below is prepared for the project; it will run automatically after the full source tree (including `gradlew`, `app/`, and Gradle files) is pushed.

## Project

- Package: `com.tanveer.prismal`
- Kotlin + XML Views + ViewBinding
- MVVM, StateFlow and coroutines
- AndroidX Media3 ExoPlayer + MediaSessionService
- minSdk 24, targetSdk 35, compileSdk 35
- JDK 17, Gradle 8.9, Android Gradle Plugin 8.7.3
- Liquid Glass dependency: `com.github.QWEA0:liquidglass:v2.0.11` via JitPack

## CI and APKs

The GitHub Actions workflow runs JVM unit tests, then builds debug and release APKs. Both APKs are uploaded as workflow artifacts. A push of a version tag such as `v1.0.0` publishes the APKs as a GitHub Release.

- Debug APK: installable for testing.
- Release APK: unsigned by default. Configure repository Actions secrets to sign it.

### Optional release signing

Add these repository secrets under **Settings → Secrets and variables → Actions**:

| Secret | Value |
|---|---|
| `KEYSTORE_BASE64` | Base64-encoded release keystore |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias |
| `KEY_PASSWORD` | Key password |

Never commit the keystore or passwords.

## Local build

Requirements: JDK 17 and Android SDK platform 35.

```bash
./gradlew testDebugUnitTest
./gradlew assembleDebug
./gradlew assembleRelease
```

APK output paths:

- `app/build/outputs/apk/debug/app-debug.apk`
- `app/build/outputs/apk/release/app-release.apk` (signed), or `app-release-unsigned.apk`

## Verification

The supplied source archive contains 31 JVM unit tests. Compilation and tests must be confirmed by the first successful GitHub Actions run. Physical-device/emulator behaviour is not claimed as verified.
