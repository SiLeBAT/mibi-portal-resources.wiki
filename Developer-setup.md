# Contents

* [Setup prerequisites and repositories](#setup-prerequisites-and-repositories)
* [Start mongoDB](#start-mongoDB)
* [Initial setup](#initial-setup)
* [Start the mibi-portal](#start-the-mibi-portal)
* [Add a test user](#add-a-test-user)
* [Run unit tests](#run-unit-tests)
* [Run integration and e2e tests](#run-integration-and-e2e-tests)
* [Start the admin-util](#start-the-admin-util)

# Setup prerequisites and repositories

* System prerequisites: https://github.com/SiLeBAT/mibi-portal-resources/wiki/System-prerequisites
* Clone the develop branch of the client repository  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-client.git`
* Clone the develop branch of the server repository  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-server.git`
* Clone the develop branch of the data repository  
  `$ git clone -b develop https://gitlab.bfr.berlin/Toelle/master-data.git`

# Start mongoDB

* `mongod --dbpath <path to data directory> --auth`

# Initial setup

## Setup master-data

* `cd master-data`
* Setup configs:
  * `cp -r local-configs/* config`
  * Adjust configs in `config` folder if necessary
* `npm ci`
* `npm run build`

### Initialize epilab db on mongoDB

* on non-Ubuntu system run:
  * `npm run start`
* on Ubuntu run:
  * `bash ./lib/scripts/init-users.sh`
  * `bash ./lib/scripts/update-users.sh`
  * `node ./lib/main.js`
  * => this is because on Ubuntu `sh` points to the `dash` shell which does not work here

### Start Parse environment, initialize mibiportal db on mongoDB

* `./startapp.sh`
* `npm run start:parse`
* The Parse Dashboard is available at `http://localhost:4040/admin`

### Stop Parse environment
* check PM2 status:
  * `npx pm2 status`
* `./stopapp.sh`

### Copy master-data to server:

* `mkdir ../mibi-portal-server/data`
* `cp data/file/* ../mibi-portal-server/data`

## Setup mibi-portal-server

* `cd ../mibi-portal-server`
* Setup configs:
  * `cp -r local-configs/* config`
  * `cp ../master-data/local-configs/parse* config`
  * Adjust configs in `config` folder if necessary

# Start the mibi-portal

## Start mibi-portal-server

* `cd mibi-portal-server`
* `npm ci`
* `npm run build`
* `./startapp.sh`

### Start mibi-portal-server during development

It might be useful to separate the start of the Parse environment and the start of the mibi-portal-server:
* In `pm2.config.js` remove the last app with the name `mibi-portal` that starts the mibi-portal-server
* Start the Parse environment: `./startapp.sh`
* Start the mibi-portal-server: `npm run serve`
* Before committing your changes add the `mibi-portal` app again to `pm2.config.js`

## Start mibi-portal-client

* `cd mibi-portal-client`
* `npm ci`
* `npm run serve`

## Run the app

* Navigate to: http://localhost:4200

# Add a test user

## Register new user

* Navigate to http://localhost:4200
* Register as a new user

## Activate new user

* With Robo 3T:
  * Add a new connection with credentials: 
    * authentication db: `admin`
    * user name: `dbOwner43`
    * password: `localOwner`
  * Connect
* With mongo-express: See [Start the admin-util](#start-the-admin-util)
* Navigate to: `epilab/users`
* Edit the document for of the new user:
  * `"enabled"`: `true`
  * `"adminEnabled"`: `true`
  * Save
* You should now be able to login into the mibi-portal

# Run unit tests

* `cd mibi-portal-server` or `cd mibi-portal-client`
* `npm ci`
* `npm run test`

# Run integration and e2e tests

## Setup test db

* `cd master-data`
* `npm ci`
* `npm run build`
* `NODE_ENV=integration npm run start:test`

## Start test server

* `cd mibi-portal-server`
* `npm ci`
* `npm run build`
* `NODE_ENV=integration npm run start`

## Run integration tests

* `cd mibi-portal-server`
* `npm run test:integration`

## Run e2e tests

* `cd mibi-portal-client`
* `npm ci`
* `npm run start`
* `npm run test:e2e`

# Start the admin-util

* `cd mibi-portal-server`
* `npm run start:admin-util`
* Navigate to: `localhost:3001/admin`
* Login:
  * user name: `mibiUserManager`
  * password: `localManager`

Happy coding!
