# Configuring the DHCP Server on Windows

## Set a static IP address

Before running the DHCP server, you must first make sure you have properly plugged your computer into the [network switch](https://github.com/NicolasNewman/Scouter/wiki/Network-Configuration#network-configuration). If you have, you should see "unidentified network" listed as the connected network.

Once you are on the network, you must assign yourself a static IP address by doing the following:

![Image of the first steps](img/Setup/Dhcp/dhcp-win-1.png)

1. Open up your wifi bar (icon on the bottom right, to the left of date/time) and click on _Unidentified network_.
2. In the settings window that opened up, click _Change adapter options_.
3. In the list of network adapters, look for the ethernet adapter that is in use and says _Unidentified network_ in gray.

![Image of the second steps](img/Setup/Dhcp/dhcp-win-2.png)

4. Right click the adapter and select _Properties_
5. In the properties window that poped up, double click _Internet Protocol Version 4_
6. In the IPv4 window that poped up, select _Use the following IP address_ and enter **192.168.0.1** as the IP.
7. When done, click Ok on each window.

> Note: The following changes will prevent you from connecting to another network via ethernet until they are reverted. You should always change it back to _Obtain an IP address automatically_ once finished.

## Configuring the DHCP Server
