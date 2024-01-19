For general prerequisites see here: https://github.com/SiLeBAT/fg43-softwareDev/wiki/Developer-setup

# argon2 for mibi-portal-server, master-data

These steps are only necessary if somehow the prebuilt argon2 libraries do not work on your local system.

## Install build tools

For the library 'argon2' to compile it's C Code properly it is necessary to install:

### 'build-essentials' on a linux machine

* `apt install build-essential`

### 'Command Line Developer Tools' on a Mac

### 'windows-build-tools' on a Windows machine

* `npm install -g --production windows-build-tools`

If setup hangs after Python installation you can alternatively install the tools manually:

* Download *Buildtools für Visual Studio 2022*: https://visualstudio.microsoft.com/de/downloads/
* Install *Visual Studio Build Tools*
* Use *Visual C++-Buildtools Desktop* workload
* Run `npm config set msvs_version 2017`

## Build argon2

Make sure you have a clean installation: `npm ci`

* `npm rebuild argon2 --build-from-source`

# MongoDB (4.2.3 / 4.2.9)

https://www.mongodb.com/try/download/community

## Install on MacOS

### Ensure the binaries are in a directory listed in your PATH environment variable

* copy the mongoDB binaries into a directory listed in your PATH variable such as /usr/local/bin
* or create symbolic links to each of these binaries from a directory listed in your PATH variable
* or modify your user’s PATH environment variable to include the mongoDB binary directory

### Create the data directory

creates the default /data/db directory:
* `mkdir -p /data/db`

### Set permissions for the data directory

* ensure that the user account running mongoDB has read and write permissions for the directory

## Run mongoDB

### With default data directory

* `mongod`
* with authentication: `mongod --auth`

### With custom data directory

* `mongod --dbpath <path to data directory>`
* with authentication: `mongod --dbpath <path to data directory> --auth`

## Robo 3T (GUI for MongoDB)

https://robomongo.org/download