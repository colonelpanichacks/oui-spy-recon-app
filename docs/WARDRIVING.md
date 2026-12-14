[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="wardrive"></a>

# Wardriving

Log the Wi-Fi networks and Bluetooth devices you pass (and 802.15.4 devices on a Recon), with GPS, session by session, on its own map. The miles you have driven sit small at the top right of the map: this wardrive's (SESSION) and all of your wardrives together (TOTAL). Each wardrive's own miles are on its row and its page, and in its JSON export. GPS jumps don't count, and nor does a gap of over 5 minutes that ends more than 1 km away (the app closed meanwhile, say).

## Wardriving screen

Devices > Wardrive with a wardrive running on your walk: every device it heard as a dot where it was heard loudest, your track, and the detections ringed.

<img src="../img/walkthrough/03-wardrive-map.png" width="300" align="left" alt="Wardriving">
<table><tr><td width="340" valign="top"><ol><li><b>Session dots</b>: Each dot is a device the wardrive heard, placed where it was heard loudest: Wi-Fi networks in the colour of their security, Bluetooth in blue, 802.15.4 in lime.</li><li><b>Watched device</b>: A device your own watch rule flags, ringed red with its name.</li><li><b>Smart glasses</b>: A detection, ringed red where the wardrive heard it.</li><li><b>Detection location</b>: Where the wardrive heard the drone, with the range to the drone itself.</li><li><b>Who is wardriving</b>: This Recon, with its wardriver&#x27;s ON or OFF switch, and every node on the mesh that wardrives; tap for each one&#x27;s count.</li><li><b>Map buttons</b>: Names on the map, the detections on or off, the track (session, all or off), and lock on you.</li><li><b>Recording time</b>: How long this wardrive has run and how many devices it found; pause it, or stop it to save it (in Auto, the next sighting starts a new one).</li></ol></td></tr></table>
<br clear="left">

## Probe requests, live

The gear on the wardrive map opens **Wardrive settings**, and **Watch probe requests live** lists every Wi-Fi probe request heard since the app opened, newest first, never cut:

- **The device.** Its address whole, RANDOM for a random one, its maker from the offline table (or that a random address hides it), your name for it, and a detector's match. A tap opens its page.
- **What it asked for.** The network it named, or ANY NETWORK for a wildcard ask.
- **Its signal, band and channel**, and when it was heard.

Show all of them, only those naming a network, or only the wildcard asks. Scrolled down, the list holds still and counts what is new above it. An OUI SPY hears probe requests on its own radio while no capture runs; a Recon's second radio passes them on while it surveys Wi-Fi.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
