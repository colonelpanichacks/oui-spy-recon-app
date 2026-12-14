[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="hunt"></a>

# Hunting a device

Walk to a device: FIND IT turns its signal into a number that climbs as you get closer. On a Recon, the spin sweep uses its motion sensor to turn a slow turn on the spot into a bearing.

## Fox hunt: pick a device

Devices > Hunt: the detections and wardrive sightings you can hunt, newest first, with the Recon hunting the WatchGuard in-car camera.

<img src="../img/walkthrough/09-hunt-list.png" width="300" align="left" alt="Fox hunt: pick a device">
<table><tr><td width="340" valign="top"><ol><li><b>Hunting now</b>: What the Recon is hunting and its signal; tap to open the hunt, STOP ends it.</li><li><b>Detections or wardrive</b>: Hunt a detection, or any device a wardrive heard; MAC types an address in.</li><li><b>Live or history</b>: Detections heard in the last 5 minutes, or all of them, each device once.</li><li><b>The hunted device</b>: The device being hunted, in green. Tap any row to open its hunt (FIND IT); Hunt it on the Recon there sets the Recon on it.</li><li><b>A detection</b>: Each detection with its MAC, when it was heard, by which node, and its signal; newest first.</li></ol></td></tr></table>
<br clear="left">

**PROBES**, beside DETECTIONS and WARDRIVE, lists every device heard asking for Wi-Fi networks since the app opened, each once with the networks it asked for, newest first. Tap one to hunt it: FIND IT takes the probe requests it sends as its signal when nothing else hears it. On a Recon, Hunt it on the Recon for a steadier reading: its C5 then listens for every frame from that device.

## Fox hunt: find it

FIND IT on the WatchGuard in-car camera: the Recon's foxhunter reading, a pulse that quickens as you get closer, and a spin sweep with the yagi under way.

<img src="../img/walkthrough/10-find-it.png" width="300" align="left" alt="Fox hunt: find it">
<table><tr><td width="340" valign="top"><ol><li><b>Hunted device</b>: What you hunt, its address, and where its signal comes from: the Recon&#x27;s foxhunter.</li><li><b>Signal pulse</b>: Its signal in dBm: the ring pulses, and the phone buzzes with each pulse, faster the closer you get (no buzz on a Mac or Linux).</li><li><b>Hunting on the Recon</b>: The Recon is hunting it and, with its buzzer on, beeps faster as you get nearer; stop the hunt here.</li><li><b>Spin sweep</b>: With the yagi fitted, turn once on the spot: the Recon logs the signal against its heading.</li></ol></td></tr></table>
<br clear="left">

## Fox hunt: the bearing

The spin sweep done: the bearing of the strongest signal, how far to turn, and, once the Recon knows north, the sweeps' lines crossing at the device.

<img src="../img/walkthrough/11-spin-sweep.png" width="300" align="left" alt="Fox hunt: the bearing">
<table><tr><td width="340" valign="top"><ol><li><b>Signal by heading</b>: The signal at each heading of the turn; the amber line marks the best.</li><li><b>Bearing and turn</b>: The bearing (true once the Recon has north from a short straight walk with GPS; until then, from the way you faced at the start), how far to turn to face it, and the lobe&#x27;s width.</li><li><b>Sweep again</b>: Sweep again from here, or from a spot to the side for a fix.</li><li><b>Where they cross</b>: Two or more sweeps from different spots, with north known: about how far away the target is from you, and its bearing.</li><li><b>Bearing lines</b>: Each sweep&#x27;s line on the map from where it was taken (sweeps with a GPS fix and a lobe that is not WEAK; the last 8, for 30 minutes); the green ring is where they cross.</li></ol></td></tr></table>
<br clear="left">

Each sweep's line goes on the hunt map from where you stood. Move well to the side (a third of the distance or more) and sweep again: where the lines cross is the device's estimated spot, with its distance, bearing and how far off it may be.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
