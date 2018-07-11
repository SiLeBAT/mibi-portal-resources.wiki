#### Recommended developer environment:  
Visual Studio Code

#### Initial setup:

* System prerequisites see https://github.com/SiLeBAT/mibi-portal-resources/wiki/System-prerequisites
* clone the develop branch of the client  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-client.git`
  
* clone the develop branch of the server  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-server.git`


#### mibi-portal-server:
* run `yarn`
* copy config/generic.config.json to config/mydev.json and edit the values
* `mkdir data`  
  copy catalog files to the data dir
* start MongoDB server 
* run mibi-portal server:  
  `$ NODE_ENV=mydev npm run serve`

#### mibi-portal-client:
* run `yarn`
* run 1st client process  
  `$ npm start`
* run 2nd client process  
  `$ ng build --watch`

run in browser (e.g. chrome)  
`http://localhost:4200`


Happy coding!


