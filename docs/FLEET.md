[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="mesh"></a>

# The mesh and your fleet

Your boards talk to each other directly over a long-range Wi-Fi link (ESP-NOW long range), with no router and no internet. Connect the app to one of them and you see what every board catches and, while it wardrives, every device it hears.

- **One OUI SPY and a phone.** Carry it, and the phone shows and maps what it catches and, while it wardrives, everything it hears.
- **Several OUI SPYs.** Leave them around a place. They report over the mesh to the one your phone is on, and three placed on the map that hear the same device triangulate it.
- **With a Recon.** The Recon is the mesh's home: it gathers what the fleet hears on its own screen and passes it to the app, and adds its second radio.

The screens below run a fleet from one phone: every node's status, rules and firmware, the whole fleet's channel, and triangulation from three placed nodes.

**[The mesh, step by step](MESH.md):** setting up a fleet from the app, the fleet key, running every node from one phone, what travels over the mesh, and its limits.

## Remote nodes

A remote node is an OUI SPY with no phone of its own: you leave it where it should watch, and it reports over the mesh to the board on your phone. The [web flasher](https://colonelpanichacks.github.io/oui-spy-recon-app/flasher/) installs one and puts it on your fleet's mesh over the same USB cable.

1. **The board on your phone.** Install **OUI SPY for the app** and pair it. In the app, **Fleet > Board > Mesh**: type a fleet key (8 to 63 characters, no spaces) and switch the mesh on. Then make it the home: **Fleet > Control > Home node**.
2. **Each remote node.** On the flasher, pick its job: **Detector** (watches for the device signatures you send it), **Sky-Spy** (drone Remote ID) or **Wardriver** (every Wi-Fi network and Bluetooth device it hears). Install it, then set it up on the page: the same channel and fleet key, a name, and a lock so it starts in the mesh after every power cut. The page can generate a key, and shows its fingerprint: the same one the app shows for every node holding it.
3. **Run them all from the app.** **Fleet** lists every node. Filters and firmware updates reach them over the mesh.

## Fleet

The Fleet tab: the Recon is the home of the mesh, and every OUI SPY node on it is listed with its state, its link and its build.

<img src="../img/walkthrough/21-fleet.png" width="300" align="left" alt="Fleet">
<table><tr><td width="340" valign="top"><ol><li><b>Home link</b>: The home&#x27;s mesh: its node, channel, rate, peers and uptime, encrypted with the fleet key; tap for its counters.</li><li><b>Fleet tools</b>: Control the whole fleet, the mesh&#x27;s health, firmware, metrics, the board and its console.</li><li><b>Online count</b>: How many nodes are heard now.</li><li><b>The home</b>: The Recon: the fleet&#x27;s home, on this phone over Bluetooth.</li><li><b>A node</b>: An OUI SPY node out on the mesh: its ID, what it runs, its signal to the home. Tap for its page.</li><li><b>Node state</b>: Online, Silent (quiet a while) or Offline, and how loud the home hears it.</li><li><b>Build and filters</b>: Its build, how many filters it holds, its peers and its uptime.</li></ol></td></tr></table>
<br clear="left">

## A node's page

A node's page: its name, alerts, filters and firmware reach the node over the mesh; its colour stays on the phone.

<img src="../img/walkthrough/22-node-page.png" width="300" align="left" alt="A node&#x27;s page">
<table><tr><td width="340" valign="top"><ol><li><b>Its state</b>: Online, its role (home or remote) and what it runs.</li><li><b>Rename and colour</b>: Its name and its colour, on every screen and map.</li><li><b>Buzzer and LED</b>: Whether it beeps and flashes when it detects something.</li><li><b>Identify</b>: Beeps and blinks its LED for 10 seconds, to tell it apart.</li><li><b>Locate</b>: Beeps until you stop it, to find where it is (an OUI SPY on the OUI SPY build, or a Recon, stops by itself after 30 minutes).</li><li><b>Its filters</b>: Read, add, remove or replace what it watches for.</li><li><b>Filter preset</b>: Adds a preset&#x27;s signatures (Axon, Meta glasses...) to its filters.</li><li><b>Firmware</b>: Updates it over the mesh, or turns it into another single-purpose build for its board (detector, Sky-Spy, wardriver, mesh link); the OUI SPY build goes on or off a board only over USB.</li></ol></td></tr></table>
<br clear="left">

## A node's status

Further down: rebooting it, clearing what it detected, and its status as it last reported it over the mesh.

<img src="../img/walkthrough/23-node-status.png" width="300" align="left" alt="A node&#x27;s status">
<table><tr><td width="340" valign="top"><ol><li><b>Reboot</b>: Restarts it; it drops off the mesh for a few seconds.</li><li><b>Clear detections</b>: Deletes what this node detected from this phone: from the feed, the alerts and the map (drones it reported stay).</li><li><b>Firmware build</b>: The build it runs.</li><li><b>Mesh channel</b>: The channel it is on: the home&#x27;s.</li><li><b>Link to home</b>: How loud the home hears it.</li><li><b>Fleet key</b>: Its fleet key is set: the mesh is encrypted with it (only its fingerprint shows).</li></ol></td></tr></table>
<br clear="left">

## Everything a node detected

A node's page in **Fleet** lists what that node detected, newest three first, and **Everything it detected** opens the whole list. On the **MAP**, a node's card has the same list (**Detections**).

- **Each row:** what it is, its MAC and maker, why it matched, the signal this node heard it at, and when this node first and last heard it and how many times.
- **A long list** gets a search box and filters by radio and kind.
- **A tap** opens the device's page (a drone's page, or an FPV channel).

## Install a preset

A preset installed on a node from the phone: the Recon relays it over the mesh, and the node adds its signatures to its filters (a node takes a preset only while its Detector runs).

<img src="../img/walkthrough/24-node-preset.png" width="300" align="left" alt="Install a preset">
<table><tr><td width="340" valign="top"><ol><li><b>Axon</b>: Axon body cameras, TASERs and in-car units by their Bluetooth signatures.</li><li><b>Meta</b>: Ray-Ban and Oakley Meta smart glasses.</li><li><b>iPro</b>: i-PRO body cameras.</li><li><b>Verkada</b>: Verkada security cameras, by their Wi-Fi signatures; an OUI SPY on the OUI SPY build, or a Recon, refuses it (their Detector watches Bluetooth only).</li></ol></td></tr></table>
<br clear="left">

## Fleet control

Fleet control: the whole fleet at once. Read every node, make them identify themselves, read their filters, set every remote's buzzer and LED.

<img src="../img/walkthrough/25-fleet-control.png" width="300" align="left" alt="Fleet control">
<table><tr><td width="340" valign="top"><ol><li><b>The home</b>: The board on the phone is the fleet&#x27;s home: the remotes follow it and send it their detections.</li><li><b>Read all</b>: Every node&#x27;s status, read again.</li><li><b>Identify all</b>: Every remote beeps and blinks its LED for 10 seconds; the board on your phone does not.</li><li><b>Read filters</b>: Every node&#x27;s filter list, read.</li><li><b>Remotes online</b>: How many remotes are heard.</li><li><b>Apply to all</b>: Sets every remote&#x27;s buzzer and alert LED at once.</li></ol></td></tr></table>
<br clear="left">

## The mesh channel

Moving the fleet to another channel: pick it, then Re-channel. The home tells every remote, then reboots onto it; the remotes follow.

<img src="../img/walkthrough/26-mesh-channel.png" width="300" align="left" alt="The mesh channel">
<table><tr><td width="340" valign="top"><ol><li><b>Channel now</b>: The channel the fleet is on now.</li><li><b>Pick a channel</b>: Channels 1 to 11 (the row scrolls): here 1 is picked.</li><li><b>Re-channel</b>: Moves the fleet (asks first).</li><li><b>Push filters</b>: Replaces every remote&#x27;s filter list with the home&#x27;s; the home&#x27;s Detector must be running.</li><li><b>Update firmware</b>: A build to the nodes you pick, one at a time, over the mesh.</li><li><b>Reboot remotes</b>: Restarts every remote; the home stays up.</li></ol></td></tr></table>
<br clear="left">

## Mesh status

The mesh at a glance: who is up, its channel, rate and encryption, the fleet key, and who hears whom.

<img src="../img/walkthrough/27-mesh-status.png" width="300" align="left" alt="Mesh status">
<table><tr><td width="340" valign="top"><ol><li><b>ESP-NOW mesh</b>: Nodes up, the channel, the long-range rate, encrypted with the fleet key, and how many frames failed the fleet key check.</li><li><b>Fleet key</b>: The key every node shares: present, and its fingerprint; it is never shown.</li><li><b>Who hears whom</b>: Each node&#x27;s neighbours, by signal: rows hear columns.</li><li><b>Signal grid</b>: Strong, good, weak or poor: where a node is out of reach of another.</li></ol></td></tr></table>
<br clear="left">

## Triangulation

Triangulation on: the Axon body camera placed at its fix from the three OUI SPY nodes that hear it, a dashed line from each, its error ringed.

<img src="../img/walkthrough/12-triangulation.png" width="300" align="left" alt="Triangulation">
<table><tr><td width="340" valign="top"><ol><li><b>Triangulation on</b>: Places a device at its fix from three or more nodes that hear it.</li><li><b>Fix and error</b>: The device at its fix and how far off it may be: green when the fix is good, amber when rough.</li><li><b>OUI SPY 1</b>: One of the three nodes that hear it: the dashed line from it to the fix is coloured by its signal.</li><li><b>OUI SPY 2</b>: The second node that hears it; red rings pulse out as it detects.</li><li><b>OUI SPY 3</b>: The third: a fix needs three nodes placed on the map hearing it.</li><li><b>Mesh links</b>: The radio links between the nodes, each coloured by its signal; a link long enough on screen is labelled with its signal and length.</li><li><b>Home Recon</b>: The Recon, the home of the mesh: every node reports to it.</li></ol></td></tr></table>
<br clear="left">

## Riding with a board

A node with no GPS of its own can ride with a Recon, or with an OUI SPY on the Blue firmware. On the node's page, **Ride with** that board, and the node is placed by that board's GPS: on its map, across the mesh and in the app, with or without a phone. On older firmware, **Carry with** your phone instead, and the phone's GPS places it; several nodes can ride along at once.

<a id="radar"></a>

## Mesh radar sensors

Seeed's **XIAO 60 GHz mmWave kit (MR60BHA2)**, its radar, light sensor and LED on a XIAO ESP32-C6, joins your fleet as a mesh sensor node: always a remote, on the fleet's key and channel, and updated over the mesh like any node. A person has no radio, so the radar is how they show up.

- **Sensors > MESH.** A list of your mesh sensors, a row for each radar: its name, live or quiet, and someone there or nobody, with their heart rate, breathing and how far. A row opens the radar's own page: someone there, heart rate, breathing, distance, how many people and the light, each with its last minutes, its cone from above with each person numbered in it (how far, which side, whether they move), its place on the map, and the people it caught.
- **Cone or motion tracker.** The **Tracker** tab over a radar's cone shows that radar as a motion tracker in the cone's place: a wave going out, each person it tracks a soft blob where it places them, lit as the wave reaches them, the metres to the nearest and their heart rate and breathing in its bar. **Cone** brings the cone back. The tab is one for every radar and is kept. The tracker sounds on the radar's own page (its knock and contact tone, as below), never from the list.
- **Someone there, in real time.** Someone there comes on the moment the radar sees someone and goes the moment it stops, on every screen and the map. A spot that calls too easily can be tightened on the radar's page (THE RADAR, SOMEONE THERE: within so many metres, after so many seconds), kept on the radar itself.
- **Someone it catches is a detection.** Someone coming into an empty room after five minutes or more is a new detection, **Presence detected**, kept, alerted and mapped like any device, on the same five minutes any device needs to go quiet before it counts as new. Its row and its alert show what the radar read (heart rate, breathing, how far) in place of an address and a maker, and the row opens the radar's page. The room's light stays on the radar's page, never in an alert, a notification or a row. Nothing offers to hunt, find, watch or calibrate a person.
- **Place it, then aim it.** On the radar's page (or its node's page in **Fleet**, or **Move** on its card on the **MAP**), **Place on the map** opens a map with a cross in the middle. Drag the map until the cross is where the radar stands (or tap the spot, or **Where I am**), then **Place here**. Then aim it: put a finger anywhere on the map and drag, and the cone swings round to it. Point it the way the radar's face looks, fine-tune it 5 degrees at a time, and **Save**. A tap inside a cone on the MAP opens its card, to move or aim it again.
- **Set once, seen everywhere.** The radar keeps its own place and facing, and tells the fleet. Placed or aimed from one phone or computer, it shows the same on every other, and an app that placed it before keeps its place for it.
- **Its cone, to scale.** The cone is drawn where the radar stands, as wide and as far as the radar says it sees: 120 degrees across, out to 6 m, with the arc inside 1.5 m where it reads heart and breathing in pink. A radar not aimed yet shows only its mark. The people it tracks are purple dots in it, and someone it caught is a purple dot where they are, their pulse beside them. In the lists someone caught is Bigfoot, and Bigfoot is also an icon you can give any node.
- **Several in one mount: a radar array.** Radars in one mount, each facing its own way, show as one round view: the mount in the middle with its front up, a ring each metre, each radar's cone, and everyone they place around it. Someone two of them see is one dot. **Sensors > MESH > New array** takes its name, its radars and the way each one faces in the mount (**Spread evenly** shares the circle out between them). The alien at the top of its page draws it as a round motion tracker, and the button beside it lists its radars, each opening its own page. An array holds up to eight radars, and you can keep four.
- **Place the whole array in one go.** **Sensors > MESH > Place an array on the map**: pick the radar in each 120 degree section, put the mount under the cross and **Place here**, turn its front with a finger on the map, and **Save**. Every radar in it is then placed and aimed, on every phone and computer of the fleet. The map draws the array's cones around its spot and each person in them once, and the radars and arrays you placed before show while you place the next one.
- **On a Recon.** **MODULES > PRESENCE** (the motion tracker's tile) watches the radars on their own: a card for each, someone there or nobody and for how long, heart rate, breathing, how far, the light and how many people; tap one for its cone with each person in it. The cone's **TRACKER** tab shows the same radar as a motion tracker, full screen, with its sound on the buzzer: a tap goes back to the cone, a swipe (or the bottom button) moves to the next radar's. Your radar arrays are there too, each a button of its own opening its round view, and you can make or edit one on the Recon itself. What they catch still comes in as detections.
- **Its LED.** Purple while someone is there, dim blue while it hears any node of its fleet, slow amber while it hears none.
- **In Home Assistant.** With the Home Assistant connector on (kind **Mesh sensors**), each radar is a device of its own: presence, heart rate, breathing rate, distance, people and light.
- **On a Recon's Grove port: a motion tracker.** Plug the kit into the Recon's Grove port and the Recon finds it by itself. **SENSORS** on the Recon opens straight into a motion tracker. A wave goes out from the tracker on each knock, every 0.7 s. Each person is a soft white blob, lit as the wave reaches them. The metres to the nearest show in the notch, and heart rate and breathing in the bar. Every blob is a person the radar reports, where it places them. A knock sounds as each wave goes out, whoever is there; while someone is, a contact tone comes round, over the radar's own range: slow and low at the edge of what it sees, every 1.4 s, quickening to every knock and climbing as the nearest closes. On the Recon's buzzer while its Buzzer switch is on, and the app's the same. Mount the kit on the Recon and it turns with you: the people swing across the screen as you sweep it, the Recon's gyro keeping them smooth between the radar's reports. **Sensors > GROVE** in the app shows the same tracker (its sound on Android, the Mac and Linux, switched under **Settings > Sound > Motion tracker**), and the same readings as the mesh radars, the light included. Nothing it reads makes an alert. The kit stays on the mesh all the while.
- **Mute the tracker.** On the Recon, the top button turns any tracker's sound off or on again, kept across restarts (also **SETTINGS > DISPLAY > TRACKER SOUND**); off, a small SOUND OFF shows in its corner. In the app, the speaker in the corner of any tracker does the same for that phone or computer (the same switch as **Settings > Sound > Motion tracker**).
- **Wire it with three wires, the red one out.** The kit's Grove connector carries its 5 V on the red wire, and the Recon's Grove red is its 3.3 V: a plain four-wire Grove cable would put 5 V into the Recon. Use a cable with the red wire cut or pulled out, and keep the kit on its own USB-C power.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
