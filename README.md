<p align="center"><img src="obrazky/ikona.png" width="128" alt=""></p>

# Older Sidecar

Connects an old jailbroken iPad or iPhone to a modern Mac over USB. The iPad can show the Mac's screen, and both
can work as a trackpad and remote or as a Dock of big buttons (a bit like a Stream Deck).

[Česky](README.cs.md)

<p align="center"><img src="obrazky/1-older-sidecar.png" alt="Older Sidecar"></p>
<p align="center">
<img src="obrazky/2-second-display.png" width="49%" alt="Second display">
<img src="obrazky/3-dock.png" width="49%" alt="Dock">
<img src="obrazky/4-trackpad.png" width="49%" alt="Trackpad and keys">
<img src="obrazky/5-two-at-once.png" width="49%" alt="Two devices at once">
<img src="obrazky/6-ios6-to-ios12.png" width="49%" alt="iOS 6 to iOS 12">
</p>

## Windows

There is also a version for Windows 10 and 11. Add `https://oldersidecar.github.io/OlderSidecar/windows/` as a source in Cydia (iOS 7+; on iOS 6 use `http://oldersidecar-windows.surge.sh/`) and install **Older Sidecar (Windows)**.

<p align="center">
<img src="obrazky/w1-older-sidecar-for-windows.png" width="49%" alt="Older Sidecar for Windows">
<img src="obrazky/w2-touch.png" width="49%" alt="Touch">
<img src="obrazky/w3-usb-or-wifi.png" width="49%" alt="USB or Wi-Fi">
<img src="obrazky/w4-mac-or-windows.png" width="49%" alt="Mac or Windows">
</p>

## Requirements

- Mac with macOS 12.3 or later (Intel or Apple Silicon)
- Jailbroken iPad or iPhone on iOS 6 to 12 (iPad 2, 3, 4, iPad mini, iPad Air, iPhone 4S, 5, 5c, 5s, 6, …)
- USB cable. Wi-Fi also works, once the device has been connected by cable (the cable is faster).
  The Wi-Fi connection is encrypted (AES-256) and authenticated, so nobody on the network can see the picture or what
  you type, or control the Mac. That is why Wi-Fi needs the new version on both the Mac (or PC) and the iPad; the cable also works with older ones.

## Install

**iPad / iPhone:** add `http://oldersidecar.surge.sh/` as a source in Cydia (with http, not https, so that iOS 6 can reach it).
In **Sileo** (for example iOS 15 with palera1n or Dopamine) add `https://oldersidecar.github.io/OlderSidecar/mac/`; on a rootless jailbreak install **Older Sidecar (iOS 15 rootless)**.
Install **Older Sidecar** on iOS 6, **Older Sidecar (iOS 7–10)** or **Older Sidecar (iOS 11–12)** on newer devices.
If you only have AppSync, install `OlderSidecar-iOS6.ipa`, `OlderSidecar-iOS7-10.ipa` or `OlderSidecar-iOS11-12.ipa` from [Releases](https://github.com/Oldersidecar/OlderSidecar/releases).

**Mac:**

1. Download `OlderSidecar-1.14.0.dmg` from [Releases](https://github.com/Oldersidecar/OlderSidecar/releases),
   open it and drag Older Sidecar to Applications.
2. The app is not notarized by Apple, so macOS blocks it the first time. Go to
   System Settings > Privacy & Security and click Open Anyway.
3. Allow Screen Recording and Accessibility. The app shows a setup window that walks you through it.

It runs in the menu bar and starts at login. You can turn that off in its menu.

## Use

Plug in the iPad or iPhone and open Older Sidecar on it. Pick a mode:

- **Screen only** - the Mac screen. Tap to click, drag, hold for a right click, pinch to zoom.
- **Second display** (iPad) - the iPad becomes an extra display for the Mac, next to your main one. Drag windows
  onto it. You can arrange it in System Settings > Displays. Its resolution is in the Older Sidecar menu
  (Second display resolution): bigger means more room and smaller text.
- **Control Mac** - the iPad or iPhone becomes a trackpad with a row of keys (esc, tab, ⌘⌥⌃⇧, arrows), a keyboard
  and buttons for brightness, Mission Control, Launchpad, music, volume and lock. The Mac screen is not shown.
- **Dock** - a grid of big buttons. Each one opens an app, a website or a folder on the Mac, or presses a keyboard
  shortcut. You set them up on the Mac in the menu: Older Sidecar → Dock….

On the iPhone there are no screen modes, only Control Mac and Dock.

You can plug in several devices at once and each one has its own mode, for example an iPhone as the Dock
and an iPad as a second display.

The Mac menu shows each device with its battery. Settings… has the resolution picker (4:3 modes fill the whole
iPad), touch in the picture, Wi-Fi, a sharper picture on Retina iPads, clipboard sharing, open at login, the language and a daily check for a new version (it only asks GitHub for the latest version number). 14 languages are included; the translations were not checked by native speakers yet,
fixes are welcome.

Copy text on the Mac and paste it on the iPad or iPhone, or the other way round (Share Clipboard in Settings on the Mac).
The app opens in the mode you used last time.

When the Mac sleeps, the iPad or iPhone says so instead of freezing.

## License

Free to download, use and share in its original form. The source code is not public.
See [LICENSE](LICENSE). Sidecar is a trademark of Apple Inc. This project has nothing to do with Apple.
