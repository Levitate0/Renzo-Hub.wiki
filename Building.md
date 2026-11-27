# Building Renzo Hub

Everything is built with the Gradle wrapper in the repository root. One tree
produces both the Android APK (phone, tablet and TV) and the Windows desktop
app.

## Requirements

| What | Version / notes |
|---|---|
| JDK | **21** to run Gradle. The Kotlin 2.4 Gradle plugin and AGP 8.13 both need it. The code itself compiles to Java 17 bytecode. |
| Android SDK | Platform **android-36** (compileSdk and targetSdk are 36, minSdk is 24). |
| Gradle | Supplied by the wrapper (8.14.3). |
| Disk / RAM | The build runs with `-Xmx4g` (see `gradle.properties`). |

For the Windows installer only (see [below](#the-windows-installer)):
`makensis` (NSIS), `osslsigncode`, `curl`, `unzip` and a JDK 21 `jlink`. The
installer is cross-built, so these can run on Linux.

### Pointing Gradle at JDK 21

`gradle.properties` deliberately does not set `org.gradle.java.home`, so the
tree stays portable. Either:

- run Gradle with `JAVA_HOME` set to a JDK 21, or
- add `org.gradle.java.home=<path to your JDK 21>` to your **user-level**
  `~/.gradle/gradle.properties` (not the project one), or
- in Android Studio, set *Settings → Build, Execution, Deployment → Build
  Tools → Gradle → Gradle JDK* to a JDK 21 (the bundled JetBrains Runtime 21
  works).

### `local.properties` (Android SDK location)

Untracked and machine-local. It needs one key:

```properties
sdk.dir=/path/to/your/android/sdk
```

Android Studio writes this file for you when it opens the project.

### `key.properties` (release signing)

Untracked, and never committed. `app/build.gradle.kts` reads it from the
repository root. **Release and beta builds need it.** Without it the code still
compiles, but packaging or signing a `release` or `beta` APK or bundle stops
with `key.properties is missing`. There is no debug-key fallback any more: a
"release" signed with the public debug key looks shippable but can't update a
real install. For a local build without the release key, use
`:app:assembleDebug`.

```properties
keystoreFile=/path/to/your-release.keystore
keystorePassword=<keystore password>
keyAlias=<key alias>
keyPassword=<key password>
```

Keep the keystore itself outside the repository.

## Gradle targets

### Android

```bash
./gradlew :app:assembleDebug      # app/build/outputs/apk/debug/
./gradlew :app:assembleRelease    # R8 + resource shrinking; needs key.properties
./gradlew :app:assembleBeta       # release build with applicationId suffix .beta; needs key.properties
./gradlew :app:assembleDemo       # screenshot build, applicationId suffix .demo
```

| Build type | Application ID | Purpose |
|---|---|---|
| `debug` | `top.levitatemedia.renzo` | everyday development |
| `release` | `top.levitatemedia.renzo` | what ships |
| `beta` | `top.levitatemedia.renzo.beta` | identical to `release` but installs **next to** the normal app, for testing a build without replacing the daily install |
| `demo` | `top.levitatemedia.renzo.demo` | debug build whose server images are swapped for placeholder art, for store-listing screenshots. Never publish it. See [`docs/DEMO-BUILD.md`](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/DEMO-BUILD.md). |

### Desktop

```bash
./gradlew :feature-shiori:compileKotlinDesktop   # fastest sanity check of shared UI code
./gradlew :hub-desktop:compileKotlin             # compile the desktop entry point
./gradlew :hub-desktop:run                       # run the desktop app on this machine
./gradlew :hub-desktop:packageUberJarForCurrentOS               # one runnable jar
./gradlew :hub-desktop:packageUberJarForCurrentOS -PhubDesktopOs=windows   # jar carrying the Windows natives
```

`-PhubDesktopOs` picks which Skiko native runtime goes into the jar
(`windows`, `linux` or `mac`; default is the OS you are building on). That is
the only OS-specific part of a Compose Desktop app, which is what makes
cross-building the Windows jar on Linux possible.

### Tests

```bash
./gradlew :core:testDebugUnitTest
```

The unit tests live in `core/src/androidUnitTest` (JSON round-trips, the
offline manifest migration, server-origin matching, link checking and the
secret-value migration).

## The Windows installer

`tools/build-windows-exe.sh` produces `RenzoHub-Setup.exe` (signed when a
certificate is supplied) from a Linux machine. In order, it:

1. builds the uber jar with the Windows Skiko natives
   (`-PhubDesktopOs=windows`) and checks the Windows DLL is inside;
2. downloads one exact Windows JDK build, **Temurin 21.0.13+9**, checks it
   against its pinned SHA-256 (and stops on a mismatch), caches it in the work
   directory, and cross-links a trimmed Windows JRE with the local JDK 21
   `jlink`. A cached JDK of any other version is replaced;
3. stages libVLC for the built-in video player — VideoLAN's
   `VideoLAN.LibVLC.Windows` NuGet package, pinned by SHA-256, with unused
   and GPL-wrapping plugins removed. The script **refuses to continue** if any
   remaining plugin declares a GPL licence, so the shipped player stays
   LGPL-2.1. A licence file and a notice are written next to the DLLs;
4. writes `jre\bin\RenzoHub.exe`, a copy of the JRE's `javaw.exe` whose
   version info and icon say Renzo Hub (`hub-desktop/windows/brand-javaw.mjs`,
   using the `resedit` npm package at a pinned version; needs Node), so Task
   Manager lists the app as "Renzo Hub" rather than "OpenJDK Platform binary".
   It then compiles a small NSIS launcher (`RenzoHub.exe` in the install
   folder, which starts that branded `javaw` against the jar) and the NSIS
   installer, and — when `SIGN_DIR` is set — Authenticode-signs all three
   with `osslsigncode`. The certificate password
   is copied into a private temporary file (mode 600, deleted on exit) and
   passed with `-readpass`, never on the command line, where other local users
   could see it in the process list;
5. copies the installer and a `.sha256` file to the output directory.

Environment variables it reads:

| Variable | Meaning |
|---|---|
| `VERSION` | Version written into the installer and the uninstall entry. **Defaults to `1.0.0`** — always set it for a release. |
| `OUT_DIR` | Where the finished installer is copied (default `build/out` in the repository). |
| `WORK` | Scratch directory (default `/tmp/renzohub-exe`). The JDK and libVLC downloads are cached here. |
| `SIGN_DIR` | Folder holding `hub-codesign.pfx` and `hub-codesign-password.txt`. Unset: the installer is built **unsigned** (the script says so). Set but unreadable: the script stops. |

Code signing: point `SIGN_DIR` at a folder with your PKCS#12 certificate
(`hub-codesign.pfx`) and a file holding its password
(`hub-codesign-password.txt`). Nothing in the repository names a signing
location.

```bash
VERSION=1.6.13 OUT_DIR=$HOME/renzohub-out SIGN_DIR=$HOME/signing tools/build-windows-exe.sh
```

What the installer does on the user's machine: installs per-user (no admin
prompt) into `%LOCALAPPDATA%\Programs\Renzo Hub`, adds Start Menu and desktop
shortcuts, registers an uninstaller under the current user, and closes any
running copy of the app first so an upgrade can overwrite it in place. A chosen
folder (also a silent install's `/D=`) always gets its own `Renzo Hub`
subfolder, so the installer never installs straight into, say, Documents. The
uninstaller deletes only what it installed (`jre`, `vlc`, `RenzoHub.exe`,
`RenzoHub.jar`, `set-aumid.ps1`, `Uninstall.exe`), then the folder only if it
is empty.

## Known gotcha: build the APK before any desktop target

Running a desktop compile (`compileKotlinDesktop`, `:hub-desktop:*`) **before**
an Android build in a fresh Gradle cache can poison Gradle's artifact
*transform* cache with Kotlin metadata from the wrong variant. The symptom is a
later build that fails with Kotlin metadata or unresolved-reference errors in
code that has not changed — and sometimes the log still ends in
`BUILD SUCCESSFUL`, so search the output for lines starting with `e: `.

`./gradlew clean` does **not** fix it, because the transform cache lives in
the Gradle user home, not in the project. To recover:

```bash
./gradlew --stop
rm -rf ~/.gradle/caches/<gradle-version>/transforms   # e.g. ~/.gradle/caches/8.14.3/transforms
./gradlew :app:assembleRelease                         # Android first
./gradlew :feature-shiori:compileKotlinDesktop         # then desktop
```

Stopping the daemon matters: a daemon that still has the old cache open can
fail the next build with a file error.

When building both for a release, always build the APK first, then the
Windows installer.

## Toolchain versions

All versions live in
[`gradle/libs.versions.toml`](https://github.com/Levitate0/Renzo-Hub/blob/main/gradle/libs.versions.toml).
The notable ones:

| | Version |
|---|---|
| Android Gradle Plugin | 8.13.0 |
| Kotlin | 2.4.10 |
| Compose Multiplatform | 1.10.1 |
| Compose BOM (Android) | 2026.06.01 |
| Coil | 3.5.0 |
| OkHttp / Retrofit | 4.12.0 / 3.0.0 |
| Media3 (Android player) | 1.7.1 |
| androidx.tv-material | 1.1.0 |
| WorkManager | 2.10.5 |
| JNA (desktop) | 5.14.0 |

Media3 is deliberately held at 1.7.1. The player is the most fragile part of
the app, so a Media3 upgrade should be done as its own change and tested on its
own.
