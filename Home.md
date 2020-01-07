Welcome to **Scouter** - an open source web server to help with your FRC scouting needs.

This wiki serves as the central source of information for how to install, configure, and run Scouter.

## Table of Contents

- [Overview](#overview)
- Setup
  - [Installation](https://github.com/NicolasNewman/Scouter/wiki/Installation)
  - [Network Configuration](https://github.com/NicolasNewman/Scouter/wiki/Network-Configuration#network-configuration)
    - [DHCP Server](https://github.com/NicolasNewman/Scouter/wiki/dhcp)
  - [Running at Competition](https://github.com/NicolasNewman/Scouter/wiki/Running)
- Usage
  - [Customizing the Database](https://github.com/NicolasNewman/Scouter/wiki/CustomDB)
- [Contributing](https://github.com/NicolasNewman/Scouter/wiki/Contributing#contributing)
  - [Project Structure](https://github.com/NicolasNewman/Scouter/wiki/Structure#project-structure)

## Overview

### What is Scouter?

Scouting is an important aspect for teams who want to be able to form the best Alliance possible at First Robotics competitions. Unfortunetly, many teams are stuck using a pen & paper system due to having neither the time nor resources to develop a digital system. While there are options out there, many are designed to specifically accomodate the developer's team needs and are not generalized to the wider audience. On top of that, there is the added difficulty of WiFi networks being banned at competition, which not all systems adhere to or they relly on Bluetooth, which limits what you can send.

Scouter is designed to fix these issues by using a network switch and DHCP server to create a local wired network. Once devices connect to the local network, they can access a webpage that connects to a database and stores the scouting data.

### Features

![Image of visualizations](img/Overview/sample-visualize-1.png)

> Customizable charts to view data that is stored in the database.

![Image of admin panel 1](img/Overview/sample-admin-1.png)
![Image of admin panel 2](img/Overview/sample-admin-2.png)

> Admin panel that lets the lead scout assign who is scouting what and view which forms have been submitted.

![Image of launcher](img/Overview/sample-launcher-1.png)

> Launcher application that allows the server to easily be turned on and configured.
