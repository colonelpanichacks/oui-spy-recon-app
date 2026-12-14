[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

# Detections and alerts

<a id="detections"></a>

## Detections: surveillance gear and drones

The app's signature library has 48 entries, makers and families of gear: police body cameras, in-car cameras and radios, security cameras, recording smart glasses, and drones by Remote ID. Each detection is named by what it is and has a page of its own.

### Detect: detections

Detect lists what every board's filters caught, each device once, with the Remote ID drones heard: here the last five minutes.

<img src="../img/walkthrough/05-detections.png" width="300" align="left" alt="Detect: detections">
<table><tr><td width="340" valign="top"><ol><li><b>Detections</b>: What the boards caught, newest first; Map shows where, Signatures what is watched for.</li><li><b>Live or History</b>: Live: the last five minutes. History: everything kept.</li><li><b>Remote ID drone</b>: A drone by its own Remote ID broadcast; its page has its pilot and flight.</li><li><b>DJI gear</b>: A DJI drone, controller or Osmo camera, caught by the Drones preset&#x27;s DJI company ID.</li><li><b>In-car camera</b>: A WatchGuard in-car camera, caught by a watch rule on its Wi-Fi name, on the Recon&#x27;s 2.4 GHz scan.</li><li><b>AXEOFF hit</b>: Axon gear caught by OUI SPY 2 running AXEOFF, the headless Axon detector.</li><li><b>Smart glasses</b>: Ray-Ban Meta glasses, caught by their Bluetooth name (the Meta family of the watch list).</li><li><b>Motorola radio</b>: A Motorola Solutions radio, caught by OUI SPY 1 on a rule from the watch list.</li></ol></td></tr></table>
<br clear="left">

### A detection's page

A detection's page: what caught it, its signal and when it was last heard, who heard it, and what you can do with it.

<img src="../img/walkthrough/06-detection-axon.png" width="300" align="left" alt="A detection&#x27;s page">
<table><tr><td width="340" valign="top"><ol><li><b>What it is</b>: Named for what caught it: the Axon preset, by the company ID in its Bluetooth advert. Name gives it your own name.</li><li><b>Signal and time</b>: Its best signal now and when it was last heard.</li><li><b>Watch it</b>: Puts its address on your watch list, with your label. When a board catches it, the alert reads Watched device, with your label and its own sound, even if muted.</li><li><b>Mute alerts</b>: Mutes its alerts, unless it is on your watch list.</li><li><b>Foxhunt</b>: Opens FIND IT: a pulse that quickens as its signal rises, from the node that hears it best. Hunt it on the Recon there switches the Recon to Foxhunter for it (asks first).</li><li><b>Export</b>: Its detections as CSV, JSON, KML or KMZ.</li><li><b>Heard by</b>: The nodes that hear it and how loud, the closest first.</li></ol></td></tr></table>
<br clear="left">

### Caught by a node

A Motorola Solutions radio, caught by OUI SPY 1 out on the mesh on a rule from your watch list: its Bluetooth company ID.

<img src="../img/walkthrough/07-detection-radio.png" width="300" align="left" alt="Caught by a node">
<table><tr><td width="340" valign="top"><ol><li><b>What caught it</b>: The watch rule&#x27;s own words: what you called it when you added it.</li><li><b>Its radio</b>: Heard on Bluetooth; CID: matched by its company ID, whatever its address.</li><li><b>Last heard</b>: When a node last heard it.</li><li><b>Heard by</b>: OUI SPY 1 heard it: the mesh brought the catch to the Recon and the phone.</li><li><b>Name it</b>: Your own name for it, on every screen.</li></ol></td></tr></table>
<br clear="left">

### Alerts

A board's detection raises an alert the first time, and again once the device has gone a minute unheard, unless you muted it: Axon gear, cameras, smart glasses, DJI gear, trackers. Remote ID drones get their own drone notice. A device following you, or staying around for its time, alerts too. Newest first, the unread ones lit.

<img src="../img/walkthrough/04-alerts.png" width="300" align="left" alt="Alerts">
<table><tr><td width="340" valign="top"><ol><li><b>Dismiss all</b>: Marks every alert read; the banner goes.</li><li><b>Silence all</b>: No sound, buzz, banner or notification until you switch it off or the app restarts.</li><li><b>Vibrate and notify</b>: How alerts reach you on this phone.</li><li><b>An alert</b>: What was caught (here an Axon body camera, by its Bluetooth company ID), its MAC, the node that heard it, when and how loud. Swipe left to mute it; tap for its page.</li><li><b>Clear detections</b>: Deletes every stored detection (asks first).</li></ol></td></tr></table>
<br clear="left">

### Detect: signatures

What the phone and the nodes watch for: families from the signature library and your own rules. Install on nodes adds the list to the nodes you pick (the online detectors and Recons come ticked); maker rules stay on the phone.

<img src="../img/walkthrough/10-watch-signatures.png" width="300" align="left" alt="Detect: signatures">
<table><tr><td width="340" valign="top"><ol><li><b>Watched</b>: How many signatures are watched, and how many library entries (makers or families) have one on the list.</li><li><b>Add a rule</b>: Your own rule: a MAC, a maker prefix, a name (part, start or pattern), a Bluetooth company ID, company data or service, a Wi-Fi probe or beacon prefix, or a maker&#x27;s name (phone only).</li><li><b>Install on nodes</b>: Adds the list to the nodes you pick, so they catch it, beep and flash; the phone alerts on what they catch.</li><li><b>A watched family</b>: Each family watched, with its signatures. Stop takes it off the phone&#x27;s list (asks first); nodes keep the filters already installed.</li><li><b>Your own rules</b>: Rules you added: Motorola Solutions&#x27; Bluetooth company ID, and two camera makers by their Wi-Fi names.</li><li><b>Watching</b>: Everything watched, by family; the whole signature library follows below, by kind.</li></ol></td></tr></table>
<br clear="left">

### Detect: trackers

History keeps every detection. The Trackers chip narrows it to item trackers: an AirTag and a Tile caught earlier this afternoon.

<img src="../img/walkthrough/08-detections-trackers.png" width="300" align="left" alt="Detect: trackers">
<table><tr><td width="340" valign="top"><ol><li><b>History</b>: Everything kept, not only the last five minutes.</li><li><b>Trackers only</b>: Narrows the list to item trackers (AirTag, SmartTag, Tile...); tap again for everything.</li><li><b>An AirTag</b>: An AirTag away from its owner, caught by the Trackers preset from its Find My advert.</li><li><b>A Tile</b>: A Tile, caught by OUI SPY 1 by its Bluetooth service.</li><li><b>Its kind</b>: Trackers are marked in pink in Detect, the alerts and the detection map.</li></ol></td></tr></table>
<br clear="left">

### A tracker's page

An AirTag separated from its owner: caught by the Trackers preset from its Find My advert. Foxhunt opens FIND IT, where the Recon can hunt it.

<img src="../img/walkthrough/09-device-tracker.png" width="300" align="left" alt="A tracker&#x27;s page">
<table><tr><td width="340" valign="top"><ol><li><b>Tracker</b>: What it is: an AirTag that is away from its owner.</li><li><b>Random MAC</b>: Its address changes: it is matched by what it broadcasts, not by its MAC.</li><li><b>Foxhunt</b>: Opens FIND IT: a pulse that quickens as its signal rises, from the node that hears it best. Hunt it on the Recon there switches the Recon to Foxhunter for it (asks first).</li><li><b>Watch it</b>: Puts its current address on your watch list. A tracker changes its address, so this holds only until it does; the Trackers preset still catches it by its Find My advert.</li><li><b>Over the air</b>: What was kept of it: its address&#x27;s maker, the kind of rule that caught it, first and last seen, best signal.</li></ol></td></tr></table>
<br clear="left">

<a id="flag"></a>

## Flag any device as a detection

Any Bluetooth device a wardriver logged can become a detection, by its MAC. Here a plain device in the feed is flagged, the filter goes to the nodes over the mesh, and the next time a node catches it you get an alert.

### Flag a device: 1

Any Bluetooth device a wardriver logged can become a detection, by its MAC (a Wi-Fi network only by its maker's prefix, which catches every network of that maker). Here a dashcam's Bluetooth keeps turning up in the Feed: an ordinary device, caught by no filter.

<img src="../img/walkthrough/12-flag-1-device-in-feed.png" width="300" align="left" alt="Flag a device: 1">
<table><tr><td width="340" valign="top"><ol><li><b>The device</b>: A Bluetooth device the Recon hears: tap it for its sheet.</li><li><b>Its MAC</b>: Its address, and the node that heard it.</li><li><b>Heard now</b>: Green while heard in the last minute.</li><li><b>Search</b>: Or find it by name, MAC or maker.</li></ol></td></tr></table>
<br clear="left">

### Flag a device: 2

Its sheet: a Bluetooth device's name, address and signal, and the control that makes it a detection on the nodes.

<img src="../img/walkthrough/13-flag-2-device-page.png" width="300" align="left" alt="Flag a device: 2">
<table><tr><td width="340" valign="top"><ol><li><b>The device</b>: Its name as it broadcasts it, and its MAC.</li><li><b>Alert on it</b>: A filter for this one device, by its Bluetooth MAC. This address is random: if the device changes it, the filter no longer matches.</li><li><b>On which nodes</b>: All nodes, or one node.</li><li><b>Add as detection</b>: Sends the filter to those nodes: from then on, a node running its Detector reports it as a detection.</li><li><b>Name it</b>: A name of your own first, if you like: the filter takes it.</li></ol></td></tr></table>
<br clear="left">

### Flag a device: 3

Add as detection: the filter goes over the mesh to each online node that takes filters, and the phone says which took it and which refused, with Undo. Here OUI SPY 2 is running AXEOFF, so it refuses: a node takes filters only while its Detector runs.

<img src="../img/walkthrough/14-flag-3-added.png" width="300" align="left" alt="Flag a device: 3">
<table><tr><td width="340" valign="top"><ol><li><b>Added</b>: The filter: the device&#x27;s Bluetooth MAC, named after it.</li><li><b>Undo</b>: Takes it back off the same nodes.</li><li><b>The device</b>: Still an ordinary device here: it becomes a detection the next time a node hears it.</li><li><b>Detector nodes</b>: On 3 of 4 nodes: OUI SPY 2 refused it, because a node takes filters only while its Detector runs. The toast says how to switch it.</li></ol></td></tr></table>
<br clear="left">

### Flag a device: 4

The rule it made, on the node: OUI SPY 1's filter list now ends with the dashcam's MAC, named after it. Fleet > a node > Filters on the node shows it.

<img src="../img/walkthrough/15-flag-4-rule-on-node.png" width="300" align="left" alt="Flag a device: 4">
<table><tr><td width="340" valign="top"><ol><li><b>The new filter</b>: An exact-MAC filter, named for the device: the rule Add as detection made.</li><li><b>Its MAC</b>: The address it matches.</li><li><b>Your rules</b>: The rest of the list: your watch list, installed on the node earlier (Install on nodes).</li><li><b>Remove one</b>: Takes a filter off the node.</li><li><b>Add a filter</b>: Or type one in here: a MAC, a maker prefix, a name (part, start or pattern), a Bluetooth company ID, company data or service, a Wi-Fi probe or beacon prefix.</li></ol></td></tr></table>
<br clear="left">

### Flag a device: 5

The next time a node hears it, it is a detection like any other: an alert, the banner, and its row on top of the Feed.

<img src="../img/walkthrough/16-flag-5-alert.png" width="300" align="left" alt="Flag a device: 5">
<table><tr><td width="340" valign="top"><ol><li><b>The alert</b>: What it is, the node that caught it, and how loud.</li><li><b>The detection</b>: Its row on top of the Feed, now a detection.</li><li><b>Alerts bell</b>: One unread alert.</li><li><b>Dismiss</b>: Marks it read.</li></ol></td></tr></table>
<br clear="left">

### Flag a device: 6

In Detect it is listed with the surveillance gear and the drones: the dashcam, caught by OUI SPY 1 on the filter added for it.

<img src="../img/walkthrough/17-flag-6-detection.png" width="300" align="left" alt="Flag a device: 6">
<table><tr><td width="340" valign="top"><ol><li><b>Now a detection</b>: Caught by OUI SPY 1: titled with the filter&#x27;s words.</li><li><b>Its node</b>: The node whose filter caught it.</li><li><b>Live</b>: Caught in the last five minutes.</li><li><b>Count</b>: How many devices are listed, each once.</li></ol></td></tr></table>
<br clear="left">

## Alerts for a specific device

**Add as detection**, above, sends a filter for a wardrive find straight to your boards. To give a device a label of your own and an alert of its own, watch it:

1. Open the device's page: tap it in **Devices > Detect**, or find it with search. From the Feed, Wardrive or a map, tap it, then **Device page**.
2. Tap **Watch**. The **WATCH FOR** sheet opens with the device's address filled in.
3. Give it a label that says what it is. The label is the **WATCHED** notification's text, and the description of the filter on your nodes.
4. Tap **Watch for it**. The device page now reads **Watched**.
5. Put it on your boards: **Devices > Detect > Signatures > Install on nodes**. The phone alerts only on what a board catches, so without this it never alerts. A Recon or an OUI SPY takes rules while its Detector runs (**Fleet > Board > Switch mode > Detector**).

When a board catches it, you get a **Watched device** banner and a **WATCHED** notification with your label and its own sound, even if you muted that device. It is listed in **Detect > Detections**, drawn on the maps, and your boards can beep and flash.

**Whole families.** **Devices > Detect > Signatures > Add a rule** watches anything that fits a pattern: a maker's address prefix, an exact address, a name or part of one, a Bluetooth company ID or service UUID, or a Wi-Fi probe or beacon prefix. **Signatures** also lists the 48 signature sets above: tick one to watch all its gear.

**Sounds.** **Settings > Alerts on this phone > Sound** sets a sound for each kind of event: filter hits, trackers, watched devices, drones, and nodes going down or coming back. On Android, **Sound on silent** plays the alert tones at the phone's alarm volume, so they are heard with the phone on silent or vibrate too (off until you switch it on; a node going down or coming back stays a notification sound). An iPhone lets no app do that.

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
