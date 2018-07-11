#### Recommended developer environment:  
Visual Studio Code

#### Initial setup:

* System prerequisites see https://github.com/SiLeBAT/mibi-portal-resources/wiki/System-prerequisites
* clone the develop branch of the client  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-client.git`
  
* clone the develop branch of the server  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-server.git`


#### mibi-portal-server:
* start MongoDB server 
* cd [mibi-portal-server-path]
* run `yarn`
* run mibi-portal server:  
  `$ NODE_ENV=mydev npm run serve`

#### mibi-portal-client:
* cd [mibi-portal-client-path]
* run `yarn`
* run `npm install`
* run 1st client process  
  `$ npm start`
* run 2nd client process  
  `$ ng build --watch`

run in browser (e.g. chrome)  
`http://localhost:4200`


Happy coding!


