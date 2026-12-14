[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="settings"></a>

# Settings, exports and updates

ATAK and Home Assistant, alerts and sounds, the map, Remote ID lookups, exports to CSV, JSON, KML and KMZ, and updates: the app looks on GitHub for a newer signed release and offers to install it.

## Settings: ATAK and Home Assistant

The connectors on the phone, in Settings itself: each with its switch and state in place, and what it shares unfolding under it while it is on. Under them, the home dashboard's address.

<img src="../img/walkthrough/34-settings-connectors.png" width="300" align="left" alt="Settings: ATAK and Home Assistant">
<table><tr><td width="340" valign="top"><ol><li><b>ATAK</b>: The mesh on ATAK&#x27;s map on this phone, as plain CoT that any ATAK reads, the Play Store&#x27;s too. What it shares and where it goes unfold under it while it is on.</li><li><b>ATAK apps</b>: The ATAK apps on this phone; none here.</li><li><b>Home Assistant</b>: Detections, drones and FPV video as Home Assistant entities, over MQTT with its discovery. While it is on, its broker, what it sends and whether positions go unfold under it.</li><li><b>What it makes</b>: An event for each detection, drone and FPV find, and sensors for an alert, a tracker, a drone or FPV video nearby, all under one device. Positions go only if you allow them, and the wardrive never goes.</li><li><b>Home dashboard</b>: Where the optional home dashboard is: left blank, it is found on this network; over Tailscale or any other network it needs the dashboard&#x27;s access token.</li></ol></td></tr></table>
<br clear="left">

## Settings: alerts and the map

How alerts reach you on this phone, the home dashboard's connectors, and the map's settings.

<img src="../img/walkthrough/32-settings-alerts.png" width="300" align="left" alt="Settings: alerts and the map">
<table><tr><td width="340" valign="top"><ol><li><b>Notifications</b>: A notification for each alert.</li><li><b>Vibrate</b>: A buzz on an alert.</li><li><b>Sound</b>: Which events sound, and how loud.</li><li><b>Silence everything</b>: No sound, buzz, banner or notification, until you switch it off or the app restarts.</li><li><b>Dashboard connectors</b>: The home dashboard&#x27;s Meshtastic, MQTT, TAK server and Reticulum links, and how long it keeps history, here while the phone works through the dashboard.</li><li><b>Map layer</b>: The map&#x27;s base layer.</li><li><b>Your icon</b>: You and your Recon on the maps.</li></ol></td></tr></table>
<br clear="left">

## Export

Export (the last chip over the Feed): detections as CSV, JSON, KML or KMZ for Google Earth and ATAK, the devices the filters caught as CSV, and clearing detections.

<img src="../img/walkthrough/20-export.png" width="300" align="left" alt="Export">
<table><tr><td width="340" valign="top"><ol><li><b>Detections CSV</b>: Every detection kept; if the list is narrowed by a search, a node or a radio, only those.</li><li><b>KML and KMZ</b>: A placemark per detection, where it was made (one with no known place is left out): Google Earth, ATAK.</li><li><b>Devices CSV</b>: One row per device the filters caught (drones too): first and last heard, hits, best signal and nodes. The wardrive&#x27;s networks and devices export from Wardrive.</li><li><b>Clear</b>: Deletes the stored detections (asks first).</li></ol></td></tr></table>
<br clear="left">

## Settings: vendor table

Every maker the app names comes from its vendor table: IEEE's whole MAC registry (the large blocks, and the medium and small ones whose makers otherwise read IEEE Registration Authority) and the Bluetooth SIG's company IDs and service names. It is built into the app and works offline.

- **Settings > Vendor table** shows its date, how many makers it holds and where they came from.
- **Update** fetches the newest lists only when you tap it, builds a fresh table on your phone or computer and uses it from then on. If a fetch fails, nothing changes and the page says why.
- Each release of the app carries a table no more than a week old.

## Settings: updates

The app's version, and Check for update: it looks on GitHub for a newer signed release and offers to install it. Here it has looked, and this build is the newest.

<img src="../img/walkthrough/33-settings-update.png" width="300" align="left" alt="Settings: updates">
<table><tr><td width="340" valign="top"><ol><li><b>Version</b>: This build of the app.</li><li><b>Check for update</b>: Looks for a newer build now, and offers to install it.</li><li><b>Up to date</b>: What the last look found.</li><li><b>At launch</b>: Looks by itself when the app opens.</li><li><b>FAA lookups</b>: A drone&#x27;s make and model from its serial, the moment it is heard.</li><li><b>Triangulation</b>: How signal turns into distance, for placing devices.</li></ol></td></tr></table>
<br clear="left">

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
