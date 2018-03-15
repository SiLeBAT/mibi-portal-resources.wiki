state: 26th Feb 2018

### create archives, local:

* epi-lab-client (develop)

  `$ yarn`

  `$ npm run build:qa`

  `tar -czvf public_xx_xx_xxxx.tar.gz public`


* epi-lab-server (develop)

  `$ yarn`

  `$ npm run build:qa`

  `$ tar --exclude='epi-lab-server/node_modules' -czvf epi-lab-server_xx_xx_xxxx.tar.gz epi-lab-server`


* if it concerns: move archives to win


* from win copy archives to <intermediate server> with e.g. winscp


* from <intermediate server> copy both archives to the web server machine:

  `$ scp epi-lab-server_xx_xx_xxxx.tar.gz public_xx_xx_xxxx.tar.gz xxx@<web_server>:/...`


### on the web server machine


Currently the app is running under a user account. We need to get nodejs and mongodb installed globally
in order to run the app systemwide.

Installation dir:


* If not yet done:

  `$ sudo npm install -g forever`


* backup old epi-lab-server to save conf.json:

  `$ mv epi-lab-server epi-lab-server.bck`


* unpack archives:

  `$ tar -xzvf epi-lab-server_xx_xx_xxxx.tar.gz`

  `$ yarn`

  `$ npm run build:qa`


* in epi-lab-server copy public archive to lib/server/


* in epi-lab-server /lib/server

  `tar -xzvf public_xx_xx_xxxx.tar.gz`


* in epi-lab-server

  `$ NODE_ENV=qa forever start lib/main.js`


* follow log file

  `$ forever list`

  `$ tail -f <path_to_logfile>`

* Announce new deploy on the usual channels e.g. email, slack, etc






