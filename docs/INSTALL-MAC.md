# Start here · Install Aperture v0.6.0

**For Apple silicon Macs · macOS 15 or later**  
Native Liquid Glass requires macOS 26 or later.

Official release: https://github.com/jzc9307/Aperture-DynamicIsland-Mac/releases/tag/v0.6.0

## 1. Install the app

1. Download **Aperture-0.6.0-macOS-arm64.dmg** from the official release above.
2. Double-click the DMG in Downloads. A Finder window opens.
3. Drag **Aperture** onto the **Applications** shortcut in this window. Wait for copying to finish. If you are replacing an existing installation, quit Aperture first and choose **Replace** when Finder asks.
4. Eject the Aperture disk image from Finder's sidebar.
5. Open **Finder → Applications → Aperture**. Run the installed copy, rather than the copy inside the DMG.

## 2. If macOS blocks the first launch

This release uses a persistent local development signature. It is **not Apple Developer ID signed or notarized**, so macOS can show an unidentified-developer or verification warning. The signed updater is separate from Apple's first-launch approval.

Only continue if you obtained this exact release from the official repository and trust its publisher:

1. Try opening the installed **Applications/Aperture** once, then dismiss the warning.
2. Open **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to **Security**. Find the message about **Aperture** and click **Open Anyway**, if macOS offers it.
4. Authenticate using the system prompt if requested. In the app-specific confirmation, choose **Open**.
5. Future launches normally use the saved exception for this app.

If Open Anyway is missing, try opening the installed copy again and revisit Privacy & Security. On a managed Mac, contact its administrator. Stop if macOS reports malware, revoked authorization, damage, or an unexpected publisher; an app-specific exception is not a remedy for those alerts.

Apple's illustrated instructions: https://support.apple.com/en-us/102445

## 3. Find Aperture and set up features

Aperture lives at the top of the screen and may not show a Dock icon. Click its island or use its menu-bar icon to open Settings.

- **Music / Spotify:** choose a source in **Settings → Now Playing**. For Spotify, install its Mac desktop app, sign in there, and use **Connect Spotify**. Approve the app's macOS Automation request only if you want those playback controls. If previously denied, review **Privacy & Security → Automation**, then Reconnect.
- **Browser music:** keep **All Media** selected. In the Source card, choose **Connect** beside Spotify Web or YouTube Music to open the setup sheet and official web player. Sign in in your browser and start playback. After Aperture confirms the connection, Connected is saved across player quits and app relaunches. Smaller status text shows whether playback is currently available. Keep the player tab available; permission prompts, browser dialogs, private windows, source changes or unsupported browser UI can prevent detection. Browser controls depend on what the player exposes; Up Next uses the native Music/Spotify queue.
- **Up Next:** enable Up Next peek and choose a lead time of 2–10 seconds. Keep Music’s Playing Next or Spotify’s Queue open to show the actual queue. For supported ordered Apple Music playback with the sidebar closed, Aperture can show Next in Playlist. Use **Open Queue** in Now Playing settings. Device Control/Accessibility access is needed to read exposed queue items. Spotify queue availability varies by client version; Aperture does not invent a next song if it cannot read one.
- **Calendar:** grant Calendar access only when you enable that feature.
- **Live waveform:** enable live visualization and approve system-audio access if desired. Audio is processed in memory.
- **File Tray:** drag a file onto the island. Removing a tray entry does not remove the original file.
- **Lock Screen:** configure its music and status widgets in **Settings → Lock Screen**. Tap the cover to expand and tap outside the player to return.

Permission names vary by macOS version. Enable only the features you want.

## 4. Updates

**Settings → Update** has automatic checking and automatic downloading/install-on-quit options. With both enabled, future signed updates download in the background and install when Aperture quits. Use **Check for Updates** for an immediate installation/relaunch. macOS can still request approval or authentication when required.

If your installed version cannot find the update, download the current DMG and replace Aperture in Applications.

## 5. Verify or get help

The official release includes **SHA256SUMS.txt**. To check the DMG's bytes, run this after replacing the path with your downloaded file, then compare the result with that file's line in the release checksum list:

```sh
shasum -a 256 "$HOME/Downloads/Aperture-0.6.0-macOS-arm64.dmg"
```

A checksum confirms matching bytes; it does not replace Apple's security checks. Keep normal macOS protections enabled.

License: bundled LICENSE.txt; repository license at https://github.com/jzc9307/Aperture-DynamicIsland-Mac/blob/main/LICENSE.txt

Help: https://github.com/jzc9307/Aperture-DynamicIsland-Mac/issues
