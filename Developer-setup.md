#### Recommended developer environment:  
Visual Studio Code
* Recommended plugins: 'open in browser', 'npm', 'TSLint', 'stylelint', 'SCSS Formatter', 'HTML Boilerplate', 'GitLens', 'ESLint', 'Debugger for Chrome', 'Azure Cosmos DB', 'Angular v7 snippets'

#### Initial setup:

* System prerequisites see https://github.com/SiLeBAT/mibi-portal-resources/wiki/System-prerequisites
* clone the develop branch of the client  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-client.git`
  
* clone the develop branch of the server  
  `$ git clone -b develop https://github.com/SiLeBAT/mibi-portal-server.git`

#### mongoDB setup:
See [Database set-up](https://github.com/SiLeBAT/mibi-portal-resources/wiki/Database:-Set-up,-Schema-change-&-data-model)
#### mibi-portal-server:
* start MongoDB server 
* cd \<mibi-portal-server-path\>
* run `npm install`
* run mibi-portal server:  
  `$ npm run serve`

#### mibi-portal-client:
* cd \<mibi-portal-client-path\>
* run `npm install`
* run client process  
  `$ npm run serve`

run in browser (e.g. chrome)  
`http://localhost:4200`


Happy coding!


