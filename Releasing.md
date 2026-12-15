# Releasing Renzo Hub

Renzo Hub is the only client in the Renzo ecosystem, so a change only reaches
users once it is in a Hub release. Every release is a GitHub release on
[Levitate0/Renzo-Hub](https://github.com/Levitate0/Renzo-Hub/releases) with
three files:

| Asset | What it is |
|---|---|
| `RenzoHub-<version>.apk` | Android phone, tablet and TV |
| `RenzoHub-Setup-<version>.exe` | Windows installer |
| `SHA256SUMS` | SHA-256 of the two files above |

Requirements for building them are on the [Building](Building) page. You need
the real release keystore (via `key.properties`) and the code-signing
certificate for the installer. Without `key.properties` the release build
stops instead of signing with the debug key, which could not upgrade existing
installs.

## 1. Bump the version

In [`app/build.gradle.kts`](https://github.com/Levitate0/Renzo-Hub/blob/main/app/build.gradle.kts):

```kotlin
versionCode = 82        // +1 every release, never reused
versionName = "1.6.13"  // the user-visible version
```

`versionCode` must always go up — Android refuses to install a lower one over
a higher one. Commit the bump with the rest of the release, for example
`Hub 1.6.14: <one-line summary>`.

## 2. Build the APK first

```bash
./gradlew :app:assembleRelease
cp app/build/outputs/apk/release/app-release.apk RenzoHub-1.6.14.apk
```

Build the APK **before** any desktop target — see the transform-cache gotcha
on the [Building](Building#known-gotcha-build-the-apk-before-any-desktop-target)
page.

## 3. Build the Windows installer

```bash
VERSION=1.6.14 OUT_DIR=$PWD/out tools/build-windows-exe.sh
cp out/RenzoHub-Setup.exe RenzoHub-Setup-1.6.14.exe
```

Always pass `VERSION`: it defaults to `1.0.0`, and that is what Windows'
*Installed apps* list would then show.

## 4. Checksums

```bash
sha256sum RenzoHub-1.6.14.apk RenzoHub-Setup-1.6.14.exe > SHA256SUMS
```

The file is the plain `sha256sum` format (`<hash>  <file name>`, one line per
file), so users can check a download with `sha256sum -c SHA256SUMS`.

## 4b. In-app update files

The app's updater reads `hub-update.json` from the latest release and, on
Windows, fetches changed entries from `RenzoHub.jar` by byte range. Both must
be on every release, under exactly these names:

```bash
cp app/build/outputs/apk/release/app-release.apk out/RenzoHub.apk
tools/hub-update-manifest.sh notes.md   # needs out/RenzoHub.apk, RenzoHub-Setup.exe, RenzoHub.jar, runtime.txt
```

`build-windows-exe.sh` leaves `RenzoHub.jar` and `runtime.txt` in `OUT_DIR`.
The manifest records each asset's SHA-256 and size, the release notes (shown
in the update prompt) and the Windows runtime (JDK + libVLC version). When
that runtime changes, Windows installs download the full installer instead of
patching the jar.

## 5. Tag

Tags are annotated and named `v<versionName>`:

```bash
git tag -a v1.6.14 -m "Renzo Hub 1.6.14"
git push origin main v1.6.14
```

## 6. GitHub release

Create the release on the tag, titled `Renzo Hub <version>`, attach the APK,
the installer and `SHA256SUMS`, and write a changelog. Past releases group the
notes by half, written for users rather than developers:

```markdown
## Shiori

- **Feature name.** What changed and where to find it.

## Renzo

- **Feature name.** What changed and where to find it.
```

Mention platform limits where they apply (for example "(Android)" for
notifications) and any permission a feature needs.

With the GitHub CLI, for example:

```bash
gh release create v1.6.14 RenzoHub-1.6.14.apk RenzoHub-Setup-1.6.14.exe SHA256SUMS \
  --title "Renzo Hub 1.6.14" --notes-file notes.md
```

## Checklist

- [ ] `versionCode` +1 and `versionName` bumped in `app/build.gradle.kts`
- [ ] APK built with the release key, before any desktop build
- [ ] Installer built with `VERSION` set
- [ ] `SHA256SUMS` covers both files
- [ ] Annotated tag `v<version>` pushed together with `main`
- [ ] `hub-update.json` and `RenzoHub.jar` attached (in-app updates read them)
- [ ] Release titled `Renzo Hub <version>` with all assets and a changelog
