## Connecting a Handset to the Temporary Cellular Network

Requirements
* A GSM-enabled phone that supports the band utilized. Almost all modern smartphones and most older phones are "Quad-band", meaning they support all bands in use by the software. CDMA locked phones are not supported.
* Correctly configured and installed YateBTS with radio and antennas attached

Cell phones will automatically connect to networks when the network's signal is stronger than surrounding signals. This process sometimes take several minutes or hours depending on the phone. This process details how to force a handset to connect to a cell network. This is very useful when testing, since the primary provider (who gave the handset's SIM card) is still operating. In this case, you can switch back and forth manually between networks.

Please note that this feature is disabled on locked phones. However, roaming is still available on these phones, so they are capable of connecting to open networks. Locked phones may simply not have these menus available, and are much harder to test with.

**The Network's name depends on the configuration. With the default configuration, switch to:**
* Test PLMN 1-1
* 001-01
* 00101
* YateBTS or the configured shortname

### Android
![Android Installation instructions](https://github.com/Ironarcher/portable-cell-initiative/raw/master/wiki2.png)

1. Open "Settings"
2. Under Wireless (Networks) or "Connections", select "More"
3. Select "Mobile Networks"
4. Enable Roaming (Always On), or enable Data Roaming
5. Select Network Operators and wait for the search to complete (may take up to 1-2 minutes). If the search does not start press "Search Networks"

### iOS
![iOS Installation instructions](https://github.com/Ironarcher/portable-cell-initiative/raw/master/wiki1.png)

1. Open "Settings"
2. Select "Carrier"
3. Switch off "automatic carrier selection"
4. Select the desired network
Select "Cellular" options to disable roaming or try other options if "Carrier" does not exist. Locked phones do not have the "Carrier" option and do not allow manual network selection.

Source: [Getting Started with OpenBTS pp.22-23](http://openbts.org/site/wp-content/uploads/ebook/Getting_Started_with_OpenBTS_Range_Networks.pdf)