# Renzo Hub

Renzo Hub is the one native client for the Renzo ecosystem: **Renzo** (anime)
and **Renzo Shiori** (manga), in a single app for Android phones and tablets,
Android TV and Windows. It connects to your own self-hosted servers; each half
has its own server address and account.

Downloads are on the [Releases page](https://github.com/Levitate0/Renzo-Hub/releases).

## For users

- **[Installing](Installing)** — Android, Android TV and Windows; checking
  downloads; first-run server setup.
- **[Features](Features)** — the user guide to both halves: library, reader,
  sources, player, tracking, offline use, notifications and TV.
- **[Security](Security)** — https and the "Not secure" warning, where your
  sign-in goes and how it is stored, links, the clipboard and the installer.

## For developers

- **[Architecture](Architecture)** — modules and source sets, networking and
  sign-in for each server, credential rotation, offline storage, image loading
  and tall-page slicing, video players, release notifications, UI parity with
  the web.
- **[Building](Building)** — requirements, `local.properties` and
  `key.properties`, Gradle targets, the Windows installer, and the Gradle
  transform-cache gotcha.
- **[Releasing](Releasing)** — version bump, APK and installer, checksums,
  tag and GitHub release.
- **[Project Notes](Project-Notes)** — index of the repository's `docs/`
  folder, with historical handoff notes marked as such.

## At a glance

| | |
|---|---|
| Language / UI | Kotlin, Jetpack Compose and Compose Multiplatform |
| Android | minSdk 24 (Android 7.0), targetSdk 36; one APK for phone, tablet and TV |
| Desktop | Compose for Desktop on the JVM, packaged as a Windows installer with its own Java runtime |
| Modules | `:app`, `:hub-desktop`, `:core`, `:feature-shiori`, `:feature-renzo` |
| Source | [github.com/Levitate0/Renzo-Hub](https://github.com/Levitate0/Renzo-Hub) |
