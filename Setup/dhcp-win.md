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

To configure the DHCP server, navigate to: `C:\Users\{Username}\AppData\Local\Programs\scouter\resources\dhcp`. In this folder there will be to similarly named files: `dhcpsrv.exe` and `dhcpwiz.exe`. Open `dhcpwiz.exe`.

![Image of the first step](img/Setup/Dhcp/dhcp-win-3.png)

1. The first screen will ask you to select the network adapter to run the server on. Assuming you have already correctly set the static address, select the adapter that shows _192.168.0.1_.

![Image of the first step](img/Setup/Dhcp/dhcp-win-3.png)

2. The following screens can be left as their defaults until you get to one labeled _Writing the INI file_. For this screen, select _Write INI file_ and then click next.
3. On the final screen, there will be numerous buttons. For now, this can be closed.

> Note: This process only needs to be performed once as long as the network adapter and static ip are the same.

## Running the DHCP Server

To run the DHCP server, navigate to: `C:\Users\{Username}\AppData\Local\Programs\scouter\resources\dhcp`. In this folder there will be to similarly named files: `dhcpsrv.exe` and `dhcpwiz.exe`. Open `dhcpsrv.exe`.

### First Run

The first time you run the DHCP server, the Windows service needed will not have been created (this will be indicated by status showing _Not installed_). To fix this, click the _Admin..._ button and select _Install_ on the left-hand column.

### Starting the Server

If the service is properlly installed, the status will show _Stopped_. To start the server, click _Start_. Any computer that now connects to the switch should have their IP address automatically assigned.

You can then minimize this window until you are done using Scouter.
