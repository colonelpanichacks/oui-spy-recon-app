[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="map"></a>

# The map

Detections, drones, your boards and your track on one map. The option rows turn layers on and off, and the tools along the bottom drop pins, draw areas, measure and lock the map on you.

## The MAP tab

Your Recon and its mesh of OUI SPY nodes, a drone in the air with its pilot and where it was detected from, and the devices the mesh detected, on the map.

<img src="../img/walkthrough/01-map-tab.png" width="300" align="left" alt="The MAP tab">
<table><tr><td width="340" valign="top"><ol><li><b>You, the Recon</b>: The Recon in your hand is you and the home of the mesh; the map locks on it, and no drag or zoom moves it off until you let go or lock on something else.</li><li><b>Mesh node</b>: An OUI SPY node placed on the map. The line to the Recon is its mesh link, with its signal and length; red rings pulse out when it detects something.</li><li><b>Axon body camera</b>: A detection placed among the nodes that hear it, named by what it is.</li><li><b>Verkada camera</b>: A detection heard by two nodes, placed between them.</li><li><b>Drone and pilot</b>: A drone sending Remote ID, ringed green while it is live (heard in the last minute, by default), its path behind it, and its pilot with the distance between them.</li><li><b>Detection location</b>: Hot pink: where you were when the drone was detected, with a dashed line to the drone and the range to it.</li><li><b>Watched device</b>: A device flagged by your own watch rule, ringed red where the wardrive heard it.</li><li><b>Map tools</b>: Drop a pin, draw an area, measure, lock on you, fit the view (this lets go of any lock), and <a href="#sd-maps">save a map</a>: an area, for the app with no internet and for the Recon&#x27;s SD card, or just this view.</li></ol></td></tr></table>
<br clear="left">

## Map options

The rows of options along the top of the map, MORE opened: what the map shows, each changed with a tap.

<img src="../img/walkthrough/02-map-options.png" width="300" align="left" alt="Map options">
<table><tr><td width="340" valign="top"><ol><li><b>Wardrive dots</b>: Every device the wardrive placed: off, this session, or every wardrive.</li><li><b>Drive tracks</b>: The path you walked or drove: this session, every drive, or none.</li><li><b>Drones on map</b>: Off, the drones heard in the last 5 minutes with their pilots and paths, or every drone in the Drones tab&#x27;s time window (history).</li><li><b>FPV finds</b>: Analog video transmitters the FPV receiver found, pinned where you heard them.</li><li><b>Detections</b>: The detected and watched devices the wardrive placed: off, this session&#x27;s, or every one kept, whatever else is shown.</li><li><b>More options</b>: Opens a second row of options; tap again to close it.</li><li><b>Second row</b>: Marks, the mesh&#x27;s nodes, the links between them, triangulation, the filter, and the map layer. The <b>filter</b> starts at EVERYTHING; a tap shows only Wi-Fi, then only Bluetooth, Zigbee, open networks, the networks whose internet FREEDRIVER found working (INTERNET), and everything again.</li><li><b>Locked on you</b>: What the map is locked on and follows; the cross lets go.</li></ol></td></tr></table>
<br clear="left">

## Drive

On the move, Drive turns the map so the way you go is up, as a car's map does, with you in the middle where the lock keeps you.

- **On the MAP tab.** While the map is locked on you, the small line at the top has a lock, your Recon's name and a steering wheel. Tap the wheel; it lights, and the lock button in the bottom row reads DRIVE. Tap the wheel again for north up, still locked on you. The lock button itself goes three steps: LOCK (on you, north up), DRIVE, then it lets go.
- **On the wardrive map.** **Lock on me** in the bottom row goes the same three steps: LOCK, DRIVE, off.
- **How it turns.** By your GPS course, smoothly and the short way round, once you go faster than a walk. Stopped at a light it keeps its last turn. While driving, the map doesn't turn by hand; a pinch still zooms about you.
- One setting for both maps, kept until you turn it off.

## The detection map

Devices > Detect > Map: every detection where it was heard (on your walk, at a fix, or as a count on the node that heard it), and how many have no position yet.

<img src="../img/walkthrough/06-detection-map.png" width="300" align="left" alt="The detection map">
<table><tr><td width="340" valign="top"><ol><li><b>What is placed</b>: How many detections are placed where they were heard, at a fix, or on the node that heard them, and how many have no position yet.</li><li><b>Time window</b>: The last hour, the last day, or every detection kept.</li><li><b>Watched device</b>: A detection ringed red where it was heard; tap for the device.</li><li><b>Smart glasses</b>: A detection placed where you were when the Recon heard it.</li><li><b>Drone detection</b>: The drone&#x27;s detection location in hot pink, its dashed line to the drone in the air.</li><li><b>Heard by a node</b>: A count on a node: its detections that are not placed anywhere else; tap to list them.</li><li><b>Live drone</b>: The drone and its pilot, live.</li></ol></td></tr></table>
<br clear="left">

<a id="sd-maps"></a>

## Put maps on the SD card, and in the app

Satellite pictures of an area you pick, kept with no internet: the app's own map shows them, and the Recon's MAP draws them from the microSD card in its slot. One pick does both. It is in **Settings > Map > Save a map**, and behind the save button on the MAP tab. The card goes in a card reader, on a Mac, a Linux computer or an Android phone (with a USB-C reader).

<img src="../img/walkthrough/38-sd-map.png" width="300" align="left" alt="Save a map">
<table><tr><td width="340" valign="top"><ol><li><b>The area</b>: What is in the frame is saved. Slide and zoom the map under it, or drag its corners; its size is at the top.</li><li><b>Closer, wider, where you are</b>: Moves the map.</li><li><b>Its name</b>: What the map is called, here and on the card.</li><li><b>How close in</b>: From whole cities down to single houses.</li><li><b>What it comes to</b>: How many pictures (tiles), how much room they take and about how long it takes, before you start.</li><li><b>This phone</b>: On, the app keeps the map, and its Satellite layers show it wherever there is no internet.</li><li><b>The card</b>: On, the map goes on the card for the Recon. On a computer the card shows by itself. On a phone tap <b>Pick the card</b>, then <b>Use this folder</b> and <b>Allow</b>.</li><li><b>Format</b>: Empties the card and makes it one a Recon reads.</li><li><b>Save it</b>: Gets the pictures, then writes the card. Stop whenever you like; it carries on later from where it was.</li></ol></td></tr></table>
<br clear="left">

Then put the card in the Recon while it is off, turn it on, and open MAP.

- **Saved maps**, in Settings > Map and at the top of that page: every map kept, and the room it takes. Show one, put it on another card, carry on with one that was stopped, or remove it.
- **Where.** The pictures are the US Geological Survey's, free to keep: the lower 48 states, Hawaii, Puerto Rico and the US islands, not Alaska. There are none of other countries yet.
- **A card in the phone's own slot** works too. Android lets an app into one folder on such a card, so pick the folder named `maps`; on a card without one, make it there first (**Create new folder**).
- **No card reader here?** On a computer, **Choose a folder** makes the map in any folder. Copy the `maps` folder in it to the top of a card later.

## Format an SD card

A Recon reads cards formatted FAT32, and most cards over 32 GB are sold as exFAT. Format makes a card of any size up to 2 TB right for it. Everything on the card goes, for good, so it asks once first.

- **In a card reader**, on a Mac, a Linux computer or an Android phone: **Format**, on the page above.
- **In the Recon, from the app**: **Settings > Map > Format the Recon's SD card**, while the Recon is connected.
- **On the Recon itself**: **SETTINGS > MAPS > FORMAT CARD**.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
