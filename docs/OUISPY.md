[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

<a id="ouispy"></a>

# With an OUI SPY

An OUI SPY runs the same modes, with the app as its screen. The screens for the Recon's extra hardware stay in the app, greyed out: FPV, SDR, Sensors, 5 GHz and 802.15.4 in PCAP, the spin sweep, and the Recon's GPS, screen, Wi-Fi and SD card.

## OUI SPY: board and mesh

Fleet > Board with an OUI SPY: what it is and what it runs, and its mesh, set from here: it has no screen of its own.

<img src="../img/walkthrough/42-ouispy-board.png" width="300" align="left" alt="OUI SPY: board and mesh">
<table><tr><td width="340" valign="top"><ol><li><b>What it is</b>: An OUI SPY on the OUI SPY build of the Recon&#x27;s firmware, running its Detector.</li><li><b>On the mesh</b>: Joins the fleet as a remote: the Recon is the fleet&#x27;s home.</li><li><b>Mesh channel</b>: Its channel: the same as the fleet&#x27;s home.</li><li><b>Fleet key</b>: The key every node shares; typed in once, never shown.</li><li><b>Identify again</b>: Asks the board again what it is.</li></ol></td></tr></table>
<br clear="left">

## OUI SPY modes

An OUI SPY on the phone instead of a Recon: the same app. What needs the Recon's second chip (its C5) stays in place, greyed out.

<img src="../img/walkthrough/40-ouispy-feed.png" width="300" align="left" alt="With an OUI SPY">
<table><tr><td width="340" valign="top"><ol><li><b>OUI SPY link</b>: The OUI SPY over Bluetooth. Only the moon lights up: the mountains rise for a Recon.</li><li><b>SDR greyed</b>: The SDR runs on the Recon&#x27;s C5: greyed out, it takes no taps.</li><li><b>Sensors greyed</b>: The Grove sensors are on the Recon&#x27;s C5 too.</li><li><b>FPV greyed</b>: The 5.8 GHz video receiver is the Recon&#x27;s: the tab stays, greyed out.</li><li><b>What it caught</b>: What the OUI SPY caught itself in Detector mode, over Bluetooth: Axon gear, smart glasses, Motorola gear, and the dashcam flagged earlier.</li><li><b>Still working</b>: Feed, Detect, Wardrive, Hunt and PCAP, on what the OUI SPY&#x27;s one radio hears: Bluetooth, and 2.4 GHz Wi-Fi unless AXEOFF or Sky Spy holds it. Wi-Fi watch rules and the spin sweep need a Recon.</li></ol></td></tr></table>
<br clear="left">

## OUI SPY: capture

PCAP with an OUI SPY: it captures 2.4 GHz Wi-Fi (not while AXEOFF or Sky Spy runs) and Bluetooth, and with no card it keeps up to 4 MB of a capture in memory. 5 GHz Wi-Fi and 802.15.4 need the Recon's C5 and are greyed out.

<img src="../img/walkthrough/41-ouispy-pcap.png" width="300" align="left" alt="OUI SPY: capture">
<table><tr><td width="340" valign="top"><ol><li><b>PCAP</b>: Every radio&#x27;s packets at once, as Wireshark lists them.</li><li><b>5 GHz greyed</b>: 5 GHz Wi-Fi needs the Recon&#x27;s C5: greyed out, no taps.</li><li><b>Zigbee greyed</b>: 802.15.4 (Zigbee, Thread) needs the C5 too.</li><li><b>Packets or probes</b>: The live packet list, or the probe database.</li><li><b>Its radios</b>: Packets a second on each radio; Kept is the file on the Recon&#x27;s card (an OUI SPY has none).</li></ol></td></tr></table>
<br clear="left">

## OUI SPY: settings

Settings with an OUI SPY: it has no GPS, no screen and no Wi-Fi network of its own, so the Recon's GPS, screen and Wi-Fi settings stay, greyed out. The phone's GPS goes to it.

<img src="../img/walkthrough/43-ouispy-settings.png" width="300" align="left" alt="OUI SPY: settings">
<table><tr><td width="340" valign="top"><ol><li><b>GPS greyed</b>: The Recon&#x27;s GPS choices, greyed out: an OUI SPY always takes the phone&#x27;s.</li><li><b>Phone GPS</b>: What the OUI SPY uses: this phone&#x27;s position.</li><li><b>Screen greyed</b>: The brightness and battery save of the Recon&#x27;s screen: an OUI SPY has none.</li><li><b>Wi-Fi greyed</b>: The Recon&#x27;s Wi-Fi network: greyed out too.</li></ol></td></tr></table>
<br clear="left">

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
