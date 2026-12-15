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

<a id="freedriver"></a>

## FREEDRIVER: open Wi-Fi with internet (Recon)

For when there is no other way online. Many open networks stop at a sign-in page, and some have no internet at all. With **Check** on, the Recon's second radio tries the open networks it hears one at a time, the strongest first: it connects, sees whether a web page comes back, and leaves. It never stays connected. Open it from the Board page, from Wardrive settings, or on the Recon itself: **MODULES > FREEDRIVER**.

## FREEDRIVER: a check under way

<img src="../img/walkthrough/35-freedriver.png" width="300" align="left" alt="FREEDRIVER: a check under way">
<table><tr><td width="340" valign="top"><ol><li><b>What it is doing now</b>: Connecting to a network, then connected to it, each step lit once it is done; then the result.</li><li><b>Check</b>: Off until you turn it on, and off again each time the Recon starts.</li><li><b>How many of each</b>: Tap one to list only those.</li><li><b>Internet works</b>: An ordinary web page came back through it.</li><li><b>Sign-in page</b>: A sign-in or terms page came instead, with the site it sends you to.</li><li><b>Too weak to check</b>: Heard, but too faint to be tried by itself: tap it, then Check now.</li></ol></td></tr></table>
<br clear="left">

## FREEDRIVER: a network's page

Tap a network in the list or on the map for all that is known of it.

<img src="../img/walkthrough/36-freedriver-network.png" width="300" align="left" alt="FREEDRIVER: a network's page">
<table><tr><td width="340" valign="top"><ol><li><b>The result</b>: What its last check found, and when.</li><li><b>How far it got</b>: The check's three steps; the one that failed is marked.</li><li><b>The details</b>: Its signal and channel, how long the check took, how far off it is and its MAC; for one that failed, why.</li><li><b>Check now</b>: Tries this one alone, however faint, with Check on or off.</li></ol></td></tr></table>
<br clear="left">

## FREEDRIVER while you wardrive

The car at the top left of the wardrive map turns Check on and off; it is the same switch as the Recon's own, so either one moves the other. The wardrive carries on as usual, and the open networks you pass are checked on the way, in at most a quarter of the time; the Recon keeps listening while it checks. On the move it gives each one a few seconds: one you leave behind before its check is over says **Drove past it**, and is tried again when it is heard. While something else on the Recon has the radio to itself (TALK, a capture, a hunt, FPV), it says which, and the checks go on when that is done.

<img src="../img/walkthrough/37-freedriver-wardrive.png" width="300" align="left" alt="FREEDRIVER while you wardrive">
<table><tr><td width="340" valign="top"><ol><li><b>Check</b>: Lit while it is on; a tap turns it on or off, here and on the Recon.</li><li><b>Internet works</b>: Lime green with a ring round it, its name and its signal beside it; tap it for the rest.</li><li><b>Sign-in page</b>: Open, but a sign-in or terms page came instead.</li><li><b>No internet</b>: It let the Recon in, and nothing came back through it.</li></ol></td></tr></table>
<br clear="left">

They are on the MAP tab too, where the filter's last step, INTERNET, shows only the ones that work.

**What a check sends.** Each time it joins with a new random address, the maker's part included, and a new random device name of the kind phones and laptops have. It asks for the front page of example.com (and, only if that tells nothing, for the pages Android phones and iPhones test a network with), gives its address back and leaves. It never signs in, accepts terms or sends a form, and keeps nothing of a sign-in page but the name of its site. Whether you may use an open network is up to whoever runs it.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
