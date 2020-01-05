# Network Configuration

In order to start scouting, there are a couple of physical things that need to be connected and configured.

## Table of Contents

- [Overview](#overview)
- [Acquiring Hardware](#acquiring-hardware)
	- [Ethernet Cables](#ethernet-cables)
	- [Network Switch](#network-switch)
	- [(Optional) Ethernet to USB Adapters](#ethernet-to-usb-adapters) // Help me with formatting here
- [Connecting devices](#connecting-devices)
- [Host Configuration](#host-configuration)

## Acquiring Hardware

### Ethernet Cables

Ethernet cables can be picked up for cheap from amazon or similar retailer. The type of Ethernet (cat-5, cat-6, etc) does not matter, but the length should be considered. This can be different for each team, but the minimum (if the scouts are packed in in a block taking up two rows of bleachers) would probably be 6 feet. 10-12 feet is what we recommend. You don't want the cables to be too taunt or too loose as they can be a tripping hazard in the stands. 7 Ethernet cables will be needed for this configuration.

### Network Switch

A simple unmanaged networks switch such as [this](https://www.amazon.com/Ethernet-Splitter-Optimization-Unmanaged-TL-SG108/dp/B00A121WN6/ref=sr_1_4?keywords=network+switch&qid=1578250431&refinements=p_n_feature_keywords_two_browse-bin%3A7306161011&rnid=5102031011&s=pc&sr=1-4) would suffice. It does not really matter which brand the switch is, but it has to have atlease 7 ports for the configuration to work.

### (Optional) Ethernet to USB Adapters

If your team is using devices such as Chromebooks, tablets, or phones for the client devices (the devices the scouters will be soutinig on) you will need 6 USB to Ethernet adapters. This is because those devices don't have a built-in Ethernet port. A simple USB to Ethernet adapter can be found [here](https://www.amazon.com/UGREEN-Ethernet-Adapter-Nintendo-Chromebook/dp/B00MYT481C/ref=sr_1_5?keywords=usb+to+ethernet+adapter&qid=1578252981&sr=8-5). Again, it does not matter what brand, just that is is similar to the device shown. Assuming that the host device (the device running the webserver) has an Ethernet port, then 6 adapters will be needed, otherwise, you will need an additional adapter. 

## Connecting Devices

Once all components have been collected, you can begin to connect everything together. Connect all devices as shown in this network diagram:

![Image of network diagram](img/Setup/NetworkConfiguration/Scouting.jpg)

## Host configuration

In order for the clients to be able to connect to the host, the host needs its Ethernet adapter to be modified. This can be accomplished by pressing the Windows key and typing "view network connections." Find the Ethernet adapter (or USB adapter) in the list of adapters and right click and select properties. Double click on Internet Protocol Version 4 (TCP/IPv4) and select "Use the following IP address". Type in 192.168.1.100 for the IP address, 255.255.255.0 for the subnet mask, and 192.168.1.1 for the default gateway. Select OK and you're all set for the host device.
> Note: This could potentially make your device unable to connect via Ethernet to the Internet, so make sure to change these settings back to automattically obtain an IP address if you want to connect to the Internet again.


