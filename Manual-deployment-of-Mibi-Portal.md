state: 26th Feb 2018

### create archives, local:

* mibi-portal-client (develop)

  `$ yarn`

  `$ npm run build:qa`

  `tar -czvf public_xx_xx_xxxx.tar.gz public`


* mibi-portal-server (develop)

  `$ yarn`

  `$ npm run build:qa`

  
  `$ tar --exclude='mibi-portal-server/node_modules' --exclude='mibi-portal-server/config/*' -czvf mibi-portal-server_xx_xx_xxxx.tar.gz mibi-portal-server`


* if it concerns: move archives to win


* from win copy archives to <intermediate server> with e.g. winscp


* from <intermediate server> copy both archives to the web server machine:

  `$ scp mibi-portal-server_xx_xx_xxxx.tar.gz public_xx_xx_xxxx.tar.gz xxx@<web_server>:/...`


### on the web server machine


Currently the app is running under a user account. We need to get nodejs and mongodb installed globally
in order to run the app systemwide.

Installation dir:


* If not yet done:

  `$ sudo npm install -g forever`


* backup old mibi-portal-server to save conf.json:

  `$ mv mibi-portal-server mibi-portal-server.bck`


* unpack archives:

  `$ tar -xzvf mibi-portal-server_xx_xx_xxxx.tar.gz`

  `$ yarn`

  `$ npm run build:qa`


* in mibi-portal-server copy public archive to lib/ui/server/


* in mibi-portal-server copy config json files from the backup folder to config and possibly adjust them


* in mibi-portal-server /lib/ui/server

  `tar -xzvf public_xx_xx_xxxx.tar.gz`


* in mibi-portal-server

  `$ NODE_ENV=qa forever start lib/main.js`


* follow log file

  `$ forever list`

  `$ tail -f <path_to_logfile>`

* Announce new deploy on the usual channels e.g. email, slack, etc






