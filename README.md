<p align="center">
  <img src="1-hero.png" alt="Splitpaper: a sunset desktop on the left, a rainy lock screen on the right">
</p>

<p align="center">
  <a href="https://github.com/dimitokratisman/splitpaper-app/releases/latest/download/Splitpaper.dmg"><img src="download.png" width="340" alt="Download Splitpaper for Mac"></a>
  <br>
  Version 1.0 · 2.5 MB · Apple silicon · macOS 26 or later
</p>

# Splitpaper

**Still desktop. Live lock screen.**

Splitpaper is a menu bar app for macOS. It plays a video on your lock screen and keeps your desktop still, instead of making both live or neither.

I built it because the wallpaper app I was using insisted on animating both.

## Live to still

When you unlock, the video doesn't cut to a picture. It slows down over about 5.5 seconds until the desktop is still, then picks up again when you lock.

[![The lock screen video easing to a stop after unlocking, then starting again](preview.webp)](splitpaper-live-to-still.mp4?raw=true)

[Download the full video with sound](splitpaper-live-to-still.mp4?raw=true) (20 seconds, 20 MB)

![Three steps of unlocking, with a curve showing the video slowing to a stop](2-live-to-still.png)

## Four modes

| Mode | Lock screen | Desktop |
| --- | --- | --- |
| **Live Lock Screen** | Video | The same video, eased to a stop |
| **Lock Screen + Picture** | Video | A picture |
| **Live Everywhere** | Video | The same video, playing |
| **Two Live Videos** | Video | A different video |

![The Splitpaper settings window](3-settings.png)

## Install

1. Open `Splitpaper.dmg`.
2. Drag Splitpaper onto Applications, or double-click it and it installs itself.
3. macOS blocks it the first time, because the app isn't signed with a paid Apple developer account. Go to **System Settings > Privacy & Security** and click **Open Anyway**.
4. Splitpaper appears in your menu bar. Choose a video and you're set.

![The installer window, with Splitpaper next to the Applications folder](4-installer.png)

## Icon

![The app icon at several sizes, in the menu bar and on the installer disk](5-icon.png)

## Requirements

- A Mac with Apple silicon
- macOS 26 or later

macOS has no official way to do this, so Splitpaper edits its wallpaper settings directly. A macOS update could break it.

## Uninstall

1. In Splitpaper, click **Remove** under Lock screen. This brings back the wallpaper you had before.
2. Quit Splitpaper from the menu bar.
3. Move it from Applications to the Trash.

---

The lock screen and desktop scenes are illustrations made for this page. The settings window shows the app's real interface. macOS and the Apple app icons shown belong to Apple Inc.; Splitpaper is not affiliated with Apple.

Splitpaper™ © 2026 dimitokratisman
