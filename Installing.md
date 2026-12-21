# Installing Renzo Hub

Renzo Hub is a client. You also need at least one server to connect to: a
**Renzo** server (anime), a **Renzo Shiori** server (manga), or both.

Every release is on the
[Releases page](https://github.com/Levitate0/Renzo-Hub/releases) with three
files:

| File | For |
|---|---|
| `RenzoHub-<version>.apk` | Android phones, tablets and Android TV |
| `RenzoHub-Setup-<version>.exe` | Windows (64-bit) |
| `SHA256SUMS` | checksums of the two files |

## Check the download (optional)

On Linux or macOS, in the folder with the downloads:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows (PowerShell), compare the output with the matching line in
`SHA256SUMS`:

```powershell
Get-FileHash .\RenzoHub-Setup-<version>.exe -Algorithm SHA256
```

## Android phone or tablet

Requires Android 7.0 (API 24) or newer.

1. Download `RenzoHub-<version>.apk` on the device.
2. Open it. If Android asks, allow your browser or file manager to
   *install unknown apps*.
3. Install, then open **Renzo Hub**.

Updates install the same way, over the existing app; your servers, sign-ins
and saved downloads are kept.

On Android 10 and older, new offline downloads are kept in the app's internal
storage, because the shared app folder there can be read by other apps.
Downloads you already have stay where they are.

If Android refuses to install an update with a "package conflicts" or
"signature" error, the installed copy was signed with a different key (for
example an old test build). Uninstall it and install the new APK. Uninstalling
removes that copy's saved downloads.

> Coming from the old standalone apps? The standalone Renzo Android app
> upgrades in place to Renzo Hub. The old standalone Renzo Shiori Android app
> was a different package: install Renzo Hub alongside it, sign in again, then
> uninstall the old app.

## Android TV

The same APK works on Android TV and shows up in the TV launcher.

1. Get the APK onto the TV — for example with a downloader app on the TV, or
   from a computer with `adb install RenzoHub-<version>.apk`.
2. Open **Renzo Hub** from the launcher.
3. Sign in with a code (see [TV pairing](Features#tv)) — no typing on the
   remote needed.

## Windows

1. Download `RenzoHub-Setup-<version>.exe` and run it.
2. The installer installs for the current user only and does not need
   administrator rights. It installs to
   `%LOCALAPPDATA%\Programs\Renzo Hub` and adds Start menu and desktop
   shortcuts. If you pick another folder, it installs into a `Renzo Hub`
   folder inside it, never straight into the folder you picked.
3. To update, choose **Update** when the app offers a new version (1.6.39 and
   later), or run the newer installer, which closes a running copy first and
   installs over it.

The installer includes its own Java runtime and video player libraries
(libVLC), so nothing else needs to be installed.

To uninstall, remove **Renzo Hub** from Windows' installed apps list. The
uninstaller removes only the files it installed, and the install folder only if
nothing else is left in it. Your settings, sign-ins and downloads in
`%APPDATA%\RenzoHub` are left in place; delete that folder too if you want to
remove everything.

## Updates

From 1.6.39, Renzo Hub checks GitHub for a newer release when it starts and
asks *"Do you want to update now?"*. **Later** dismisses it until the next
launch; nothing is downloaded unless you press **Update**.

- **Windows:** only the changed parts of the app are downloaded (checked
  file by file), then the app restarts on the new version. When a release
  changes the bundled Java or video player, the full installer is downloaded
  and run instead.
- **Android:** the APK is downloaded, checked against the release's SHA-256,
  and installed over the existing app. The first time, Android asks you to
  allow Renzo Hub to install apps and to confirm the update. From 1.6.45, on
  Android 12 and newer, later updates then install without another prompt.
  Android only accepts an update signed with the same key as the installed app.
- **Google Play:** the Play Store copy has no built-in updater; Play updates
  it. It is signed with the same key as the GitHub APK, so either can update
  the other.

## First run: connecting to your servers

1. Open the app and pick **Anime** (Renzo) or **Manga** (Renzo Shiori).
2. Enter that server's address — a host name or IP and port, for example
   `192.168.1.10:8787` or `https://manga.example.com`.
   - Without a scheme the app tries `https://` first. If the server only
     answers over plain `http://`, the app asks first, with a **Not secure**
     warning. Choose **Connect anyway (not secure)** only for a server on a
     network you trust. While connected that way, the sign-in screen and the
     account menu show **Not secure**.
   - An address typed with `https://` is used exactly as typed. It is never
     switched to `http://`.
   - A server whose HTTPS certificate isn't trusted (expired, self-signed, or
     something intercepting the connection) is refused. Fix the certificate, or,
     for a server on your own network, type its address starting with
     `http://`.
3. Sign in with your account on that server. Tick **Remember me** to stay
   signed in. If you were sent an invite or a password-reset email, use the
   "invite link" or "I have the reset link" option on the sign-in screen and
   paste the link from the email.
4. To use the other half, choose "Switch to …" from the menu and repeat with
   that server's address.

Each half remembers its own server and account. To point a half at another
server later, use "Change server" in its menu (or "Use a different server" on
the sign-in screen).

**A brand-new server** with no accounts yet has to be set up from its web UI
in a browser first (creating the owner account). The Hub signs in to existing
accounts; it does not run a server's first-time setup.
