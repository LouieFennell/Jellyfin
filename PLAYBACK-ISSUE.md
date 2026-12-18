# Playback issue - "MediaCodecVideoRenderer error" on the Google TV

Status: **on hold** (18 December 2026). Fixed for now by restarting the TV at the wall. Only pick this up again if the error comes back.

## The symptom

Playing an episode on the Google TV showed:

```
MediaCodecVideoRenderer error, index=0, format=Format(0, null, video/mp2t, video/avc, avc1.640028, 5435360, null, [...
```

First seen on South Park S29E06 "City Endings". Later that morning **nothing** would play, MP4s included.

## What we found

1. **The TV's video decoder had got stuck.** After a few decoder errors, every file failed, and the server logs showed the TV wasn't even requesting playback any more. Pressing power on the remote only puts the TV into standby, which doesn't reset it. **Unplugging the TV at the wall for 60 seconds fixed everything.** Try this first.
2. **Lots of the library is HEVC (x265).** The server converts these to H.264 when an app says it can't play them. The Chromebook only manages about 0.97x real time (CPU only, Hardware acceleration = None), so it can't keep up and playback breaks.
3. **Two Jellyfin apps are on the TV.** Projectivy, the "Louie's Media Server" tile and the blue media button all open the **phone** app (`org.jellyfin.mobile`, shows as "Jellyfin for Android 2.7.3" on the dashboard). That app asks the server to convert HEVC 10-bit. The Play Store **TV** app ("Jellyfin for Android TV 0.20.2") took the HEVC file without converting it, but it failed too. That test happened while the decoder was probably already stuck, so **it's not yet known whether the TV can play HEVC 10-bit itself.** The TV is a 4K model (G10_4K_GB), so it probably can.

## What was changed

| Where | Change | How to undo |
|---|---|---|
| Jellyfin Dashboard > Playback > Transcoding | Encoding preset: Auto -> **superfast** (so the Chromebook keeps up when it does have to convert) | Set it back to Auto |

Nothing else was changed. Sonarr, Radarr and the TV were not touched.

## Library scan (18 Dec 2026, 1,320 items)

| Video | Episodes | Movies |
|---|---|---|
| HEVC 10-bit | 777 | 1 |
| HEVC 8-bit | 343 | - |
| H.264 | 159 | 24 |
| MPEG-4 | 13 | - |
| AV1 10-bit | - | 3 |

All the HEVC files come to about 378 GB, mostly South Park, Friends, Family Guy, Brooklyn Nine-Nine and The Rookie.

## If it comes back - where to start

1. **Restart the TV at the wall.** If that fixes it, stop here.
2. **Test HEVC 10-bit in the TV app.** Open the Play Store TV app from the full apps list and play Brooklyn Nine-Nine S06E08 for a couple of minutes.
   - **Plays fine:** no conversion needed. Point the blue button, the Louie's Media Server tile and Projectivy at the TV app (`org.jellyfin.androidtv`) instead of the phone app (see TV-SETUP.md). The catch is that the duck CSS theme won't show.
   - **Fails:** go on to step 3.
3. **Check why the server is converting.** Look at Dashboard > Logs > newest `FFmpeg.Transcode-...` log. The "Stream mapping" line shows `hevc -> h264` when it's converting video.
4. **Convert the HEVC 10-bit files with Tdarr.** This was the plan we agreed:
   - Tdarr server + node on the main PC, encoding with the RTX 4060 (NVENC) plus the CPU, left idle overnight. Estimated **10-12 hours** for the 777 episodes, or 12-18 hours over Wi-Fi.
   - The PC and media server connect through the **spare network switch** on fixed IPs (e.g. server `10.10.10.1`, PC `10.10.10.2`), so files move at gigabit speed while both keep Wi-Fi for internet. The Chromebook needs a **USB 3.0 / USB-C gigabit Ethernet adapter**.
   - A network share (Samba) on the media server for Tdarr to reach `/mnt/media`. This needs signing in to Cockpit.
   - Output: H.264 8-bit, same file names, written back in place. Check the 4 TB drive has a few hundred GB free first (H.264 files are about 1.5x bigger).
   - Turn off sleep on the PC for the night.
   - Test the 8-bit HEVC files on the TV before converting those too (343 more episodes).
5. **Stop new HEVC downloads.** Add a custom format in Sonarr (`:8989`) and Radarr (`:7878`) that blocks x265/HEVC releases, with **upgrades off** so Sonarr doesn't re-download the existing files.

Long-term option (main PC stays off except for gaming): turn on Intel QSV/VAAPI hardware acceleration in Jellyfin, if the Chromebook's graphics chip supports it. Check first in Cockpit with `ls /dev/dri` and `vainfo`. Or run Tdarr on the Chromebook overnight.
