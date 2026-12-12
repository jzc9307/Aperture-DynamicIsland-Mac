<div align="center">
  <img src="docs/aperture.png" width="88" alt="Aperture app icon" />
  <h1>Aperture</h1>
  <p>Music, your day and the files you’re working with, right at the notch.</p>
  <p>Darwinzy Studio</p>
  <p><strong>Apple silicon · macOS 15 or later</strong></p>
  <p><a href="https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/latest">Download</a> · <a href="docs/GETTING-STARTED.md">Getting started</a> · <a href="#whats-new-in-v060">What’s New</a> · <a href="CHANGELOG.md">Changelog</a></p>
  <img src="docs/screenshots/v060/now-playing.gif" width="760" alt="The Timeless album cover moves smoothly as Aperture’s notch player opens and closes." />
</div>

## What’s New in v0.6.0

| Feature | What you can do |
| --- | --- |
| [Smoother Now Playing](#now-playing) | Open the player and watch the cover move with it. See Explicit and Dolby Atmos badges when your source supplies that information. |
| [Aperture Tour](#aperture-tour) | Start with an animated Hello and try Now Playing, Calendar, File Tray and Lock Screen in the app. |
| [File Tray actions](#file-tray) | Select files and compress them, reveal them in Finder or copy their paths. |
| [Full-screen Lock Screen artwork](#lock-screen) | Tap a cover to fill the display. Supported Apple Music covers can play in motion. |

Aperture shows **What’s New** once for the app version after launch. Open **What’s New…** from the menu bar to revisit the previews. [v0.6.0 release notes](docs/releases/v0.6.0.md)

## Download and install

Download the **macOS arm64 DMG** from [GitHub Releases](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/latest). Open it, drag **Aperture** into **Applications**, and launch the installed copy. Use the [installation guide](docs/INSTALL-MAC.md) if macOS asks you to approve first launch.

Aperture supports Apple silicon Macs on **macOS 15+**. Native Liquid Glass is available on **macOS 26+**. Use **Settings → Update** to check for signed updates or enable automatic installation when Aperture quits.

## Now Playing

The compact notch shows album artwork and a waveform. Click to expand for elapsed time, seeking, playback and volume. In **Settings → Now Playing**, you can choose an extra control, adjust when a paused track disappears, and choose whether to show the **Explicit** or **Dolby Atmos** badges. Badge availability depends on the player and the track metadata.

Use **All Media** to follow detected players together or choose Apple Music, Spotify or the system source. With multiple sessions available, swipe right over the expanded player to switch. In Duo, swipe over the music side. Compatible browser players use playback details exposed by the browser. Sign in to the music service in your browser.

For a waveform driven by the actual audio, enable **Use live waveform** and grant system-audio access if prompted. Aperture processes the audio in memory.

### Up Next

<img src="docs/screenshots/v060/up-next.gif" width="650" alt="A five-second Up Next countdown beside the Open Hearts title and Hurry Up Tomorrow artwork." />

Enable **Up Next peek** and choose a **2–10 second** lead time. With Device Control enabled, Aperture can read the exposed **Playing Next** sidebar in Music or **Queue** panel in Spotify. Apple Music’s actual AutoPlay picks depend on the exposed sidebar. With the sidebar closed, Aperture can show **Next in Playlist** for supported ordered playback. The row hides when Aperture has no reliable next track.

## Lock Screen

<img src="docs/screenshots/v060/lock-artwork.gif" width="760" alt="The native Lock Screen preview expands Timeless artwork from the music widget into a full-display backdrop and then returns to the compact widget." />

Enable the music widget in **Settings → Lock Screen**. Tap the album cover to fill the display. The player moves down, the title and artist sit in the center, and the clock chooses black or white against the artwork. Tap outside the player to return to the compact view.

Square still covers blend into their own colors at the sides. Compatible Apple Music releases can use animated artwork when **Motion artwork** is enabled and motion artwork is available. During a quick skip, Aperture can hold the last cover while the new track loads.

Choose **Glass** or **Clear**, enable the volume slider, and arrange optional battery, device, Focus, Calendar and weather badges. macOS handles sign-in and authentication.

## Aperture Tour

<img src="docs/screenshots/v060/tour-hello.gif" width="680" alt="Aperture’s first-launch Hello lettering draws on screen above the Next and Skip Tour buttons." />

On first launch, **Hello** leads into a hands-on tour. Continue to see permission prompts for supported features, or skip and configure them later. The previews let you open the music player, switch Calendar views, add a sample tray file and expand Lock Screen artwork. Replay it from **Aperture → Aperture Tour…** in the menu bar.

## File Tray

<img src="docs/screenshots/v060/file-tray.gif" width="700" alt="The File Tray opens and a Timeless artwork file appears, then the preview returns to an empty tray." />

Drag a file toward the notch, swipe up over the island, or open File Tray from the menu. Add files with **+**, then drag them back into Finder or a compatible app. Use **⌘** to select individual items, **⇧** for a range and **Space** to preview.

The **•••** menu lets you **Compress…**, **Reveal in Finder** or **Copy Paths** for the selection. You can also hand off files to macOS AirDrop. Dragging in a floating screenshot can retain a local copy. Removing a tray entry leaves the original file in place.

## Calendar and Duo

<img src="docs/screenshots/v060/calendar.gif" width="700" alt="Aperture switches from the daily agenda to the month grid and back." />

Connect Calendar and choose the calendars you want to see. Open the island for the day’s agenda, then click the date or swipe over the date column to browse the month. **Duo** puts playback controls and your schedule side by side. Optional reminders, empty-day weather and time-to-leave estimates are available in Settings.

## Fit and visibility

| Setting | What it changes |
| --- | --- |
| **General → Appearance** | Choose Black, Clear, Glass or Half Glass for the expanded island. |
| **General → Adapt to crowded app menus** | Give app menus more room when crowding is detected. This is opt-in. |
| **Menu Bar → Hidden Bar** | Tuck eligible app icons away and reveal them from Aperture’s arrow. |
| **App Rules** | Keep the island normal, compact or hidden for specific apps. |
| **Keyboard Shortcuts** | Open activities such as File Tray or switch media sources from the keyboard. |

Aperture can also show charging, Bluetooth, Focus, volume and brightness notifications. Use Settings to control which activities appear during a slideshow, in full screen or while gaming.

## More information

- [Getting started and permissions](docs/GETTING-STARTED.md)
- [Installation and signature details](docs/INSTALL-MAC.md)
- [Changelog](CHANGELOG.md) and [all releases](https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases)
- [Third-party notices](docs/THIRD-PARTY-NOTICES.txt)

The clips are captures of Aperture’s macOS views using *Hurry Up Tomorrow* artwork and sample playback, calendar and tray data. *Timeless* is by The Weeknd and Playboi Carti. The Lock Screen clip shows Aperture’s expansion animation using the still cover.

## License

Copyright © 2026 jzc9307 and Darwinzy Studio. Aperture is closed source. Official releases may be used under [LICENSE.txt](LICENSE.txt).
