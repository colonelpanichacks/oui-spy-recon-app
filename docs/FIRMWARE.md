[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

# Firmware

The app carries the firmware for your OUI SPY boards and your Recon, and updates them over Bluetooth, USB or the mesh, one node at a time, checking each image before it is sent. A new board's first install is done with the [web flasher](https://colonelpanichacks.github.io/oui-spy-recon-app/flasher/).

## Your Recon's firmware

The app carries your Recon's own firmware: its display's and its C5's scanner's. Each time a Recon links, over Bluetooth or USB, the app reads what it runs. When a part is older than the app's, **Fleet** shows **Update** in amber where **Firmware** was, and **Firmware > Your Recon** lists each part as **Current** or with an **Update** button. Nothing pops up.

- **The display** installs its update and restarts into it, as an OUI SPY does.
- **The C5's scanner** goes through the display. An update never goes into the slot the C5 runs, so the C5 runs its FPV receiver while its scanner's slot is written, then goes back to its scanner. The app reads back the build in that slot before it says the update is done.
- **Keep the Recon on and linked** until it says done: a few minutes over Bluetooth.
- **The C5's FPV receiver** keeps the build it came with: it is not in the app yet.

## Firmware over the mesh

Firmware for the nodes, from the phone: an image (here a detector build as a .bin file), checked, then sent over the mesh to the nodes you pick.

<img src="../img/walkthrough/28-firmware.png" width="300" align="left" alt="Firmware over the mesh">
<table><tr><td width="340" valign="top"><ol><li><b>Over the link</b>: It goes to the board on the phone&#x27;s link first, then over the mesh.</li><li><b>Image source</b>: A build inside this app, or a .bin file on the phone or at a link.</li><li><b>Path or URL</b>: Pick the file.</li><li><b>Loaded image</b>: The app checks it is an ESP32-S3 app that fits the nodes before anything is sent; each board checks what it receives against the SHA-256.</li></ol></td></tr></table>
<br clear="left">

## Sending over the mesh

The update under way: staged once on the board on the phone's link (here the Recon), then sent over the mesh to one node at a time. Each node's row says its step.

<img src="../img/walkthrough/29-firmware-sending.png" width="300" align="left" alt="Sending over the mesh">
<table><tr><td width="340" valign="top"><ol><li><b>Picked nodes</b>: The nodes this update goes to.</li><li><b>Sending now</b>: Its step: the image going over the mesh, with its rate and time left.</li><li><b>Waiting its turn</b>: The next node waits: the Recon sends to one at a time.</li><li><b>Older build</b>: Current when it already runs this image, Older when it runs any other build (even a newer one), Other board when the image can&#x27;t go on it.</li><li><b>Stop</b>: Stops the transfer in flight.</li></ol></td></tr></table>
<br clear="left">

## Firmware over USB

An OUI SPY on the phone's USB, updating its own firmware: a new build goes over the cable, the board checks it and saves it, then restarts into it.

<img src="../img/walkthrough/30-firmware-usb.png" width="300" align="left" alt="Firmware over USB">
<table><tr><td width="340" valign="top"><ol><li><b>USB link</b>: The OUI SPY is on the phone&#x27;s USB (a USB OTG cable).</li><li><b>The update</b>: What is going on: the build, and how long it has run.</li><li><b>Over USB</b>: Step one: the image goes to the board over the cable.</li><li><b>Progress</b>: How much has gone, how fast, and the time left.</li><li><b>A .bin file</b>: The image: a build inside this app, or a .bin file on the phone or at a link.</li><li><b>Path or URL</b>: Picks the file.</li></ol></td></tr></table>
<br clear="left">

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

## CardputerZero and CellDrive

See the [0.2.357 installation guide](CARDPUTER-CELL.md) for the optional USB bridge and C5 SDR image.
