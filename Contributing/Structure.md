# Project Structure

Scouter is seperated into 3 core modules: client, server, and launcher. Each module contains their own package.json to specify their unique dependencie, with commands linked in the global package.json. The purpose of each module is as follows:

- **Server**: Handles connections between clients, admin authentication, and CRUD interactions with the Database.
- **Client**: Contains the front-end logic maintained via React, React-Redux, and Less. A compiled version is served to any user who connects to the server.
- **Launcher**: GUI interface that handles first-time setup along with subsequent runs of the server. Provides an alternative over using a command-line to start the server for less tech savy users.

Specific details of each module are listed below:

## Server

Core packages: Express, SocketIO, and Mongoose

## Client

Core packages: React, React-Redux, Less, and Antd

## Launcher

Core packages: Electron, React, React-Redux, Antd
