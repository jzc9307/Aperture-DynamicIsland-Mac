<img width="1983" height="793" alt="Aperture" src="https://github.com/user-attachments/assets/41176a2b-c607-4cec-825d-a569c8c523fe" />

<div align="center">
  <h1>Aperture</h1>
  <p>Your music, next event, files and useful status updates at the Mac notch.</p>
  <p><strong>Darwinzy Studio · Apple silicon · macOS 15 or later</strong></p>
  <p><a href="https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/latest">Download</a> · <a href="#whats-new-in-v060">What’s New</a> · <a href="#feature-tour">Feature tour</a> · <a href="docs/GETTING-STARTED.md">Setup guide</a> · <a href="CHANGELOG.md">Changelog</a></p>
  <img src="docs/screenshots/v060/now-playing.gif" width="860" alt="Aperture’s compact notch expands into the Timeless player and closes again." />
</div>

## Download and install

Download the **macOS arm64 DMG** from [GitHub Releases](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/latest). Open it, drag **Aperture** into **Applications**, and launch the installed copy. If macOS asks you to approve the first launch, follow the app-specific steps in the [installation guide](docs/INSTALL-MAC.md).

Aperture runs on Apple silicon Macs with macOS 15 or later. Native Liquid Glass requires macOS 26 or later. Choose **Settings** from the Aperture menu-bar icon or right-click the island.

## What’s New in v0.6.0

<img src="docs/screenshots/v060/whats-new.png" width="760" alt="The Aperture 0.6.0 What’s New window demonstrating Now Playing with Timeless artwork." />

- **Smoother Now Playing.** Artwork moves with the player as the notch expands. Explicit and Dolby Atmos badges appear when supplied by the playback source.
- **A guided first launch.** An animated Hello leads into interactive previews for music, Calendar, File Tray and Lock Screen artwork.
- **More ways to use File Tray.** Compress a selection, reveal it in Finder or copy its paths from the tray.
- **Edge-to-edge Lock Screen artwork.** Tap the cover to bring it full screen. Still covers extend into their own colors, supported motion covers can animate, and the clock adapts to the image. A short metadata gap while skipping tracks keeps the previous cover visible.

**What’s New** opens once for the installed version. Reopen it or the tour from the Aperture menu. [Full v0.6.0 release notes](docs/releases/v0.6.0.md)

## Feature tour

| Area | In Aperture |
| --- | --- |
| [Now Playing](#now-playing) · [Music sources](#music-sources) · [Up Next](#up-next) | See artwork at a glance, control playback, switch sources and preview the next track. |
| [Lock Screen](#lock-screen) | Control music while locked, expand album artwork and choose status widgets. |
| [Calendar, Duo and weather](#calendar-duo-and-weather) | Browse your agenda, display music beside your day and choose reminders. |
| [File Tray](#file-tray) · [AirDrop](#airdrop) | Gather files, preview them, run actions and share with macOS. |
| [Hidden Bar](#hidden-bar) · [Crowded menus](#crowded-menus-and-presentation) | Hide eligible menu-bar items and control when the notch makes room or disappears. |
| [Notifications](#notifications) | See battery, Bluetooth, Focus, brightness and volume changes. |
| [Appearance and gestures](#appearance-and-gestures) · [App rules and shortcuts](#app-rules-and-keyboard-shortcuts) | Choose where Aperture appears and how you open it. |
| [Aperture Tour](#aperture-tour) · [Updates and About](#updates-and-about) | Try the features, manage updates and find version and license information. |

## Now Playing

<img src="docs/screenshots/v060/player-controls.gif" width="780" alt="The Timeless player reveals its inline volume slider and closes the slider again." />

The compact notch keeps album artwork and a waveform within view. Click it to see the title and artist, elapsed and remaining time, seek bar, previous and next track, and play or pause. Click the audio-output icon to open inline volume. Seeking and volume depend on the source and output device.

| Control | Where it helps |
| --- | --- |
| **Favorite, Shuffle, Repeat or Copy** | Pick the extra button in **Settings → Now Playing**. Favorite is supported in Apple Music. |
| **Explicit and Dolby Atmos badges** | Choose the badges you want in **Now Playing**. They appear when the source provides the matching metadata. |
| **Compact artwork and waveform** | Disable the waveform or artwork flip, hide extra title text, or change the progress bar style. |
| **Idle duration** | Choose how long paused playback stays visible in the compact notch. You can also hide the activity while the source app is active. |
| **Quick Peek** | Briefly show the current track when it changes. Its duration is separate from the Up Next countdown. |

### Music sources

<img src="docs/screenshots/sources-v040.gif" width="600" alt="Aperture’s Source settings show the provider rows, Spotify Web connection flow and Connected state." />

- **All Media** follows detected music apps and compatible browser players. Use it to switch between available sessions, including paused ones. Playing music can take over when a source stops.
- **Apple Music** and **Spotify** can be selected directly. Approve macOS Automation when prompted for supported controls. Use **Reconnect** after repairing a connection or changing permissions.
- **Automatic · System** follows media surfaced by macOS. Available metadata and controls depend on the app.
- **Spotify Web and YouTube Music** have browser setup flows. Choose **Connect**, sign in to the service in your browser and play a track. Detection and control depend on what the browser player exposes. The Connected label reflects the saved connection, while the status text reflects current playback.

Swipe right on the expanded player to switch sources. In Duo, swipe over the music side. You can also assign **Next media source** in Keyboard Shortcuts.

### Up Next

<img src="docs/screenshots/v060/up-next.gif" width="700" alt="A five-second Up Next preview counts down to Open Hearts by The Weeknd." />

Turn on **Up Next peek** in **Settings → Now Playing**. Set the lead time to **2–10 seconds**. The default is five seconds. The preview shows the upcoming title, artist and cover when available.

For the real queue, keep Music’s **Playing Next** sidebar or Spotify’s **Queue** panel open and allow Device Control. **Open Queue** and **Check Queue** in Settings help confirm the connection. Apple Music’s actual AutoPlay picks require the exposed sidebar. With the sidebar closed, supported ordered Apple Music playback can show **Next in Playlist**. Paused playback, repeat-one and stale queue data suppress the preview. A Spotify Free ad can play before the queued song.

### Live waveform

Turn on **Use live waveform** to show six frequency bands driven by system audio. The bars use colors from the artwork. Approve system-audio access if macOS prompts you. The audio stays in memory. With live mode off, the waveform uses decorative playback motion.

## Lock Screen

<img src="docs/screenshots/v060/lock-artwork.gif" width="820" alt="Aperture’s Lock Screen preview opens Timeless from the compact player into a full-display backdrop and returns to the widget." />

Enable **Lock Screen** and its **Now Playing** widget in Settings. The compact player shows the cover, title, artist, progress, shuffle and transport controls. Click the cover to fill the display. The player moves down and centers the song details. The clock adapts to light or dark artwork. Tap outside the player to return.

Still covers can blend out to the display edges using their own colors. Enable **Motion artwork** to play supported Apple Music covers in motion. Aperture can keep the previous cover visible briefly while a new track’s artwork loads. macOS continues to handle sign-in.

| Settings | What they control |
| --- | --- |
| **Glass or Clear** | Choose the music widget’s material. |
| **Idle duration** | Keep a paused track visible for 1–60 minutes. |
| **Show volume control** and **Vertical offset** | Add the volume row and adjust where the compact widget sits. |
| **Widgets** and **Widget order** | Choose battery, connected devices, Focus and Calendar, then reorder the row. Weather has its own switch and city setting. |
| **Allow notifications while locked** | Choose which battery, connection, Focus, display and sound notifications can appear while locked. |
| **Show on screen saver**, **Keep awake**, **Play sound on lock/unlock** | Set screen-saver visibility, optional wake time and lock sounds. Status badges hide during the screen saver. |
| **Preview lock-screen widgets** | Try the presentation from Settings. The preview closes automatically after one minute. |

## Calendar, Duo and weather

<img src="docs/screenshots/v060/calendar.gif" width="740" alt="The native Calendar panel switches from the day agenda to the month grid and back." />

Open **Calendar** to see today’s date, event times and upcoming days in a scrolling agenda. Click the date or swipe across the date column to switch to the month grid. Select a day to see its events and click an event to open it. You can keep the month grid on by default or show day indicators only when you want them.

<img src="docs/screenshots/v060/duo.gif" width="740" alt="Duo keeps Timeless playback next to a sample studio session and switches to the Calendar activity." />

**Duo** puts a compact music player beside the schedule. In **Settings → Calendar**, choose which calendars appear and whether each is used in the activity, expanded view or both. Set reminder lead time, Quick Peek before a meeting or when it starts, peek duration, optional event sounds and the hourly chime. Calendar colors, activity suppression during events and optional event indicators can also be set here.

Enable **Weather** and choose a city to show conditions on empty days. The Lock Screen weather widget can use the same location. **Notify when time to leave** can estimate travel time for mapped events using Apple Maps and the available origin. [Calendar and weather setup](docs/GETTING-STARTED.md#calendar-and-duo)

## File Tray

<img src="docs/screenshots/v060/file-tray.gif" width="740" alt="The actual File Tray preview adds and removes a Timeless artwork file." />

Drag a file toward the notch, use **+**, or swipe up over the island to open the tray. Scroll sideways through items. Double-click to open a file or drag it out to Finder or a compatible app. Swipe down to return to your activities.

- **Select and preview.** Use **⌘** to select individual files, **⇧** to select a range and **Space** for Quick Look.
- **Work with the selection.** Open **•••** for **Compress…**, **Reveal in Finder**, **Copy Paths**, **Select All** or **Remove Selected from Tray**.
- **Keep screenshots at hand.** A dropped floating screenshot or temporary image can be retained locally so it survives after the temporary source disappears.
- **Maintain the tray.** Clear missing files or remove tray items while leaving original files in place. The tray keeps its entries between openings.

## AirDrop

<img src="docs/screenshots/v060/airdrop.gif" width="720" alt="Aperture’s native AirDrop activity shows the Timeless artwork arriving and confirms receipt." />

Send a file or a selection using the File Tray’s AirDrop button or **Settings → AirDrop → Choose Files…**. macOS handles choosing the recipient and outgoing transfer progress.

Accept an incoming transfer through the macOS prompt. Aperture can show an activity ring after acceptance, open the island if **Expand while receiving** is enabled, then show the imported file’s preview or an error. The ring shows activity. macOS supplies outgoing progress and completion.

## Hidden Bar

<img src="docs/screenshots/v060/hidden-bar.gif" width="900" alt="Live recording of the Mac menu bar. Aperture reveals the tucked app icons, then the icons slide away again while Wi-Fi, battery and Control Center stay visible." />

Turn on **Hide app icons** in **Settings → Menu Bar**. Aperture’s arrow reveals items and the separate Aperture icon opens the app menu. The recording above shows the actual menu bar tucking and revealing its app group.

| Option | What it does |
| --- | --- |
| **Hide app icons** | Tucks eligible app icons away. Flip it off to bring the full menu bar back. |
| **Only when space is tight** | Tucks icons when the expanded notch needs room. Turn it off if you prefer them tucked by default while Hidden Bar is enabled. |
| **Include Siri, Now Playing & Text Input** | Adds eligible optional controls as another group. Click the arrow again after showing apps to reveal that group when it’s available. |
| **Auto-hide after** | Sets how long a reveal lasts. Choose **Never** to leave the group showing until you tuck it away. |
| **Clearance from island** | Sets how much room Aperture leaves between the expanded notch and nearby menu items in automatic mode. |

With an optional group available, the arrow cycles through **app icons → optional controls → tucked away**. Wi-Fi, Battery, Control Center and Live Activities remain available. Which other items can be moved depends on how macOS and each app register them. Menu Bar settings can show an access prompt when required by your macOS version.

### Crowded menus and presentation

Enable **Adapt to crowded app menus** in **Settings → General** if you want the notch to respond when application menus need more room. It is off by default. This setting responds to app-menu crowding, while Hidden Bar controls eligible icons on the right side.

Choose **Hide during slideshows**, **Hide in fullscreen**, **Hide in mission control** or **Hide while gaming** individually. Use **Presentation Mode** from the menu for manual control. **Hide from screen capture** is available for supported capture paths. Per-app rules can further control visibility.

## Notifications

<img src="docs/screenshots/v060/system-alerts.gif" width="780" alt="Aperture’s actual notification components display charging, headphones connected, Focus, brightness and volume in sequence." />

| Settings page | What gets shown and what you can adjust |
| --- | --- |
| **Battery** | Charging, low-power mode and low-battery warnings. Set the threshold, duration, optional sound and whether to show the label or percentage. |
| **Connectivity** | Bluetooth connection changes with device-specific symbols for recognized headphones, watches, keyboards, mice and controllers. Connected devices show charge information when available. |
| **Focus** | Focus changes and a configurable Focus glyph. Choose which Focus can replace the waveform and which notifications can appear while Focus is active. |
| **Display** | Brightness changes with configurable progress style, label and percentage. Direct brightness adjustment depends on the display. |
| **Sound** | Volume changes with configurable progress style, label and percentage. Volume adjustment depends on the audio output. |
| **AirDrop** | Incoming transfer activity and file feedback. See [AirDrop](#airdrop) for the full flow. |

Use the notification previews in Settings to see supported alerts. **Replace system volume & brightness HUD** requires the macOS control permission shown in Settings.

## Appearance and gestures

<img src="docs/screenshots/v060/appearance.gif" width="780" alt="The actual expanded Aperture player shows multiple appearance settings over the same album artwork." />

Pick **Black**, **Clear**, **Glass** or **Half Glass** for the expanded notch. The compact notch stays black. In **General → Tuning**, adjust notch width and height by up to two display pixels in either direction or use **Fit** for the reported notch geometry. Choose a display or enable a simulated notch.

Set the idle activity to your preferred view or use **Most Recent**. Turn on hover-to-expand and choose a delay, or open the island with a click. Set contrast outline, progressive blur, notification duration, haptics and the gestures you want. Supported gestures include opening or closing the island, cycling activities, opening File Tray and skipping tracks. **Motion Lab** previews motion settings such as spring response and damping. Supported animations respect macOS Reduce Motion.

## App rules and keyboard shortcuts

<table>
<tr>
<td width="50%"><img src="docs/screenshots/app-rules-v040.png" alt="Aperture’s native App Rules settings with example app visibility rules." /><br /><strong>App Rules</strong></td>
<td width="50%"><img src="docs/screenshots/shortcuts-v040.png" alt="Aperture’s native Keyboard Shortcuts settings with four configurable actions." /><br /><strong>Keyboard Shortcuts</strong></td>
</tr>
</table>

In **App Rules**, choose an installed app and set the island to normal, compact or hidden while you use it. Give your presentation app a different rule from the apps you use every day.

In **Keyboard Shortcuts**, assign a global key combination to **Open / close island**, **Open File Tray**, **Next activity** or **Next media source**. Each binding can be changed or cleared from Settings.

## Aperture Tour

<img src="docs/screenshots/v060/tour-hello.gif" width="720" alt="The full Aperture welcome window draws its animated Hello lettering." />

On first launch, the animated **Hello** opens the tour. **Next** leads to Calendar and Device Control prompts as needed. You can skip and set them up later. During the tour you can expand the music player, switch the day and month views, add the sample file or expand the Lock Screen cover. Pause any looping preview to try it yourself, or reopen **Aperture Tour…** from the menu bar.

## Updates and About

Open **Settings → Update** to check for updates or install and relaunch immediately. When automatic checking and downloading are enabled, signed updates can install when Aperture quits. Settings and tray entries carry forward. The [changelog](CHANGELOG.md) and [GitHub Releases](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases) show earlier releases.

**Settings → About** lists the installed version, Darwinzy Studio credit, copyright, license and third-party notices. You can also reach Motion Lab from About.

## Permissions and data

Aperture asks for access when a feature needs it. Music controls can use Automation, exposed queues and browser media can use Device Control, and Calendar reads the calendars you connect. Live waveform analysis uses system audio in memory. Weather uses Open-Meteo and travel estimates use Apple Maps. See the [permissions and data guide](docs/GETTING-STARTED.md#permissions-and-data) for setup and details.

The Hidden Bar GIF is a live macOS menu-bar recording. The other feature previews are captures of Aperture’s native views with sample playback, event and transfer data. The music examples use real *Hurry Up Tomorrow* artwork and feature *Timeless* by The Weeknd and Playboi Carti. The Lock Screen demo shows Aperture’s zoom animation with the still cover.

## License

Copyright © 2026 jzc9307 and Darwinzy Studio. Aperture is closed source. See the [Aperture license](LICENSE.txt) and [third-party notices](docs/THIRD-PARTY-NOTICES.txt).
