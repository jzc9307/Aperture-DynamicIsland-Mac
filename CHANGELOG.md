# Changelog

## 0.6.0

- Refine Now Playing expansion so album artwork moves with the notch player. Show Explicit and Dolby Atmos badges when the source provides them.
- Add an animated Hello and interactive Aperture Tour. Update What’s New with four feature previews.
- Add Compress, Reveal in Finder and Copy Paths actions for File Tray selections.
- Expand Lock Screen artwork to the display edges, with motion for supported covers, a clock that adapts to the artwork, and an opaque extension using the cover’s colors.
- Keep expanded artwork through brief metadata gaps when skipping tracks.

[See the v0.6.0 release notes](docs/releases/v0.6.0.md).

## 0.5.2 — local candidate

- Preserve the curved notch shoulders and remove the visible inner glass rim in Clear, Glass and Half Glass.
- Fit the month calendar to its week count with consistent bottom spacing.
- Smooth player expansion by removing the separate moving-cover transition.
- Show Next in Playlist for ordered Apple Music playback when the sidebar is closed. AutoPlay previews use the open Playing Next sidebar.

## 0.5.1 — local candidate

- Make crowded-menu adaptation disabled by default for new and upgrading users.
- Reset the inherited enabled value once; preserve a subsequent explicit opt-in across relaunches.
- Reuse the existing v0.5.0 What’s New introduction and pictures.


## 0.5.0 — local candidate

- Keep Aperture attached while reducing its footprint around crowded application menus.
- Defer Hidden Bar auto-hide/reordering during menu interaction and clarify reveal labels.
- Add recognized slideshow handling plus manual Presentation Mode.
- Add multi-file selection/dragging, selected actions and missing-entry cleanup to File Tray.
- Use the corrected repository in signed update endpoints and packaging.
- Add Darwinzy Studio branding and dual copyright attribution.
- Show visual What’s New on first launch and once per newer version, with manual reopening.


## 0.4.0 — 6 December 2026

- Provider links remain Connected after the player quits and across Aperture relaunches; current playback availability is shown separately.
- Added a Settings menu icon and a cleaner four-logo Source section with connection status, native app connection actions and compact browser setup sheets. Existing source options and controls remain.
- Added bounded Spotify Web player discovery through browser accessibility without embedding API credentials. YouTube Music has its own browser setup row and URL identification. Browser integration availability depends on the exposed player; native Up Next behavior is retained.

- Removed Phone Calls and fixed the Settings sidebar focus outline.
- Fixed Up Next for Apple Music Autoplay recommendations and Spotify desktop queues, including separate Music title/artist elements and Spotify rows with multiple artists. Added Spotify connection/setup and supported-control handling.
- Added signed Sparkle ZIP/appcast updates with background downloads and install on quit.
- Added detailed DMG installation/Open Anyway instructions, copyright and inline About licensing, and repository LICENSE.txt.
- Fixed compact artwork crossing into the physical notch when its waveform is hidden.


## 0.3.3 — local candidate

- Reconcile lock state after wake and recover stale lock-UI hints when unlock notifications are missed; clean up protected widget windows before desktop restoration.
- Keep a swipe's starting region and axis through its tail, preserve native calendar agenda scrolling, and respond to separate rapid gestures without a fixed cooldown.
- Bound fullscreen Accessibility query time to reduce stalls from waking or unresponsive apps.
- Verify saved settings and retained File Tray items across reload and local installation. Original Settings visuals and existing Lock Screen spacing retained.
- Physical lid-close/reopen verification and the real public GitHub Install & Relaunch test remain pending.

## 0.3.2 — local candidate

- Reduced Lock Screen player top padding to 16 points and preserved native Glass/Clear material treatment; original Settings previews retained.

- Calendar widget-style month grid with selected-day events, past/later-month browsing, Today and Day view.
- Calendar agenda scrolling takes priority over island activity gestures under the pointer; removed hidden list truncation.
- Fixed premature AirDrop Sending and false Sent on picker cancellation. Native macOS owns outgoing progress; accepted incoming activity and real errors remain supported.


## 0.2.0 — unreleased

**Not uploaded yet.** See the [v0.2.0 preview notes](docs/releases/v0.2.0.md) for feature behavior and release limitations.

### Added

- AirDrop activity at the notch, sending from File Tray or Choose Files, and separate send/receive expansion preferences.
- Apple Music Up Next with next-track metadata, artwork lookup, and a countdown ring. The lead time is configurable from 2–10 seconds, defaulting to 5; Music’s Playing Next sidebar must be open.
- Floating screenshot thumbnails, promised files and image-only File Tray drops, with retained copies for temporary sources and visible import errors.

### Improved

- Live frequency-band visualization and shared updates across compact, expanded and Lock Screen music views.
- Artwork-derived waveform visibility on dark covers.
- Player alignment, expanded waveform size, long time labels and bottom spacing with or without volume.
- Idle hover feedback, artwork transitions and reduced-motion handling.
- AirDrop completion/interruption cleanup and activity ownership.
- Menu-bar hiding reevaluation after new app launches and late status-item registration.

Phone-call integration is experimental and awaits real incoming/outgoing tests. Native AirDrop consent remains in macOS. Animated Lock Screen album artwork is not included.

## 0.1.0

- Compact and expanded Now Playing, Calendar, and Duo views.
- All Media keeps paused sources available, switches to a playing source when the current one stops, and reads compatible browser video controls.
- Four appearances, live notch calibration, and optional trackpad haptics at tuning steps.
- File Tray with drag and drop, horizontal scrolling, and hover-to-remove.
- Grouped menu-bar hiding with an arrow to reveal items and an adjustable idle timer.
- Bluetooth device icons, Focus notifications, Gaming Focus, and battery indicators.
- Separate Lock Screen music player and status widgets, an unlock animation, and GitHub release checks.
