# Installation

In order to install and run Scouter, there are some required tools and software that needs to be installed beforehand, in the following order:

1. NodeJS
2. Yarn
3. MongoDB
   1. MongoDB Compas (Optional)
4. Scouter

> Note: these steps only need to be performed on the device running the server, not the devices of connecting users.

## Table of Contents

- [Overview](#overview)
- [Installing NodeJS](#installing-nodejs)
  - [What is it?](#what-is-it)
  - [Installing](#installing)
- [Installing Yarn](#installing-yarn)
  - [What is it?](#what-is-it-1)
  - [Installing](#installing-1)
- [Installing MongoDB](#installing-mongodb)
  - [What is it?](#what-is-it-2)
  - [Installing](#installing-2)

## Installing NodeJS

### What is it?

NodeJS is a JavaScript runtime environment that allows the language to be run on devices outside the context of a browser. Think of it as being similar to the Java Virtual Machine which is needed to install WPI to program FRC robots or play games such as Minecraft. Since Scouter's web-server was built with NodeJS, a NodeJS installation is needed in order to run Scouter.

### Installing

Navigate to NodeJS's [homepage](https://nodejs.org/) and download any version >= v12. To minimize any issues caused by changes in newer versions, it is perfered that v12.x.x is installed.

![Image of download button](img/Setup/Installation/nodejs-1.png)

> Homepage of NodeJS as of 1/2020.
> Note: the homepage should automatically detect your OS and show the proper version

## Installing Yarn

### What is it?

Yarn is a package manager for NodeJS which allows Scouter to download required dependancies. Yarn is needed because the node_modules of the web-server are not included with the installer. This was decided due to significantly decreasing the compile time of Scouter and preventing lower-end devices from bottlenecking due to copying large amounts of files on install.

### Installing

Navigate to Yarn's [homepage](https://yarnpkg.com/) and click the blue "Install Yarn" button.
![Image of Yarn's homepage](img/Setup/Installation/yarn-1.png)

On the next page, select your operating system and verify that "stable" is selected for the version (the exact version doesn't matter). Once selected, click the download button
![Image of Yarn's download page](img/Setup/Installation/yarn-2.png)

## Installing MongoDB

### What is it?

MongoDB is a database management system which is capable of storing large amounts of information. All of the information that the scouts record is put in this database.

### Installing

## (Optional) Installing MongoDB Compas
