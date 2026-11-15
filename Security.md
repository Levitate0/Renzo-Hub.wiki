# Security

How Renzo Hub protects your sign-ins and your device, as of 1.6.16. The
servers have their own Security pages:
[Renzo Shiori](https://github.com/Levitate0/Renzo-Shiori/wiki/Security) and
[Renzo](https://github.com/Levitate0/Renzo/wiki/Security).

## Connecting to a server

- The app tries `https://` first. It never switches to `http://` on its own.
- If a server only answers over plain `http://`, the app asks first with a
  **Not secure** warning. **Connect anyway (not secure)** is meant for a server
  on a network you trust, such as a home server reached by IP.
- While a half is connected over `http://`, its sign-in screen and account menu
  show **Not secure**.
- An address you type with `https://` is used exactly as typed.
- A server whose HTTPS certificate isn't trusted is refused, never retried over
  `http://`.

See [Installing → First run](Installing#first-run-connecting-to-your-servers).

## Where your sign-in goes

- Credentials are sent only to the exact server origin: scheme, host and port.
- They are removed from any request that is redirected to another host, so a
  cover or download on a CDN never receives your session.
- An https session is never sent over http.

## How sign-ins are stored

| | Android | Windows | Linux and macOS |
|---|---|---|---|
| Renzo Shiori | Encrypted, key in the Android Keystore | Sealed with DPAPI | File only your user can read |
| Renzo | Encrypted, key in the Android Keystore | Sealed with DPAPI | File only your user can read |

Sign-ins are left out of Android backups and device transfers, so a restored
or new phone signs in again. A Windows sign-in copied to another account or PC
can't be opened. Details: [Architecture → Credential storage](Architecture#credential-storage).

## Links, the clipboard and external players

- Links from servers and source sites open only if they are a normal
  `http(s)` web address.
- Copying an API key, your OPDS address or an invite link marks the clipboard
  entry as sensitive, so recent Android versions hide it from previews.
- An external player (mpv or VLC) only ever gets a plain `http(s)` address, and
  nothing in it can be read as a player option. Your session goes only to mpv,
  only for episodes on your own server, and only through a private temporary
  file.

## Offline downloads

On Android 10 and older, new downloads are kept in internal storage, because
the shared app folder there can be read by other apps. On Android 11 and later
the app's own folder is already private.

## What you can see

Controls your server role can't use are hidden. In Renzo Shiori these are
Owner only: installing an extension from an APK or sideloading one, extension
settings, the ComicVine key, Site Logins and Import Series. In Renzo, changing
your email asks for your current password.

## Windows installer

- It always installs into its own `Renzo Hub` folder, even if you pick another
  folder.
- The uninstaller removes only the files it installed.
- Official installers are code-signed. Check a download against
  `SHA256SUMS` as described on [Installing](Installing#check-the-download-optional).

## Builds

Release APKs are signed with the project's release key. A build without it
can't be packaged as a release. The bundled Windows Java runtime is one exact
Temurin build, checked by SHA-256. See [Building](Building).
