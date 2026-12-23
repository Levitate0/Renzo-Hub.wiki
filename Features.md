# Features

Renzo Hub has two halves: **Renzo Shiori** (manga, for a Renzo Shiori server)
and **Renzo** (anime, for a Renzo server). Each half connects to its own
server with its own account. This page is a user guide to both.

Platform notes use these terms: **phone** = Android phone or tablet, **TV** =
Android TV, **desktop** = the Windows app.

- [Getting around](#getting-around)
- [Signing in](#signing-in)
- [Manga: Renzo Shiori](#manga-renzo-shiori)
- [Anime: Renzo](#anime-renzo)
- [Offline use](#offline-use)
- [New-release notifications (phone)](#new-release-notifications-phone)
- [TV](#tv)

---

## Getting around

- **Launch picker.** The app opens on a picker with two tiles, *Anime*
  (Renzo) and *Manga* (Renzo Shiori). The choice is not remembered. On Android
  the picker comes back when you return after five minutes or more away.
- **Switching halves.** "Switch to Renzo" / "Switch to Renzo Shiori" is in
  the menu of either half, so you never have to restart the app.
- **Layout.** On wide windows and desktop each half has a top bar with
  section pills, search (Ctrl/⌘+K focuses it on desktop) and an avatar menu.
  On narrow screens the sections move into a hamburger drawer, and search is
  an icon that opens the search field; the Online pill steps aside while it is
  open and closing it clears the search. Both halves work the same way.
- **18+ content** is hidden by default. The setting is per device, toggled from
  the avatar menu or the 18+ chip on library and browse pages.
- **Appearance.** Both halves have theme presets and accent colours (avatar
  menu → Appearance). The app is dark-only.

## Signing in

The first time you open a half you enter its server address. If you leave out
`https://`/`http://`, the app tries https first. It never falls back to http on
its own: if the server only answers over http, it asks first with a **Not
secure** warning and **Connect anyway (not secure)**, and then shows **Not
secure** on the sign-in screen and in the account menu while you are connected
that way. An address typed with `https://` is never downgraded, and a server
whose certificate isn't trusted is refused. The address is checked before it is
saved; "Use a different server" on the sign-in screen changes it later, and
"Back to app picker" leaves the half. See [Installing](Installing#first-run-connecting-to-your-servers).

The Connect and sign-in screens look the same in both halves (since 1.6.44); only
the logo and the example addresses differ.

| | Renzo Shiori | Renzo |
|---|---|---|
| Username and password | yes, with **Remember me** (on by default) | yes, with **Remember me** |
| Forgot password | "Forgot password?" sends a reset email | "Forgot password?" sends a reset email |
| Reset password in the app | "I have the reset link" → paste the link or token | "I have the reset link" → paste the link or token |
| Accept an invite in the app | "Have an invite link? Set your password" | "Have an invite link? Create your account" |
| Profile picker without passwords | when the server has authentication turned off | — |
| TV pairing | yes (default on TV) | yes (default on TV) |

**Links from emails open in your browser, not the app.** To use one in the
Hub, copy the link and paste it into the reset or invite screen; the app
extracts the token from the full link, or accepts the bare token.

**Staying signed in.** Sessions renew themselves in the background, so a
remembered sign-in survives days away from the app. Both halves keep their
sign-in encrypted: with the Android Keystore on Android, and with Windows'
own encryption (DPAPI) on Windows. On Linux and macOS the files can only be
read by your user. Sign-ins are left out of Android backups and device
transfers, so a restored phone signs in again. Downloads are left out too: a restored phone
forgets downloads whose files didn't come back, so they can be saved again
(1.6.28). Changing your own Shiori email asks for your current password
(1.6.29).

**Your sign-in only goes to your server.** It is sent only to the exact
address you connected to (scheme, host and port), and removed from any request
that is redirected to another host.

**Sensitive copies.** Copying an API key, your OPDS address or an invite link
marks the clipboard entry as sensitive, so recent Android versions hide it from
clipboard previews.

**Devices.** In Renzo Shiori, Account → Devices lists your remembered and
paired sign-ins with a "Sign this device out" button. Changing your password
signs out all your other sessions.

---

## Manga: Renzo Shiori

### Sections

Library, Updates, History, Browse, Queue, Status, Sources and Downloads.
Some actions inside them need a Manager, Admin or Owner account, exactly as on
the web UI.

Text copied across several lines and pasted into a search box arrives as one
line, with the line breaks turned into spaces.

### Library

- Filters for status (All / Active / Paused / Unassigned / Completed),
  category (when the server uses categorised folders), collection, genre and
  source; sort by name or last change; five card sizes.
- **Collections** are your own lists; series can be in several. Collections
  and categories can be reordered by dragging or with Move up / Move down. In the
  picker only the list scrolls, so "New collection" stays in view (1.6.35).
- **Add Series** (every account since 1.6.31, with Shiori 1.6.35+) searches
  your enabled sources and adds the series to your own library. Since 1.6.42 the
  window is the same as the web's: pick the sources to search, tick results, then
  choose per source which one is Permanent and which gives the cover, title and
  status. The folder and category are picked automatically. "Track all" links the library to
  a connected tracker.
- Owners can switch between "My library" and "All libraries".

### Browse

Search across every installed source, filter by source, by tags
(include or exclude) and by **Status** *(1.6.40+; untick Cancelled, Completed
and so on to hide them)*, and open a series to add it, open the source page, or
**Read** a chapter as a live preview (preview reading does not save progress).

**Save as default** *(1.6.32+)* in the tag filter saves the source, tags and
hidden statuses as your account's default, shared with the web; Browse opens with it, and **Use
default** brings it back. With 18+ hidden, adult tags you picked are not
applied or shown.

### Series page

- Read / Continue / Reread, **Collect**, **Track** (when a tracker is
  connected), **Notify** (phone only — see below).
- Download controls: Pause/Resume downloads for the series, Hide decimals,
  Prioritize free chapters, and a per-series **Auto-buy** toggle (one tap
  turns it on or off for that series; tapping back to your account setting
  makes the series follow the account again).
- **Chapters:** filter, Download all, Check purchases, Mark all read,
  multi-select (download, save offline, mark read/unread, delete; press and
  hold a chapter, or hold OK on a TV remote, to start it with that chapter
  selected, 1.6.50+), per-chapter
  "Re-download from" a chosen source. Paid chapters show as
  "Locked · purchase on source"; **Check purchases** asks the server to
  re-check them against your site logins.
- **Sources:** reorder a series' sources and Apply, set a per-source starting
  chapter, disable or delete a source. An unknown source (files with no known
  origin) has a **Search match** button that opens the *Match Source to
  Chapters* dialog to assign those files to a source.

### Reader

- **Modes:** Auto (smart detect), Paged left-to-right, Paged right-to-left,
  Double page, Webtoon (no gaps), Long strip (width-matched) and Vertical (with
  gaps). The mode is remembered per series.
- **Reader Settings:** page fit, page scale, page width, background colour,
  gaps, preloading, tap zones, page number, keyboard shortcuts (rebindable),
  infinite scroll into the next chapter, mark read on last page, and the
  reader cache.
- **Paid chapters while scrolling (1.6.29).** Infinite scroll stops at a paid
  next chapter and says so, with **Open** to go to its buy screen. "Mark read on
  last page" counts only a chapter you read up to the end, not one you land on
  by scrolling up into it.
- **Chapter breaks.** In the continuous modes the end of a chapter is a
  full-width band showing the finished chapter and what is up next, with Back
  to series. **Stop flicks at chapter breaks** (on by default) makes a fast
  flick stop at the break instead of flying past it; a pill with the new
  chapter's name appears when you cross into it.
- **Very tall pages** (long webtoon images) are cut into slices so they stay
  sharp instead of being downscaled.
- **Switch source.** When you read a chapter that is not downloaded and more
  than one source has it, a shuffle button in the top bar reloads it from the
  next source ("Now reading from …").
- **Paid chapters.** A locked chapter shows *Buy / unlock on source* (opens
  the site in your browser) and *I bought it — check again*; it also re-checks
  on its own. If **auto-buy** is enabled — account-wide under Account → Site
  Logins → "Auto-buy paid chapters", or per series — opening a locked chapter
  asks the server to buy it using the site login, shows progress, and opens
  the chapter when it succeeds (or the server's reason when it does not). The
  purchase itself is done by the server, and only for the Owner's series.

### Queue

Download jobs from the last seven days, filtered by All / Completed / Failed /
Queued. **Clear completed**, and on the Failed filter **Retry all** and
**Clear failed** (each asks for a second tap to confirm). Per job: cancel,
open source, retry, remove from history.

### Updates and History

Updates lists newly found chapters and new series, with **Update now**
(Manager and up) to scan the library. History lists what you have read. Both group long runs of
chapters into stacks.

### Sources

Four tabs (not available on TV):

- **Sources** — install, uninstall and configure source extensions; pin or
  roll back an extension version (Manager and up). Installing an extension
  nobody has installed yet needs Manager and up; anyone can turn on one that
  is. Installing from an APK file, sideloading a version, and an extension's
  **Settings…** are Owner only, and hidden for everyone else.
- **Default priority order** — your ranking of sources for new series, with
  Apply to All Series.
  Its **Re-download from the top source** switch (on by default, 1.6.49+)
  downloads a chapter again from a higher-priority source once that source has
  it free. It works only while the server owner allows it, through the switch
  of the same name under Settings → Downloads.
  **Replace permanent copies** (1.6.51+, on by default) appears there only
  while the owner turns on **Let the top source replace permanent copies** in
  Settings → Downloads. It lets the top source's copy replace a permanent
  source's file for your series. The owner has it too, so they can offer it to
  others and keep it off for themselves.
- **Health** (Manager and up) — each source your series use, marked Not working, Struggling,
  Working or No activity, with recent failures and download success. A failing
  source has a **Migrate** button.
- **Migrate** (Manager and up) — move series from one source to others: pick the source, the
  sources to search, review the matches, choose whether to switch the old
  source off, then migrate.

### Status

Warnings and critical alerts for series and sources. Owners also see the
extension engine's state (workers, memory, download slots, restarts).

### Account and administration

- **Account:** avatar, email, password, offline download folder, sign out.
- **Content Preferences:** your own languages, 18+ visibility and download-all
  setting; anything you leave alone follows the server's defaults (1.6.28;
  it used to be under Settings).
- **Site Logins** (Owner only): sign-ins for sites that sell chapters
  (username and password, or a pasted session cookie), with a test button,
  the auto-buy switch, and auto-buy's limits: most coins per chapter and most
  chapters per day (1.6.21, needs Renzo Shiori 1.6.18).
- **Scrobbler / Trackers:** AniList and MyAnimeList (browser sign-in), Kitsu,
  MangaDex and ComicVine; Sync All and Auto Sync. The ComicVine key serves the
  whole server, so only the Owner sets it.
- Admins and owners also get **Users** (add, invite, edit, delete). Only the
  Owner gets **Settings** (server settings) and **Import Series** (a
  step-by-step wizard for importing local files).
- Controls your role can't use are hidden, as on the web UI.
- **The tour** walks through the interface. It opens by itself the first
  time an account signs in (once per account, remembered on the server like
  the web's), and **Take a tour** in the avatar menu replays it. Since 1.6.45
  it visits every page your role can open and shows placeholder series,
  sources and episodes instead of your library; nothing you tap during the
  tour is saved, and your own library comes back when it closes.

---

## Anime: Renzo

### Sections

Discover, Library, Updates, History and Downloads, plus search from the top
bar. Since 1.6.34 (with Renzo 1.5.15+) search asks AniList straight from your
device, on its own quota, so it doesn't share the server's AniList limit. The
server still groups the results into series, and searches itself if AniList
can't be reached from the device.

- **Discover** — a spotlight of trending titles and rows for Trending,
  Recommended and New & this season, each with *See all*. Without a linked
  AniList or MyAnimeList account it shows a note (1.6.48) saying what one adds
  (list import, progress sync, auto-download), with **Link an account** and ×.
- **Library** — your titles, filtered by folder and list (Watchlist,
  Favourites, your own lists), sorted by date added or name; new folders;
  **Import AniList / MAL**.
- **Updates** — new episodes, new seasons and coming-soon entries.
- **History** — what you watched and what is up next.
- **Downloads** — the **server's** download queue (what the server is
  fetching for your library), with retry and run-now controls. Downloads to
  your device are separate; see [Offline use](#offline-use).

### Title page

- Play / Continue, Watchlist, Favourite, Add to library, **Track**, and
  **Auto-download** for series.
- A seasons strip that follows the franchise (later seasons, OVAs, movies and
  specials).
- Episode list with each episode's air date ("Airs …" for upcoming ones),
  watched and saved badges, and per-episode menus: mark watched, download on
  the server, save to device, delete the server download (press twice;
  1.6.30+).
- Season actions: Download season (server), Save season offline (device; not
  on TV), Mark season watched.

### Player

| | Phone and TV (Media3) | Desktop (built-in, libVLC) |
|---|---|---|
| Subtitles | cycle tracks; remembers your language | menu |
| Audio track choice | yes, when there is more than one | yes, when there is more than one |
| Playback speed | 0.5×–2× | 0.5×–2× |
| Seek preview frames | yes | — |
| Keyboard | media keys, D-pad | Space/K, J/L or arrows, Up/Down volume, M, F, C, Esc |
| Resume | yes, from the server (so from any device), then the device | yes |
| Touch | tap shows the controls, tap again to hide them; double tap left/right half seeks 10 s; back arrow top left (1.6.33+) | — |
| Up next | countdown card with Play now / Cancel | countdown card with Play now / Cancel |
| Plays saved episodes offline | yes | yes |

A title's Play button reads **Resume E3 · 12:04** when you stopped part-way
through an episode, and opens it there. Finishing an episode marks it watched. **Autoplay** and **Skip countdown**
(start the next episode immediately instead of after the countdown) are in
Account → Library → Playback, and in the desktop player's settings menu.

**Desktop video player.** The Windows app plays video with its own small
binding to libVLC, the engine behind VLC; the libVLC build shipped in the
installer is VideoLAN's LGPL-2.1 build. You can instead use an **external
player** (mpv or VLC, found automatically or chosen by you) under Account →
Video player, or per episode from the built-in player's settings. If libVLC
cannot be loaded, playback falls back to the external player. Your sign-in is
only handed to the external player for episodes stored on your own server,
never for debrid streams; mpv receives it through a private temporary file
rather than the command line. VLC has no way to accept it, so for episodes
stored on the server use mpv or the built-in player. Only a plain `http(s)`
address is ever handed to an external player, after `--` for mpv, so nothing
from a server or AniList can be read as a player option.

### Tracking

The **Track** button on a title opens a dialog with status (Watching,
Completed, Plan to watch, Paused, Dropped, Rewatching), episode progress and
score, and **Sync** pushes it to AniList and/or MyAnimeList. Connect your
tracker accounts under Account → Required credentials. With Renzo 1.5.22 and
Renzo Shiori 1.6.45 or newer, **Connect** signs in on AniList or MyAnimeList in
your browser and returns through a short "Return to *your server*?" page; no
separate auth service is involved. Watching an episode
updates tracking on the server.

### Account and administration

- **Account:** profile picture, email, password, connections, sign out,
  change server. Changing your email asks for your current password (needs a
  Renzo server from 1.5.2).
- **Required credentials:** debrid services, Jimaku and AniList / MyAnimeList.
- **Library:** defaults for new titles and playback settings, and on Android
  **Download over mobile data** for saving episodes to the device.
- Owners and managers also get **Users** (roles, download permission, delete,
  and one-time invite links that expire after 7 days); owners get
  **Settings** (email/SMTP setup).

---

## Offline use

Both halves can save content to the device and use it without a server
connection.

- **Manga:** "Save offline" on a chapter, a selection, or "Save series
  offline". Only chapters the server has already downloaded can be saved.
  Saved chapters appear in **Downloads** and in the library's **Offline**
  mode (the Online/Offline pill in the top bar). The library switches to
  offline mode by itself when the device has no internet.
- **Anime:** "Save to device" on an episode or "Save season offline". Only
  episodes the server already has a file for can be saved. Both built-in
  players play saved episodes without a network; the external player does
  not use them.
- **Per account:** each saved chapter or episode belongs to the account that
  saved it, and only that account sees it, also offline (1.6.30+). If two
  accounts save the same item, the device keeps one copy, and removing it for
  one account keeps it for the other. Items saved before 1.6.30 are shown to
  every account.
- **Interrupted saves resume:** a batch cut off part-way (Android closing
  the app, the window closed on Windows) stays queued and carries on the next
  time the app opens, skipping what already finished (1.6.22+).
- **Where files go:** app storage by default, shared by both halves. On
  Android 10 and older that is internal storage, which other apps can't read. You can
  choose another folder in Renzo Shiori under Downloads → Download folder →
  Choose… (or Account → Offline downloads): on Android through the system
  folder picker, on desktop with a folder dialog.
- **On Android**, downloads run with a notification and wait for an unmetered
  network (normally Wi-Fi) unless **Download over mobile data** is on (Renzo
  Shiori → Downloads, or Renzo → Account → Library; one setting for both).
- **Reading progress made offline** is kept on the device and sent to the
  server once it can be reached again. It never makes a chapter less read
  than the server already has it.
- **Auto-clean on reconnect** (Downloads page, on by default): when you are
  back online after being offline, the app asks whether to remove the saved
  chapters you have already read. Unread chapters and the one you are
  reading are always kept, and nothing is removed without your answer.

## New-release notifications (phone)

On Android phones and tablets, the Hub can notify you about new chapters and
new episodes:

- Turn it on for a whole library under Account → Notifications, or per series
  with the **Notify** bell on a series or title page (Renzo: titles in your
  library).
- The app checks about every 30 minutes in the background. It asks for the
  notification permission and offers to let the app run in the background so
  checks are not delayed while the phone sleeps.
- Only genuinely new numbers notify: a chapter re-added from another source or
  a better release of an old episode does not. Manga chapters published more
  than 14 days before they were found are skipped, and 18+ series are skipped
  while 18+ is hidden.
- Manga also has **Source problems** alerts (Manager and up) when a source has
  failed on your series all day, at most once a day per source.
- Tapping a notification opens that series.

Notifications are not available on TV or desktop.

## TV

The same APK runs on Android TV, with both halves available from the picker.

- **Sign-in by code (TV pairing).** On TV the sign-in screen shows a code and
  a web address instead of a password form. Open that address on a phone or
  computer where you are signed in, enter the code and approve it; the TV
  signs in. "Type a username and password instead" is still available.
- The layout is scaled for the TV's resolution, with D-pad focus throughout
  and voice search in Renzo Shiori.
- Configuration screens that are impractical with a remote — Renzo Shiori's
  Sources, Settings, Users, Trackers, Appearance and Import — show the
  server's web address instead, to do on a computer or tablet.
- **Back** walks back one page at a time. At a half's home page it leaves
  the app, but a fast second or third Back (within about half a second) is
  ignored there, so a quick double press from a series page no longer exits
  (1.6.47). Back also closes the Shiori menu drawer, and on Renzo search
  results returns to Discover. These apply to phones and tablets too (the
  fast-press guard needs a Back key or 3-button navigation, not gestures).
- Not on TV: release notifications, saving a whole season offline, and a few
  reader options (tap zones, flick stop, keyboard shortcuts).
