[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

# Compatible boards

| Board | Firmware | Links to the app |
|---|---|---|
| **OUI SPY** | OUI SPY for the app, or a remote node: Detector, Sky-Spy or Wardriver. First install from the [OUI SPY web flasher](https://colonelpanichacks.github.io/oui-spy-recon-app/flasher/), then from the app. | Bluetooth, USB, the mesh |
| **Mesh Detect** ([the board](https://github.com/colonelpanichacks/mesh-detect)) | [Mesh Detect Recon](https://github.com/colonelpanichacks/mesh-detect-recon): every OUI SPY mode, drone Remote ID, the fleet's mesh and a Meshtastic link through its Heltec V3. First install from the [Mesh Detect Recon web flasher](https://colonelpanichacks.github.io/mesh-detect-recon/flasher/), then from the app. | Bluetooth, USB, or USB into an OUI SPY Recon; the mesh and Meshtastic LoRa |
| **OUI SPY Recon** | Its own, updated from the app. | Bluetooth, USB, the mesh. [Coming](#oui-spy-recon). |
| **Seeed MR60BHA2 mmWave kit** | A mesh radar sensor (see [Mesh radar sensors](FLEET.md#mesh-radar-sensors)). | The mesh |

## OUI SPY or OUI SPY Recon

The app works with both.

| | OUI SPY | OUI SPY Recon |
|---|:---:|:---:|
| Bluetooth: surveillance gear, drones, trackers, every device | yes | yes |
| Detections and watch rules on Bluetooth | yes | yes |
| Detections and watch rules on Wi-Fi (2.4 and 5 GHz) and 802.15.4 | AXEOFF's Axon signatures only (2.4 GHz) | yes |
| Drones: Remote ID over Bluetooth and 2.4 GHz Wi-Fi | yes, while Sky Spy runs | yes |
| Drones: Remote ID over 5 GHz | | yes |
| Modes: Detector, Foxhunter, PCAP, Sky Spy, BLE Sniff, AXEOFF, Mesh node | yes | yes |
| Wardriving | Bluetooth, 2.4 GHz Wi-Fi (not while AXEOFF or Sky Spy runs) | Bluetooth, 2.4 and 5 GHz Wi-Fi, 802.15.4 |
| Packet capture | Bluetooth, 2.4 GHz Wi-Fi (not while AXEOFF or Sky Spy runs), up to 4 MB kept in memory | adds 5 GHz Wi-Fi and Zigbee, saved to its card |
| Hunting a device (FIND IT) | yes | yes, plus the spin sweep |
| Long-range mesh, fleet view, firmware over the mesh | yes | yes, the mesh's home |
| Triangulation, with three boards placed on the map | yes | yes |
| Talk and chat over the mesh | yes, through the app, on the mesh's channel | yes, also from its own button and microphone; on the mesh's channel or one of its own |
| 5.8 GHz FPV video | | yes |
| FREEDRIVER: which open Wi-Fi has internet that works | | yes |
| Grove sensors | | yes |
| Its own screen, card, GPS, motion sensor, microphone | | yes |

## OUI SPY Recon

<p align="center">
  <img src="../img/recon-case.jpg" alt="OUI SPY Recon" width="62%">
  <img src="../img/recon-exploded.jpg" alt="OUI SPY Recon, exploded" width="35%">
</p>

The Recon handheld has a screen of its own and a second radio chip (ESP32-C5), which brings 5 GHz Wi-Fi, 802.15.4 and 5.8 GHz FPV video. It also has a Grove port for sensors and its own GPS, and it runs the mesh. Coming.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
