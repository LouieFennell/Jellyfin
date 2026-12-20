# Google TV setup - what's been done

Notes on everything changed on the Google TV, so it can be picked up again later.
Last updated: 17 December 2026.

## The TV

| Thing | Value |
|---|---|
| Model | TCL Smart TV (Android 12 / Google TV, product G10_4K_GB) |
| Home Wi-Fi IP | `192.168.1.101` |
| Tailscale name / IP | `louies-room-tv` / `100.79.164.50` |
| Debugging | Developer options on, USB + wireless debugging on, media server's key allowed ("Always allow") |
| Screen | 3840x2160 panel, 1920x1080 output, density 320 (web apps see it as 960x540) |

## How to connect (from the media server)

Everything is done from the media server's terminal (Cockpit: `https://100.96.156.33:9090/system/terminal`), which is on the same Wi-Fi as the TV.

```bash
adb connect 192.168.1.101:5555
adb -s 192.168.1.101:5555 shell ...
```

`adb` was installed on the media server with `apt install adb`.

Handy tricks:
- Screenshot the TV: `adb -s 192.168.1.101:5555 exec-out screencap -p > shot.png`
- Read what's on screen: `adb -s 192.168.1.101:5555 exec-out uiautomator dump /dev/tty`
- Press remote buttons: `adb -s 192.168.1.101:5555 shell input keyevent DPAD_DOWN` (also DPAD_CENTER, BACK, HOME)
- Typing with `input text` can drop characters - type in short chunks with a pause between

## Apps added

| App | Package | What it's for |
|---|---|---|
| Jellyfin (phone version) v2.7.3 libre | `org.jellyfin.mobile` | Runs the web version of Jellyfin, so the duck theme / custom CSS shows on the TV. Connects to `192.168.1.159:8096` (home Wi-Fi). The APK is in `~/apks` on the media server. |
| Louie's Media Server | `uk.louie.mediaserver` | Tiny custom launcher built by Claude: home-screen tile with the duck banner that opens `org.jellyfin.mobile`. Self-signed, so Play Protect asked to "Install anyway". APK in `~/apks` on the media server. |
| Sideload Launcher | `eu.chainfire.tv.sideloadlauncher` | Shows phone apps as tiles (Play Store). |
| Button Mapper | `flar2.homebutton` | Remaps the remote's blue media-files button (bottom left) to open Louie's Media Server (Play Store). |
| Projectivy Launcher | `com.spocky.projengmenu` | Ad-free home screen replacing the Google TV one (Play Store; Premium bought). |

The original Jellyfin TV app (`org.jellyfin.androidtv`) is still installed. It's native, so custom CSS never shows in it.

## Settings changed on the TV

- **Accessibility services** turned on via adb (Google TV hides the toggle):
  `flar2.homebutton/a.i:com.spocky.projengmenu/.services.ProjectivyAccessibilityService`
  (Button Mapper catches remote buttons; Projectivy takes over the Home button.)
- **Battery optimisation** turned off for `org.jellyfin.mobile` (`dumpsys deviceidle whitelist +org.jellyfin.mobile`), so playback doesn't stop when the screen is off.
- Projectivy given picture access (`READ_EXTERNAL_STORAGE`).
- Wallpaper copied to the TV: `/sdcard/Pictures/Wallpapers/duck-cinema.png`.
- More wallpapers live in `tv-wallpapers/` in this repo (13 as of 20 Dec 2026). 10 are on the TV; zoo, arcade, streaming and seafront are in the repo only, still to copy to the TV. Projectivy only rotates pictures in its own folder, `/sdcard/Android/data/com.spocky.projengmenu/files/wallpapers/` (its folder picker doesn't work on this TV), so copy new ones there on the TV, then make them readable: `adb shell "cp /sdcard/Pictures/Wallpapers/X.png <that folder>/ && chmod 666 <that folder>/X.png"`, then `adb shell am force-stop com.spocky.projengmenu`. (`adb push` straight into that folder fails with "remote fchown failed", and a plain cp leaves the file unreadable to Projectivy.) Copies are also kept in `/sdcard/Pictures/Wallpapers/`.

## Projectivy home screen layout

- Visible rows: **TV Apps** and **Watch Next**.
- Hidden categories: Inputs, Settings, Display, Mobile Apps (the remote has its own Inputs and Settings buttons).
- Couldn't hide Projectivy's built-in Applications / System / About entries from adb.
- To get back to Projectivy's settings: open the left-hand menu and pick the gear.
- To hide or show a category: open the left-hand menu, highlight it, long-press OK, toggle **Visible**.

## Jellyfin custom CSS for the TV

`custom.css` in this repo has a block only for the TV's screen shape (`960x540`, `html.layout-mobile`):
smaller text (font-size 72%), a bigger logo (52px) and a slimmer top bar and tabs. Phones, tablets and browsers aren't affected.

## Backup and undo

- Backup of the TV's app list and all settings (before any changes): `~/tv-backup/2026-12-17-1923/` on the media server.
- `RESTORE.txt` in that folder has the commands to undo it:
  ```bash
  adb connect 192.168.1.101:5555
  adb -s 192.168.1.101:5555 shell settings put secure enabled_accessibility_services ""
  adb -s 192.168.1.101:5555 uninstall com.spocky.projengmenu
  adb -s 192.168.1.101:5555 uninstall flar2.homebutton
  ```
  To go back further, also uninstall `uk.louie.mediaserver`, `org.jellyfin.mobile` and `eu.chainfire.tv.sideloadlauncher`.

## Still to do / ideas

- Finish Button Mapper on the TV: Add buttons > press the blue button > Customise > Single tap > Applications > Louie's Media Server.
- Set Projectivy wallpapers (rotating pictures), using duck-cinema.png or others.
- Optional: turn off Google TV Ambient mode / screensaver ads.
- The TV is connected to Tailscale (it was found connected during setup - check this is wanted).
- When finished making changes, wireless debugging can be turned off in Developer options.
