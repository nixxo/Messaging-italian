# Messaging

The SMS and MMS app of GrapheneOS.
It started out as the AOSP Messaging app and is being rewritten in Kotlin and Jetpack Compose.

![GrapheneOS Messaging Screenshot](docs/screenshots.webp)

## Checks

Pull requests have to pass these:

```sh
./gradlew ktlintCheck :app:detektDebug
./gradlew :app:testDebugUnitTest
./gradlew :app:connectedDebugAndroidTest
```

CI also enforces a minimum test coverage, see [`build.yml`](.github/workflows/build.yml).

## Italian localization fork

- `main` mirrors upstream `GrapheneOS/Messaging` and is not built for releases.
- `ita-loc` contains localization/build configuration and is the Weblate target. It is the repository default branch.
- Release APKs are built only from commits based on an exact upstream release tag commit.
- Increasing `val modVersion` in `app/build.gradle.kts` on `ita-loc` builds, tags, and publishes a release (`v<upstream>-it.<modVersion>`). Translation updates do not trigger releases.
- The daily `Sync upstream and release` workflow fast-forwards `main` and merges new upstream release tags into `ita-loc`, then builds and publishes the modded release.
- Release identity: application id `io.github.nixxo.gos.messaging`, release name `Messaging IT`, debug name `Messaging IT d`.
