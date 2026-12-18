# CardputerZero and CellDrive

[Download the latest app](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/latest). Update the display S3 and C5 scanner through the app. Keep your existing firmware if you need a custom games image.

## CardputerZero

Install the matching Linux ARM64 app. Download the [Cardputer bridge archive from 0.2.357](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/tag/mobile-v0.2.357%2B359) and follow the included BRIDGE.md. Connect the regular OUI Spy S3 to the Cardputer's USB host port. Configure the S3 as a remote and Recon as home on the same encrypted channel with a private fleet key. The bridge defaults to off. Its setup tool selects one S3 by USB serial number. No Cardputer Wi-Fi changes are needed.

Open **Presence** on Recon for battery, temperature, Grove routing and USB status. The keyboard window needs focus and local approval on Recon for each eligible field. Missed replies can interrupt the link. Optional sensors require their own drivers. A Pluto status indicator only confirms device availability.

## CellDrive

This experimental receiver requires the separate C5 SDR image from [release 0.2.357](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/tag/mobile-v0.2.357%2B359). If you installed that SDR image already, keep it. Verify the download against CHECKSUMS.txt. Save the current SDR and FPV images before updating the spare slot. Copy `espsdr-c5.bin` to `/c5/espsdr-c5.bin` on the Recon SD card and use the SDR installation workflow. Keep the scanner in its own slot. Do not write the C5 file to the S3 or use it as a full flash image.

### App 0.2.358 and matching display firmware

Open **Modules → CELL** on Recon, **Devices → Cell** in the connected app or **CELL** on the head unit. Scanning starts automatically and temporarily uses the C5. Wardrive skips LTE entirely. Leave CELL to restore normal C5 scanning. If the app disconnects, a session it started closes after eight seconds. Touching the Recon screen takes local control. In that case exit CELL on Recon.

Tap an observation for synchronization scores, first and last seen, and repeat counts. In the app, the copy button exports the current list as CSV. The app estimates possible downlink channels from the tuning. One signal can appear at several frequencies.

### Earlier firmware

On the original 0.2.357 display firmware, turn Wardrive off before opening **Modules → CELL**.

### Interpreting results

The synchronization score is relative. The same physical cell ID can occur in multiple places. Any position shown is the receiver's position. Field sensitivity is unverified.

The separate CellDrive source archive includes GPL-3.0-or-later ESP-SDR sources, ESP-DSP, board files and build instructions. See the included CELL.md for supported bands and test details.

## ADS-B and AIS in 0.2.359

Update the display S3 and the regular OUI Spy bridge S3 together. Leave a working C5 installed. For an existing paired Cardputer, install the [ARM64 app](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/tag/mobile-v0.2.359%2B361), extract the [bridge update](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/download/mobile-v0.2.359%2B361/Cardputer-ADSB-359.zip), and run `bash update.sh` inside the extracted folder as the user who runs the service. The updater backs up the two bridge scripts and restarts the service.

The head unit puts ADS-B and AIS in the top filter row when a Pluto is present locally or reported over mesh. Enabling either internet feed also exposes that filter. Tap to toggle a layer or hold to open its module. **Layers** chooses the base map. **Filters** controls what appears on it.

For mesh ADS-B, close other Pluto sessions and switch off the aircraft internet feed. Tap ADS-B. The bridge sends up to three decoded messages per report. Most aircraft need a pair of position messages before appearing on the map. Reception over the air has not been verified for this build. AIS uses the internet feed and requires a token.
