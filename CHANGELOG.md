# Changelog

All notable changes to DJ-CrateBuilder, newest first.

DJ-CrateBuilder ships on two Windows channels: a **nightly** update channel the
app installs itself (one entry per build below), and a **Windows installer**
attached to the GitHub release. Linux ships as a `.deb` from the
`linux-v2.0` release. Build numbers climb across versions; the version number
changes only for major milestones.

---

## Version 2.1

### Build 108 — 2026-12-13
- Full refresh of the app on a newer Python runtime.

### Build 107 — 2026-12-13
- **Fixed YouTube downloads failing.** A YouTube change in early December left
  the bundled download engine unable to fetch audio while signed in with
  browser cookies, so every Watch List download failed with "format
  unavailable". The engine (yt-dlp) is updated to its December release.
- If a signed-in download finds no audio, the app now retries once signed out,
  the same way it already handled age-restricted videos.
- Scheduled auto-downloads now wait up to an hour for the Watch List scan to
  finish. They used to give up after 5 minutes, which a large Watch List never
  met, so scheduled runs never downloaded anything.
- FFmpeg updated to 9.1.

### Build 106 — 2026-10-04
- The browser extension can send a whole channel to the queue; only tracks
  you don't already own are picked up.

### Builds 102–105 — 2026-09-29
- Scan progress bar on each Watch List card, filling up against the channel's
  known track count (105 made it smoother; 104 was a full refresh of the app
  files).
- The Update page shows FFmpeg updating, updated or failed without a restart.
- Fixed installing the offered FFmpeg update from the update check.

### Build 101 — 2026-09-29
- The detailed Activity feed is back on the Downloads screen.
- Browser extension link in Settings.
- Button colour polish across themes.

### Builds 99–100 — 2026-09-25
- Browser extension sends now arrive in a new **Browser Inbox**, with
  quiet-mode and immediate-open options.
- Extension sends can go straight to the batch queue or start downloading,
  with a genre prompt.

### Builds 97–98 — 2026-09-23
- New **Pink** colour theme.

### Build 96 — 2026-09-22
- The Update screen shows when the next automatic check will run.
- The Watch List scrolls to the channel being scanned.

### Build 95 — 2026-09-21
- Update screen redesign.
- Better protection for very outdated installs: the updater refuses a partial
  update that would not apply cleanly and repairs from the last full build.

### Build 94 — 2026-09-19
- Update downloads can be cancelled.
- Closing the app shows an in-app confirmation.

### Build 93 — 2026-09-19
- Colour themes: choose **Green** or **Blue** in Settings.

### Build 92 — 2026-09-19
- Overview's Recent activity shows 5 entries; the app version is in the title
  bar.

### Build 91 — 2026-09-17
- **Version 2.1.** Improved clean-up of old files after updates.

---

## Version 2.0 — the web interface

Version 2.0 replaced the old window with a new interface built as a web page
inside a native desktop window, and added optional Remote Access from another
device on your network.

### Build 90 — 2026-09-17
- Updates clean up old files properly.
- Per-entry "Mark as read" on the Watch List; small layout fixes.

### Build 89 — 2026-09-17
- A cleaner look: consistent line icons throughout, red import/export buttons
  and a tidier batch queue.

### Build 88 — 2026-09-15
- New text-size setting.
- Report-a-problem tool that scrubs personal details from your logs.
- Sign-in trouble help.
- The queue keeps your last run.

### Build 87 — 2026-09-13
- Settings can no longer change mid-download.
- The update check runs at launch even during the startup scan.

### Build 86 — 2026-09-13
- Overview reorganised with a Quick Settings card.
- Database viewer column resizing and dividers fixed; Export CSV removed.
- About page and README refreshed.

### Build 85 — 2026-09-13
- Screens fill the window, the Update page is wider, and tooltips no longer
  hide behind dialogs.

### Builds 78–84 — 2026-09-13
- Updates moved to their own page under Settings, listing the build's
  components (yt-dlp, FFmpeg and so on).
- The activity log records each update as it installs.
- The update pop-up leads with the release notes and shows a clear scan
  notice; fixed garbled text in it.
- SoundCloud cookie support, with a cookie setup guide in its own window.
- The update check result shows on Overview.
- Share a Watch List: choose which channels to export, and resolve clashes on
  import.
- Remote Access parked for now.
- Sidebar naming and styling polish.

### Builds 76–77 — 2026-09-11
- Export and import a shareable Watch List.
- Genre tags coloured by platform.
- Notifications are marked read when their link is used.
- The update check runs shortly after launch; clearer "auto-add to Watch
  List" wording.

### Builds 70–75 — 2026-09-10
- The Watch List stops instantly, with a countdown.
- "Download and install" stops a running Watch List scan by itself.
- Warning when browser-cookie setup needs attention.
- Notifications trimmed to the newest 20.
- Prompt when adding a link with no genre; Start accepts a pasted link
  directly.
- The About screen shows the correct version.
- Installer improvements for fresh installs and upgrades.
- Build 72 was a test build with no changes.

### Build 69 — 2026-09-07
- Cleaner side panel and a polished Settings screen.

### Builds 66–68 — 2026-08-31 to 2026-09-02
- New **dark theme**, chosen per device in Settings.
- On first run the Watch List fills itself from your existing crate folders.
- Close confirmation and an "update is waiting" prompt.
- Home folder clean-up and Downloads screen polish.

### Builds 62–65 — 2026-08-30
- The window minimises to the system tray, and the tray icon reopens it.
- The Watch List scans for new uploads at startup.
- Scheduled auto-downloads.
- Fixed `debug.log` not being written; Watch List downloads show on the
  Downloads screen.
- Downloads screen fixes.

### Build 61 — 2026-08-29
- **DJ-CrateBuilder 2.0: the new web interface is now the app** — live
  downloads, Watch List, log viewers and database viewer.

> **Note for builds 60–84:** a Watch List scan still running during an update
> made the update roll back and offer itself again. Builds in this range
> carried a notice asking you to stop scans first. From build 71, "Download
> and install" stops the scan for you.

---

## Version 1.3 — nightly channel

Builds 1–60 were the first nightly builds, delivered by the in-app updater
introduced in June 2026.

### Builds 57–60 — 2026-08-23
- Faster Watch List scans, full track-tag repair, remembered window position
  and clearer errors.
- Dropdowns no longer change when you scroll over them; sturdier FFmpeg
  version detection.
- Updates wait for downloads to finish and retry the FFmpeg swap instead of
  failing.
- Dialog progress bars match the red accent.

### Builds 54–56 — 2026-08-20 to 2026-08-23
- Skip any queued channel instantly; faster downloads.
- Refreshed FAQ and a tidier Settings tab.
- Several download and settings fixes; updated yt-dlp.

### Builds 50–53 — 2026-08-16
- Tracks carry their genre. New tools: Fix ID3 Genre Fields, Remove
  Duplicates, and a cover-art on/off switch.
- Duplicate database entries from earlier builds are detected and can be
  merged.
- Premieres no longer count as new downloads or fail mid-batch; channel cards
  show how many are scheduled.
- Fixed downloads failing with a permission error; updated security
  certificates.

### Builds 47–49 — 2026-07-25 to 2026-07-29
- The Watch List remembers tracks that permanently failed.
- Scanning while offline no longer marks every channel as needing Fix Link.
- Cleaner log viewer toolbar; Force Download asks before re-processing a
  channel.

### Builds 40–46 — 2026-07-21 to 2026-07-22
- **Change a channel's genre** from the Watch List Edit dialog: folder, tracks
  and database move together. The database heals itself if you moved a folder
  in Explorer.
- Settings that can't change mid-download lock (and grey out) until you
  cancel.
- Clicking the app icon while it's minimised to the tray brings the window
  back.
- Genre folders are only created when a download starts.
- Genre platform picker, Remove Genre, and clearer format-conversion wording.

### Builds 34–39 — 2026-07-21
- Automatic FFmpeg updates.
- Fixed missing artwork and wrong titles for SoundCloud playlist/set
  downloads.
- Skip button in Fetch Missing Artwork.
- Genre handling fix, hover feedback and other UI polish.

### Builds 31–33 — 2026-07-20
- Cover art embeds even with "Keep original format" (`.webm` saves as
  `.opus`); database rebuilds keep artwork.
- Fetch Missing Artwork recovers lost video IDs and shows per-platform stats.

### Builds 23–30 — 2026-07-14 to 2026-07-15
- **Cover art** from the source thumbnail, with a Fetch Missing Artwork tool
  for your existing library.
- Artwork tab in the Database window: see every track's art and spot what's
  missing.
- **Linux `.deb` package**, with in-app self-update; fixed mouse-wheel
  scrolling and the window icon on Linux.
- Clearer update status with an "Update Now" button.
- Watch List channel titles open the channel's page; Fix Link buttons
  highlighted in orange.

### Builds 4–22 — 2026-06-21 to 2026-06-22
- MP3s carry ID3 tags (title, encoder, source URL).
- Per-channel Force Download and Open Folder buttons; Force Download All;
  smarter Check Links.
- Automatic update check on launch, with a schedule picker.
- SoundCloud Fix Link picker with audio and web matches.
- The batch queue shows genre on Watch List items.
- Fixed blank duplicate Watch List cards and the cold-boot Watch List scan.
- The system tray uses the real app icon.
- Removed the antivirus warning shown before installing an update.
- About tab redesign and many button-style tweaks.

### Builds 1–2 — 2026-06-21
- The nightly update channel goes live.

---

## Version 1.3 — before the nightly channel (April–June 2026)

- **SoundCloud** channels on the Watch List alongside YouTube.
- **Automation:** background auto-check with auto-download, run at Windows
  startup, minimise to the system tray, and a startup-scan toggle.
- **Database window** to browse your downloads and Watch List, rebuild the
  index from the files on disk, and backfill missing download dates.
- **Folders Cleanup:** find files missing from the database and move them to
  the Recycle Bin after review.
- "Resolve" renamed to **Fix Link**; it detects duplicate channels.
- Only one copy of the app can run at a time.
- Help tooltips throughout, a log size limit, and cookie details hidden from
  logs.
- Automatic retry on network drops, and explicit bitrate selection.
- `debug.log` for troubleshooting, separate from the activity log.
- The installer points the download engine at the bundled FFmpeg.

## Version 1.2 — 2026-03-30

- First public release on GitHub: batch-download audio from YouTube and
  SoundCloud as MP3s, sorted into genre and channel folders, with a Watch List
  for new uploads and a Windows installer.
