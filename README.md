<img width="1983" height="793" alt="Aperture" src="https://github.com/user-attachments/assets/41176a2b-c607-4cec-825d-a569c8c523fe" />
<div align="center">

<h1>Aperture</h1>

<p>Music, your next event, quick file transfers, and useful status updates—within reach at the notch.</p>

<p>
  <img src="docs/readme-feature-badges-1.svg" width="420" alt="Apple silicon · macOS 15 or later · Now Playing" />
  <img src="docs/readme-feature-badges-2.svg" width="420" alt="Lock Screen · File Tray · In-app updates" />
</p>

<p><a href="#download">Download</a> · <a href="docs/GETTING-STARTED.md">Quick start</a> · <a href="#feature-tour">Feature tour</a> · <a href="#versions">All versions</a> · <a href="CHANGELOG.md">Changelog</a></p>

<img src="docs/screenshots/now-playing.gif" width="900" alt="Aperture demonstration: compact artwork expands into the music player, reveals volume, and returns to the notch" />

<p><img src="docs/readme-metadata-badges.svg" alt="Installer: DMG · Channel: GitHub Releases · Guide: Getting started · App: Closed source" /></p>

<p><sub>Native Liquid Glass requires macOS 26 or later.</sub></p>

</div>

## Download

**[Download Aperture v0.5.0 for Apple silicon](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/download/v0.5.0/Aperture-0.5.0-macOS-arm64.dmg)** · macOS 15 or later

Open the DMG, read **START HERE – Install**, drag Aperture into **Applications**, then launch it. If macOS blocks this non-notarized build, follow the app-specific **Privacy & Security → Open Anyway** steps in the [installation guide](docs/INSTALL-MAC.md).

[Release notes](docs/releases/v0.5.0.md) · [All release assets](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.4.0) · [Permissions and first steps](docs/GETTING-STARTED.md)

## In development · v0.5.0

An anchored, menu-aware notch; calmer Hidden Bar behavior; presentation controls; multi-file File Tray; and a visual What’s New window from **Darwinzy Studio**. [Preview the changes](docs/releases/v0.5.0.md). v0.4.0 remains the published download until v0.5.0 is released.

<img src="docs/screenshots/whats-new-v050.png" width="800" alt="Preview of Aperture v0.5.0’s native What’s New window with darwinzy above STUDIO" />

## New in v0.4.0

**More music. Cleaner connections. Easier updates.**

- **Apple Music and Spotify:** playback controls, artwork and Up Next from the native app’s exposed queue, including Apple Music Autoplay recommendations.
- **Four recognizable source rows:** Apple Music, Spotify, Spotify Web and YouTube Music setup in one place. A saved **Connected** link stays connected when you close the player.
- **Browser playback:** a focused setup sheet uses your existing browser sign-in. Spotify Web can follow supported playback through All Media, without an API key.
- **Signed background updates:** after installing v0.4.0, future updates can download automatically and install when Aperture quits. **Check for Updates** also lets you install and relaunch immediately.
- **Small fixes that matter:** artwork stays clear of the physical notch with the compact waveform off, Settings loses its square focus outline, and copyright and license text appear directly in About. Phone Calls has been removed.

<div align="center">
<img src="docs/screenshots/sources-v040.gif" width="650" alt="Native Source settings demonstration: four provider rows, Spotify Web setup, then a saved Connected state" />
<p><sub>Choose a source. Connect once. Keep the link when the player closes.</sub></p>
</div>

Browser support depends on the playback information your browser exposes. Up Next uses the **Apple Music or Spotify Mac app**, not their web players. YouTube Music has a setup entry; live playback compatibility has not yet been verified.

## Feature tour

| Area | What you can do |
| --- | --- |
| [Now Playing](#music-without-the-window-switching) | Expand from the notch to see artwork, playback controls, and volume. |
| [Lock Screen](#your-music-on-the-lock-screen) | See music playback and optional status widgets while your Mac is locked. |
| [Calendar](#your-day-alongside-your-music) | Check the next event, look through the agenda, or open the month view. |
| [File Tray](#a-place-to-put-things-for-a-moment) | Drop files within reach and send them with AirDrop when you need to. |
| [Hidden Bar](#hidden-bar) | Tuck away app icons and reveal them when you need them. |
| [App rules and shortcuts](#your-apps-your-shortcuts) | Choose when the island appears and reach activities from the keyboard. |
| [Appearance](#fit-feel-and-appearance) | Adjust how the island fits your display and reacts to your input. |

## Music without the window-switching

Artwork and a small waveform sit beside the notch while music plays. Open the island for the song title, artist, elapsed and remaining time, a seek bar, and playback controls. Close it when you’re done; the compact view keeps the essentials visible.

<img src="docs/screenshots/player.png" width="900" alt="Expanded player showing Night Drive by Aperture Sessions, playback progress, shuffle, previous, pause, next, and audio output" />

- **Control playback:** play or pause, go to the previous or next track, and seek through a song. The controls available depend on the source.
- **Choose the extra button:** show Favorite, Shuffle, Repeat, or Copy in **Settings → Now Playing**. Favorite is available for Apple Music.
- **Adjust volume:** click the audio-output icon to reveal the inline volume slider. Volume adjustment depends on the output device.
- **Make it yours:** choose a progress-bar style, hide extra title text, select a title badge, or disable the compact waveform.
- **Choose what stays visible:** set the compact idle delay after pausing, or hide the island’s media activity while the source app is active.

<details>
<summary><strong>See the player with volume open</strong></summary>
<br />
<img src="docs/screenshots/player-volume.png" width="900" alt="The music player with an inline volume slider beneath the playback buttons" />
</details>

### One place for multiple sources

Keep **All Media** selected to follow detected music apps and compatible browser players together, including paused sessions. Prefer one player? Choose **Apple Music**, **Spotify**, or **Automatic · System** instead. Reconnect and Switch Source remain available.

Swipe right over the expanded player to switch sources; in Duo, swipe over the left-hand music panel. When one source stops, another playing source can take over. Music gets priority when music and video are both active.

The source rows distinguish **a saved connection** from **what is playing now**. Closing Spotify does not erase its Connected status; the row simply says the Mac app is closed. For browser music, choose Connect, open the web player, sign in there and start a song. No account password is entered into Aperture.

<details>
<summary><strong>See the Spotify Web setup sheet</strong></summary>
<br />
<img src="docs/screenshots/spotify-web-setup.png" width="560" alt="Spotify Web connection sheet with All Media, Device Control and browser playback checks" />
</details>

### Up Next, before the song changes

<img src="docs/screenshots/up-next.gif" width="900" alt="Up Next preview with the next song’s cover, title and artist, and a five-second countdown ring" />

Near the end of an Apple Music or Spotify desktop track, **Up Next** can show the next song’s cover, title and artist with a countdown circle. Choose how early it appears in **Settings → Now Playing → Show Up Next before end**: **2–10 seconds**, with **5 seconds** as the default.

**Keep the source app’s window and its Playing Next / Queue panel open**, with Device Control permission enabled. Aperture reads that exposed queue, including supported Apple Music Autoplay recommendations; it does not guess from playlist order. Repeat-one, paused playback and stale queue information do not produce a next-song announcement. Missing artwork does not hide the preview. Spotify Free may insert an advertisement before a queued song.

### A waveform that follows the sound

Enable **Use live waveform** to visualize system audio across six frequency bands. Bass, midrange, and treble respond independently, and compact and expanded music views receive the same live signal. The artwork supplies the color; darker colors are lifted so the bars remain visible against black.

Live visualization requires system-audio access. Audio is processed in memory and is not recorded to a file. With live mode off, Aperture uses a decorative playback animation instead.

## Your music on the Lock Screen

<img src="docs/screenshots/lock-screen.gif" width="900" alt="Lock Screen demonstration showing battery, Focus and Calendar badges above a glass-style music widget with artwork, track details, playback controls and optional volume" />

**The Lock Screen has its own music widget.** It brings the current cover, song title and artist, progress, and playback controls into a separate floating player while your Mac is locked.

The widget includes **shuffle, previous, play/pause, next, and the current audio-output indicator**. Use its seek bar to change position in a compatible source. Enable **Show volume control** for a volume slider below the transport buttons. Source and output-device limitations still apply.

In **Settings → Lock Screen**, you can:

| Setting | What it changes |
| --- | --- |
| **Now Playing widget** | Show or hide the separate music player. |
| **Glass / Clear** | Choose the music widget’s material style. The native Liquid Glass appearance requires macOS 26+. |
| **Idle duration** | Keep a paused track visible for your chosen period, from 1 to 60 minutes. |
| **Show volume control** | Add or remove the volume row. |
| **Vertical offset** | Move the player higher or lower on the screen. |
| **Status widgets and order** | Choose battery, connected devices, Focus, Calendar and optional weather, then arrange their order. |
| **Show on screen saver** | Allow the Lock Screen presentation during the screen saver; status badges hide while the screen saver is active. |

Widgets enter and dismiss with the lock presentation. On unlock, they leave the screen and the notch plays its unlock animation. Optional lock/unlock sounds and a keep-awake duration are available too.

**The clock, wallpaper, password field, and authentication remain part of macOS.** Aperture adds its widgets; it does not replace the system Lock Screen. The [Lock Screen setup guide](docs/GETTING-STARTED.md#lock-screen-music-and-status-widgets) explains the controls and appearance options.

## Your day, alongside your music

<img src="docs/screenshots/calendar-browsing.gif" width="900" alt="Native Calendar demonstration moving between the date panel and month grid, then selecting a day to read its agenda" />

**Calendar** shows today’s date and events, with upcoming days in a scrolling agenda. Event cards include their time and, when available, location. Open an event from its card. Swipe horizontally over the left date area or click the date to open the Calendar widget-style month grid. Choose any date to see that day’s events on the right, including past dates and later months. Scrolling over the right agenda keeps you in Calendar. Optional event indicators can be enabled.

**Duo** keeps a compact music player and today’s schedule side by side. You can check your next event and control playback in the same panel.

Choose which calendars appear, set event reminders and Quick Peek behavior, and optionally enable a **time-to-leave estimate** for mapped events. You can also show weather on an empty day after selecting a weather city.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/calendar.png" alt="Calendar with today’s Design review and upcoming sample events" /><br /><strong>Agenda</strong></td>
<td width="50%"><img src="docs/screenshots/calendar-month.png" alt="Calendar widget-style month grid with the selected day’s sample events" /><br /><strong>Month view</strong></td>
</tr>
</table>

## A place to put things for a moment

<img src="docs/screenshots/file-tray.gif" width="900" alt="File Tray demonstration filling with sample artwork and a text document, including the AirDrop shortcut" />

Drag files toward the notch to open **File Tray**, or swipe up over the island to open it directly. Add more with **+**, scroll horizontally through the tray, and drag an item back out into a compatible app or Finder folder. Double-click a tile to open its file. Hover over it to reveal the remove button.

Removing a tile removes it from the tray; it does not delete the original file. **Floating screenshot thumbnails and temporary image drops are supported**, retaining a local copy so the tray item survives after the temporary source disappears. Files stay in the tray when you close and reopen it.

Use the tray’s AirDrop button to send its files through macOS. Swipe down to return to your activities.

## AirDrop, at the notch

<img src="docs/screenshots/airdrop.gif" width="900" alt="AirDrop activity demonstration with a file preview, a small AirDrop badge, an activity ring, and a received confirmation" />

Send files from File Tray or **Settings → AirDrop → Choose Files**. macOS handles outgoing recipient selection and transfer progress; Aperture reports errors without claiming Sending or Sent from the picker callbacks. Aperture shows accepted incoming activity, with an option to expand while receiving. When a received file is available, the island can show its thumbnail and a completion state, then clear the activity.

**Accept or decline incoming requests in macOS.** The native AirDrop prompt and completion notification remain enabled. Aperture’s ring indicates transfer activity; it is not a measured byte-progress percentage. The file preview becomes available after import, rather than before consent.

## Hidden Bar

Keep the icons you rarely touch out of the way, then bring them back with Aperture’s arrow.

<div align="center">
<img src="docs/screenshots/hidden-bar-settings.png" width="700" alt="Aperture’s native Hidden Bar settings: hide app icons, hide only when space is tight, include optional controls, auto-hide delay and island clearance" />
<p><sub>Hide when the island needs room, or keep eligible icons tucked away until you ask for them.</sub></p>
</div>

| Set it up | How it feels |
| --- | --- |
| **Hide app icons** | Tuck eligible application icons away. |
| **Only when space is tight** | Make room when the expanded island needs it. Turn this off to keep the group hidden by default. |
| **Include Siri, Now Playing & Text Input** | Add eligible system controls as a second reveal group. |
| **Auto-hide after** | Let the revealed icons tuck themselves away after your chosen delay. |

**One arrow, a simple cycle:** reveal app icons → reveal optional controls, if enabled → tuck the groups away. The separate Aperture icon opens the app menu.

Wi-Fi, Battery, Control Center and Live Activities stay available. Which other icons can be hidden depends on macOS and the source app; some icons cannot be reordered.

## Your apps, your shortcuts

Give each app a different rule: show the island normally, keep it compact, or hide it. Add global keyboard shortcuts to reach activities such as File Tray without leaving your current app.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/app-rules-v040.png" alt="Native App Rules settings with fictional example rules for compact and hidden island visibility" /><br /><strong>Visibility that fits the app</strong><br />Keep the island useful while you work or present.</td>
<td width="50%"><img src="docs/screenshots/shortcuts-v040.png" alt="Native Keyboard Shortcuts settings for the island, File Tray, next activity and next media source" /><br /><strong>Reach it from the keyboard</strong><br />Assign the shortcuts that suit your workflow.</td>
</tr>
</table>

## Small updates, when they matter

<img src="docs/screenshots/status-v040.gif" width="900" alt="Native compact island demonstrations cycling through charging, headphones connected and Focus enabled" />

See charging and low-battery updates, recognized Bluetooth connections, Focus changes, and volume or brightness adjustments at the notch. Watches, mice, keyboards, controllers and audio devices have device-specific symbols. Focus options let you choose which notification types remain allowed and whether a Focus glyph replaces the waveform.

## Fit, feel, and appearance

<img src="docs/screenshots/notch-tuning.png" width="900" alt="Notch tuning preview with a small width adjustment" />

Choose **Black, Clear, Glass, or Half Glass** for the expanded island. Adjust width and height from **−2 to +2 display pixels** in **Settings → General → Tuning**; **Fit** uses the reported notch geometry. A red preview makes the adjustment visible.

The idle island responds gently to the pointer. You can also enable hover-to-expand, set its delay, tune spring response and damping, and use trackpad haptics on compatible hardware. Visibility options cover full-screen apps, gaming, and Mission Control.

## Versions

| Version | Download and details |
| --- | --- |
| **v0.4.0 · Latest** | [Download](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.4.0) · [What’s new](docs/releases/v0.4.0.md) |
| v0.3.3 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.3.3) |
| v0.3.2 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.3.2) |
| v0.3.1 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.3.1) |
| v0.3.0 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.3.0) |
| v0.2.0 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.2.0) |
| v0.1.0 | [Release](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.1.0) |

Users on **v0.3.1–v0.3.3** can install v0.4.0 through their existing **Download Update → Install & Relaunch** flow. Earlier versions need one manual installation. Background downloads and installation on quit apply to future updates after v0.4.0 is installed, with automatic updating enabled. macOS may still ask for approval.

---

**About these visuals:** demonstrations are rendered from Aperture’s native views with fictional tracks, sample events, disposable files and staged connection states. The Hidden Bar image shows its actual configuration interface. These illustrate the UI rather than recording sign-in, transfer speed or a personal desktop. Glass appearance varies with the wallpaper and macOS version.

For permissions and feature setup, read [Getting started](docs/GETTING-STARTED.md). Aperture is closed source; this repository contains documentation and release information. [Third-party notices](docs/THIRD-PARTY-NOTICES.txt).

## License

Copyright © 2026 jzc9307 and Darwinzy Studio. Aperture is proprietary software; official releases may be installed and used under [LICENSE.txt](LICENSE.txt). Third-party components retain their own licenses.
