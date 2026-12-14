[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="linking"></a>

# Linking a board

Link a board over Bluetooth, or with a USB cable to a phone or a computer. With nothing linked, the app says so and points you to Connections.

## First launch

The app as it first opens, before any board is linked: the Devices tab, empty, says no board is connected and how to link one.

<img src="../img/walkthrough/01-first-launch.png" width="300" align="left" alt="First launch">
<table><tr><td width="340" valign="top"><ol><li><b>Link status</b>: Red while nothing is linked; under the moon, it names the live links once a board connects.</li><li><b>Alerts bell</b>: Opens the alerts, newest first: a filter catching a device not heard in the last minute, unless you muted it.</li><li><b>Settings</b>: Opens Settings: connections, alerts, the map, updates.</li><li><b>Search everything</b>: One search across devices, alerts, drones, nodes, wardrive sightings and FPV channels.</li><li><b>Devices modules</b>: Feed, Detect, Wardrive, Hunt, SDR, Sensors and PCAP: the Devices tab&#x27;s own tabs.</li><li><b>Connection settings</b>: Goes straight to Settings to switch on Bluetooth or USB.</li><li><b>Main tabs</b>: Devices, Map, Drones, FPV and Fleet along the bottom.</li></ol></td></tr></table>
<br clear="left">

## Connect a board

Settings > Connections on a first launch: switch on Board over Bluetooth and tap it to pick your Recon, or plug a board into the phone.

<img src="../img/walkthrough/02-connections.png" width="300" align="left" alt="Connect a board">
<table><tr><td width="340" valign="top"><ol><li><b>Board over Bluetooth</b>: Switch it on, then tap the row to pick your Recon or OUI SPY from the boards nearby. The app links only to the board picked, never to another it hears, and looks for it again while it is away.</li><li><b>Board on USB</b>: A Recon or OUI SPY plugged into the phone with a USB OTG cable.</li><li><b>Home dashboard</b>: The optional home dashboard, found on this network or at the host below.</li><li><b>Link state</b>: Each link says Off, Waiting, Not connected, Connecting or Live (Home down when the mesh&#x27;s home is silent; Refused when the dashboard turns the app away).</li><li><b>Back</b>: Back to the tabs.</li></ol></td></tr></table>
<br clear="left">

## Settings: connections

Settings with the Recon linked over Bluetooth: each connection's switch and state, and where the Recon takes its position from.

<img src="../img/walkthrough/31-settings.png" width="300" align="left" alt="Settings: connections">
<table><tr><td width="340" valign="top"><ol><li><b>Bluetooth link</b>: Live: the Recon over Bluetooth, and its node ID. Tap the row to pick another board.</li><li><b>Board on USB</b>: A board plugged into the phone; it runs beside the Bluetooth link.</li><li><b>Home dashboard</b>: The optional home dashboard; off here.</li><li><b>Recon GPS</b>: Where the Recon&#x27;s position comes from: this phone, its own GPS module, or automatic.</li><li><b>In use now</b>: What the Recon says it uses now.</li><li><b>Back</b>: Back to the tabs.</li></ol></td></tr></table>
<br clear="left">

## Boards on USB, on a computer

In the Mac and Linux apps, switch on **Board on USB** and Settings > Connections lists every board plugged in: each by its fleet name, what it runs and its MAC, and which one the app uses now. **Automatic** keeps the board in use, else takes a Recon first; tap a board to use that one instead, and the app remembers it. **Let go** frees the board's USB port for flashing or another program, and **Take back** links it again. A Recon's second port (its C5) and a mesh sensor node are listed greyed: the app never writes to them.

<a id="pin"></a>

## The pairing PIN

A phone or a computer types a board's PIN once, the first time it pairs with it. **Settings > Pairing PIN** sets your own, for the board you are connected to, over Bluetooth or USB: type six digits (not starting with 0) and tap **Set**. Phones and computers paired already stay paired.

- **An OUI SPY** has **123456** until you set your own. **Back to 123456** undoes it.
- **A Recon** makes a new PIN for every pairing and shows it on its screen. With your own set, its screen asks for that one and never shows it. **Back to a new one each time** undoes it, and so does **SETTINGS > PHONE > PAIRING PIN** on the Recon, which can also set it.
- **Three wrong tries** and your own PIN is put on hold, so nobody can find it by trying. A Recon then shows a new PIN on its screen again until a phone pairs. An OUI SPY takes no new phone until you set the PIN again or restart it.

It needs this release's firmware on the board: install it from the app's **Firmware** page. An OUI SPY on older firmware takes your own PIN while it is on USB.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
