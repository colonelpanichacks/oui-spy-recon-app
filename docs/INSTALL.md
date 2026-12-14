[← All guides](../README.md#guides)

# Download

The newest version is on the [Releases](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/latest) page.

| Platform | File |
|---|---|
| Android 9 and newer | `oui-spy-recon-<version>.apk` |
| iPhone (untested beta), iOS 15 and newer, installed with AltStore or SideStore | `oui-spy-recon-<version>.ipa` |
| macOS 12 and newer, Apple Silicon or Intel | `oui-spy-recon-<version>-macos.zip` |
| Linux, 64-bit PC (x86-64) | `oui-spy-recon-<version>-linux-x64.tar.gz` |
| Linux, 64-bit ARM (Raspberry Pi 5 or 4, ARM laptops) | `oui-spy-recon-<version>-linux-arm64.tar.gz` |

## Android

Open the APK on the phone and allow the install when Android asks.

<a id="iphone"></a>

## iPhone (untested beta)

There is no App Store version: the iPhone app is an unsigned `.ipa` that
[AltStore](https://altstore.io) or [SideStore](https://sidestore.io) signs with your own Apple ID
as it installs it. A free Apple ID will do. Set up AltStore or SideStore first (each one's site
says how), download the `.ipa` on the iPhone and open it in AltStore or SideStore. On iOS 16 and
newer, switch on Developer Mode too (Settings, Privacy & Security) and restart when iOS asks.

- **An untested beta.** So far the iPhone app has run only in Apple's iPhone simulator, never on
  a real iPhone with a board, so the Bluetooth link to a board, TALK and the alerts may not work
  yet.
- **Refresh every 7 days.** With a free Apple ID the app runs 7 days from its install, then
  will not open until AltStore or SideStore refreshes it. They refresh it by themselves while
  they can (AltStore through AltServer on your computer, on the same Wi-Fi; SideStore on the
  iPhone itself), and a refresh keeps everything the app holds. A paid Apple developer account
  makes it a year.
- **3 apps at most.** A free Apple ID signs 3 sideloaded apps at a time, AltStore or SideStore
  itself among them.
- **Boards over Bluetooth only.** iOS lets no app reach a board on the iPhone's USB port, so
  Board on USB is greyed out. The Recon's FPV picture comes over USB: watch it on the Recon's own
  screen, or in the Android, Mac or Linux app (FPV finds still come over Bluetooth).
- **The iPhone's position while on screen.** iOS gives the app the iPhone's position only while
  the app is on screen.
- **Saved files** (wardrives, captures, exports) are in the Files app, under On My iPhone,
  OUI-SPY Recon. Put a firmware `.bin` in its `firmware` folder and the app's Firmware page lists
  it.

## macOS

One app for every Mac, Apple Silicon or Intel. Unzip it and move `OUI SPY.app` to
Applications. The first time you open it, macOS asks you to confirm: open System Settings, Privacy &
Security, and choose Open Anyway.

## Linux

For a 64-bit PC (`x64`) or a 64-bit ARM computer (`arm64`: a Raspberry Pi 5 or 4 on
64-bit Raspberry Pi OS, an ARM laptop) with glibc 2.38 or newer: Ubuntu 24.04, Linux Mint 22,
Debian 13, Raspberry Pi OS 13 (trixie), Fedora 39, Arch, or newer. Unpack the one for your
computer (`uname -m` says `x86_64` or `aarch64`) into a folder of its own, and run `ouispy_mesh`
from it:

    mkdir -p ~/Applications
    tar -xzf oui-spy-recon-<version>-linux-x64.tar.gz -C ~/Applications
    ~/Applications/oui-spy-recon/ouispy_mesh

(`linux-arm64` in place of `linux-x64` on an ARM computer.)

The first launch adds **OUI SPY** to your desktop's apps. Keep that folder where you can write to
it, with nothing else in it: the app updates itself by putting the new version in its place.

<details>
<summary><b>Linux: what it uses</b></summary>

The app runs without any of these, and says which one a feature is missing.

| For | Install (Debian, Ubuntu) | Then |
|---|---|---|
| A board over Bluetooth | `bluez` | the bluetooth service running |
| A board on USB | | `sudo usermod -aG dialout $USER` (the `uucp` group on Arch), then sign out and in again |
| Logins kept (WiGLE, Home Assistant, the MCP keys) | a keyring: `gnome-keyring`, or KWallet on KDE | unlocked when you sign in |
| This computer's location | `geoclue-2.0` (`geoclue2` on Fedora, `geoclue` on Arch) | on GNOME, Location Services on |
| Voice in Talk, heard here and from your microphone | there on a desktop (`pipewire-bin`, `pulseaudio-utils` or `alsa-utils`) | |
| Emoji in chat, in colour | `fonts-noto-color-emoji` (there on Ubuntu's desktop) | |

With no keyring a login lasts until the app quits, and is never written to a file instead. A
laptop's location comes from the Wi-Fi networks around it, looked up online by GeoClue (on
Ubuntu 24.04 that needs a lookup service set in `/etc/geoclue/geoclue.conf`); a Recon's own GPS
needs no network.

Settings, devices, detections, the wardrive, and Talk's messages, pictures and voice are kept in
`~/.local/share/com.colonelpanic.ouispy.ouispy_mesh/`, yours alone; exports go to
`~/Downloads/OUI-SPY Recon/`, and logins stay in the keyring.

</details>

[← All guides](../README.md#guides)
