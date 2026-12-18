# CardputerZero and CellDrive

[Download release 0.2.357](https://github.com/colonelpanichacks/oui-spy-recon-app/releases/tag/mobile-v0.2.357+359). Update the display S3 and C5 scanner through the app. Keep your existing firmware if you need a custom games image.

## CardputerZero

Install the matching Linux ARM64 app. Download the Cardputer bridge archive and follow the included BRIDGE.md. Connect the regular OUI Spy S3 to the Cardputer's USB host port. Configure the S3 as a remote and Recon as home on the same encrypted channel with a private fleet key. The bridge defaults to off. Its setup tool selects one S3 by USB serial number. No Cardputer Wi-Fi changes are needed.

Open **Presence** on Recon for battery, temperature, Grove routing and USB status. The keyboard window needs focus and local approval on Recon for each eligible field. Missed replies can interrupt the link. Optional sensors require their own drivers. A Pluto status indicator only confirms device availability.

## CellDrive

This experimental receiver requires the separate C5 SDR image from the release. Verify the download against CHECKSUMS.txt. Save the current SDR and FPV images before updating the spare slot. Copy `espsdr-c5.bin` to `/c5/espsdr-c5.bin` on the Recon SD card and use the SDR installation workflow. Keep the scanner in its own slot. Do not write the C5 file to the S3 or use it as a full flash image.

With Wardrive off, open **Modules → CELL** for a dedicated session. With Wardrive on, **Wardrive → Menu → LTE Cells** shows opportunistic results only when the scanner has spare time. The synchronization score is relative. The same physical cell ID can occur in multiple places. Any position shown is the receiver's position. Field sensitivity is unverified.

The separate CellDrive source archive includes GPL-3.0-or-later ESP-SDR sources, ESP-DSP, board files and build instructions. See the included CELL.md for supported bands and test details.
