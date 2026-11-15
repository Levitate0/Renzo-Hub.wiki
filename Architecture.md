# Architecture

Renzo Hub is a Kotlin Multiplatform project. The same Compose UI code runs on
Android (phone, tablet and TV) and on the desktop JVM (the Windows app). This
page describes how the code is laid out and how the main subsystems work.

## Modules

```
:app             Android application: HubActivity, launch picker, manifest,
                 branding, signing, release-notification worker
:hub-desktop     Desktop entry point: window, desktop picker, Windows
                 integration, packaging (plain Kotlin/JVM module)
:core            Shared by both halves: request signing, preferences, image
                 loading, offline downloads, TV pairing, release alerts,
                 platform abstractions
:feature-shiori  The manga half (Renzo Shiori): all its screens and its API layer
:feature-renzo   The anime half (Renzo): all its screens, its API layer and
                 both video players
```

Rules that keep this layout working:

- `:feature-renzo` and `:feature-shiori` never import each other. Anything
  both halves need belongs in `:core`.
- The two feature modules keep their original package names
  (`top.levitatemedia.renzo.tv` for anime, `app.renzoshiori.client` for manga),
  from the time they were separate apps. With `android.nonTransitiveRClass=true`
  each module has its own `R`. Renaming them would be a large diff for no gain.
- `:app` and `:hub-desktop` only host: window, wiring and packaging. Screens
  live in the feature modules and are never forked per platform.

## Source sets

`:core`, `:feature-shiori` and `:feature-renzo` each declare an Android target
and a `jvm("desktop")` target, with this source-set hierarchy:

```
commonMain        pure Kotlin + Compose: models, pure logic
   └─ jvmShared   JVM-only but not Android-only: OkHttp, Retrofit, Coil-OkHttp,
      │           and nearly all screens
      ├─ androidMain   Android APIs: SAF storage, foreground service, Media3
      │                player, encrypted token store, BitmapRegionDecoder
      └─ desktopMain   Desktop APIs: file-based storage, libVLC player,
                       Skia image slicing, file chooser
```

`jvmShared` is a custom intermediate source set. Both targets are JVM-based, so
code that needs OkHttp or Retrofit can be shared without splitting it into
`expect`/`actual` declarations. Platform seams (for example
`ui/util/PlatformUi.kt`, `ui/reader/TallPages.kt`,
`ui/components/VoiceSearch.kt`, `core`'s `HubPlatform`, `HubPrefs`,
`HubFiles`, `HubImage`) are `expect`/`actual` pairs with one implementation
per platform.

`:feature-renzo` also has two Android-only source folders:

- `src/demo` — compiled only into the `demo` build type. It replaces every
  server image and the video picture with placeholder art for store
  screenshots. See [`docs/DEMO-BUILD.md`](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/DEMO-BUILD.md).
- `src/stub` — a do-nothing `DemoMode`, compiled into `debug` and `release`, so
  the demo code can never reach a shipping APK.

## Start-up and switching halves

**Android.** One activity,
[`HubActivity`](https://github.com/Levitate0/Renzo-Hub/blob/main/app/src/main/java/top/levitatemedia/renzo/hub/HubActivity.kt)
(`singleTask`), hosts both halves. It starts on the launch picker (Renzo /
Anime, Renzo Shiori / Manga) on every device, TV included. The choice is held
in plain `remember` state, not saved, so a process the system killed always
comes back to the picker. The picker also returns when the app has been in the
background for five minutes or more; leaving briefly for the system file
picker, a browser sign-in or voice search does not count. "Switch to …" in
either half is a recomposition, not a new activity.

On TV the whole UI is scaled to a fixed design height (`TV_DESIGN_HEIGHT_DP`,
620 dp), so 1080p, 2K and 4K panels show the same apparent layout, and D-pad
focus is kept inside the app.

**Desktop.**
[`Main.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/hub-desktop/src/main/kotlin/top/levitatemedia/renzo/hub/desktop/Main.kt)
installs both halves, sets the Windows taskbar identity (AppUserModelID, via
JNA) so the window groups with its pinned shortcut, and opens one window with
the same picker. Ctrl/Cmd+K focuses search; middle-click autoscroll is
implemented in `AutoScroll.kt`.

## Networking and authentication

Each half talks to its own server and keeps its own server URL and sign-in.

### Connecting: https first, no silent downgrade

Both Connect screens follow the same rules
([`ServerOrigin.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/core/src/jvmShared/kotlin/top/levitatemedia/renzo/hub/core/ServerOrigin.kt)):

- An address typed with a scheme is used exactly as typed.
- A bare address is tried over `https://` first. If only `http://` answers,
  the app offers it behind a **Not secure** warning ("Connect anyway (not
  secure)"), and never takes it on its own.
- A certificate failure (expired, self-signed, wrong name, interception) is
  reported, never worked around with http.
- While a half is connected over http, its sign-in screen and account menu show
  **Not secure**.

Android still permits cleartext traffic (`network_security_config.xml`),
because a LAN server reached by IP usually has no certificate. The rules above
are what keep that from becoming a silent downgrade. Trust anchors are the
system CAs only.

The two servers authenticate differently:

| | Renzo (anime) | Renzo Shiori (manga) |
|---|---|---|
| Credential | opaque `fsa_session` cookie, sent as a `Cookie:` header | `Authorization: Bearer <access token>`; with server auth disabled, `X-Renzo-User: <profile>` instead |
| Long-lived sign-in | the session cookie itself | a `refresh_token` cookie, set when "Remember me" is ticked |
| API client | `feature-renzo/.../tv/api/ApiClient.kt` (OkHttp) | `feature-shiori/.../data/network/NetworkModule.kt` (Retrofit + OkHttp) |

### HubSession: one signer per half

[`core/.../HubSession.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/core/src/jvmShared/kotlin/top/levitatemedia/renzo/hub/core/HubSession.kt)
is a registry of request signers, one per half. Each half registers a
`RequestSigner` (sign a request, observe every response, renew after a 401)
together with a function returning its current server URL. Shared code — the
image loader, the offline downloader and the players — asks `HubSession` which
half a URL belongs to by matching its **origin**: scheme, host and port. The
one exception is an upgrade: a server saved as `http://` keeps its credentials
on `https://` at the same host, on port 443 or the saved port. **A request to
any other origin gets no credentials at all**, so covers or downloads served
from third-party hosts never receive a session, and an https session is never
sent over http.

A network interceptor (`credentialGuard`) also strips `Cookie`,
`Authorization` and `X-Renzo-User` from every hop of a redirect that leaves
the server's origin. OkHttp would otherwise carry a hand-set `Cookie` across a
redirect to another host. The Shiori refresh-cookie jar ignores cookies from
other origins. Debug logging redacts credential headers and bodies.

### Session renewal and rotation

Both servers rotate credentials, and the client is built so a rotation can
never sign the user out by accident:

- **Renzo** rotates the session cookie periodically and keeps honouring the
  previous one for a while. `ApiClient` reads `Set-Cookie: fsa_session=…` from
  **every** response from the user's own server — API calls, but also posters,
  video range requests and offline downloads (through the signer's
  `onResponse`) — and stores the new value. On a 401 it retries once if a
  newer cookie arrived while the request was in flight, and clears the session
  only if the rejected cookie is still the one stored.
- **Shiori** issues a short-lived access token and a rotating refresh cookie.
  On a 401 the `AuthInterceptor` calls `/api/auth/refresh` **single-flight**
  under a lock: the endpoint rotates the refresh token, so two parallel
  refreshes would invalidate each other. A thread that finds the token was
  already refreshed reuses the new one. Only a 401/403 from the refresh call
  counts as a rejected sign-in; any other failure is treated as "server
  unavailable" and does not sign the user out.

The other half of this lives on the servers: each one still accepts, for a
grace period, the credential it has just replaced (Renzo's session
`prevToken`, Shiori's previous refresh-token hash), because a request that was
already in flight can legitimately arrive on it. The Hub has no `prevToken`
logic of its own: it always adopts the newest credential it sees and lets the
server's grace cover the overlap.

### Credential storage

| | Android | Desktop |
|---|---|---|
| Shiori tokens | `EncryptedSharedPreferences` `renzo_secure` (AES-256, key in the Android Keystore). Before the first unlock after a reboot it uses a temporary fallback store and migrates it once the encrypted store opens. | `shiori_session_secure.properties`: each value sealed with DPAPI on Windows; an owner-only (`rw-------`) file on Linux and macOS |
| Renzo session cookie | `EncryptedSharedPreferences` `renzo_tv_secure`, with the same fallback | `renzo_tv_secure.properties`, sealed the same way |
| Server address and other preferences | private `SharedPreferences` (`renzo_tv` and others) | `shiori_session.properties`, `renzo_tv.properties` and others, owner-only on Linux and macOS |

Sessions saved in plain files by older versions are moved into the secure
store on first read, so an upgrade keeps the sign-in. A DPAPI-sealed value
copied to another Windows account or PC can't be opened, and reads as signed
out.

The desktop config directory is `%APPDATA%\RenzoHub` on Windows,
`~/Library/Application Support/RenzoHub` on macOS and
`$XDG_CONFIG_HOME/RenzoHub` (or `~/.config/RenzoHub`) on Linux. Each store is
one `.properties` file, written atomically under a file lock. Uninstalling the
Windows app does not remove this directory.

Android backup and device-transfer rules exclude both encrypted stores and
their fallbacks, offline media and the crash file.

### TV pairing

[`core/.../tv/TvPairing.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/core/src/jvmShared/kotlin/top/levitatemedia/renzo/hub/core/tv/TvPairing.kt)
is a device-code flow shared by both halves:

1. `POST /api/auth/tv/code` with the device name returns a short user code, a
   device code, the verification URL, the expiry and the poll interval.
2. The TV shows "Go to <url> and enter this code" with a countdown.
3. The TV polls `POST /api/auth/tv/poll` until the code is approved, denied or
   expires. Approval returns the same credential a normal sign-in would.
4. Someone signed in approves the code on the server's own web page (`/tv`).
   The Hub does not have an approve screen.

If the server does not have the endpoints, the TV says "This server doesn't
support sign-in by code." and offers the password form instead. The original
server specs are in `docs/TV-PAIRING-RENZO.md` and `docs/TV-PAIRING-SHIORI.md`.

### Pasted reset and invite links

The app registers no deep links; emailed links open in a browser. Instead,
`core`'s `tokenFromLink()` (`LinkTokens.kt`) extracts the token from whatever
the user pastes — a full reset/invite link of either server, or the bare
token.

## Offline downloads

One download system in `:core` serves both halves. The original design notes
are in `docs/OFFLINE-DESIGN.md`; this is how it works now.

- **What is stored.** Manga: one file per page image. Anime: the episode video
  file plus its `.vtt` subtitles. Plus one cover per series or title.
- **Layout.** Relative paths such as `shiori/<chapter>/0000`,
  `renzo/<title:episode>/video` and `<half>/covers/<id>`, under the download
  root.
- **Manifest.** A single JSON document (version 3) listing parents (series or
  titles) and items (chapters or episodes), each asset with its role (page,
  video, subtitle, cover). Only items marked complete are shown as available.
  Downloads made by the old standalone Shiori Android app are migrated from
  their v2 manifest on first run (`ManifestMigration.kt`, unit-tested).
- **Engine.** `DownloadEngine` (shared) drains a persisted job queue. Small
  files download five at a time; video downloads one at a time and resumes
  with HTTP `Range`, retrying with a fresh URL up to four times. It keeps
  256 MB of disk free. Credentials are attached only for URLs on the owning
  server's host.
- **Android.** Downloads run in a foreground service (`dataSync` type) with an
  "Offline downloads" notification, and wait for an unmetered network unless
  the user has turned on "Download over mobile data" (`DownloadNetworkPrefs`,
  one switch for both halves). Files
  go to app storage by default, or to a folder the user picks through the
  system folder picker (written under a `RenzoHub/` subfolder, with a
  `.nomedia` marker). App storage is the external app folder on Android 11
  and later, where it is private to the app. On Android 10 and older, other
  apps can read that folder, so new downloads go to internal storage instead;
  files already in the old place still resolve and are never moved.
- **Desktop.** The same engine runs in-process. Files go to
  `%APPDATA%\RenzoHub\offline` by default, or a folder chosen in the app.
- **Anime specifics.** Episode URLs are resolved when the download starts, not
  when it is queued, from the Renzo server's offline endpoint. HLS/DASH
  playlists are refused — only real files are downloaded.
- **Back online (manga).** `OfflineSync` (feature-shiori `data/offline/`)
  queues reader progress that could not reach the server and, once it
  answers again, pushes it — after comparing with the server's own chapter
  state, so nothing is ever made less read. With "Auto-clean on reconnect" on,
  it then asks whether to remove saved chapters the server has as read,
  sparing the chapter that is open (`OfflineWatcher`).

## Image loading

All images go through one Coil 3 `ImageLoader`
([`HubImageLoader.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/core/src/jvmShared/kotlin/top/levitatemedia/renzo/hub/core/HubImageLoader.kt)),
whose OkHttp client carries `HubSession`'s interceptor: it signs each request
for whichever half owns the host, watches responses for rotated credentials,
and retries once after a renewal.

### Reader pages, decode limits and tall-page slicing

Manga and webtoon pages need special care:

- **Coil's 4096 px clamp.** By default Coil caps a decode at 4096 px and
  resizes with nearest-neighbour sampling on desktop, which made large pages
  look low-resolution. The desktop reader raises the limit to 32768 px and
  decodes at about 1.25× the column width (rounded up to 128 px). Pages are
  drawn with medium filter quality.
- **Tall pages.** A single bitmap taller than the GPU texture limit cannot be
  drawn reliably. A page is treated as tall when the server reports a height
  above 4096 px, or when Coil returns an image 4096 px or taller. Tall pages
  bypass Coil and are cut into 2048 px slices
  ([`TallPages.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/feature-shiori/src/jvmShared/kotlin/app/renzoshiori/client/ui/reader/TallPages.kt)):
  - Android uses `BitmapRegionDecoder`, subsampling only as far as the column
    width allows and stepping down further if memory runs out; the slice cache
    is sized from the heap.
  - Desktop decodes the page once with Skia and copies slices out at 1:1, with
    a small LRU cache.

The Android app sets `largeHeap`, because sliced webtoon pages around the
reading position can need tens of megabytes.

## Video players

- **Android** — Media3 ExoPlayer (`feature-renzo/src/androidMain/.../PlayerScreen.kt`),
  on phones and TV, with the desktop player's speed and audio-track menus.
- **Desktop** — a built-in player on **libVLC through the project's own small
  JNA binding**
  ([`player/LibVlc.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/feature-renzo/src/desktopMain/kotlin/top/levitatemedia/renzo/tv/player/LibVlc.kt)),
  deliberately not vlcj, which is GPLv3. Frames are drawn into a Compose bitmap
  and subtitles are rendered by the app (`WebVtt.kt`). libVLC is loaded from a
  `vlc/` folder next to the app jar — the Windows installer ships VideoLAN's
  LGPL-2.1 build there, with a build-time guard against GPL plugins — or from
  the system library elsewhere. If libVLC cannot be loaded, playback falls
  back to an external player (mpv or VLC). The session cookie goes to the
  external player only for a video on the server's own origin, and to mpv only
  through a short-lived private `--include` file, never on the command line;
  VLC has no cookie option, so server-hosted episodes are refused there. Only a
  plain `http(s)` URL is handed over, after `--` for mpv, and the title is
  scrubbed of quotes and control characters. On Windows the app sets
  `jdk.lang.Process.allowAmbiguousCommands=false`, so an argument can't split
  into extra options.

## Links and the clipboard

- **Links** from servers and source sites are opened only when they are an
  absolute `http(s)` URL with a host (`WebUrl.kt`). `file:`, `intent:`,
  `content:`, `javascript:` and app schemes are refused.
- **Sensitive copies.** The API key, the OPDS address and invite links are
  copied with Android's sensitive-clipboard flag (`HubPlatform.copySensitive`).

## Release notifications (Android phones and tablets)

New-chapter and new-episode notifications live in
[`core/.../notify/ReleaseAlerts.kt`](https://github.com/Levitate0/Renzo-Hub/blob/main/core/src/commonMain/kotlin/top/levitatemedia/renzo/hub/core/notify/ReleaseAlerts.kt)
and the app's `ReleaseWorker`:

- A WorkManager periodic job (`release-check`) runs about every 30 minutes on
  a connected network, only while at least one switch is on.
- Each half has a library-wide switch; each series has a bell that overrides
  it.
- For every series the app keeps a **mark**: the highest chapter or episode
  number seen. The mark never goes down, and only numbers above it are
  announced. So a chapter re-added by another source, or a better release of
  an old episode, never notifies. The first check after switching on only
  records the marks.
- Shiori: `GET api/serie/release-heads`, ignoring chapters published more than
  14 days before they were found and respecting the 18+ filter. Renzo:
  `GET /api/library/release-heads`, comparing aired episode counts.
- Shiori also has "Source problems" alerts (`/api/sources/health/alerts`,
  Manager and up), at most once a day per source.
- Tapping a notification opens that series in the right half (`HubLinks`).

On TV and desktop the feature is switched off and its controls are hidden.

## UI parity with the web

The Hub is one of three surfaces — the Renzo Shiori web UI, the Renzo web UI
and the Hub — and they are kept in step in both directions. Native screens are
**transliterated from the web component source, not approximated**: a screen
is ported by reading the matching web component and reproducing its layout,
spacing, colours and wording in Compose. Where the web keeps two variants of
something in two files, both are ported.

- [`docs/UI_PARITY.md`](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/UI_PARITY.md)
  — the rule, the screen-to-web-component map and porting gotchas.
- [`docs/PARITY-GAPS.md`](https://github.com/Levitate0/Renzo-Hub/blob/main/docs/PARITY-GAPS.md)
  — open gaps with evidence and a proposed fix each, and a register of
  differences that are deliberate and must stay.

Logic that exists on the server, the web and the Hub must change together.
The main example is the 18+ classifier: `feature-shiori/.../ui/util/AdultFilter.kt`
uses the same tag list and normaliser as the Shiori web and server copies.
Chapter numbers are handled as `Double` (never a 32-bit float), and Renzo's
tracking statuses use the server's lowercase vocabulary (`watching`,
`completed`, `planning`, `paused`, `dropped`, `rewatching`).
